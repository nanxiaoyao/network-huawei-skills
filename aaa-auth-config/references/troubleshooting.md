# AAA 认证排错手册

> 来源：华为《802.1X 认证失败故障处理》《配置 RADIUS 和 HWTACACS（V200）》+ 实测常见问题
> 思路：**先查失败记录 → 确认 NAC 模式 → 看服务器可达性 → 看密钥匹配 → 看 EAP 兼容性**

---

## 一、客户端认证失败（最常见）

### 排查流程（按顺序）

```
1. display aaa online-fail-record all          ← 第一步必查（看 reject 原因）
   ↓
2. display authentication mode                 ← NAC 模式（统一 / 传统）
   ↓
3. display authentication-profile configuration ← 认证模板检查
   ↓
4. display radius-server configuration         ← RADIUS 服务器配置
   ↓
5. display aaa online-user | include <username> ← 看认证成功后用户状态
```

### 1.1 User online fail reason = `Radius authentication reject`

**根因**：RADIUS 服务器拒绝（用户名/密码错、属性不匹配）

**排查**：
```bash
display aaa online-fail-record all
# 字段：
#   User name to server : test          ← 服务器端看到的用户名
#   User online fail reason : Radius authentication reject
#   Authen reply message : Remote authentication is rejecte...  ← 服务器返回的描述
```

**Trace 调试**（深入）：
```bash
debugging radius all
terminal debugging
# 客户端重连认证
# 看输出，类似：
# [RADIUS][000c-291a-4b03]: Received a authentication reject packet from radius server(server ip = 10.1.1.1)
```

**修法**：

| 服务器返回 | 修法 |
|---|---|
| `Invalid username` | 修正用户名 / 改 `undo user-name domain-included` |
| `Invalid password` | 改密码 / 确认密码策略 |
| `Account disabled` | 服务器端启用账号 |
| `Unknown NAS` | 服务器添加 NAS IP 白名单 |
| `Shared key mismatch` | 双方改一致 |

### 1.2 User online fail reason = `Radius server is not reachable`

**根因**：RADIUS 服务器不可达

**排查**：
```bash
# 1. 网络层
ping 10.23.100.200

# 2. 端口层（最关键）
telnet 10.23.100.200 1812
# 期望：连接成功
# 失败：服务器未监听 / 防火墙阻断 / ACL 阻挡

# 3. 服务器状态
display radius-server configuration template rad1
# 看：
#   Primary authentication server : 10.23.100.200 port 1812
#   Shared key : cipher %^%#...   ← 确认配置了
```

**常见原因 + 修法**：

| 症状 | 根因 | 修法 |
|---|---|---|
| ping 不通 | 路由 / VLAN | 修路由 / 修 ACL |
| ping 通但 telnet 1812 失败 | 服务器防火墙 | 服务器防火墙开 1812/1813 端口 |
| 服务器挂掉 | 服务器进程 | 服务器端重启 RADIUS 服务 |
| 服务器不可达（firewall 上） | 安全策略阻挡 | USG 加安全策略放行 RADIUS |
| 服务器 IP 配错 | 配置错误 | 改对 IP |

### 1.3 User online fail reason = `EAP timeout`

**根因**：客户端没响应 EAP-Request

**排查**：
```bash
# 1. 客户端是否在线
display dot1x interface <if>
# 看 User Mac 字段

# 2. 客户端 802.1X 是否启用
# Windows：服务"Wireless AutoConfig" / "Wired AutoConfig"
# Linux：wpa_supplicant

# 3. 抓包
debugging dot1x all
# 看是否收到 EAP-Response
```

**常见原因**：
- 客户端 802.1X 未启用
- EAP 认证方法不匹配（客户端 chap，服务器 eap）
- 客户端版本太老（XP 系统需要补丁）

### 1.4 User online fail reason = `RADIUS timeout` / `No response`

**根因**：服务器无响应（与 1.2 区分：可达但无回应）

**排查**：
```bash
# 服务器侧是否在监听
telnet 10.23.100.200 1812

# 服务器侧防火墙是否放行（USG 安全策略）
display security-policy all | include 1812

# 服务器侧是否压力过大
display radius-server accounting-stop-packet all
```

**修法**：
- 服务器侧加防火墙规则
- 服务器端调最大客户端数
- 调大客户端超时 `radius-server timeout 10`

---

## 二、认证通过但无网络

### 2.1 用户显示 online 但 ping 不通

**排查**：
```bash
# 1. 看用户授权 ACL / VLAN
display aaa online-user username <user>
# 看：
#   User access authorization :
#     ACL : 3001
#     VLAN : 100
#     ...

# 2. 看授权 ACL 内容
display acl 3001

# 3. 看 VLAN
display vlan | include 100
```

**常见原因**：
- 授权 ACL 没下发（服务器没下发 ACL 属性）
- ACL 配错（拒绝 vs 允许）
- VLAN 不存在 / 接口没加 VLAN

### 2.2 授权 ACL 下发但仍不通

**根因**：ACL 写错 / 应用方向错

**修法**：
```bash
# 服务器侧的 ACL 属性应写：
#   Huawei-ACL-Name = 3001    ← 设备上要存在的 ACL 编号
# 或
#   Huawei-Input-Acl = 3001   ← 入方向
#   Huawei-Output-Acl = 3001  ← 出方向
```

---

## 三、802.1X EAP 不匹配（chap vs pap vs eap）

### 3.1 现象

客户端连不上 / 认证失败 / 服务器返回 reject

### 3.2 排查

```bash
display authentication-profile configuration name authen1
# 看：
#   dot1x-access-profile : dot1x1
#   ...

display dot1x-access-profile configuration name dot1x1
# 关键字段：
#   Authentication method : EAP   ← 当前配的

# 服务器侧看 trace：
debugging radius all
terminal debugging
# 看：
#   [EAP] Request type = Identity   ← 服务器端收的是什么类型
```

### 3.3 修法

**统一模式**：
```bash
[Switch] dot1x-access-profile dot1x1
[Switch-dot1x-access-profile-dot1x1] dot1x authentication-method {chap | pap | eap}
[Switch-dot1x-access-profile-dot1x1] quit
```

**传统模式**：
```bash
[Switch] interface gigabitethernet 0/0/1
[Switch-GigabitEthernet0/0/1] dot1x authentication-method {chap | pap | eap}
```

### 3.4 选择原则

| EAP 方法 | 适用场景 |
|---|---|
| `eap`（EAP 中继）| **推荐**：客户端 + 服务器都支持 EAP 中继 |
| `chap`（EAP 终结）| 手机 / 第三方客户端场景 |
| `pap`（EAP 终结）| 老客户端、不支持 CHAP 时 |

> **坑**：手机终端通常**不支持 EAP 终结**（CHAP/PAP），必须用 `eap`（EAP 中继）。

---

## 四、NAC 模式相关故障

### 4.1 传统模式命令找不到（unified-mode 下）

**现象**：
```
[Switch-GigabitEthernet0/0/1] dot1x enable
              ^
              Error: Unrecognized command
```

**根因**：当前是统一模式，接口下不再用 `dot1x enable`

**修法**：
```bash
# 方式 1：切回传统模式（不推荐）
[Switch] authentication mode common-mode

# 方式 2：统一模式下用 authentication-profile（推荐）
[Switch] authentication-profile authen1
[Switch-authen-profile-authen1] dot1x-access-profile dot1x1
[Switch-authen-profile-authen1] quit

[Switch] interface gigabitethernet 0/0/1
[Switch-GigabitEthernet0/0/1] authentication-profile authen1
```

### 4.2 统一模式 vs 传统模式混用

**现象**：部分接口用 dot1x，部分用 authentication-profile

**修法**：
- 保持统一：所有接口都用 authentication-profile
- 或保持传统：所有接口都用 dot1x enable（不推荐混用）

### 4.3 模式切换后命令丢失

**现象**：`display current-configuration` 中 dot1x 命令消失

**根因**：从 common-mode 切到 unified-mode 时，部分命令会被自动转换

**修法**：
- 切换前**备份配置**
- 切换后**重新检查 authentication-profile 配置**

---

## 五、认证模板配置错误

### 5.1 access-domain 配错

**现象**：用户走错域 / 服务器收不到用户名

**排查**：
```bash
display authentication-profile configuration name authen1
# 关键字段：
#   Force domain :
#   Dot1x force domain : huawei
#   Mac-authen force domain : huawei
#   Portal force domain :
#   Default domain : default_admin
```

**修法**：
```bash
[Switch] authentication-profile authen1
[Switch-authen-profile-authen1] access-domain huawei dot1x
#  ↑ 强制域：802.1X 用户走 huawei 域
#  ↑ 不同接入方式可以配不同域
```

### 5.2 认证模板 / 接入模板 / 服务器模板关联错

**完整链路**：
```
认证模板 (authentication-profile)
  ├── dot1x-access-profile (802.1X 方式)
  ├── mac-access-profile (MAC 方式)
  ├── portal-access-profile (Portal 方式)
  ├── access-domain (域)
  └── free-rule-template (free-rule)

域 (domain)
  ├── authentication-scheme
  ├── authorization-scheme
  ├── accounting-scheme
  ├── radius-server (服务器模板)
  └── hwtacacs-server (服务器模板)

认证方案 (authentication-scheme)
  └── authentication-mode {radius | hwtacacs | local | none} [local]
```

**任何一个环节配错，整条链路都断。**

---

## 六、RADIUS 服务器侧常见问题

### 6.1 服务器返回 Access-Reject 但日志只显示 reject

**排查**：
```bash
# 看服务器返回的 reject reason
display aaa online-fail-record all
# 字段：Authen reply message
# 服务器返回的 reject reason 在这里能看到
```

**常见服务器返回**：

| 服务器返回 | 中文含义 | 修法 |
|---|---|---|
| `Invalid username` | 用户名无效 | 检查用户名 / 用户名前缀 |
| `Invalid password` | 密码错 | 检查密码策略 |
| `Account disabled` | 账号禁用 | 服务器端启用 |
| `Account expired` | 账号过期 | 服务器端延期 |
| `Authentication failed` | 认证失败 | 检查共享密钥 |
| `Request timed out` | 请求超时 | 服务器压力大 / 网络问题 |
| `Shared key mismatch` | 共享密钥错 | 双方改一致 |

### 6.2 服务器侧 NAS IP 校验失败

**现象**：服务器日志显示"Unknown NAS"，但密钥明明对

**修法**：
- 服务器端添加 NAS IP 白名单（即交换机的 IP）
- 或关闭服务器 NAS IP 校验（不推荐）

### 6.3 服务器压力过大（超时）

**现象**：认证时好时坏 / 部分用户能上部分不能

**排查**：
```bash
# 服务器端看
display radius-server {authentication | accounting} packet all
# 看：
#   Request count :
#   Response count :
#   Timeout count :        ← 超时数
#   Lost count :
```

**修法**：
- 服务器端优化性能（硬件升级 / 软件调参）
- 服务器端增加从服务器（多台分担）
- 客户端调大超时 `radius-server timeout 10`

---

## 七、TACACS+ (HWTACACS) 特定问题

### 7.1 命令授权失败 / 用户被卡死

**现象**：服务器挂掉时用户连 `quit` 都用不了

**根因**：`authorization-cmd` 启用后，所有命令（含 `quit`）都要经过服务器授权

**修法**：
```bash
# 启用 local 备份
[Switch] aaa
[Switch-aaa] authorization-scheme authz1
[Switch-aaa-authen-authz1] authorization-cmd 15 hwtacacs local
#                                       ↑ 服务器挂时降级 local
```

**紧急恢复**：
```bash
# console 登录后
undo authorization-cmd
quit
# 重新登录即可
```

### 7.2 TACACS 服务器不可达

**修法**：
```bash
# 1. 端口检测
telnet 10.23.100.200 49

# 2. 服务器 IP 改对
[Switch] hwtacacs-server template t1
[Switch-hwtacacs-t1] hwtacacs-server authentication 10.23.100.200
[Switch-hwtacacs-t1] quit
```

### 7.3 TACACS 与 Cisco ACS 兼容性

**现象**：与 Cisco ACS/Ise 对接，部分命令授权不生效

**根因**：
- HWTACACS 协议层兼容
- **但私有属性不一定兼容**（不同厂商字段定义不同）

**修法**：
- 服务器端用 TACACS+ 标准属性（不是厂商私有）
- 或改用 RADIUS（更通用）

---

## 八、Free-rule 不生效

### 8.1 用户认证前无法访问目标地址

**排查**：
```bash
# 1. 看认证模板是否引用 free-rule
display authentication-profile configuration name authen1
# 看：
#   free-rule-template : free1

# 2. 看 free-rule 内容
display free-rule-template name free1
# 看 free-rule 列表

# 3. 看接口 ACL 应用
display acl all | include 3000
```

**修法**：
```bash
[Switch] free-rule-template free1
[Switch-free-rule-free1] free-rule 1 destination ip 8.8.8.8 mask 24
[Switch-free-rule-free1] quit

# 重新引用到认证模板
[Switch] authentication-profile authen1
[Switch-authen-profile-authen1] free-rule-template free1
```

### 8.2 free-rule 中 ACL 配错

**修法**：
```bash
# ACL 必须是 advance ACL（3000-3999）
[Switch] acl 3000
[Switch-acl-adv-3000] rule permit ip destination 8.8.8.8 0
[Switch-acl-adv-3000] quit

[Switch] free-rule-template free1
[Switch-free-rule-free1] free-rule 1 acl 3000
[Switch-free-rule-free1] quit
```

---

## 九、用户级权限问题

### 9.1 用户登录后提示权限不足

**排查**：
```bash
display aaa local-user username <user>
# 看：
#   Privilege level : 3
#   Service type : telnet
```

**修法**：
```bash
[Switch] aaa
[Switch-aaa] local-user <user> privilege level 15
[Switch-aaa] quit
```

### 9.2 不同 level 用户执行命令差异

| Level | 能力 |
|---|---|
| 0 | 访客（无任何命令）|
| 1-2 | 监控（display）|
| 3-14 | 配置（部分）|
| 15 | 管理员（全部）|

---

## 十、运维必看（健康检查清单）

### 每日
```bash
display aaa online-fail-record all | count     # 失败记录数
display aaa online-user | count                # 在线用户数
display authentication-profile configuration all | include error
```

### 每周
```bash
display aaa offline-record | include abnormal  # 异常离线
display radius-server configuration             # 服务器配置复核
display hwtacacs-server template <name>         # TACACS 配置复核
```

### 每月
```bash
display aaa user-record all | count            # 总用户记录数
# 服务器端日志备份
```

---

## 十一、命令汇总（排错一图流）

```
# 1. 看失败原因（必查）
display aaa online-fail-record all

# 2. 看 NAC 模式
display authentication mode

# 3. 看认证模板
display authentication-profile configuration all
display dot1x-access-profile configuration all
display mac-access-profile configuration all
display portal-access-profile configuration all

# 4. 看服务器
display radius-server configuration template <name>
display hwtacacs-server template <name>

# 5. 看接口状态
display dot1x
display mac-authen
display portal

# 6. 看用户
display aaa online-user
display aaa user-record <username>

# 7. 调试
debugging radius all
debugging dot1x all
terminal debugging
undo debugging all
```

---

> **老胡注意**：以上命令**全部可在 hw_exec.py + Paramiko** 直接跑，**不需要进 console**——自动化巡检脚本直接接。
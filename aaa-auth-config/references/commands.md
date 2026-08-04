# AAA 认证命令速查表

> 来源：华为《802.1X 认证基础》《802.1X 认证失败故障处理》《配置 RADIUS 和 HWTACACS（V200）》《什么是 TACACS》
> 适用：S V200R011C10+ / V200R022C00+ / CE V200R022C00+ / USG V500/V600

---

## 一、视图切换速查

| 视图 | 进入命令 | 提示符 |
|---|---|---|
| AAA 视图 | `aaa`（系统视图下）| `[HUAWEI-aaa]` |
| 认证方案 | `authentication-scheme <name>` | `[HUAWEI-aaa-authen-<name>]` |
| 授权方案 | `authorization-scheme <name>` | `[HUAWEI-aaa-authen-<name>]`（注意同前缀）|
| 计费方案 | `accounting-scheme <name>` | `[HUAWEI-aaa-accounting-<name>]` |
| 记录方案 | `recording-scheme <name>` | `[HUAWEI-aaa-recording-<name>]` |
| RADIUS 服务器模板 | `radius-server template <name>` | `[HUAWEI-radius-<name>]` |
| HWTACACS 服务器模板 | `hwtacacs-server template <name>` | `[HUAWEI-hwtacacs-<name>]` |
| 域 | `domain <name>` | `[HUAWEI-isp-<name>]` |
| 802.1X 接入模板 | `dot1x-access-profile <name>` | `[HUAWEI-dot1x-access-profile-<name>]` |
| MAC 接入模板 | `mac-access-profile <name>` | `[HUAWEI-mac-access-profile-<name>]` |
| Portal 接入模板 | `portal-access-profile <name>` | `[HUAWEI-portal-access-profile-<name>]` |
| 认证模板 | `authentication-profile <name>` | `[HUAWEI-authen-profile-<name>]` |
| Free-rule 模板 | `free-rule-template <name>` | `[HUAWEI-free-rule-<name>]` |
| 本地用户 | `local-user <name>` | （直接在 AAA 视图配置）|

---

## 二、AAA 核心命令速记

### 2.1 RADIUS 服务器模板

```bash
radius-server template <name>
 radius-server authentication <IP> [port]    # 默认 1812
 radius-server accounting <IP> [port]        # 默认 1813
 radius-server shared-key cipher <key>      # 密文（推荐）
 # 或 radius-server shared-key simple <key>  # 明文（不推荐）
 undo radius-server user-name domain-included
 radius-server retransmit <times>           # 默认 3
 radius-server timeout <seconds>            # 默认 5
quit
```

### 2.2 HWTACACS 服务器模板

```bash
hwtacacs-server template <name>
 hwtacacs-server authentication <IP> [port]    # 默认 49
 hwtacacs-server authorization <IP> [port]
 hwtacacs-server accounting <IP> [port]
 hwtacacs-server shared-key cipher <key>
 hwtacacs-server retransmit <times>            # 默认 3
 hwtacacs-server timeout <seconds>             # 默认 5
quit
```

### 2.3 认证 / 授权 / 计费方案

```bash
aaa

# 认证方案
 authentication-scheme <name>
  authentication-mode {radius | hwtacacs | local | none | ucl} [local]
  # 可同时配：authentication-mode radius local（RADIUS 优先 + 本地备份）
  authentication-mode radius local

# 授权方案
 authorization-scheme <name>
  authorization-mode {hwtacacs | radius | local | none} [local]
  authorization-cmd <level> {hwtacacs | radius | local}
  # 命令行授权：执行某 level 命令时送服务器授权

# 计费方案
 accounting-scheme <name>
  accounting-mode {radius | hwtacacs | none}
  accounting start-fail {online | offline}    # 计费失败策略
  accounting interim-fail {online | offline}  # 实时计费失败
  accounting realtime <minutes>               # 实时计费周期（默认 0）

# 记录方案（审计）
 recording-scheme <name>
  recording-mode hwtacacs <template-name>

quit
```

### 2.4 域配置

```bash
domain <name>                              # 域视图
 authentication-scheme <name>
 authorization-scheme <name>
 accounting-scheme <name>
 radius-server <template-name>
 hwtacacs-server <template-name>
quit

# 全局默认域
domain default
 domain default enable
```

### 2.5 本地用户

```bash
aaa
 local-user <username> privilege level <0-15>
 local-user <username> password {simple | irreversible-cipher} <pwd>
 local-user <username> service-type {telnet | ssh | terminal | http | ftp | ppp | none}
quit
```

---

## 三、802.1X 接入模板

```bash
dot1x-access-profile <name>
 dot1x authentication-method {chap | pap | eap}
 # EAP 方法：
 #   - chap：EAP 终结 + CHAP（默认，传统模式）
 #   - pap：EAP 终结 + PAP
 #   - eap：EAP 中继（推荐，统一模式默认）

 dot1x timer {tx-period <sec> | reauthenticateperiod <sec> | mac-bypass-delay <sec>}
 # tx-period：EAP-Request 重传间隔（默认 20s）
 # reauthenticateperiod：重认证周期（默认 3600s）
 # mac-bypass-delay：MAC 旁路启动延迟

 dot1x retry <max-retry-value>             # EAP-Request 重传次数（默认 2）

 dot1x quiet-times <fail-times>            # 静默功能：失败次数阈值（默认 10）

 dot1x reauthenticate                       # 全局开启周期性重认证
 dot1x reauthenticate mac-address <mac>     # 单 MAC 手动重认证
quit
```

---

## 四、认证模板（统一模式核心）

```bash
authentication-profile <name>
 dot1x-access-profile <name>               # 802.1X 接入方式
 mac-access-profile <name>                 # MAC 认证方式
 portal-access-profile <name>              # Portal 方式

 access-domain <domain-name> {dot1x | mac-authen | portal | force | default}
 # dot1x：802.1X 用户的强制域
 # mac-authen：MAC 认证用户的强制域
 # portal：Portal 用户的强制域
 # force：所有用户强制走此域
 # default：默认域

 free-rule-template <name>                 # free-rule 模板

 authentication mode unified-mode         # 切换为统一模式（默认）
quit
```

---

## 五、MAC 认证接入模板

```bash
mac-access-profile <name>
 mac-authen username {mac-address | fixed | simple} [format {with-hyphen | without-hyphen}]
 # mac-address：用户名取 MAC 地址
 # fixed：固定用户名（用户名密码均固定）
 # simple：固定用户名 + 简单密码
 mac-authen password {simple | cipher} <pwd>   # 固定密码（仅 fixed/simple 时用）

 mac-authen domain <domain-name>
quit
```

---

## 六、Portal 接入模板

```bash
portal-access-profile <name>
 portal url <URL>                           # Portal 服务器 URL
 portal authentication-method {chap | pap}
 portal captive-bypass {enable | disable}   # 旁路认证
quit

# 全局 Portal 服务器参数（独立配置）
web-auth-server <name>
 url <URL>
 shared-key cipher <key>
 port <port>
quit
```

---

## 七、Free-rule 模板

```bash
free-rule-template <name>
 free-rule <id> destination ip <IP> [mask | mask-length]
 free-rule <id> source ip <IP> [mask | mask-length]
 free-rule <id> destination {tcp | udp} port <port>
 free-rule <id> acl <acl-number>
quit
```

---

## 八、接口绑定（NAC 模式）

### 统一模式（推荐）
```bash
interface <if-type> <if-number>
 authentication-profile <profile-name>
quit
```

### 传统模式（老配置）
```bash
interface <if-type> <if-number>
 dot1x enable
 mac-authen enable
 portal enable
 dot1x authentication-method {chap | pap | eap}
quit
```

---

## 九、监控 / 排错命令

### AAA 全局状态
```bash
display aaa configuration                  # AAA 全局配置
display authentication mode                # NAC 模式（统一 / 传统）
display domain                             # 域配置
```

### 用户状态
```bash
display aaa online-user                    # 在线用户
display aaa online-user username <name>    # 指定用户
display aaa offline-record                 # 离线记录
display aaa online-fail-record [all]       # 上线失败记录（关键排错）
display aaa user-record <username>         # 单用户完整记录
```

### 服务器状态
```bash
display radius-server configuration template <name>
display radius-server {authentication | accounting} packet {all | <user>}
display hwtacacs-server template <name>
```

### 模板状态
```bash
display authentication-profile {configuration | interface} [name <name>]
display dot1x-access-profile configuration [all]
display mac-access-profile configuration [all]
display portal-access-profile configuration [all]
display free-rule-template [all]
```

### 802.1X / MAC / Portal 接口状态
```bash
display dot1x [interface <if>]
display mac-authen [interface <if>]
display portal [interface <if>]
display portal user all
```

### 调试（按需开，量大）
```bash
debugging radius all                       # RADIUS 全调试
debugging hwtacacs all                      # HWTACACS 全调试
debugging dot1x all                         # 802.1X 全调试
debugging aaa all                           # AAA 全调试

terminal debugging                          # 终端显示调试
undo debugging all                           # 关闭调试
```

### 日志
```bash
display logbuffer | include AAA
display logbuffer | include RADIUS
display logbuffer | include DOT1X
display trapbuffer | include 802.1X
```

---

## 十、关键参数取值范围

### RADIUS
- **认证端口**：1812（默认）
- **计费端口**：1813（默认）
- **共享密钥**：明文 / 密文 cipher
- **重传次数**：1-5（默认 3）
- **超时**：1-10 秒（默认 5）

### HWTACACS
- **端口**：49（默认）
- **重传次数**：1-5（默认 3）

### 802.1X 定时器
- **tx-period**（重传间隔）：10-120 秒（默认 20）
- **reauthenticate-period**：60-86400 秒（默认 3600）
- **mac-bypass-delay**：30-600 秒（默认 60）
- **重传次数**：1-10（默认 2）

### 本地用户级别
- **0-15**（15 = 管理员）
- 0 = 访客（无任何命令）
- 1-2 = 监控
- 3-14 = 配置级
- 15 = 最高（等同 enable）

### 密码复杂度（V200R022+）
- 至少 2 种字符（大写 / 小写 / 数字 / 特殊）
- 长度 ≥ 8
- 不能与用户名相同

---

## 十一、模式对照速查（统一 vs 传统）

| 项 | 统一模式（unified-mode）| 传统模式（common-mode）|
|---|---|---|
| 入口 | `authentication-profile` | 接口下 `dot1x enable` |
| 适用版本 | V200R022C10+ | V200R011C10 / 老配置 |
| EAP 默认 | eap（中继） | chap（终结）|
| free-rule | `free-rule-template` | 不支持 |
| 多接入组合 | dot1x + mac + portal 三合一 | 接口分别 enable |
| 推荐 | ✅ 生产部署 | ❌ 仅维护旧配置 |

---

## 十二、典型配置 6 步走（copy-paste 模板）

```bash
# === RADIUS 服务器模板 ===
radius-server template rad1
 radius-server authentication 10.23.100.200 1812
 radius-server accounting 10.23.100.200 1813
 radius-server shared-key cipher Huawei@RADIUS2024
 undo radius-server user-name domain-included
quit

# === AAA 方案 ===
aaa
 authentication-scheme auth1
  authentication-mode radius local
 authorization-scheme authz1
  authorization-mode hwtacacs local
 accounting-scheme acct1
  accounting-mode radius
  accounting start-fail online
 local-user admin privilege level 15
 local-user admin password irreversible-cipher Admin@Huawei2024
 local-user admin service-type telnet ssh terminal http
quit

# === 域 ===
domain huawei
 authentication-scheme auth1
 authorization-scheme authz1
 accounting-scheme acct1
 radius-server rad1
quit

# === 802.1X 接入模板 ===
dot1x-access-profile dot1x1
 dot1x authentication-method eap
quit

# === 认证模板 ===
authentication-profile authen1
 dot1x-access-profile dot1x1
 access-domain huawei
quit

# === 接口绑定 ===
interface range GigabitEthernet 0/0/1 to 0/0/24
 authentication-profile authen1
quit

save
```
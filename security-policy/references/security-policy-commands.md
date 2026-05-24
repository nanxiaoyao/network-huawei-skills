# USG 安全策略命令完整速查

**适用版本**: USG6000E V600R007C20+
**文档来源**: HUAWEI USG6000E V600R007C20 产品文档（cli/ 目录下 60+ 条相关命令）

---

## 一、视图与全局命令

| 命令 | 视图 | 说明 |
|------|------|------|
| `security-policy` | system | 进入安全策略视图 |
| `security-policy statistic enable` | policy-security | 全局开启策略命中统计 |
| `security-policy traffic statistic timer <seconds>` | policy-security | 流量统计定时器 |
| `security-policy log user-defined report policy <name>` | policy-security | 自定义日志报告 |
| `policy logging secpolicy` | policy-security | 全局策略日志开关 |
| `policy syslog rate-limit <rate>` | system | 策略 syslog 速率限制 |
| `policy configuration-verification enable` | system | 配置校验 |

---

## 二、规则视图命令（rule name 下）

### 2.1 匹配条件

| 命令 | 说明 | 取值 |
|------|------|------|
| `source-zone <zone>` | 源安全区域 | 已存在的 zone 名 |
| `destination-zone <zone>` | 目的安全区域 | 已存在的 zone 名 |
| `source-address <ip> <mask>` | 源 IPv4 地址 | 点分十进制 |
| `source-address <ipv6>` | 源 IPv6 地址 | 32 位十六进制 |
| `source-address address-set <name>` | 源地址集引用 | 已存在的地址集 |
| `source-address range <start-ip> <end-ip>` | 源地址范围 | 起止 IP |
| `destination-address <ip> <mask>` | 目的 IPv4 地址 | 点分十进制 |
| `destination-address address-set <name>` | 目的地址集引用 | 已存在的地址集 |
| `service <service-name>` | 预定义服务 | http/https/dns/ftp/ssh/telnet 等 |
| `service protocol tcp source-port <p> destination-port <p>` | 自定义 TCP 服务 | port 0-65535 |
| `service protocol udp source-port <p> destination-port <p>` | 自定义 UDP 服务 | port 0-65535 |
| `service protocol icmp` | ICMP 服务 | — |
| `application <app-name>` | 应用识别 | 应用库中的应用名 |
| `application category <cat>` | 应用类别 | 类别名 |
| `user <user-name>` | 用户 | 已存在的用户 |
| `user-group <group-name>` | 用户组 | 已存在的用户组 |
| `access-authentication` | 仅匹配已认证用户 | — |
| `time-range <range-name>` | 时间段 | 已存在的 time-range |
| `device-classification <type>` | 终端设备类型 | PC/手机/平板等 |

### 2.2 排除条件

| 命令 | 说明 |
|------|------|
| `source-address-exclude <ip> <mask>` | 排除源 IPv4 |
| `destination-address-exclude <ip> <mask>` | 排除目的 IPv4 |
| `service-exclude <service-name>` | 排除服务 |
| `service-exclude protocol tcp destination-port <p>` | 排除自定义服务 |

### 2.3 动作与处理

| 命令 | 说明 |
|------|------|
| `action permit` | 允许 |
| `action deny` | 拒绝 |
| `enable` | 启用规则（必须，新规则默认 disable） |
| `undo enable` | 禁用规则 |
| `description <text>` | 规则描述 |
| `profile <profile-name>` | 引用内容安全 profile（IPS/AV/URL 等） |
| `policy logging` | 命中时记录策略日志 |
| `session logging` | 命中时记录会话日志 |
| `traffic logging` | 命中时记录流量日志 |

### 2.4 高级匹配

| 命令 | 说明 |
|------|------|
| `public-ip destination match enable` | 用公网 IP 匹配目的地址（NAT 场景） |
| `nat64 security policy enable` | NAT64 流量匹配 |

---

## 三、规则操作命令

| 命令 | 说明 |
|------|------|
| `rule name <name>` | 创建或进入规则 |
| `undo rule name <name>` | 删除规则 |
| `rule move <name> { top \| bottom \| before <ref> \| after <ref> }` | 移动规则位置 |
| `rule copy <src> name <dst>` | 复制规则 |
| `rule rename <old> <new>` | 重命名规则 |

---

## 四、策略组命令

| 命令 | 说明 |
|------|------|
| `group name <group-name>` | 创建/进入策略组 |
| `parent-group <group-name>` | 规则归属父组（在 rule 视图下） |
| `group name <name> from <n> to <m>` | 调整组内规则范围 |
| `group move <name> { top \| bottom \| before <ref> \| after <ref> }` | 移动组位置 |
| `group rename <old> <new>` | 重命名组 |
| `undo group name <name>` | 删除组 |

---

## 五、默认动作

| 命令 | 说明 |
|------|------|
| `default action permit` | 默认允许（不推荐） |
| `default action deny` | 默认拒绝（生产推荐） |
| `default session logging` | 默认动作的会话日志 |
| `default policy logging` | 默认动作的策略日志 |
| `default traffic logging` | 默认动作的流量日志 |

---

## 六、查看命令（display）

| 命令 | 说明 |
|------|------|
| `display security-policy rule all` | 所有规则摘要 |
| `display security-policy rule all verbose` | 所有规则详情 |
| `display security-policy rule name <name>` | 指定规则详情 |
| `display security-policy rule source-zone <zone>` | 按源区域过滤 |
| `display security-policy rule destination-zone <zone>` | 按目的区域过滤 |
| `display security-policy rule source <ip>` | 按源 IP 过滤 |
| `display security-policy rule destination <ip>` | 按目的 IP 过滤 |
| `display security-policy rule protocol tcp destination-port 80` | 按五元组过滤 |
| `display security-policy rule \| include <regex>` | 正则过滤 |
| `display security-policy group` | 所有策略组 |
| `display security-policy group <name>` | 指定策略组 |
| `display security-policy statistic` | 命中统计 |
| `display policy default-action` | 默认动作 |

**多槽位平台**（USG6635E/6640E-K/6655E/6680E/6712E/6716E）支持：
```
display security-policy rule all slot <slot-id> cpu <cpu-id>
```

---

## 七、重置命令

| 命令 | 说明 |
|------|------|
| `reset security-policy counter` | 清除命中计数 |
| `reset security-policy statistic` | 清除统计 |

---

## 八、AAA 与认证联动

| 命令 | 说明 |
|------|------|
| `access-authentication` | 规则视图下，要求流量已通过认证 |
| `device-classification <type>` | 按设备类型匹配 |

---

## 九、配置完整示例（CLI）

```
system-view
sysname FW-01

# 创建安全区域（如未存在）
firewall zone trust
 set priority 85
 add interface GigabitEthernet 1/0/1
 quit
firewall zone untrust
 set priority 5
 add interface GigabitEthernet 1/0/2
 quit
firewall zone dmz
 set priority 50
 add interface GigabitEthernet 1/0/3
 quit

# 安全策略配置
security-policy
 # 默认动作：拒绝
 default action deny

 # 规则 1：允许内网上网
 rule name trust_to_untrust_internet
  source-zone trust
  destination-zone untrust
  source-address 192.168.1.0 255.255.255.0
  service http https dns
  action permit
  description "Allow LAN users to access Internet web"
  policy logging
  enable

 # 规则 2：允许外网访问 DMZ 的 Web 服务器
 rule name untrust_to_dmz_web
  source-zone untrust
  destination-zone dmz
  destination-address 10.1.1.100 255.255.255.255
  service http https
  action permit
  profile ips_default
  policy logging
  enable

 # 规则 3：阻断特定外部 IP
 rule name deny_blacklist
  source-zone untrust
  destination-zone trust dmz
  source-address address-set blacklist_ips
  action deny
  policy logging
  enable
 # 调整到首位
 rule move deny_blacklist top

return
save
```

---

## 十、参数取值速查

| 参数 | 取值范围 |
|------|---------|
| rule-name | 1-128 字符，区分大小写 |
| zone-name | 已创建的安全区域名 |
| ip-address | IPv4 点分十进制 / IPv6 |
| mask | 点分十进制掩码（255.255.255.0）或前缀长度（/24） |
| service-name | 预定义或自定义服务对象名 |
| port | 0-65535 |
| protocol-number | 0-255 |
| description | 1-127 字符 |
| profile-name | 已配置的 IPS/AV/URL 等 profile 名 |

---

## 十一、与 ACL/Traffic-Policy 区别

| 维度 | security-policy | acl | traffic-policy |
|------|----------------|-----|----------------|
| 作用 | 安全控制（允许/拒绝） | 流量匹配（被其他功能引用） | 流量带宽/优先级 |
| 视图 | `security-policy` | `acl name <name>` | `traffic-policy` |
| 命中后 | permit/deny/profile 检测 | 仅匹配，不动作 | 带宽限制/优先级标记 |
| USG 推荐 | 主要安全控制手段 | 配合其他模块使用 | QoS 场景 |

---

## 十二、文档定位（深挖时）

| 命令 | 文档路径 |
|------|---------|
| security-policy 入口 | `cli/security-policy.html` |
| 规则匹配命令 | `cli/*_secpolicy.html`（30+ 个） |
| display 命令 | `cli/display_security-policy.html` `cli/display_security-policy_group.html` |
| reset 命令 | `cli/reset_security-policy_counter.html` |
| CLI 配置案例 | `case_firewall/sec_case_policy_0000.html` 及子页 |
| Web 配置案例 | `admin/sec_admin_secpolicy_*_new.html`（注意 GB2312 编码） |

# USG NAT 命令完整速查

适用 USG6000E V600R007C20+
文档来源 cli/ 目录下 60+ NAT 相关命令

## 一 NAT 策略命令

| 命令 | 视图 | 说明 |
|------|------|------|
| nat-policy | system | 进入 NAT 策略视图 |
| rule name <name> | policy-nat | 创建/进入规则 |
| source-zone <zone> | rule | 源安全区域 |
| destination-zone <zone> | rule | 目的安全区域 |
| source-address <ip> mask <mask> | rule | 源地址 |
| source-address address-set <name> | rule | 源地址集 |
| destination-address <ip> mask <mask> | rule | 目的地址 |
| service <name> | rule | 服务 |
| action source-nat address-group <name> | rule | 地址池 NAT |
| action source-nat easy-ip | rule | 出接口 NAT |
| action no-nat | rule | 不做 NAT |
| time-range <name> | rule | 时间段 |
| enable | rule | 启用 |
| rule move <name> {top|bottom|before <ref>|after <ref>} | policy-nat | 调序 |
| rule copy <src> name <dst> | policy-nat | 复制 |
| rule rename <old> <new> | policy-nat | 重命名 |

## 二 地址池命令

| 命令 | 视图 | 说明 |
|------|------|------|
| nat address-group <name> [number] | system | 创建地址池 |
| section [section-id] <start-ip> <end-ip> | address-group | 地址段 |
| mode pat | address-group | NAPT 默认 |
| mode no-pat local | address-group | 本地 No-PAT |
| mode no-pat global | address-group | 全局 No-PAT |
| mode full-cone global | address-group | Full Cone NAT |
| route enable | address-group | 自动生成 UNR 路由 |
| nat-disable | address-group | 禁用地址池 |

## 三 NAT Server 命令

| 命令 | 说明 |
|------|------|
| nat server [name] protocol <proto> global <pub-ip> <pub-port> inside <pri-ip> <pri-port> | 基本 NAT Server |
| nat server [name] protocol <proto> global <pub-ip> inside <pri-ip> | 不指定端口 全端口转换 |
| nat server [name] zone <zone> ... | 指定 zone |
| nat server [name] global interface <if-name> ... | 出接口地址作为公网地址 |
| nat server [name] vpn-instance <vpn> ... | VPN 实例下 |
| nat server [name] ... no-reverse | 不做反向 server-map |
| nat server [name] ... unr-route | 生成 UNR 路由 |
| nat server [name] ... vrrp <vrid> | VRRP 联动 |

## 四 静态映射 一对一

| 命令 | 说明 |
|------|------|
| nat static enable | 启用静态 NAT |
| nat static global <global-ip> inside <inside-ip> [netmask <mask>] | 静态映射 |
| nat static protocol tcp global <gip> <gport> inside <iip> <iport> | 带端口静态映射 |

## 五 NAT64 / NAT46

| 命令 | 说明 |
|------|------|
| nat64 enable | 启用 NAT64 |
| nat64 prefix <ipv6-prefix> | NAT64 前缀 |
| nat64 static <ipv6> <ipv4> | NAT64 静态 |
| display nat64 all | 查看 NAT64 |
| display nat64 prefix | 查看前缀 |
| display nat64 static | 查看静态 |

## 六 显示命令 完整列表

| 命令 | 用途 |
|------|------|
| display nat-policy rule all | 所有 NAT 策略 |
| display nat-policy rule all slot <id> cpu <id> | 多槽位平台 |
| display nat-policy rule name <name> | 指定规则 |
| display nat-policy rule source-zone <zone> | 按源区域 |
| display nat-policy rule verbose source <ip> destination <ip> protocol tcp destination-port 80 | 五元组匹配 |
| display nat address-group [name] | 地址池配置 |
| display nat server | 所有 NAT Server |
| display nat server name <name> | 指定 NAT Server |
| display nat server global-ip <ip> | 按公网 IP |
| display nat server inside-ip <ip> | 按私网 IP |
| display nat server mib | MIB 信息 |
| display nat statistics | NAT 统计 |
| display nat_resource_usage_address-group | 地址池资源使用 |
| display nat_nopat_statistics | No-PAT 统计 |
| display nat_port_range | 端口范围 |
| display nat_static_mapping_global-ipv4 | 静态映射 公网视角 |
| display nat_static_mapping_inside-ipv4 | 静态映射 私网视角 |
| display nat_ip-detect | IP 探测 |
| display nat_port_block_syslog_configuration | 端口块日志 |
| display server-map | 反向 server-map 表 |
| display firewall session table verbose | NAT 会话详情 |

## 七 重置/清除

| 命令 | 说明 |
|------|------|
| reset nat-policy counter | 清所有 NAT 策略计数 |
| reset nat-policy counter rule name <name> | 清单条 |
| reset server-map | 清 server-map |
| reset nat_session | 清 NAT 会话 |

## 八 告警与日志

| 命令 | 说明 |
|------|------|
| nat alarm ip-pool port-number threshold <pct> | 端口使用率告警阈值 |
| nat alarm ip-pool port-number threshold trap enable | 启用 SNMP trap |
| nat alarm public-ip port-number threshold trap enable | 公网 IP 端口告警 |
| nat port block syslog enable | 启用端口块 syslog |
| nat port block syslog host <ip> | 日志服务器 |
| nat port block keepalive syslog enable | keepalive syslog |
| nat port_block_used_up_alarm_enable | 端口块用尽告警 |
| nat_user-table_used-up_alarm_enable | 用户表用尽告警 |
| nat statistics enable | 启用统计 |
| nat statistics interval <sec> | 统计周期 |
| nat discard logging enable | NAT 丢包日志 |

## 九 高级

| 命令 | 说明 |
|------|------|
| nat mode full_cone | Full Cone NAT |
| nat resource load-balance enable | 资源负载均衡 |
| nat gratuitous-arp send | 主动 ARP |
| nat port-block syslog multi-host-mode | 多主机模式 |
| nat tcp-checksum enable | TCP 校验和重算 |
| nat user_table_aging_time <sec> | 用户表老化 |
| nat dslite server | DS-Lite |
| nat_no-pat_global_alarm_ip-pool_threshold | No-PAT 全局告警 |

## 十 配置完整示例

### 内网到外网 NAPT + 外网到 DMZ NAT Server
system-view
sysname FW-01

# 地址池
nat address-group internet_pool 0
 mode pat
 section 0 202.1.1.10 202.1.1.20
 route enable
 quit

# NAT 策略 内网用户出网
nat-policy
 rule name lan_to_internet
  source-zone trust
  destination-zone untrust
  source-address 192.168.0.0 mask 16
  action source-nat address-group internet_pool
  enable
 quit

# NAT Server Web 服务器映射
nat server web_pub protocol tcp global 202.1.1.30 80 inside 10.1.1.100 80
nat server web_https protocol tcp global 202.1.1.30 443 inside 10.1.1.100 443
nat server ssh_pub protocol tcp global 202.1.1.30 22022 inside 10.1.1.100 22

# 配套安全策略
security-policy
 rule name lan_to_internet
  source-zone trust
  destination-zone untrust
  source-address 192.168.0.0 mask 16
  action permit
  enable
 rule name internet_to_dmz_web
  source-zone untrust
  destination-zone dmz
  destination-address 10.1.1.100 mask 32
  service http https
  action permit
  enable
 default action deny

return
save

## 十一 文档定位

| 主题 | 路径 |
|------|------|
| NAT 策略入口 | cli/nat-policy.html |
| 地址池 | cli/nat_address-group.html |
| NAT Server | cli/nat_server_policy.html |
| 静态映射 | cli/nat_static_mapping.html cli/nat_static_mapping_con.html |
| 显示命令 | cli/display_nat-policy.html cli/display_nat_server.html cli/display_nat_address-group.html |
| NAT64 | cli/display_nat64_all.html cli/display_nat64_prefix.html |
| CGN | cli_ddos/ 或 admin/sec_admin_cgn_*.html |

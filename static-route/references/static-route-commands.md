# 静态路由命令速查

适用 S 系列 V200R011C10+ ｜ CE 系列 V200R022C00+

## 一 IPv4 静态路由

| 命令 | 视图 | 说明 |
|---|---|---|
| ip route-static <net> <mask> <next-hop> | system | 指定下一跳 |
| ip route-static <net> <mask> <if> | system | 指定出接口 |
| ip route-static <net> <mask> <if> <next-hop> | system | 同时指定 |
| ip route-static <net> <mask> <nh> preference <1-255> | system | 优先级 默认 60 |
| ip route-static <net> <mask> <nh> tag <num> | system | 路由标签 |
| ip route-static <net> <mask> <nh> description <text> | system | 描述 |
| ip route-static <net> <mask> <nh> permanent | system | 永久 出接口 down 不删 |
| ip route-static <net> <mask> NULL0 | system | 黑洞路由 |
| ip route-static <net> <mask> <nh> track bfd-session <name> | system | BFD 联动 |
| ip route-static <net> <mask> <nh> track nqa <admin> <name> | system | NQA 联动 |
| ip route-static default-preference <1-255> | system | 改默认优先级 |

## 二 IPv6 静态路由

| 命令 | 视图 | 说明 |
|---|---|---|
| ipv6 | system | 启用 IPv6 |
| ipv6 route-static <net> <prefix> <next-hop> [<if>] | system | IPv6 静态 |
| ipv6 route-static <net> <prefix> <nh> preference <pref> | system | 优先级 |
| ipv6 route-static :: 0 <nh> | system | IPv6 默认 |
| display ipv6 routing-table | - | IPv6 路由表 |

## 三 BFD 配置

| 命令 | 视图 | 说明 |
|---|---|---|
| bfd | system | 启用 BFD 系统 |
| bfd <name> bind peer-ip <peer-ip> source-ip <src-ip> | system | 创建 BFD 会话 |
| bfd <name> bind peer-ip <peer-ip> interface <if> | system | 接口绑定 |
| discriminator local <num> | bfd-session | 本地标识 |
| discriminator remote <num> | bfd-session | 远端标识 |
| min-tx-interval <ms> | bfd-session | 发送间隔 默认 1000 |
| min-rx-interval <ms> | bfd-session | 接收间隔 默认 1000 |
| detect-multiplier <num> | bfd-session | 检测倍数 默认 3 |
| commit | bfd-session | 提交（关键 不写不生效）|
| display bfd session all | - | 所有 BFD 会话 |
| display bfd configuration all | - | BFD 配置 |
| display bfd statistics | - | BFD 统计 |

## 四 NQA 配置

| 命令 | 视图 | 说明 |
|---|---|---|
| nqa test-instance <admin> <name> | system | 创建 NQA 实例 |
| test-type { icmp \| tcp \| udp \| dns \| ftp \| http } | nqa | 测试类型 |
| destination-address ipv4 <ip> | nqa | 目标 IP |
| frequency <s> | nqa | 探测频率 |
| timeout <s> | nqa | 超时 |
| start now | nqa | 立即启动 |
| display nqa results | - | 结果 |

## 五 VPN 静态路由

| 命令 | 说明 |
|---|---|
| ip route-static vpn-instance <vpn> <net> <mask> <nh> | VPN 内静态 |
| ip route-static vpn-instance <vpn> <net> <mask> public <nh> | 引导出 VPN |

## 六 查看与诊断

```
display ip routing-table
display ip routing-table protocol static
display ip routing-table verbose
display ip routing-table <ip>
display ip routing-table <ip> longer-match
display ip routing-table count
display ip routing-table statistics
display ip routing-table time-range
display this | include route-static       # 查当前静态路由
```

## 七 路由优先级表 速查

| 协议 | 优先级 |
|---|---|
| Direct | 0 |
| OSPF | 10 |
| IS-IS Level1 | 15 |
| IS-IS Level2 | 18 |
| Static | 60 |
| RIP | 100 |
| OSPF ASE | 150 |
| BGP-External | 255 |
| BGP-Internal | 255 |

数值越小越优先

# OSPF 命令完整速查

适用 S 系列 V200R011C10+ ｜ CE 系列 V200R022C00+ ｜ USG6000E V600R007C20+

## 一 进程与区域

| 命令 | 视图 | 说明 |
|---|---|---|
| ospf <pid> [ router-id <rid> ] | system | 创建进程 1-65535 |
| ospf <pid> vpn-instance <name> | system | VPN 实例 |
| area <area-id> | ospf | 进入区域 支持十进制/点分 |
| network <ip> <wildcard> | area | 宣告网段 |
| undo network <ip> <wildcard> | area | 撤销 |
| vlink-peer <rid> | area | 虚链路 |
| vlink-peer <rid> [ hello <s> ] [ dead <s> ] | area | 虚链路参数 |
| undo ospf <pid> | system | 删除进程 |

## 二 接口参数

| 命令 | 视图 | 说明 |
|---|---|---|
| ospf dr-priority <0-255> | interface | DR 优先级 默认 1 0=不参与 |
| ospf cost <1-65535> | interface | 开销 |
| ospf network-type { p2p \| broadcast \| p2mp \| nbma } | interface | 网络类型 |
| ospf timer hello <1-65535> | interface | hello 间隔 默认 10s(P2P) / 30s(NBMA) |
| ospf timer dead <1-65535> | interface | dead 间隔 默认 40s/120s |
| ospf timer poll <1-65535> | interface | NBMA 轮询 |
| ospf mtu-enable | interface | DD 报文填充实际 MTU |
| ospf bfd enable | interface | 接口 BFD |
| ospf frr block | interface | 接口禁止 FRR |
| ospf authentication-mode simple <pass> | interface | 明文认证 |
| ospf authentication-mode md5 <id> <key> | interface | MD5 认证 |
| ospf authentication-mode hmac-sha256 <id> <key> | interface | SHA256 认证 |

## 三 区域类型

| 命令 | 视图 | 说明 |
|---|---|---|
| stub | area | Stub 区域 |
| stub no-summary | area | Stub 完全区域（ABR 端） |
| nssa | area | NSSA 区域 |
| nssa no-summary | area | NSSA 完全区域（ABR 端） |
| nssa default-route-advertise | area | NSSA ABR 下发默认路由 |
| nssa translator-always | area | NSSA 始终做 Type-7→Type-5 转换 |

## 四 路由控制

| 命令 | 视图 | 说明 |
|---|---|---|
| import-route <proto> [ type <1\|2> ] [ cost <n> ] [ tag <n> ] | ospf | 引入外部 |
| import-route limit <num> | ospf | 引入上限 |
| default-route-advertise [ always ] [ cost <n> ] [ type <1\|2> ] | ospf | 通告默认路由 |
| abr-summary <ip> <mask> [ not-advertise ] [ cost <n> ] | area | ABR 汇总 |
| asbr-summary <ip> <mask> [ not-advertise ] [ tag <n> ] | ospf | ASBR 汇总 |
| filter-policy <acl/name> import | ospf | 过滤接收 |
| filter-policy <acl/name> export [ <proto> ] | ospf | 过滤发布 |
| preference <num> | ospf | 优先级 默认 10 |
| maximum load-balancing <num> | ospf | 等价路由数 |

## 五 BFD 联动

| 命令 | 视图 | 说明 |
|---|---|---|
| bfd all-interfaces enable | ospf | 全接口 BFD |
| bfd all-interfaces min-tx-interval <ms> min-rx-interval <ms> detect-multiplier <num> | ospf | BFD 参数 |
| undo bfd all-interfaces enable | ospf | 关闭 |

## 六 GR 平滑重启

| 命令 | 视图 | 说明 |
|---|---|---|
| graceful-restart | ospf | 启用 GR |
| graceful-restart period <1-1800> | ospf | GR 周期（秒） |
| graceful-restart helper-enable | ospf | GR Helper |

## 七 IP FRR

| 命令 | 视图 | 说明 |
|---|---|---|
| frr | ospf | 启用 FRR |
| frr-policy route-policy <name> | ospf | FRR 策略 |
| loop-free-alternate | area | 区域内 LFA FRR |

## 八 查看

| 命令 | 说明 |
|---|---|
| display ospf peer brief | 邻居概要 |
| display ospf peer | 邻居详情 |
| display ospf routing | OSPF 路由 |
| display ospf lsdb | LSDB |
| display ospf interface | 接口信息 |
| display ospf interface Vlanif <vid> | 指定接口 |
| display ospf error | 错误统计 |
| display ospf abr-asbr | ABR/ASBR |
| display ospf bfd session all | BFD 会话 |
| display ospf graceful-restart | GR 状态 |
| display ip routing-table protocol ospf | 全局路由表 OSPF |
| display current-configuration | include ospf | 查看 OSPF 配置 |

## 九 重置

| 命令 | 说明 |
|---|---|
| reset ospf process | 重启所有 OSPF 进程 |
| reset ospf <pid> process | 重启指定进程 |
| reset ospf counters | 清统计 |

## 十 交换机 vs 防火墙 差异速查

| 项 | 交换机 | 防火墙 |
|---|---|---|
| 接口 | VLANIF | GE/10GE 物理口 |
| IP 配置 | interface Vlanif X → ip address | interface GE X → ip address |
| 前置条件 | VLAN 存在 + 物理口加入 VLAN | 接口加入安全区域 + 策略放通 |
| 默认 cost | 1（100M）/ 10（1G） | 1 |
| BFD 支持 | ✅ | ✅ |
| GR 支持 | ✅ | ✅ |
| FRR 支持 | ✅ | ✅ |

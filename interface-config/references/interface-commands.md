# 接口与链路聚合命令速查

适用 S 系列 V200R011C10+ ｜ CE 系列 V200R022C00+

## 一 物理接口基础

| 命令 | 视图 | 说明 |
|---|---|---|
| interface <type> <slot>/<sub>/<port> | system | 进入接口 |
| description <text> | interface | 描述 |
| shutdown / undo shutdown | interface | 关/开 |
| speed { 10 \| 100 \| 1000 \| 10000 \| auto } | interface | 速率 |
| duplex { full \| half \| auto } | interface | 双工 |
| negotiation { enable \| disable } | interface | 自协商 |
| mdi { auto \| across \| normal } | interface | MDI 交叉 |
| mtu <bytes> | interface | MTU 默认 1500 |
| jumboframe enable [<bytes>] | interface | 巨帧 |
| flow-control | interface | 流控 |
| port-security enable | interface | 端口安全 |

## 二 接口三层化与 IP

| 命令 | 说明 |
|---|---|
| undo portswitch | 转为三层口（部分款型支持） |
| portswitch | 转二层口 |
| ip address <ip> <mask> | 配 IP |
| ip address <ip> <mask> sub | 从 IP |
| ip address dhcp-alloc | DHCP 获取 |
| ipv6 enable | 启用 IPv6 |
| ipv6 address <ip> <prefix> | IPv6 地址 |

## 三 PoE 供电

| 命令 | 视图 | 说明 |
|---|---|---|
| poe enable | interface | 端口启 PoE |
| poe power max <mW> | interface | 最大功率 |
| poe priority { critical \| high \| low } | interface | 优先级 |
| poe legacy enable | interface | 兼容老设备 |
| poe pse-power-budget <W> | system | 系统总预算 |
| display poe interface | - | 端口状态 |
| display poe power | - | 系统功耗 |
| display poe power-budget | - | 预算分配 |

## 四 光模块诊断

| 命令 | 说明 |
|---|---|
| display interface <if> | 光模块功率会显示 |
| display interface phy-option | 光模块概览 |
| display transceiver verbose interface <if> | 详细：型号 厂商 RX/TX 功率 |
| display transceiver diagnose interface <if> | 诊断阈值 |

## 五 错包诊断

| 命令 | 说明 |
|---|---|
| display interface <if> | 看 errors/CRC/runts/giants/drops |
| clear counters interface <if> | 清接口计数 |
| display interface ethernet [brief] | 以太网概览 |
| reset counters interface <if> | 同 clear counters |

接口计数关键字段：
- **Input errors** 入向总错
- **CRC** 帧校验错 → 光模块/线缆问题
- **Runts** 小于 64 字节 → 物理层
- **Giants** 大于 MTU → MTU 不匹配
- **Drops** 丢包 → 速率 不够 或队列满

## 六 Eth-Trunk 创建

| 命令 | 视图 | 说明 |
|---|---|---|
| interface Eth-Trunk <id> | system | 创建/进入 |
| undo interface Eth-Trunk <id> | system | 删除 |
| mode { manual load-balance \| lacp-static } | trunk | 模式 默认手工 |
| description <text> | trunk | 描述 |
| eth-trunk <id> | interface | 接口加入 |
| undo eth-trunk | interface | 接口退出 |

## 七 LACP 参数

| 命令 | 视图 | 说明 |
|---|---|---|
| max active-linknumber <1-8> | trunk | 最大活动数 |
| min active-linknumber <1-8> | trunk | 最小活动数 |
| lacp preempt enable | trunk | 抢占开 |
| lacp preempt delay <s> | trunk | 抢占延时 0-180 |
| lacp timeout { fast \| slow } | trunk | LACP 超时 默认 slow=30s |
| lacp priority <num> | system | 系统优先级 默认 32768 |
| lacp priority <num> | interface | 接口优先级 默认 32768 |
| lacp system-id <mac> | system | 系统 ID |
| lacp mixed-rate link enable | trunk | 允许速率不一致成员 |

## 八 负载均衡

| 命令 | 视图 | 说明 |
|---|---|---|
| load-balance src-mac | trunk | 源 MAC |
| load-balance dst-mac | trunk | 目 MAC |
| load-balance src-dst-mac | trunk | 源目 MAC |
| load-balance src-ip | trunk | 源 IP |
| load-balance dst-ip | trunk | 目 IP |
| load-balance src-dst-ip | trunk | 源目 IP |
| load-balance src-dst-ip-l4port | trunk | 五元组 推荐 |
| load-balance enhanced profile <name> | trunk | 增强算法 |

## 九 查看

| 命令 | 说明 |
|---|---|
| display interface brief | 接口简表 |
| display interface <if> | 接口详情 |
| display interface description | 描述列表 |
| display ip interface brief | 三层接口 IP 简表 |
| display eth-trunk | 所有 trunk |
| display eth-trunk <id> | 单个 trunk |
| display eth-trunk <id> brief | 简要 |
| display lacp statistics eth-trunk <id> | LACP 报文统计 |
| display lacp statistics eth-trunk <id> interface <if> | 成员口 LACP |
| display trunkmembership eth-trunk <id> | 成员关系 |

## 十 接口范围操作

```
port-group group-member GigabitEthernet 0/0/1 to GigabitEthernet 0/0/24
 port link-type access
 port default vlan 10
 quit
```

## 十一 接口环回测试

```
loopback internal           # 内环（设备内）
loopback external           # 外环（需配光纤跳线/回环头）
undo loopback               # 关闭环回
```

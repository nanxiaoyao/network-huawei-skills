# 华为交换机 VLAN 命令完整速查

适用 S 系列 V200R011C10+ ｜ CE 系列 V200R022C00+

## 一 VLAN 创建与查看

| 命令 | 视图 | 说明 |
|---|---|---|
| vlan <vid> | system | 创建并进入 |
| vlan batch <start> [ to <end> ] | system | 批量创建 |
| undo vlan <vid> | system | 删除 |
| description <text> | vlan | VLAN 描述 |
| name <name> | vlan | VLAN 名称 |
| display vlan | - | 全部 VLAN |
| display vlan <vid> | - | 单个 VLAN 详情 |
| display vlan summary | - | VLAN 摘要 |
| display vlan statistics | - | VLAN 收发统计 |

## 二 接口模式

### Access
| 命令 | 说明 |
|---|---|
| port link-type access | 改为 access 模式 |
| port default vlan <vid> | 加入 VLAN |

### Trunk
| 命令 | 说明 |
|---|---|
| port link-type trunk | 改为 trunk |
| port trunk allow-pass vlan <list> | 放通 VLAN 列表 |
| port trunk allow-pass vlan all | 放通所有（慎用） |
| port trunk pvid vlan <vid> | trunk PVID（默认 1） |
| port trunk permit-pass vlan <list> | 仅允许指定 VLAN（互斥模式） |

### Hybrid
| 命令 | 说明 |
|---|---|
| port link-type hybrid | 改为 hybrid |
| port hybrid pvid vlan <vid> | PVID |
| port hybrid untagged vlan <list> | 出口剥 tag 的 VLAN |
| port hybrid tagged vlan <list> | 出口保留 tag 的 VLAN |

## 三 VLANIF 三层接口

| 命令 | 说明 |
|---|---|
| interface Vlanif <vid> | 创建/进入 VLANIF |
| ip address <ip> <mask> | IP |
| ip address dhcp-alloc | 动态获取 |
| description <text> | 描述 |
| shutdown / undo shutdown | 关 / 开 |
| display interface Vlanif <vid> | 状态 |

## 四 PVID

PVID = Port VLAN ID 一个接口最多一个 PVID

| 类型 | PVID 含义 |
|---|---|
| Access | 等于 access vlan |
| Trunk | 收 untag 报文打 PVID 发 PVID 报文剥 tag |
| Hybrid | 类似 trunk 但可单独配 untagged/tagged |

## 五 语音 VLAN

| 命令 | 说明 |
|---|---|
| voice-vlan <vid> enable | 接口启用 voice VLAN |
| voice-vlan mac-address <mac> mask <mask> | OUI MAC 学习 |
| voice-vlan mode { auto \| manual } | 自动/手动模式 |
| voice-vlan legacy enable | 兼容老电话 |
| voice-vlan 8021p <p> | CoS 优先级 |
| display voice-vlan oui | OUI 列表 |
| display voice-vlan status | 状态 |

## 六 管理 VLAN

| 命令 | 说明 |
|---|---|
| management-vlan <vid> | 设置管理 VLAN（CE 系列）|
| interface Vlanif <vid> + ip address + 配 telnet/SSH 用 | S 系列范式 |

## 七 隔离

| 命令 | 说明 |
|---|---|
| port-isolate enable group <id> | 端口加入隔离组 同组内二层隔离 |
| port-isolate mode { l2 \| all } | 隔离模式 |
| display port-isolate group <id> | 查看 |

## 八 Super-VLAN / Sub-VLAN

| 命令 | 说明 |
|---|---|
| vlan <super-vid> | 创建 super-vlan |
| aggregate-vlan | 标记为 super |
| access-vlan <sub-list> | 关联子 vlan |
| arp-proxy inter-sub-vlan-proxy enable | 子 VLAN 间 ARP 代理 |

## 九 MUX-VLAN

| 命令 | 说明 |
|---|---|
| vlan <vid> + mux-vlan | 主 VLAN |
| subordinate group <vid-list> | 互通组 |
| subordinate separate <vid-list> | 隔离组 |
| port mux-vlan enable | 接口启用 |

## 十 VLAN Mapping

| 命令 | 说明 |
|---|---|
| port vlan-mapping vlan <vid> map-vlan <new-vid> | 1:1 映射 |
| port vlan-mapping vlan <a> to <b> map-vlan <c> | N:1 映射 |

## 十一 GVRP（VLAN 动态学习）

| 命令 | 说明 |
|---|---|
| gvrp | 系统启用 GVRP |
| interface <if> + gvrp | 接口启用 |
| gvrp registration { normal \| fixed \| forbidden } | 注册模式 |

## 十二 显示与调试

```
display vlan
display port vlan
display interface Vlanif <vid>
display mac-address vlan <vid>
display l2-multicast-flow-statistics vlan <vid>
display this | include vlan        # 接口/全局视图下查 VLAN 配置
```

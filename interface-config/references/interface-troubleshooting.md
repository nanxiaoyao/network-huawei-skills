# 接口与链路聚合故障排查指南

适用 S 系列 V200R011C10+ ｜ CE 系列 V200R022C00+

## 一 排错总流程

```
接口异常
  |
  v
[1] display interface brief
  |
  ├─ Physical DOWN → 走分支 A 物理层
  ├─ Physical UP / Protocol DOWN → 走分支 B 协议层
  ├─ UP/UP 但有错包 → 走分支 C 错包
  └─ 聚合口异常 → 走分支 D Eth-Trunk
```

## 二 分支 A 接口物理 DOWN

### 排查
1. `display interface <if>` 看 status 显示 DOWN 或 Administratively DOWN
2. 物理：网线/光纤是否插好
3. 光模块：`display transceiver verbose interface <if>` 看 RX/TX 功率
4. 对端接口：是否 shutdown
5. 速率匹配：两端 speed 是否兼容（如本端 1000 强制 对端 100）

### 处理
- Administratively DOWN → `undo shutdown`
- 光功率异常（如 RX < -30dBm）→ 换光模块或光纤
- 速率不兼容 → 两端都开 auto 或都设相同固定值

## 三 分支 B 物理 UP 协议 DOWN

### 常见情况
1. 接口配了 VLAN 但 VLAN 内没有活动端口（VLANIF）
2. 三层口 IP 没配
3. 触发了协议保护（如 BPDU Guard）
4. Eth-Trunk 成员口 LACP 未协商成功

### 处理
- VLANIF down：检查 VLAN 内是否有 UP 的成员端口
- 协议保护：`display this | include guard` 看哪种保护被触发

## 四 分支 C 错包 CRC / Runts / Giants

### CRC 错（最常见）
**原因**：物理层问题 通常是线缆/光模块/接口本身
**排查**：
1. 换光模块（保留旧的对比）
2. 换光纤跳线
3. 换对端接口
4. 末端：`shutdown` + `undo shutdown` 重新协商

### Runts 错（小于 64 字节）
原因：物理层冲突 半双工模式问题
处理：检查双工设置 全双工设备不应有 Runts

### Giants 错（超过 MTU）
原因：两端 MTU 不一致 或 VLAN Tag 没考虑
处理：两端 mtu 调一致 加 VLAN Tag 时建议 +18

### Output drops
原因：发送队列满 出向带宽不足
处理：升级带宽 / 加聚合 / 优化 QoS

### Input drops
原因：接收处理不过来 / ACL 丢
处理：看 ACL / 看 CPU 占用

## 五 分支 D Eth-Trunk 异常

### 子分支 D1 整个 trunk DOWN

#### 症状
`display eth-trunk <id>` 显示 Trunk Down

#### 排查
1. **活动成员数** < min active-linknumber → trunk 整体 down
2. `display eth-trunk <id>` 看每个成员 status：
   - Selected：活动
   - Unselected：未选中（协商失败）
3. 看 Number of UP port in Trunk

#### 处理
- 调小 min active-linknumber
- 排查个体成员口问题

### 子分支 D2 部分成员 Unselected（LACP 不协商）

#### 排查
1. 两端模式一致？都 `mode lacp-static` 或都 `mode manual`
2. `display lacp statistics eth-trunk <id> interface <if>` 看 LACP 收发
3. PartnerKey 与本端 LacpKey 应一致
4. 速率/双工是否两端一致
5. 是否启用了 `lacp mixed-rate link enable`（允许不同速率）

#### 常见原因
- 一端 manual 一端 lacp → 永远不协商
- 成员口被加在不同 Eth-Trunk
- 速率不一致且没开 mixed-rate

### 子分支 D3 trunk UP 但流量集中在一条

#### 排查
- `display interface eth-trunk <id>` 看各成员口流量
- 看负载算法 `display this | include load-balance`

#### 处理
- 切换更细的算法 → `load-balance src-dst-ip-l4port`
- 流量本身就单流（如单个大文件 TCP 会话）→ 算法无法分散

## 六 PoE 不供电

### 排查
1. `display poe interface <if>` 看 Power Status
2. `display poe power` 看系统总功耗 是否超 budget
3. 终端协议匹配？802.3af（15W）/ at（30W）/ bt（90W）
4. 端口 `poe enable` 配了没

### 处理
- 总功耗超限 → 调端口优先级 关闭低优先级
- 老终端不识别 → `poe legacy enable`

## 七 一键收集

```
display interface brief
display interface <if>
display interface description
display ip interface brief
display eth-trunk
display eth-trunk <id>
display lacp statistics eth-trunk <id>
display transceiver verbose interface <if>
display poe interface
display poe power
display port vlan active
display this | include eth-trunk
display logbuffer | include INTERFACE
display logbuffer | include LACP
```

## 八 典型告警

| 日志关键字 | 含义 |
|---|---|
| IFNET_LINK_DOWN | 接口物理 down |
| IFNET_LINK_UP | 接口物理 up |
| OPS_OPT_INFO | 光模块插拔/状态 |
| LACP_PORT_INACTIVE | LACP 成员口非活动 |
| LACP_PARTNER_CHANGE | LACP 对端变化 |
| TRUNK_MEMBERPORT_UP/DOWN | 成员口状态变化 |
| ETHEROAM_LOCAL_LOOP | 接口环路 |

## 九 维护操作

### 接口重置
```
shutdown
undo shutdown
```

### 清接口计数
```
clear counters interface <if>
reset counters interface all
```

### 成员口安全替换
1. 先 `lacp priority 65535` 设接口低优先级
2. 等流量切走
3. `undo eth-trunk` 移出
4. 换硬件
5. 加回去

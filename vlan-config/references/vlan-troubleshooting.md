# VLAN 故障排查指南

适用 S 系列 V200R011C10+ ｜ CE 系列 V200R022C00+

## 一 总流程

```
VLAN 不通
  |
  v
[1] 同 VLAN 同交换机 不通?
  ├─ 是 → 走分支 A 端口配置
[2] 同 VLAN 跨交换机 不通?
  ├─ 是 → 走分支 B Trunk 链路
[3] 跨 VLAN 不通?
  ├─ 是 → 走分支 C VLANIF / 网关
[4] 部分 VLAN 不通?
  └─ 走分支 D VLAN 透传
```

## 二 分支 A 同 VLAN 同机不通

### 症状
两台 PC 接同一交换机 同 VLAN 不通

### 排查
1. `display port vlan` 看两端口是不是真的在同一 VLAN
2. `display vlan <vid>` 看 VLAN 是否存在 端口是否注册进来
3. `display mac-address vlan <vid>` 看 MAC 是否学到
4. `display interface <if>` 看接口 UP/UP
5. `display port-isolate group all` 端口是否被加入隔离组

### 常见原因
- Access 接口忘了 `port default vlan` → 接口在 VLAN 1
- 端口被加 `port-isolate` 隔离
- MAC 学习被关 `mac-address learning disable`
- 接口物理 down 但 admin up

## 三 分支 B 跨交换机 VLAN 不通

### 症状
两台交换机间 VLAN 跨不过去

### 排查
1. 两端 Trunk `display interface <if>` 看 type 为 trunk
2. `display port vlan active` 看 allow-pass 是否含目标 VLAN
3. 两端 PVID 是否一致（不同会导致 VLAN 1 异常）
4. `display mac-address vlan <vid>` 在两端都查 MAC 学习方向

### 常见原因
- Trunk 一端没把 VLAN 加 allow-pass
- 两端 PVID 不同 → VLAN 1 通 其他不通 或反之
- 中间链路被设成 access
- 中间过了 hybrid 但 tagged/untagged 配错

## 四 分支 C 跨 VLAN 不通 三层

### 症状
不同 VLAN 之间不通 终端能 ping 自己网关 ping 不通对端

### 排查
1. `display interface Vlanif <vid>` 看 protocol 是否 UP
2. `display vlan <vid>` 看是否有 active 端口（无则 VLANIF down）
3. `display ip routing-table` 看路由表是否有对端 VLAN 直连路由
4. 终端 PC 网关是否指向 VLANIF IP

### 常见原因
- VLAN 内无活动端口 → VLANIF 状态 down
- VLANIF IP 配错或没配
- 终端网关写错 IP
- 有 ACL `traffic-filter` 在 VLANIF 上拦截

## 五 分支 D 部分 VLAN 不通

### 症状
某些 VLAN 通 某些不通

### 排查
1. 一定是 Trunk allow-pass 差异 → `display port vlan active`
2. 或 hybrid 接口 tagged/untagged 没覆盖到该 VLAN

## 六 PVID 陷阱（最常见）

接口两端 PVID 不一致会出现：
- 两端 PVID 都设了 但不同
- 一端 untag 收报文打 PVID-A 转发到对端 → 对端 PVID-B 不识别 当 untag 处理 → 流量入错 VLAN

排查：两端都 `display interface <if> | include PVID`

## 七 一键收集

```
display vlan
display vlan summary
display port vlan
display port vlan active
display interface <if>
display interface Vlanif <vid>
display mac-address vlan <vid>
display ip routing-table
display port-isolate group all
display current-configuration interface <if>
```

## 八 常用调试

```
debug vlan event
debug vlan packet
terminal monitor
terminal debugging
```
> 用完 `undo debug vlan all` 关闭

## 九 典型案例

### 案例 1 终端报 IP 冲突
- 多个 VLAN 误打通 同网段 IP 重复
- 排查：`display arp` 看是否有重复 MAC

### 案例 2 Trunk 端口被错置 access
- 现象：跨交换机 VLAN 全断
- `display interface <if>` 看 link-type → 应为 trunk

### 案例 3 管理 VLAN 改坏自锁
- 改了 management-vlan 但忘了在管理口加入
- 应急：连 console 修正 `interface Vlanif <new-vid>` + IP

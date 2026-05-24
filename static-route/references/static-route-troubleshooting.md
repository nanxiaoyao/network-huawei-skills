# 静态路由故障排查指南

适用 S 系列 V200R011C10+ ｜ CE 系列 V200R022C00+

## 一 排错总流程

```
ping <对端IP> 不通
  |
  v
[1] display ip routing-table <对端IP>
  |
  ├─ 没有匹配路由 → 走分支 A
  └─ 有路由
       |
       v
   [2] ping <next-hop>
       |
       ├─ 不通 → 走分支 B 下一跳不可达
       └─ 通
            |
            v
        [3] 看对端是否有回程路由 → 走分支 C
```

## 二 分支 A 没有匹配路由

### 症状
`display ip routing-table <ip>` 显示 No matched routing entry

### 原因
1. 路由没配
2. 配了但被更优路由覆盖 → `display ip routing-table protocol static` 看是否真在
3. 下一跳不可达 → 静态路由被自动撤销
4. BFD 检测失败 → track 触发路由失效

### 处理
- `display this | include route-static` 看配置是否在
- `display bfd session all` 看 BFD 是否 DOWN
- `display nqa results` 看 NQA 是否失败

## 三 分支 B 下一跳不可达

### 症状
ping next-hop 不通

### 排查
1. `display interface <出接口>` 看接口 UP/UP
2. `display arp` 看是否能解析到下一跳 MAC
3. 物理链路 `display interface <if>` 看错包统计
4. 同网段：下一跳 IP 是否在本接口 IP 网段内

### 处理
- 接口 down → 物理排查
- 同网段：调 IP 配错
- ARP 学不到 → 看链路或对端

## 四 分支 C 对端无回程路由

### 症状
本端有路由 next-hop 通 但 ping 仍不通 traceroute 在对端断

### 排查
- 在对端设备 `display ip routing-table <本端IP>`
- 如对端是 PC：看 PC 网关是否正确

### 处理
- 双向都要配静态路由（or 跑动态路由）

## 五 浮动静态路由失效

### 症状
主链路 down 但备链路没接管

### 排查
1. `display ip routing-table protocol static` 看两条静态路由 优先级数值
2. 应：主优先级数值 < 备优先级数值
3. 反了 → 备链路反而比主优先
4. BFD 没绑或没 commit → 主链路即使 down 也不撤路由

## 六 BFD 不 UP

### 症状
`display bfd session all` 显示 DOWN 或 Down

### 排查
1. `commit` 命令执行了没？这是最常见原因
2. 两端 discriminator local/remote 是否对称（A 的 local = B 的 remote）
3. peer-ip / source-ip 互指是否正确
4. 中间链路是否有 ACL 拦 BFD（UDP 3784/4784）
5. 两端 min-tx/min-rx 是否兼容

### 处理
```
display bfd configuration all
display bfd statistics
debug bfd event           # 慎用 高负载下日志多
```

## 七 NQA 探测失败

### 症状
`display nqa results` 失败计数高

### 排查
1. 目标 IP 是否真实可达（手工 ping 测）
2. NQA 探测源接口选择是否正确
3. frequency 太短会导致探测密度高 timeout 短可能频繁失败
4. ACL 是否拦了 NQA 报文

## 八 静态路由配错出接口

### 症状
配了 `ip route-static <net> <mask> <eth-interface>` 后性能差或 ARP 异常

### 原因
以太网接口配静态路由 → 每个目的 IP 都要 ARP 学习 大量 ARP 请求

### 处理
改为 next-hop IP：`ip route-static <net> <mask> <next-hop-ip>`
只有点对点链路（如 PPP / Tunnel）适合用出接口

## 九 一键收集

```
display ip routing-table
display ip routing-table protocol static
display ip routing-table verbose
display this | include route-static
display bfd session all
display bfd configuration all
display nqa results
display arp
display interface brief
display ip interface brief
display logbuffer | include ROUTE
display logbuffer | include BFD
```

## 十 典型告警

| 日志关键字 | 含义 | 处置 |
|---|---|---|
| STATIC_ROUTE_DOWN | 静态路由失效 | 查 next-hop / BFD / NQA |
| BFD_CHANGE_SESS_STATE | BFD 状态变化 | 看是 UP→DOWN 还是反 |
| NQA_TEST_FAIL | NQA 探测失败 | 看目标 IP 与中间链路 |

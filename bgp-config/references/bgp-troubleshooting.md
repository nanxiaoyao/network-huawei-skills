# BGP 故障排查手册

## 一、邻居建立类故障

### 故障 1：邻居一直 Idle

**现象**
```
[~Switch] display bgp peer
  Peer            V    AS  MsgRcvd  MsgSent  OutQ  Up/Down       State
  10.1.1.2        4 65002        0        0     0 00:00:00       Idle
```

**排查步骤**
1. 检查 BGP 进程是否启动：`display bgp peer` 报错说明没启
2. 检查对端是否配置了本端 IP 作为邻居
3. 检查 AS 号是否对得上（EBGP 双向 AS 必须正确）
4. ACL/路由策略是否过滤了 TCP 179

**常见原因**
- 对端没配 `peer <本端IP> as-number`
- AS 号搞反（本端配成了对端 AS）

---

### 故障 2：邻居在 Connect / Active 之间反复跳

**现象**：状态频繁切换，永远到不了 Established

**排查步骤**
1. `ping <对端IP>` 看互通性
2. `display tcp status` 看 TCP 179 端口连接情况
3. 检查中间是否有防火墙阻断 TCP 179
4. 检查源接口配置：用 Loopback 时是否配 `connect-interface`

**关键命令**
```
display tcp status | include 179
display current-configuration | include peer
```

---

### 故障 3：用 Loopback 建邻居失败

**现象**：物理接口能 ping 通，Loopback 之间不通

**排查步骤**
1. 双方是否都有去对端 Loopback 的路由（静态/IGP）
2. 双方 BGP 配置中是否都加了 `peer <ip> connect-interface LoopBack0`
3. **EBGP** 用 Loopback 必须配 `ebgp-max-hop`（默认值 1，不够）

**正确配置**
```
[*A-bgp] peer 2.2.2.2 as-number 65002
[*A-bgp] peer 2.2.2.2 connect-interface LoopBack0
[*A-bgp] peer 2.2.2.2 ebgp-max-hop 2     # EBGP 必加，IBGP 不需要
```

---

### 故障 4：OpenSent / OpenConfirm 卡住

**现象**：能建 TCP，但卡在 Open 阶段

**排查方向**
- router-id 冲突（双方相同）
- MD5 认证密码不一致
- AS 号在 Open 报文里对不上（一方改过 AS 没复位）

**修复**
```
[*A-bgp] peer 2.2.2.2 password cipher Huawei@123    # 双方密码必须一致
reset bgp 2.2.2.2                                    # 重置邻居
```

---

## 二、路由通告类故障

### 故障 5：邻居 Established 但收不到路由

**现象**：邻居正常，`display bgp routing-table` 空或缺路由

**排查步骤**
1. 对端确认有该路由：`display bgp routing-table` 在对端执行
2. 对端确认通告了：`display bgp routing-table peer <本端IP> advertised-routes`
3. 本端确认在地址族内激活了邻居：`peer <ip> enable`
4. 本端是否被路由策略过滤：`display bgp routing-table peer <ip> received-routes`

**典型错误**
- 进了 `ipv4-family unicast` 但忘了 `peer xxx enable`
- 入方向路由策略 `deny` 了

---

### 故障 6：network 通告不生效

**原因**：BGP `network` 命令要求**本地路由表里必须有完全匹配的路由**

**示例**
```
network 192.168.10.0 24    # 本地必须有 192.168.10.0/24 的精确路由（直连/静态/IGP）
```
如果本地只有 192.168.10.0/25，则不会通告。

**解决方案**
- 配静态路由：`ip route-static 192.168.10.0 24 NULL0`
- 或用 `import-route` 引入

---

### 故障 7：IBGP 邻居收不到从其他 IBGP 学到的路由

**原因**：BGP 水平分割原则 —— IBGP 学到的路由**不会**传给其他 IBGP 邻居

**解决方案**
- **方案 A**：IBGP 全互联（小规模）
- **方案 B**：路由反射器（中大规模）
- **方案 C**：联盟（超大规模）

**反射器配置示例**
```
# RR 上配置（在 IBGP 邻居所在的地址族）
[*RR-bgp-af-ipv4] peer 1.1.1.1 reflect-client
[*RR-bgp-af-ipv4] peer 2.2.2.2 reflect-client
```

---

### 故障 8：IBGP 收到路由但下一跳不可达

**现象**：路由表里 BGP 路由状态是 `i`（invalid），原因是 next-hop 不可达

**原因**：IBGP 默认**不修改 next-hop**，next-hop 仍是 EBGP 邻居的地址，本端可能没到该地址的路由

**解决方案 1**：在边界路由器上对 IBGP 邻居配 `next-hop-local`
```
[*Border-bgp-af-ipv4] peer 2.2.2.2 next-hop-local
```

**解决方案 2**：把 EBGP 邻居网段引入 IGP

---

## 三、路由策略类故障

### 故障 9：路由策略不生效

**排查清单**
1. `display ip route-policy` 看策略是否存在
2. `display route-policy <name>` 看具体规则
3. 是否应用到正确方向（import / export）
4. 应用后是否 `reset bgp <ip> in/out` 触发刷新（路由策略不会自动重算）

**软复位（推荐，不断邻居）**
```
reset bgp 2.2.2.2 ipv4-unicast in
reset bgp 2.2.2.2 ipv4-unicast out
```

---

### 故障 10：路由频繁震荡

**现象**：`display bgp routing-table` 看到路由状态频繁变化，CPU 飙高

**应对**
1. **路由衰减（Dampening）**：让震荡路由"坐冷板凳"
```
[*Switch-bgp-af-ipv4] dampening
```

2. **BFD 联动**：链路故障毫秒级感知，避免假震荡
```
[*Switch-bgp] peer 2.2.2.2 bfd enable
```

3. **下一跳迭代抑制**（CE 默认开启）
```
[*Switch-bgp] nexthop recursive-lookup restrain
```

---

## 四、性能与资源类故障

### 故障 11：邻居数太多，CPU/内存高

**优化方向**
1. 启用对等体组（peer group）减少配置重复
2. 启用反射器减少 IBGP 全互联
3. 启用路由聚合：`aggregate <ip> <mask> detail-suppressed`
4. 入方向用 ip-prefix 过滤掉不需要的路由

---

### 故障 12：BGP 表非常大但实际只用一小部分

**优化**
1. 用 route-policy 入方向过滤
2. 与 ISP 协商只接收默认路由而不接全表
3. 接受全表时考虑设备规格（百万级 BGP 表需要中高端设备）

---

## 五、CE 平台特有问题

### 故障 13：改了配置不生效

**原因**：CE V200R022+ 是两阶段提交

**确认方法**：提示符 `*` 表示有未提交的配置
```
[*Switch-bgp]    ← 星号表示未提交
[~Switch-bgp]    ← 波浪号表示已提交
```

**修复**
```
[*Switch-bgp] commit
[~Switch-bgp]
```

---

### 故障 14：EVPN 路由不收

**排查**
1. 是否进了 `l2vpn-family evpn` 地址族
2. 是否 `peer <ip> enable` 激活
3. 是否 `peer <ip> advertise-ext-community`（EVPN 重度依赖扩展团体）
4. VPN 实例 RT 是否配置正确

---

## 六、应急复位命令

```bash
# 软复位（推荐，不断邻居）
reset bgp <ip> ipv4-unicast in
reset bgp <ip> ipv4-unicast out

# 硬复位（断开 TCP 重建，影响业务）
reset bgp <ip>
reset bgp all

# 重置所有 EBGP/IBGP
reset bgp external
reset bgp internal
```

⚠️ 生产环境优先用软复位，硬复位会导致路由短暂丢失。

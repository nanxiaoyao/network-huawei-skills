# BGP 典型配置场景

> 来源：华为 CE V200R022 + USG6000E V600 官方文档案例库

---

## 场景 1：EBGP + IBGP 基础组网（最常见）

### 拓扑
```
   AS65001              AS65002
+---------+           +---------+
| SwitchA |---EBGP----| SwitchB |
+---------+           +---------+
                          |
                  IBGP 全互联
                  ┌───────┼───────┐
                          |
                      +---------+
                      | SwitchC |
                      +---------+
                          |
                      +---------+
                      | SwitchD |
                      +---------+
```

### SwitchA 配置（AS65001）
```
system-view
sysname SwitchA
bgp 65001
 router-id 1.1.1.1
 peer 10.1.1.2 as-number 65002
 ipv4-family unicast
  peer 10.1.1.2 enable
  network 172.16.1.0 24
 commit
```

### SwitchB 配置（AS65002 边界，承担 EBGP+IBGP 双重身份）
```
system-view
sysname SwitchB
bgp 65002
 router-id 2.2.2.2
 # EBGP 邻居
 peer 10.1.1.1 as-number 65001
 # IBGP 邻居
 peer 3.3.3.3 as-number 65002
 peer 3.3.3.3 connect-interface LoopBack0
 peer 4.4.4.4 as-number 65002
 peer 4.4.4.4 connect-interface LoopBack0
 ipv4-family unicast
  peer 10.1.1.1 enable
  peer 3.3.3.3 enable
  peer 3.3.3.3 next-hop-local       # 关键！否则 C/D 收到的路由 next-hop 不可达
  peer 4.4.4.4 enable
  peer 4.4.4.4 next-hop-local
 commit
```

### SwitchC / SwitchD 配置（纯 IBGP）
```
bgp 65002
 router-id 3.3.3.3
 peer 2.2.2.2 as-number 65002
 peer 2.2.2.2 connect-interface LoopBack0
 peer 4.4.4.4 as-number 65002
 peer 4.4.4.4 connect-interface LoopBack0
 ipv4-family unicast
  peer 2.2.2.2 enable
  peer 4.4.4.4 enable
 commit
```

### 验证
```
display bgp peer
display bgp routing-table
display bgp routing-table peer 10.1.1.1 received-routes
```

---

## 场景 2：路由反射器（替代 IBGP 全互联）

### 拓扑
```
        SwitchB (RR)
       /    |    \
  IBGP/  IBGP|  IBGP\
     /      |       \
SwitchC  SwitchD  SwitchE
(Client) (Client) (Client)
```

### RR (SwitchB) 配置
```
bgp 65002
 router-id 2.2.2.2
 peer 3.3.3.3 as-number 65002
 peer 3.3.3.3 connect-interface LoopBack0
 peer 4.4.4.4 as-number 65002
 peer 4.4.4.4 connect-interface LoopBack0
 peer 5.5.5.5 as-number 65002
 peer 5.5.5.5 connect-interface LoopBack0
 ipv4-family unicast
  peer 3.3.3.3 enable
  peer 3.3.3.3 reflect-client       # 关键！把 C 设为反射客户端
  peer 4.4.4.4 enable
  peer 4.4.4.4 reflect-client
  peer 5.5.5.5 enable
  peer 5.5.5.5 reflect-client
  reflector cluster-id 1            # 集群 ID
 commit
```

### Client (SwitchC) 配置 —— 只跟 RR 建邻居
```
bgp 65002
 router-id 3.3.3.3
 peer 2.2.2.2 as-number 65002
 peer 2.2.2.2 connect-interface LoopBack0
 ipv4-family unicast
  peer 2.2.2.2 enable
 commit
```

⚠️ Client 之间**不需要**互建邻居 —— 这就是 RR 的核心价值。

---

## 场景 3：USG 防火墙双 ISP 接入

### 拓扑
```
              电信 AS4134
            /  EBGP
[USG6000E]──────────┐
   AS65100          │ 双 ISP 出口
            \       │
              联通 AS9929
                 EBGP
```

### USG 配置
```
system-view
sysname USG
bgp 65100
 router-id 1.1.1.1
 # 电信邻居
 peer 100.1.1.1 as-number 4134
 peer 100.1.1.1 description "China-Telecom"
 # 联通邻居
 peer 200.1.1.1 as-number 9929
 peer 200.1.1.1 description "China-Unicom"
 ipv4-family unicast
  peer 100.1.1.1 enable
  peer 200.1.1.1 enable
  # 通告本地公网段
  network 202.100.10.0 24
  # 入方向路由策略：根据目的选优 ISP
  peer 100.1.1.1 route-policy TELECOM-IN import
  peer 200.1.1.1 route-policy UNICOM-IN import
quit

# 路由策略：电信进来的路由设高 local-preference
route-policy TELECOM-IN permit node 10
 apply local-preference 200

route-policy UNICOM-IN permit node 10
 apply local-preference 100
```

### 关键点
- 双 ISP 各自独立 EBGP
- 用 `local-preference` 控制出方向选路（高优先级走电信）
- 用 `as-path prepend` 控制入方向选路（让对方"看着"我远）
- 防火墙安全策略必须放行 TCP 179

---

## 场景 4：VXLAN EVPN 底层（CE 数据中心标配）

### 拓扑
```
        Spine1 (RR)        Spine2 (RR)
        /     \             /     \
     IBGP   IBGP         IBGP   IBGP
       /       \         /       \
   Leaf1    Leaf2    Leaf3    Leaf4
   (VTEP)   (VTEP)   (VTEP)   (VTEP)
```

### Spine (RR) 配置 —— 启用 EVPN 地址族
```
bgp 65000
 router-id 10.0.0.1
 peer 10.1.1.1 as-number 65000
 peer 10.1.1.1 connect-interface LoopBack0
 peer 10.1.1.2 as-number 65000
 peer 10.1.1.2 connect-interface LoopBack0
 # ... 其他 Leaf
 
 # EVPN 地址族
 l2vpn-family evpn
  peer 10.1.1.1 enable
  peer 10.1.1.1 reflect-client
  peer 10.1.1.1 advertise-ext-community     # EVPN 必须通告扩展团体
  peer 10.1.1.2 enable
  peer 10.1.1.2 reflect-client
  peer 10.1.1.2 advertise-ext-community
  undo policy vpn-target                     # 关闭 RT 过滤（实验环境）
 commit
```

### Leaf (VTEP) 配置
```
bgp 65000
 router-id 10.1.1.1
 peer 10.0.0.1 as-number 65000
 peer 10.0.0.1 connect-interface LoopBack0
 peer 10.0.0.2 as-number 65000
 peer 10.0.0.2 connect-interface LoopBack0
 
 l2vpn-family evpn
  peer 10.0.0.1 enable
  peer 10.0.0.1 advertise-ext-community
  peer 10.0.0.2 enable
  peer 10.0.0.2 advertise-ext-community
 commit
```

### 验证
```
display bgp evpn peer
display bgp evpn all routing-table
display vxlan tunnel
```

---

## 场景 5：BGP + BFD 联动快速收敛

### 应用场景
链路故障要求毫秒级感知（金融、视频会议等）

### 配置
```
# 启用全局 BFD
system-view
bfd

# 在 BGP 邻居上启用 BFD
bgp 65001
 peer 10.1.1.2 as-number 65002
 peer 10.1.1.2 bfd enable
 peer 10.1.1.2 bfd min-tx-interval 100 min-rx-interval 100 detect-multiplier 3
 # 100ms × 3 = 300ms 内感知链路故障
 commit
```

### 验证
```
display bfd session all
display bgp peer 10.1.1.2 verbose | include BFD
```

---

## 场景 6：路由聚合（减少邻居路由表压力）

### 需求
本地有 192.168.0.0/24 ~ 192.168.7.0/24 共 8 条路由，希望对外只通告 192.168.0.0/21

### 配置
```
bgp 65001
 ipv4-family unicast
  # 通告聚合路由，抑制明细
  aggregate 192.168.0.0 21 detail-suppressed
  # 或允许明细也通告
  # aggregate 192.168.0.0 21
 commit
```

### 验证
```
display bgp routing-table 192.168.0.0 21
```

聚合后路由的 AS-Path 会变成 `<AS-SET>`，包含被聚合明细的所有 AS-Path 信息。

---

## 引用案例索引（CHM 来源）

| 本文档场景 | CHM 案例编号 |
| :--- | :--- |
| 场景 1 | `dc_cfg_bgp_0058`（配置 BGP 的基本示例） |
| 场景 2 | `dc_cfg_bgp_0061`（配置 BGP 路由反射器示例） |
| 场景 3 | USG `sec_admin_router_bgp_0022~0028`（建立 BGP 邻居系列） |
| 场景 4 | `dc_dc_cfgcase_vxlan_0001~0017`（VXLAN EVPN 系列） |
| 场景 5 | `dc_cfg_bgp_0066`（配置 BGP 与 BFD 联动示例） |
| 场景 6 | `dc_cfg_bgp_0060`（配置 BGP 负载分担和 MED 属性示例） |

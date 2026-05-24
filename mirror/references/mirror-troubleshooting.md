# 镜像故障排查指南

适用 S 系列 V200R011C10+ ｜ CE 系列 V200R022C00+

## 一 排错总流程

```
抓不到镜像流量
  |
  v
[1] display observe-port → 观察口在不在
  |
[2] display port-mirroring → 源接口启用了没
  |
[3] 观察口物理 UP？抓包电脑识别接口了吗
  |
[4] 源接口有流量？display interface 看 packets
  |
[5] 远程镜像？检查中间设备 VLAN 透传
  |
[6] 流镜像？看 ACL 是否命中（display acl <num>）
```

## 二 常见症状

### A 完全抓不到任何包

#### 排查
1. `display observe-port` 配了没
2. `display port-mirroring` 看源接口列表
3. 抓包电脑：网卡是否启用混杂模式 Wireshark/tcpdump 启动了没
4. 观察口 `display interface <if>` 看 packets in/out 是否增长

#### 常见原因
- 观察口接错了接口
- 抓包电脑网卡设了 VLAN 但镜像出来的是 untag
- 观察口 admin DOWN

### B 抓到部分流量

#### 排查
1. 镜像方向 inbound/outbound/both 是否符合预期
2. 观察口被拥塞？`display interface <if>` 看 output drops
3. 是否配了截断 truncation
4. 流镜像 ACL 是否够覆盖

#### 处理
- both → 入出都抓 单方向少抓一半
- 观察口拥塞 → 升级带宽或限源流量 / 加采样
- 改 ACL 扩大匹配范围

### C 抓到无关流量

#### 原因
- 观察口被加了业务 → 收到非镜像流量
- 镜像 VLAN 被业务用了 → 业务流量也进观察口

#### 处理
- 观察口独占 不加 VLAN 不下其他配置
- 镜像 VLAN 独立 不分配给业务

### D 远程镜像 远端收不到

#### 排查
1. 镜像 VLAN 在源 SW 上配了没 `display vlan <vid>`
2. 中间所有 SW 是否在 trunk 上 allow-pass 镜像 VLAN
3. 目的 SW 是否把镜像 VLAN 关联到抓包接口
4. 镜像 VLAN 是否被禁 MAC 学习（推荐禁 但不影响抓包）
5. 中间是否有 STP block 阻断了镜像 VLAN

#### 处理
- 所有 trunk 链路：`port trunk allow-pass vlan <镜像VID>`
- 目的 SW：`port default vlan <镜像VID>` 给抓包口

### E 流镜像 ACL 不匹配

#### 排查
1. `display acl <num>` 看规则
2. `display traffic-policy statistics interface <if>` 看 match 计数
3. 测试流量是不是真符合 ACL（IP/端口/协议）

#### 处理
- ACL 写错（如目的端口写成 source port）
- 顺序问题 用 step 命令调
- 用 `traffic-policy statistics` 验证命中

## 三 观察口拥塞调优

### 症状
观察口 output drops 高 抓包不完整

### 处理
1. **采样**：`port-mirroring to observe-port 1 inbound mirror-rate 10`（每 10 个抓 1 个）
2. **截断**：`observe-port 1 truncation 128` 只抓前 128 字节（适合统计 不适合内容分析）
3. **限源**：用流镜像 + ACL 只抓关心的流
4. **升带宽**：观察口接更高速口（如 10GE 抓千兆口的）

## 四 一键收集

```
display observe-port
display port-mirroring
display traffic-policy interface
display traffic-policy statistics interface <if>
display traffic classifier user-defined
display traffic behavior user-defined
display acl all
display interface <observe-port>
display interface <source-port>
display vlan <镜像VID>
display port vlan active
display this | include mirror
display this | include observe
```

## 五 典型场景速查

| 场景 | 配置要点 |
|---|---|
| 单交换机抓包某接口 | observe-port + port-mirroring inbound/outbound |
| 跨机抓包 | RSPAN：镜像 VLAN + 中间 trunk 透传 + 目的口加入镜像 VLAN |
| 抓 HTTP 流量 | 流镜像 + ACL `permit tcp destination-port eq 80` |
| 抓某用户流量 | 流镜像 + ACL `permit ip source <user-ip>` |
| 接 IDS | 端口镜像 inbound/both 到 IDS 接口 |

## 六 维护操作

### 临时关镜像
```
interface GigabitEthernet 0/0/1
 undo port-mirroring to observe-port 1
```

### 清空所有镜像
```
undo observe-port 1
# 所有引用此观察口的镜像配置自动失效
```

### 修改观察口
先 `undo` 再重配（不支持在线改）

## 七 抓包工具配合

| 工具 | 用途 |
|---|---|
| Wireshark | Windows/Linux 桌面抓包 |
| tcpdump | Linux 命令行抓包 |
| NetScout | 专业流量分析仪 |
| 科来 / 天旦 | 国产流量分析 |

抓包电脑提前：
- 网卡设混杂模式
- 关闭防火墙（防丢包）
- 准备足够磁盘（高带宽流量瞬间塞满）

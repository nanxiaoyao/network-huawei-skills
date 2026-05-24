# USG IPSec VPN 详细排错指南

适用 USG6000E V600R007C20+

## 一 排错总流程

```
流量不通
   |
   v
[1] 检查 IKE SA  → display ike sa
   |
   ├─ 没有 SA   → 第一阶段失败 → 检查 IKE 配置与策略
   |
   └─ 有 SA
       |
       v
[2] 检查 IPSec SA → display ipsec sa brief
       |
       ├─ 没有 SA → 第二阶段失败 → 检查 IPSec 配置/ACL
       |
       └─ 有 SA
           |
           v
[3] 检查流量是否进入隧道 → display ipsec statistics
       |
       ├─ 计数不增 → ACL 未命中 / 路由问题
       |
       └─ 计数增加但业务不通 → 安全策略 / NAT / 远端问题
```

## 二 第一阶段 IKE 协商失败

### 症状
display ike sa 看不到对应 peer 的 SA

### 抓包定位
capture-packet interface <untrust-if> destination-port 500 file-name ike.pcap

打开 ike.pcap 看：
- 本端发出去了吗？没发 → 路由或 ACL 没匹配
- 对端回应吗？没回 → 对端配置或路径问题
- 协商到哪一步失败？

### 常见原因

| 现象 | 原因 | 修复 |
|------|------|------|
| 本地完全没有 IKE 流量 | 没有触发 SA | 加流量触发 ping -a local-ip remote-ip |
| 本地发包但对端无回应 | 安全策略未放通 local-untrust | 加 IKE 协商策略 |
| 对端无回应 | 对端 IP 不可达 | ping 对端公网 IP |
| 协商到一半失败 | IKE 提议不一致 | 两端 ike proposal 完全对齐 |
| Authentication failed | 预共享密钥不一致 | 重新设 pre-shared-key |
| ID mismatch | local-id/remote-id 不匹配 | 检查 id-type 和值 |
| Mode mismatch | 主模式/野蛮模式不一致 | exchange-mode 两端一致 |
| Version mismatch | IKEv1 vs IKEv2 | version 两端一致 |
| NAT-T 失败 | 中间有 NAT 未配置 | ike peer 下 nat-traversal |

### 调试命令
terminal monitor
terminal debugging
debugging ike all
观察输出找具体协商失败原因
完成后立即 undo debugging all

## 三 第二阶段 IPSec SA 协商失败

### 症状
display ike sa 看到 IKE SA 正常 但 display ipsec sa 没有

### 常见原因

| 现象 | 原因 | 修复 |
|------|------|------|
| IPSec proposal 不匹配 | 算法配置不同 | esp/ah encryption/authentication 两端一致 |
| ACL 不匹配 | 待加密流不一致 | 双向镜像 源目对调 |
| PFS 配置不一致 | 一端启用一端没启用 | pfs 配置一致 |
| 封装模式不一致 | tunnel vs transport | encapsulation-mode 一致 |
| SA 寿命问题 | 重协商时机异常 | sa duration 合理设置 |
| 路由不通 | 加密后报文到不了对端 | 检查 untrust 路由 |

### 排错命令
display ipsec error-info       看错误统计
display ipsec statistics       看协商失败次数
debugging ipsec error          看具体错误

## 四 隧道 UP 但流量不通

### 症状
display ike sa / display ipsec sa 都正常 但 ping 不通

### 排错步骤

1 测试时必须用本端内网接口 IP 触发
ping -a <local-lan-ip> <remote-lan-ip>
否则源地址用公网 IP 不匹配 ACL 不进隧道

2 检查 ACL 命中
display acl <acl-number>
看 rule 后面的 hit counts 是否增长

3 检查 IPSec 统计
display ipsec sa policy <name>
看 inbound/outbound 报文数是否增加

4 检查安全策略
trust ↔ untrust 双向放通 lan-to-lan 流量
注意 USG 的 trust ↔ trust 默认是允许的 但 trust ↔ untrust 默认拒绝

5 检查 NAT
display nat-policy rule all
display firewall session table source <local-lan-ip>
如果流量被 NAT 转换了 ACL 不再匹配
解决 在 NAT 策略前加 no-nat 规则

nat-policy
 rule name no_nat_ipsec
  source-zone trust
  destination-zone untrust
  source-address 10.1.1.0 mask 24
  destination-address 10.1.2.0 mask 24
  action no-nat
  enable
 rule move no_nat_ipsec top

6 检查路由
远端网段应该有路由
可手动配 或启用 reverse-route enable 自动生成

ipsec policy <name> <seq>
 reverse-route enable
 reverse-route preference 60

## 五 NAT 穿越场景

### 症状
本端在 NAT 设备后面 IKE 协商不上

### 配置要点

本端
ike peer <name>
 nat-traversal

中间 NAT 设备
- USG 自己做 NAT 不影响 IPSec
- 其他 NAT 设备需要保留 UDP 4500 端口

对端安全策略
rule name ike_nat_in
 source-zone untrust
 destination-zone local
 service esp
 service protocol udp destination-port 500
 service protocol udp destination-port 4500
 action permit

### 验证 NAT-T 生效
display ike sa peer <ip> verbose
看输出有 NAT detected: YES 或 NAT-T: ON

## 六 智能选路场景

### 症状
主链路故障 不切换到备用

### 检查
display ipsec smart-link profile <name>
看 Link 状态 损耗 时延

### 调优
ipsec smart-link profile <name>
 link-quality-detection interval 1 number 10
 link-quality-threshold loss 30
 link-quality-threshold delay 500
 auto-switch cycles 3
 auto-switch preempt enable delay 60

## 七 性能问题

### 症状
IPSec 隧道带宽低 CPU 高

### 检查
display cpu-usage           CPU 使用率
display ipsec statistics    加解密统计
display ipsec sa            看是否使用硬件加速

### 优化
- 选择硬件加速算法 AES vs 3DES 等
- 调整 MTU ipsec negotiate-mtu 1400
- 启用 ipsec fragmentation ignore df-bit
- 升级 ESP 算法到 AES-GCM 性能更好

## 八 巡检命令

| 命令 | 关注点 |
|------|--------|
| display ike sa | SA 状态都应该是 RD\|ST |
| display ipsec sa brief | 双向 SA 都存在 |
| display ipsec statistics | 错误计数不增长 |
| display ipsec error-info | 没有大量错误 |
| display ipsec sa policy <name> | inbound/outbound 都有流量 |

## 九 健康判定

| 指标 | 健康 | 警告 | 异常 |
|------|------|------|------|
| IKE SA 数 | 与配置 peer 数一致 | 少 1-2 个 | 大量缺失 |
| IPSec SA 数 | 每隧道双向各 1 | 单向缺失 | 完全没有 |
| 协商失败率 | <1% | 1-5% | >5% |
| 加密 CPU 占用 | <50% | 50-80% | >80% |
| 隧道抖动 | 无 | 偶发 | 频繁重协商 |

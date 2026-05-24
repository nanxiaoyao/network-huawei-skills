# USG 攻击防范 故障排查与调优指南

适用 USG6000E V600R007C20+

## 一 排错总流程

```
怀疑被攻击 / 防御异常
  |
  v
[1] 看统计 → display anti-ddos statistics
  |
  ├─ 有攻击计数  → 攻击识别到了
  |   ├─ 业务正常 → 观察即可 调优阈值
  |   └─ 业务异常 → 可能误杀 → 走分支 A
  |
  └─ 无攻击计数  → 攻击没识别
      ├─ flow-statistic 没开 → 走分支 B
      └─ 阈值太高 → 走分支 C
```

## 二 分支 A 误杀 被防御挡了正常业务

### 症状
业务断流 但 display anti-ddos 显示有攻击 看黑名单有内网 IP

### 定位
1. `display firewall blacklist item` 查黑名单 找到被误判 IP
2. `display anti-ddos abnormal source-ip` 看异常源 IP 列表
3. 对比日志 时间线 `display logbuffer | include ANTI-DDOS`

### 处理
1. 紧急放通：`undo firewall blacklist item source-ip <ip>`
2. 调阈值：提高 alert-rate / alert-speed 3-5 倍
3. 白名单：配置免检 ACL `anti-ddos source-ip <ip> exempt`
4. URPF 误杀：改 strict 为 loose 或加 allow-default-route

### 调优公式
```
alert-rate (pps) = 业务峰值 × 3
alert-speed (kbps) = 业务带宽峰值 × 3
```
先观察 1-2 周基线学习结果 再调

## 三 分支 B flow-statistic 没开

### 症状
所有 anti-ddos statistics 为 0 但链路带宽已被打满

### 处理
1. 在攻击入口接口 `anti-ddos flow-statistic enable`
2. 开启后需等 1-2 分钟统计生效
3. 然后 `display anti-ddos statistics` 应能看到计数

## 四 分支 C 阈值太高没触发

### 症状
流量已异常 但防御没动作 display 显示低于 alert-rate

### 处理
1. `display anti-ddos baseline-learn information` 看基线学习结果
2. 用基线值 ×2 或 ×3 作为新 alert-rate
3. 或临时降低：`anti-ddos syn-flood defend alert-rate <new-pps>`

## 五 URPF 丢包排查

### 症状
合法流量被丢 部分源 IP ping/traceroute 不通

### 定位
1. 接口 `display ip urpf` 看 URPF 模式和丢弃计数
2. `display acl <num>` 看 URPF 绑定的白名单 ACL
3. 抓包 `capture-packet interface <if> file-name urpf.pcap`

### 处理
- 不对称路由场景 → 改 loose 或 allow-default-route
- 已知合法源 → 加白名单 ACL 绑到 urpf
- `ipv6 urpf strict` 在多出口场景极易误杀 → 改 loose

## 六 HTTP-Flood 在 CDN/反向代理后失效

### 症状
源认证总是认证代理 IP 而非真实客户端 → 所有流量被限

### 处理
1. 改用 advanced 或 extreme 模式
2. 配置 X-Forwarded-For 解析
3. 或白名单代理 IP `anti-ddos source-ip <proxy-ip> exempt`

## 七 SACG 联动故障

### 症状
终端准入不生效 用户放行/阻断不符合预期

### 排查
1. `display right-manager server-group` 看 RADIUS 服务器连通性
2. `display right-manager status` 终端认证状态
3. 防火墙到 Agile Controller 的 1812/1813 端口是否通
4. shared-key 是否一致

## 八 一键收集

```
display anti-ddos statistics
display anti-ddos baseline-learn information
display anti-ddos abnormal source-ip
display anti-ddos syn-flood defend
display anti-ddos http-flood defend
display firewall blacklist item
display firewall defend flag
display ip urpf
display firewall statistic system
display logbuffer | include ANTI-DDOS
display logbuffer | include BLACKLIST
```

# USG SSL VPN 故障排查指南

适用 USG6000E V600R007C20+

## 一 排错总流程

```
SSL VPN 连不上 / 业务不通
  |
  v
[1] 浏览器能否打开登录页 → https://<gw-ip>
  |
  ├─ 打不开 → 走分支 A
  ├─ 打开但登录失败 → 走分支 B
  └─ 登录成功但访问资源失败 → 走分支 C
```

## 二 分支 A 打不开登录页

### 症状
浏览器超时或连接被拒

### 排查清单
1. **安全策略** `untrust → local https 443` 是否放通
2. **虚拟网关绑定接口** `display v-gateway <name> verbose` 确认绑定在外网接口
3. **接口状态** `display interface <if>` 看 UP/UP
4. **HTTPS 服务** `display current-configuration | include v-gateway` 确认配置存在
5. **DNS** 如果用域名访问 确认 DNS 解析正确
6. **证书** 自签名证书浏览器会报错 但可忽略 除非配了强制校验

### 典型原因
- 忘记配 untrust → local 的 https 策略
- 虚拟网关绑到了内网接口
- 防火墙上层有 NAT 但没做 443 端口映射

## 三 分支 B 登录失败

### 症状
登录页出来了 但用户名密码认证不过

### 排查
1. **测试认证** `test-aaa <user> <pwd> ad-template <name>`
   - 成功 → 问题在域绑定或用户导入
   - 失败 → AD 服务器连通性或配置
2. **AD 连通** 从 FW ping AD 服务器 `ping 10.3.0.155`
3. **安全策略** `local → trust` 是否放通 AD 服务器的 88/389/636 端口
4. **域绑定** `display aaa domain <name>` 看 authentication-scheme 和 ad-server 是否都绑了
5. **用户导入** `display user-manage user verbose` 看有没有同步过来

### 典型原因
- base-dn 写错 → test-aaa 成功但导入为空
- 安全策略没放 local→trust 的 AD 端口
- 密码含特殊字符 命令行需引号
- AD 服务器要求 SSL 但配了 no-ssl

## 四 分支 C 登录成功但资源不通

### 症状
Web 代理 / 网络扩展连上了 但访问内网不通

### 排查

**Web 代理 / 文件共享 / 端口转发** → 看以下策略
```
local → trust  FW 代理访问内网资源
```
确认 destination-address 覆盖了目标服务器

**网络扩展** → 看以下策略
```
untrust → trust  源地址为虚拟 IP 池  目标为内网段
```
确认 source-address range 覆盖了虚拟 IP 池（如 172.16.1.1-172.16.1.100）

### 典型原因
- 安全策略只配了 local→trust 忘了配网络扩展的 untrust→trust
- 虚拟 IP 池和内网网段冲突 → 路由不可达
- permit-route 没推全 → 客户端只走了默认路由没走隧道
- 内网服务器回包走了错误路由（非 FW）

## 五 网络扩展 MTU 问题

### 症状
小包能通（ping）但大包不通（HTTP 下载卡住）

### 处理
1. 降低虚拟网关 MTU `network-extension mtu 1400`
2. 客户端 MTU 也调低：`netsh interface ipv4 set subinterface "SecoClient" mtu=1400`
3. 开启 TCP MSS 调整 `firewall tcp-mss 1300`

## 六 证书问题

### 症状
浏览器提示证书无效 / SecoClient 证书校验失败

### 处理
1. 自签名证书 → 导入到客户端信任根
2. 公网证书 → 确认 CN/SAN 与访问域名一致
3. 中间证书链 → 完整导入

```
v-gateway <name>
 basic
  ssl certificate <cert-name>    # 绑定证书
```

## 七 性能调优

| 场景 | 调优项 |
|---|---|
| 大量用户同时上线 | `cur-max-user` 根据内存调 建议不超过 500 |
| 网络扩展慢 | 开 `network-extension keep-alive enable` 减少重连 |
| 高延迟线路 | `ssl timeout` 调到 10-15 分钟 |
| 大文件下载卡 | 调 MTU + TCP MSS |
| 内存占用高 | `max-user` 设合理 不留过大余量 |

## 八 一键收集

```
display v-gateway <name> verbose
display v-gateway <name> user
display aaa online-user
display security-policy rule all
display ad-server template <name>
display user-manage user verbose
display ssl statistics
display firewall session table verbose
display logbuffer | include SSL-VPN
display logbuffer | include V-GATEWAY
display logbuffer | include AAA
```

## 九 SecoClient 客户端排查

1. 下载地址 登录虚拟网关后页面提供
2. 连接模式选「网络扩展」
3. 连接后 `ipconfig` 看虚拟网卡是否获取到 IP（应在 netpool 范围内）
4. `route print` 看是否有内网路由（permit-route 推送的）
5. 日志路径 SecoClient 安装目录下 log/

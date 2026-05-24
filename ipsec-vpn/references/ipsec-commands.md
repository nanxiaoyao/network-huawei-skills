# USG IPSec VPN 命令完整速查

适用 USG6000E V600R007C20+

## 一 IPSec 提议

| 命令 | 视图 | 说明 |
|------|------|------|
| ipsec proposal <name> | system | 创建/进入提议 |
| transform { esp \| ah \| ah-esp } | proposal | 安全协议 |
| esp encryption-algorithm <alg> | proposal | ESP 加密 |
| esp authentication-algorithm <alg> | proposal | ESP 验证 |
| ah authentication-algorithm <alg> | proposal | AH 验证 |
| encapsulation-mode { tunnel \| transport } | proposal | 封装模式 |

加密算法 aes-128 aes-192 aes-256 3des des sm1 sm4
验证算法 md5 sha1 sha2-256 sha2-384 sha2-512 sm3 hmac-sha2-256

## 二 IKE 提议

| 命令 | 视图 | 说明 |
|------|------|------|
| ike proposal <number> | system | IKE 提议 1-99 |
| encryption-algorithm <alg> | ike-proposal | 加密算法 |
| authentication-algorithm <alg> | ike-proposal | 验证算法 |
| authentication-method { pre-share \| rsa-signature } | ike-proposal | 认证方式 |
| dh { group1 \| group2 \| group5 \| group14 \| group15 \| group16 \| group19 \| group20 \| group21 } | ike-proposal | DH 组 |
| sa duration <seconds> | ike-proposal | IKE SA 寿命 60-604800 |
| prf <alg> | ike-proposal | PRF 算法 |
| integrity-algorithm <alg> | ike-proposal | 完整性 IKEv2 |

## 三 IKE 对等体

| 命令 | 视图 | 说明 |
|------|------|------|
| ike peer <name> | system | 创建/进入对等体 |
| ike-proposal <number> | peer | 引用 IKE 提议 |
| pre-shared-key cipher <key> | peer | 预共享密钥 |
| pre-shared-key cipher <key> ipv4-mask <ip> <mask> | peer | 按网段配密钥 |
| certificate local-filename <name> | peer | 本地证书 |
| remote-address <ip> [ vpn-instance <vpn> ] | peer | 对端 IP |
| remote-address authentication-address <ip> | peer | 认证地址 |
| local-id <id> | peer | 本端身份 |
| local-id-type { ip \| name \| fqdn \| user-fqdn \| dn } | peer | 身份类型 |
| remote-id <id> | peer | 对端身份 |
| remote-id-type <type> | peer | 对端身份类型 |
| exchange-mode { main \| aggressive } | peer | 协商模式 |
| version { v1 \| v2 \| v1v2 } | peer | IKE 版本 |
| nat-traversal | peer | NAT 穿越 |
| dpd interval <sec> timeout <sec> | peer | DPD 心跳 |
| dpd msg { seq-hash-notify \| seq-notify-hash } | peer | DPD 消息顺序 |
| inband-ocsp enable | peer | 带内 OCSP |
| ikev2 redirect-group <group> | peer | IKEv2 重定向 |

## 四 ACL 待加密数据流

acl number <acl-number>
 rule <id> permit ip source <ip> <wildcard> destination <ip> <wildcard>

注意 ACL 用通配符 不是子网掩码
255.255.255.0 子网掩码 -> 0.0.0.255 通配符

## 五 IPSec 策略

### 5.1 普通策略
| 命令 | 视图 | 说明 |
|------|------|------|
| ipsec policy <name> <seq> { isakmp \| manual } | system | 创建策略 |
| security acl <acl-number> | policy | 关联 ACL |
| ike-peer <peer-name> | policy | 关联对等体 |
| proposal <proposal-name> | policy | 关联 IPSec 提议 |
| pfs { dh-group1 \| ... \| dh-group21 } | policy | PFS |
| sa duration time-based <seconds> | policy | 时间寿命 |
| sa duration traffic-based <kilobytes> | policy | 流量寿命 |
| local-address <ip> | policy | 本端地址 |
| reverse-route enable | policy | 反向路由 |
| reverse-route preference <pref> | policy | 反向路由优先级 |

### 5.2 模板方式 总部
| 命令 | 说明 |
|------|------|
| ipsec policy-template <name> <seq> | 创建模板 |
| ipsec policy <name> <seq> isakmp template <template-name> | 引用模板 |

## 六 应用与解除

| 命令 | 视图 | 说明 |
|------|------|------|
| ipsec policy <policy-name> | interface | 接口应用策略 |
| undo ipsec policy | interface | 解除 |

## 七 智能选路 多链路

| 命令 | 视图 | 说明 |
|------|------|------|
| ipsec smart-link profile <name> | system | 创建智能选路 |
| link <id> interface <if> local <local-ip> nexthop <next> remote <remote-ip> | profile | 配置链路 |
| link-quality-detection interval <sec> number <n> | profile | 质量探测 |
| link-quality-threshold loss <pct> | profile | 丢包阈值 |
| link-quality-threshold delay <ms> | profile | 时延阈值 |
| auto-switch cycles <n> | profile | 自动切换周期 |
| auto-switch preempt enable [ delay <sec> ] | profile | 自动回切 |
| display ipsec smart-link profile [<name>] | view | 查看 |

## 八 显示命令

| 命令 | 用途 |
|------|------|
| display ike sa | 所有 IKE SA |
| display ike sa peer <ip> verbose | 指定对等体详情 |
| display ike sa remote <ip> verbose | 同上 |
| display ike sa connection-id <id> | 按连接 ID |
| display ike peer [<name>] | IKE 对等体 |
| display ike proposal | IKE 提议 |
| display ipsec sa | 所有 IPSec SA |
| display ipsec sa brief | 摘要 |
| display ipsec sa policy <name> | 指定策略 SA |
| display ipsec sa interface <if> | 接口 SA |
| display ipsec policy [<name>] | IPSec 策略 |
| display ipsec policy-template [<name>] | 模板 |
| display ipsec proposal | IPSec 提议 |
| display ipsec statistics | 统计 |
| display ipsec error-info | 错误信息 |
| display ipsec tunnel | 隧道列表 |
| display ipsec smart-link profile | 智能选路 |

## 九 重置/清除

| 命令 | 说明 |
|------|------|
| reset ike sa [<conn-id>] | 删除 IKE SA |
| reset ike sa remote <ip> | 删除指定对端 IKE SA |
| reset ipsec sa | 删除所有 IPSec SA |
| reset ipsec sa policy <name> | 删除策略 SA |
| reset ipsec sa policy <name> <seq> | 删除特定序号 SA |
| reset ipsec statistics | 清统计 |

## 十 调试

| 命令 | 说明 |
|------|------|
| terminal monitor | 开启终端监控 |
| terminal debugging | 开启调试输出 |
| debugging ike all | IKE 调试 |
| debugging ipsec packet | IPSec 报文 |
| debugging ipsec error | IPSec 错误 |
| undo debugging all | 关闭所有调试 |

生产慎用 会造成 CPU 高负载

## 十一 调优参数

| 命令 | 说明 |
|------|------|
| ipsec negotiate-mtu <bytes> | 协商 MTU |
| ipsec fragmentation ignore df-bit | 忽略 DF 位 |
| ipsec flow-overlap-check enable | 流量重叠检查 |
| ipsec np-sa delete quick | 快速删 SA |
| ipsec share-flow recover enable | 流量恢复 |

## 十二 公共参数取值速查

| 参数 | 取值范围 |
|------|---------|
| ipsec proposal name | 1-15 字符 |
| ike proposal number | 1-99 |
| ike peer name | 1-15 字符 |
| ipsec policy name | 1-15 字符 |
| ipsec policy seq | 1-10000 |
| pre-shared-key | 1-128 字符 |
| sa duration time | 60-604800 秒 |
| sa duration traffic | 2560-4294967295 KB |
| dpd interval | 1-10000 秒 |
| dpd timeout | 1-3600 秒 |

## 十三 文档定位

| 主题 | 路径 |
|------|------|
| IPSec 配置案例 CLI | admin/sec_admin_ipsec_example_cli_0031.html |
| IPSec 入口 | admin/sec_admin_ipsec_0000.html |
| Web 案例 | admin/sec_case_ipsec_0001~0004.html |
| DSVPN | admin/sec_admin_dsvpn_*.html |
| GRE | case_firewall/sec_case_gre_0000.html |
| L2TP | case_firewall/sec_case_l2tp_0000.html |
| 智能选路 | cli/ipsec_smart_link_profile.html |

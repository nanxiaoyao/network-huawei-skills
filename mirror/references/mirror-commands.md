# 镜像命令速查

适用 S 系列 V200R011C10+ ｜ CE 系列 V200R022C00+

## 一 观察口 observe-port

| 命令 | 视图 | 说明 |
|---|---|---|
| observe-port <id> interface <if> | system | 本地观察口（送本机接口） |
| observe-port <id> interface <if> untag-packet | system | 输出时去 VLAN Tag |
| observe-port <id> vlan <vid> | system | 远程观察口（送镜像 VLAN） |
| observe-port <id> vlan <vid> destination-mac <mac> | system | RSPAN 指定目的 MAC |
| undo observe-port <id> | system | 删除 |
| observe-port <id> truncation <bytes> | system | 截断 仅复制前 N 字节 |
| display observe-port [<id>] | - | 查看 |

## 二 端口镜像

| 命令 | 视图 | 说明 |
|---|---|---|
| port-mirroring to observe-port <id> { inbound \| outbound \| both } | interface | 启用镜像 |
| port-mirroring to observe-port <id> inbound mirror-rate <num> | interface | 入向按比例采样（部分款型）|
| undo port-mirroring to observe-port <id> | interface | 取消 |
| display port-mirroring | - | 镜像列表 |

## 三 流镜像 MQC 模式

### 流分类
| 命令 | 说明 |
|---|---|
| traffic classifier <name> [operator { and \| or }] | 创建流分类 |
| if-match acl <num> | 匹配 IPv4 ACL |
| if-match ipv6 acl <num> | 匹配 IPv6 ACL |
| if-match dscp <val> | 匹配 DSCP |
| if-match tcp syn-flag | 匹配 SYN 包 |
| if-match vlan-id <vid> | 匹配 VLAN |
| if-match source-mac <mac> | 源 MAC |
| if-match destination-mac <mac> | 目 MAC |

### 流行为
| 命令 | 说明 |
|---|---|
| traffic behavior <name> | 创建行为 |
| mirror to observe-port <id> | 镜像到观察口 |
| mirror to interface <if> | 直接镜像到接口 |
| permit | 允许 |
| deny | 拒绝 |

### 流策略
| 命令 | 说明 |
|---|---|
| traffic policy <name> | 创建策略 |
| classifier <c> behavior <b> [precedence <num>] | 关联分类与行为 |
| traffic-policy <name> { inbound \| outbound } | 接口下发 |
| traffic-policy <name> global { inbound \| outbound } | 全局下发 |
| traffic-policy <name> vlan <vid> { inbound \| outbound } | VLAN 下发 |

## 四 简化 ACL 流镜像（部分款型）

| 命令 | 视图 | 说明 |
|---|---|---|
| acl-mirror to observe-port <id> { inbound \| outbound } acl <num> | interface | ACL 流镜像 |
| undo acl-mirror | interface | 取消 |

## 五 镜像 VLAN（RSPAN 用）

| 命令 | 视图 | 说明 |
|---|---|---|
| vlan <vid> | system | 创建 VLAN 后用作镜像 VLAN |
| mac-address learning disable | vlan | 镜像 VLAN 禁 MAC 学习（防异常）|
| broadcast-suppression <pct> | interface | 风暴抑制（仅观察口外其他口）|

## 六 查看与诊断

| 命令 | 说明 |
|---|---|
| display observe-port | 观察口 |
| display port-mirroring | 端口镜像配置 |
| display traffic-policy interface | 流策略下发 |
| display traffic-policy statistics interface <if> | 流策略统计 |
| display traffic classifier user-defined | 自定义流分类 |
| display traffic behavior user-defined | 自定义流行为 |
| display traffic policy user-defined | 自定义流策略 |
| display acl <num> | ACL 内容 |
| display acl all | 全部 ACL |

## 七 镜像高级特性

### 1:N 一对多
一个观察口接收多个源口的镜像 — 默认行为
观察口若拥塞 升级带宽或采样

### N:1 多对一
多个观察口接收同一源 — 不支持（必须用不同 observe-port id）

### 截断 truncation
仅复制每个包的前 N 字节 节省带宽
```
observe-port 1 interface GigabitEthernet 0/0/24
observe-port 1 truncation 128
```

### 加 Tag / 去 Tag
- `untag-packet` 输出时去 VLAN Tag
- 默认保留原 Tag

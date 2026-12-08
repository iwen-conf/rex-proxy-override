# Rex 强制走代理（Stash 覆写）

让 **Rex.app**、内置 **rex 服务** 默认走 **DIRECT**，不走懒猫微服（Lzc）节点。已登录的 Tailnet（`*.ts.net` / `100.64.0.0/10` / `fd7a:115c:a1e0::/48`）同样直连。规则写在覆写里，更新订阅不会丢。

适用：macOS Stash。分类为 **分流**。

Rex 远程 iPad 控制走内置 Tailscale。控制面（`controlplane.tailscale.com` / `login.tailscale.com`）在国内常连不上；进程如果走真实 IPv6，还会绕过 Stash TUN，登录框会一直停在「Preparing to sign in…」。这份覆写同时处理分流和 IPv6 入口。

## 下载与安装

导入地址一律用 jsDelivr。GitHub raw（`raw.githubusercontent.com`）在国内经常下不下来，Stash 会报「下载文件失败」。

### 方式一：Stash 远程覆写（推荐）

在 Stash 里：**覆写 → ＋ → 远程**，URL 只填下面这一条文件地址：

```text
https://cdn.jsdelivr.net/gh/iwen-conf/rex-proxy-override@main/rex-proxy.stoverride
```

不要把 `link.stash.ws/...` 填进这个框。那个是给浏览器打开、唤起 Stash 用的，填进去 Stash 拿到的不是 YAML，就会「下载文件失败」。

### 方式二：浏览器一键唤起

在 Safari / Edge 打开：

```text
https://link.stash.ws/install-override/cdn.jsdelivr.net/gh/iwen-conf/rex-proxy-override@main/rex-proxy.stoverride
```

### 备用：GitHub Raw

```text
https://raw.githubusercontent.com/iwen-conf/rex-proxy-override/main/rex-proxy.stoverride
```

导入后：

1. 打开策略组 **Rex**，默认应是 **DIRECT**。不要选懒猫微服 / Lzc-Node。
2. 确认 Stash 主模式是 **规则（Rule）**。
3. 确认系统 VPN / 增强模式已打开。

## 要过两道关

流量要走上代理，得同时满足：

1. **入口关**：Rex / rex 的流量得先进入 Stash TUN。进不去就直接从本地网络出去，规则再写也对不上。
2. **路由关**：进来以后，规则把它分到 **Rex** 组；这个组默认是 **DIRECT**，不要选懒猫微服。

只做其中一个都不算强制。出问题先判断卡在哪一关。

## 入口关（Stash 里勾）

进程规则只匹配已经进 TUN 的流量。请确认：

- 增强模式 / TUN 已开启，并把 Rex、rex 算进接管范围（不要把它们放进「绕过 VPN」名单）。
- 关掉「允许应用绕过代理 / VPN」。
- 本覆写会打开 `ipv6: true`。Rex 内置 tsnet 会走真实 IPv6；TUN 不收 IPv6 时，登录请求到不了规则表。
- 改完这类设置，软件提示重启时要点确认。

`PROCESS-NAME` 只在 macOS 生效。iOS Network Extension 会忽略进程规则，这时靠 `tailscale.com` / `tailscale.io` / `superlogical.com` 域名规则兜底。

## 覆写内容

- 策略组 **Rex**：第一项固定 **DIRECT**，再 `include-all` 拉其它节点；排除漏网 / 广告 / 流量信息，以及懒猫 / Lzc。覆写列表和策略组共用 [Rex.app 图标](https://cdn.jsdelivr.net/gh/iwen-conf/rex-proxy-override@main/icon.png)。
- `find-process-mode: strict`，并打开域名嗅探（直连 IP 时仍能按 SNI 匹配）。
- 前置规则（插到订阅 `rules` 最前面）：

| 规则 | 策略 | 作用 |
|---|---|---|
| `DOMAIN-SUFFIX,ts.net` | DIRECT | MagicDNS / Tailnet 主机名 |
| `IP-CIDR,100.64.0.0/10` | DIRECT | Tailnet IPv4 |
| `IP-CIDR6,fd7a:115c:a1e0::/48` | DIRECT | Tailnet IPv6 |
| Tailscale UDP/443 | REJECT | 强制控制面走 TCP，避开坏 QUIC |
| `PROCESS-NAME,Rex` / `rex` 以及 Rex 安装路径 | Rex | Mac 进程命中 |
| `DOMAIN-SUFFIX,tailscale.com` / `tailscale.io` | Rex | 控制面、DERP、登录页 |
| `DOMAIN-SUFFIX,superlogical.com` | Rex | Rex 厂商接口 |
| `IP-CIDR6,2606:b740::/32` | Rex | Tailscale 控制面 IPv6（进程未进 TUN 时的兜底） |

已登录设备之间的 Tailnet 流量保持直连，不会被塞进代理。

## 导入后怎么重新登录 Rex

不要继续等「Preparing to sign in…」。那个转圈是控制面注册超时，不是在准备。

1. 覆写已启用，**Rex** 组已选 **DIRECT**。
2. 在 Rex 登录框点 **Cancel**。
3. 再点 **Sign in**（或按 Rex 里重新打开 Tailscale 登录）。
4. 浏览器应出现 Tailscale 授权页。授权后回到 Rex。

不要反复空等。Cancel 再 Sign in 才会发起新的注册请求。

## 验证，别凭感觉

1. 打开 Rex，走一遍登录或随便操作一下。
2. 在 Stash **连接 / 请求日志**里搜 `tailscale`、`superlogical`、`Rex`、`rex`。
3. 控制面那一行应该是：命中 `DOMAIN-SUFFIX,tailscale.com,Rex` 或进程规则 → 策略组 **Rex** → **DIRECT**。
4. `*.ts.net` / `100.x` 同样是 **DIRECT**。
5. 指向懒猫微服 / Lzc-Node：更新覆写，并在 **Rex** 组改回 DIRECT。
6. 日志里完全搜不到 Rex / tailscale：入口关没过（没进 TUN、被绕过、IPv6 没接管）。

## 常见坑

| 现象 | 多半原因 |
|---|---|
| 一直 Preparing to sign in | 控制面没走代理，或走了真实 IPv6 绕过 TUN；Cancel 后再 Sign in |
| Rex 组选中了 Lzc-Node / 懒猫微服 | 覆写未更新，或组里手动选了该节点；改回 DIRECT 并更新覆写 |
| 日志里搜不到 Rex | 没勾进 TUN、被绕过、走了 IPv6 |
| iPad 已经在 Tailnet 里，但 Mac 登不上 | 只代理控制面；登上之后设备互访仍走 DIRECT |
| 一键链接填进远程覆写框 | 应填 jsDelivr 文件地址，`link.stash.ws` 只给浏览器用 |
| 更新订阅后规则没了 | 规则写在了订阅文件里，改用这份覆写 |

## 许可

MIT

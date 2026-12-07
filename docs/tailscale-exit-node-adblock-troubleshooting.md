# Tailscale Exit Node 下国产 App 变慢与淘宝口令红包排查记录

> 最后核对：2026-12-07
>
> 适用环境：iStoreOS `24.10.8`（主路由，kernel `6.6.144`）+ OpenClash Meta（`fake-ip` 模式）+ Tailscale Exit Node
>
> 本文已脱敏，不记录公网 IP/IPv6 前缀、Tailscale 节点 IP、Tailnet 域名、MAC 地址、代理节点名称、订阅令牌或 API Secret。

## 1. 问题现象

- 手机在外部网络开启 Tailscale 并将 iStoreOS 设为 Exit Node 时：
  - 状态显示直连成功，但部分国产 App 打开评论区时明显转圈、加载慢；
  - 淘宝复制口令红包后，打开淘宝无法弹出/加载口令红包内容。
- 手机切回家里局域网 Wi-Fi（不开启 Tailscale）时，淘宝口令红包可以正常打开。

## 2. 排查与误判排除

逐层通过只读基线与实际流量对比，先排除了网络传输层与全局 DNS 覆盖误判：

| 检查项 | 实测证据 | 结论 |
| --- | --- | --- |
| 防火墙 MSS 钳制 | `wan` 与独立 `tailscale` 区域（`device='tailscale0'`）均已开启 `mtu_fix='1'`，`nftables` 的 `mangle_forward` / `mangle_postrouting` 规则已生效；经 Exit Node 实测 1280 字节不分片（`ping -D -s 1252`）0% 丢包；淘宝访问期间 `tailscale0` TX 丢包与 `ct state invalid` 增量均为 0 | **已排除**。切勿将 `tailscale0` 划入 `lan` 区域，以免破坏独立 `tszone` 规则（由路由器上 `/etc/tailscale/ensure-helper-fix.sh` 维护） |
| Tailscale 后台 DNS 覆盖 | 客户端 `tailscale dns status` 确认未开启 Global nameservers 覆盖；Exit Node 流量经 `100.100.100.100` 交由 iStoreOS `dnsmasq -> OpenClash (127.0.0.1:7874)` 解析 | **已排除** |
| 国内主流域名分流 | 经 Exit Node 实测 `m.tb.cn`、`e.tb.cn`、`uland.taobao.com`、`h5api.m.taobao.com`、`api.bilibili.com`、`edith.xiaohongshu.com`、`api.zhihu.com` 等均返回真实国内 IPv4/IPv6，并由 `china_ip_route` / `china_ip6_route` 直连，HTTPS 总耗时约 `0.16–0.29s` | **已排除**整体国内流量误走海外代理 |
| 出口网卡 UDP GRO 优化 | `eth0` 与 `pppoe-wan` 当前为 `rx-udp-gro-forwarding: off`、`rx-gro-list: on` | 属于**可选吞吐优化**，非本次阻塞根因；注意 PPPoE 下 `ip -o route get 8.8.8.8` 返回虚拟口 `pppoe-wan`，实际收发 UDP 41641 的物理网卡为 `eth0` |
| 蜂窝链路重打洞与 QUIC | 日志显示手机在蜂窝网络下约每 9–18 秒在蜂窝 IPv4 CGNAT 与轮换的蜂窝 IPv6 间重新触发直连建联；空闲或切换窗口首包可能回落远端 DERP（约 `700ms+`，直连恢复后约 `27ms`）。另 OpenClash 当前 `disable_udp_quic='0'` | 属于**次要延迟叠加观察项**，在并发短连接场景（如打开评论区）可能放大卡顿体感 |

## 3. 根因定位（已证实）

1. **核心日志实锤**：在排查期间实时抓取 OpenClash 运行日志，发现手机端打开淘宝时连续多次请求 `df.tanx.com:443`，均在核心内被 `RuleSet(BanAD (Domain))` 命中并由 `🛑 广告拦截[REJECT]` 直接拒绝；同时局域网内设备走系统 DNS 时同样存在大量 `df.tanx.com` 被 `BanAD[REJECT]` 拦截的记录。
2. **规则覆盖范围**：核对 `Clash/BanAD.list` 与 `Clash/BanProgramAD.list`，除 `tanx.com` 外，还包含一批淘宝跳转、推广链路及 SDK 域名：
   - `g.click.taobao.com`
   - `re.m.taobao.com`
   - `show.re.taobao.com`
   - `redirect.simba.taobao.com`
   - `m.simba.taobao.com`
   - `pindao.huoban.taobao.com`
   - `ai.m.taobao.com`
   - `sdkinit.taobao.com`
   - `g.tbcdn.cn`
3. **为何家里 Wi-Fi 正常而 Tailscale 异常（高概率机制）**：
   - 在家里局域网 Wi-Fi 下，淘宝客户端更容易通过自身 HTTPDNS（如 `amdc.m.taobao.com`）或本地缓存直接获取真实国内 IP，流量在内核态命中 `china_ip_route` 绕过 OpenClash 核心；
   - 通过 Tailscale Exit Node 出网时，DNS 被 `100.100.100.100` 强制送到 iStoreOS OpenClash，`df.tanx.com` 等未纳入直连白名单的域名返回 `fake-ip`（`28.0.x.x`），连接必然进入 OpenClash 规则引擎，从而稳定撞上 `BanAD` / `BanProgramAD` 的 `REJECT`。
4. **对照实验验证**：在 OpenClash 面板临时将 `🛑 广告拦截` 和 `🍃 应用净化` 两个策略组切为 `DIRECT` 后，淘宝口令红包与 App 评论区立即恢复正常，证实根因为广告拦截规则误杀。
5. **附注（`googleads.g.doubleclick-cn.net`）**：日志同时记录到手机端对该域名在 `REJECT` 下产生大量 UDP/443 重试；鉴于该域名是在历史提交 `f83699d` 中主动加入 `🛑 广告拦截` 的，本次保留不动。

## 4. 修复方案与实施（保留去广告 `REJECT`）

目标：**继续保持 `🛑 广告拦截` 和 `🍃 应用净化` 默认 `REJECT`，只把被误杀的业务域名放行到个人直连规则集。**

1. **模板策略组保持不变**：[Clash/config/ACL4SSR_Online_Xuchongyu.ini](../Clash/config/ACL4SSR_Online_Xuchongyu.ini) 中 `🛑 广告拦截` 与 `🍃 应用净化` 仍保持 `REJECT` 在前、`DIRECT` 在后；第 14 行的 `Direct.list` 优先级高于 `BanAD.list` 与 `BanProgramAD.list`。
2. **更新个人直连规则集**（commit `674bb0e`）：在 [Clash/Custom/Direct.list](../Clash/Custom/Direct.list) 追加上述 10 条 `DOMAIN-SUFFIX` 规则：

   ```text
   # Taobao / Alibaba redirect and SDK hosts misblocked by BanAD / BanProgramAD
   DOMAIN-SUFFIX,tanx.com
   DOMAIN-SUFFIX,g.click.taobao.com
   DOMAIN-SUFFIX,re.m.taobao.com
   DOMAIN-SUFFIX,show.re.taobao.com
   DOMAIN-SUFFIX,redirect.simba.taobao.com
   DOMAIN-SUFFIX,m.simba.taobao.com
   DOMAIN-SUFFIX,pindao.huoban.taobao.com
   DOMAIN-SUFFIX,ai.m.taobao.com
   DOMAIN-SUFFIX,sdkinit.taobao.com
   DOMAIN-SUFFIX,g.tbcdn.cn
   ```

3. **路由器侧同步与恢复**：
   - 在 iStoreOS 上对现有规则缓存做持久备份（目录 `/etc/openclash/backup-direct-20261207`，权限 `700`）；
   - 通过本机 Clash API 刷新 `Direct (Domain)` rule-provider（HTTP `204`，凭据通过临时配置文件传递，不暴露在命令行参数中），确认本地缓存文件已包含新增的 10 条域名；
   - 将 `🛑 广告拦截` 与 `🍃 应用净化` 切回 `REJECT`（HTTP `204`）。

## 5. 端到端验证结果（2026-12-07）

通过当前挂载 Tailscale Exit Node 的客户端与 iStoreOS 日志联合验证：

- OpenClash 服务状态为 `running`，调整后无新增 `warning` / `error` / `fatal` 日志；
- `https://df.tanx.com`：返回 HTTP `403`（约 `0.21s` 正常建连响应），路由器日志命中 `RuleSet(Direct (Domain)) using 🎯 全球直连[DIRECT]`；
- `https://www.google-analytics.com`：握手即被拒绝，路由器日志命中 `RuleSet(BanProgramAD (Domain)) using 🍃 应用净化[REJECT]`，证明去广告规则仍正常工作；
- 直连域名（`https://m.tb.cn`、`https://www.baidu.com`）、代理域名（`https://www.google.com`）与 IP 连通性（`ping 223.5.5.5`）均正常。
- 手机端（开启 Exit Node 后）的淘宝口令红包与具体国产 App 评论区体感需由移动端实测确认。

## 6. 后续排查方法与回滚

### 6.1 排查单个国产 App 误杀

若恢复 `REJECT` 后仍有某个特定国产 App 评论区或页面明显卡顿，可先打开该 App 复现，再在 iStoreOS 上按该设备 IP 过滤最近几分钟的 `REJECT` 命中日志：

```sh
tail -n 300 /tmp/openclash.log | grep -E '广告拦截|应用净化|REJECT'
```

确认是业务域名被误杀后，仅将该域名补入 `Clash/Custom/Direct.list`，推送后在 OpenClash 刷新 `Direct (Domain)` 规则集即可。

### 6.2 回滚方式

- **仓库回滚**：

  ```sh
  git revert 674bb0e && git push origin master
  ```

- **路由器回滚**：在 OpenClash 刷新 `Direct (Domain)` 规则集，或从 `/etc/openclash/backup-direct-20261207/` 恢复规则缓存文件并重载。

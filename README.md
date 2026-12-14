# mihomo-config-kit

一套**自持**的 Mihomo 覆写脚本与 YAML 配置生成器，适用于 FlClash / Clash Party / ClashMac / Clash Meta 系客户端。

客户端加载本仓库 `dist/` 下的产物后，会在你的订阅配置基础上重建 **DNS（fake-ip）**、**Sniffer**、**代理组**、**规则源**与**分流规则**。节点始终来自你自己的订阅，本仓库只包含规则与构建脚本，不依赖任何第三方配置项目。

**核心特性**

- **双版本**：MRS 二进制版（推荐，启动更快、内存更省、IP 规则全量 `no-resolve`）与 Classical 文本版（便于排查）
- **双格式**：JS 覆写脚本与 YAML 配置 / 覆写
- **AI 独立分流**：`🇨🇳 国内 AI` 直连，`🌍 国外 AI` 代理
- **多订阅形态**：内联 `proxies`、纯 `proxy-providers`、混合订阅
- **DNS 防泄漏**：境外 DoH 按分流走代理，国内域名定向国内 DoH，移除并发抢答的 `fallback`
- **构建自检**：规则顺序、目标组、自引用、伪节点、provider 兼容性、MRS / YAML 结构均自动校验

---

## 快速开始

### 1. 选择产物

| 版本 | JS 覆写脚本 | YAML 配置 / 覆写 | 说明 |
| --- | --- | --- | --- |
| **MRS 全量二进制版（推荐）** | `dist/mihomo-config-mrs.js` | `dist/mihomo-config-mrs.yaml` | MetaCubeX 官方 `.mrs` 规则，启动快、内存省 |
| **Classical 标准版** | `dist/mihomo-config.js` | `dist/mihomo-config.yaml` | yfamilys 文本规则，缓存为明文 YAML，便于排查 |

### 2. 导入地址

**MRS 版（推荐）**

- **JS 覆写**
  - GitHub Raw：`https://raw.githubusercontent.com/zhizhi2213/mihomo-config-kit/main/dist/mihomo-config-mrs.js`
  - CDN 加速：`https://fastly.jsdelivr.net/gh/zhizhi2213/mihomo-config-kit@main/dist/mihomo-config-mrs.js`
- **YAML 配置 / 覆写**
  - GitHub Raw：`https://raw.githubusercontent.com/zhizhi2213/mihomo-config-kit/main/dist/mihomo-config-mrs.yaml`
  - CDN 加速：`https://fastly.jsdelivr.net/gh/zhizhi2213/mihomo-config-kit@main/dist/mihomo-config-mrs.yaml`

**Classical 版**

- **JS 覆写**
  - GitHub Raw：`https://raw.githubusercontent.com/zhizhi2213/mihomo-config-kit/main/dist/mihomo-config.js`
  - CDN 加速：`https://fastly.jsdelivr.net/gh/zhizhi2213/mihomo-config-kit@main/dist/mihomo-config.js`
- **YAML 配置 / 覆写**
  - GitHub Raw：`https://raw.githubusercontent.com/zhizhi2213/mihomo-config-kit/main/dist/mihomo-config.yaml`
  - CDN 加速：`https://fastly.jsdelivr.net/gh/zhizhi2213/mihomo-config-kit@main/dist/mihomo-config.yaml`

### 3. 客户端配置

**FlClash / Clash Party**

1. 添加订阅。
2. 进入「覆写 / Override → 脚本」，填入 MRS 或 Classical 的 JS 地址并启用。
3. 关闭 App 自带的「DNS 覆写」，避免覆盖配置内的 DNS 防泄漏策略。
4. 重新应用一次配置。

**ClashMac（YAML 模式）**

- **作为 YAML 覆写**：直接导入 `dist/mihomo-config-mrs.yaml`（或 Classical 版）。自动选择、手动选择与区域组均使用 `include-all: true`，并按需配合 `filter` / `exclude-filter`，自动接管订阅节点并剔除流量 / 到期等伪节点。
- **作为独立主配置**：取消文件第 4 节 `proxy-providers` 的注释，把 `https://example.com/sub` 换成你的订阅链接后导入。

**通用注意事项**

- 每次更新产物后都需要**重新应用一次配置**。
- 若分组名称变化，之前在客户端里的手动节点选择会重置。
- 建议关闭客户端自带的 DNS 覆写，使用本项目配置。

---

## 工作方式

| 模块 | 行为 |
| --- | --- |
| **DNS** | `fake-ip`（`198.18.0.1/16`）、`cache-algorithm: arc`、`use-system-hosts`、`respect-rules`；主 `nameserver` 仅用境外 DoH（Cloudflare / Google，按分流走代理）；`nameserver-policy` 将 `geosite:cn,private` 定向国内 DoH（阿里 / DNSPod）；`proxy-server-nameserver` 与 `direct-nameserver` 同样使用国内 DoH；删除旧 `fallback` / `fallback-filter`，避免并发抢答导致 DNS 泄漏；`fake-ip-filter` 包含 `geosite:cn`、`geosite:private`、社区 `fakeip-filter.mrs` 以及对时 / STUN / 游戏主机等豁免 |
| **Sniffer** | 启用 HTTP / TLS / QUIC 嗅探；`parse-pure-ip`；内网 CIDR 加入 `skip-dst-address`；Apple 与 OpenAI 系列域名加入 `skip-domain` |
| **代理组** | 策略选择 / 自动选择 / 手动选择 / 21 个应用分流组 / 漏网之鱼 / 11 个区域节点组；健康检查统一使用 `https://www.gstatic.com/generate_204` |
| **规则** | Classical 版 35 组 `classical` 规则集；MRS 版 40 组 `domain` / `ipcidr` 规则集，IP 规则自动追加 `no-resolve`；两版均以 `GEOIP,CN` 与 `GEOSITE,cn` 作为国内兜底 |
| **兼容清理** | 开启 `unified-delay`、`tcp-concurrent`；关闭 `find-process-mode`；清理 `clash-for-android`、`profile.tracing`、`global-client-fingerprint`、`bind-address` 及非 `utun` 开头的 `tun.device` |

---

## 代理组结构

```text
1  🚀 策略选择     select（自动选择 / 手动选择 / 区域组 / DIRECT）
2  ♻️ 自动选择     url-test（全部真实节点）
3  👐 手动选择     select（全部真实节点）
4  应用分流组      🇨🇳 国内 AI   🌍 国外 AI   📲 Telegram  📹 YouTube   🎥 Netflix
                   🎬 Disney+    🎻 Spotify   📄 Twitter   👤 Facebook  📖 Reddit
                   🐦 Discord    🪙 Paypal    🎮 游戏平台  🍿 国外媒体  🐙 GitHub
                   Ⓜ️ 微软服务   🍎 苹果服务  📽 哔哩哔哩  🍔 国内媒体  🍟 新浪微博
                   🌐 全球直连
5  🐟 漏网之鱼     select（策略选择 / DIRECT）
6  区域节点组      🇭🇰 香港  🇨🇳 台湾  🇯🇵 日本  🇸🇬 新加坡  🇰🇷 韩国  🇺🇸 美国
                   🇬🇧 英国  🇩🇪 德国  🇷🇺 俄罗斯  🇨🇦 加拿大  🇮🇳 印度
```

- **内联订阅**：按节点名正则匹配，没有对应节点的区域组自动省略。
- **Provider / 混合订阅**：区域组全量创建，使用 `include-all` + `filter` / `exclude-filter` 动态筛选，`empty-fallback: REJECT` 兜底；自动选择与手动选择同样剔除伪节点与 `direct|reject` 类型节点。

---

## 规则优先级

```text
1  内网直连       IP-CIDR 4 段（no-resolve） → DIRECT
2  系统对时直连   AND,((DST-PORT,123),(NETWORK,udp)) → DIRECT（早于所有 RULE-SET）
3  白名单 / 拦截  config/direct-domains.txt（置顶；含 100.100.100.200/32 REJECT）
4  私网兜底       GEOSITE,private + GEOIP,private,no-resolve → DIRECT
5  代理例外       DOMAIN-SUFFIX,googleapis.cn → 🚀 策略选择
6  应用分流       Classical 35 组 / MRS 40 组 RULE-SET（IP 规则均带 no-resolve）
7  国内兜底       GEOIP,CN,no-resolve → 🌐 全球直连；GEOSITE,cn → 🌐 全球直连
8  最终兜底       MATCH → 🐟 漏网之鱼
```

规则先匹配先生效。需要强制直连的域名放入第 3 层白名单；需要强制代理且不被国内兜底捞回的域名，需要插到 `GEOSITE,cn` 之前（`googleapis.cn` 即为此例）。

---

## 规则源

| 版本 | 来源 | 规则集 | 格式 |
| --- | --- | --- | --- |
| Classical | [yfamilys](https://yfamilys.com/config/shadowrocket_basic.conf) | 35 组 | `behavior: classical` + `format: yaml` |
| MRS | [MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat/tree/meta/geo) | 40 组 | `behavior: domain` / `ipcidr` + `format: mrs` |
| 两版通用 | [wwqgtxx/clash-rules](https://github.com/wwqgtxx/clash-rules) | `fakeip-filter.mrs` | 仅用于 DNS `fake-ip-filter`，不产出 `RULE-SET` |

MRS 版中 `GitHub` 规则置于 `Microsoft` 之前，避免 GitHub 域名被微软规则提前命中。

---

## 本地维护

日常只需维护两处：

1. **直连白名单** [`config/direct-domains.txt`](./config/direct-domains.txt)
   - 每行一个域名，自动补全为 `DOMAIN-SUFFIX,<域名>,DIRECT`
   - 也可以写完整规则行，如 `IP-CIDR,100.100.100.200/32,REJECT,no-resolve`
   - `#` 开头为注释
2. **规则与分组配置** [`scripts/build.js`](./scripts/build.js) 顶部数据区
   - `G`、`REGION_GROUPS`、`APP_GROUPS`、`RULESETS`、`MRS_RULESETS`、`FAKE_IP_FILTER` 等

修改后执行构建与自检（Node.js ≥ 18）：

```bash
node scripts/build.js
```

脚本会生成四份产物并自动校验：DNS / Sniffer、规则顺序、目标组存在性、防自引用、伪节点剔除、provider 模式兼容性、MRS `no-resolve` 约束、YAML `include-all` 结构及标量引号。

如需用真实内核校验，先按「独立主配置」方式填好 `proxy-providers`：

```bash
mihomo -t -d <包含 GEOIP.metadb 的目录> -f dist/mihomo-config-mrs.yaml
```

### 自动构建

[`.github/workflows/build.yml`](./.github/workflows/build.yml) 会在以下情况执行 `node scripts/build.js` 并回提交 `dist/` 全部产物：

- 推送到 `main`，且改动涉及 `scripts/**`、`config/**` 或工作流文件
- 每周一北京时间 04:00 定时重建
- 在 Actions 页面手动触发

产物不写入构建时间戳，源码无实质变化时不会产生空提交。

---

## 目录结构

```text
config/direct-domains.txt       置顶直连白名单
scripts/build.js                构建脚本（配置数据 + 运行时模板 + YAML 生成器 + 沙箱自检）
dist/mihomo-config.js           Classical 标准版 JS 覆写脚本（勿手改）
dist/mihomo-config-mrs.js       MRS 全量二进制版 JS 覆写脚本（勿手改）
dist/mihomo-config.yaml         Classical 标准版 YAML 配置 / 覆写（勿手改）
dist/mihomo-config-mrs.yaml     MRS 全量二进制版 YAML 配置 / 覆写（勿手改）
docs/AI-HANDOFF.md              AI / 维护者交接指南（操作流程、硬约束与排障）
.github/workflows/build.yml     CI 自动构建与回提交
```

---

## 设计说明

- **为什么保留置顶白名单**：yfamilys 的 `ai-global.rule` 含字节系、钉钉等国内 CDN 域名，若不加白名单会被判入「🌍 国外 AI」走代理，导致图片 / 静态资源加载失败。
- **为什么不做去广告**：anti-AD 的 payload 为 `+.域名` 的 domain 格式，用 `classical` 加载会逐条报错且大面积失效。如需去广告，建议单独接入 `behavior: domain` 的规则源。

---

## 安全提示

本仓库为公开仓库。请勿提交：

- 含 token 的订阅链接
- 节点密码、UUID、私钥
- 机场域名或个人 `config.local.yaml`

`config.local.yaml` 已在 `.gitignore` 中忽略。

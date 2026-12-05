# Surge Rules

个人维护的 Surge 分流规则集（`RULE-SET` 格式，所有 IP 规则默认附带 `no-resolve`）。

## 规则列表

| 文件 | 用途说明 | Raw 订阅地址 |
| --- | --- | --- |
| `AI.list` | ChatGPT / Claude / Grok / Copilot / Cursor / Perplexity 等主流 AI 服务（不含 Google 系 AI） | `https://raw.githubusercontent.com/kawa11/list/main/AI.list` |
| `Bybit.list` | Bybit 交易所及关联基础设施域名 | `https://raw.githubusercontent.com/kawa11/list/main/Bybit.list` |
| `Emby.list` | 自建 / 常用 Emby 服务器域名 | `https://raw.githubusercontent.com/kawa11/list/main/Emby.list` |
| `Google.list` | Google 全家桶及 Google AI（Gemini / AI Studio 等，不含 YouTube） | `https://raw.githubusercontent.com/kawa11/list/main/Google.list` |
| `Meta.list` | Facebook / Instagram / Threads / Messenger / WhatsApp（含 `AS32934`） | `https://raw.githubusercontent.com/kawa11/list/main/Meta.list` |
| `Netflix.list` | Netflix 流媒体、CDN 与 Open Connect ASN | `https://raw.githubusercontent.com/kawa11/list/main/Netflix.list` |
| `ProxyLite.list` | 常用国外网站、开发资源与 CDN 代理兜底列表 | `https://raw.githubusercontent.com/kawa11/list/main/ProxyLite.list` |
| `Taiwan.list` | 台湾政府、教育、金融监管、银行、券商与电子支付 | `https://raw.githubusercontent.com/kawa11/list/main/Taiwan.list` |
| `Twitch.list` | Twitch 直播与 CDN（含 `AS46489`） | `https://raw.githubusercontent.com/kawa11/list/main/Twitch.list` |
| `YouTube.list` | YouTube 视频、YouTube Music 与关联 CDN | `https://raw.githubusercontent.com/kawa11/list/main/YouTube.list` |

## 推荐 `[Rule]` 加载顺序

Surge 按自上而下的顺序匹配规则，为避免通用 CDN / 关键字或父级域名遮蔽专有规则，建议按以下优先级排列：

1. **`AI.list` 放在 `Meta.list` 之前**：`AI.list` 中的 `imagine.meta.com` 需要优先于 `Meta.list` 中的 `DOMAIN-SUFFIX,meta.com` 命中。
2. **`YouTube.list` 放在 `Google.list` 之前**：`Google.list` 包含 `DOMAIN-KEYWORD,google`、`ggpht.com` 与 `gvt2.com`，需避免提前拦截 YouTube 流量。
3. **各专有列表放在 `ProxyLite.list` 之前**：`ProxyLite.list` 包含 `azureedge.net`、`edgesuite.net`、`bing.com`、`github.io` 等宽泛规则，放在末尾可避免提前截胡 `AI.list`、`Bybit.list`、`Netflix.list`、`Google.list` 等专有分流。

```ini
[Rule]
RULE-SET,https://raw.githubusercontent.com/kawa11/list/main/AI.list,AI
RULE-SET,https://raw.githubusercontent.com/kawa11/list/main/Bybit.list,Bybit
RULE-SET,https://raw.githubusercontent.com/kawa11/list/main/Netflix.list,Netflix
RULE-SET,https://raw.githubusercontent.com/kawa11/list/main/Twitch.list,Twitch
RULE-SET,https://raw.githubusercontent.com/kawa11/list/main/Emby.list,Emby
RULE-SET,https://raw.githubusercontent.com/kawa11/list/main/Taiwan.list,Taiwan
RULE-SET,https://raw.githubusercontent.com/kawa11/list/main/Meta.list,Meta
RULE-SET,https://raw.githubusercontent.com/kawa11/list/main/YouTube.list,YouTube
RULE-SET,https://raw.githubusercontent.com/kawa11/list/main/Google.list,Google
RULE-SET,https://raw.githubusercontent.com/kawa11/list/main/ProxyLite.list,Proxy
```

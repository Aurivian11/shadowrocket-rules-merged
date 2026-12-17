# Shadowrocket 分流配置 · 合并版

在 `AI与谷歌` 里选一次节点，ChatGPT、Claude、Gemini、Google 和 YouTube 就共用这个出口。国内 AI 继续直连。

**[🚀 一键导入小火箭 · 合并版](https://lowertop.github.io/Shadowrocket-First/redirect.html?url=shadowrocket://config/add/https://raw.githubusercontent.com/Aurivian11/shadowrocket-rules-merged/main/%E5%90%88%E5%B9%B6%E7%89%88.conf)**　·　[查看配置](./%E5%90%88%E5%B9%B6%E7%89%88.conf)　·　[配置直链](https://raw.githubusercontent.com/Aurivian11/shadowrocket-rules-merged/main/%E5%90%88%E5%B9%B6%E7%89%88.conf)　·　[切换到分开版](https://github.com/Aurivian11/shadowrocket-rules)

<p align="center">
  <a href="./assets/import.png"><img src="./assets/import.png" width="244" height="244" alt="Shadowrocket 合并版导入二维码"></a><br>
  <strong>扫码导入合并版</strong> · <a href="./assets/import.png">查看大图</a>
</p>

## 如何导入

1. 先在 Shadowrocket 添加自己的节点或订阅。这份配置不提供节点。
2. 在 iPhone 或 iPad 的 Safari 中点击上方「一键导入」，通过 LOWERTOP 跳转页打开 Shadowrocket。回到「配置」页，确认已选用 `合并版.conf`，将首页「全局路由」设为「配置」。
3. 打开代理分组，在 `AI与谷歌` 中选一个具体节点。保持 `PROXY` 时，整个分组都会跟随首页节点切换。
4. 在「配置」中点配置右侧的 ⓘ，打开「规则集 URL」，确认各项都已下载。首次使用时需联网下载远程规则。

**从旧版升级**　先备份自己改过的配置。原来通过本仓库链接导入的 `合并版.conf` 可点「更新配置」，也可以用上方按钮重新导入一次。然后点「使用配置」，核对代理分组的节点选择。只刷新旧版规则集无法加载新增的列表地址。

如果浏览器没有唤起小火箭，在「配置」页点右上角「＋」，粘贴下面的地址下载。

```text
https://raw.githubusercontent.com/Aurivian11/shadowrocket-rules-merged/main/%E5%90%88%E5%B9%B6%E7%89%88.conf
```

<details>
<summary>查看导入地址与跳转说明</summary>

按钮通过 [LOWERTOP 跳转页](https://github.com/LOWERTOP/Shadowrocket-First/blob/main/redirect.html) 打开小火箭。二维码直接使用下方的导入地址，不经过跳转页。

```text
shadowrocket://config/add/https://raw.githubusercontent.com/Aurivian11/shadowrocket-rules-merged/main/%E5%90%88%E5%B9%B6%E7%89%88.conf
```

</details>

## 两个版本怎么选

想让 Gemini 对话、Google 登录和 YouTube 都使用同一个出口，选这个版本。想把 YouTube 和普通 Google 服务放到另一个节点，可用[分开版](https://github.com/Aurivian11/shadowrocket-rules)。

| 服务 | 合并版（本仓库） | [分开版](https://github.com/Aurivian11/shadowrocket-rules) |
| --- | --- | --- |
| ChatGPT、Claude、Grok、Copilot | `AI与谷歌` | `AI` |
| Gemini、AI Studio、NotebookLM、Antigravity | `AI与谷歌` | `AI` |
| Google 搜索、账号、Gmail、地图、Drive、Play、Meet | `AI与谷歌` | `谷歌` |
| YouTube、YouTube Music、视频和缩略图 | `AI与谷歌` | `谷歌` |
| DeepSeek、豆包、Kimi、千问、智谱、元宝、MiniMax | `DIRECT` | `DIRECT` |
| 节点选择 | 选 1 个节点 | 两组分别选节点 |

例如，打开 Gemini 时，`gemini.google.com`、`accounts.google.com` 和 `www.gstatic.com` 都走 `AI与谷歌`。要保持出口稳定，请直接选定节点。

## 其他分流规则

两版当前对下列服务的处理相同。配置自上而下匹配，首条命中生效。`DIRECT` 使用本地网络，`PROXY` 使用首页选中的代理。

| 服务 | 去向 | 默认选择 |
| --- | --- | --- |
| Binance、OKX、Bybit、Gate、TradingView、富途、长桥、老虎等 | `交易所` | `PROXY` |
| TikTok 及其专用视频 CDN | `TikTok` | `PROXY` |
| App Store、iCloud 和 Apple 常规服务 | `苹果服务` | `DIRECT` |
| 哔哩哔哩、短链及相关音视频域名 | `哔哩哔哩` | `DIRECT` |
| 微信、抖音、百度、网易云音乐、豆瓣、微博、知乎、小红书、已列出的银行域名及局域网 | 直连 | `DIRECT` |
| Netflix、Disney+、HBO、Spotify、Telegram、X、Facebook、PayPal、Amazon、GitHub、Microsoft、Sony 和游戏规则集 | 默认代理 | `PROXY` |
| 其余请求 | 按顺序匹配 Global、China、AI 语音地址，再判断地区 | 剩余中国大陆 IP 直连，最后由 `FINAL,PROXY` 处理 |

### 容易混淆的几种情况

- **国内 AI** 按实际访问的域名判断。Kimi、千问等已列出的 `.com` 和 `.ai` 入口也直连。通过第三方平台调用国内模型时，流量跟随平台域名。
- **AI 兼容规则** 中的 Siri、Apple 智能中继、Bing 首页和部分共享验证服务走 `AI与谷歌`。GitHub Copilot 专用接口优先于普通 GitHub 规则。共享主机上的其他请求也可能命中相同策略。
- **富途资讯** 的 `news.futunn.com` 单独走 `PROXY`，其余命中交易规则的请求走 `交易所`。
- **直连解析失败** 时不切换到代理。此设置作用于所有直连域名。访问失败时可先检查本地 DNS。

## 合并版的远程规则

本仓库独立维护合并版的主配置和 16 份自定义规则，不从另一版本的仓库加载文件。只需导入 `合并版.conf`。修改本仓库的列表只影响引用它的配置。

| 本仓库文件 | 包含的服务 | 策略 |
| --- | --- | --- |
| [ChinaAI.list](./ChinaAI.list) | 国内 AI、模型接口和生成工具 | `DIRECT` |
| [Gemini.list](./Gemini.list) | Gemini、AI Studio、NotebookLM、Vertex AI、Antigravity 等 | `AI与谷歌` |
| [YouTube.list](./YouTube.list) | YouTube、视频分发、缩略图 | `AI与谷歌` |
| [Google.list](./Google.list) | 通用 Google API、账号、Workspace、Cloud 和 Meet | `AI与谷歌` |
| [AI.list](./AI.list) | ChatGPT、Claude、Grok、Copilot 及兼容规则 | `AI与谷歌` |
| [Trading.list](./Trading.list) | 交易平台、行情和证券服务 | `交易所` |

[extra 目录](./extra/) 另有 10 份补充规则，覆盖银行、富途资讯、WordPress 文档、流媒体、Apple、TikTok、抖音、哔哩哔哩和其他直连域名。部分列表按优先级拆开，例如 Apple 和 TikTok 的专用 CDN 要在 Microsoft 通用规则之前匹配。

每份主配置引用 47 份规则集和 3 份域名集，其中 34 份由第三方直接提供。[blackmatrix7](https://github.com/blackmatrix7/ios_rule_script/tree/master/rule/Shadowrocket) 提供 Google、YouTube、Google FCM、流媒体和地区等通用规则，[Sukka](https://ruleset.skk.moe/List/ip/ai.conf) 提供 AI 语音 IP。两版各自引用这些上游地址，上游更新可能同时影响两版。

### 添加域名和更新规则

- **只新增域名**　编辑本仓库对应的 `.list`，每行一条。例如 `DOMAIN-SUFFIX,example.com` 也匹配其子域名，`DOMAIN,api.example.com` 只匹配该主机。策略由主配置指定，列表行末不用再写分组。
- **保留匹配顺序**　国内 AI 放在 `ChinaAI.list`，Google AI 专用接口放在 `Gemini.list`。二者都在 Google 通用域名和海外 AI 关键词之前匹配。
- **刷新列表**　列表更新后，点「使用配置」或「编译配置」重新下载规则。若改了分组、列表地址或引用顺序，则要更新主配置。远程更新会覆盖本地改动。
- **检查结果**　在「配置 → 测试规则」分别测试 `gemini.google.com`、`www.google.com` 和 `api.deepseek.com`，预期结果见上表。遇到下载失败，在「规则集 URL」中重试该项。

如遇错分，可在 Shadowrocket 连接记录中核对目标域名、命中规则和实际策略。反馈时只需提供版本、域名和预期去向，请勿附带订阅地址、密钥或完整请求参数。

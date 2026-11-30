# 自定义 Shadowrocket 分流规则

初始核查日期：2026-09-15，后续补充日期见各节。以下 `shadowrocket` 代码块中的非注释规则全部启用；各条规则明确指定 `PROXY` 或 `DIRECT`。
同步脚本按文档顺序提取这些代码块，合并到上游 `[Rule]` 最前面；后续直接编辑此文件即可。

同一份规则也转换到 Clash / Mihomo 的 `clash-rules.yaml`，优先于 Loyalsoldier 上游规则集。Clash 使用方式及支持的转换类型见 [clash/README.md](clash/README.md)。

`DOMAIN` 匹配一个完整域名；`DOMAIN-SUFFIX` 同时覆盖根域名和全部子域名。例如 `tradingview.com` 已覆盖 `www.tradingview.com`、`scanner.tradingview.com`，无需重复添加每个子域名。

本清单依据官方网络文档、官方 API 文档和公开网页中的资源地址整理。它不是手机抓包得出的完整依赖清单；官方端点、页面中发现的主机、为兼容而扩大的范围在下文分别说明。规则控制网络路由，不保证开通地区、账号资格或订阅权限。

## 1. Apple Intelligence、Siri 与 ChatGPT 集成

### 1.1 Apple 官方 AI 网络端点

Apple Intelligence、Siri 和搜索使用[Apple 与微信直连](#apple-与微信直连)规则。Apple 官方列出的网络端点如下。[Apple 企业网络文档](https://support.apple.com/en-us/101555)

| 域名 | 官方描述 / 覆盖范围 |
| --- | --- |
| `apple-relay.cloudflare.com`、`apple-relay.fastly-edge.com`、`cp4.cloudflare.com` | Private Cloud Compute 中继，官方列出 TCP/UDP 443 |
| `apple-relay.apple.com` | Apple Intelligence 扩展，官方列出 TCP/UDP 443 |
| `guzzoni.apple.com` | Siri、听写，TCP 443 |
| `*.smoot.apple.com` | Siri、Spotlight、查询及多款 Apple 应用的搜索，TCP 443 |

### 1.2 ChatGPT、Codex 与 Apple ChatGPT 集成共用规则

以下根据 [OpenAI 官方网络建议](https://help.openai.com/en/articles/9247338) 补充，覆盖 ChatGPT 登录与主要资源，也会影响单独使用 ChatGPT 的流量。它们是兼容补充，不能认定 Siri 每次调用都逐一访问这些主机；Apple 扩展中继和 Apple 登录主机 `humb.apple.com` 走直连。

```shadowrocket
DOMAIN-SUFFIX,chatgpt.com,PROXY
DOMAIN-SUFFIX,openai.com,PROXY
DOMAIN-SUFFIX,oaistatic.com,PROXY
DOMAIN-SUFFIX,oaiusercontent.com,PROXY
DOMAIN-SUFFIX,oaistatsig.com,PROXY
DOMAIN,cdn.openaimerge.com,PROXY
# 登录挑战及账号流程可能使用的共享服务：仅代理具体主机
DOMAIN,challenges.cloudflare.com,PROXY
DOMAIN,cdn.workos.com,PROXY
DOMAIN,forwarder.workos.com,PROXY
DOMAIN,setup.workos.com,PROXY
DOMAIN,images.workoscdn.com,PROXY
DOMAIN,workos.imgix.net,PROXY
```

`openai.com` 已覆盖 `auth.openai.com`、`auth0.openai.com`、`setup.auth.openai.com`、`ios.chat.openai.com` 等子域名。上述范围没有扩大为整个 `cloudflare.com` 或整个第三方云平台。

Codex 的 ChatGPT 登录、OpenAI API 以及 `chatgpt.com` 上的流式连接复用本组规则；具体说明见第 5 节。不要重复添加 `DOMAIN,api.openai.com,PROXY` 等已被后缀规则覆盖的条目。

**可用性限制：** 设备型号、系统版本、语言、购买地区及 Apple 账号地区仍需符合要求。Apple 当前说明：中国大陆购买的支持设备尚不能使用 Apple Intelligence；境外购买设备在中国大陆且账号地区也是中国大陆时也不能使用。代理规则不会改变这些资格条件。参见 [Apple Intelligence 开通说明](https://support.apple.com/en-us/121115)。

## 2. Google Health / Fitbit

Google 官方说明 Fitbit 应用从 2026-05-19 起改为 Google Health，本节覆盖该应用的已知健康服务端点、旧 Fitbit 域名、Google 登录和共享资源；不将 Google Cloud 医疗开发者产品当成消费者应用的必要依赖。

### 2.1 健康服务

```shadowrocket
# Google Health 介绍站，以及官方公开健康 API
DOMAIN-SUFFIX,health.google,PROXY
DOMAIN,health.googleapis.com,PROXY
# Fitbit 旧域名与子服务兼容
DOMAIN-SUFFIX,fitbit.com,PROXY
```

| 规则范围 | 说明 |
| --- | --- |
| `health.google` | Google 健康介绍站及其子域名 |
| `health.googleapis.com` | Google Health 官方公开 API；这不能证明手机应用只使用该 API |
| `fitbit.com` | 包含 `www.fitbit.com`、`api.fitbit.com`、`community.fitbit.com`、`dev.fitbit.com` 等旧入口和子服务；部分入口已迁移或跳转 |

### 2.2 Google 登录、支持与共享资源

```shadowrocket
# OAuth 登录与令牌
DOMAIN,accounts.google.com,PROXY
DOMAIN,oauth2.googleapis.com,PROXY
# Google 账号、产品支持、商店与订阅入口
DOMAIN,myaccount.google.com,PROXY
DOMAIN,support.google.com,PROXY
DOMAIN,policies.google.com,PROXY
DOMAIN,store.google.com,PROXY
DOMAIN,one.google.com,PROXY
DOMAIN,payments.google.com,PROXY
DOMAIN,www.google.com,PROXY
# 官方健康介绍页已引用的字体和图像；后缀范围为共享资源兼容
DOMAIN,fonts.googleapis.com,PROXY
DOMAIN-SUFFIX,gstatic.com,PROXY
DOMAIN-SUFFIX,googleusercontent.com,PROXY
```

Google Health 的官方 OAuth 示例明确使用 `accounts.google.com` 和 `oauth2.googleapis.com`；健康介绍页引用 `fonts.googleapis.com`、`fonts.gstatic.com`、`www.gstatic.com` 和 `lh3.googleusercontent.com`。其余账号、支持及订阅入口是使用相关功能时的兼容补充，并非全部都是后台同步依赖。

`gstatic.com` 和 `googleusercontent.com` 是 Google 共享域名，规则会让其他 Google 产品使用这些域名的资源也走代理。若只想代理健康应用，需根据自己的连接日志缩小范围。

### 2.3 可选：代理整个 google.com

第 7.1 节的 `googleapis.com` 后缀规则也覆盖 Google Health 和 Cloud Healthcare API。

```shadowrocket
# 启用后，全部 google.com 子域名都会走代理
# DOMAIN-SUFFIX,google.com,PROXY
```

Health Connect 是 Android 的本机健康数据存储及共享接口，不是一个靠添加域名就能连上的独立云服务；iPhone 的 Apple Health 数据授权也需要在系统和应用内设置。Google Health Coach / Premium 的资格和地区支持需另外满足。

来源：[Google Health 应用变更说明](https://support.google.com/googlehealth/answer/17068213)、[Google Health API](https://developers.google.com/health/reference/rest)、[OAuth 与首次 API 调用](https://developers.google.com/health/codelabs/make-your-first-api-call)、[Fitbit Web API](https://dev.fitbit.com/build/reference/web-api/)、[Google 健康官网](https://health.google/)、[Health Connect 官方说明](https://developer.android.com/reference/android/health/connect/HealthConnectManager)。

## 3. 嘉信理财 Charles Schwab

```shadowrocket
# 官网、客户登录、国际账户、开户和各类 schwab.com 子服务
DOMAIN-SUFFIX,schwab.com,PROXY
# 客户页面实际引用的嘉信资源域名
DOMAIN-SUFFIX,schwabcdn.com,PROXY
# 国际地区站点（嘉信官网列出）
DOMAIN-SUFFIX,schwab.com.hk,PROXY
DOMAIN-SUFFIX,schwab.co.uk,PROXY
DOMAIN-SUFFIX,schwab.com.sg,PROXY
# thinkorswim 交易平台
DOMAIN-SUFFIX,thinkorswim.com,PROXY
```

| 已被覆盖的地址 | 用途 / 依据 |
| --- | --- |
| `www.schwab.com` | 官网 |
| `client.schwab.com` | 客户登录、账户页面 |
| `client.schwabcdn.com` | 客户登录页实际引用的资源 |
| `international.schwab.com` | 国际客户服务 |
| `eac.schwab.com`、`onboard.schwab.com` | 开户入口 |
| `style.schwab.com`、`rtcontent.schwab.com` | 公开页面引用的样式 / 内容地址 |
| `sws-gateway-nr.schwab.com` | 公开页面引用的网关主机；不能据此推断所有后台接口 |
| `trade.thinkorswim.com` | 嘉信官方确认的 thinkorswim 网页入口 |
| `www.schwab.com.hk`、`www.schwab.co.uk`、`www.schwab.com.sg` | 地区站点，已用独立后缀覆盖 |

### 可选：机构、退休计划及基金服务

以下域名由嘉信官网链接，个人经纪账户通常不需要；使用相应产品时取消注释。

```shadowrocket
# DOMAIN-SUFFIX,schwabinstitutional.com,PROXY
# DOMAIN-SUFFIX,schwabplan.com,PROXY
# DOMAIN-SUFFIX,schwabworkplaceservices.com,PROXY
# DOMAIN-SUFFIX,schwab529plan.com,PROXY
# DOMAIN-SUFFIX,schwabfunds.com,PROXY
# DOMAIN-SUFFIX,csimfunds.com,PROXY
# DOMAIN-SUFFIX,aboutschwab.com,PROXY
```

以上根据[嘉信官网](https://www.schwab.com/)、[客户登录页](https://client.schwab.com/Areas/Access/Login)、[国际开户页](https://eac.schwab.com/content/open-account-international)及 [thinkorswim 官方介绍](https://welcome.schwab.com/content/introduction-to-thinkorswim-web)整理。未登录账户或执行交易，也未核验登录后验证码、文档下载、行情和下单的全部第三方连接；出现具体失败再按日志补充。`schwab.com` 后缀不能覆盖拼写相似但不同的其他域名。

## 4. TradingView 网站、图表与行情

```shadowrocket
# 主站、各地区子站、图表和行情相关子服务
DOMAIN-SUFFIX,tradingview.com,PROXY
# 官方嵌入式行情组件
DOMAIN-SUFFIX,tradingview-widget.com,PROXY
# 官网及图表页实际引用的用户上传资源：只代理具体 CDN 主机
DOMAIN,tradingview-user-uploads.b-cdn.net,PROXY
```

以下是本次从官网和图表页 HTML 中提取的主机示例，均已由 `tradingview.com` 后缀覆盖；用途根据页面配置和名称归类，不代表已验证每项功能。

| 分类 | 已覆盖的主机示例 |
| --- | --- |
| 主站与地区站 | `www.tradingview.com`、`cn.tradingview.com`、`tw.tradingview.com`、`jp.tradingview.com` 等 |
| 静态资源与图标 | `static.tradingview.com`、`s3.tradingview.com`、`s3-symbol-logo.tradingview.com` |
| 实时连接入口 | `pushstream.tradingview.com`；其他位于此后缀下的动态行情主机也会匹配 |
| 筛选器 | `scanner.tradingview.com`、`scanner-backend.tradingview.com`、`screener-facade.tradingview.com`、`screener-storage.tradingview.com` |
| Pine 脚本 | `pine-facade.tradingview.com` |
| 图表与存储 | `charts-storage.tradingview.com`、`crud-storage.tradingview.com` |
| 提醒与通知 | `pricealerts.tradingview.com`、`notifications.tradingview.com` |
| 新闻与日历 | `news-mediator.tradingview.com`、`economic-calendar.tradingview.com`、`chartevents-reuters.tradingview.com` |
| 模拟交易与组合 | `papertrading.tradingview.com`、`papertrading-free.tradingview.com`、`portfolio.tradingview.com` |
| 期权相关 | `options-charting.tradingview.com`、`options-spread-explorer.tradingview.com`、`options-storage.tradingview.com` |
| 社区与支持 | `ideas-uploader.tradingview.com`、`support-middleware.tradingview.com`、`video-ideas.tradingview.com` |
| 其他页面引用 | `ai-copilot.tradingview.com`、`telemetry.tradingview.com` |

来源：[TradingView 官网](https://www.tradingview.com/)、[图表页](https://www.tradingview.com/chart/)、[官方组件文档](https://www.tradingview.com/widget-docs/tutorials/web-components/configuring/)。页面中出现的经纪商推广链接、社交链接或统计服务没有一并当作必要依赖。

网页能够打开不等于行情连接正常。需在实际使用中确认图表能加载、价格持续刷新、Pine 和提醒可用；如连接其他券商，券商自己的域名也需要单独覆盖。不要把 TradingView 的 webhook 发送源 IP 当作手机访问行情的服务器地址。

## 5. Codex、ChatGPT Health 与插件共用服务

### 5.1 Codex 桌面端、CLI、IDE 扩展和 ChatGPT

第 1.2 节已启用 `chatgpt.com`、`openai.com` 及主要资源后缀，因此下列端点无需再加重复规则：

| 场景 | 已覆盖地址 / 说明 |
| --- | --- |
| ChatGPT 登录 | `auth.openai.com` 及其子域名 |
| API 模式 | `api.openai.com`；使用自定义 API 网关时，网关需要自己的域名规则 |
| ChatGPT / Codex 流式连接 | 官方网络文档分别列出 `ws.chatgpt.com` 和 `chatgpt.com` 上的 WebSocket；均使用 TCP 443 |
| 文件与图片 | `files.oaiusercontent.com` 等；由 `oaiusercontent.com` 后缀覆盖 |
| 静态文件与 OpenAI CDN | `oaistatic.com`、`cdn.openai.com`，分别被已有后缀覆盖 |
| 插件入口与身份验证 | ChatGPT/OpenAI 侧复用现有规则；第三方服务授权页和 MCP 地址按实际使用补充 |

以下补齐 [OpenAI 官方网络清单](https://help.openai.com/en/articles/9247338) 的其余服务。它们包含支持、邮件链接、支付脚本和诊断，并非每次对话都必需；设置为代理不等于打开原本关闭的遥测功能。共享服务的相应域名也会影响其他网站使用它们的流量。

```shadowrocket
DOMAIN-SUFFIX,ct.sendgrid.net,PROXY
DOMAIN-SUFFIX,intercom.io,PROXY
DOMAIN-SUFFIX,intercomcdn.com,PROXY
DOMAIN,js.stripe.com,PROXY
DOMAIN,o207216.ingest.sentry.io,PROXY
DOMAIN,o33249.ingest.sentry.io,PROXY
DOMAIN,rum.browser-intake-datadoghq.com,PROXY
```

来源：[Codex 身份验证](https://learn.chatgpt.com/docs/auth)、[OpenAI 网络清单与 WebSocket 要求](https://help.openai.com/en/articles/9247338)、[插件说明](https://learn.chatgpt.com/docs/plugins)、[MCP 配置](https://learn.chatgpt.com/docs/extend/mcp)。这些规则不保证电脑流量经过手机上的 Shadowrocket；桌面端、CLI 和 IDE 所在设备也必须使用相应代理路径。不要把 `localhost` 或 OAuth 回调的 `127.0.0.1` 加入代理。

### 5.2 ChatGPT Health

Health 是 ChatGPT 内的功能，其 ChatGPT 侧流量复用第 1.2 节；核查的官方资料没有提供独立、完整的 Health 网络白名单。不能靠猜测 `health.openai.com` 或某个医疗聚合域名来补全。

以下为官方列出的 One Medical 和 Function Health 数据源增加品牌域名覆盖，用于访问相关网站及位于这些后缀下的授权入口；这不代表已经验证各自授权链上的全部主机。

```shadowrocket
DOMAIN-SUFFIX,onemedical.com,PROXY
DOMAIN-SUFFIX,functionhealth.com,PROXY
```

| 连接方式 | 本机代理需要处理的范围 |
| --- | --- |
| Apple Health | iPhone 本机授权及 ChatGPT 网络连接；不是向一个叫“Apple Health”的云域名请求全部健康数据 |
| WHOOP、Oura、Garmin 等经 Apple Health 分享数据 | 先由对应应用向 Apple Health 分享；不意味着 ChatGPT 直接连接每家设备厂商的云服务 |
| One Medical、Function Health | 上面两条覆盖品牌域名；额外登录提供商按实际跳转地址补充 |
| 医院 / 医疗记录 | 需要实际选择的医疗机构登录入口；没有适用于所有医院的统一域名规则 |

截至本次核查，官方说明 Health 面向符合资格的美国成年账号逐步开放，支持 Web/iOS；**Health 当前不支持 Codex**。添加代理规则不能改变功能资格或让 Codex 获得 Health。来源：[Health 官方说明](https://help.openai.com/en/articles/20001036)、[One Medical](https://www.onemedical.com/)、[Function Health](https://www.functionhealth.com/)。

### 5.3 插件安装与本机开发工具的公共依赖

以下是 GitHub 下载和 npm 包安装的基础路由，供 Codex / Claude Code 等本机工具使用；不代表所有插件都需要全部域名。`github.com` 同时覆盖 `api.github.com`、`codeload.github.com` 等。上游已显式代理 `raw.githubusercontent.com`，本次不重复添加。

```shadowrocket
DOMAIN-SUFFIX,github.com,PROXY
DOMAIN,objects.githubusercontent.com,PROXY
DOMAIN,release-assets.githubusercontent.com,PROXY
DOMAIN,registry.npmjs.org,PROXY
```

插件中的 Python、容器或其他包管理器可能还需要各自源站。企业镜像、自托管 Git/MCP、用户配置的网关地址不在这些公共规则内。GitHub 下载地址依据 [GitHub Codex 项目](https://github.com/openai/codex) 的安装方式与发布资产流程；npm 域名也在下方 Claude Code 官方网络清单中明确列出。

## 6. Claude、Claude Code 与 Claude 浏览器扩展

### 6.1 核心与插件通道

```shadowrocket
# Claude 网页、账号和安装更新
DOMAIN-SUFFIX,claude.ai,PROXY
# Console 登录、OAuth、文档及 claude.com 到 claude.ai 的登录跳转
DOMAIN-SUFFIX,claude.com,PROXY
# 模型 API、MCP 代理及 Anthropic 侧子服务
DOMAIN-SUFFIX,anthropic.com,PROXY
# 浏览器桥接及 Artifact 内容主机
DOMAIN-SUFFIX,claudeusercontent.com,PROXY
# 官方列出的插件元数据，以及旧版本安装更新
DOMAIN,storage.googleapis.com,PROXY
```

| 已覆盖主机 | 官方列出的用途 |
| --- | --- |
| `api.anthropic.com` | 模型请求及 WebFetch 域名检查等 |
| `claude.ai`、`claude.com` | 账号登录与跳转 |
| `platform.claude.com` | Console 认证、OAuth 令牌操作 |
| `mcp-proxy.anthropic.com` | 来自 Claude 账号的 MCP 连接器通道 |
| `downloads.claude.ai` | 插件可执行文件、原生安装与更新 |
| `bridge.claudeusercontent.com` | Claude in Chrome 的 WebSocket 桥接 |
| `*.frame.claudeusercontent.com` | Artifact 文件读取 |
| `storage.googleapis.com` | 插件元数据、旧版本安装更新；这是共享 Google Cloud Storage 主机，会同时代理其他应用访问该主机的流量 |

来源：[Claude Code 官方企业网络配置](https://code.claude.com/docs/en/corporate-proxy)。本次扩大为上述四个服务后缀以覆盖子域名；不表示官方要求代理其全部子服务。npm/GitHub 安装依赖复用第 5.3 节及上游规则。

### 6.2 可选诊断与 Homebrew 安装

以下官方列出的端点仅在相应功能使用时涉及，默认保持注释。服务已经能用时无需为了“完整”强制启用诊断流量。

```shadowrocket
# DOMAIN,http-intake.logs.us5.datadoghq.com,PROXY
# DOMAIN,browser-intake-us5-datadoghq.com,PROXY
# DOMAIN,formulae.brew.sh,PROXY
```

通过 Bedrock、Vertex / Google Cloud 或 Microsoft Foundry 调用 Claude 时，还需要实际云提供商、区域和身份验证端点；这与直接使用 Anthropic API 不同。未使用这些部署方式时不代理整个 `amazonaws.com` 或 Azure 云域名。自定义网关也要按其实际地址补充。

## 7. Gemini 网页 / 应用、AI Studio、API 和开发工具

### 7.1 Gemini 网页与 iOS 应用

```shadowrocket
DOMAIN-SUFFIX,gemini.google.com,PROXY
DOMAIN-SUFFIX,googleapis.com,PROXY
DOMAIN-SUFFIX,clients6.google.com,PROXY
DOMAIN,robinfrontend-pa.googleapis.com,PROXY
DOMAIN,webchannel-robinfrontend-pa.googleapis.com,PROXY
DOMAIN,gemini.app.google,PROXY
DOMAIN,aistudio.google.com,PROXY
# 下列主机实际出现在本次获取的 Gemini 官网 HTML 中
DOMAIN,geminiweb-pa.clients6.google.com,PROXY
DOMAIN,waa-pa.clients6.google.com,PROXY
DOMAIN,push.clients6.google.com,PROXY
DOMAIN,ogads-pa.clients6.google.com,PROXY
DOMAIN,ogs.google.com,PROXY
DOMAIN,content.googleapis.com,PROXY
# 云盘和文档入口，属于文件相关功能的兼容补充
DOMAIN,drive.google.com,PROXY
DOMAIN,docs.google.com,PROXY
```

两个 Robin 主机按 iOS 排障需求显式列出，实际分流会先命中 `googleapis.com` 后缀。其他应用访问 `googleapis.com` 或 `clients6.google.com` 及其子域名时也会走代理。第 2 节已覆盖登录和静态资源所用的域名。

来源：[Gemini 官方登录说明](https://support.google.com/gemini/answer/13278668?hl=en)、[Gemini 官网](https://gemini.google.com/)。页面引用会随版本调整，这不是官方完整白名单。

### 7.2 API、Gemini CLI 与 Code Assist

```shadowrocket
# Gemini Developer API
DOMAIN,generativelanguage.googleapis.com,PROXY
# Google 官方 Code Assist 防火墙文档列出的服务
DOMAIN,cloudcode-pa.googleapis.com,PROXY
DOMAIN,cloudaicompanion.googleapis.com,PROXY
DOMAIN,serviceusage.googleapis.com,PROXY
DOMAIN,cloudresourcemanager.googleapis.com,PROXY
DOMAIN,people.googleapis.com,PROXY
DOMAIN,firebaselogging-pa.googleapis.com,PROXY
DOMAIN,feedback-pa.googleapis.com,PROXY
DOMAIN,apihub.googleapis.com,PROXY
```

这里包含模型、IDE、项目选择、资料、反馈和诊断服务，并非全部是 Gemini 消费者应用的依赖。CLI 根据 Google 登录、API Key 或 Vertex 等认证方式使用不同后台；已覆盖官方 Gemini API 和 Code Assist 常用端点，Vertex 地区端点仍需按实际项目补充。

来源：[Gemini API](https://ai.google.dev/api/generate-content)、[Gemini CLI 认证方式](https://geminicli.com/docs/get-started/authentication/)、[Google Code Assist 网络要求](https://docs.cloud.google.com/gemini/docs/codeassist/set-up-gemini)。

## 8. Meta AI

本节补充日期：2026-09-21。覆盖 Meta AI 网页入口、Meta 账号，以及 Facebook / Instagram 登录和共享资源的兼容范围。

```shadowrocket
# Meta AI 主站及子域名
DOMAIN-SUFFIX,meta.ai,PROXY
# Meta 账号、产品入口及 AI 介绍站（含 accountscenter.meta.com、ai.meta.com）
DOMAIN-SUFFIX,meta.com,PROXY
# Facebook 登录及共享脚本、图片和媒体资源
DOMAIN-SUFFIX,facebook.com,PROXY
DOMAIN-SUFFIX,facebook.net,PROXY
DOMAIN-SUFFIX,fbcdn.net,PROXY
# Instagram 登录及共享媒体资源
DOMAIN-SUFFIX,instagram.com,PROXY
DOMAIN-SUFFIX,cdninstagram.com,PROXY
```

`meta.ai` 后缀已覆盖 `www.meta.ai` 及其他子域名，无需重复添加。Meta 官方介绍确认 Meta AI 网页入口及 Facebook、Instagram 等应用内入口；上述登录和 CDN 后缀属于兼容补充，不是官方公布的完整网络白名单，也不是每次聊天都必需的连接。

Facebook / Instagram 及其 CDN 是共享域名，启用后对应社交平台的其他流量也会走代理。本组不代表 WhatsApp / Messenger 独立应用的完整网络覆盖；具体失败连接仍按客户端日志补充。

来源：[Meta AI 官方介绍](https://ai.meta.com/meta-ai/)、[Meta AI 应用发布说明](https://about.fb.com/news/2025/04/introducing-meta-ai-app-new-way-access-ai-assistant/)。

## 9. PayPal

本节补充日期：2026-09-29。覆盖 PayPal 网站、登录与付款页面、官方静态资源，以及 PayPal.Me 收款链接。

```shadowrocket
# PayPal 网站、登录、结账及其子域名下的 API
DOMAIN-SUFFIX,paypal.com,PROXY
# PayPal 页面和结账组件使用的脚本、图片等资源
DOMAIN-SUFFIX,paypalobjects.com,PROXY
# PayPal.Me 收款链接
DOMAIN-SUFFIX,paypal.me,PROXY
```

`paypal.com` 后缀已覆盖 `www.paypal.com`、`developer.paypal.com` 和其子域名下的 API；`paypalobjects.com` 是 PayPal 官方支付组件文档列出的资源域名。PayPal.Me 使用单独的 `paypal.me` 域名，需要独立规则。这里没有将 Braintree、Venmo 或支付页面上的其他第三方服务一并代理；如实际结账流程还访问其他主机，可按连接记录补充。

来源：[PayPal 支付链接与按钮排查文档](https://developer.paypal.com/payment-links-buttons/troubleshooting/)、[PayPal.Me 官方说明](https://www.paypal.com/us/cshelp/article/paypalme-frequently-asked-questions-help432)。

## 10. SwingVision 全服务直连

本节补充及扩大检索日期：2026-11-11。按用户要求，所有可确认属于 SwingVision 的服务连接均使用直连，包括主站、认证、API、上传、下载、播放及 CDN，不限视频上传。将 SwingVision 自有域名、DNS 已确认的 API / CDN 原始主机及已识别的生产存储桶设为 `DIRECT`，优先于上游 Amazon / AWS 代理规则及最终代理规则。

```shadowrocket
# SwingVision 主站、API 和 CDN（包括 api.swing.tennis、cdn.swing.tennis）
DOMAIN-SUFFIX,swing.vision,DIRECT
DOMAIN-SUFFIX,swing.tennis,DIRECT
# DNS 已确认的 CDN / API CNAME 目标：仅补充直接以原始主机名访问的情况
DOMAIN,d2e4zd6qaudbjo.cloudfront.net,DIRECT
DOMAIN,production-swing-api-1378744981.us-west-2.elb.amazonaws.com,DIRECT
# 官网生产环境 Sentry 错误上报主机；仅匹配该主机，不放行整个 Sentry
DOMAIN,o4505088063242240.ingest.us.sentry.io,DIRECT
# 官方公开演示接口中实际出现的生产 S3 存储桶主机
DOMAIN,production-swing-tennis.s3.us-west-2.amazonaws.com,DIRECT
# 同一存储桶的标准、旧区域、双栈及传输加速地址：兼容补充，未实测手机上传
DOMAIN,production-swing-tennis.s3.amazonaws.com,DIRECT
DOMAIN,production-swing-tennis.s3-us-west-2.amazonaws.com,DIRECT
DOMAIN,production-swing-tennis.s3.dualstack.us-west-2.amazonaws.com,DIRECT
DOMAIN,production-swing-tennis.s3-accelerate.amazonaws.com,DIRECT
DOMAIN,production-swing-tennis.s3-accelerate.dualstack.amazonaws.com,DIRECT
```

依据：[SwingVision 官网公开脚本](https://swing.vision/static/js/main.77cc9bd0.js) 指定 API 为 `api.swing.tennis`、资源 CDN 为 `cdn.swing.tennis`；[官网公开演示比赛接口](https://api.swing.tennis/v1/matches/sw1-eSX_5dE) 返回的视频地址使用该 CDN，队伍标志地址使用 `production-swing-tennis.s3.us-west-2.amazonaws.com`。这确认了生产桶的归属，**并不证明手机视频一定上传到这个桶，也不构成完整上传域名清单**。

其余 S3 主机按同一桶和区域组合，属于兼容范围，格式依据 [AWS 虚拟主机地址](https://docs.aws.amazon.com/AmazonS3/latest/userguide/VirtualHosting.html)、[双栈端点](https://docs.aws.amazon.com/AmazonS3/latest/developerguide/dual-stack-endpoints.html) 和 [传输加速端点](https://docs.aws.amazon.com/AmazonS3/latest/userguide/transfer-acceleration.html)。不将整个 `amazonaws.com`、`cloudfront.net` 或共享 S3 区域端点设为直连。

2026-11-23 周检补充：[当日官网前端脚本](https://swing.vision/static/js/main.1791f2e8.js) 的 Sentry 初始化配置在 `environment: "production"` 下使用 `o4505088063242240.ingest.us.sentry.io`，因此按全服务直连要求新增该精确主机。仅记录主机名，不保存完整 DSN 或密钥；[Sentry 官方 DSN 说明](https://docs.sentry.io/concepts/key-terms/dsn-explainer/) 确认其中 HOST 指向事件接收服务器。本项属于网页错误监控与遥测，不是已确认的 iOS 视频上传地址；不扩展到 `sentry.io` 或 `ingest.us.sentry.io` 后缀。公开演示接口及 API / CDN CNAME 仍与原记录一致；本次证书查询返回 HTTP 502，未用于推断新增域名。

2026-11-11 检索与核实结果：

| 检索对象 | 证据与结论 | 规则处理 |
| --- | --- | --- |
| 官网公开脚本 | `getUploadPartUrls` 从 `/v1/video_review_requests/{id}/coach_video_upload_part_urls` 获取地址，分片通过 HTTP PUT 发往返回的 `url`；附件上传也使用 API 返回的 `upload_url` / `part_urls`。这些是网页教练视频及附件上传代码，不能直接当成 iOS 比赛备份的实现证明 | 保留 API 域名直连；URL 路径本身不是新的域名规则 |
| 当前 DNS | `Resolve-DnsName -Type CNAME` 返回 `cdn.swing.tennis → d2e4zd6qaudbjo.cloudfront.net`，`api.swing.tennis` 和 `api.swing.vision → production-swing-api-1378744981.us-west-2.elb.amazonaws.com` | 新增两个精确主机作为兼容补充；通过原自有域名访问本来就已覆盖，CNAME 不意味着必须另加规则，也不能证明原始主机被手机直接请求 |
| 当前公开演示接口 | 网球、匹克球和板式网球演示的 `video_url` 均使用 `cdn.swing.tennis`；部分队伍标志使用已识别的 S3 桶 | 保留现有范围；播放地址不能证明上传地址 |
| 历史公开接口 | [2024-03 公开比赛列表存档](https://web.archive.org/web/20240319211411/https://api.swing.tennis/v1/matches?page=0&privacy_type=public&session_type=all&sport_type=tennis) 及 [2024-12 比赛接口存档](https://web.archive.org/web/20241220173517/https://api.swing.tennis/v1/matches/sw2-gc9XgBw) 仍出现同一 CDN / 生产桶，未发现额外视频存储主机 | 没有据此添加其他桶名 |
| 证书记录 | [swing.tennis](https://crt.sh/?q=%25.swing.tennis) 和 [swing.vision](https://crt.sh/?q=%25.swing.vision) 的证书记录包含 API、CDN 及其他自有子域名，均落在现有两条后缀规则内 | 不重复添加已覆盖的子域名 |
| AWS 使用情况 | [Mission 的 SwingVision 客户案例](https://www.missioncloud.com/swingvision) 确认使用 AWS / S3，但未公布手机上传域名或完整桶清单 | 不扩大到整个 AWS |

另检索了中英文上传 / VPN / Shadowrocket / Clash 讨论、GitHub 仓库与 issues；未找到可核验的 iOS 上传抓包白名单。排除了同名项目和第三方 SwingVision 数据导入工具的自有上传服务。urlscan、grep.app 接口返回 HTTP 429，官网脚本引用的 source map 返回 404，未能据此补充证据。对已识别 S3 桶上的同一演示视频路径作匿名 HEAD 请求返回 403，不能据此确认该桶是否存放该视频。本轮未发起真实视频上传，也未取得手机端临时上传 URL。

域名规则无法区分同一主机上的上传与下载，所以匹配上述域名的网页、API、播放及下载也会直连。使用 `DIRECT` 而非自动回退策略：命中后即使直连失败，也不会由这条规则自动改走代理。

**验收：** 更新并启用配置，暂停旧上传连接后重新上传一小段视频，在连接记录中确认大流量上传的目标主机和命中策略为 `DIRECT`。如果仍出现 `PROXY`，需要按实际上传主机补充精确规则；若使用共享 S3 主机且桶名只在 HTTPS 路径中，现有域名规则无法单独识别该桶。未经手机上传记录核实，不能保证所有视频上传均已覆盖。

**无上传记录时的可靠做法：** 按当前仅连接 Wi-Fi 后开始上传的使用方式，应在接入 Wi-Fi **之前**断开 Shadowrocket VPN，确认断开后再连接 Wi-Fi，并保持 VPN 关闭直到上传完成。“打开 App 时断开 VPN”不能覆盖连接 Wi-Fi 后触发的后台上传；“离开 App”也不代表上传结束。

可用快捷指令的 [Wi-Fi 接入触发器](https://support.apple.com/en-ae/guide/shortcuts/apde31e9638b/ios)，选择任意网络或指定网络，接入后执行“设置 VPN → 断开 Shadowrocket”，减少手动操作；Apple 官方说明 [设置 VPN 动作支持连接、断开及按需连接设置](https://support.apple.com/en-gb/101583)。但该触发器在接入后才运行，不能保证先于上传开始，因此不作为零代理流量的保证。这会影响整台手机；若启用了按需连接或其他自动重连，上传期间也要避免其重新连接。

每周维护：已在 Codex 当前会话创建“每周扫描 SwingVision 直连域名”任务，每周一北京时间 10:00 检索新增服务域名。确认归属、去除已覆盖项后补充 DIRECT 规则及来源，生成全部配置和独立规则集，通过测试后自动 commit 并 push 到 GitHub main；没有实质变化时不创建提交。此任务由本地 Codex 调度，与 GitHub 每日上游同步分开，运行时需要电脑及应用保持运行。

## 11. uSMART / 盈立证券直连

本节补充日期：2026-11-17。按用户要求，已确认的 uSMART 官网、地区入口、接口、下载及资源地址使用 `DIRECT`，优先于上游分流和最终代理规则。后缀规则同时覆盖根域名及全部子域名。

```shadowrocket
# 全球站、香港 / 新加坡站及旧版入口
DOMAIN-SUFFIX,usmartglobal.com,DIRECT
DOMAIN-SUFFIX,usmartsecurities.com,DIRECT
DOMAIN-SUFFIX,usmart.hk,DIRECT
DOMAIN-SUFFIX,usmart.sg,DIRECT
DOMAIN-SUFFIX,usmartsg.com,DIRECT
DOMAIN-SUFFIX,usmart66.com,DIRECT
DOMAIN-SUFFIX,usmart8.com,DIRECT
# 官方联系方式使用的域名，以及 App 生产配置中的资讯资源域名
DOMAIN-SUFFIX,usmarthk.com,DIRECT
DOMAIN-SUFFIX,usmartfinance.com,DIRECT
# 官方 App 内的移动页面和 BeeRich 内容入口
DOMAIN-SUFFIX,ylzqhk.com,DIRECT
DOMAIN,global.beerichinvest.com,DIRECT
# 官网链接的美国站和集团站
DOMAIN-SUFFIX,usmartcapital.com,DIRECT
DOMAIN-SUFFIX,usmartgroup.com,DIRECT
# 官网脚本引用的接口、移动端资源和统计服务
DOMAIN-SUFFIX,yxzq.com,DIRECT
# 官网引用的专用客服和 App 跳转入口
DOMAIN,yxzq.udesk.cn,DIRECT
DOMAIN,usmarthk.onelink.me,DIRECT
# 官网及下载脚本中实际出现的静态资源和下载桶，仅匹配具体主机
DOMAIN,web-static-prd-1257884527.cos.accelerate.myqcloud.com,DIRECT
DOMAIN,web-static-prd-hongkong-1437675564.cos.accelerate.myqcloud.com,DIRECT
DOMAIN,web-static-sg-prd-singapore-1437682127.cos.accelerate.myqcloud.com,DIRECT
DOMAIN,web-static-sg-prd-singapore-1257884527.cos.ap-singapore.myqcloud.com,DIRECT
DOMAIN,jy-common-prd-1257884527.cos.ap-guangzhou.myqcloud.com,DIRECT
DOMAIN,jy-common-sg-prd-singapore-1257884527.cos.ap-singapore.myqcloud.com,DIRECT
# 香港下载页及官方行情文档引用的其他专用资源桶
DOMAIN,hq-prod-news-server-hongkong-1319870113.cos.accelerate.myqcloud.com,DIRECT
DOMAIN,pc-usmart-prd-hk-1319870113.cos.ap-hongkong.myqcloud.com,DIRECT
DOMAIN,jy-common-sg-prd-singapore-1437682127.cos.accelerate.myqcloud.com,DIRECT
DOMAIN,jy-common-prd-hongkong-1257884527.cos.ap-hongkong.myqcloud.com,DIRECT
# 官方 App 生产配置中的交易、行情、期权行情、资讯和文件备用 IP
# shortcut: 固定 IP 来自 Android 11.0.3 内置生产配置，线路变更或 iOS 日志出现新 IP 时重新核实
IP-CIDR,139.199.139.211/32,DIRECT,no-resolve
IP-CIDR,124.156.123.52/32,DIRECT,no-resolve
IP-CIDR,139.199.43.245/32,DIRECT,no-resolve
IP-CIDR,120.77.150.199/32,DIRECT,no-resolve
IP-CIDR,47.240.105.222/32,DIRECT,no-resolve
IP-CIDR,120.77.252.10/32,DIRECT,no-resolve
IP-CIDR,47.112.163.19/32,DIRECT,no-resolve
IP-CIDR,3.33.131.232/32,DIRECT,no-resolve
IP-CIDR,47.242.182.40/32,DIRECT,no-resolve
IP-CIDR,139.199.139.236/32,DIRECT,no-resolve
IP-CIDR,124.156.123.105/32,DIRECT,no-resolve
IP-CIDR,139.199.139.235/32,DIRECT,no-resolve
IP-CIDR,124.156.123.104/32,DIRECT,no-resolve
# 2026-11-17 行情线路接口实时返回的 TCP 主节点（端口 21000 / 26000）
IP-CIDR,47.239.19.15/32,DIRECT,no-resolve
IP-CIDR,47.242.186.255/32,DIRECT,no-resolve
```

依据：[全球站下载页](https://www.usmartglobal.com/download)、[香港官网](https://hk.usmartglobal.com/zh-hk)、[新加坡官网](https://www.usmart.sg/)、[全球站页面脚本](https://www.usmartglobal.com/_nuxt/8d147ed.js)、[全球站接口配置脚本](https://www.usmartglobal.com/_nuxt/867a928.js)和[香港站应用脚本](https://hk.usmartglobal.com/hk/assets/js/app.109cda.js)。其中 `jy.yxzq.com`、`jy.usmartsg.com`、`hz.usmartsg.com`、`m.usmartsg.com`、`m-dl.yxzq.com` 已被相应后缀覆盖；`usmart8.com` 是香港站脚本引用的兼容入口。官方 [Open API 文档](https://api-doc.usmart.sg/) 也由 `usmart.sg` 覆盖。

**2026-11-17 行情连接补充：** 用户反馈开启 Shadowrocket 后行情不可用。进一步检查[香港官方下载页](https://hk.usmartglobal.com/zh-hk/download)所发布的 [Android 11.0.3 安装包](https://hk-static.usmartglobal.com/admin/app-version-file/2026-11-10/cfbba963-ea57-4c2b-a5c6-1b0b7ca51975/usmart-client-11.0.3-202611102004-release.apk)，通过 HTTP Range 读取 ZIP 条目并解压 `assets/PATH_SETTING_PRD`，没有安装或执行 App。该文件明确列出域名与备用 IP，上一版仅有域名规则，无法覆盖没有域名映射的纯 IP 连接。这是已确认的规则缺口，尚不能认定为用户手机故障的唯一原因。

| 内置生产配置项 | 域名 | 备用 IP（去重前，均为精确 `/32` 直连） |
| --- | --- | --- |
| `jy_center` | `jy.yxzq.com` | `139.199.139.211`、`124.156.123.52` |
| `quote_info_center` | `hz.yxzq.com` | `139.199.43.245`、`124.156.123.52`、`120.77.150.199`、`47.240.105.222`、`120.77.252.10` |
| `option_quote_info_center` | `hz.usmartsg.com` | `47.112.163.19`、`3.33.131.232`、`47.242.182.40` |
| `zx_center` | `hz.yxzq.com` | `139.199.139.236`、`124.156.123.105` |
| `wj_center` | `wj.yxzq.com` | `139.199.139.235`、`124.156.123.104` |
| `img` | `news-hk.usmartfinance.com` | 无 |

`usmarthk.com` 见[官方联系方式](https://www.usmart.hk/mainland/about-us/contact-us)；其他新增资源主机来自香港下载页和[官方基础报价文档](https://jy-common-prd-hongkong-1257884527.cos.ap-hongkong.myqcloud.com/open-api/%E5%9F%BA%E7%A4%8E%E5%A0%B1%E5%83%B9%E9%96%8B%E6%94%BEAPI%28%E7%B9%81%29_20201029.pdf)。[官方基础行情 API](https://api-doc.usmart8.com/zh-hk/quote-base.html) 和[行情推送文档](https://api-doc.usmart.sg/quote-push.html)分别列出 `open-hz.yxzq.com:8443` 和 `open-hz.usmartsg.com:8443`，已由现有后缀规则覆盖；域名规则不限端口，不需要将全部 8443 流量改为直连。

同一安装包的 `classes6.dex` / `classes7.dex` 包含 `m.ylzqhk.com`，`classes7.dex` / `classes8.dex` 包含 `global.beerichinvest.com` 的内容入口，因此补充直连；第三方 SDK 中的测试 IP、推送厂商 IP、文档链接和社交分享平台不据此当作行情线路。Android 证据用于补充已知地址，不能证明 iOS 使用完全相同的线路。

**实时 TCP 行情线路：** `classes7.dex` 包含 `/quotes-tcpslb/api/v1/tcpnodes` 路径。2026-11-17 匿名 GET [香港行情线路接口](https://hz.yxzq.com/quotes-tcpslb/api/v1/tcpnodes)返回 `code: 0`、`masterAddr: "47.239.19.15:26000"`，复查返回同 IP 的 `21000` 端口；[新加坡行情线路接口](https://hz.usmartsg.com/quotes-tcpslb/api/v1/tcpnodes)返回 `47.242.186.255:26000`；App 同时引用的 [HKST 行情线路接口](https://hz-hkst.yxzq.com/quotes-tcpslb/api/v1/tcpnodes)返回 `47.240.105.222:21000`。三个 IP 均已添加精确 `/32` 直连，不仅覆盖 HTTPS。服务端可动态分配其他线路，这些返回不等于所有地区、账户或未来时间的完整节点清单；未登录账户或发起下单。

**Shadowrocket 验收：** 手动更新并启用本仓库的 `sr_cnip.conf`，确认“全局路由”为“配置”；退出盈立 App，断开并重新连接 Shadowrocket，再打开行情，避免沿用旧连接。在连接记录中检查行情域名或 IP 是否命中 `DIRECT`。如果仍不可用，临时切到全局“直连”作对照，再恢复“配置”：全局直连可用而配置模式不可用时，需按失败连接的域名 / IP 补充；全局直连也不可用但关闭 Shadowrocket 可用时，仅追加域名无法解释全部问题，应继续检查 DNS 或 VPN 兼容性。

这些是公开页面、脚本及 Android 安装包可确认的地址，不是 iOS 抓包得出的完整交易依赖清单；内置备用线路可能由服务端更新，不能保证仍全部使用。精确 IP 规则会让访问同一 IP 的其他连接也直连，但未扩大到云厂商网段。没有将整个 `myqcloud.com`、`udesk.cn`、`onelink.me` 或共享统计 / 客服平台设为直连。命中 `DIRECT` 后不会因直连失败自动回退到代理。

## Apple 与微信直连

Apple 账户、App Store、iCloud、推送、系统更新、新闻和地图使用直连。Siri、听写、搜索和 Apple 扩展中继由 `apple.com` 覆盖。共享服务按 Apple 专用主机或子域匹配，优先于上游的 Apple News 和 CDN 代理规则。

```shadowrocket
DOMAIN-SUFFIX,apple.com,DIRECT
DOMAIN-SUFFIX,apple.com.cn,DIRECT
DOMAIN-SUFFIX,apple.cn,DIRECT
DOMAIN-SUFFIX,icloud.com,DIRECT
DOMAIN-SUFFIX,icloud.com.cn,DIRECT
DOMAIN-SUFFIX,icloud-content.com,DIRECT
DOMAIN-SUFFIX,icloud-content.com.cn,DIRECT
DOMAIN-SUFFIX,me.com,DIRECT
DOMAIN-SUFFIX,cdn-apple.com,DIRECT
DOMAIN-SUFFIX,mzstatic.com,DIRECT
DOMAIN-SUFFIX,aaplimg.com,DIRECT
DOMAIN-SUFFIX,apple-dns.net,DIRECT
DOMAIN-SUFFIX,apple-mapkit.com,DIRECT
DOMAIN-SUFFIX,apple-cloudkit.com,DIRECT
DOMAIN-SUFFIX,apple.news,DIRECT
DOMAIN-SUFFIX,apple.comscoreresearch.com,DIRECT
DOMAIN,apple-relay.cloudflare.com,DIRECT
DOMAIN,apple-relay.fastly-edge.com,DIRECT
DOMAIN,cp4.cloudflare.com,DIRECT
DOMAIN-SUFFIX,apple.com.akadns.net,DIRECT
DOMAIN-SUFFIX,origin-apple.com.akadns.net,DIRECT
DOMAIN-SUFFIX,ls-apple.com.akadns.net,DIRECT
DOMAIN-SUFFIX,icloud.com.akadns.net,DIRECT
DOMAIN-SUFFIX,push-apple.com.akadns.net,DIRECT
DOMAIN-SUFFIX,itunes-apple.com.akadns.net,DIRECT
DOMAIN-SUFFIX,cdn-apple.com.akadns.net,DIRECT
DOMAIN-SUFFIX,apple-support.akadns.net,DIRECT
IP-CIDR,17.0.0.0/8,DIRECT,no-resolve
```

微信消息、公众号、小程序、支付和媒体资源使用以下规则。图片和头像按微信使用的主机匹配。[微信域名参考](https://github.com/blackmatrix7/ios_rule_script/blob/master/rule/Surge/WeChat/WeChat.list)

```shadowrocket
DOMAIN-SUFFIX,weixin.qq.com,DIRECT
DOMAIN-SUFFIX,wx.qq.com,DIRECT
DOMAIN-SUFFIX,wxs.qq.com,DIRECT
DOMAIN,weixin110.qq.com,DIRECT
DOMAIN-SUFFIX,weixin.com,DIRECT
DOMAIN-SUFFIX,wechat.com,DIRECT
DOMAIN-SUFFIX,weixinbridge.com,DIRECT
DOMAIN-SUFFIX,weixinsxy.com,DIRECT
DOMAIN-SUFFIX,servicewechat.com,DIRECT
DOMAIN-SUFFIX,serviceweixin.com,DIRECT
DOMAIN-SUFFIX,wxapp.tc.qq.com,DIRECT
DOMAIN-SUFFIX,wxaurl.cn,DIRECT
DOMAIN-SUFFIX,wxmpurl.cn,DIRECT
DOMAIN-SUFFIX,tenpay.com,DIRECT
DOMAIN-SUFFIX,wechatpay.cn,DIRECT
DOMAIN-SUFFIX,wechatpay.com,DIRECT
DOMAIN-SUFFIX,wechatpay.com.hk,DIRECT
DOMAIN-SUFFIX,wechatpay-global.com,DIRECT
DOMAIN-SUFFIX,wx.gtimg.com,DIRECT
DOMAIN,wx.qlogo.cn,DIRECT
DOMAIN,thirdwx.qlogo.cn,DIRECT
DOMAIN,wx.qpic.cn,DIRECT
DOMAIN,mmbiz.qpic.cn,DIRECT
DOMAIN,mmbiz.qlogo.cn,DIRECT
DOMAIN,vweixinf.tc.qq.com,DIRECT
DOMAIN-SUFFIX,vweixinthumb.tc.qq.com,DIRECT
DOMAIN,apd-pcdnwxlogin.teg.tencent-cloud.net,DIRECT
```

## 12. 插件与连接器的范围边界

- **本机发起的连接：** 浏览器 OAuth、CLI / IDE 的 MCP、本地插件下载等，只有流量经过 Shadowrocket 时才受本文件控制。第三方授权平台可能需要额外域名。
- **云端发起的连接：** 例如 Claude 官方说明的自定义远程连接器由 Anthropic 云端访问 MCP 服务器；本机加代理规则不会改变云端到目标服务的网络。来源：[Claude 连接器说明](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities)。
- **任意插件：** GitHub、Google Drive、Slack、Notion、医院门户及自建 MCP 的依赖各不相同，没有能保证所有插件均可用的一组固定域名。这里补齐 AI 平台公共通道、安装源及明确命名的 Health 数据源；新增具体插件时依据该插件的实际端点扩充。
- **流式及语音：** 规则可匹配域名，但无法让节点自动获得 WebSocket 或 UDP 支持。OpenAI 官方另列 ChatGPT Voice 的 UDP 3478 与动态 IP 清单；本文件没有静态复制这些 IP，不能声称覆盖所有直接 IP 语音连接。参见第 5.1 节官方网络文档。

## 13. 使用与验证

1. 将此文件提交到 `main`，工作流会生成 `sr_cnip.conf`；也可本地执行 `node --test` 和 `node scripts/sync.mjs`。
2. 在 Shadowrocket 更新并启用该远程配置，使用按配置分流的模式；确认 `PROXY` 对应可用节点。
3. 分别触发 Siri / ChatGPT、Codex、Claude / Claude Code、Gemini、Health 登录同步、嘉信登录和 TradingView 图表，查看连接记录里的实际主机、命中规则与连接结果。
4. 如果特定操作失败，记录失败时间和主机，再添加精确域名。无需为已被后缀覆盖的子域名重复加规则，也不要把整个共享 CDN 的 IP 段加入代理。

本轮验证限于规则提取、合并顺序和生成文件，并未在你的手机、账号和代理节点上进行端到端验证。上游配置的其他设置仍可能影响连接，特别是 DNS、系统绕过、客户端工作模式和 MITM。

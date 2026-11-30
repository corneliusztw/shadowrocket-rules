# Shadowrocket / Clash 自用规则

每天北京时间 **09:00**，GitHub Actions 下载[上游 sr_cnip.conf](https://johnshall.github.io/Shadowrocket-ADBlock-Rules-Forever/sr_cnip.conf)，合并 [自定义规则](custom-rules.md)，更新仓库根目录的 `sr_cnip.conf`。内容未变化时不产生提交；下载或校验失败时保留上一版配置，Actions 会显示失败。

同一任务也同步 [Loyalsoldier/clash-rules](https://github.com/Loyalsoldier/clash-rules) 的规则集，生成 [clash-rules.yaml](clash-rules.yaml) 并镜像规则数据到 `clash/providers/`。两个版本复用同一份自定义 Markdown。

## Clash / Mihomo 规则地址

Clash Verge 需要自动同步自定义规则时，使用 [clash-verge-rules.yaml](clash-verge-rules.yaml) 作为订阅扩展配置；它引用独立的 [custom-proxy.yaml](clash/providers/custom-proxy.yaml) 和 [custom-direct.yaml](clash/providers/custom-direct.yaml)，客户端每隔 24 小时拉取。将片段中的 `PROXY` 映射为已有代理组。详见 [Clash 使用说明](clash/README.md)。

https://raw.githubusercontent.com/corneliusztw/shadowrocket-rules/main/clash-rules.yaml

这是规则配置片段，包含 `rule-providers` 和 `rules`，需合并到你已有的节点配置，并提供名为 `PROXY` 的策略组。它不是完整节点订阅。Clash 版采用国内及局域网直连、其余流量代理，不包含广告屏蔽；自定义规则优先。[合并方法、更新方式及策略说明](clash/README.md)。

## Shadowrocket 配置地址

https://raw.githubusercontent.com/corneliusztw/shadowrocket-rules/main/sr_cnip.conf

将此链接添加为 Shadowrocket 的远程配置，启用该配置并在客户端设置中开启配置自动更新。仓库同步和手机拉取是两件事：手机的具体更新时间取决于客户端设置。

**此地址需要仓库为公开仓库才能供客户端直接访问。** 私有仓库的文件不能通过普通公开链接读取；不要把 GitHub 访问令牌写入配置文件。

## 填写自定义规则

已在 [custom-rules.md](custom-rules.md) 分组启用 ChatGPT / Codex / ChatGPT Health、Claude / Claude Code、Gemini / AI Studio / Code Assist、Meta AI、Google Health / Fitbit、嘉信理财 / thinkorswim 和 TradingView 的代理规则，附有域名用途、官方来源及可选规则。插件覆盖公共通道与安装依赖，第三方授权和自建 MCP 仍按实际服务扩充。

Apple 服务（含 Apple Intelligence / Siri、iCloud、App Store）和微信常用服务已设为直连，详见 [Apple 与微信直连](custom-rules.md#apple-与微信直连)。

另已添加 SwingVision 自有域名、DNS 已确认的 API / CDN 原始主机及已识别生产存储桶的直连规则，具体覆盖范围、检索证据和上传验证步骤见 [SwingVision 全服务直连](custom-rules.md#10-swingvision-全服务直连)。手机端完整上传域名仍需结合连接记录核实。

uSMART / 盈立证券的已确认官网、地区入口、接口、下载及资源域名，以及官方 App 内置的行情、期权行情等备用 IP 均已设为直连，详见 [uSMART 直连规则及来源](custom-rules.md#11-usmart--盈立证券直连)。Shadowrocket 更新后需启用该配置、将全局路由设为“配置”，并重新建立行情连接；iOS 实际使用的全部线路仍需结合连接记录核实。

编辑其中的 `shadowrocket` 代码块即可修改；以 `#` 开头的可选规则默认不生效。提交到 `main` 后立即触发同步，也可以在 Actions → Sync Shadowrocket and Clash rules → Run workflow 手动运行。

规则插入上游 `[Rule]` 的最前面。Shadowrocket 的整个 `[General]` 区块取自 [shadowrocket-general.conf](scripts/shadowrocket-general.conf)，上游该区块的新设置需手动合入。直接修改生成的 `sr_cnip.conf` 会在下次同步时被覆盖。

## 运行方式

- GitHub Actions：默认分支应为 `main`，允许 Actions 运行及工作流写入仓库；使用内置 `GITHUB_TOKEN`，无需额外密钥。
- 本地：安装 Node.js 24，执行 `npm ci --ignore-scripts`、`npm test`，再执行 `npm run sync` 同步两个版本。只生成 Shadowrocket 可运行 `node scripts/sync.mjs`；只生成 Clash 可运行 `node scripts/sync-clash.mjs`。
- 测试覆盖规则优先级、空规则、Markdown 提取、上游异常和章节保留。

GitHub 定时任务可能排队延迟，并不保证 09:00 准点完成；公开仓库连续 60 天没有活动时，定时工作流可能自动停用，届时需要在 Actions 中重新启用。参见 [GitHub 调度文档](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule)。

## 上游来源

配置来源于 [Johnshall/Shadowrocket-ADBlock-Rules-Forever](https://github.com/Johnshall/Shadowrocket-ADBlock-Rules-Forever)，保留上游署名及配置内容。当前选用的 `sr_cnip.conf` 是国内外分流版本，上游注明不包含广告过滤。

# Shuijiao-Rules

[English](README.en.md)

水饺自用的 Surge / Mihomo 分流规则。仓库只保留两个规则目录：`Surge/` 和 `Mihomo/`。

- 主要参考：[`SukkaW/Surge`](https://github.com/SukkaW/Surge)、[`blackmatrix7/ios_rule_script`](https://github.com/blackmatrix7/ios_rule_script) 与 [`v2fly/domain-list-community`](https://github.com/v2fly/domain-list-community)
- 补充交叉核对：[`ACL4SSR/ACL4SSR`](https://github.com/ACL4SSR/ACL4SSR)、[`MetaCubeX/meta-rules-dat`](https://github.com/MetaCubeX/meta-rules-dat)；按分类补缺，不无条件合并全部上游规则，共同上游不视为独立佐证
- 去广告规则：`Ads` 来源于 [`TG-Twilight/AWAvenue-Ads-Rule`](https://github.com/TG-Twilight/AWAvenue-Ads-Rule)，推荐搭配 `REJECT` 策略使用
- 输出格式：Surge 使用 `.list`，Mihomo 使用 `behavior: classical` 的 `.yaml`
- 内容一致：同名的 Surge 与 Mihomo 文件使用同一份规则内容，只是文件格式不同
- CDN 规则：已经合并进 `Proxy`，不单独提供 `CDN` 文件
- MTProto DC 配置：使用 Surge 官方生成器每日自动更新 `Surge/mtproto-dc-config.json`
- 更新时间：`2026-12-27`

## 规则列表

| 规则 | 条数 | Surge | Mihomo |
|---|---:|---|---|
| `Telegram` | `49` | `Surge/Telegram.list` | `Mihomo/Telegram.yaml` |
| `GitHub` | `62` | `Surge/GitHub.list` | `Mihomo/GitHub.yaml` |
| `AWS` | `245` | `Surge/AWS.list` | `Mihomo/AWS.yaml` |
| `AI` | `1321` | `Surge/AI.list` | `Mihomo/AI.yaml` |
| `Speedtest` | `1446` | `Surge/Speedtest.list` | `Mihomo/Speedtest.yaml` |
| `Crypto` | `373` | `Surge/Crypto.list` | `Mihomo/Crypto.yaml` |
| `Google` | `958` | `Surge/Google.list` | `Mihomo/Google.yaml` |
| `Apple` | `188` | `Surge/Apple.list` | `Mihomo/Apple.yaml` |
| `AppleCN` | `8` | `Surge/AppleCN.list` | `Mihomo/AppleCN.yaml` |
| `Proxy` | `12816` | `Surge/Proxy.list` | `Mihomo/Proxy.yaml` |
| `China` | `9261` | `Surge/China.list` | `Mihomo/China.yaml` |
| `Douyin` | `77` | `Surge/Douyin.list` | `Mihomo/Douyin.yaml` |
| `LAN` | `174` | `Surge/LAN.list` | `Mihomo/LAN.yaml` |
| `Ads` | `1013` | `Surge/Ads.list` | `Mihomo/Ads.yaml` |
| `Streaming` | `1945` | `Surge/Streaming.list` | `Mihomo/Streaming.yaml` |
| `Game` | `792` | `Surge/Game.list` | `Mihomo/Game.yaml` |
| `Pay` | `495` | `Surge/Pay.list` | `Mihomo/Pay.yaml` |
| `PayPal` | `252` | `Surge/PayPal.list` | `Mihomo/PayPal.yaml` |
| `Emby` | `5` | `Surge/Emby.list` | `Mihomo/Emby.yaml` |

## 分类说明

- `Telegram`：Telegram 域名、ASN/IP 段。
- `GitHub`：GitHub、GitHub Assets/UserContent、GitHub Container Registry、npm 相关域名。
- `AWS`：Amazon Web Services 全球及中国区域名，以及亚马逊购物、Prime Video 等 Amazon 生态；包括 AWS 控制台与文档、Amazon API 域名、CloudFront、Amplify、Elastic Beanstalk、Cognito、SES 等。
- `AI`：OpenAI / ChatGPT / Claude / Gemini / Grok / Perplexity / Poe / Copilot / Midjourney / Hugging Face / Mistral / Cursor / Windsurf 等 AI 服务；包含 Bard、AI Studio、Gemini API、Gemini Code Assist 及 Workspace Gemini 专用后端，不扩大为整个 Google 域名。
- `Speedtest`：Ookla Speedtest、Fast、Cloudflare Speed、M-Lab、LibreSpeed 以及常见测速节点。
- `Crypto`：Binance、Bybit、OKX、Coinbase、Kraken、KuCoin、Gate、MEXC、Bitget、HTX/Huobi、行情、钱包、DeFi 与链上浏览器。
- `Google`：Google、YouTube、Gmail、Drive、Firebase 等常规 Google 服务；Gemini / AI Studio 等专用端点优先由前面的 `AI` 规则处理。
- `Apple`：Apple 国际服务、Apple Media、Apple TV、Apple Developer、Apple CDN 与 Apple IP。
- `AppleCN`：参考 Sukka 的中国区 Apple 规则，但刻意移除 iCloud；建议直连。
- `Proxy`：常见国外站点、国外 CDN、开发者服务、社交服务等；已合并 CDN。
- `China`：中国大陆常见域名、关键词与 BGP IP 段，建议直连。
- `Douyin`：备用抖音规则，覆盖抖音、抖音电商、抖音 CDN/视频域名；这是国内抖音，不是国际版 TikTok。
- `LAN`：局域网、本地域名、私有地址段，建议直连。
- `Ads`：轻量去广告规则，来源于 AWAvenue Ads Rule；不合并其它大体量拦截集合，以控制误杀风险。
- `Streaming`：备用流媒体规则，覆盖 Netflix、Disney+、HBO/Max、Prime Video、Spotify、YouTube/YouTube Music、Hulu、Twitch、TikTok 等。
- `Game`：备用游戏平台规则，覆盖 Steam、Epic、Battle.net、Xbox、PlayStation、Nintendo、EA、Ubisoft、Riot、Rockstar、GeForce Now 等。
- `Pay`：备用传统支付规则，覆盖 PayPal、Stripe、Wise、Revolut、Visa、Mastercard、American Express、Payoneer、Airwallex 等。
- `PayPal`：独立 PayPal 生态规则，覆盖 PayPal 主站与静态资源（`paypalobjects.com`）、PayPal.me、Braintree（含 `braintree-api.com`）、Venmo、Xoom、Hyperwallet（`hyperwallet.com`、`paylution.com`）、Honey（`joinhoney.com`）、Chargehound 等，方便为 PayPal 单独指定节点，不混入其他支付平台。

- `Emby`：独立的自用 Emby 规则集，仅包含人工指定的精确域名 `eb.siaoz.si`、`longemby` 关键词及 `lite.cn2gias.uk`、`dragonli.misaka.be`、`guanlan.org` 域名后缀；按需引用并放在通用规则之前，不自动扩充其他 Emby 站点。
- `Proxy` 中的 `ccb233.cn` 是人工代理例外：当前 `China` 包含 `DOMAIN-SUFFIX,cn`，使用默认顺序时须在 `China` 前额外添加 `DOMAIN-SUFFIX,ccb233.cn,Proxy`，否则会先命中直连。无需将整个 `Proxy` 前移。

## 推荐优先级

当前常用配置可以只引用主规则，备用规则按需插入：

```text
LAN     -> DIRECT
Ads     -> REJECT
AppleCN -> DIRECT
China   -> DIRECT
AI      -> AI / Proxy
Telegram-> Telegram / Proxy
GitHub  -> GitHub / Proxy
AWS     -> AWS / Proxy
Crypto  -> Crypto / Proxy
Speedtest -> Proxy
Google  -> Proxy
Apple   -> Proxy
Proxy   -> Proxy
FINAL/MATCH -> Proxy
```

备用规则建议策略：

```text
Douyin   -> DIRECT / Final
Streaming -> Final / Streaming
Game      -> Final / Game
Pay       -> Final / Pay
PayPal    -> PayPal / Proxy
```

优先级原则：`LAN` 永远最前；`Ads` 放在 `China` 前面，避免国内广告域名被直连规则提前命中；`AppleCN` 早于 `Apple`；`AI` 早于 `Google` / `Proxy`；`GitHub`、`AWS` 早于 `Proxy`；具体分类早于 `Proxy`。备用规则不默认启用，避免当前配置变复杂。

## Surge 示例

```ini
[Rule]
RULE-SET,https://raw.githubusercontent.com/shui1iao/Shuijiao-Rules/main/Surge/LAN.list,DIRECT
RULE-SET,https://raw.githubusercontent.com/shui1iao/Shuijiao-Rules/main/Surge/Ads.list,REJECT
RULE-SET,https://raw.githubusercontent.com/shui1iao/Shuijiao-Rules/main/Surge/AppleCN.list,DIRECT
RULE-SET,https://raw.githubusercontent.com/shui1iao/Shuijiao-Rules/main/Surge/China.list,DIRECT
RULE-SET,https://raw.githubusercontent.com/shui1iao/Shuijiao-Rules/main/Surge/AI.list,AI
RULE-SET,https://raw.githubusercontent.com/shui1iao/Shuijiao-Rules/main/Surge/Telegram.list,Telegram
RULE-SET,https://raw.githubusercontent.com/shui1iao/Shuijiao-Rules/main/Surge/GitHub.list,GitHub
RULE-SET,https://raw.githubusercontent.com/shui1iao/Shuijiao-Rules/main/Surge/AWS.list,AWS
RULE-SET,https://raw.githubusercontent.com/shui1iao/Shuijiao-Rules/main/Surge/Crypto.list,Crypto
RULE-SET,https://raw.githubusercontent.com/shui1iao/Shuijiao-Rules/main/Surge/Speedtest.list,Proxy
RULE-SET,https://raw.githubusercontent.com/shui1iao/Shuijiao-Rules/main/Surge/Google.list,Proxy
RULE-SET,https://raw.githubusercontent.com/shui1iao/Shuijiao-Rules/main/Surge/Apple.list,Proxy
RULE-SET,https://raw.githubusercontent.com/shui1iao/Shuijiao-Rules/main/Surge/Proxy.list,Proxy
FINAL,Proxy
```

## Surge MTProto DC 配置

仓库每天北京时间 03:17 使用 [`surge-networks/MTProtoDCConfigGenerator`](https://github.com/surge-networks/MTProtoDCConfigGenerator) 官方生成器，从 Telegram `help.getConfig` 生成生产 DC 地址映射。生成结果通过格式、字段和 256 KiB 大小检查后才会提交。

```ini
[MTProto]
dc-config-url = https://raw.githubusercontent.com/shui1iao/Shuijiao-Rules/refs/heads/main/Surge/mtproto-dc-config.json
```

该文件只负责将 Telegram DC 编号映射为当前生产端点，不代替 Surge 分流规则。完整格式和缓存行为见 [Surge MTProto 官方文档](https://manual.nssurge.com/others/mtproto.html)。

## Mihomo 示例

```yaml
rule-providers:
  ai:
    type: http
    behavior: classical
    format: yaml
    interval: 86400
    path: ./rules/Shuijiao/AI.yaml
    url: https://raw.githubusercontent.com/shui1iao/Shuijiao-Rules/main/Mihomo/AI.yaml

rules:
  - RULE-SET,ai,AI
  - MATCH,Proxy
```

## 多源维护与校验

- 每次逐项检查全部 19 个规则集；无有效差异的文件保留原日期，不为凑更新而改动。
- 2026-12-27 AI 专项调整：按 [OpenAI 语音清单](https://openai.com/chatgpt-voice.json) 补齐 836 个精确 `/32` 地址，覆盖清单全部 859 个地址，保留原有 25 个精确地址和 Anthropic AS399358。移除 DigitalOcean AS14061、Vultr AS20473，避免整网分流。IP 规则均带 `no-resolve`，不区分端口。后续每周核对官方清单。
- 2026-12-27 周维护：`Proxy` +36（海外服务、Riot 与 CDN），备用 `Game` +22（Riot 游戏、赛事与补丁），`Ads` +16（同步 AWAvenue），`AI` +13（含 4 条 AI Studio 规则），`Speedtest` +6（精确节点），`China` +5（极验、阶跃星辰、云知声与 AcFun），`Google` +1（`ai.dev` 兜底）。无删除，其余 12 类内容与日期不变。`Emby` 双格式与人工清单逐条同序。未整表导入 Meta CN，未加入 Vercel 分析域名；OpenAI 语音 IP 在该轮周维护中暂缓，后经同日专项审核纳入。
- 2026-12-25 定向补全：`China` +1143 条域名后缀（龙湖、抖音电商与支付、微信小程序、京东、拼多多、小红书、快递、出行、教育与媒体等）。保留原规则与 IP 段的 `no-resolve`，未改其他分类。
- 2026-12-20 周维护：`Proxy` +14（海外开发、金融与云服务等），`AI` +11（Lovable、v0、Tabbit、秒哒等），`China` +5（快猫星云、Gitee 与国内 AI 服务），`Google` +2（YouTube 与日本 DoubleClick），`Speedtest` +1（精确节点），备用 `Streaming` +1（Apple Music API 精确域名）。无删除，其余 13 类保留原内容和日期。`Emby` 按最新人工清单逐条核对，双格式 5 条同序。OpenAI 语音 IP 仍整组待审；未引入直连冲突、Vercel 分析域名或缺乏佐证的汇总项。
- 2026-12-13 周维护：`China` +84（轨道交通、支付、教育、家电等），`AI` +17（含 5 个 AI Studio / Gemini Code Assist 精确端点），`Proxy` +17（海外服务与 CDN），`Speedtest` +11（精确节点），`Crypto` +4（Bybit），`Apple` +1（iCloud CDN，仅国际规则），`Ads` -1（AWAvenue 撤销误拦抖音图片的 `p3-tt.byteimg.com`）。其余 12 类保留原内容和日期，含人工核对的 `Emby` 4 条。OpenAI 语音 IP 仍整组待审（859 个地址，相对基线 +836/-2）；不引入遥测、直连冲突或未经佐证的汇总项。
- 2026-11-29 周维护：`Proxy` +14（Sukka CDN 2 条、GFWList 交叉核实 3 条、`soundcloud.cloud` 及 v2fly 海外开发/CDN/游戏语音与俄语电信云 8 条），`China` +11（v2fly 华立科技与 iCC Grow 5 条，及 ACL4SSR 与 v2fly 交叉印证的焦点科技/中国制造网与腾讯游戏 GCloud 6 条），`Speedtest` +3（Sukka 精确测速节点），`AI` +2（Google Gemma `gemma.ai`、DevMachine `devmachine.ai`）；无删除，其余 14 类（含仅补充 `no-resolve` 与现行内容一致的 `Ads`）保留原内容与日期。OpenAI `chatgpt-voice.json` / Sukka `ai.conf` IP（现 444 条 `/32`，相对基线 +421/-2）继续整组暂缓待审、不截断导入；已覆盖的 12 条测速节点、`debian.map.fastlydns.net`、`.ru`/`.gg` 项及 `AmazonIp.list` 新增 3 段云 CIDR 不重复或按策略排除。
- 2026-11-22 周维护：`China` +31（补齐 v2fly 明确标注的平安/壹钱包、畅游、58/安居客、鹰角国服 `@-!cn`、白山云、法至科技、一汽-大众与联想等大陆域名），`Proxy` +27（Sukka CDN 4 条、GFW 交叉核实港台海外媒体与服务 16 条、`yandex-bank.net` 及 v2fly 海外开发/AI/游戏 6 条），`Ads` +14（同步 AWAvenue），`Speedtest` +5（Sukka 精确测速节点），`AI` +3（`cloud.zed.dev`、Gemini Code Assist 专用 `daily-cloudcode-pa.sandbox.googleapis.com`、`elevenlabsusercontent.com`），`Crypto` +1（`debot.ai`）；无删除，其余 12 类核对无差异保留原内容与日期。OpenAI `chatgpt-voice.json` / Sukka `ai.conf` IP（现 411 条 `/32`，相对基线仍 +388/-2）继续整组暂缓待审、不截断导入；排除泛化 `DOMAIN-KEYWORD,antigravity`、与 China 冲突的 `builds.dotnet.microsoft.com`、品牌顶级域 `hkt`/`pccw`、`universalbeijingresort.com`、单源批量 NBCUniversal 企业子站及 ACL4SSR 独有未佐证项。
- 2026-11-19 定向新增：按用户要求新增独立 `PayPal` 规则集（252 条），整合 `blackmatrix7/PayPal`、`v2fly/data/paypal` 与 `MetaCubeX/paypal.list`（剔除 Mihomo 不支持的 `USER-AGENT`，`venmo.s3.amazonaws.com` 保持精确 `DOMAIN`），并补充 TLS 证书实证归属 `PayPal, Inc.` 的 `braintree-api.com`、`hyperwallet.com`、`paylution.com`、`joinhoney.com`、`chargehound.com`；原有 `Pay` 及其他 16 类规则集保持原内容与日期不变。
- 2026-11-15 周维护：`China` +81/-1（补齐 v2fly 明确标注的大陆证券、制造、医疗、教育、媒体、运营商 3GPP 与 Sukka 国内 CDN 域名，同步移除 v2fly 修正误收的泰国二级公共后缀 `in.th`），`Proxy` +45（海外站点与开发服务），`Ads` +25/-17（同步 AWAvenue），`Speedtest` +11（Sukka 精确测速节点与 Megabitus），`AI` +9（Copilot WebPubSub、xAI Grok、Cline、Context7、Nous、Meta AI、豆包等专用域名；Gemini Workspace 新增端点已覆盖），`GitHub` +2（Copilot WebPubSub、`npmx.dev`），备用 `Streaming` +1（Spotify CDN 后缀）；其余 10 类核对无差异保留原内容与日期。OpenAI `chatgpt-voice.json`（及 Sukka `ai.conf` IP）由 25 条突增至 540 条云端 `/32`（+519/-2），单类及全仓均超自动门限，整组暂缓待审、不截断导入；Meta China 汇总独有新增 25 项证据不足暂不并入；v2fly 正则与 `@telemetry` 共享遥测不扩大或误纳。
- 2026-11-03 定向调整：按用户要求撤销此前的 Gemini 排除策略，`AI` +28，纳入 Gemini / Bard、AI Studio、API、Code Assist 与 Workspace Gemini 专用端点；原有 401 条及其余分类不变。只采用可核实的专用域名，不加入通用 `apis.google.com`、整片 Google 域名或泛化关键词。下列历史维护记录中的 Gemini 排除决定已被本次策略取代。
- 2026-10-25 周维护：`Speedtest` +143（v2fly 测速站点与 Sukka 精确测速节点），`Proxy` +74，`China` +14（v2fly 明确标注的大陆银行、教育、政务与企业域名），`Game` +13（SteamOS 与 Valve 自有 IP 段），`Ads` +11（同步 AWAvenue），`Crypto` +4，`AI` +3（Anthropic、Magnific），备用 `Streaming` +1（Twitch）；无删除，其余 9 类保留内容与日期。Meta China 汇总新增 11 项证据不足暂不并入；`nperf.cn` 与 China 直连重叠不进 `Speedtest`；v2fly 新增飞行模拟分类未映射，不扩大 `Game` 范围，已有微软飞行模拟条目保留。
- 2026-10-18 周维护：`AI` +2（Cursor VM、Jev），`Speedtest` +2（精确测速节点），`LAN` +2（微信/企业微信本地登录），备用 `Streaming` +3（CapCut），`Proxy` +10；无删除，其余 12 类保留内容与日期。Meta China 汇总新增 31 项证据不足暂不并入，汇总撤下的旧项不据此删除人工规则；已覆盖的 OpenAI/Windsurf/PlayStation 等条目不重复添加。
- 2026-10-11 周维护：`AI` +1（SYNTX），`Speedtest` +5（精确测速节点），`Proxy` +35；无删除，其余 14 类保留内容与日期。Meta China 汇总目录新增 371 项缺少足够地域/产品证据，不批量并入；`yandex-ad.cn` 保留 China 直连，不加入 Proxy。
- 2026-10-04 周维护：`AI` +5（Meta Muse、OpenCode、NotebookLM 后端、Anthropic ASN），`Proxy` +9，`Speedtest` +3，`China` +2；无删除，其余 13 类保持原内容与日期。新增 Gemini 网页端点（geminiweb-pa）仍不进入 `AI`，已由 `Google` 覆盖；新 Global IP 段属于 PotatoChat，不并入 `Proxy`。
- 2026-09-27 周维护：`AI` +4（Codebuff/Freebuff、Flow、NotebookLM），`Ads` +13，`China` +2，`Google` +1，`Proxy` +5，`Speedtest` +2；无删除，其余 11 类保持原内容与日期。Gemini 专用域名仍排除；`China` 不盲目合并补充源大目录，`rednotecdn.com` 的地域分类分歧继续保留待审。
- [来源清单与分类策略](.github/rules-maintenance.json) 记录来源 URL、快照哈希、分类覆盖和审查决定。补充源用于查漏，不等于全量并集；既有人工策略优先。
- 2026-09-12 全量复核：16 类有内容变化，`AppleCN` 核对后保持不变；补齐 `oaistatsig.com`。`AWS` 已纳入购物和 Prime Video 域名，但不将整个云租户 IP 目录无条件归入该域名分类。
- 大幅变化需逐项复核；自动维护遇到单类增删超过 20% 或全仓净变化超过 500 条仍停止发布，不因本次扩源而关闭保护。
- 校验覆盖规则语法、双格式顺序一致、去重、文档计数及人工排除项；不等同于真实设备的端到端流量测试。

```bash
# 需要 Python 3 和 PyYAML
python3 -B .github/scripts/validate-rules.py
python3 -B -m unittest discover -s .github/scripts -p 'test_*.py'
```

## 来源与授权

本仓库为个人自用规则整理，不声明上游规则原创权。规则主要来自并参考：

- [`SukkaW/Surge`](https://github.com/SukkaW/Surge)
- [`blackmatrix7/ios_rule_script`](https://github.com/blackmatrix7/ios_rule_script)
- [`v2fly/domain-list-community`](https://github.com/v2fly/domain-list-community)
- [`ACL4SSR/ACL4SSR`](https://github.com/ACL4SSR/ACL4SSR)
- [`MetaCubeX/meta-rules-dat`](https://github.com/MetaCubeX/meta-rules-dat)
- [`TG-Twilight/AWAvenue-Ads-Rule`](https://github.com/TG-Twilight/AWAvenue-Ads-Rule)

本仓库仅做格式转换、去重、合并和个人补丁维护。使用前请自行确认上游项目的授权、免责声明和适用范围。

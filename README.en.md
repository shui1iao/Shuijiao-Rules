# Shuijiao-Rules

Personal Surge / Mihomo routing rules for Shuijiao. The repository intentionally keeps only two rule directories: `Surge/` and `Mihomo/`.

- Main references: [`SukkaW/Surge`](https://github.com/SukkaW/Surge), [`blackmatrix7/ios_rule_script`](https://github.com/blackmatrix7/ios_rule_script), and [`v2fly/domain-list-community`](https://github.com/v2fly/domain-list-community)
- Additional cross-checks: [`ACL4SSR/ACL4SSR`](https://github.com/ACL4SSR/ACL4SSR) and [`MetaCubeX/meta-rules-dat`](https://github.com/MetaCubeX/meta-rules-dat). Fill category-specific gaps instead of blindly merging entire upstream lists; shared ancestry is not independent corroboration.
- `Ads` is sourced from [`TG-Twilight/AWAvenue-Ads-Rule`](https://github.com/TG-Twilight/AWAvenue-Ads-Rule) and is intended to be used with a `REJECT` policy
- Surge outputs `.list`; Mihomo outputs `behavior: classical` `.yaml`
- Same content: files with the same name share the same normalized rules; only the wrapper format differs
- CDN is merged into `Proxy`
- MTProto DC mapping: `Surge/mtproto-dc-config.json` is regenerated daily with Surge's official generator
- Updated: `2026-12-27`

## Rule files

| Rule | Count | Surge | Mihomo |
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

`Emby` is an optional standalone manual ruleset: exact domain `eb.siaoz.si`, keyword `longemby`, and domain suffixes `lite.cn2gias.uk`, `dragonli.misaka.be`, and `guanlan.org`. Place it before generic rules when used; do not automatically expand it to other Emby sites.

`ccb233.cn` is a manual Proxy exception. Since `China` contains `DOMAIN-SUFFIX,cn`, add `DOMAIN-SUFFIX,ccb233.cn,Proxy` before `China` when using the default order; otherwise it matches DIRECT first. Do not move the entire Proxy ruleset ahead of China.

## Recommended order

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

Optional standby rules:

```text
Douyin   -> DIRECT / Final
Streaming -> Final / Streaming
Game      -> Final / Game
Pay       -> Final / Pay
PayPal    -> PayPal / Proxy
```

`GitHub` covers GitHub, GitHub Assets/UserContent, GitHub Container Registry, and npm-related domains. `AWS` covers Amazon Web Services global and China domains, including the AWS console and documentation, Amazon API endpoints, CloudFront, Amplify, Elastic Beanstalk, Cognito, and SES, plus Amazon Shopping, Prime Video, and the wider Amazon ecosystem. `AI` includes Gemini, Bard, AI Studio, the Gemini API, Gemini Code Assist and dedicated Workspace Gemini backends. Place `AI` before `Google` / `Proxy`; this does not route all Google domains through `AI`. `China` includes domains, keywords, and China BGP CIDR rules. `Douyin` is for the mainland Douyin app and related CDN/video domains, not international TikTok. `AppleCN` intentionally excludes iCloud. `Ads` uses AWAvenue only and avoids larger blocklists to reduce false positives. `Douyin`, `Streaming`, `Game`, `Pay`, and `PayPal` are provided as optional standby rules and are not meant to be enabled by default. `PayPal` isolates the PayPal ecosystem (PayPal, PayPalObjects, Braintree including `braintree-api.com`, Venmo, Xoom, Hyperwallet/`paylution.com`, Honey, and Chargehound) from other payment providers for dedicated routing.

## Surge MTProto DC configuration

At 03:17 China Standard Time every day, this repository runs the official [`surge-networks/MTProtoDCConfigGenerator`](https://github.com/surge-networks/MTProtoDCConfigGenerator) against Telegram's `help.getConfig`. The result is committed only after schema, field, and 256 KiB size validation.

```ini
[MTProto]
dc-config-url = https://raw.githubusercontent.com/shui1iao/Shuijiao-Rules/refs/heads/main/Surge/mtproto-dc-config.json
```

This file maps Telegram DC IDs to current production endpoints; it does not replace Surge routing rules. See the [official Surge MTProto documentation](https://manual.nssurge.com/others/mtproto.html) for the complete format and cache behavior.

## Multi-source maintenance and validation

- Check all 19 categories on each refresh. Preserve the date of a file whose effective rule content is unchanged.
- AI update on 2026-12-27: added 836 exact `/32` addresses to cover all 859 entries in the [OpenAI voice list](https://openai.com/chatgpt-voice.json). Kept all 25 previous exact addresses and Anthropic AS399358. Removed DigitalOcean AS14061 and Vultr AS20473 to avoid routing entire hosting networks. IP rules use `no-resolve` and apply to all ports. Check the official list weekly.
- Weekly maintenance on 2026-12-27: `Proxy` +36 (overseas services, Riot and CDNs), optional `Game` +22 (Riot games, esports and patching), `Ads` +16 (AWAvenue sync), `AI` +13 (including four AI Studio rules), `Speedtest` +6 (exact nodes), `China` +5 (Geetest, StepFun, Unisound and AcFun), `Google` +1 (`ai.dev` fallback). No removals. The other 12 sets retain their content and dates. Both `Emby` formats match the manual list in order. No bulk Meta CN import or Vercel analytics. Voice IPs were deferred in this weekly run and reviewed separately later the same day.
- Targeted update on 2026-12-25: `China` +1143 domain suffixes for Longfor, Douyin shopping and payments, WeChat mini programs, JD, Pinduoduo, Xiaohongshu, logistics, travel, education, media and other mainland services. All existing rules, IP `no-resolve` options and other sets are unchanged.
- Weekly maintenance on 2026-12-20: `Proxy` +14 (overseas developer, banking and cloud services), `AI` +11 (Lovable, v0, Tabbit, Miaoda and others), `China` +5 (Flashcat, Gitee and domestic AI services), `Google` +2 (YouTube and DoubleClick Japan), `Speedtest` +1 (exact node), optional `Streaming` +1 (exact Apple Music API host). No removals. The other 13 sets keep their content and dates. Both `Emby` formats match the five current manual rules in order. The OpenAI voice IP group remains pending separate review. No direct conflicts, Vercel analytics domains or unsupported aggregate additions.
- Weekly maintenance on 2026-12-13: `China` +84 (transit, payments, education and appliances), `AI` +17 (including five exact AI Studio / Gemini Code Assist hosts), `Proxy` +17 (overseas services and CDN), `Speedtest` +11 (exact nodes), `Crypto` +4 (Bybit), `Apple` +1 (iCloud CDN, international only), `Ads` -1 (AWAvenue removed a Douyin image false positive, `p3-tt.byteimg.com`). The other 12 sets keep their content and dates, including all four manual `Emby` rules. The full OpenAI voice IP group remains pending separate review (859 addresses, +836/-2 vs baseline). No telemetry, direct conflicts or uncorroborated aggregate entries added.
- Weekly maintenance on 2026-11-29: `Proxy` +14 (2 Sukka CDN hosts, 3 corroborated GFWList domains, `soundcloud.cloud`, and 8 verified overseas dev/CDN/game-voice and Russian telecom cloud domains from v2fly), `China` +11 (5 v2fly mainland Wahlap and iCC Grow domains, plus 6 Focus Technology/Made-in-China and Tencent GCloud domains corroborated by ACL4SSR and v2fly), `Speedtest` +3 (exact Sukka test nodes), and `AI` +2 (Google Gemma `gemma.ai` and DevMachine `devmachine.ai`); no removals, and the other 14 categories (including `Ads`, whose upstream `#221` change only added `no-resolve` already normalized here) retain their content and dates. Continue holding the OpenAI `chatgpt-voice.json` / Sukka `ai.conf` IP burst (now 444 `/32` endpoints, +421/-2 vs baseline) intact for human review without truncation; suppress redundant `debian.map.fastlydns.net`, `.ru`/`.gg` and 12 keyword-covered speedtest nodes, and exclude 3 new `AmazonIp.list` cloud CIDRs per AWS domain-only policy.
- Weekly maintenance on 2026-11-22: `China` +31 (verified v2fly mainland Ping An/YiQianBao, Changyou, 58/Anjuke, Hypergryph CN `@-!cn`, BaishanCloud, Fazhi, FAW-VW, and Lenovo domains), `Proxy` +27 (4 Sukka CDN domains, 16 corroborated GFW media/service domains, `yandex-bank.net`, and 6 verified overseas dev/AI/game domains from v2fly), `Ads` +14 (exact AWAvenue sync), `Speedtest` +5 (exact Sukka test nodes), `AI` +3 (`cloud.zed.dev`, Gemini Code Assist `daily-cloudcode-pa.sandbox.googleapis.com`, `elevenlabsusercontent.com`), and `Crypto` +1 (`debot.ai`); no removals, and the other 12 categories retain their content and dates. Continue holding the OpenAI `chatgpt-voice.json` / Sukka `ai.conf` IP burst (now 411 `/32` endpoints, +388/-2 vs baseline) intact for human review without truncation; exclude `DOMAIN-KEYWORD,antigravity`, `builds.dotnet.microsoft.com` (China `microsoft` keyword conflict), brand gTLDs `hkt`/`pccw`, `universalbeijingresort.com`, bulk NBCUniversal corporate sub-sites, and uncorroborated ACL4SSR-only aggregate additions.
- Targeted addition on 2026-11-19: added standalone `PayPal` ruleset (252 rules) at the user's request, combining `blackmatrix7/PayPal`, `v2fly/data/paypal`, and `MetaCubeX/paypal.list` (dropping unsupported `USER-AGENT` and keeping exact `DOMAIN` for `venmo.s3.amazonaws.com`), plus TLS-verified `O=PayPal, Inc.` domains (`braintree-api.com`, `hyperwallet.com`, `paylution.com`, `joinhoney.com`, `chargehound.com`). Preserved `Pay` and all other 16 categories unchanged.
- Weekly maintenance on 2026-11-15: `China` +81/-1 (verified mainland securities, electronics, healthcare, education, media, carrier 3GPP and Sukka domestic CDN domains; remove `in.th` after v2fly fixed its erroneous inclusion under `tencent-games`), `Proxy` +45, `Ads` +25/-17 (AWAvenue sync), `Speedtest` +11 (exact Sukka test nodes and Megabitus), `AI` +9 (Copilot WebPubSub, xAI Grok, Cline, Context7, Nous, Meta AI, Doubao dedicated domains; Workspace Gemini endpoints already covered), `GitHub` +2 (Copilot WebPubSub and `npmx.dev`), and optional `Streaming` +1 (Spotify CDN suffix); the other 10 categories retain their content and dates. Hold the OpenAI `chatgpt-voice.json` / Sukka `ai.conf` IP burst (+519/-2 `/32` cloud endpoints, 25 -> 540) intact for human review instead of truncating across the 20% / 500-rule gates; hold 25 aggregate-only Meta CN additions; skip unsupported regexes and shared `@telemetry` intakes.
- Targeted change on 2026-11-03: at the user's request, supersede the former Gemini exclusion with 28 dedicated Gemini / Bard, AI Studio, API, Code Assist and Workspace Gemini rules. Preserve all 401 existing AI rules and every other category. Do not add shared `apis.google.com`, all-Google suffixes or broad keywords. The historical Gemini exclusion decisions below no longer describe current policy.
- Weekly maintenance on 2026-10-25: `Speedtest` +143 (v2fly speed-test sites and exact Sukka test nodes), `Proxy` +74, `China` +14 (explicitly annotated mainland bank, education, government and company domains in v2fly), `Game` +13 (SteamOS and Valve-owned IP ranges), `Ads` +11 (AWAvenue sync), `Crypto` +4, `AI` +3 (Anthropic, Magnific), and optional `Streaming` +1 (Twitch); no removals. The other 9 categories retain their content and dates. Hold 11 aggregate-only Meta CN additions for insufficient evidence; `nperf.cn` overlaps China direct routing and stays out of `Speedtest`; the new v2fly flight-simulator category is unmapped and does not widen `Game`, while existing Microsoft Flight Simulator entries are kept.
- Weekly maintenance on 2026-10-18: `AI` +2 (Cursor VM, Jev), `Speedtest` +2 (exact nodes), `LAN` +2 (WeChat/WeCom local login), optional `Streaming` +3 (CapCut), and `Proxy` +10; no removals. The other 12 categories retain their content and dates. Hold 31 aggregate-only Meta CN additions for insufficient evidence; upstream aggregate removals alone do not delete manual rules. Already-covered OpenAI/Windsurf/PlayStation entries are not duplicated.
- Weekly maintenance on 2026-10-11: `AI` +1 (SYNTX), `Speedtest` +5 (exact test nodes), and `Proxy` +35; no removals. The other 14 categories retain their content and dates. The 371 new entries in the aggregate Meta CN catalog lack sufficient geographic/product evidence and are not bulk-imported; `yandex-ad.cn` keeps China direct routing and is excluded from Proxy.
- Weekly maintenance on 2026-10-04: `AI` +5 (Meta Muse, OpenCode, a NotebookLM backend and the Anthropic ASN), `Proxy` +9, `Speedtest` +3 and `China` +2; no removals. The other 13 categories retain their content and dates. New Gemini web endpoints (geminiweb-pa) stay out of `AI` and are already covered by `Google`; the new Global IP ranges belong to PotatoChat and are not merged into `Proxy`.
- Weekly maintenance on 2026-09-27: `AI` +4 (Codebuff/Freebuff, Flow, NotebookLM), `Ads` +13, `China` +2, `Google` +1, `Proxy` +5, and `Speedtest` +2; no removals. The other 11 categories retain their content and dates. Dedicated Gemini endpoints remain excluded. No bulk union of the supplementary CN catalog; the disputed geography of `rednotecdn.com` remains under review.
- The [source manifest and category policies](.github/rules-maintenance.json) record source URLs, snapshot hashes, coverage and review decisions. Supplemental sources identify gaps, not an unconditional union; manual policy wins.
- Full review on 2026-09-12 changed 16 categories; `AppleCN` was checked and intentionally unchanged. `oaistatsig.com` is included. `AWS` now includes Amazon Shopping and Prime Video domains without indiscriminately importing the entire cloud-tenant IP catalog into the existing domain category.
- Large diffs require explicit review. Unattended maintenance still stops above 20% per-category churn or 500 net rules repository-wide.
- Validation covers syntax, identical ordered formats, duplicates, documented counts and manual exclusions; it is not end-to-end traffic testing on actual devices.

```bash
# Requires Python 3 and PyYAML
python3 -B .github/scripts/validate-rules.py
python3 -B -m unittest discover -s .github/scripts -p 'test_*.py'
```

## Attribution

This repository is a personal ruleset aggregation. It does not claim authorship of upstream rules. Main references:

- [`SukkaW/Surge`](https://github.com/SukkaW/Surge)
- [`blackmatrix7/ios_rule_script`](https://github.com/blackmatrix7/ios_rule_script)
- [`v2fly/domain-list-community`](https://github.com/v2fly/domain-list-community)
- [`ACL4SSR/ACL4SSR`](https://github.com/ACL4SSR/ACL4SSR)
- [`MetaCubeX/meta-rules-dat`](https://github.com/MetaCubeX/meta-rules-dat)
- [`TG-Twilight/AWAvenue-Ads-Rule`](https://github.com/TG-Twilight/AWAvenue-Ads-Rule)

Please review upstream licenses and disclaimers before use.

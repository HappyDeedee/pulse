# DeeDee Pulse · AI API 中转站实测榜

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Pulse](https://img.shields.io/badge/Pulse-pulse.deedee.tech-blue)](https://pulse.deedee.tech)
[![Data](https://img.shields.io/badge/Data-2026--12--18-green)](https://pulse.deedee.tech/best)
[![Sites](https://img.shields.io/badge/%E6%94%B6%E5%BD%95-8910-lightgrey)](https://pulse.deedee.tech/sites)

> 公开、免费、无需登录的中转站实测榜。收录 8,910 个站，监控 1,221 个站；784 个站、5,613 个分组有站方可用率；另有约 1,087 个站由 Pulse 轮流自测（24 小时内有读数）；516 个站做过统一标准实测。数据截至 2026-12-18 10:49（北京时间），随 Pulse 采集每天更新；推荐榜名单每月 1 日 09:00 固化。
>
> 在线榜单：[pulse.deedee.tech](https://pulse.deedee.tech) · [推荐榜 /best](https://pulse.deedee.tech/best) · [全部站点 /sites](https://pulse.deedee.tech/sites) · [在线检测 /probe](https://pulse.deedee.tech/probe) · [检测方法 /methodology](https://pulse.deedee.tech/methodology) · [口径说明 /method](https://pulse.deedee.tech/method)

排名规则公开、数据可导出复核，收录不收费、不接受赞助、不人工改分。如果这份榜单对你有用，欢迎点个 Star。

## 为什么做这个排行榜

站的状态变得很快，靠手工整理容易过期。Pulse 每 30 分钟汇总站方公开监控，按统一标准对分组做真伪、智商、计费和速度实测，推荐榜每月 1 日 09:00 冻结。榜单是挑站的参考，正式用之前先小额充值、自己测一遍。

这个榜只回答一个问题：钱充进去，模型是不是真的、稳不稳、扣费对不对。先看数据再充钱，小额试。

## 你关心什么，从这里开始

| 你关心什么 | 从这里开始 |
| --- | --- |
| 本月推荐榜 | [推荐榜 /best](https://pulse.deedee.tech/best)（12 月暂无入选，原因见下） |
| 按模型挑（GPT / Claude / Gemini / Grok） | [按模型前三组](#按模型前三组首页2026-12-18-1049) · [完整 GPT 榜 /best/gpt](https://pulse.deedee.tech/best/gpt) |
| 查某个站 | [全部站点 /sites](https://pulse.deedee.tech/sites) |
| 自己测手上的 Key | [在线检测 /probe](https://pulse.deedee.tech/probe)（费用由你的 Key 承担） |
| 评分怎么算 | [METHODOLOGY.md](METHODOLOGY.md) · 站内 [检测方法](https://pulse.deedee.tech/methodology) |
| 第一次用中转站 | [GUIDE.md](GUIDE.md) · 站内 [入门指南](https://pulse.deedee.tech/guide) |

## 怎么挑一个靠谱的中转站

| 维度 | 要看什么 | 怎么判断 |
| --- | --- | --- |
| 稳不稳 | 7 天和 30 天两个窗口的可用率 | 都不低于 95% 才算达标。有站方可用率的 5,605 个分组里，同时有 7 天和 30 天读数的 2,631 个，两个窗口都达标的 926 个（35.2%，据 2026-12-18 10:52 公开 board.json 计算）。小样本的 100% 参考价值低 |
| 一个站不等于一条线路 | 同一家站有多个分组 | 结论按分组给。认准站点域名、分组名、模型名三件套，再去站内确认 |
| 真伪看实测 | 新标准（v4）建议 | 不看站方写的模型名。建议分推荐、能用、待复核、不建议；还没有新标准结论的标「待按新标准检测」，不进推荐和排名 |
| 价格先统一单位 | 实付倍率 = 分组倍率 ÷ 已核汇率 | 未核汇率不换算。缓存折合倍率只有能复算时才显示，别把假设命中率当成实际折扣 |
| 风险信号 | 运营主体、客服响应、账单明细、价格异常波动 | 清单见站内[可核实的风险信号](https://pulse.deedee.tech/learn/relay-risk-signals) |
| 小额试用 | 最低档或赠送额度 | 先跑自己的真实任务再加量 |
| 不要大额充值 | 用多少充多少 | 这个行业变化快，榜单只能帮你缩小范围 |

完整版见站内教程：[中转站评测怎么看](https://pulse.deedee.tech/learn/relay-ranking-guide) · [中转站是什么](https://pulse.deedee.tech/learn/what-is-relay) · [倍率怎么算](https://pulse.deedee.tech/learn/rate) · [缓存怎么收费](https://pulse.deedee.tech/learn/cache-pricing)

## 2026 年 12 月推荐榜

> **不要大额充值，用多少充多少。**

数据截至 2026-12-18 10:49（北京时间）。**本月推荐榜 0 个站入选**：Claude Code、Codex、便宜 Claude、GPT、Gemini、Grok 六个分榜都没有站点同时满足入选条件，按规则不补位（11 月为 6 个站）。

入选条件：真伪与智商已按统一标准实测、7 天与 30 天可用率都不低于 95%、无警告和降智；同站取分数最高的一组。

为什么本月这么少（据 2026-12-18 10:52 公开 board.json 计算）：

- 可用率窗口不全：有站方可用率的 5,605 个分组里，只有 2,631 个（46.9%）同时有 7 天和 30 天读数，其余多数只有站方 24 小时读数，进不了榜。
- 新标准结论还在补：评分口径换成两层评分后，全站目前没有分组拿到新标准「推荐」建议；有两档读数且两档都达标的 926 个分组里，923 个还在等按新标准检测。
- 不拿旧口径或旧名单补位。新标准检测补齐后，名单在下个月 1 日 09:00 固化时更新。

数据文件：[data/2026-12-ranking.json](data/2026-12-ranking.json)、[data/2026-12-ranking.csv](data/2026-12-ranking.csv)（本月无入选，CSV 只有表头）。上月归档：[data/2026-11-ranking.json](data/2026-11-ranking.json)（旧口径，仅供对照）。

## 按模型前三组（首页，2026-12-18 10:49）

每个模型族最多列 3 家不同站点，优先展示「推荐」档，空位由「能用」档按稳定性补齐。倍率为首页显示的实付倍率，可用率为 7 / 30 天。

### Claude

暂无达到「能用」档的分组，记录还在积累中。

### GPT（[完整 GPT 榜](https://pulse.deedee.tech/best/gpt)）

- 能用：[cf.xiaoqie.xyz](https://pulse.deedee.tech/site/cf.xiaoqie.xyz) · PLUS分组，已有检测记录，实付倍率 0.11x，7 天 93.3%，30 天 93.9%
- 能用：[keyanapi.cn](https://pulse.deedee.tech/site/keyanapi.cn) · gpt-pro，已有检测记录，实付倍率 0.45x，7 天 94.6%，30 天 96.6%
- 能用：[www.ezaiclub.com](https://pulse.deedee.tech/site/www.ezaiclub.com) · OpenAI-混合号池，已有检测记录，实付倍率 1.8x，7 天 94.2%，30 天 95.4%

注意：这三组都是「能用」档，7 天可用率都低于 95% 达标线；同一站的其他分组建议各不相同，以站点页为准。

### Gemini

暂无达到「能用」档的分组，记录还在积累中。

### Grok

暂无达到「能用」档的分组，记录还在积累中。

## 新标准（v4）建议分布

首页 2026-12-18 10:49：能用 136、待复核 76、不建议 100、待按新标准检测 7,874。

- 建议按分组给，不按整站给。同一家站，一个分组「能用」、另一个分组「不建议」是常事，别把一个分组的结论扩大成整站。
- 「待按新标准检测」只是还没有新结论，不是失败也不是通过，不进推荐和排名。
- 「不建议」的分组不进任何名次；具体分组和原因见各站点页。
- DeeDeeAI（deedee.tech）为自营，单独标注「自营」，不参与排名、推荐榜和比价排序。

## 评分体系

以站内[检测方法](https://pulse.deedee.tech/methodology)和[口径说明](https://pulse.deedee.tech/method)为准，现行为两层评分：

**第一层：单次检测分**（每份检测报告）

| 项目 | 权重 |
| --- | --- |
| 真伪 | 35 |
| 智商 | 25 |
| 计费审计 | 25 |
| 速度 | 15 |

- 没测到的项显示「不计」，其余项按原权重比例折算。
- 请求全部报错时显示「测试失败」，不出本次分数。
- 近期可用率、名义倍率和福利单独展示，不计入单次检测分。报告里的「推荐」只说明这次检测的表现。

**第二层：分组长期评分**（近 30 天）

| 项目 | 权重 |
| --- | --- |
| 质量（单次检测分的加权平均） | 50 |
| 可靠（站方监控的近期可用率） | 25 |
| 有效单价 | 25 |

- 缺少可靠分或价格分时，按有分的项目折算。
- 长期建议为「推荐」要求 7 天和 30 天可用率都达到 95%，还要满足分数和检测记录条件。
- 长期建议为「不建议」最高 50 分，「待复核」最高 70 分。
- 分组长期榜只收有站方监控、有长期评分且长期建议为「推荐」或「能用」的分组；站点排名取每站得分最高的一组。没有分组监控时显示「未监控」，观察区的分组不占名次。

**统一实测标准**：每个模型族固定一个模型和思考档，不用分组自标模型、不回退、不自动降档。当前：Claude claude-opus-5-5 · xhigh；GPT gpt-6.1-sol · xhigh；Grok grok-4.7 · xhigh；Gemini gemini-4-argon · high。分组没有标准模型或档位被拒，记为「不符合标准」。

真伪按多维度实测判定，细则不公开，只给结论。

## 数据可验证

| 你想核对的数字 | 去哪里复核 |
| --- | --- |
| 某站分组可用率与新标准建议 | 站内 [/site/\<域名\>](https://pulse.deedee.tech/sites) |
| 本月推荐榜 | [推荐榜 /best](https://pulse.deedee.tech/best) · [data/2026-12-ranking.json](data/2026-12-ranking.json) |
| 权重与达标线 | [METHODOLOGY.md](METHODOLOGY.md) · [检测方法](https://pulse.deedee.tech/methodology) |
| 站数口径 | [检测方法 · 站数口径](https://pulse.deedee.tech/methodology) |

## 已知局限

- 可用率来自站方公开监控；Pulse 自测是站点级读数，单独标注，不与站方可用率混算。
- 「待按新标准检测」只是证据不足：8,910 个收录站里 516 个做过统一标准实测。
- 倍率是站方标价，实付还要折充值汇率。
- 榜单只给分组结论，不给整站背书。

## 数据

- 本仓数据：[data/2026-12-ranking.json](data/2026-12-ranking.json)（推荐榜 + 按模型前三组 + 规模）、[data/2026-12-ranking.csv](data/2026-12-ranking.csv)（推荐榜）；往月归档在 [data/](data/)。
- 规模（2026-12-18 10:49）：收录 8,910 个站，监控 1,221 个站；784 个站、5,613 个分组有站方可用率；约 1,087 个站由 Pulse 轮流自测（24 小时内有读数）；已实测 516 个站。
- 所有数字取自 pulse.deedee.tech 的公开页面和公开数据文件，不含原始运行记录。
- 引用：转载数据请注明「DeeDee Pulse、月份（如 2026-12）与数据文件版本」。数据文件以 CC BY 4.0 许可。

## 常见问题

- **为什么 12 月推荐榜是空的？** 没有站点同时满足统一标准实测、7 天与 30 天可用率都达标、无警告和降智。多数分组缺 7 天和 30 天两档读数，新标准检测也还在补，按规则不补位。
- **11 月榜上的站去哪了？** 评分口径换成两层评分后，旧结论不再直接沿用，需按新标准重新检测；站点页可看各分组当前建议。
- **表格数据多久更新？** 可用率每 30 分钟一轮，站内页面随每轮采集刷新；推荐榜名单每月 1 日 09:00 固化；本仓 data/ 按月归档。
- **数据有错怎么提？** 到站内对应页面提交纠错，或在本仓提 Issue（附链接、时间、最小复现步骤，不要贴 API Key）。

## English quick guide

Pulse is a public, free ranking of AI API relay stations, tested against unified standards — no login required. Monthly picks, per-model top 3, and machine-readable data exports. As of 2026-12-18 10:49 (UTC+8), no station qualifies for the December picks.

Checklist before you top up:

1. Check 7-day and 30-day availability — both should be ≥ 95%.
2. Judge by group, not by station — one station has many groups, each with its own verdict.
3. Trust the test verdict (v4: recommended / usable / under review / not recommended), not the model name the station writes.
4. Compare prices in the same unit: effective multiplier = group multiplier ÷ verified top-up rate.
5. Start small. Top up only what you need.

Links: [monthly picks](https://pulse.deedee.tech/best) · [test your own Key](https://pulse.deedee.tech/probe) · [methodology](METHODOLOGY.md)

## 本仓结构

```
pulse/
├── README.md          # 本文档：指南 + 推荐榜 + 评分体系
├── GUIDE.md           # 选站与接入指南
├── METHODOLOGY.md     # 检测方法与数据口径
├── CHANGELOG.md       # 更新日志，版本按月份
├── CONTRIBUTING.md    # 参与指南
├── .github/
│   └── ISSUE_TEMPLATE/
│       ├── 数据纠错.md
│       └── 站长收录与踩坑报告.md
└── data/
    ├── 2026-12-ranking.json   # 推荐榜 + 按模型前三组 + 规模
    ├── 2026-12-ranking.csv    # 推荐榜
    └── 2026-11-ranking.*      # 上月归档（旧口径）
```

## 参与与纠错

- 数据有问题：到站内对应页面提交纠错，或在本仓提 Issue（[数据纠错](.github/ISSUE_TEMPLATE/数据纠错.md)），附链接、时间、最小复现步骤，不要贴任何站的 API Key。
- 站长投稿：到 [pulse.deedee.tech/probe](https://pulse.deedee.tech/probe) 自测一次，或在 Telegram 讨论群留站名与分组说明。收录免费，排名不接受付费。
- 踩坑报告：提 Issue（[站长收录与踩坑报告](.github/ISSUE_TEMPLATE/站长收录与踩坑报告.md)），写清时间、模型、分组，截图请打码。
- Telegram 频道：[t.me/deedeepulse](https://t.me/deedeepulse)；讨论群：[t.me/deedeepulse_chat](https://t.me/deedeepulse_chat)。

## 注意

- 中转站是第三方转售，任何站都可能涨价、降智或停服。本榜不担保任何站。建议少量充值、按需续费。
- 本仓只发榜单和数据，不含检测代码。检测细则不公开，只给结论。
- 官方入口：pulse.deedee.tech；Telegram 频道 t.me/deedeepulse。更新日期 2026-12-18。
- 数据口径见 [METHODOLOGY.md](METHODOLOGY.md)，以站内为准。

License: MIT（文档）；数据文件 CC BY 4.0。

# 外贸 Google SEO 与询盘获客资源大全 | Awesome Waimao Google SEO & Lead Generation

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) ![License: CC0-1.0](https://img.shields.io/badge/License-CC0%201.0-lightgrey.svg) ![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg) [![Stars](https://img.shields.io/github/stars/sasharun/awesome-waimao-seo?style=social)](https://github.com/sasharun/awesome-waimao-seo) ![Last update](https://img.shields.io/badge/last%20update-2026--12-blue.svg)

> 外贸独立站 / 官网的**谷歌 SEO、2026 AI 搜索（GEO / AI Overviews / AI Mode）与询盘获客**精选清单，持续更新。收录关键词调研、技术 SEO、结构化数据、外链建设、多语言 hreflang、询盘表单防垃圾、落地页优化、Google Ads / 社媒 / B2B 平台等当前可用工具与官方一手文档。欢迎 Star 收藏。

---

## 📮 关于本清单

由 **Gavin**（[模酷科技 ModalCube](https://modalcube.com/?utm_source=github&utm_medium=readme&utm_campaign=awesome-waimao-seo) 主理人，做外贸站和谷歌 SEO）维护。清单里的工具和官方文档足够你自己做；想找人做，看文末 [需要人帮你做？](#-需要人帮你做)。

开源配套：
- [nextjs-export-starter](https://github.com/sasharun/nextjs-export-starter) — Next.js 询盘站模板（双语 hreflang + JSON-LD + `llms.txt` + Resend 询盘）
- [dulizhan-inquiry-checklist](https://github.com/sasharun/dulizhan-inquiry-checklist) — 有流量没询盘时的转化自查


---

## ⚡ 外贸站 SEO / GEO 最小可行清单

上线 2 周内先做完这些，再谈外链与内容矩阵：

1. **能被抓** — `robots.txt` 不挡、sitemap 提交 GSC 与 Bing、HTTPS、可索引的 HTML 正文
2. **说得清** — 首页 5 秒讲清卖什么/卖给谁；产品页有可引用的参数表、认证与案例而非空话（同时利好传统排名与 AI 引用）
3. **技术不拖后腿** — 移动端可用、LCP / INP 达标、无整站 JS 白屏
4. **多语言不打架** — 每种语言独立 URL + hreflang 成对 + `x-default`
5. **询盘接得住** — 表单可达邮箱、配 Turnstile/honeypot 防垃圾、关键页都有 CTA（见 [转化清单](https://github.com/sasharun/dulizhan-inquiry-checklist)）
6. **别把钱花在 Google 明说没用的事上** — `llms.txt`、把内容切成碎块、专门为 AI 改写文案，Google 官方都说对 Google 搜索（含 AI Overviews / AI Mode）没有作用（[官方指南](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)）

---

## 📑 目录

- [关键词调研工具](#关键词调研工具)
- [谷歌官方 SEO 工具与文档](#谷歌官方-seo-工具与文档)
- [综合 SEO 平台](#综合-seo-平台)
- [Google AI 搜索、AI Mode 与 GEO（2026 最新）](#google-ai-搜索ai-mode-与-geo2026-最新)
- [技术 SEO 与网站审计](#技术-seo-与网站审计)
- [结构化数据与富结果](#结构化数据与富结果)
- [多语言与 hreflang 国际化](#多语言与-hreflang-国际化)
- [外链建设与数字 PR](#外链建设与数字-pr)
- [询盘表单与防垃圾](#询盘表单与防垃圾)
- [转化优化与落地页](#转化优化与落地页)
- [获客渠道：Google Ads / 社媒 / B2B 平台](#获客渠道google-ads--社媒--b2b-平台)
- [数据分析与追踪工具](#数据分析与追踪工具)
- [SEO 学习资源](#seo-学习资源)
- [❓ 常见问题(FAQ)](#-常见问题faq)
- [🧰 补充资源包](#-补充资源包)
- [🔗 相关清单](#-相关清单)
- [🙋 需要人帮你做？](#-需要人帮你做)
- [🤝 贡献](#-贡献)
- [📈 Star History](#-star-history)
- [📜 License](#-license)

---

## 关键词调研工具

挖掘海外买家真正在 Google 搜的词，是外贸 SEO 的起点。下面这些工具覆盖搜索量、趋势、长尾与问题型关键词。

- [Google Keyword Planner](https://ads.google.com/home/tools/keyword-planner/) — 谷歌官方免费关键词规划师，需 Google Ads 账号，提供搜索量、竞争度与 CPC 估算。
- [Google Trends](https://trends.google.com/trends/) — 免费查看关键词随时间 / 地区 / 品类的热度变化，判断季节性与新兴趋势。
- [AnswerThePublic](https://answerthepublic.com/) — 把搜索词扩展成「谁 / 什么 / 为什么」等问题图谱，适合挖内容选题与长尾词。
- [AlsoAsked](https://alsoasked.com/) — 抓取 Google People Also Ask 问题与意图聚类，适合做外贸内容大纲和 FAQ 选题。
- [Keyword Surfer](https://surfer.ai/keyword-surfer-extension/) — 免费 Chrome 扩展，在 Google 搜索结果页实时显示搜索量与相关词。
- [Ubersuggest](https://neilpatel.com/ubersuggest/) — 入门级工具，提供搜索量、关键词难度与内容创意，有免费额度可快速试用。
- [Keywords Everywhere](https://keywordseverywhere.com/) — 浏览器扩展，在搜索引擎与多个站点上叠加显示关键词数据，按量付费。
- [LowFruits](https://lowfruits.io/) — 批量分析 SERP 弱点与低竞争长尾词，适合新站寻找更容易排名的外贸内容机会。

---

## 谷歌官方 SEO 工具与文档

做谷歌 SEO，官方工具与文档永远是第一手、最权威的数据源，而且大多免费。

- [Google Search Console](https://search.google.com/search-console/about) — 谷歌官方免费工具，监控收录、抓取、真实搜索查询、点击排名与 2026 生成式 AI 表现，外贸 SEO 必备入口。
- [Google Search Central 文档](https://developers.google.com/search/docs) — 谷歌官方 SEO 指南与入门教程，讲清抓取、收录、最佳实践，最权威的入门蓝本。
- [Google PageSpeed Insights](https://pagespeed.web.dev/) — 测网页加载性能与 Core Web Vitals（LCP / INP / CLS），给出可执行优化建议。
- 🌟 [外贸网站谷歌体检](https://modalcube.com/check?utm_source=github&utm_medium=readme&utm_campaign=awesome-waimao-seo) — 模酷做的免费小工具，不用注册：30 秒看收录页数、自动生成的 25 个海外买家词里你排第几、谁排在你前面。新站还没攒够 GSC 数据时可以先用它粗看。

---

## 综合 SEO 平台

一站式覆盖关键词、外链、竞品与站点审计，是专业外贸 SEO 团队的主力工具。

- [Ahrefs](https://ahrefs.com/) — 外链数据库与竞品分析王者，Backlink Explorer、Content Gap、Site Audit 一应俱全。
- [Semrush](https://www.semrush.com/) — 全能型 SEO + PPC + 竞品平台，Keyword Magic 长尾词集群与竞品流量分析强。
- [Moz Pro](https://moz.com/products/pro) — 反链分析与新手友好，提供 Domain Authority 指标与关键词工具。
- [SE Ranking](https://seranking.com/) — 性价比较高的全套 SEO 平台，排名跟踪、锚文本分析、审计齐全。
- [SEO PowerSuite](https://www.link-assistant.com/) — 桌面端 SEO 套件，一次授权全年使用，适合预算有限的小团队。

---

## Google AI 搜索、AI Mode 与 GEO（2026 最新）

2026 年 Google 搜索最核心的变化是 **AI Overviews + AI Mode 全面铺开**，且官方在 **2026 年 8 月 31 日** 已将 Search Console 的**生成式 AI 表现报表与控制开关**向全球所有网站全量开放。谷歌官方的核心结论很明确：AI 搜索的检索增强（RAG）底层仍依托核心排名与质量系统，**扎实的传统 SEO + 不可替代的一手规格/检测/案例内容 = 最好的 GEO**，别花冤枉钱买所谓「黑科技 GEO 秘籍」。

- [Google 生成式 AI 搜索优化指南（2026 官方）](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide) — 必读！讲清 RAG 机制、非同质化内容原则、商品/本地信息接入，以及直接辟谣常见 AEO/GEO 误区。
- [GSC Search Generative AI 表现报表公告](https://developers.google.com/search/blog/2026/06/gen-ai-performance-reports) — 2026-06-03 发布、2026-08-31 起全球全量可用，在 GSC 内单独查看网站在 AI Overviews / AI Mode / Discover AI 中的展示数据。
- [GSC 生成式 AI 报表 12 月升级](https://developers.google.com/search/blog/2026/12/search-generative-ai-insights) · [Search Console API 开放 AI 表现数据](https://developers.google.com/search/blog/2026/12/search-console-api-ai-platforms) — 2026-12 起可在 API 里批量拉 AI 展示数据，做自动化周报/看板用。
- [Search Generative AI Control（GSC 官方控制）](https://support.google.com/webmasters/answer/16908024) — 站点管理是否允许内容被 Google 生成式 AI 功能引用的官方设置文档（2026-08-31 起对全球网站开放）。
- [Google Search Central — AI Features](https://developers.google.com/search/docs/appearance/ai-features) — AI Overviews 与 AI Mode 的技术收录要求说明。
- [Merchant Center AI Performance Insights](https://business.google.com/us/accelerate/announcements/ai-performance-insights/) — 电商/DTC 站追踪商品在 Google AI Mode 与 Gemini 对话中的发现与份额。
- [Bing Webmaster Tools](https://www.bing.com/webmasters/about) — 免费必装！Bing 索引同时服务 Copilot 与多家 AI 搜索，配合 [IndexNow](https://www.indexnow.org/) 主动推送新页面。
- [llms.txt 规范](https://llmstxt.org/) — 在站点根目录放一份 Markdown 导览，给**部分** AI Agent / 工具用。注意：Google 官方明确 **Google 搜索不读 llms.txt**，做了不加分也不减分（[来源](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)），别为它单独付费。
- [Google Indexing API](https://developers.google.com/search/apis/indexing-api/v3/quickstart) — 仅限 JobPosting / BroadcastEvent 类型，**普通外贸网页不要滥用**；新站老实做 GSC 网址检查 + sitemap + 优质内链。
- [FactoryBase](https://factorybase.ai) — 工厂目录站（模酷开发的项目），面向 AI 搜索的页面信息架构示例：答案胶囊 + 买家 FAQ + JSON-LD + `llms.txt` + MCP server（其中 `llms.txt`/MCP 是给其他 AI 工具用的，不影响 Google 排名）。

---

## 技术 SEO 与网站审计

外贸独立站能不能被 Google 顺畅抓取、收录、加载够快，直接决定排名上限。

- [Screaming Frog SEO Spider](https://www.screamingfrog.co.uk/seo-spider/) — 行业标准的桌面爬虫，排查死链、重复内容、缺失标签、重定向与 JS 渲染问题。
- [Sitebulb](https://sitebulb.com/) — 可视化技术 SEO 审计工具，给出带优先级的问题清单与解释，适合出报告。
- [Lumar（原 DeepCrawl）](https://www.lumar.io/) — 企业级云端爬虫，适合大型多语言站点的持续监控。
- [GTmetrix](https://gtmetrix.com/) — 网页性能测速，结合 Lighthouse 给出加载瀑布图与优化项。
- [Lighthouse（Chrome DevTools）](https://developer.chrome.com/docs/lighthouse/overview) — 谷歌出品的性能、SEO、无障碍综合评测引擎，可在 Chrome DevTools 内直接运行。

---

## 结构化数据与富结果

结构化数据让产品、规格、企业实体在 Google 与 AI 搜索中更容易被准确解析。外贸站优先做 `Organization` + `Product`/`Offer` + `BreadcrumbList`。

> ⚠️ 2026 变化：Google 已从 2026 年 5 月起**不再展示 FAQ 富结果**，相关文档也已删除（[官方更新记录](https://developers.google.com/search/updates)）。FAQ 内容照样写给买家看，但别再指望 FAQ 标记带来搜索结果里的折叠问答。

- [Google Rich Results Test](https://search.google.com/test/rich-results) — 谷歌官方工具，测试网页结构化数据能否生成富结果。
- [Schema Markup Generator（Merkle）](https://technicalseo.com/tools/schema-markup-generator/) — 免费 JSON-LD 生成器，支持多种 Schema.org 类型，一键生成代码。
- [Schema.org](https://schema.org/) — 结构化数据词汇标准的官方参考，查 Organization、Product、Offer、FAQ 等类型定义。
- [Akii Schema Markup](https://github.com/akii-technologies-ltd/akii-seo-ai-search-optimizer/tree/v3.0.4/skills/schema-markup) - 在 Claude Code 中为外贸产品页生成并审查商品与报价结构化数据。
- [TechnicalSEO.com 工具集](https://technicalseo.com/tools/) — Merkle 旗下免费技术 SEO 工具合集，含 schema、hreflang、robots 等。

---

## 多语言与 hreflang 国际化

外贸站常要做多语言，hreflang 配错会导致内容互相打架、排名错乱。

- [WPML](https://wpml.org/) — WordPress 最完整的多语言插件，自动生成 hreflang、多语言 URL 与分语种 sitemap，WooCommerce 多货币支持强。
- [Weglot](https://www.weglot.com/) — SaaS 自动翻译方案，支持 100+ 语言，自动处理 hreflang、翻译后 URL 与语言切换器，上线快。
- [Polylang](https://polylang.pro/) — 轻量级 WordPress 多语言插件，有免费版，自动 hreflang 与语言 URL，预算友好。
- [TranslatePress](https://translatepress.com/) — 前端可视化翻译，边看边改，自动生成 hreflang 与可索引的多语言页面。
- [Aleyda Solis Hreflang 生成器](https://www.aleydasolis.com/en/seo-resources-tools/hreflang-tags-generator/) — 国际 SEO 专家 Aleyda Solis 的免费 hreflang 标签生成工具。
- [TechnicalSEO Hreflang 工具](https://technicalseo.com/tools/hreflang/) — 生成并校验 hreflang 标签，避免漏掉自引用与 `x-default`。
- 🌟 hreflang 配完，用 GSC「网址检查」看各语言页里 **Google 选定的规范网址**是不是它自己（被并到英文页就说明 hreflang/canonical 打架了），再用上面的工具查成对与自引用。注：GSC 旧的“国际定位”报告已于 2022 年停用，别再找它。

---

## 外链建设与数字 PR

高质量、相关性强的外链仍是 Google 排名的核心信号，质量远比数量重要。

- [Ahrefs Backlink Checker](https://ahrefs.com/backlink-checker) — 免费查任意域名的反链概况与外链质量，做竞品外链分析的起点。
- [Hunter.io](https://hunter.io/) — 查找并验证目标网站的联系邮箱，做 outreach 与客座投稿必备。
- [BuzzStream](https://www.buzzstream.com/) — 外链 outreach 与关系管理工具，批量管理邮件、跟进与回复率。
- [HARO（Help a Reporter Out）](https://www.helpareporter.com/) — 老牌记者征集专家观点的每日邮件，回答问题换媒体引用与外链；现页面标注由 Featured 提供支持。
- [Featured](https://featured.com/) — 专家观点投稿 + HARO 等媒体机会汇总监控，适合批量找 PR 外链机会。
- [Connectively](https://connectively.us/) — 记者-专家对接平台（HARO 官网推荐的配套平台），提供媒体问答与引述机会。
- [Qwoted](https://www.qwoted.com/) — 连接专家与记者 / 媒体的 PR 平台，B2B、科技、金融领域机会多，适合做数字 PR 与背书链接。

---

## 询盘表单与防垃圾

询盘站的命门是表单——既要好填、又要挡住机器人垃圾询盘。

- [WPForms](https://wpforms.com/) — WordPress 拖拽式表单插件，内置 hCaptcha、honeypot、邮件通知，适合询盘场景。
- [Contact Form 7](https://wordpress.org/plugins/contact-form-7/) — 经典免费 WordPress 表单插件，可搭配 Turnstile / reCAPTCHA 与 honeypot 扩展。
- [Ninja Forms](https://ninjaforms.com/) — 灵活的 WordPress 表单构建器，支持条件逻辑与多种集成，适合复杂询盘流程。
- [Cloudflare Turnstile](https://www.cloudflare.com/products/turnstile/) — 免费、隐私友好的无感验证，reCAPTCHA 的轻量替代方案，推荐优先用。
- [Google reCAPTCHA](https://www.google.com/recaptcha/about/) — 谷歌验证码服务，v3 无感知评分可在不打扰真实客户的前提下过滤机器人。
- [hCaptcha](https://www.hcaptcha.com/) — 隐私友好的验证码与机器人防护方案，提供免费/商业版本和多种 CMS 集成。

---

## 转化优化与落地页

把 SEO 与广告带来的流量，通过落地页与 A/B 测试变成更多有效询盘。

- [Microsoft Clarity](https://clarity.microsoft.com/) — 微软免费用户行为分析，提供热图、会话录像与 AI 洞察，无流量上限，做 CRO 首选。
- [Hotjar](https://www.hotjar.com/) — 热图、录像与反馈调查工具，直观看到访客在询盘页卡在哪。
- [Unbounce](https://unbounce.com/) — 落地页与转化优化平台，带 AI 智能流量分配与 A/B 测试。
- [Leadpages](https://www.leadpages.com/) — 预算友好的落地页构建器，模板丰富、不限流量，适合广告落地页。
- [VWO](https://vwo.com/) — A/B 测试与实验平台，系统化验证落地页与 CTA 改动效果。

---

## 获客渠道：Google Ads / 社媒 / B2B 平台

SEO 是长期慢热，付费与平台渠道则能快速补充询盘流量，组合使用效果最好。

- [Google Ads](https://ads.google.com/) — 谷歌搜索与展示广告，直接抓「找供应商 / 找产品」的高意图查询，Performance Max 适合全渠道。
- [LinkedIn / Sales Navigator](https://business.linkedin.com/sales-solutions/sales-navigator) — B2B 获客核心，精准筛选目标公司决策者，做内容与 outreach。
- [Snov.io](https://snov.io/) — B2B 邮箱查找、验证与自动化外联平台，适合配合 LinkedIn 做外贸客户开发。
- [阿里巴巴国际站](https://www.alibaba.com/) — 交易型 B2B 平台，直接获取海外买家询盘，适合标品与批发品类。
- [Global Sources](https://www.globalsources.com/) — 老牌 B2B 采购平台，电子、礼品、家居等品类买家集中。
- [Made-in-China](https://www.made-in-china.com/) — 面向工业品与制造业的 B2B 平台，适合工厂出海获客。
- [ThomasNet](https://www.thomasnet.com/) — 北美工业品采购平台，适合机械、零部件、工业供应商。
- [Meta Business / Ads](https://business.facebook.com/) — Facebook / Instagram 广告与主页，适合品牌曝光与再营销。

---

## 数据分析与追踪工具

没有数据就无法优化。下面这套组合覆盖流量、行为与转化全链路，且大多免费。

- [Google Analytics 4](https://marketingplatform.google.com/about/analytics/) — 事件模型分析平台，追踪流量来源、行为、转化漏斗与收入归因。
- [Google Tag Manager](https://marketingplatform.google.com/about/tag-manager/) — 统一管理 GA4、广告转化、Clarity 等标签，带预览与版本控制。
- [Matomo](https://matomo.org/) — 开源、可自托管的分析工具，数据所有权完全在自己手里，GA4 的隐私替代。
- [Looker Studio](https://lookerstudio.google.com/) — 谷歌免费数据可视化，把 GA4、Search Console、广告数据汇总成一张看板。
- [SEOTesting](https://seotesting.com/) — 基于 Search Console 与 GA4 数据做 SEO 实验、改版前后对比和 AI 搜索流量报告。

---

## SEO 学习资源

外贸 SEO 知识更新快（尤其 AI 搜索 / GEO），跟着这些一线来源学最稳。

- [Google Search Central Blog](https://developers.google.com/search/blog) — 谷歌官方博客，算法更新、AI 搜索报表与最佳实践的第一手信息。
- [Ahrefs Blog](https://ahrefs.com/blog/) — 关键词、On-page、外链、技术 SEO 的深度教程，有数据支撑、有实际案例。
- [Ahrefs SEO 入门课程](https://ahrefs.com/academy/seo-training-course) — 免费视频课，约 2 小时讲完 SEO 基础，无需注册即可观看。
- [Backlinko](https://backlinko.com/blog) — 实操框架、SEO Checklist、外链策略与 AI 搜索趋势。
- [Moz Blog & Learn SEO](https://moz.com/blog) — 专家分析与 Whiteboard Friday 视频，附免费 SEO 学习中心。
- [Search Engine Journal](https://www.searchenginejournal.com/) — 行业新闻与教程聚合站，跟进 SEO / SEM 最新动态。
- [Search Engine Land](https://searchengineland.com/) — 老牌搜索营销媒体，深度报道 Google 与 SEO 行业变化。

---

## ❓ 常见问题(FAQ)

### 外贸网站用什么程序做比较好？

主流是两条路：**WordPress** 上手快、插件生态成熟（WPForms、WPML、Rank Math 等），适合内容型与中小外贸站；**Next.js** 等现代框架性能与 Core Web Vitals 更好、谷歌 SEO 上限高，适合追求速度与品牌质感的外贸独立站。外包建站前建议先看 [外包建站避坑指南](https://modalcube.com/jianzhan-guide?utm_source=github&utm_medium=readme&utm_campaign=awesome-waimao-seo)。

### 2026 年 Google AI Overviews 和 AI Mode 会把外贸 SEO 流量吸干吗？怎么做 GEO？

（Google 官方立场一句话：“为生成式 AI 搜索优化就是为搜索优化，所以仍然是 SEO”——[来源](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)。）

信息型泛词（例如「What is CNC machining」）的点击确实被 AI 摘要分流了不少，但**高采购意图词（型号、定制能力、认证标准、供应商对比）的买家依然会点进官网核实细节并发询盘**。GEO 的核心不是搞玄学标签，而是：① 保持扎实的技术 SEO 与高抓取性；② 写**AI 自己编不出来的一手信息**（实测公差参数、MOQ、交期、真实测试报告、应用案例表格）；③ 打好 Organization / Product JSON-LD，并在 GSC 的 Generative AI 报表里持续追踪。官方明确**不需要**做的：`llms.txt`、把内容切成小块、为 AI 专门改写文案、刻意堆长尾词——有人拿这些卖“GEO 套餐”，可以直接拒绝。

### 外贸建站大概多少钱？

区间很大，取决于页面量、多语言和功能。一个公开报价参考：模酷标准外贸站 15,000 元含税、约 4 周上线，谷歌 SEO 2,000 元/月起（[价格明细](https://modalcube.com/waimao-jianzhan?utm_source=github&utm_medium=readme&utm_campaign=awesome-waimao-seo)）。建议先明确「要不要靠谷歌 SEO 长期获客」，再决定预算分配；外包前先过一遍 [避坑指南](https://modalcube.com/jianzhan-guide?utm_source=github&utm_medium=readme&utm_campaign=awesome-waimao-seo)。

### 外贸 Google SEO 一般多久能看到效果？

通常 **3–6 个月**开始有稳定的自然流量与排名提升，竞争激烈的品类更久。外贸 SEO 是复利型投入：前期做好技术基础、内容结构与关键词布局，中后期持续产出内容与外链，效果会越来越明显。想快速补量可同时跑 Google Ads。

### 多语言外贸站 hreflang 必须做吗？

如果你针对多个语言 / 地区市场提供对应页面，**强烈建议做 hreflang**，否则 Google 可能在错误的语种结果里展示页面，甚至判为重复内容。WordPress 可用 WPML / Polylang / Weglot 自动生成，Next.js 可在路由层按市场配置。配置后务必用 hreflang 校验工具检查。

### 怎么防止外贸询盘表单收到大量垃圾邮件？

组合拳最有效：**Cloudflare Turnstile 或 reCAPTCHA v3（无感验证）+ honeypot 隐藏字段 + 邮箱实时校验 + 提交频率限制**。这样既能挡掉绝大多数机器人，又不打扰真实客户。

### 外贸 SEO 和 Google Ads 应该先做哪个？

不冲突，理想是并行：**Google Ads 见效快**，适合上线初期快速验证关键词与询盘转化；**外贸 SEO 是长期资产**，需要时间但单条询盘成本越来越低。预算有限时，可先用少量 Ads 测出高转化关键词，再围绕这些词做谷歌 SEO 内容。

---

## 🧰 补充资源包

### 官方 / 稳定资源

- [Google SEO Starter Guide](https://developers.google.com/search/docs/fundamentals/seo-starter-guide) — SEO 基础项的官方校对表。
- [Google AI 搜索优化指南](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide) — 2026 官方 GEO / AI Overviews / AI Mode 实践指南。
- [Google 多语言 / hreflang 文档](https://developers.google.com/search/docs/specialty/international/localized-versions) — 多国家 / 多语言外贸站必看。
- [Google 电商站最佳实践](https://developers.google.com/search/docs/specialty/ecommerce) — 产品目录、分页、URL 结构和商品数据的官方建议。
- [Cloudflare Turnstile Docs](https://developers.cloudflare.com/turnstile/) — 询盘表单防垃圾，减少验证码对真实客户的打扰。

### 可复制模板

| 模板 | 直接复制的字段 |
|---|---|
| SEO / GEO 审计表 | URL、Title、H1、索引状态、核心关键词、一手参数/案例、结构化数据、页面速度、AI 报表表现 |
| 关键词映射表 | 关键词、搜索意图、目标国家、目标页面、内容类型、月搜索量、难度、当前排名 |
| 多语言检查表 | 语言/地区、URL、canonical、hreflang、翻译状态、母语校对、GSC 覆盖状态 |
| 询盘转化表 | 来源关键词、落地页、CTA、表单提交率、垃圾询盘率、有效询盘数、下一步优化 |

---

## 🔗 相关清单

- [Next.js 外贸询盘 Starter](https://github.com/sasharun/nextjs-export-starter)
- [独立站询盘转化清单](https://github.com/sasharun/dulizhan-inquiry-checklist)
- [外贸建站资源大全](https://github.com/sasharun/awesome-waimao-jianzhan)
- [出海建站与品牌出海资源大全](https://github.com/sasharun/awesome-chuhai-jianzhan)
- [外贸独立站资源大全](https://github.com/sasharun/awesome-waimao-dulizhan)
- [工厂官网与制造业出海建站资源大全](https://github.com/sasharun/awesome-gongchang-website)
- [工厂获客与制造业出海获客资源大全](https://github.com/sasharun/awesome-gongchang-huoke)

---

## 🤝 贡献

欢迎提交 PR 补充优质资源或报告死链，详细标准见 [CONTRIBUTING.md](CONTRIBUTING.md)：

```markdown
- [名称](https://example.com/) — 一句中文说明（20–40 字，讲清它解决什么问题）。
```

要求：资源真实、当前可用，贴合外贸 Google SEO / GEO 与询盘获客主题；请勿提交失效链接、带追踪参数的 URL 或纯广告。

---

## 📈 Star History

[![Star History Chart](https://api.star-history.com/svg?repos=sasharun/awesome-waimao-seo&type=Date)](https://star-history.com/#sasharun/awesome-waimao-seo&Date)

---

## 📜 License

本清单内容采用 [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/) 公共领域贡献协议，可自由使用与分发。

---

## 🙋 需要人帮你做？

清单够你自己做。想省事的话，模酷可以帮你做，价格公开（以[官网](https://modalcube.com/guge-seo?utm_source=github&utm_medium=readme&utm_campaign=awesome-waimao-seo)为准）：

| 服务 | 价格 / 周期 |
|---|---|
| 谷歌 SEO（月报用 Search Console 数据列收录、曝光、点击和排名，按月付、可随时停） | 2,000 元/月起 |
| 老站技术整改 | 3,800 元 |
| 标准外贸站（Next.js，英文，源码和账号归你） | 15,000 元含税，约 4 周上线 |

> 先免费用：[外贸网站谷歌体检](https://modalcube.com/check?utm_source=github&utm_medium=readme&utm_campaign=awesome-waimao-seo) · [《外包建站避坑指南》](https://modalcube.com/jianzhan-guide?utm_source=github&utm_medium=readme&utm_campaign=awesome-waimao-seo)（不用留资料）
>
> 联系：[提交项目询单](https://modalcube.com/contact?utm_source=github&utm_medium=readme&utm_campaign=awesome-waimao-seo)（48 小时内回复）· 📧 qigaoxin@modalcube.com · 💬 微信 gav1nq

扫码关注，外贸建站与 Google SEO 内容持续更新 👇

<table align="center">
  <tr>
    <td align="center" width="50%"><img src="assets/qr-fuwuhao.png" width="170" alt="模酷科技微信"><br><b>模酷科技 · 微信</b><br><sub>建站咨询 · 案例 · 服务对接</sub></td>
    <td align="center" width="50%"><img src="assets/qr-gongzhonghao.png" width="170" alt="模酷科技服务号"><br><b>模酷科技 · 服务号</b><br><sub>外贸建站 · Google SEO · 出海干货</sub></td>
  </tr>
</table>

欢迎 PR 一起完善。

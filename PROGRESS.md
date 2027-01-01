T0705-08 design tokens synced to RULES.md; no existing page styles changed.
T0705-04 merged T0705-04/07/08 wan-rules PRs; main is on WAN constitution v1.2 and design tokens, pending tag v2026.07.05-wan-rules-v1.2.
T0705-04 tag v2026.07.05-wan-rules-v1.2 pushed; main check_wan_constitution.sh PASS.
T0705-13 wan-rules v1.3 synced to CLAUDE.md.
T0705-15 rules slimmed: archived audit items to docs/archive, rewrote BJT entitlement/language/payment/security/architecture notes where applicable.

T0706-04 WAN 宪法 v1.4 已同步到 CLAUDE.md，MERGE_GATE 宪法版本校验保持启用；bjt 新题 mode 门禁在 bjt repo 落地。

T0706-24 WAN 宪法 v1.5 已同步到 CLAUDE.md；新增域名/API入口切换三同步与手动权益 entitlement_log 留痕红线。

T0707-14 WAN 宪法 v1.6 已同步到 CLAUDE.md，FREEZE.md 冻结区同步到仓库根目录；新增冻结区、任务三分类、CC 交付六栏规则。
M0731-18 fishing 真提交验收补强：固定 `site=fishing` 与 `sourceSite=fishing.nice.okinawa`，并以自动测试保证仅后端成功后显示已收到。
FISH-0821-HOTFIX-04 生产 Square 卡表单真实 Chromium 复验可渲染；补前端 stage 错误上报、`?debug=1` 明文诊断与 Square 字体 CSP 白名单，待 PR/Wan-Verified 发布。
FISH-0821-HOTFIX-04 追加：补生产两域 `/api/square/*` 路由；Square 提交失败显示 HTTP 状态码+服务端 message，并上报 `authorize-submit`。
FISH-0923-13：夜钓套餐、FAQ、llms.txt 事实段与 JSON-LD Offer 已上线（PR #79，生产 SHA e7b04e4，Pages 部署成功）。
FISH-0923-15：六语套餐价格改版施工完成，已上线：PR #81，生产 SHA 371b6b4aafbf5f07c3556e5e438d31e6a14e4a29，Pages 部署成功；回滚点 e7b04e475ddd31ac61d58648003050a905d176a3。

M1017-01 B内容：新增已验收船只介绍静态页 `/chatanboat/`，待 PR/MERGE_GATE 与 Pages 发布；核心业务零修改。

M1017-02 C包装：船页收紧区块留白，主图去拱门改正方形；其余照片尺寸和内容不变。

M1025-01 A功能：PR #86 新增翻译同行预授权网页，用户本轮已批准且候选已修正翻译订单自动邮件的取消条款一行。独立43/43模拟测试通过，旧两品牌邮件及28张网页与基线一致。B在先保存生产恢复锚后，只发一次PayPal空POST，收到403/1010立即停止；Square未探测，无重试。前后健康与脚本均200且内容不变，无须回滚。未上线、未发信或操作真实订单；仍待公网浏览器、路由验收及具体候选生产发布批准。完整恢复锚与请求结果见records.md。

M1025-01 服务说明追加：按用户中文母版加入英文服务说明及勾选确认，translation新建订单使用独立条款版本；PayPal仅对新品牌补服务端同意校验，Square保留原校验。46/46模拟测试通过、旧品牌28页一致；本轮未重复线上探测、未发信、未部署，独立代码复核已通过；仍待既有发布验收。

M1025-01 简版：按“短一点 放上网ok”缩为三段服务说明+一行勾选，条款版本v2；46项测试及28张旧页对比通过。上线已获本轮明确授权，当前Cloudflare发布后台停在登录页，待安全认证及既有预览验收；尚未上线。

M1025-01 上线阻塞更正：用户已多次授权上线；实际缺公网支付页验收与现有Actions要求的annotated tag推送能力，当前GitHub工具无此操作、CLI无已建立写认证、网页未登录。CF登录不是现有生产发布链必要步骤，不再重复尝试。PR #86与恢复锚保留，未合并或部署。

## M1104-03 · A功能 · 2026-11-04

- 新增页脚前固定旅游新闻橱窗，六语卡片界面；正文链接指向已发布的 Nice 三语交通指南。
- 候选只修改 index.html、新增 travel-news/index.html 及记录；旧页面和台风提示完整保留。
- 仍待 Wan 在 Review 验收；未合并或部署。对学习、支付、预授权三项零影响：无相关文件变更。
- 自测：插槽外字节守恒、六语切换、正文链接、移动端；回滚为撤销本任务提交。


HB-358 / BR-2026-046 (2026-11-24): four-language marine-weather advisory candidate; main article plus fishing/snorkel existing news cards only. Publication pending Wan Review. No payment, entitlement, booking, or production data changes.


HB-374 (2026-11-25): news shelf follows page language, preserves manual choice per browsing session, falls back to English then original Chinese; article data unchanged. Preview candidate only, not published.

HB-389 / BR-2026-053 (2026-11-26)：仅新增当日海况新闻卡，四语链主站，ko/th沿现有英文回退；旧卡及组件逻辑保留。

HB-417 / BR-2026-057 (2026-11-27)：仅新增当日海况新闻卡，四语链主站，ko/th沿现有英文回退；旧卡及组件逻辑保留。

BR-2026-060 / BR-2026-060 (2026-11-28)：仅新增当日海况新闻卡，四语链主站，ko/th沿现有英文回退；旧卡及组件逻辑保留。


## HB-504 / HB-506 / Muse-1201-2 | 2026-12-02
Approved fishing public copy only: remove withdrawn method, specify yellowfin, conditional sashimi, remove telephone schema, link cancellation policy, update six-language FAQ capacity and cancellation tiers, and half-day 80,000 including equipment. Full-day 130,000 plus equipment 10,000/person, night/shared plans and payment logic unchanged. Five short capacity labels await approved copy per task exception. Targeted checks pass; release receipt in handoff.
HB-523（2026-12-02）：首页船长短标签五语按克劳德审定稿替换为 GT 4 人／其他 6–10 人，英文不变；拼船35、夜钓6及其他正文逐字未改。上线前单项校验通过，沿原Pages流程发布。

HB-540 (2026-12-03): Correct English package prepayment copy to existing booking-guide card authorization explanation; specify full amount in English guide/home and Simplified/Traditional home FAQ/schema. Prices, cancellation copy, payment page/Worker/settings unchanged. Missing Japanese/Korean/Thai full-amount source awaits approved translation. Rollback base9e202bb.

## HB-549 — 2026-12-03
B内容：按 E 审定日韩泰第一句补全额预授权，首页FAQ正文/JSON-LD共六处；不改其余句子、价格、取消规则和支付入口。独立PR/Pages上线并核对公开基线。


BR-2026-080 · 2026-12-14：已审定二世古安全新闻及既有入口候选；保留历史公告日期，临发核第3号仍场外关闭。仅内容，无程序/支付/预授权变更，待公网核验。


BR-2026-081 · 2026-12-14：已审定札幌共乘/滑雪巴士新闻及既有卡片候选；官方与运营页面日期、单程巴士票价已复核。仅内容，无程序/支付/预授权变更，待公网核验。

Muse-1216-06｜2026-12-16：公开预约/导航修复候选；仅展示与链接，不改价格、支付、会员、订单或新闻。待独立复核及发布。
- HB-889 | 2026-12-18 | 内容候选完成，待 Wan 本行批准；未上线。检查与回退见 /Users/jiajia/repos/HB-889/REPORT.md。

Muse-1216-06｜2026-12-22：PR106接续PR109主线，只解记录冲突，保留套餐页样式；预约入口和12月WhatsApp原候选待本轮核验发布。

BR-2026-139 · 2026-12-26：旅行资讯加一张四语卡片（冲绳11月游客数），正文在主站；只加内容，回退撤本PR。

HB-1047 · 2026-12-26：英文首页顶部加「英语安排私人包船」一段和 5 条问答（只在英文界面显示），英文套餐攻略加 Private reef fishing charter 一节；照 Duet 三审版，一字不改，无新价格。只动英文内容，回退撤本PR。

HB-1052 · 2026-12-27：新增英文问答页 8 页和目录页 `/en/faq/`（每页只答一问、带 Last updated 和 FAQPage 结构化数据），文字照羊咩咩写、长颈鹿互审、Duet 三审的文档原样；sitemap、llms.txt、首页指南链接各加入口。不碰支付、表单和 Worker。

HB-1052 · 2026-12-28：旅行资讯加一张四语卡片（钓鱼新闻第1篇：年末钓鱼），正文在主站；只加内容，回退撤本PR。
HB-1085 · 2026-12-29：首页第 1 屏按钮下加一句下一步（13 语，中文母版），链到 /en/how-booking-works/，链接带 utm_campaign=hb1085 供现有访客统计计数；只改 index.html，回退撤本PR。候选，待 Wan 说合并。
HB-1112 (2027-01-01): 首页首屏加 2 句直答（6 人可包船、半日／全日参考价，13 种语言），llms.txt 同加。数字与站上现价一致；对支付、付费学习、预授权三项零影响。回退：revert 本 PR。

HB-1117 · 2027-01-01：页脚加静态联系方式（info@nice.okinawa 明文和 WhatsApp 链接），让不跑脚本的抓取也读得到。价格、登录、购买、权益不动。回退：撤本 PR。

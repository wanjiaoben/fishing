# RECORDS — fishing

> 此文件由 Claude / CC / Codex 共同维护。每次执行任务后更新对应区块。

---

## 📍 当前状态

- **阶段**：维护中
- **最后更新**：2026-12-22
- **负责人**：Wan

---

## ✅ 已完成

| 日期 | 执行者 | 内容 |
|------|--------|------|
| 2026-09-23 | Codex | FISH-0923-15 六语套餐价格改版施工：Plan 01/02/03/05 半日 ¥70,000、全日 ¥130,000，装备 ¥10,000/人另计；Plan 04 过夜 ¥140,000–¥470,000，装备按行程询价；Plan 06 夜钓补充含装备；同步首页、FAQ、JSON-LD、llms.txt、英文套餐页与现价 FAQ，PR #81 已 squash 合并，生产 SHA 371b6b4aafbf5f07c3556e5e438d31e6a14e4a29，Pages 部署成功；回滚点 e7b04e475ddd31ac61d58648003050a905d176a3 |
| 2026-09-23 | Codex | FISH-0923-13 新增 Night Fishing Charter Plan 06、两条 FAQ、FAQPage JSON-LD 夜钓问答、OfferCatalog Service/Offer 与 llms.txt 夜钓事实段；未改既有 plan、月历、取消政策、/fishing-seasons/ 或 sitemap；PR #79 已 squash 合并 e7b04e475ddd31ac61d58648003050a905d176a3，Pages 部署成功，回滚点 912b229d9dce97cc45e08623dff2a907a394bc46 |
| 2026-09-07 | Codex | BOOKING-0907-03 增加 provider 真值授权到期、activity_end_at、后台红黄绿风险提示、CHECK 面板与 provider expiry refresh 施工 PR；不改扣款/释放/void 语义，待 Wan 合并 |
| 2026-08-22 | Codex | FISH-0822-02 新增客户端错误 D1 落库（30 天清理）、后台订单客户端事件折叠区与诊断字段测试；生产 ¥100 PayPal 单待 Wan 提供/操作 admin token，未伪造订单或支付结果 |
| 2026-08-21 | Codex | FISH-0821-04 将 PayPal 客人页路由扩展至 activity.nice.okinawa，新增订单 brand（fishing/snorkel）与品牌化客人页，保留 fishing 旧链接；待 Wan 完成 ¥100 snorkel 真浏览器授权与 Release 验收 |
| 2026-08-21 | Codex | FISH-0821-HOTFIX-04 生产 Square 卡表单真浏览器复验可渲染；补 Square 前端 stage 错误上报、`?debug=1` 明文诊断、短码诊断字段与 Square 字体 CSP 白名单；待 PR/Wan-Verified 发布 |
| 2026-08-21 | Codex | FISH-0821-HOTFIX-04 追加：补两域 `/api/square/*` Worker 路由，Square 提交失败改显示 HTTP 状态码与服务端 message，并以 `authorize-submit` 上报 `/__client-error`；待 PR/Wan-Verified 发布 |
| 2026-08-21 | Codex | FISH-0821-02 补充 Chatan Amberjack trip report 的同日餐厅处理与 ATM 事实，价格改为 4 人总额 ¥166,000，并同步 llms.txt 摘要；待 PR 验收 |
| 2026-08-21 | Codex | FISH-0821-01 新建 Chatan 全日 Amberjack trip report、列表页、两档无 EXIF WebP 图片；同步首页/套餐页入口、sitemap 与 llms.txt；待 PR 验收 |
| 2026-08-21 | Codex | FISH-0820-10 在首页与英文套餐页价格表下新增 Included / Not included / Free on request 三段内容及 FAQPage 对应问答；Fishing licence 因待 Wan 确认未写入 |
| 2026-08-21 | Codex | FISH-0820-08 全站价格改为五档 all-inclusive 套餐，首页与英文套餐页同步 FAQ/Offer JSON-LD、llms.txt 与协调口径；待 PR 合并后记录生产 merge SHA |
| 2026-08-20 | Codex | FISH-0820-05 合并 PayPal Authorization Sandbox 基线 #31（merge `b0a61a66696ff26f748ae0ae21e0db74c2769083`）；创建独立生产 D1 `fishing-paypal-auth`（`b86a0510-35dd-43f4-9bda-f1f9e5e7e6d2`）、生产配置、任意 JPY 授权单后台入口与 tag/Wan-Verified 发布门禁；未注入 Live secret、未发 PayPal 请求、未部署生产 |
| 2026-08-08 | Codex | M0808-14 将 fishing 既有价格、港口、季节鱼种、取消政策等事实写入 `llms.txt`，补 Service/Offer JSON-LD 价格结构化，并轻量优化图片属性与体验图体积 |
| 2026-08-05 | Codex | M0805-13 rev2 下线 fishing 首页询盘表单，原位置改为 Email / WhatsApp 明文直连块，并接入第一方 contact_click 渠道统计 |
| 2026-08-05 | Codex | M0805-03 确认 fishing 无 GA 残留，保留唯一第一方 `analytics.nice.okinawa` beacon，并将表单成功事件接入第一方信标 |
| 2026-07-31 | Codex | M0731-18 为 fishing 真提交补 `site=fishing` / `sourceSite=fishing.nice.okinawa` 自动校验，并与三站 Worker 精确 CORS 门禁对齐 |
| 2026-08-01 | Codex | M0731-15 移除 fishing 的 GA 代码，保留唯一第一方 `analytics.nice.okinawa` beacon，并补回归测试 |
| 2026-06-13 | sg | 在 `index.html`、`robots.txt`、`sitemap.xml` 补充公开页 SEO metadata 与站点地图配置 |
| 2026-06-13 | sg | 在 `index.html` 补充公开页 `hreflang` metadata |
| 2026-06-12 | sg | 接入 shared analytics tracking，统一站点埋点能力 |
| 2026-07-31 | Codex | M0731-15 将 fishing 表单从假成功提示改为真实 POST 到现有 Nice Okinawa inquiry Worker，并加入 Turnstile 与失败提示 |
| 2026-07-27 | Codex | M0727-17 按 snorkel 样板补齐 fishing 的 AI bot robots 显式 Allow 与 OG/Twitter 站内分享图；核查 llms、真人区块与 FAQ 结构化数据 |
| 2026-06-09 | Codex | 新增 `CLAUDE.md`、`RULES.md` 和 `records.md` |
| 2026-06-09 | Codex | 填入 fishing 专属港口和服务信息 |
| 2026-06-09 | Codex | 清理首页中文客群地域标签，改为 `中文圈` / `Chinese-speaking visitors` |
| 2026-06-09 | Codex | 在 `RULES.md` 加入旅行活动保险与协调说明 |
| 2026-06-09 | Codex | 在 `RULES.md` 加入 `records.md` 收工维护规则 |
| 2026-06-09 | Codex | 将旧记录文件更名为 `records.md`，避免与 progress.nice.okinawa 混淆 |

---

## 🔄 进行中

- M1025-01 简版上线请求：Wan 本轮要求“短一点 放上网 ok”，明确授权本任务简版上线。英文服务说明缩为三段，勾选文字缩为一行，保留人员安排/语言沟通协助/不保证无误或结果/适用法律范围内不请求损害赔偿/重要金额和合同自行确认决定；由勾选句完成服务条款、预授权、费用及取消条款的确认。条款版本升至 `translation-auth-v2026-10-25-v2`，不复用长版v1身份。46/46模拟测试及28张旧品牌页面对比通过。
- M1025-01 发布接入状态：可用连接未提供Cloudflare部署能力；已检索插件，无Cloudflare匹配结果。按浏览器技能打开现有发布后台，停在 `https://dash.cloudflare.com/login`，尚未登录或使用任何保存的密码。需用户通过安全认证方式提供登录后才能继续核对预览/发布；此为登录阻塞，不是再次请求已获授权的网页修改。现阶段未合并、未生产部署、未发信或操作真实订单。

- M1025-01 服务说明追加：Wan 本轮提供中文母版并要求英文加入翻译同行网页、勾选后才能继续。中文母版：本公司将根据客户事先提供的需求及资料，尽力安排最合适的人员，积极参与沟通、协调及确认工作。客户理解本服务属于语言及沟通协助，不保证翻译绝对无误或达成特定结果，并承诺在适用法律允许的范围内，不就本服务向本公司请求任何形式的损害赔偿。所有涉及金额、条款、合同内容等重要事项，请客户在充分理解并确认后自行决定。完成支付即表示您已阅读并同意本说明，以及预约确认中的费用和取消条款。
- M1025-01 服务说明实现：英文完整说明置于原勾选框前；勾选文字同时覆盖服务说明、预授权及确认邮件中的费用/取消条款。由于本页实际为预授权，英文确认动作写为 payment or card pre-authorization，避免把冻结误写为扣款。新建翻译订单独立版本 `translation-auth-v2026-10-25-v1`；复用现有 consent 表记录该版本。PayPal新增仅针对translation的服务端同意/版本校验，Square沿用原有校验；原两品牌条件不变。用户取消勾选则两个客户端路径均停止，不调用tokenize或提交接口。46/46全mock测试通过，28张旧品牌页面逐字节一致；未发线上POST、未发信、未操作生产或资金，独立代码复核已通过（候选 `cecd409aaae985e02fa6e7338f8c1178cdfceaed`）：英文覆盖原文要点，两通道未勾选停止，服务端拒绝未同意/版本不符，均在provider调用前记录订单、版本、时间及UA；旧品牌完整邮件不变。仍待既有发布验收。

- M1025-01 A功能当前状态：PR #86 独立分支新增翻译同行（translation / Accompanying Interpretation）预授权及 Wan 已批准英文网页条款；一个月内取消收费、天气等不可抗力例外、实际时长和费用可能与预授权金额不同、确认现金收款后手动释放。用户本轮明确批准 A（翻译订单自动确认邮件仅替换取消条款一行）与 B（两个生产接口各一次无订单号、无卡信息空请求，先保存回滚点）。A已按批准文案修改为 `Cancellation terms: Please refer to your confirmation email.`，旧两品牌邮件不变；未真实发信。本次不包含新候选的生产发布授权。
- M1025-01 修改范围：仅 `worker/src/index.js`、`worker/src/authorize-page.js`、`worker/test/paypal-auth.test.mjs`、`records.md`、`PROGRESS.md`。独立复核43/43模拟测试通过、旧两品牌完整邮件与基线相同、28张旧品牌网页逐字节一致。空请求单测在数据库、provider或后台任务被调用时立即失败，两个处理函数均在这些调用之前拒绝。未合并/部署、未真实建单或操作授权，未改provider接口、路由、资金状态机、生产数据或学习产品。
- M1025-01 B检查前恢复锚：最近成功的预授权生产发布为 https://github.com/wanjiaoben/fishing/actions/runs/34074785724 ，标签 `fishing-paypal-auth-v2026.09.07-booking-0907-06-copy`，tag object `52f455f6832952d517225117f1b9c527c8f58a9a`，源码 `7d43d973ff4677ac1b5c8e487cdebcb1ae22dc26`，日志记录 Worker version `68d097be-367c-4910-a079-40154180b4bf`。此为成功发布记录中的版本，非 Cloudflare 控制面当前版本查询。检查前线上健康与脚本均HTTP200；脚本SHA256 `a39155496512bbe7e5b20f78fe2fd0ae1ed4742baf6118fe845d83d84c0e7e8b`，与该稳定源码完全一致。恢复锚在任何B请求之前随提交 `c0209b36cc1bcecb404844d6e5fc260ebb62c590` 入仓。
- M1025-01 B实际结果：2026-10-25 08:55 JST（23:55 UTC前日），向 `https://activity.nice.okinawa/api/paypal/authorize-order` 发送恰好一次 `{}`，收到HTTP403、正文 `error code: 1010`；不是预期业务400，按预先约定立即停止，无重试、无绕行、无Square POST。检查后健康接口及脚本仍HTTP200，健康JSON和脚本字节均与检查前一致。B未发布代码或提交任何真实订单信息，无须执行代码回滚；没有数据库或资金恢复操作。此结果不算支付接口验收通过。
- M1025-01 发布待办：邮件阻塞已通过本轮明确授权修复，独立代码验收通过；此前自动审批拒绝后经用户本轮授权才执行B。仍缺公网Worker preview、真实浏览器按钮/卡表单验收、成功的生产无卡路由探测和绑定具体候选的发布批准。Chromium下载返回无效压缩包，生产POST被拦403/1010；不关闭安全规则、不换方式绕过，不得将本地模拟400当线上成功。保持Draft，禁止合并及生产tag。恢复锚仅供必要时恢复Worker代码，不是资金/数据库备份，也不代表已经演练一键回滚。

- M1017-01 B内容：将 Wan 已验收的英文船只介绍页原样接入 `/chatanboat/`；原版 logo、2026 年已获同意的客人照片、禁止外传声明；独立静态目录，等待 PR 检查及 Pages 发布。页面沿用已批准英文版本，多语补齐另记后续内容任务。


- M1010-FAQ B内容：已批准 FAQ 本地补丁已完成，六语言与 FAQPage 同步；内容一致性、JS/JSON 语法与本地宪法检查通过；现有测试 fishing 41 / snorkel 8 通过。此前 GitHub 分支创建因集成权限 403 受阻；2026-10-10 用户完成官方 Connector 安装后，已核实安装仅覆盖 fishing/snorkel，分支创建成功。本 PR 复用既有已验证补丁，合并及实际 Pages 上线以 PR/checks 与生产页面证据为准。中文及最终三项修订依据本次明确授权，未修改历史订单。

| 任务 | 说明 | 开始日期 |
|------|------|----------|
| 清理 macOS 垃圾文件与忽略规则 | 工作区新增 `.gitignore`，并删除已跟踪的 `.DS_Store` / `img/.DS_Store`；尚未提交，需确认是否连同其他仓库统一清理 | 2026-06-19 |
|  |  |  |

---

## 📋 待办

| 优先级 | 任务 | 备注 |
|--------|------|------|
| 高 | 活动当天早检 | BOOKING-0907-03 后续项：可并入 Daily Brief 红项，检查 AUTHORIZED 单授权到期是否覆盖活动结束后 6 小时 |
| 中 | 按 activity_end_at 精确到小时开放窗口 | BOOKING-0907-03 后续项：当前生成链接仍按 trip_date 天级窗口；后续可按 activity_end_at 精确到小时 |
| 高 | 每次任务结束更新本文件 | 写入已完成、进行中、待办、技术备忘或操作日志 |
| 中 | 检查页面是否展示旅行保险与协调说明 | 规则已写入，页面文案需后续确认 |
| 低 |  |  |

---

## 🗒️ 技术备忘

> 记录这个项目的关键规则，防止 AI 重复犯错。

- 出发港口：Chatan / Kadena / Awase；离岛 Ishigaki / Miyako 请直接咨询。
- 服务类型：初学者体验拼船、半日/全日包船、GT / Tuna / Amberjack / Jigging、多日远征。
- 不在站内处理支付。
- 中文用户不得用中国、台湾、中国香港、香港或对应旗帜区分；使用 `简体中文`、`繁体中文`、`中文圈`。
- 旅行活动页面必须说明现场活动保险、自行购买海外旅行保险、翻译协调边界和联系担当。
- M0805-06 生产发车回滚锚：合并前 `origin/main` 为 `b28d112754b3904d4c6929e4a3ab837795741a66`，#24 原始施工提交为 `5bba9bc288ec47fbb13db0b04f3e75c5a868bb85`。如需回滚，revert #24 squash merge commit，并复验 `https://fishing.nice.okinawa/`。
- M0805-15 生产发车回滚锚：合并前 `origin/main` 为 `d2d58362f25e90a6798c028eaf73dba7fe5a45d3`，#25 原始施工提交为 `9fb75a476c2f34e19a6ea6cc05d6a4ae6c55e966`。如需回滚，revert #25 squash merge commit，并复验 `https://fishing.nice.okinawa/`。
- FISH-0821-HOTFIX-02：Square 仅全额 Complete，使用独立 Sandbox/Production secret 命名；Sandbox 施工分支基线为 origin/main 1a9c45a。
- M0808-17 生产发车回滚锚：合并前 `origin/main` 为 `fc8a79b97354eee99db5f733a23a9965e127d98a`，#26 发车校验提交为 `2afb1e4ba47be8e0faacb59170724093719897d1`。如需回滚，revert #26 squash merge commit，并复验 `https://fishing.nice.okinawa/`。
- M0808-26 生产发车回滚锚：合并前 `origin/main` 为 `4de81e333470d51f42e03e08744ffad5689bacc6`，#27 squash merge commit 为 `00f889a38713a9aa9e11ed0de9643f6c39fa1c7a`。如需回滚，revert #27 squash merge commit，并复验 `https://fishing.nice.okinawa/` 与 `https://fishing.nice.okinawa/fishing-seasons/`。

---

## 📝 操作日志

| 2026-10-25 | Codex | M1025-01：在独立分支准备翻译同行预授权网页及后台选项，41 项测试通过，旧两品牌 28 页 HTML 回归一致；自动邮件链接问题落档 | ⏳ 待邮件修改授权、真实预览与生产验收；未上线 |

| 2026-09-12 | Codex | FISHING-COPY-0912-01：修正首页页脚跨站链接；保留 golf.nice.okinawa，移除不存在的 diving/whale 链接 | ✅ 仅修改 `index.html` 页脚；未部署、未发信、未下单 |

| 日期 | 执行者 | 操作 | 结果 |
|------|--------|------|------|
| 2026-08-20 | Codex | FISH-0820-05：合并 #31；新建生产 D1 并应用五表 migration；补生产 wrangler 配置、任意订单 API/客户专属授权页、后台新建单 UI、生产 tag 发布 workflow；未注入 Live secrets、未部署 | ✅ 前置施工完成，待 FISH-0820-06 |
| 2026-08-21 | Codex | FISH-0821-HOTFIX-03 追加⑦：将 Square 初始化兜底改为 25 秒，加入加载进度提示并补成功状态清理/按钮启用测试 | ✅ 本地测试通过 |
| 2026-08-20 | Codex | FISH-0820-02 新增 isolated PayPal Authorization Sandbox Worker/D1 施工稿：AUTHORIZE 订单、客户授权页、后台 void/capture、webhook 验签、audit log 与 Sandbox runbook；未上生产 | ⚠️ |
| 2026-08-19 | Codex | FISH-0819-01 新增 `/en/guides/okinawa-fishing-packages/` 英文引流内容页：Chatan 私人船钓 4h 与 Kadena Kayak/SUP+Fishing 两套餐，CTA 导 WhatsApp/email 询盘，并收录 sitemap/llms | ✅ |
| 2026-08-17 | Codex | FISH-0817-01 强化英文首页 AI 询盘路径：前置真实出发港、2/3 人包船示例与 WhatsApp CTA；新增 `/en/guides/where-to-stay-fishing/` 住宿区域指南并收录 sitemap/llms | ✅ |
| 2026-08-08 | Codex | M0808-26 经 Wan 授权将 #27 转 Ready 并 squash merge，上线 `/fishing-seasons/`；GitHub Pages 部署 `31249259089` success，生产十项点验 PASS | ✅ |
| 2026-08-08 | Codex | M0808-19 从内容稿新建 `/fishing-seasons/` 英文季节页；追加 sitemap/llms 索引、首页 guide 末尾入口，并补 LocalBusiness telephone/image/priceRange 结构化字段 | ✅ |
| 2026-08-08 | Codex | M0808-17 发车前追加 schema.org 官方校验与 Google Rich Results Test；修正 #26 中 Service/Offer JSON-LD 关系到零 error 后发车 | ✅ |
| 2026-08-08 | Codex | M0808-14 从 `origin/main` 干净临时 worktree 起工；不改页面可见文案、plan、FAQ、robots、表单或 GA；仅结构化暴露既有事实并压缩 `img/exp-fishing-2.jpg` | ✅ |
| 2026-08-05 | Codex | M0805-13 rev2 从 `origin/main` 干净临时 worktree 起工；移除首页询盘表单、Turnstile 与 inquiry endpoint 前端引用；未改 inquiry Worker、D1 与其他站 | ✅ |
| 2026-08-05 | Codex | M0805-03 在 `origin/main` 干净临时 worktree 起工；保留现有真实提交链路与失败提示，只在提交成功后通过第一方 analytics endpoint 上报 `contact_click` / `form`；补成功/失败路径回归测试 | ✅ |
| 2026-08-01 | Codex | M0731-15 从 `origin/main` 干净临时 worktree 起工；移除 GA 初始化与表单成功后的 GA 事件副作用，保留 M0731 真提交 endpoint/payload/失败处理；确认第一方 beacon 唯一 | ✅ |
| 2026-07-31 | Codex | M0731-18 承接 M0731-15 真提交分支，新增静态回归测试；共享 Worker 已在独立分支补 fishing 精确 origin 与来源落库测试 | ✅ |
| 2026-07-31 | Codex | M0731-15 在干净临时 worktree 从 `origin/main` 起工；复核 snorkel inquiry Worker/Resend/D1 链路，只改 fishing 前端提交与 records；发现 Worker CORS 尚未允许 `https://fishing.nice.okinawa`，合并前需处理 | ⚠️ |
| 2026-07-27 | Codex | M0727-17 在干净临时 worktree 从 `origin/main` 起工；只改 fishing，补 `robots.txt` 的 GPTBot/ClaudeBot 显式 Allow，新增 `img/og-fishing.jpg` 并在首页补 OG/Twitter 图卡；llms.txt 与真人区块只读核查 | ✅ |
| 2026-06-29 | Codex | 运行 Daily repo records updater，核对 2026-06-28 提交与当前工作区；未发现昨日提交，`.gitignore` 与已跟踪 `.DS_Store` 清理仍在进行中 | ✅ |
| 2026-06-28 | Codex | 运行 Daily repo records updater，核对 2026-06-27 提交与当前工作区；未发现昨日提交，`.gitignore` 与已跟踪 `.DS_Store` 清理仍在进行中 | ✅ |
| 2026-06-27 | Codex | 运行 Daily repo records updater，核对 2026-06-26 提交与当前工作区；未发现昨日提交，`.gitignore` 与已跟踪 `.DS_Store` 清理仍在进行中 | ✅ |
| 2026-06-26 | Codex | 运行 Daily repo records updater，核对 2026-06-25 提交与当前工作区；未发现昨日提交，`.gitignore` 与已跟踪 `.DS_Store` 清理仍在进行中 | ✅ |
| 2026-06-25 | Codex | 运行 Daily repo records updater，核对 2026-06-24 提交与当前工作区；未发现昨日提交，`.gitignore` 与已跟踪 `.DS_Store` 清理仍在进行中 | ✅ |
| 2026-06-24 | Codex | 运行 Daily repo records updater，核对 2026-06-23 提交与当前工作区；未发现昨日提交，`.gitignore` 与已跟踪 `.DS_Store` 清理仍在进行中 | ✅ |
| 2026-06-23 | Codex | 运行 Daily repo records updater，核对 2026-06-22 提交与当前工作区；未发现昨日提交，`.gitignore` 与已跟踪 `.DS_Store` 清理仍在进行中 | ✅ |
| 2026-06-22 | Codex | 运行 Daily repo records updater，核对 2026-06-21 提交与当前工作区；未发现昨日提交，`.gitignore` 与已跟踪 `.DS_Store` 清理仍在进行中 | ✅ |
| 2026-06-21 | Codex | 运行 Daily repo records updater，核对 2026-06-20 提交与当前工作区；未发现昨日提交，`.gitignore` 与已跟踪 `.DS_Store` 清理仍在进行中 | ✅ |
| 2026-06-20 | Codex | 运行 Daily repo records updater，核对 2026-06-19 提交与当前工作区；未发现昨日提交，`.gitignore` 与已跟踪 `.DS_Store` 清理仍在进行中 | ✅ |
| 2026-06-19 | Codex | 运行 Daily repo records updater，核对 2026-06-18 提交与当前工作区；未发现昨日提交，补记 `.gitignore` 与已跟踪 `.DS_Store` 清理仍在进行中 | ✅ |
| 2026-06-18 | Codex | 运行 Daily repo records updater，核对 2026-06-17 提交与当前工作区；未发现新的提交或除 `records.md` 外的未提交业务变更 | ✅ |
| 2026-06-17 | Codex | 运行 Daily repo records updater，核对 2026-06-16 提交与当前工作区；未发现新的提交或除 `records.md` 外的未提交业务变更 | ✅ |
| 2026-06-16 | Codex | 运行 Daily repo records updater，核对 2026-06-15 提交与当前工作区；未发现新的提交或除 `records.md` 外的未提交业务变更 | ✅ |
| 2026-06-14 | Codex | 运行 Daily repo records updater，核对 2026-06-13 提交与当前工作区，补记公开页 SEO metadata、`robots.txt` / `sitemap.xml` 与 `hreflang` metadata 完成项；未发现除 `records.md` 外的未提交业务变更 | ✅ |
| 2026-06-13 | Codex | 运行 Daily repo records updater，核对 2026-06-12 提交与当前工作区，补记 shared analytics tracking 完成项，确认无新的未提交业务变更 | ✅ |
| 2026-06-12 | Codex | 运行 Daily repo records updater，核对 2026-06-11 提交与当前工作区，仅发现 `records.md` 日更维护，无新的业务变更 | ✅ |
| 2026-06-09 | Codex | 创建并填充此文件 | ✅ |
| 2026-06-09 | Codex | 推送规则初始化提交 | ✅ |
| 2026-06-09 | Codex | 推送中文标识页面修正 | ✅ |
| 2026-06-09 | Codex | 推送旅行保险协调规则 | ✅ |
| 2026-06-09 | Codex | 记录本次 records.md 维护规则更新 | ✅ |
| 2026-06-09 | Codex | 重命名记录文件并同步更新规则引用 | ✅ |
| 2026-06-09 | Codex | 运行日更记录检查；核对 2026-06-08 提交与工作区，`f004872` 仅涉及 `.DS_Store`，未发现需写入已完成/进行中的有效变更 | ✅ |
| 2026-06-10 | Codex | 运行日更记录检查；核对 2026-06-09 提交与当前工作区，确认昨日规则初始化与命名调整已记录，未发现除 `records.md` 外的未完成工作 | ✅ |
| 2026-06-11 | Codex | 运行 Daily repo records updater，核对 2026-06-10 提交与当前工作区，未发现相关变更 | ✅ |
| 2026-08-21 | Codex | FISH-0821-05 后台客人字段、ORDER_CREATED 作废、状态分组、Resend 通知幂等施工；RESEND_API_KEY 仅待 Wan 通过 secret 注入，未发送邮件/未触发真实支付 | ⏳ |
| 2026-08-21 | Codex | FISH-0821-HOTFIX-01 PayPal 卡入口补充 guest card funding、翻译保护与 8 秒兜底提示；待生产发布 | ⏳ |
| 2026-08-21 | Codex | FISH-0821-08 trip report 渔获清单更新为 25 fish，并同步 title/description/OG/Article headline；待发布 | ⏳ |
| 2026-08-21 | Codex | FISH-0821-HOTFIX-03 追加⑦：Square 客人页兜底延长至 25 秒，加入加载进度文案；初始化成功清除兜底状态并启用按钮 | ⏳ |
| 2026-08-21 | Codex | FISH-0821-HOTFIX-03 追加⑧：Square 超时与初始化异常按阶段写入 __client-error，debug=1 显示同一 JSON；客人页配置补 shortCode | ⏳ |
| 2026-08-21 | Codex | FISH-0821-HOTFIX-02：新增 Square Web Payments delayed authorization、短链、provider/square_payment_id、后台全额 Complete/Cancel、Sandbox 配置与回归测试；未注入 secret、未部署、未发起真实支付 | ⏳ |
| 2026-08-21 | Codex | FISH-0821-HOTFIX-02 HOTFIX：补 Square/PayPal iframe CSP 主机白名单与客户页 provider 隔离；Sandbox Worker 版本 `addfcf26-716a-40f2-b851-a932e2d3d07e`，待 Wan 复测短链 | ⏳ |
| 2026-08-21 | Codex | FISH-0821-HOTFIX-02 Console 修复：内联初始化脚本改为每响应 nonce，CSP 不含 `unsafe-inline`；Sandbox Worker 版本 `4ef6c534-8da6-480d-bcdc-4d8c88518b14` | ⏳ |
| 2026-08-21 | Codex | FISH-0821-HOTFIX-02 第三次 Console 修复：客户页脚本外置为 `worker/src/authorize-page.js`，加入 HTML 脚本语法门禁与 CI `node --check`；Sandbox Worker 版本 `0e29936c-a381-476e-aa8b-2e4a31a79414` | ⏳ |
| 2026-08-21 | Codex | FISH-0821-HOTFIX-02 CSP 定案：客人页改 HTTP `Content-Security-Policy-Report-Only`，`/__csp-report` 写 Worker 日志；Playwright Chromium 安装因 npm registry DNS 失败未完成 | ⏳ |
| 2026-08-21 | Codex | FISH-0821-HOTFIX-02：补齐无订单 `/payment/authorize` 也返回 Report-Only CSP；Sandbox Worker 版本 `a437c315-5915-43fd-b662-bd877574cc71` | ⏳ |
| 2026-08-21 | Codex | FISH-0821-HOTFIX-02：Square delayed capture 改 P7D/CANCEL；后台日期超过今天+7天提示「请在出发前 7 天内发链接」；待 Sandbox 第二笔 Capture | ⏳ |
| 2026-08-21 | Codex | FISH-0821-HOTFIX-02 生产：PR #51 squash merge `b8c03d0`；生产 D1 0004 前备份 `/private/tmp/fish-0821-hotfix02-prod-d1-before-0004.sql` SHA256 `b242f429c88ce6f497f881e289fb65e460f4ec97b545556ce62d1a8b5bf4aa68`；tag `fishing-paypal-auth-v2026.08.21-fish-0821-hotfix-02`；Actions deploy version `b1e66ba7-e75e-48cf-90d0-03486db5f5ed` | ⏳ |
| 2026-08-21 | Codex | FISH-0821-HOTFIX-03：补生产 `fishing.nice.okinawa/p/*` 与 `activity.nice.okinawa/p/*` Workers Routes，并加入双域路由测试断言 | ⏳ |
| 2026-08-21 | Codex | FISH-0821-HOTFIX-03 追加：移除客人页残留 enforcing CSP meta/头，保留单一 Report-Only 并加入 Square CloudFront 字体域；tag `fishing-paypal-auth-v2026.08.21-fish-0821-hotfix-03b`；Worker `b46094e1-ab1a-4384-849e-d1bd5f71535a` | ⏳ |
| 2026-08-21 | Codex | FISH-0821-HOTFIX-03 追加④：集中公开路径表，补 activity/fishing 的 `/assets/*`、`/__csp-report`、`/__client-error`、`/__diag` Workers Routes；加入双域 × 路径断言与无 secret 诊断接口 | ⏳ |
| 2026-08-21 | Codex | FISH-0821-HOTFIX-04：真实 Chromium 打开 `https://activity.nice.okinawa/p/E80E6F?debug=1` 已看到 Square 生产卡号框；补 `/__client-error` stage 上报与 debug 明文输出，未触发付款/未读 secret/未本地生产部署 | ✅ 测试通过，待 PR/Wan-Verified 发布 |
| 2026-08-21 | Codex | FISH-0821-HOTFIX-04 追加：确认 Square 前端提交 URL 为 `/api/square/create-payment`，生产路由漏 `/api/square/*`；已补两域路由与提交失败专用错误文案/`authorize-submit` 上报 | ✅ 本地测试通过，待 PR/Wan-Verified 发布 |
| 2026-08-21 | Codex | FISH-0821-12：授权成功后以 waitUntil 异步发送客人确认邮件，失败写 audit/日志并通知 info@；CLAUDE.md 同步 wan-rules v1.15；未发送真实邮件、未部署生产 | ⏳ |
| 2026-08-22 | Codex | FISH-0822-02：客户端错误事件写入 `client_error_events`，按 30 天清理；后台按订单加载客户端事件；本地 27 项测试与脚本语法检查通过，待 PR/生产发布 | ⏳ |

## M1017-01 操作日志

- 新增 `chatanboat/index.html` 和 `chatanboat/assets/`，照片沿用已审核 WebP、无 EXIF；不公开船名、船长姓名或详细集合地址。
- 对三项零影响：diff 不含学习系统、支付/预授权页面、Worker、路由、配置或部署工作流。
- 回滚：revert 本次内容提交，仅删除新增静态目录并还原记录。生产基线 `f8554967ecf17dad00cafb3462aef9cafb9ea89a`。

## M1017-02 C包装：船页紧凑排版

- 按 Wan 明确要求收紧 `/chatanboat/` 各区块纵向留白、标题与正文间距；主图去拱门改为直角正方形，其余照片尺寸、栅格列宽、图片文件和正文不改。
- 仅修改 chatanboat/index.html 与任务记录；对学习、支付、预授权三项零影响（无相关文件 diff）。
- 自测：正文/脚本不变、8 张图片哈希不变、非主图尺寸规则不变；MERGE_GATE 由 PR 核验。
- 回滚：revert 本次 PR；基线 3bba7a0420e04d912592e9caf330a5774131eb53。

- M1025-01 上线阻塞更正：Wan再次明确要求上线，授权保持有效。已核对现有GitHub Actions：只在 `fishing-paypal-auth-v*` 标签push时部署，必须带 `Wan-Verified: yes` 注释并指向main；没有workflow_dispatch生产入口。当前连接支持PR修改与合并，但未暴露创建带注释tag或推送tag能力；CLI无已建立的GitHub写入认证，网页端已观察为未登录。CF网页登录不是该部署链的必要步骤，前述反复CF登录路径不应继续。支付页公网浏览器/路由业务400验收仍缺（此前403后已停止，不重复请求）。PR保持未合并/未部署；需要有Git写入及预览验收能力的发布环境完成既有流程。发布恢复锚及46项模拟/独立代码检查记录保留；不得把缺少工具能力表述为用户未授权上线。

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
HB-523（2026-12-02）：只改 index.html 的 captain 对象中五个非英文人数片段；批准依据交接箱 HB-523 J。回退锚7a262066e514a2ef6b12abe69018ae84bcdcfdbd。发布及线上回执见 /Users/jiajia/repos/HB-504/REPORT.md。

HB-540 (2026-12-03): Correct English package prepayment copy to existing booking-guide card authorization explanation; specify full amount in English guide/home and Simplified/Traditional home FAQ/schema. Prices, cancellation copy, payment page/Worker/settings unchanged. Missing Japanese/Korean/Thai full-amount source awaits approved translation. Rollback base9e202bb.

## HB-549 — 2026-12-03
- 已完成：日韩泰付款 FAQ 正文和结构化数据六处仅指定第一句换为 E 审定译文，原线上句子均匹配。
- 技术备忘：Worker、预授权页、其他语言、价格/取消规则均不改；不试单、不发信。上线验收用公开 GET 与基线逐字核对。
- 操作日志：独立 codex/hb-549-full-authorization 候选，回退锚0dda9d4c1e5b53aaffdfc63238408564f39eca90。

## Muse-1203-39 — 2026-12-03
Adds approved English Day 2 (draft 52) and Day 3 (draft 54) as two guide articles, with home links and sitemap entries. Article prose is the exact handoff N copy; GT 4 / other trips 6–10 maintained, no captain/boat names. Payment, authorization, Worker, configuration and existing articles are unchanged. Release receipt is recorded in the handoff; rollback base 8eeee97.

## Muse-1203-40 — 2026-12-03
Adds approved Traditional Chinese charter comparison (draft 34), home link and sitemap. Per handoff, changes only capacity wording from 最多 12 人 to 一般為 6–10 人（GT 行程為 4 人）; all other prose preserved. Payment/authorization/Worker/settings unchanged. Rollback base 0ac160ad.


BR-2026-080 · 2026-12-14：已审定二世古安全新闻及既有入口候选；保留历史公告日期，临发核第3号仍场外关闭。仅内容，无程序/支付/预授权变更，待公网核验。


BR-2026-081 · 2026-12-14：已审定札幌共乘/滑雪巴士新闻及既有卡片候选；官方与运营页面日期、单程巴士票价已复核。仅内容，无程序/支付/预授权变更，待公网核验。

Muse-1216-06｜2026-12-16：公开预约/导航修复候选；仅展示与链接，不改价格、支付、会员、订单或新闻。待独立复核及发布。

- 2026-12-22 Muse-1216-06：对齐PR109已发主线3b82761，套餐页逐字节保留；PR106原链接修复范围不变，待预览及正式核验。

- 2026-12-22 Muse-1207-04：繁體包船專頁＋英文對比文兩頁、首頁入口與 sitemap；泡瀨 GT 包船價 80,000→92,000（Wan 2026-12-22 定）。待 12-23 發布。

- 2026-12-22 Muse-1207-04：船長英語統一為「基本」（Wan 2026-12-22 定），改 chatanboat、英文兩篇、繁體半日全日一篇。

- 2026-12-22 Muse-1207-04：去掉「溝通由我們負責」類說法（Wan 2026-12-22：上船後客人基本不再聯絡我們），首頁 13 語、兩個繁體頁；改為事前與船長協調。

- 2026-12-22 Muse-1207-04：費用包含內容只寫出發前的 WhatsApp 協調；免責說明去掉「和翻譯」（Wan 2026-12-22「都改」）；當天找不到船可 WhatsApp 我們的說明保留。

- 2026-12-27 HB-1052：英文問答頁 8 頁上線（/en/faq/），口徑依 Wan 2026-12-27 定稿單；價格只寫半日 80,000 含裝備、全日 130,000＋裝備每人 10,000、夜釣 70,000 起。

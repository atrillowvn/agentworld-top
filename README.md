# Affiliate Site — GitHub as source of truth

BOSS decision 2026-12-27: GitHub repo is the source, Muse Space is preview only.

## Flow
Articles in repo -> Muse edits repo files directly -> git push to main -> Cloudflare Pages auto-deploys -> site updates

## Structure (planned)
- index.html — homepage, product comparison, latest articles
- articles/YYYY-MM-DD-slug.html — one SEO article per file
- assets/ — images
- README.md — this file

## Automation (to be enabled after manual run-through)
- Cron: daily / weekly, Muse agent writes 1 article, updates index.html, git add/commit/push
- Cloudflare Pages: connected to GitHub main branch, build command exit 0 for plain static, auto-deploy on push
- Limits: Cloudflare free 500 builds/month, so daily 1 article = ~30 builds/month, safe
- Compliance: every article/post includes affiliate disclosure, #ad at top of social captions

## What BOSS still needs to provide
- GitHub repo name + Personal Access Token (repo scope), stored in Secure Vault, never in chat
- Cloudflare account connected to that GitHub repo
- Affiliate links (Amazon / ClickBank / SaaS) to replace placeholder links
- Domain (optional, otherwise *.pages.dev)

## Status 2026-12-27（下午更新）

- Muse Space 样品站 `affiliate-sample-site` 已按 L0-L5 梯子重做：主题「AI 怎么用，从不会到会搭 BOT 的爬梯子」，首页 30 秒自测（4 题），6 级每级 11 篇，共 66 篇，L4 交易 BOT 只做提醒、不自动下单、不承诺收益
- 链接跳转已修：默认 hash 锚点在 Muse 内嵌页面被拦截，改为 JS 点击委托直接渲染；下午复查已实测 L0/L4/L5 导航、L0 文章第 1 篇与“下一篇”、About 均可点，0 控制台错误；自测全程、上一篇、L1-L3、Contact/披露、桌面端尚未逐项截图证实（与已证实路径共用同一路由代码）
- Step 1 客户痛点已定 v3：主线是“AI 怎么用”，8 个“不会用”痛点；Step 2 框架见 `SITE-PLAN-TIERED.md`；Step 3 联盟任务草稿在查（每个级别 1-2 个主推产品 + 备选），文件 `STEP-3-AFFILIATE-DRAFT.md` 待补
- BOSS 反馈 2026-12-27 09:17：当前站是给 BOSS 看的初步模型，不是给目标客户看的，架构和内容还不符合目标客户实际需求，需要进一步优化打磨；09:33 纠正：最大痛点是 AI 本身怎么用，不是业务工具；09:44 要求 L0-L5 梯次规划，架构先搭好再引联盟
- 完整当日总结：`SUMMARY-2026-12-27.md`（第 10 节为下午更新）
- 明天 BOSS 来看时要交的东西：`TOMORROW-2026-12-28.md`
- Local repo folder prepared, no git remote yet, no push yet
- Manual run-through first, then enable cron automation

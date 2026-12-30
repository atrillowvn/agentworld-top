# agentworld.top — Site v2 (EN primary, ZH under /cn/)

Built 2026-12-28 from v1 (66 Chinese articles, L0–L5). English is the default at root; Chinese mirrors under cn/.

- Home: index.html (EN), cn/index.html (ZH) — 8 pain-point cards first, then L0–L5 ladder + 30-second self-test.
- Levels: l0/ … l5/ and cn/l0/ … cn/l5/ (uniform template). Dual names: L0 Kindergarten / 幼儿园, L1 Elementary School / 小学, L2 Middle School / 初中, L3 High School / 高中, L4 University / 大学, L5 Society / Future Research / 社会 / 未来研究.
- Articles: lX/<slug>/ and cn/lX/<slug>/, 66 per language.
- v24.2 (2026-12-30): gold-standard STEPS on every article — L0 comic 8 steps, L1 6 steps, L2 6-7 steps, L3 7 steps (plus the (3,2) sample, 8 steps), L4 7 steps, L5 6 steps — each with interface shots, documented errors, kit + draft note.
- L0 story: l0/story-1/ and cn/l0/story-1/ (fairy tale + 5 comic panels, try-it box, parent note). L1 game: l1/game-word/ and cn/l1/game-word/ (playable word game + reproducible build guide).
- UI: reading progress bar on every page, estimated reading time + level progress (X of N, per level) on every article, prominent next-article box at the end of every article.
- SEO: sitemap.xml (EN), sitemap-cn.xml (ZH), robots.txt, llms.txt, llms-cn.txt, hreflang en <-> zh-CN + x-default=en on every page.
- L4 trading BOT: alerts only, no automatic orders, no promised returns, risk warning on L4 pages.
- No fabricated prices/ratings. Tool slots marked affiliate link not yet connected.
- Static HTML only, no build step, no external JS/CSS.

Verify locally: open out/index.html and out/cn/index.html in a browser (or serve the out/ folder with any static server).

# xcmg-part-detail-page-skill

Bilingual AI skill for generating standalone XCMG (徐工) spare parts product detail webpages with SEO/GEO metadata, structured technical tables, and Schema.org JSON-LD (`Product` & `FAQPage`).

面向徐工（XCMG）工程机械配件的中英双语独立产品详情页生成技能，内置技术参数规范、选型核对清单、GEO 问答结构以及 `Product` / `FAQPage` JSON-LD 结构化数据。

---

## Key Features / 核心能力

- **Bilingual Catalog Output / 中英双语输出**: Generates aligned Chinese and English overviews, titles, meta descriptions, and specification labels.
- **Structured Specs & Fitment Notes / 参数表与选型校验**: Covers part ID, brand defaults (`XCMG Technology`), category (`配套件`), net weight, dimensions/ratings, compatible models, and replacement checks.
- **SEO & GEO Ready / 搜索与 AI 引用优化**: Produces 3-5 answer-first Q&A pairs and matching `Product` + `FAQPage` JSON-LD blocks.
- **Standalone HTML Delivery / 独立网页交付**: Outputs self-contained semantic HTML5 + responsive CSS with optional language toggles or spec filters.

---

## Repository Structure / 推荐目录结构

```text
xcmg-part-detail-page-skill/
├── SKILL.md          # Core skill instructions & YAML frontmatter
└── README.md         # Bilingual repository documentation
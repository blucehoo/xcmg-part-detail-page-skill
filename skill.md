---
name: xcmg-part-detail-page
description: Generate a complete, bilingual industrial product detail webpage for XCMG parts or machinery components from a part number and part name. Use when the user provides an XCMG part number or part name and asks to create a standalone product webpage, catalog detail page, technical specs table, selection guide, GEO FAQ, or Product and FAQPage JSON-LD structured data.
---

# XCMG Part Detail Page

## Summary

Turn an XCMG part number, part name, and optional specifications into a standalone product detail webpage with bilingual catalog copy, technical specifications, selection verification notes, GEO FAQ items, and Product plus FAQPage JSON-LD structured data.

## When to Use

  -
 The user provides an XCMG part number (such as an 8-digit code) or a part name and asks to build a product detail webpage.
  -
 The user wants a standalone catalog page for a specific part number with specs, selection notes, FAQ, and SEO/GEO JSON-LD markup.
  -
 The user wants to generate a dedicated part page from minimal inputs (part number and part name) while keeping the workflow reusable across parts.

## Steps

1.  **Normalize part inputs**: Extract or infer the brand (`XCMG Technology` by default), part number, associated model code if known, material category (default `配套件`
), net weight if known, and Chinese/English part names from the user prompt. When details are missing, state clear assumptions and mark unverified values for verification before production release.
2.  **Draft bilingual technical copy and specs**
: Write concise Chinese and English product overviews, a structured specification table covering identity, weight, ratings or dimensions, compatible equipment, and a practical selection and replacement checklist (interfaces, rotation or polarity, mounting, and single/assembly configuration).
3.  **Add SEO keywords and GEO FAQ**
: Create Chinese and English page title/description guidance, core and long-tail keywords, and 3-5 factual question-and-answer pairs written with clear answers first so search and AI engines can cite them accurately.
4.  **Embed JSON-LD structured data**: Generate valid `Product` (`sku`, `mpn`, `brand`, `weight`, `additionalProperty`) and `FAQPage` (`mainEntity`
 matching the visible FAQ text) JSON-LD blocks, ensuring visible FAQ wording matches the structured data.
5.  **Build the standalone webpage**
: Produce a self-contained HTML webpage (with semantic HTML5 sections, responsive CSS, bilingual or language view controls, and interactive specification search or checklist helpers where helpful). If a web canvas or code tool is available, use it to render the standalone page cleanly.

## Gotchas

  -
 Never invent exact engineering tolerances, weights, or model compatibility as verified facts when not provided or confirmed; label estimated or template values clearly so technicians verify them against the real part.
  - Keep visible FAQ questions and answers aligned with the `FAQPage` JSON-LD `mainEntity`
 text.
  - Use standard hyphens `-`
 in prose and JSON-LD strings rather than typographic dashes when generating clean technical copy.
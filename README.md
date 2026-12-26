# Nils Abegg

<img align="right" src="./assets/nils-abegg.jpg" alt="Portrait of Nils Abegg" width="128" height="128">

I’m an independent senior software engineer and the founder of [EinfachAI](https://einfachai.com/en/). I build Shopware integrations and AI assistants for manufacturers who run their own online stores.

I’ve been building software for **15+ years**, with about a decade in e-commerce and a focus on Shopware since 2018. I work remotely in German and English, mostly with teams in Germany, Austria and Switzerland.

[Engineering profile](https://nilsabegg.com/en/profile/) · [Profil auf Deutsch](https://nilsabegg.com/profil/) · [Get in touch](https://nilsabegg.com/en/contact.html)

## When a product goes missing

The catalogue lists every size, but one is missing from the shop. Where did it get stuck?

I built a support assistant that traces failed imports from a product information management system (PIM) to Shopware. If a developer needs to step in, they get the conversation and the findings together.

The interesting part for me was deciding what the assistant should be allowed to change. Through a custom Model Context Protocol (MCP) server, it can queue a single product for another sync. The existing import job handles the actual write.

## Open source · YAPL

I started building AI agents with Microsoft AutoGen in 2023. I also built **[YAPL](https://github.com/yapl-language)** (Yet Another Prompt Language), which brings template inheritance to prompts. If you’ve used Twig, the idea will feel familiar.

Take a product advisor and a support assistant. Both can inherit the same rules for handling product data from a shared template. Each overrides only the instructions specific to its task.

The [TypeScript renderer](https://github.com/yapl-language/yapl.ts) runs in Node.js and browsers. The [VS Code extension](https://github.com/yapl-language/yapl-vscode) adds syntax highlighting and folding for [prompt templates](https://github.com/yapl-language/yapl-vscode/tree/main/samples).

## Selected work

- **Shopware and ERP.** I automated order transfers so staff could stop retyping orders. For a B2B shop, I synced customer groups from Microsoft Dynamics and built downloadable quotes for purchasing approvals.
- **Product data.** I built Symfony middleware to keep variants, attributes, media and documents in sync across multilingual Shopware 6 storefronts.
- **Internal search.** I combined Docling, Cognee and pgvector to let staff search manuals and operating procedures. Results respect departmental permissions.
- **Technical SEO.** I compared Search Console queries with inventory to find popular sizes and variants that were in stock but lacked a dedicated category page.
- **Digital Product Passports.** I built a proof of concept covering the data model, admin interface and public passport pages accessible via GS1 Digital Link.

<details>
<summary><strong>More projects and prototypes</strong></summary>

- Took a custom Shopware storefront from design prototype to production in two to three weeks. I also connected a CMS and Shopware so visitors only saw the cookie consent banner once.
- Built a product advisor using the Shopware Store API and workflows that prepare product data drafts for review in a PIM.
- Combined satellite imagery, vision models and a LangGraph agent to research potential B2B customers.
- Prototyped virtual try-on for Shopware. I shelved it because the images didn’t show the fit reliably.

</details>

<details>
<summary><strong>Career and education</strong></summary>

| Period | Work |
| --- | --- |
| 2019–present | **Independent senior engineer.** Shopware development, ERP and PIM integrations, full-stack applications and, since 2023, AI assistants and automation. |
| 2018–2019 | **Bobshop.** Joined as a full-stack developer and became Head of IT. Led a Shopware upgrade, connected the shop to Pimcore and the ERP, and rebuilt the IT infrastructure. |
| 2015–2018 | **Gameforge.** Worked on a global payments platform supporting over 80 payment methods, fraud prevention and automated testing with Jenkins. |
| 2014–2015 | **Netzschrittmacher.** Built a WordPress-based CMS and online appointment booking for medical practices. |
| 2011–2014 | **Feil, Feil & Feil.** Built web and mobile web applications, online stores and the infrastructure to run them. |

I studied marketing at Hochschule Pforzheim and earned a BSc in Business Informatics at Hochschule der Medien Stuttgart.

</details>

<details>
<summary><strong>Tools I use</strong></summary>

- **Commerce** — PHP, Symfony, Shopware 5 and 6, Twig, Vue, MySQL, Redis and OpenSearch.
- **Full-stack development** — TypeScript, Node.js, React, Next.js, Payload CMS, PostgreSQL, REST and GraphQL.
- **AI and automation** — Python, FastAPI, LangGraph, MCP, retrieval-augmented generation, OCR, Hermes Agent and n8n.
- **Delivery and operations** — Docker, GitHub Actions, PHPUnit, Vitest, Playwright, OpenTelemetry and Grafana.

</details>

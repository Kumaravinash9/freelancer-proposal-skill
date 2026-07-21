# Tech knowledge pack — sound like an expert in any domain

Use this when a job post is in a tech area you want the proposal to sound fluent in. For each domain: the **real pain** behind the request, the **vocabulary to mirror**, **concrete plan bullets** (proof you know the work), **smart questions** for the CTA, and **red flags** to price/scope around.

Rule: pull 2–3 items per section — never dump the whole list. Specificity wins; a wall of jargon reads as copy-paste.

---

## WordPress / Elementor / CMS

- **Real pain:** can't edit their own site; slow/outdated; dependent on a developer.
- **Vocabulary:** Elementor Pro, global header/footer, reusable templates, ACF, WooCommerce, page builder, theme, child theme, caching, CDN, Core Web Vitals, staging site, migration, WP admin access.
- **Plan bullets:** design-accurate rebuild; global templates so one edit updates everywhere; editable dynamic sections (portfolio/testimonials/blog); speed optimisation (image compression, caching, minimal plugins); working contact forms; security + backup plugins; clean transferable handover.
- **Questions:** Do you have hosting + an Elementor Pro licence? Is there a staging site I can work on? WooCommerce/e-commerce needed?
- **Red flags:** heavy custom animations, membership/e-commerce, "exact pixel match" of a custom-coded site (Elementor has limits — scope it).

## Frontend / React / Next.js

- **Real pain:** slow, clunky, or dated UI; poor mobile; hard to maintain.
- **Vocabulary:** React, Next.js, TypeScript, Tailwind, component library, SSR/SSG, API integration, state management, responsive, accessibility (a11y), Lighthouse score, Vercel.
- **Plan bullets:** reusable component architecture; wire to your existing API; responsive + accessible UI; performance budget (Lighthouse 90+); clean handoff with docs.
- **Questions:** Is the API documented? Design in Figma or build from scratch? Any existing codebase/design system?
- **Red flags:** "make it exactly like [complex SaaS]" on a small budget; undefined API.

## Backend / API / Full-stack

- **Real pain:** need a system built, data flows, integrations, things that scale.
- **Vocabulary:** REST/GraphQL API, Node/Express, Python/Django/FastAPI, PostgreSQL/MongoDB, auth (JWT/OAuth), webhooks, Docker, CI/CD, rate limiting, caching (Redis).
- **Plan bullets:** clean API design + docs; database schema; auth & security; third-party integrations; tests; deployment.
- **Questions:** Expected traffic/scale? Existing DB or greenfield? Which integrations (Stripe, Twilio, etc.)?
- **Red flags:** vague scope, "and also an app" tacked on, unrealistic real-time/scale asks.

## Automation / Scraping / Bots

- **Real pain:** repetitive manual work eating hours; data trapped on websites.
- **Vocabulary:** Python, Selenium/Playwright, BeautifulSoup, cron/scheduler, API, rate limiting, proxies, CSV/Google Sheets export, headless, Zapier/Make, n8n.
- **Plan bullets:** scraper/automation that runs on a schedule, hands-off; clean export (Sheets/CSV/DB); error handling + alerts; respects rate limits.
- **Questions:** Which sites/how many items? How often should it run? Where should output go?
- **Red flags:** sites with heavy anti-bot/login walls, legal-gray scraping — flag it.

## AI / LLM / Chatbots

- **Real pain:** want to automate answers/support, or add AI to a product, but don't know how.
- **Vocabulary:** LLM, RAG, vector database (Pinecone/pgvector), embeddings, fine-tuning, prompt engineering, function/tool calling, agents, Claude/Anthropic API, context window, guardrails, hallucination control.
- **Plan bullets:** RAG pipeline over your docs/data; grounded answers with citations to reduce hallucination; tool/function calling for actions; eval + guardrails; API/chat widget integration.
- **Questions:** What knowledge source (docs, DB, site)? Chat widget or backend API? Expected volume?
- **Red flags:** "AI that does everything," no data source, expecting zero hallucination.
- **Note:** default to the latest, most capable **Claude models** (Anthropic API) unless the client names another provider.

## Mobile (iOS / Android / cross-platform)

- **Real pain:** need an app; want one codebase for both platforms; existing app is broken/dated.
- **Vocabulary:** React Native, Flutter, Swift, Kotlin, App Store / Play Store submission, push notifications, offline support, in-app purchases, API integration.
- **Plan bullets:** cross-platform build (one codebase, both stores); core screens + API wiring; push notifications; store submission support.
- **Questions:** iOS, Android, or both? Do you have developer accounts? Design ready or from scratch?
- **Red flags:** store-submission expectations, undefined backend, "like Uber/Instagram" on a small budget.

## UI/UX & Graphic Design

- **Real pain:** brand/site doesn't convert or stand out; looks unprofessional.
- **Vocabulary:** Figma, wireframes, prototype, design system, brand kit, style guide, responsive layouts, user flow, accessibility, high-fidelity mockups.
- **Plan bullets:** research → wireframes → hi-fi design; design system for consistency; clickable prototype; dev-ready handoff (Figma + assets); revisions until right.
- **Questions:** What feeling should it convey? Any brand assets/references? How many screens/pages?
- **Red flags:** "unlimited revisions," no brand direction, vague "make it modern."

## Data / Analytics

- **Real pain:** messy data; no visibility; decisions made on guesswork.
- **Vocabulary:** ETL, data cleaning, Python/pandas, SQL, Power BI/Tableau/Looker, dashboard, KPIs, data pipeline, forecasting.
- **Plan bullets:** clean & structure the data; interactive dashboard of key metrics; insight write-up with recommendations; automated refresh.
- **Questions:** Data size/format/timeframe? Which metrics matter most? One-off or recurring?
- **Red flags:** "find insights" with no goal, dirty data underestimated, unrealistic ML on tiny datasets.

## Writing / SEO Content

- **Real pain:** content doesn't rank or convert; no time to write.
- **Vocabulary:** SEO, keyword research, search intent, on-page optimisation, meta/headings, CTA, tone of voice, funnel, E-E-A-T.
- **Plan bullets:** keyword + intent research; structured, on-brand articles with CTAs; sample piece first to confirm direction; optimised meta/headings.
- **Questions:** Who's the ideal reader? Target keywords or should I research? Word count/quantity?
- **Red flags:** "just spin articles," no product understanding, keyword stuffing requests.

---

## Cross-domain proof lines (adapt with a real metric)

- "Rebuilt a similar site and cut load time from ~6s to under 2s."
- "Automated a daily reporting job that saved a client ~10 hrs/week."
- "Built a RAG chatbot that deflected ~40% of support tickets."
- "Delivered a dashboard that surfaced a 20% revenue leak."

Only use a number if it's real. A believable specific beats an inflated superlative every time.

![João Gabriel Furlan — Full-Stack Engineer · Payments, data and developer tools](assets/furlan.svg)

[Work](#work) · [Open source](#open-source) · [Personal projects](#personal-projects) · [LinkedIn](https://www.linkedin.com/in/jgfurlan) · [Email](mailto:joaogfurlan@hotmail.co.uk)

I started writing software in a diagnostics lab. A missing report could look like a month with no activity. Today I work on payments, where a timeout can look like a failed transfer. **In both cases, the difference changes what someone does next.**

**Full-Stack Software Engineer** · TypeScript, Node.js, PostgreSQL and React

**Fluent English (C1/C2)** · Remote from Brazil (UTC−3) · 9 am–6 pm São Paulo, overlapping US Eastern business hours.

![2 Warp PRs merged · 4 locales shipped · 11 years in lab operations](assets/work.svg)

## Work

### TCR Finance · Cross-border payments

**Full-Stack Software Engineer · Nov 2026 – present**

I build backend services for international payments and liquidity operations with TypeScript, Node.js and PostgreSQL. The platform supports Pix and SWIFT for payments, and USDT and USDC for stablecoin liquidity.

### Hubib SuperApp · Marketplace and banking

**Full-Stack Software Engineer · Aug – Nov 2026 · Contract**

**What if the provider times out after sending the money?** For marketplace shipping payouts, I reserved the payment before calling the provider. A timeout left the order pending for reconciliation. Only a confirmed refusal released it for another attempt.

![Pix shipping: reserve per order, send once, reconcile a timeout and release only on confirmed refusal](assets/payout.svg)

For checkout debits, I paired a PostgreSQL advisory lock per order with partial unique indexes. I tested retries and expired locks locally and in staging, before launch.

**From API to admin screen**

- **Translation and publishing.** I built the first pop-up translator with the Claude SDK and Zod. The tool returned suggestions for human review across four locales. Edits paused live content. The team later moved translation to an internal worker.
- **Regulatory reporting.** I built the report engine, month-end balance snapshot and admin screen for Brazilian crypto-asset declarations. A missing exchange rate blocked export instead of turning into a made-up price.
- **Operations.** I added card metrics and an upgrade funnel to the back office. For a leadership report sent six times a day, I built the cash and coverage section so missing inputs stayed visible instead of becoming zeros.

### Laboratório Furlan · Data and automation

**11 years in operations · Data work since 2019**

I turned ERP exports into a versioned DuckDB warehouse. Each report has a record of its source files, and the dashboard reads only approved versions. Teams can review monthly changes by volume, exam mix and price, even offline.

![Lab reporting pipeline: ERP extracts, DuckDB, quality checks, offline dashboard and PDF](assets/lab.svg)

## Open source

**Warp · Rust · Two merged pull requests**

- [Recognize Antigravity CLI sessions](https://github.com/warpdotdev/warp/pull/12380) — I added agent detection, command classification and branding for agy.
- [Handle session events and multiline prompts](https://github.com/warpdotdev/warp/pull/16373) — I mapped task and input events, then delayed Enter so the terminal could receive the full prompt first.

**Other patches I submitted**

- [Infisical · Webhook paths](https://github.com/Infisical/infisical/pull/8540) — Clarified the difference between matching the root and matching subfolders, with tests for both.
- [Firstmate · Agent names](https://github.com/kunchenguid/firstmate/pull/8980) — Reproduced blank sidebar rows and proposed a fix that shows agent names even without task metadata.

## Personal projects

- **[gemini-axi](https://github.com/jgfurlan/gemini-axi) · Rust** — A CLI for Gemini chat, Deep Research and custom Gems. It uses a signed-in Chrome session and separates machine-readable output from progress messages.
- **[TerraPulse](https://github.com/jgfurlan/terrapulse) · TypeScript and Python** — A geospatial prototype with an interactive Next.js map, sample markers and a [FastAPI alerts endpoint](https://github.com/jgfurlan/terrapulse/blob/main/backend/main.py) backed by PostGIS.
- **[JOVI Flow](https://github.com/jgfurlan/JOVI-Flow-FIAP-2026/blob/8f4ef3d90498f763fc6eb16933f098f369fada98/src/poc/js/app.js) · JavaScript** — A FIAP camera prototype with live and demo modes. The gallery stores photos locally in IndexedDB.

**How I work** · I use Claude Code and Codex for implementation. I write the acceptance criteria, reproduce failures, review the diff and verify the result.

[Connect on LinkedIn](https://www.linkedin.com/in/jgfurlan) · [Send me an email](mailto:joaogfurlan@hotmail.co.uk)

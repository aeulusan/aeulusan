# Ali Ulusan — AI Product & Solutions

I work the whole arc from product to production: Senior AI Product Manager at
JPMorgan Chase on agentic AI for the self-directed investing platform — AI agent
design, LLM evaluation, and AI governance in one of the most regulated
environments there is. Before that: seven years at PwC as a technical lead for
banks and broker-dealers, and before that, solutions engineering at ConsenSys.

This GitHub is the solutions half of that brand: production systems I design,
build, and operate end to end myself.

## Featured work

**[clinic-commercial-ops](https://github.com/aeulusan/clinic-commercial-ops)** —
A scheduled cloud AI agent that compiles a nightly executive brief on a medical
clinic's commercial operations: sales activity per rep, lead flow with Meta/Google
ad attribution, response-SLA compliance, deal movement, and online-reputation
monitoring — emailed every evening through an authenticated relay, with no laptop
in the loop. Running nightly in production. Includes a real
[incident postmortem](https://github.com/aeulusan/clinic-commercial-ops/blob/main/docs/POSTMORTEM.md)
(OAuth token lifecycle, diagnosed across three log layers) and a pytest eval suite.
*Commercial side only — no medical data or systems.*

**[hairpath](https://github.com/aeulusan/hairpath)** — AI-assisted hair-loss
assessment and neutral clinic research. TypeScript/Next.js/Postgres.

**Also in production (private repos)** — the clinic's full commercial web stack,
built and operated end to end: a multilingual (TR/EN/DE/IT) Next.js site with
Sanity as the CMS, HubSpot-integrated forms, and a WhatsApp-first lead pipeline
that captures the Google Ads click (gclid) and Meta click-to-WhatsApp referral at
the landing page, carries it through the chat conversation, and writes source
attribution onto the CRM contact automatically — so every WhatsApp lead arrives
in HubSpot already knowing which ad paid for it.

## Focus areas

- **AI agents in production** — scheduled cloud agents, MCP connectors,
  prompt-as-system design, guardrails, degraded-mode fallbacks
- **LLM evaluation & governance** — what I do at day-job scale; here it shows up
  as eval suites and postmortems on my own systems
- **Integration plumbing** — CRM (HubSpot) data models and APIs, OAuth lifecycles,
  webhook pipelines, ad attribution (gclid / Meta click-to-WhatsApp)
- **Fintech & wealth** — trading, investing, and genAI products from discovery to
  production at Chase; broker-dealer platform work at PwC

## Why a clinic?

My family runs a medical clinic, and I operate its commercial side remotely.
Everything here exists because something real needed measuring, automating, or
fixing — which keeps me honest about what production actually demands: credential
lifecycles, timezone math, fallback channels, and postmortems when they fail.

📍 New York · [LinkedIn](https://www.linkedin.com/in/aliulusan)

# Ali Emre Ulusan

I do solutions engineering: take a messy real-world operation, wire AI agents and
APIs into it, and keep the result running in production.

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

## What I work with

- **AI agents in production**: scheduled cloud agents, MCP connectors, prompt-as-system
  design, guardrails, degraded-mode fallbacks
- **Integration plumbing**: CRM (HubSpot) data models and APIs, OAuth lifecycles,
  webhook pipelines, ad-platform attribution (gclid / Meta click-to-WhatsApp)
- **Keeping it honest**: postmortems, evals, secrets placed by blast radius

## Background

Business side first, then the tooling to run it: I operate the commercial side of a
family medical clinic, and most of what's here exists because something real needed
measuring, automating, or fixing.

# How thesis-dashboard follows PDGI

Static dashboard for a place-based investment thesis — systems map, sectors, strategy, and Supabase-gated admin/partner views. Built on **People's Digital Goods & Infrastructure (PDGI)** principles — people before digital, rights-centric, commons-oriented, transparent ([pdgi.org](https://pdgi.org/)).

This is a public scorecard of how those principles are implemented here, with honest notes on where it falls short. It was generated from a repository audit (2026-07); update it as the code changes.

**License:** MIT (code) / CC BY-NC-SA 4.0 (content) · **Live:** not deployed

Status key: ✅ implemented · 🟡 partial · ⛳ gap · — not applicable.

## Scorecard

### People before digital — 🟡
The public dashboard is ungated with real attribution, but admin/partner data is account-walled.

### Transparency and accountability — ✅
MIT repo; real-time source attribution; a Resources page with ~25 cited references.

### Decentralisation and no lock-in — 🟡
Hard dependency on a hosted Supabase backend; no data-export / exit path.

### Free software and the digital commons — 🟡
MIT code but the content is CC BY-NC-SA — the non-commercial clause is not a full commons.

### Privacy — 🟡
No third-party analytics, but Supabase auth (email/password login) collects account data.

### Platform cooperativism — 🟡
Correction path added (CONTRIBUTING + issue template); admin/funder workflow stays closed.

### Humans in the loop (AI does not cut people out) — —
No open AI / API / MCP contract; Supabase is a private backend, not an open surface.

### A non-digital alternative — 🟡
Plain HTML dashboard, but no export / CSV / print path was found.

### Grassroots and reaching the divide-affected — ⛳
English-only; no i18n. Direction: vernacular UI + summaries.

### Algorithmic fairness — —
A visualisation dashboard; no algorithm ranks or decides about people.

**Overall:** 1✅ 7🟡 2⛳

## Fork this
Want to show your project follows PDGI? Copy this file, map each principle to the concrete thing you do, link the evidence, and mark the gaps honestly. The git history becomes the record of your work. Framework: [pdgi.org](https://pdgi.org/).

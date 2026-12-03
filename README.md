# DegenHedge

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

DegenHedge, a service of EPWH, LLC (a Rhode Island limited liability company), publishes graded Telegram alerts and original data studies for Kalshi prediction markets: the Bitcoin 15-minute up/down markets (series KXBTC15M) and in-game NFL, MLB and NBA markets. Every alert is logged before the outcome is known and graded at settlement, losses included, in a public results log and CSV. It also offers a free read-only public API (/api/btc-window, /api/record, /api/kalshi-fee, /results.csv, described by /openapi.json) and a remote MCP server at https://degenhedge.com/mcp. Each feed costs $4.99 a month after a card-required 5-day trial for eligible new customers; the public API, results CSV and MCP server need no key or account; for informational and entertainment use only, 18+.

**Areas:** Company · Prediction Markets · Kalshi · Bitcoin · Trading Signals · Telegram · Sports Betting · MCP · Market Data

## DegenHedge on APIs.io

Everything profiled for DegenHedge is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/degenhedge-com/](https://apis.io/providers/degenhedge-com/)** — or go straight to one of the APIs or properties below.

### APIs (3)

- [DegenHedge Fees API](https://apis.io/apis/degenhedge-com/degenhedge-com-fees-api/) — Kalshi taker-fee calculator with exact rounding (/api/kalshi-fee); free, read-only, no key.
- [DegenHedge market data API](https://apis.io/apis/degenhedge-com/degenhedge-com-market-data-api/) — The Kalshi KXBTC15M Bitcoin 15-minute window trading now (/api/btc-window); free, read-only, no key.
- [DegenHedge Record API](https://apis.io/apis/degenhedge-com/degenhedge-com-record-api/) — DegenHedge's graded alert record by entry price (/api/record) and the results CSV (/results.csv); free, read-only, no key.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [DegenHedge Kalshi BTC MCP Server](https://apis.io/servers/degenhedge-com/degenhedge-kalshi-btc-mcp-server/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [DegenHedge Agentic Access](https://apis.io/agentic-access/degenhedge-com/degenhedge-com-agentic-access/)

#### JSON Schema (3)

The data models the API reads and writes.

- [BtcWindow](https://apis.io/schemas/degenhedge-com/degenhedge-com-btc-window/)
- [FeeQuote](https://apis.io/schemas/degenhedge-com/degenhedge-com-fee-quote/)
- [Record](https://apis.io/schemas/degenhedge-com/degenhedge-com-record/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Degenhedge Com Context](https://apis.io/jsonld/degenhedge-com/degenhedge-com-context/)

#### Overlays (1)

OpenAPI overlays, including conversational phrasing for each operation.

- [DegenHedge Openapi Overlay](https://apis.io/overlays/degenhedge-com/degenhedge-com-openapi-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [DegenHedge API Rules](https://apis.io/rules/degenhedge-com/degenhedge-com-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [DegenHedge Authentication](https://apis.io/security/degenhedge-com/degenhedge-com-authentication/)
- [DegenHedge Domain Security](https://apis.io/security/degenhedge-com/degenhedge-com-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [DegenHedge Plans Pricing](https://apis.io/plans/degenhedge-com/degenhedge-com-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [DegenHedge Rate Limits](https://apis.io/rate-limits/degenhedge-com/degenhedge-com-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [DegenHedge Finops](https://apis.io/finops/degenhedge-com/degenhedge-com-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://degenhedge.com/)
- [Documentation](https://degenhedge.com/api/)
- [Getting started](https://degenhedge.com/getting-started/)
- [API reference](https://degenhedge.com/kalshi-btc-15-minute-api/)
- [Pricing](https://degenhedge.com/#pricing)
- [Sign up](https://degenhedge.com/start/?market=kalshi)
- [Blog](https://degenhedge.com/research/)
- [Terms of service](https://degenhedge.com/terms/)
- [Privacy policy](https://degenhedge.com/privacy/)

## API Evangelist rating

**Kin Score 53.4** — developing · rubric 0.30.0 · scored 2026-12-02

| Facet | Score |
|---|---|
| Discoverability | 75.0 |
| Contract quality | 64.1 |
| Contract governance | 22.0 |
| Operational transparency | 26.2 |
| Developer ergonomics | 49.4 |
| Access clarity | 68.1 |

**Agent readiness 38.1** — agent-ready

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | na |
| MCP Server | documented (partial credit) |
| Auth Clarity | bearer (partial credit) |
| Idempotency | na |
| Error Semantics | verified |
| OpenAPI Examples | partial |
| Rate Limit Signal | documented (partial credit) |
| Event Surface Described | — |
| Agent Skills | derived (partial credit) |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | na |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 23.1** — Securities & Market Data

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/degenhedge-com/](https://apis.io/providers/degenhedge-com/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for DegenHedge: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/degenhedge-com/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).

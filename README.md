# Université de Montréal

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

Université de Montréal (UdeM) is Québec's largest French-language public research university and, with its two affiliated schools, the second-largest research complex in Canada. Its programmable footprint is small, real, and almost entirely research-facing — and it is important to say plainly what UdeM does and does not operate, because this profile previously claimed 36 APIs it does not have.
UdeM genuinely operates two machine-readable surfaces. The first is the SADVR REST API (Service d'accès aux données de la Vitrine-Recherche), built in-house by the Centre d'expertise numérique pour la recherche and serving UdeM's faculties, departments, job titles, programmes, disciplines, research-expertise keywords and its own persistent identifiers (idsadvr) for 3,516 indexed researchers and 429 research units — read-only, keyless, French-first, documented on the institution's own wiki, and confirmed live on 2026-08-30. The second is UdeM's Shibboleth Identity Provider, which publishes SAML 2.0 entity metadata under the institution's own domain; it is institution-operated by definition and is the kind of surface this cohort systematically fails to catalogue.
Everything else in UdeM's footprint is a tenancy. PAPYRUS, the institutional repository, moved to Scholaris, the CRKN-hosted national DSpace service, so its OAI-PMH and DSpace REST contracts are DSpace's. UdeM's research data lives in a collection on Borealis, the shared Canadian Dataverse operated by Scholars Portal, so that contract is Dataverse's. Library discovery runs on OCLC WorldCat, and the LMS is Moodle. The data in all four is UdeM's; the engineering is not.
There is no central developer portal, no self-service credential, no OAuth authorization server and no published status page. api.umontreal.ca resolves and answers, but returns HTTP 400 with an empty body on every anonymous path and is documented nowhere — an internal gateway, not a public API.

**Areas:** University · Higher Education · Education · Canada · Québec · French Language · U15 · Public Research University · Research · Research Data · Research Expertise · Identity Federation

## Université de Montréal on APIs.io

Everything profiled for Université de Montréal is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/universite-de-montreal/](https://apis.io/providers/universite-de-montreal/)** — or go straight to one of the APIs or properties below.

### APIs (9)

- [UdeM Shibboleth Identity Provider (SAML metadata)](https://apis.io/apis/universite-de-montreal/shibboleth-idp/) — Université de Montréal's campus single sign-on, published as machine-readable SAML 2.0 entity metadata. The document declares an IDPSSODescriptor supporting…
- [PAPYRUS OAI-PMH Endpoint (institutional repository)](https://apis.io/apis/universite-de-montreal/papyrus-oai/) — OAI-PMH 2.0 harvesting interface for PAPYRUS, Université de Montréal's institutional repository of open-access theses, dissertations and scholarly output.…
- [PAPYRUS DSpace REST API (HAL)](https://apis.io/apis/universite-de-montreal/papyrus-dspace-rest/) — The DSpace 8 REST API behind PAPYRUS, answering anonymously at the HAL root and advertising the repository's entry points as application/hal+json. Reads are…
- [Borealis Dataverse — Université de Montréal collection](https://apis.io/apis/universite-de-montreal/borealis-dataverse/) — Université de Montréal's research-data collection inside Borealis, the Canadian national Dataverse. 452 UdeM datasets, each carrying a DataCite DOI under…
- [WorldCat Discovery — Université de Montréal](https://apis.io/apis/universite-de-montreal/worldcat-discovery/) — Library discovery for the Université de Montréal libraries, delivered on OCLC WorldCat Discovery. Recorded as the institution's library-catalogue surface…
- [Université de Montréal Identifiants API](https://apis.io/apis/universite-de-montreal/universite-de-montreal-identifiants-api/) — Persistent identifier (idsadvr) lookup for individuals and research units.
- [Université de Montréal Informations API](https://apis.io/apis/universite-de-montreal/universite-de-montreal-informations-api/) — Full record retrieval by persistent identifier.
- [Université de Montréal Recherche API](https://apis.io/apis/universite-de-montreal/universite-de-montreal-recherche-api/) — SOLR-backed search across the Vitrine-Recherche showcases.
- [Université de Montréal Ressources API](https://apis.io/apis/universite-de-montreal/universite-de-montreal-ressources-api/) — Controlled reference values used to filter the identifier services.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Université de Montréal Agentic Access](https://apis.io/agentic-access/universite-de-montreal/universite-de-montreal-agentic-access/)

#### JSON Schema (2)

The data models the API reads and writes.

- [SADVR Reference Resource Envelope](https://apis.io/schemas/universite-de-montreal/universite-de-montreal-sadvr-ressource/)
- [SADVR Research Unit (unité de recherche)](https://apis.io/schemas/universite-de-montreal/universite-de-montreal-sadvr-uniterech/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Universite De Montreal Context](https://apis.io/jsonld/universite-de-montreal/universite-de-montreal-context/)

#### Vocabulary (1)

The provider's domain terms, defined.

- [Université de Montréal Borealis Dataverse Vocabulary](https://apis.io/vocabularies/universite-de-montreal/universite-de-montreal-vocabulary/)

#### Examples (4)

Example requests and responses.

- [Université de Montréal Sadvr Ressource Domaineetude Example](https://apis.io/examples/universite-de-montreal/universite-de-montreal-sadvr-ressource-domaineetude-example/)
- [Université de Montréal Sadvr Ressource Faculte Example](https://apis.io/examples/universite-de-montreal/universite-de-montreal-sadvr-ressource-faculte-example/)
- [Université de Montréal Sadvr Ressource Langue Example](https://apis.io/examples/universite-de-montreal/universite-de-montreal-sadvr-ressource-langue-example/)
- [Université de Montréal Sadvr Ressource Typeuniterech Example](https://apis.io/examples/universite-de-montreal/universite-de-montreal-sadvr-ressource-typeuniterech-example/)

#### Governance rules (2)

Spectral rulesets for the provider's contracts.

- [Université de Montréal API Rules](https://apis.io/rules/universite-de-montreal/universite-de-montreal-rules/)
- [Université de Montréal — sadvr rules](https://apis.io/rules/universite-de-montreal/universite-de-montreal-sadvr-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Université de Montréal Authentication](https://apis.io/security/universite-de-montreal/universite-de-montreal-authentication/)
- [Université de Montréal Domain Security](https://apis.io/security/universite-de-montreal/universite-de-montreal-domain-security/)

#### OAuth scopes (1)

The permissions the API asks for.

- [Université de Montréal Scopes](https://apis.io/scopes/universite-de-montreal/universite-de-montreal-scopes/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Université de Montréal Plans Pricing](https://apis.io/plans/universite-de-montreal/universite-de-montreal-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Université de Montréal Rate Limits](https://apis.io/rate-limits/universite-de-montreal/universite-de-montreal-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Université de Montréal Finops](https://apis.io/finops/universite-de-montreal/universite-de-montreal-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.umontreal.ca/en/)
- [Documentation](https://wiki.umontreal.ca/spaces/DOC/pages/294781211/API+REST+%E2%80%93+Description+technique)
- [API reference](https://wiki.umontreal.ca/spaces/DOC/overview)
- [Blog](https://nouvelles.umontreal.ca/)
- [Terms of service](https://vie-privee.umontreal.ca/conditions-dutilisation/)
- [Privacy policy](https://vie-privee.umontreal.ca/confidentialite/)
- [GitHub](https://github.com/bibudem)

## API Evangelist rating

**Kin Score 30.6** — thin · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 57.1 |
| Contract quality | 28.1 |
| Contract governance | 21.2 |
| Operational transparency | 9.5 |
| Developer ergonomics | 31.0 |
| Access clarity | 31.9 |

**Agent readiness 30.8** — agent-ready

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | — |
| Reversibility Documented | na |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | na |
| Error Semantics | verified |
| OpenAPI Examples | verified |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | na |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | — |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 28.4** — Education & Research

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/universite-de-montreal/](https://apis.io/providers/universite-de-montreal/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Université de Montréal: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/universite-de-montreal/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).

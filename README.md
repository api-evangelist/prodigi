# Prodigi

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

Prodigi is a global print-on-demand and dropshipping platform that connects merchants to a worldwide network of print labs. The Prodigi Print API (v4.0) lets developers create and manage print orders, fetch real-time quotes, and query the product catalogue, with print and shipping fulfilled at wholesale prices direct from the manufacturer.

**Areas:** Print on Demand · Printing · Dropshipping · Fulfillment · E-Commerce

## Prodigi on APIs.io

Everything profiled for Prodigi is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/prodigi/](https://apis.io/providers/prodigi/)** — or go straight to one of the APIs or properties below.

### APIs (10)

- [Prodigi Orders API](https://apis.io/apis/prodigi/prodigi-orders-api/) — Create, retrieve, list, and act on print orders.
- [Prodigi Products API](https://apis.io/apis/prodigi/prodigi-products-api/) — Query the product catalogue by SKU.
- [Prodigi Quotes API](https://apis.io/apis/prodigi/prodigi-quotes-api/) — Request pricing and shipping breakdowns before ordering.
- [Prodigi Assets API](https://apis.io/apis/prodigi/prodigi-assets-api/) — Upload or import artwork, check print suitability, and generate transformations and mockups.
- [Prodigi Billing API](https://apis.io/apis/prodigi/prodigi-billing-api/) — List account invoices and download their documents. Read-only.
- [Prodigi Catalogue API](https://apis.io/apis/prodigi/prodigi-catalogue-api/) — Browse Prodigi's printable range, SKUs, sizes, print areas, and attributes. Read-only; use Quotes for costs.
- [Prodigi Configuration API](https://apis.io/apis/prodigi/prodigi-configuration-api/) — Manage your account profile, order pause window, email preferences, tax identifiers, and branding sets.
- [Prodigi Sales Channels API](https://apis.io/apis/prodigi/prodigi-sales-channels-api/) — Manage connected stores, synced products and orders, catalogue mappings, automatic fulfilment, and listings.
- [Prodigi Shipments API](https://apis.io/apis/prodigi/prodigi-shipments-api/) — Read shipment and tracking details. Find shipment IDs through `/orders/{orderId}/shipments`.
- [Prodigi Webhooks API](https://apis.io/apis/prodigi/prodigi-webhooks-api/) — Receive signed event updates at your HTTPS endpoint. Save the signing secret and test delivery with `:ping`. See `WebhookPayload` for signature…

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Prodigi Webhooks](https://apis.io/asyncapis/prodigi/prodigi-webhooks/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Prodigi Agentic Access](https://apis.io/agentic-access/prodigi/prodigi-agentic-access/)

#### JSON Schema (43)

The data models the API reads and writes.

- [ActionOutcomeResponse](https://apis.io/schemas/prodigi/prodigi-action-outcome-response/)
- [AssetCreateRequest](https://apis.io/schemas/prodigi/prodigi-asset-create-request/)
- [AssetCreateResponse](https://apis.io/schemas/prodigi/prodigi-asset-create-response/)
- [AssetListResponse](https://apis.io/schemas/prodigi/prodigi-asset-list-response/)
- [AssetTransformationCreateRequest](https://apis.io/schemas/prodigi/prodigi-asset-transformation-create-request/)
- [AssetTransformationListResponse](https://apis.io/schemas/prodigi/prodigi-asset-transformation-list-response/)
- [BrandingCreateRequest](https://apis.io/schemas/prodigi/prodigi-branding-create-request/)
- [BrandingListResponse](https://apis.io/schemas/prodigi/prodigi-branding-list-response/)
- [BrandingUpdateRequest](https://apis.io/schemas/prodigi/prodigi-branding-update-request/)
- [CatalogueAttributeListResponse](https://apis.io/schemas/prodigi/prodigi-catalogue-attribute-list-response/)
- [CatalogueCategoryListResponse](https://apis.io/schemas/prodigi/prodigi-catalogue-category-list-response/)
- [CatalogueProductListResponse](https://apis.io/schemas/prodigi/prodigi-catalogue-product-list-response/)
- [CatalogueSearchResponse](https://apis.io/schemas/prodigi/prodigi-catalogue-search-response/)
- [CatalogueVariantListResponse](https://apis.io/schemas/prodigi/prodigi-catalogue-variant-list-response/)
- [CatalogueVariantSpineResponse](https://apis.io/schemas/prodigi/prodigi-catalogue-variant-spine-response/)
- [CreateOrderRequest](https://apis.io/schemas/prodigi/prodigi-create-order-request/)
- [InvoiceDownloadLinksRequest](https://apis.io/schemas/prodigi/prodigi-invoice-download-links-request/)
- [InvoiceDownloadLinksResponse](https://apis.io/schemas/prodigi/prodigi-invoice-download-links-response/)
- [InvoiceListResponse](https://apis.io/schemas/prodigi/prodigi-invoice-list-response/)
- [ListingCreateRequest](https://apis.io/schemas/prodigi/prodigi-listing-create-request/)
- [ListingListResponse](https://apis.io/schemas/prodigi/prodigi-listing-list-response/)
- [ListingUpdateRequest](https://apis.io/schemas/prodigi/prodigi-listing-update-request/)
- [MerchantSettingsResponse](https://apis.io/schemas/prodigi/prodigi-merchant-settings-response/)
- [MerchantSettingsUpdateRequest](https://apis.io/schemas/prodigi/prodigi-merchant-settings-update-request/)
- [MockupListResponse](https://apis.io/schemas/prodigi/prodigi-mockup-list-response/)
- …and 18 more published on APIs.io

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Prodigi Context](https://apis.io/jsonld/prodigi/prodigi-context/)

#### Collections (4)

Postman and Open Collection request collections.

- [Prodigi Print API](https://apis.io/collections/prodigi/open-prodigi/)
- [Prodigi Print Orders API](https://apis.io/collections/prodigi/open-prodigi-orders-api/)
- [Prodigi Print Orders Products API](https://apis.io/collections/prodigi/open-prodigi-products-api/)
- [Prodigi Print Orders Quotes API](https://apis.io/collections/prodigi/open-prodigi-quotes-api/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Prodigi API Rules](https://apis.io/rules/prodigi/prodigi-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Prodigi Authentication](https://apis.io/security/prodigi/prodigi-authentication/)
- [Prodigi Domain Security](https://apis.io/security/prodigi/prodigi-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Prodigi Plans Pricing](https://apis.io/plans/prodigi/prodigi-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Prodigi Rate Limits](https://apis.io/rate-limits/prodigi/prodigi-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Prodigi Finops](https://apis.io/finops/prodigi/prodigi-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.prodigi.com)
- [Documentation](https://www.prodigi.com/print-api/docs/)
- [Getting started](https://www.prodigi.com/getting-started/)
- [Support](https://www.prodigi.com/wix-print-on-demand/support/)
- [Blog](https://www.prodigi.com/blog/)
- [Terms of service](https://www.prodigi.com/terms-of-use/)
- [Privacy policy](https://www.prodigi.com/privacy-and-cookie-policy/)
- [GitHub](https://github.com/Prodigi-Group)

## API Evangelist rating

**Kin Score 28.8** — thin · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 73.2 |
| Contract quality | 53.8 |
| Contract governance | 13.6 |
| Operational transparency | 9.5 |
| Developer ergonomics | 32.1 |
| Access clarity | 4.3 |

**Agent readiness 28.1** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | documented (partial credit) |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | verified |
| Error Semantics | — |
| OpenAPI Examples | — |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | signal |
| Agent Card | — |
| Dry Run Mode | — |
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

**Regulatory alignment 5.9** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/prodigi/](https://apis.io/providers/prodigi/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Prodigi: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/prodigi/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).

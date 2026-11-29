# Thailand Relocation Platform
## Existing asset register and reuse decisions
**Audit date:** 29 November 2026  
**Scope:** connected GitHub, Netlify, Vercel, Supabase, Canva, Gumroad and ChatGPT Library assets.

## 1. High-value assets

| Asset | Observed state | Decision |
|---|---|---|
| GitHub `eoinmcgee1993/BrainDump`, `atlas/` | ATLAS/TravelOS V2 source, functions, schema, SQL migrations, tests, security notes | **Reuse selectively.** Keep original franchise implementation intact; adapt in a new folder. |
| ATLAS lead-handover function | Bearer auth, strict JSON Schema, rate limiting, idempotency, Supabase write path | **Reuse pattern.** Change data model and remove franchisee-specific fields. |
| TravelOS SQL migrations | Leads, event queue, proposals, telemetry, RLS, RPC hardening | **Reuse patterns only.** Current schema is franchise-oriented; do not apply as-is. |
| Vercel project `thailand-luxury-real-estate` | Production deployment READY; SSO protection enabled; domains are Vercel subdomains | **Repurpose as private prototype/staging candidate.** No public launch until content and access are corrected. |
| Library `thailand-luxury-real-estate-index.html` | Complete dark property acquisition landing page with representative sample listings | **Reuse layout and enquiry structure.** Remove all illustrative stock/prices and property brokerage claims. |
| Library `index-v2.html`, `index-v2(1).html`, `index-v2(2).html`, `index-v3.html` | Multiple variants of the Thailand/Southeast Asia digital acquisition page | **Consolidate.** Keep one source version; do not fork more near-duplicates. |
| Library `17 Best Things to Do in Chiang Mai.pdf` | Existing Chiang Mai destination content | **Content research seed only.** Fact-check, rewrite originally, source every practical claim, confirm rights before reuse. |
| Netlify project `my-travel-franchise` | No deployments returned | **Do not treat as live.** It may be a dormant project; inspect build settings and repo linkage before any deployment. |
| Gumroad account | Existing products available; no Thailand relocation product identified | **Reuse merchant account only.** Keep unrelated products untouched; create a new product after guide and legal terms exist. |

## 2. Existing projects not to repurpose blindly

- `LEXIS` and `lexis-production` Supabase projects: separate systems. Never apply TravelOS migrations or store relocation customer data there.
- Vercel `lexis-core-v026` and `lexis-commerce`: preserve as LEXIS infrastructure.
- Netlify `phiraya`, `siamsystems`, and `siam-systems-dr-review`: deployed, but no evidence yet that they contain relocation-specific capability. Leave untouched until inspected.
- GitHub `thai-citizen-id-validation-php`: unrelated technical utility; do not use for customer identity or relocation processing.
- Thailand AML venture blueprint: separate regulated B2B fintech opportunity, not part of this consumer relocation business.
- Healthcare relocation analysis: not used in marketing, targeting or customer segmentation. Do not reuse sensitive personal or health-related material.
- Canva `chiang_mai_re_scored.csv`: design/sheet result found, but underlying dataset wasn't available through the connector. Do not rely on it until the source data is inspected.

## 3. Platform inventory findings

### GitHub
- Connected account lists 100 repositories on first page; no second page was returned.
- Thailand-specific repository found: `thailand-luxury-real-estate`, tiny GitHub repo with only a 66-byte index file.
- A separate Thai citizen ID validation repository exists but is not relevant.
- ATLAS/TravelOS source is in `eoinmcgee1993/BrainDump`, not in a dedicated travel repository.
- The ATLAS source is not currently proven to be deployed.

### Netlify
- 67 sites are visible in the account.
- Name search surfaced `my-travel-franchise`, `phiraya`, `siamsystems`, `siam-systems-dr-review`.
- `my-travel-franchise` has no deploy history in the connected view.
- `phiraya` and `siamsystems` have READY manual deployments, but no functions were reported on the inspected Phiraya deploy. They are not selected for this business.
- Creating a new Netlify project through the connected action returned HTTP 403. No changes were made.

### Vercel
- 22 projects visible.
- `thailand-luxury-real-estate` is the only clearly Thailand-related Vercel project found.
- Its deployment is READY, but SSO protection is enabled for all non-custom domains. No custom domain was attached.
- The live page uses sample property entries and explicitly says they must be replaced with verified live inventory. It has no functional enquiry form or real contact details.
- Use only as a staging/prototype asset until rebuilt.

### Supabase
- One organization and three projects found: `Lexis` (INACTIVE), `lexis-production` (ACTIVE_HEALTHY), and a generic account project (ACTIVE_HEALTHY).
- No dedicated TravelOS database identified.
- Do not use either LEXIS project for this business. The generic project must be inspected for ownership, existing data and cost before considering it.

### Canva
- Thailand/Chiang Mai search found a sheet named `chiang_mai_re_scored.csv`, but connector dataset retrieval returned no data.
- Search also surfaced unrelated Digital Renaissance assets and general content. No verified, ready-to-publish Thailand relocation brand kit was found.

### Gumroad
- Existing products include travel-adjacent `AirLine Assault Guide`, but it is not a Thailand relocation product.
- No Thailand-specific guide or relocation product was found.
- Do not rename or overwrite existing products. Use a new product record after the content is complete.

## 4. Asset priority
1. ATLAS / TravelOS code patterns and tests.
2. Existing Thailand property landing page structure, stripped of unverified inventory and brokerage claims.
3. Chiang Mai guide as a research outline only.
4. Existing merchant and hosting accounts after access, compliance and configuration checks.
5. All other assets remain separate unless a later audit proves direct value.

## 5. Known blockers
- Final brand name/domain/trademark not selected or cleared.
- No dedicated TravelOS database confirmed.
- No verified public production hosting path.
- Netlify project creation currently returns 403.
- No connected supplier or professional referral contracts.
- No reviewed privacy, consumer, refund, tax or referral terms.
- No finished Thailand relocation digital product.

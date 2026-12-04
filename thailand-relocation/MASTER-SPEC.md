# Thailand Relocation Platform
## Master product and technical specification
**Version:** 1.0  
**Date:** 29 November 2026  
**Status:** Approved direction / MVP discovery and implementation  
**Customer markets:** Ireland, United Kingdom, international English-speaking customers  
**Brand:** Independent new brand. Final name, domain and trademark clearance remain open.

## 1. Executive direction
Build an independent, customer-funded Thailand relocation information and planning business. It is not a franchise, recruitment scheme, travel agency or immigration consultancy. It earns revenue from original digital information products, clearly scoped non-regulated planning support and disclosed referrals to appropriately qualified providers.

The business must earn trust through useful, current, sourced information. No guaranteed visa outcomes, investment returns, rental yields, property availability, travel availability or earnings claims.

## 2. Customer segments
1. Early-stage movers: researching whether Thailand is right for them.
2. Near-term movers: comparing cities, budgets, housing and practical logistics.
3. Remote workers and internationally mobile professionals: evaluating lifestyle and administrative requirements.
4. Retirees and long-stay visitors: seeking reliable orientation and professional referrals.
5. Returning residents / families: planning practical cross-border moves.

Initial acquisition focus: English-speaking prospects in Ireland and the UK. International access is supported from day one, with country-specific legal and tax content clearly labelled and not generalized.

## 3. Offer ladder
- Free: Thailand Move Planner, relocation checklist, city comparison and email course.
- Entry digital product: Thailand Relocation Blueprint, target €29.
- Core digital product: Thailand Living System, target €79.
- Human service: Personal Relocation Planning Session, target €149, strictly limited to research, organization and practical planning. No legal, immigration, tax, investment or regulated travel advice.
- Referral revenue: disclosed, written referral agreements with qualified, independently vetted providers. Never sell customer data without a valid legal basis and explicit consent where required.

Prices are validation hypotheses, not forecasts. Test willingness to pay before building a large catalogue.

## 4. MVP customer journey
1. Landing page explains who the service helps and its limits.
2. Free Move Planner captures only necessary contact and planning preferences, with separate optional marketing consent.
3. Calculator estimates a user-defined monthly budget using transparent editable assumptions and source dates. It must not present estimates as guaranteed costs.
4. City comparison covers Chiang Mai, Bangkok, Phuket, Koh Samui and one additional location only after source research.
5. Lead is routed into TravelOS with source, consent state, customer intent and follow-up status.
6. Customer receives useful free content and an optional product offer.
7. Paid product is delivered by Gumroad or another configured merchant after tax, refund and consumer terms are reviewed.
8. Human planning session is booked only after scope, price, cancellation and service terms are shown.
9. Referral handoff happens only with explicit customer consent and disclosure of any commission.

## 5. Product scope
### MVP in
- Responsive landing page and core pages.
- City comparison and budget calculator.
- Relocation readiness questionnaire.
- Email capture with consent records.
- CRM lead record, tags, status, source attribution and follow-up queue.
- One paid guide and one paid planning service.
- Admin-editable source register with review dates and content expiry.
- Privacy, cookie, terms, refund and affiliate disclosure pages.
- Basic analytics with consent controls.

### MVP out
- Visa applications, immigration representation or individualized eligibility determinations.
- Legal, tax, financial, healthcare or property investment advice.
- Flight, hotel, package or transport booking; holding travel money.
- Property brokerage, negotiation, deposits, rent collection or yield guarantees.
- User accounts, community subscriptions, mobile apps, complex AI agents and multi-country expansion.
- Supplier availability or price matching unless connected to verified live provider data.

## 6. Technical architecture and reuse
### Primary codebase
Use existing GitHub repository `eoinmcgee1993/BrainDump` as the source-of-truth monorepo. Preserve the existing `atlas/` implementation as a reusable module and add this business in a separate `thailand-relocation/` directory and deployment configuration. Do not overwrite LEXIS or existing ATLAS files.

### ATLAS reuse
Reuse:
- structured intake and qualification concepts;
- strict JSON Schema validation;
- authenticated lead handover pattern;
- idempotent lead capture;
- event queue and retry/dead-letter design;
- provider adapter boundary;
- audit and telemetry concepts;
- test patterns and deployment security headers.

Adapt:
- remove franchisee ownership and franchisee-specific claims;
- replace franchisee_id with tenant/owner assignment appropriate to a single operator;
- replace trip booking fields with relocation intent, destination city, timeframe, budget range, household composition, service interest and consent records;
- replace GBP travel budget with multi-currency financial context, never treating it as financial advice;
- rename trip proposal concepts to relocation plans and professional referral handoffs;
- ensure all AI-generated content is clearly reviewed and sourced before publication.

Do not reuse the existing franchisee workflow, commission logic or any third-party franchise branding.

### TravelOS reuse
TravelOS becomes the internal CRM and workflow layer, not a public travel-booking engine. Initial entities:
- contacts
- enquiries
- relocation_profiles
- consent_records
- products
- purchases (merchant reference only; no card data)
- planning_sessions
- partner_directory
- referral_consents
- referrals
- source_register
- content_review_events
- audit_events

### Hosting
- Staging candidate: existing Vercel project `thailand-luxury-real-estate`. Its current deployment is READY but SSO-protected and uses illustrative property inventory. Treat it as a private prototype only until repurposed and content replaced.
- Existing Netlify project `my-travel-franchise`: no deployment found. Project creation via Netlify API returned 403. Do not rely on it as production.
- Production host to be selected after repository deployment integration and access check. Prefer existing infrastructure with least cost and no new paid service until needed.

### Database
Supabase account currently exposes three projects: `Lexis` (INACTIVE), `lexis-production` (ACTIVE_HEALTHY) and a generic account project (ACTIVE_HEALTHY). No dedicated TravelOS database was identified. Do not apply TravelOS migrations to either LEXIS project. Create or designate a separate database only after ownership, cost and environment are confirmed.

### Payments
Gumroad account is connected and has existing products, but no Thailand relocation product was found. Existing products are unrelated and must not be relabelled. Create a new product only after the actual guide, price, refund terms and tax treatment are ready. Stripe can be evaluated for service booking later.

### AI and automation
ATLAS is optional for MVP. Start with deterministic form intake and human review. Add AI only for extraction, summarization and drafting, behind a server-side provider adapter. AI must never make final immigration/legal determinations or invent prices, suppliers, property listings or availability. LEXIS remains a separate service and must not be modified.

## 7. Data model and privacy
Collect the minimum needed. Separate:
- service enquiry processing from optional marketing consent;
- user-entered estimates from verified facts;
- source and review timestamps from generated copy;
- referral consent from general terms acceptance.

Provide privacy notice, retention schedule, access/correction/deletion process, processor register, data processing agreements and secure secret management. No health data, passport scans, immigration documents or bank details in the MVP. Never put secrets in frontend code or repository.

## 8. Content governance
Every material factual claim must have:
- primary or authoritative source;
- jurisdiction and customer segment;
- last checked date;
- next review date;
- named reviewer/owner;
- confidence/status (verified, estimate, opinion, unverified).

Visa, tax, property, healthcare and employment content must carry clear jurisdiction-specific limits and professional referral paths. Time-sensitive content expires automatically for review. Avoid scraped or copied competitor content.

## 9. Compliance gates
- Irish travel agent/tour operator licensing and insolvency protection must be reviewed before arranging, selling or offering overseas travel from Ireland. The MVP must not take bookings or package travel.
- Package Travel and Linked Travel Arrangements rules can apply even where components are paid separately or linked. Legal review is required before adding booking links or bundled services.
- Thailand tourism-business licensing and foreign ownership rules require local legal review before operating a travel agency, guide business or property brokerage in Thailand.
- Immigration and visa information is general orientation only. Refer users to official Thai immigration/e-Visa channels or licensed professionals. Do not submit applications.
- Referral agreements must define scope, fee, data sharing, conflicts, liability, customer choice and cancellation. Disclose commissions clearly.
- Review Irish/EU GDPR, ePrivacy, consumer rights, digital-content withdrawal/consent, VAT and cross-border tax with qualified advisers before public sales.

## 10. Brand and design
Independent brand, not a Digital Renaissance sub-brand. Working direction: trustworthy, editorial, modern and location-grounded. Avoid franchise language, luxury-investment hype, fake testimonials and fake property listings. Final name, logo, domain, trademarks and brand kit are pending clearance.

## 11. MVP acceptance criteria
- Mobile-first, accessible pages with clear scope and legal disclosures.
- Calculator shows assumptions and allows edits.
- All claims in launch content have source and review metadata.
- Lead submission validates, records consent separately and is idempotent.
- No sensitive documents or payment-card data stored.
- Admin can review, export and delete leads under policy.
- No booking, immigration application or property transaction capability.
- Product checkout and service booking are disabled until commercial and legal review is complete.
- Security headers, rate limits, monitoring, backups and recovery are tested.
- All acceptance tests pass in staging before public launch.

## 12. Delivery sequence
1. Asset recovery and technical audit.
2. New business schema and consent model.
3. Landing page, budget calculator, city comparison and questionnaire.
4. TravelOS lead intake adaptation and tests.
5. Source-backed content and first paid guide.
6. Merchant and service checkout after legal/tax review.
7. Closed beta with 10-20 target customers.
8. Iterate on conversion, support burden and unit economics before paid acquisition.

## 13. Commercial validation
Track qualified leads, questionnaire completion, email opt-in, paid conversion, refund rate, support minutes per customer, referral acceptance, customer satisfaction and contribution margin. No revenue forecast is treated as fact. Continue only if customers demonstrate willingness to pay and acquisition costs remain viable.

## 14. Source references
- Irish Aviation Authority, travel trade licensing: https://www.iaa.ie/travel-trade/business
- Irish Aviation Authority, licensing portal: https://www.iaa.ie/travel-trade/business/travel-trade-licensing-portal
- CCPC, travel trade obligations: https://www.ccpc.ie/information-for-businesses/guidance-for-businesses/consumer-protection-guidance/sectoral-consumer-protection-guidance/travel
- Department of Transport, package holidays and linked travel arrangements: https://www.gov.ie/en/department-of-transport/publications/package-holidays-and-linked-travel-arrangements/
- Thailand BOI OSOS, inbound travel agency licensing FAQ: https://osos.boi.go.th/upload/faq-group/29/Business-License-Application/

---
**Implementation rule:** preserve source projects, branch changes, and use staging. No destructive changes, public launch, paid spend, new subscription, or customer data transfer without an explicit confirmation.

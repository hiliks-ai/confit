# Hiliks.ai Platform Specification

> **Version 1.0 — Draft for review and approval · 6 December 2026**

An AI-assisted, multi-tenant construction management platform, built web-first for a Hiliks internal pilot and designed to be sold to other companies later. The Bill of Quantities (BOQ) is the single source of truth.

| Field | Value |
| --- | --- |
| Specification version | 1.0 — Draft for review and approval, 6 December 2026 |
| Date | 6 December 2026 |
| Basis | `SRS_Construction_Management_Platform.docx`, SRS v0.2 draft, 3 December 2026 |
| Sequence | Web application first, then iOS and Android |
| Rollout | Internal Hiliks pilot (10 users assumed for costing), then multi-tenant SaaS |
| Reference | Hiliks.com (existing site) · Domain bought via GoDaddy, to connect to AWS |
| Estimated pilot running cost | About ₹4,51,047 per year before GST (about $4,851): AWS about ₹2,41,840 plus licensing about ₹2,09,207. See Section 9 for assumptions and exclusions. |

> **Release rule:** Development is purely spec-driven. No new or changed feature shall be released without first creating a new spec or updating the relevant spec version.

## Specification control

### How this specification is governed

| Field | Value |
| --- | --- |
| Document | Hiliks.ai Platform Specification |
| Version | 1.0 — Draft for review and approval, 6 December 2026 |
| Supersedes | Hiliks.ai Technical Proposal (converted into this specification); SRS v0.2 draft remains the source input |
| Applies to | Web application first; iOS and Android after web; internal pilot first, then external SaaS tenants |

### Conventions

| Term | Meaning in this specification |
| --- | --- |
| SHALL | Mandatory requirement. A release that does not meet it does not pass its gate. |
| SHOULD | Expected unless a recorded decision in a later spec version says otherwise. |
| OPEN | Unresolved decision (Section 10). It blocks only the phase or feature it affects. |
| Requirement ID | Stable identifier (for example FR-CORE-01, NFR-PERF-01, ENV-03). IDs are never reused; changed requirements keep their ID and the spec version increments. |

### Change control

- **SPEC-01:** Every feature SHALL begin as an approved, versioned spec stating scope, user flows, business rules, permissions, data and API changes, acceptance criteria, and the SRS requirement IDs it covers.
- **SPEC-02:** A change to existing behaviour SHALL update the relevant spec and increment its version before release. There are no exceptions for small features.
- **SPEC-03:** Plans, pull requests and tests SHALL reference the governing spec and its version, so reviewers can verify that what shipped is what was specified.
- **SPEC-04:** If implementation reveals a missing or changed requirement, work SHALL stop on that change until the spec version is revised. Undocumented behaviour does not ship.
- **SPEC-05:** Each functional requirement SHALL be traced to at least one test case by ID (see Section 7).

### Definitions

**BOQ** Bill of Quantities. **BOM** Bill of Materials (multi-level assembly breakdown). **DPR** Daily Progress Report. **GRN** Goods Receipt Note. **PMC** Project Management Consultant. **RBAC** Role-Based Access Control. **RAG** Retrieval-Augmented Generation. **RFQ** Request for Quotation. **WBS** Work Breakdown Structure.

> **Reading this document:** Sections 1–2 define what is built, Sections 3–5 define how it is built and run, Sections 6–8 define delivery, testing and quality targets, Section 9 defines cost estimates, and Section 10 lists every open decision.

## 1. Scope, users and boundaries

The platform unifies pre-sales, project and design management, procurement, finance and site operations around the BOQ: orders, installed progress, snags, invoices and change orders all link back to BOQ line items, grouped into packages.

| ID | Requirement |
| --- | --- |
| SCOPE-01 | The product SHALL be a multi-tenant SaaS platform, built first for Hiliks employees to use, with a framework that can later be sold to other companies without rework. |
| SCOPE-02 | The web application SHALL be built first. iOS and Android applications SHALL follow after web. |
| SCOPE-03 | The MVP SHALL include tenancy, users, roles, approvals, tasks, element library, BOQ, basic schedule, DPR, snags and basic analytics in a responsive web app. |
| SCOPE-04 | Full procurement/RFQ/finance depth, multi-level BOM margin guardrails, Revit viewer, BIM-to-BOQ, Navisworks sync, AI agents, 50+ dashboards and enterprise ERP SHALL be later phases (Section 6), not MVP. |
| SCOPE-05 | Out of scope for v1: labour KYC/attendance, equipment productivity, inter-organisation collaboration, Gmail/Slack/calendar integrations, BIM-to-BOQ and Navisworks schedule sync. |
| SCOPE-06 | The product SHALL be original in naming, UI, content and code. Because the SRS notes derivation from a competitor feature list, legal/IP advice SHALL be obtained before external launch. OPEN-09 |
| SCOPE-07 | External roles SHALL receive scoped, limited access to assigned projects only. This is a security requirement, not a UI convenience. |

### Users

Org admin; Sales / pre-sales; Project manager; Design lead; Site engineer; Procurement; Finance; Management; Client (external); Vendor (external); PMC (external).

### Design principles (normative)

| Principle | Description |
| --- | --- |
| Internal pilot, SaaS-ready | Tenant isolation, RBAC and audit logs from day one, even while Hiliks is the only tenant. |
| Nothing silent | Proposals, change orders and approvals are append-only; edits happen through change/cancellation requests. |
| Site reality over bookings | Installed progress and GRNs feed cost-to-completion, not just invoices. |
| AI with receipts | Permission-scoped answers that show their sources, and no write actions without confirmation. |

## 2. Functional requirements

### Platform core, identity and approvals

| ID | Requirement | Phase |
| --- | --- | --- |
| FR-CORE-01 | Multi-tenancy with tenant-scoped data; every tenant-owned row carries `organisation_id` and every query is tenant-scoped in the data layer. | MVP |
| FR-CORE-02 | Users, teams and custom roles down to module/action level (view, create, edit, approve, export), plus per-project assignment. | MVP |
| FR-CORE-03 | Amazon Cognito SHALL be the identity provider; no hand-rolled passwords or token handling. | MVP |
| FR-CORE-04 | Onboarding SHALL be invite-only for the internal pilot; no public sign-up until the SaaS launch decision. | MVP |
| FR-CORE-05 | Sessions SHALL be tenant-aware (organisation + project context); switching tenant re-checks membership. | MVP |
| FR-CORE-06 | MFA SHALL be available from the start and enforceable per organisation. | MVP |
| FR-CORE-07 | Scoped external logins for clients, vendors and PMCs, limited to assigned projects. | MVP / P2 portals |
| FR-CORE-08 | Audit logs SHALL capture create/update/approve/delete with user and timestamp; proposal, change-order and approval history is append-only. | MVP |
| FR-CORE-09 | Enterprise SSO (SAML/OIDC) when a customer requires it. | Later |
| FR-APR-01 | Multi-level approval workflows by amount/role, with escalation and delegation. | MVP |
| FR-TASK-01 | Comments and tasks attachable to any record, including pin comments on design files/photos; personal inbox. | MVP |
| FR-LIB-01 | Element library: master catalogue (specs, unit, rate), starter SKUs, Excel rate round-trip, shared catalogues. | MVP |

### Authorisation checks (all enforced server-side)

| Check | Question it answers |
| --- | --- |
| Authentication | Who is this user? (Cognito) |
| Tenant membership | Which organisation(s) do they belong to? |
| Role permissions | What actions may they take in each module? |
| Project assignment | Which projects may they see at all? |
| Approval rules | May they approve this amount, in this workflow, now? |

The UI hides what a user cannot do; the API SHALL refuse it regardless.

### Project, design, BOQ and site operations (continued)

| ID | Requirement | Phase |
| --- | --- | --- |
| FR-BOQ-01 | Each project has one BOQ; BOQ items reference an Element (optionally an Assembly) and group into Packages. | MVP |
| FR-BOQ-02 | BOQs of 10,000 lines SHALL load, filter and edit without lag (virtualised grids). | MVP |
| FR-SCH-01 | WBS schedule with Gantt view; Microsoft Project XML and P6 XER import/export. | MVP basic |
| FR-PRP-01 | Proposals generate from a BOQ or rate contract and stay in sync; once sent for approval, rates/quantities lock. | P2–P3 |
| FR-CO-01 | Change orders: procurement SHALL NOT act on unapproved scope; a ratified change order must land before the BOQ changes. | P2 |
| FR-DPR-01 | Daily Progress Reports with auto-generation and distribution. | MVP |
| FR-SNG-01 | Snags with debit notes; checklists and surveys. | MVP / P3 |
| FR-IPT-01 | Installed progress tracked against invoicing and feeding cost-to-completion. | P3 |
| FR-EXP-01 | Site expenses capture. | P2 |
| FR-CRM-01 | CRM / pre-sales pipeline. | P3 |
| FR-DES-01 | Design files versioned in object storage with in-browser viewer (PDF, images, office documents), markup and pin comments; RFIs. | P3 |
| FR-DES-02 | DWG preview and Revit model viewer, subject to build-vs-buy decision. OPEN-03 | P3 |

> **Guardrail:** FR-CO-01 SHALL be built in from the start. Retrofitting “no procurement on unapproved scope” is far harder than building it in.

**Mobile:** After web, iOS and Android SHALL support offline capture with a sync queue and conflict handling, so a site engineer can log progress, a snag or an expense in under one minute. Framework choice is OPEN-10, to be decided before Phase 2.

### Procurement, finance, AI and integrations (continued)

| ID | Requirement | Phase |
| --- | --- | --- |
| FR-PROC-01 | Rate contracts, purchase requisitions, RFQs, vendor orders and vendor invoices, materials and GRNs. | P2 |
| FR-BOM-01 | Multi-level BOM/assemblies at any depth with circular-reference detection; every part carries a budget rate and a client rate so margin rolls up at item, assembly, package and project level. | P3 |
| FR-MRG-01 | Margin guardrails and three-way matching (order / GRN / invoice). Whether the BOM cap blocks orders or warns is OPEN-08. | P3 |
| FR-TRC-01 | Traceability links tie every PR, RFQ, order, invoice and GRN back to its BOM/BOQ item. | P2–P3 |
| FR-AI-01 | AI co-pilot chat over project, cost and schedule data, returning tables/charts exportable to Excel; RAG over a semantic layer, not raw database dumps. | P3 |
| FR-AI-02 | Retrieval SHALL be permission-scoped at retrieval time; answers SHALL cite the records behind them; no write actions without explicit user confirmation. | P3 |
| FR-AI-03 | Monitoring agents (P&L, cash flow, vendor performance, ledgers, payables/receivables, inventory) SHALL start read-and-alert only. | P3 |
| FR-ANL-01 | Basic analytics in MVP; 50+ dashboards and MIS subscriptions later. | MVP / P3 |
| FR-INT-01 | Documented, versioned REST API for core entities with signed webhooks (shared secret); Excel/CSV import-export; PDF/PPT report generation. | MVP–P2 |
| FR-INT-02 | Approved vendor orders/invoices sync to ERP with logged runs and retry; Tally and Zoho first (P2), SAP/Oracle/Dynamics later (P4). OPEN-04 | P2 / P4 |
| FR-NOTIF-01 | In-app, push, email and WhatsApp (Business API, pre-approved templates) notifications; per-user preferences; delivery status logged. Approval decisions happen in-app, under audit. OPEN-06 | MVP–P2 |

**AI sequencing:** AI lands in Phase 3, after the BOQ/procurement data it reasons over exists and is trustworthy. Per-organisation usage metering and budgets SHALL exist from the first AI feature.

## 3. Architecture and stack

### Modular monolith on AWS

| Component | Technology / responsibility |
| --- | --- |
| Web app | React + TypeScript; responsive, desktop-first |
| Mobile (later) | iOS + Android; offline capture + sync |
| Portals | Client / vendor / PMC; scoped views |
| Transport | HTTPS; TLS 1.2+ |
| API | Amazon ECS; containerised Node.js modular monolith with core, BOQ, procurement, site, finance and AI modules behind one REST API |
| Database | PostgreSQL; tenant-scoped data, row-level checks |
| File storage | S3; design files, photos and documents |
| Queue / jobs | DPR, notifications, sync and AI agents |
| Identity | Cognito; identity, MFA and SSO |
| Notifications | WhatsApp / email / push; templated notifications |
| ERP + LLM | Tally/Zoho first; AI provider |

| ID | Decision | Notes |
| --- | --- | --- |
| ARCH-01 | Modular monolith: one Node.js API, one PostgreSQL database, clear domain modules mirroring SRS prefixes. | Fastest route to pilot; modules extractable later |
| ARCH-02 | Frontend React + TypeScript; backend Node.js + TypeScript; shared types. | Decided |
| ARCH-03 | PostgreSQL on Amazon RDS; files in S3 with signed URLs, never in the database. | Decided |
| ARCH-04 | AWS cloud; containerised web/API on Amazon ECS; GitHub monorepo; GitHub Actions CI/CD. | Decided; AWS account to set up |
| ARCH-05 | Background jobs for DPR generation, reminders, ERP sync retries and agent checks; nothing slow blocks a request. | Queue-based |
| ARCH-06 | Customer data hosted in the customer's region — India (Mumbai) for the initial market; tax configurable by country, GST first. | Choose region before provisioning |
| ARCH-07 | Repository: `specs/`, `apps/web`, `apps/api`, `packages/domain`, `packages/ui`, `packages/types`, `tests/e2e` (Playwright), `.github/workflows`. | Core domain logic in tested packages |

**Build vs buy (decide early):** Gantt/schedule component, design-file viewer, file preview/conversion, ERP integration approach. OPEN-03 / OPEN-04.

## 4. Data, tenancy and security

### Data and security requirements

| ID | Requirement |
| --- | --- |
| DATA-01 | Core chain: Project → one BOQ → BOQ items → Packages → RFQs / orders / GRNs / installed progress, with transactions kept consistent where money moves. |
| DATA-02 | Shared-database tenancy with strict scoping for pilot and early SaaS (target 500 organisations / 50,000 users in two years); schema-per-tenant may be revisited for large enterprise customers. |
| DATA-03 | Project and financial records retained for the life of the account plus a configurable period (default 8 years for financial records, subject to legal advice). |
| SEC-01 | Encryption at rest and in transit (TLS 1.2+); RBAC enforced on every API endpoint with automated checks. |
| SEC-02 | Tenant isolation enforced at the data layer on every endpoint, covered by automated tests that are release blockers. |
| SEC-03 | Customer data SHALL NOT be used to train third-party models; sensitive fields masked before leaving to an LLM provider where possible. |
| SEC-04 | DPDP Act (India) as initial privacy reference; data export/deletion support. |
| SEC-05 | Periodic vulnerability scanning and penetration testing before external launch. |
| SEC-06 | Structured logs, error tracking, uptime and queue-depth alerts; sync and notification delivery dashboards. |

### Acceptance criteria

- **AC-SEC-01:** An automated test proves a user in Tenant A cannot read or modify any Tenant B record through any endpoint, including exports and AI retrieval.
- **AC-SEC-02:** An external (client/vendor/PMC) user can access only assigned projects; direct URL/API access to unassigned projects is refused server-side.
- **AC-DATA-01:** Creating an order against unapproved scope is rejected until a ratified change order updates the BOQ (FR-CO-01).

## 5. Environments and deployment

### Staging/testing environment: required

| Environment | Purpose | Data and access |
| --- | --- | --- |
| Development | Local development and CI checks on every pull request | Disposable local/seed data; developers only |
| Staging / testing | Production-like validation: integration, Playwright smoke checks, migrations, acceptance testing and demos | Its own separate database, fully isolated from production; own config/secrets; seeded test data; team and invited testers only |
| Production | Live Hiliks pilot, then external customers | Real tenant data; production RBAC and audit |

| ID | Requirement |
| --- | --- |
| ENV-01 | A dedicated staging/testing environment SHALL exist before the first production release. It is required, not optional. |
| ENV-02 | Staging SHALL have its own separate database, fully isolated from production data, plus its own configuration and secrets. Its file storage, Cognito user pool and queues SHALL likewise be separate from production. |
| ENV-03 | Staging SHALL mirror production shape on AWS/ECS (same container images, migrations, integrations in test/sandbox mode) at smaller scale, with seeded test data and no live customer data. |
| ENV-04 | GitHub Actions SHALL run unit tests, Playwright end-to-end tests, type checks and lint on every pull request; on merge it builds container images and deploys to ECS staging. |
| ENV-05 | The same container image validated in staging SHALL be the image promoted to ECS production, after smoke/Playwright checks and manual acceptance, with rollback to the previous image/task definition. |
| ENV-06 | Feature flags SHALL support phased rollout per tenant, exercised in staging first. Database migrations are versioned, reviewed and rehearsed in staging before production. |
| ENV-07 | GoDaddy-registered domain pointed at AWS (DNS + TLS) once the AWS account exists, with a separate staging subdomain. |

> **Release rule:** A release that has not passed staging checks does not go live.

## 6. Delivery plan

### Phased, MVP-first, spec-gated

| Phase | Scope |
| --- | --- |
| MVP | Core platform, element library, BOQ, basic schedule, DPR, snags, tasks, approvals and basic analytics. Web first; mobile with offline follows in this phase per SRS — confirm against team size. |
| Phase 2 | PRs, RFQ management, vendor orders/invoices, rate contracts, change orders, site expenses, materials, vendor/client portals, Tally + Zoho. |
| Phase 3 | CRM, design management + markup, surveys, installed progress vs invoicing, multi-level BOM + margin guardrails + three-way match, proposals 2.0, Revit viewer, AI co-pilot/agents, 50+ dashboards. |
| Phase 4 | Enterprise ERP (SAP, Oracle, Dynamics), automations, BIM-to-BOQ, Navisworks sync, labour KYC/attendance, equipment, inter-org collaboration. |

### Release gates

| ID | Gate |
| --- | --- |
| GATE-01 | **Spec gate:** New feature = new approved spec; changed behaviour = updated spec version. No spec, no release (SPEC-01/02). |
| GATE-02 | **Test gate:** Unit tests, Playwright end-to-end tests, type checks and lint pass in GitHub Actions; tenant-isolation and permission tests are release blockers. |
| GATE-03 | **Staging gate:** Migrations rehearsed, smoke/Playwright checks and manual acceptance pass in staging/testing (own database) before promotion (ENV-05). |
| GATE-04 | **Phase gate:** Security and performance exit criteria for the phase are met before release, not after. |
| GATE-05 | **Pilot exit:** One real Hiliks project run end to end — BOQ, order, GRN, installed progress, invoice, DPR — before external customers are onboarded. |

Work follows one path in every phase: **spec → plan and tasks → implementation → tests → staging → release**. Timeline and team size remain OPEN-01; scope is large, so strict MVP discipline is essential.

## 7. Testing and acceptance

### Testing requirements

| ID | Requirement |
| --- | --- |
| TEST-01 | Playwright SHALL be the end-to-end browser testing framework, covering critical flows (login, BOQ editing, approvals, DPR and snag capture) across Chromium, Firefox and WebKit, with traces/screenshots kept on failure. |
| TEST-02 | Core domain logic (BOM roll-ups, margins, three-way match, approval routing) SHALL live in tested packages with a target of 70%+ unit coverage. |
| TEST-03 | Every functional requirement SHALL trace to at least one test case by ID; tests reference the governing spec version. |
| TEST-04 | Automated tenant-isolation and permission tests SHALL block release on failure. |
| TEST-05 | Acceptance testing SHALL run in the staging/testing environment against its own database before production promotion. |

### Acceptance criteria (platform level)

- **AC-01:** A Hiliks user can be invited, log in via Cognito with MFA available, and see only their organisation's projects.
- **AC-02:** A BOQ can be created from the element library, grouped into packages, and edited at 10,000-line scale without lag.
- **AC-03:** An approval workflow routes by amount/role, escalates and delegates correctly, and every decision is audit-logged.
- **AC-04:** DPR and snag capture complete end to end; a site engineer logs progress/snag/expense in under one minute on mobile (once mobile ships).
- **AC-05:** The same container image passes Playwright smoke checks in staging and is promoted unchanged to production; rollback restores the previous version.
- **AC-06 (pilot exit):** One real Hiliks project runs BOQ → order → GRN → installed progress → invoice → DPR in production.

Feature-level acceptance criteria SHALL be stated in each feature spec (SPEC-01); the criteria above are the minimum platform bar.

## 8. Non-functional requirements

### Quality targets

| ID | Requirement |
| --- | --- |
| NFR-PERF-01 | Pages load in under 3 seconds on 4G; 10,000-line BOQ loads/filters/edits without lag. |
| NFR-PERF-02 | AI streaming starts within 5 seconds; Revit model opens within 30 seconds (to validate in Phase 3). |
| NFR-AVL-01 | 99.5% monthly uptime target; daily backups with point-in-time recovery (target RPO 1 hour, RTO 4 hours). |
| NFR-REL-01 | Offline mobile queue with conflict handling; no data loss on reconnect. |
| NFR-SCAL-01 | Horizontal scaling path to 500 organisations / 50,000 users in two years; object storage with per-org fair use. |
| NFR-SEC-01 | Encryption at rest/in transit, RBAC on every endpoint, tenant isolation at data layer, periodic vulnerability scanning and penetration testing (Section 4). |
| NFR-PRIV-01 | DPDP Act (India) reference; export/deletion support; no training on customer data. |
| NFR-USE-01 | Site engineer logs progress/snag/expense in under one minute on mobile; starter templates; English at launch with localisation framework ready. |
| NFR-MNT-01 | 70%+ unit coverage target for core domain packages; feature flags for per-tenant rollout. |

> **Verification:** NFR targets SHALL be checked at each phase gate (GATE-04) with measured evidence — load timings, restore test, uptime report — not asserted.

## 9. Costs

### Estimated yearly running cost: pilot

Estimates for the internal pilot as costed on 6 December 2026: 10 users, production plus a staging/testing environment with its own database, AWS Mumbai region. All figures before GST; conversions at about ₹92.99 per US dollar, rounded.

| Cost item | Per month | Per year (USD) | Per year (INR) |
| --- | ---: | ---: | ---: |
| AWS hosting — production + staging/testing (own database), always on | ~$217 | ~$2,601 | ~₹2,41,840 |
| Licensing — Microsoft 365 + GitHub Copilot (below) | ~$188 | ~$2,250 | ~₹2,09,207 |
| **All-in yearly running cost** | **~$404** | **~$4,851** | **~₹4,51,047** |

### Licensing breakdown

| Licence | Basis | Per year |
| --- | --- | ---: |
| Microsoft 365 Business Standard | 10 users × ₹860/user/month, annual billing, before GST | ₹1,03,200 |
| GitHub Copilot Business | 5 developers × $19/user/month (developer tool; Microsoft Copilot is not included or required) | $1,140 (~₹1,06,007) |
| **Licensing total** | | **~₹2,09,207 (~$2,250)** |

### Cost requirements

- **COST-01:** The pilot budget SHALL plan on about ₹4,51,047 per year before GST for AWS plus the licences above, re-checked against vendor pricing before purchase.
- **COST-02:** AWS spend SHALL be reviewed monthly against this estimate; staging and production costs SHALL be identifiable separately.
- **COST-03:** Variable costs (Section 9, next page) SHALL be metered per organisation before external SaaS launch so pricing can recover them.

### AWS breakdown, options and exclusions

AWS production pilot (Mumbai, 10 users): about $150–$175/month.

| Component | Approx. / month | Notes |
| --- | ---: | --- |
| ECS Fargate compute | ~$57 | Three small tasks; Mumbai Fargate about $0.04256/vCPU-hour, $0.004655/GB-hour (x86) |
| RDS PostgreSQL | ~$32 | Small single-AZ instance (about $0.04/hour class) plus storage |
| NAT gateway | ~$42 | One gateway; a fixed cost even at pilot scale |
| Application Load Balancer | ~$20 | Plus capacity units |
| S3, logs, DNS, other | ~$24 | Storage, CloudWatch, Route 53, miscellaneous |

Staging/testing left running adds roughly $40–$60/month (smaller ECS tasks and its own separate database), giving the combined model of about $2,601/year (~₹2,41,840) for production plus staging.

#### Options that change the AWS figure

| Option | AWS per year | Trade-off |
| --- | ---: | --- |
| ARM (Graviton) Fargate tasks | ~$2,201 | Cheaper compute; verify image/dependency compatibility |
| Shut staging down outside working hours | ~$2,305 | Staging unavailable overnight/weekends unless restarted |
| High-availability production (Multi-AZ database, two NAT gateways) | ~$248/month production | Before staging add-on; consider before external customers |

#### Not included in the estimate

GST; domain renewal (GoDaddy domain already bought); WhatsApp per-message fees; LLM/AI usage; GitHub Copilot usage above included AI credits; any GitHub organisation plan seats if required; licensed Gantt/design-viewer components; ERP integration platform fees; penetration testing; development labour. These SHALL be priced when the related open decisions close.

Pricing references checked 6 December 2026: Microsoft 365 Business (India) `microsoft.com/en-in/microsoft-365/microsoft-365-business`; GitHub Copilot billing `docs.github.com` (Copilot billing); Fargate regional pricing `vmprices.com/serverless/fargate`. Vendor prices and exchange rates change; confirm before committing budget.

## 10. Open decisions

### Decisions still to close

| ID | Open decision | Why it matters / blocks |
| --- | --- | --- |
| OPEN-01 | Team size and timeline | Scope is large; MVP discipline and phase dates |
| OPEN-02 | Target market, tax and currency beyond India/GST | AWS region, tax config, localisation |
| OPEN-03 | Build or buy: design viewer (DWG/Revit), Gantt component, file preview | Cost and Phase 3 feasibility |
| OPEN-04 | First ERP; in-house integration or integration platform | Phase 2 integration effort and cost |
| OPEN-05 | Pricing/licensing model for external SaaS | Metering and plan-based feature flags |
| OPEN-06 | WhatsApp template approval and per-message costs | Notification design and running cost |
| OPEN-07 | LLM provider, privacy terms, agent trigger model, cost ceilings | AI phase design and margins |
| OPEN-08 | BOM cap behaviour (block orders or warn); package rules | Margin guardrail behaviour (FR-MRG-01) |
| OPEN-09 | Legal/IP review of SRS-derived scope | Original naming, UI, content, code; external launch |
| OPEN-10 | Mobile framework (iOS/Android, offline sync) | Decide before Phase 2 |

### Next steps

- Approve this specification (v1.0), MVP scope and the spec-driven release gate; confirm AWS region and set up the AWS account.
- Create the GitHub monorepo with `specs/`, a spec template and versioning/review rules; scaffold web + API + Playwright tests + GitHub Actions CI/CD.
- Provision production and the required staging/testing environment on ECS from the outset, staging with its own separate database.
- Write and approve the foundation feature spec, then build Cognito invite-only auth, tenancy, RBAC, approvals, tasks and audit against it.
- Specify, then build, the element library + BOQ; pilot on one real Hiliks project (GATE-05).

> **Approval:** Approving v1.0 locks Sections 1–9 as the build baseline. Later changes follow SPEC-01–SPEC-04: update the spec, increment the version, then build.

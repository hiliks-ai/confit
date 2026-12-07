# Software Requirements Specification: Construction Management Platform

Version 0.2 (Draft) | 3 December 2026 | Status: for review

### 1. Introduction

#### 1.1 Purpose

This document specifies the requirements for an AI-assisted construction management platform that unifies pre-sales, project and design management, procurement, finance and site operations in one system. It is the baseline for design, estimation, development and testing.

#### 1.2 Scope

The system is a multi-tenant SaaS product with a web application and a mobile application (Android and iOS). It covers:

- Pre-sales and CRM, proposals, scheduling, design and BIM model management, BOQ and change orders, daily progress reports, site checklists and snag management.

- Procurement and finance: RFQs, rate contracts, purchase requests, vendor orders, invoices, materials, multi-level bill of materials with margin control, installed progress and site expenses.

- Cross-cutting capabilities: task manager, approval engine, element library, third-party collaborator access, analytics, AI co-pilot and integrations.

Out of scope for v1: labour KYC and attendance, equipment productivity management, inter-organisation collaboration, integrations with Gmail, Slack, calendar and note-taker apps, and the roadmap items BIM-to-BOQ and Navisworks schedule sync (see Section 10).

#### 1.3 Definitions

- BOQ: Bill of Quantities, the project scope as priced line items.

- DPR: Daily Progress Report.

- GRN: Goods Receipt Note.

- PO: Purchase or work order. PR: Purchase request. RFQ: Request for quotation.

- SKU / Element: a catalogue item with specs, unit and rate.

- Snag: a quality defect or punch-list item.

- Installed progress: quantity or percentage of scope physically completed.

- PMC: Project Management Consultant.

- HSE: Health, Safety and Environment.

- MIS: Management Information System reports.

- RAG: Retrieval-Augmented Generation.

- Rate contract: pre-agreed supplier rates for catalogue items, valid for a period.

- WBS: Work Breakdown Structure.

- RFI: Request for Information raised against a design document.

- BIM: Building Information Modelling. Revit and Navisworks are BIM tools whose models the system opens or links to.

- Package: a group of BOQ items that is sent for RFQ, awarded, ordered and tracked together.

- Assembly: a BOQ item broken into part items (materials, labour, overheads), possibly over several levels.

- Budget rate / client rate: the internal cost rate versus the rate quoted to the client.

- Three-way match: matching a vendor invoice against the order and the goods receipt.

- Change order: a formally approved variation to the original scope.

- Debit note: a charge raised against a vendor, for example for rework.

#### 1.4 Intended audience

Product owner, architects, developers, QA engineers, UI/UX designers and project managers.

### 2. Overall Description

#### 2.1 Product perspective

A standalone platform that exchanges data with external accounting and ERP systems. Every transactional record (task, photo, snag, order, expense) can be commented on and turned into a task, which is the main collaboration model. The BOQ sits at the centre: orders, progress, snags, invoices and change orders all link back to BOQ items.

#### 2.2 User classes

| Role | Description |
| --- | --- |
| Organisation admin | Configures users, roles, templates, workflows and integrations |
| Sales / pre-sales user | Manages leads, quotations and proposals |
| Project manager | Owns schedules, BOQ, orders and reports |
| Design lead | Manages design files, versions and approvals |
| Site engineer / supervisor | Updates progress, snags, expenses and GRNs from mobile |
| Procurement officer | Manages rate contracts, PRs, POs and vendors |
| Finance user | Approves invoices, payments and runs reconciliation |
| Management | Views dashboards, MIS and AI analytics |
| Client (external) | Reviews progress, approves scope changes and proposals |
| Vendor / supplier (external) | Views orders, uploads invoices and compliance, submits snag proof |
| PMC / consultant (external) | Limited-permission project access |

#### 2.3 Operating environment

- Web: current versions of Chrome, Edge, Safari and Firefox.

- Mobile: Android and iOS, with offline capture and later sync.

- Cloud-hosted backend with a relational database and object storage.

#### 2.4 Constraints

- Data residency: customer data to be hosted in the customer's region (India for the initial market).

- Tax handling must be configurable by country (GST for India as the first configuration).

- WhatsApp messaging requires the WhatsApp Business API and pre-approved message templates.

#### 2.5 Assumptions and dependencies

- Third-party services: WhatsApp Business API, email provider, LLM provider, maps and file preview services.

- Customers supply their own master data (catalogues, vendors) or use starter templates.

- Users have intermittent connectivity at sites.

### 3. Platform Foundation Requirements

#### 3.1 Tenancy, users and access (FR-CORE)

- FR-CORE-01: Support multiple organisations with fully isolated data.

- FR-CORE-02: Support users, teams, custom roles and permission sets down to module and action level (view, create, edit, approve, export).

- FR-CORE-03: Support project-level access, so a user sees only assigned projects.

- FR-CORE-04: Support external users (clients, vendors, PMCs) with scoped, limited access.

- FR-CORE-05: Provide audit logs of create, update, approve and delete actions with user and timestamp.

- FR-CORE-06: Provide single sign-on options and optional two-factor authentication.

#### 3.2 Approval engine (FR-APR)

- FR-APR-01: Allow admins to define multi-level approval workflows for orders, invoices, purchase requests, expense requests, payment requests, design files and scope changes.

- FR-APR-02: Route approvals by project type, user role and amount thresholds.

- FR-APR-03: Allow approve, reject and send-back actions with mandatory comments.

- FR-APR-04: Create a task for each pending approver automatically.

- FR-APR-05: Notify approvers on WhatsApp and email with a link to the in-app action.

- FR-APR-06: Support configurable escalation and delegation when an approver is unavailable.

#### 3.3 Task manager and contextual collaboration (FR-TASK)

- FR-TASK-01: Allow a comment thread or task to be started on any record, including a specific point on a design file or photograph (pin comment).

- FR-TASK-02: Support assignment, due dates, priority, mentions, snooze and adding stakeholders.

- FR-TASK-03: Auto-categorise tasks and highlight items needing the user's attention.

- FR-TASK-04: Send reminders and due-date notifications through WhatsApp, email and push.

- FR-TASK-05: Support rule-based task creation (for example, create a task when installed progress crosses a threshold).

- FR-TASK-06: Provide a personal inbox view across projects.

#### 3.4 Element library (FR-LIB)

- FR-LIB-01: Maintain a master catalogue of elements with specs, drawings, make or brand, unit and default rate.

- FR-LIB-02: Provide starter SKU masters by project segment.

- FR-LIB-03: Use the catalogue as the source for BOQs, orders and rate contracts.

- FR-LIB-04: Support standard assembly items (see Bill of Materials).

- FR-LIB-05: Export a catalogue to Excel, collect rates offline and re-upload them to create a rate contract.

- FR-LIB-06: Support shared catalogues with customers and vendors, where vendors can pick items to build a scope of work that converts to a PO after approval.

#### 3.5 Notifications (FR-NOTIF)

- FR-NOTIF-01: Deliver in-app, push, email and WhatsApp notifications.

- FR-NOTIF-02: Let users set preferences per event type and channel.

- FR-NOTIF-03: Log delivery status for every outbound message.

### 4. Project and Design Management Requirements

#### 4.1 Pre-sales / CRM (FR-CRM)

- FR-CRM-01: Manage leads in configurable funnels with stages and swim lanes (kanban view).

- FR-CRM-02: Capture leads from embeddable web forms.

- FR-CRM-03: Create quotations and proposals from customisable templates.

- FR-CRM-04: Convert a lead to a project in one click, carrying over design iterations, scope changes, quotations and notes.

- FR-CRM-05: Support marketing automation (automated follow-ups and campaigns) as a later-phase feature.

#### 4.2 Activity schedule (FR-SCH)

- FR-SCH-01: Support multiple schedules per project, linked to a master schedule.

- FR-SCH-02: Import and export schedules in Microsoft Project and Primavera P6 formats, and create schedules in-app.

- FR-SCH-03: Support task dependencies, critical path calculation and baseline versus actual tracking.

- FR-SCH-04: Assign activities to people and create linked tasks and reminders.

- FR-SCH-05: Allow progress updates and schedule changes from the mobile app.

- FR-SCH-06: Provide Gantt and list views with delay indicators.

- FR-SCH-07: Support custom workflows on activities (for example, approval before activity closure).

- FR-SCH-08: Build a unified schedule from Day 0 spanning identification, documentation, design, procurement and construction phases in one view.

- FR-SCH-09: Support a full WBS and tag each activity to a responsible stakeholder (internal team, client, vendor or consultant).

- FR-SCH-10: Show planned versus actual progress per activity in real time, driven by site updates.

- FR-SCH-11 (roadmap): Two-way sync with Navisworks schedules (see FR-BIM-04).

#### 4.3 Design management (FR-DES)

- FR-DES-01: Store design files in a multi-level folder structure with version control.

- FR-DES-02: Provide an in-browser and in-app viewer for common formats (PDF, images, DWG preview, office documents) with a markup tool and pin comments.

- FR-DES-03: Support design approval workflows with version-wise status.

- FR-DES-04: Share design files with vendors and attach them to orders.

- FR-DES-05: Notify affected vendors automatically when a design they rely on changes.

- FR-DES-06: Provide one hub for design submissions, reviews and approvals, with the latest approved version clearly flagged.

- FR-DES-07: Support RFIs and clarification threads tied to a specific document and version, with status tracking so nothing is lost in email or chat.

#### 4.4 BOQ and change orders (FR-BOQ)

- FR-BOQ-01: Create a BOQ by picking from the element library, importing from Excel, or building it from rate contracts.

- FR-BOQ-02: Track client confirmation per scope item.

- FR-BOQ-03: Set budget guardrails per BOQ element and flag items showing margin bleed (item-level P&L).

- FR-BOQ-04: Link orders, installed progress and snags to BOQ items.

- FR-BOQ-05: Track scope changes with approval workflows and keep a full change history for every item.

- FR-BOQ-06: Generate scope-change documents for the client automatically.

- FR-BOQ-07: Manage client POs and client invoices.

- FR-BOQ-08: Provide client logins to review progress and give approvals.

- FR-BOQ-09: Support custom tabs (user-defined structured tables) for information that does not fit standard BOQ fields.

- FR-BOQ-10: Support customisable client proposal templates.

- FR-BOQ-11: Treat the BOQ as the single source of truth: every order, invoice and progress update links to a BOQ line item.

- FR-BOQ-12: Group BOQ items into packages that can be sent for RFQ, ordered, invoiced and tracked.

- FR-BOQ-13: Require formal approval of scope revisions before procurement can act on them (see Section 4.8).

#### 4.5 Daily progress report (FR-DPR)

- FR-DPR-01: Let site users record progress from mobile: BOQ quantities installed, activities progressed, material movement, blockers and photographs.

- FR-DPR-02: Combine updates from multiple stakeholders into a single report, exportable as PDF.

- FR-DPR-03: Support site viewpoints that auto-compare photographs of the same area over time.

- FR-DPR-04: Manage subscribers and auto-send the report to WhatsApp groups and email lists on a schedule.

- FR-DPR-05: Allow configuration of report template, sections and visualisations.

- FR-DPR-06: Auto-generate the DPR from site team inputs, with no manual formatting.

- FR-DPR-07: Auto-distribute the DPR at the end of each day to all configured internal and external stakeholders.

#### 4.6 Site services, surveys and checklists (FR-SRV)

- FR-SRV-01: Provide configurable survey and checklist templates by project type.

- FR-SRV-02: Support checklist types for HSE, quality, site measurement and technical diligence.

- FR-SRV-03: Allow assignment of a survey or checklist as a task to field staff.

- FR-SRV-04: Support collaboration comments on survey documents.

- FR-SRV-05: Export reports to PDF and PPT using the organisation's template.

- FR-SRV-06: Support checklist-based activities across the project lifecycle: site audits, quality inspections, compliance checks and formal handovers.

- FR-SRV-07: Require assignment, completion tracking and a full sign-off trail for every checklist.

#### 4.7 Snag management and quality control (FR-SNG)

- FR-SNG-01: Capture snags from mobile with photo, location, category and severity.

- FR-SNG-02: Assign snags to an internal team member or a vendor, with committed closure dates and status tracking.

- FR-SNG-03: Support two snag levels: client-facing and internal.

- FR-SNG-04: Let vendors submit resolution proof, followed by verification and marking as resolved.

- FR-SNG-05: Import and export snag lists in Excel, PDF and PPT, with customisable report templates.

- FR-SNG-06: Raise quality, execution or maintenance snags against any vendor or activity.

- FR-SNG-07: Map each snag to the vendor's original scope and package so responsibility is clear from the start.

- FR-SNG-08: Give clients direct access to raise and track snags.

- FR-SNG-09: Compute rework debits automatically against the vendor's contract value and raise a debit note after approval.

#### 4.8 Change order management (FR-CO)

- FR-CO-01: Capture any variation to the original scope as a formal change order request, with description, affected BOQ items, quantity and rate impact, and supporting documents.

- FR-CO-02: Route each request through a configurable approval chain (internal, and client where required).

- FR-CO-03: Update the BOQ and release procurement only after the change order is ratified; block procurement against unapproved scope.

- FR-CO-04: Show the cost impact of each change order and the cumulative impact per project.

- FR-CO-05: Keep a complete audit trail of every change order with approvers, timestamps and cost impact.

- FR-CO-06: Generate client documentation for each change order automatically (see FR-BOQ-06).

#### 4.9 Proposal workflow (FR-PRP)

- FR-PRP-01: Generate a client-ready proposal in one click from a BOQ or an existing rate contract, with pricing always in sync with its source.

- FR-PRP-02: Route every proposal through an internal approval hierarchy before it reaches the client.

- FR-PRP-03: Record client approval as a single action; on approval the proposal moves forward automatically.

- FR-PRP-04: Provide client view controls, set section by section: hide part items, mask lower BOQ levels (for example, show only Flat or Floor) and toggle discount columns.

- FR-PRP-05: Lock rate and quantity fields automatically once a proposal is sent for approval.

- FR-PRP-06: Route any later change through a Change Request or Cancellation Request on the specific item; silent backend edits are not allowed.

- FR-PRP-07: Show the full lifecycle of each proposal line (requested, confirmed, change requested, cancelled) with a timestamped audit trail across revisions and negotiation rounds.

- FR-PRP-08: Allow a client-confirmed line item to be converted into a full assembly later while its confirmed client rate stays locked (see FR-BOM-09).

#### 4.10 BIM model viewing (FR-BIM)

- FR-BIM-01: Open Revit files inside the system with rotate, layer and explode controls and per-element properties (length, breadth, height, material), with no separate viewer needed on site.

- FR-BIM-02: Support comments and markup on design PDFs inside the system (see FR-DES-02).

- FR-BIM-03 (roadmap): Extract quantities from a BIM or Navisworks model and generate a BOQ in one click.

- FR-BIM-04 (roadmap): Two-way link between Navisworks and the project schedule, so changes in either flow into the other.

### 5. Procurement and Finance Requirements

#### 5.1 Rate contracts (FR-RC)

- FR-RC-01: Create supplier rate contracts linked to catalogue elements with validity dates.

- FR-RC-02: Alert on expiry and support renewal.

- FR-RC-03: Import contract rates into a vendor order in one click.

- FR-RC-04: Lock negotiated rates to the element master so every later order and RFQ applies them automatically, with no renegotiation per project.

- FR-RC-05: Feed contract rates into BOQ pricing and RFQ benchmarking.

#### 5.2 Purchase requests (FR-PR)

- FR-PR-01: Allow site users to raise purchase requests from mobile.

- FR-PR-02: Support multi-level approval, then conversion of an approved PR into one or more POs.

- FR-PR-03: Track fulfilment status of each PR line.

- FR-PR-04: Tag each request to the relevant activity and BOQ package.

- FR-PR-05: Route requests through a configured approval chain before procurement can act, and optionally block orders raised without an approved request.

#### 5.3 Vendor orders and invoices (FR-VO)

- FR-VO-01: Create orders by Excel upload or by importing items from a BOQ, the library or another project.

- FR-VO-02: Support order types (materials, services, fast-track and custom types).

- FR-VO-03: Support item-level and lump-sum discounts, and tax at item and order level with country-specific configuration.

- FR-VO-04: Configure payment milestones and terms of engagement per order.

- FR-VO-05: Generate PO documents from configurable templates and email them to suppliers automatically.

- FR-VO-06: Run rule-based approval hierarchies on orders, invoices, payment requests and expense reimbursements.

- FR-VO-07: Manage vendor scope modifications and debit notes.

- FR-VO-08: Capture supplier running bills and final bills with approval workflows.

- FR-VO-09: Provide supplier logins to upload documents and compliance records, view orders and request modifications.

- FR-VO-10: Maintain vendor KYC, blacklists and a consolidated vendor ledger.

- FR-VO-11: Support multiple billing entities for tax compliance.

- FR-VO-12: Attach design files to orders to automate design coordination.

- FR-VO-13: Support reverse bidding and RFQ flows through the RFQ module (see Section 5.8).

- FR-VO-14: Issue vendor work orders directly against finalised BOQ packages.

- FR-VO-15: Manage the full order lifecycle: issuance, invoice submission, invoice aging, payment terms and release.

- FR-VO-16: Keep every order, invoice and payment traceable to its BOQ package and scope.

- FR-VO-17: Match each invoice against its order and GRN (see FR-MRG-03).

#### 5.4 Materials management (FR-MM)

- FR-MM-01: Record GRNs against vendor orders, ad hoc purchases and site expenses.

- FR-MM-02: Track site store inventory and stock consumption.

- FR-MM-03: Support inter-site material transfers and issuing material to suppliers.

- FR-MM-04: Support regional and central warehouses for multi-node inventory.

#### 5.5 Bill of materials (FR-BOM)

- FR-BOM-01: Define standard assembly items in the library, with multi-level breakdowns and formulae that break an element into materials, labour and overheads.

- FR-BOM-02: Break BOQ scope items into material requirements and aggregate requirements across items and projects.

- FR-BOM-03: Support client rate analysis and cost estimation from material breakdowns.

- FR-BOM-04: Release vendor orders directly from aggregated requirements.

- FR-BOM-05: Provide scope-item-level P&L.

- FR-BOM-06: Link components (cement, steel, labour and so on) to every assembly that uses them, so updating one component recalculates all linked assemblies across the project.

- FR-BOM-07: Support multi-level assemblies of any depth, with detection of circular references.

- FR-BOM-08: Carry two rates on every part item, a budget rate (cost to the business) and a client rate (quoted to the client), and roll up true margin at item and assembly level.

- FR-BOM-09: Allow a client-confirmed line item to be converted into an assembly after the fact; part-item detail can be added without changing the confirmed client rate.

#### 5.6 Installed progress tracking (FR-IPT)

- FR-IPT-01: Configure item types and progress methods (quantity, percentage or milestones).

- FR-IPT-02: Record installed progress from mobile, with safeguards against over-reporting (for example, caps at BOQ quantity and approval for exceptions).

- FR-IPT-03: Compare installed progress against invoicing and collection per project.

- FR-IPT-04: Support custom triggers and alerts based on progress.

- FR-IPT-05: Record material receipts (GRN) and installed quantities against each BOQ package from mobile.

- FR-IPT-06: Show installed progress against total orders released and overall project budget in real time.

- FR-IPT-07: Track installed value per package or BOQ line, giving a live cost-to-completion figure based on site reality rather than invoice bookings.

- FR-IPT-08: Provide installed value as an input to cash flow forecasts and billing.

#### 5.7 Site expense tracking (FR-EXP)

- FR-EXP-01: Allow expense requests from mobile with preset categories and receipt capture.

- FR-EXP-02: Support approval by role and amount.

- FR-EXP-03: Support GRN creation from an expense so purchased materials enter inventory.

- FR-EXP-04: Maintain a ledger per individual across projects, with reimbursement tracking.

- FR-EXP-05: Tag each expense to the correct project and cost head.

- FR-EXP-06: Give management a real-time view of unplanned spend so project P&L stays accurate at month close.

#### 5.8 RFQ management (FR-RFQ)

- FR-RFQ-01: Float RFQs against prepared BOQ packages to multiple vendors at once.

- FR-RFQ-02: Let vendors respond inside the platform through their logins, with submission deadlines and clarification questions.

- FR-RFQ-03: Compile responses automatically into a side-by-side comparison matrix, benchmarked against rate contracts and budget rates.

- FR-RFQ-04: Support negotiation rounds, award by package and onboarding of the awarded vendor (KYC and order issuance) in one workflow.

- FR-RFQ-05: Convert an awarded RFQ into a vendor order.

- FR-RFQ-06 (later phase): Support AI-assisted quote comparison and reverse bidding.

#### 5.9 Margin leakage guardrails (FR-MRG)

- FR-MRG-01: Cap procurement at BOM quantity; block, or require approval for, orders that exceed it.

- FR-MRG-02: Require a ratified change order before the BOQ changes (see FR-CO-03).

- FR-MRG-03: Perform three-way bill matching and flag vendor invoices that exceed what was ordered or received.

- FR-MRG-04: Calculate true margin at mobilisation: before a project starts, use the BOM to compute the real thumb-rule cost (material, labour and overheads) and the margin against the contract value.

- FR-MRG-05: Show margin at item, assembly, package and project level, with alerts when it falls below configurable thresholds.

#### 5.10 Procurement traceability (FR-TRC)

- FR-TRC-01: Link every purchase request, RFQ, vendor order, invoice and site GRN to the BOM it came from.

- FR-TRC-02: Let a user trace any material movement end to end, from BOQ to site stock and back (PR, RFQ, order, invoice, GRN).

- FR-TRC-03: Provide a traceability view per BOQ item and per package.

### 6. Intelligence, Analytics and Integration Requirements

#### 6.1 AI co-pilot (FR-AI)

- FR-AI-01: Provide a chat interface answering prompts about project, cost and schedule data, such as margin leakage and time lags.

- FR-AI-02: Respect user permissions, so answers include only data the user may access.

- FR-AI-03: Retrieve context through RAG over a semantic layer built on platform data and product documentation.

- FR-AI-04: Return tables and charts, allow export to Excel and allow charts to be subscribed to.

- FR-AI-05: Store chat history per user.

- FR-AI-06: Guide users on how to use the platform and recommend best practices.

- FR-AI-07: Show the data sources or records used for each answer and never perform write actions without user confirmation.

- FR-AI-08: Follow up proactively on delays and flag risks through the AI agents described in FR-AI-09 to FR-AI-12.

- FR-AI-09: Run AI agents that monitor projects continuously and surface live insights across the portfolio on P&L, cash flow, vendor performance, finance ledgers, payables, receivables and material inventory.

- FR-AI-10: Trigger alerts automatically when configured thresholds are breached or actions are overdue.

- FR-AI-11: Make insights available at any time so that no manual MIS or month-end wait is needed.

- FR-AI-12: Limit agents to the permissions of the user they report to, and show the data behind each insight.

#### 6.2 Analytics (FR-ANL)

- FR-ANL-01: Ship at least 50 preconfigured dashboards across modules.

- FR-ANL-02: Allow users to build custom dashboards and reports.

- FR-ANL-03: Allow scheduled MIS report subscriptions by email or WhatsApp.

#### 6.3 Integrations (FR-INT)

- FR-INT-01: Provide standard push and pull integration of POs, invoices, payments and expenses with accounting and ERP systems (Tally, SAP, Oracle, Microsoft Dynamics, Zoho, Odoo, Microsoft Business Central and others).

- FR-INT-02: Provide a documented REST API with webhooks for all core entities.

- FR-INT-03: Support bespoke integrations of SKUs, inventory and GRN records on a per-customer basis.

- FR-INT-04: Log all sync runs with success or failure details and support retry.

- FR-INT-05: Sync vendor orders and invoices approved in the system to the ERP automatically (SAP, Tally, Oracle and Microsoft Dynamics at minimum), with no duplicate entry.

- FR-INT-06: Let site teams work in the platform and finance in the ERP, with reconciliation reports that show any mismatch.

### 7. External Interface Requirements

- User interfaces: responsive web app; native or cross-platform mobile app with offline mode; client and vendor portals with simplified views.

- Hardware: device camera, GPS and file storage on mobile.

- Software: WhatsApp Business API, email (SMTP or API), LLM API, ERP and accounting APIs, file conversion and preview services.

- Communications: HTTPS and TLS 1.2 or higher for all traffic; webhooks signed with a shared secret.

- Import and export formats: Excel, CSV, PDF, PPT, Microsoft Project XML and P6 XER.

### 8. Non-Functional Requirements

#### 8.1 Performance

- NFR-PERF-01: Standard pages load in under 3 seconds on a 4G connection for typical project sizes.

- NFR-PERF-02: A BOQ of 10,000 lines must load, filter and edit without noticeable lag.

- NFR-PERF-03: AI co-pilot responses begin streaming within 5 seconds.

- NFR-PERF-04: Open a typical Revit model in the browser viewer within 30 seconds (target, to be validated with sample models).

#### 8.2 Availability and reliability

- NFR-REL-01: 99.5% monthly uptime target.

- NFR-REL-02: Daily backups with point-in-time recovery, with target RPO of 1 hour and RTO of 4 hours.

- NFR-REL-03: The mobile app queues field updates offline and syncs with conflict handling.

#### 8.3 Security and privacy

- NFR-SEC-01: Encrypt data at rest and in transit.

- NFR-SEC-02: Enforce role-based access on every API endpoint, tested with automated checks.

- NFR-SEC-03: Isolate tenants at the data layer.

- NFR-SEC-04: Do not use customer data to train third-party models, and mask sensitive fields sent to LLM providers where possible.

- NFR-SEC-05: Comply with applicable data protection law (India's DPDP Act as the initial reference) and support data export and deletion requests.

- NFR-SEC-06: Conduct periodic vulnerability scanning and penetration testing.

- NFR-SEC-07: Keep audit records for proposals, change orders and approvals append-only, so users cannot edit or delete history.

#### 8.4 Scalability

- NFR-SCAL-01: Scale horizontally to support at least 500 organisations and 50,000 users in the first two years.

- NFR-SCAL-02: Store files in object storage with a fair-use policy per organisation.

#### 8.5 Usability

- NFR-USE-01: A site engineer should be able to log progress, a snag or an expense in under one minute on mobile.

- NFR-USE-02: Provide starter templates and defaults so a new organisation can be productive with minimal setup.

- NFR-USE-03: Support English at launch, with a localisation framework for additional languages.

#### 8.6 Maintainability

- NFR-MNT-01: Modular architecture with a documented API and automated test coverage targets (unit 70%+ on core domain logic).

- NFR-MNT-02: CI/CD pipeline with staging environment and feature flags.

### 9. Data Requirements

#### 9.1 Key entities

Organisation, User, Role, Team, Project, Lead, Quotation, Schedule, Activity, DesignFile, DesignVersion, Element, Assembly, BOQ, BOQItem, ChangeOrder, DPR, Survey, Checklist, Snag, RateContract, PurchaseRequest, Order, OrderItem, Invoice, PaymentRequest, Vendor, Client, Warehouse, StockLedgerEntry, GRN, InstalledProgressEntry, Expense, Task, Comment, ApprovalWorkflow, ApprovalInstance, Notification, Dashboard, ChatSession, IntegrationConfig, AuditLog.

Added in v0.2: Package, Assembly, AssemblyComponent, BudgetRate, ClientRate, RFQ, RFQResponse, Proposal, ProposalItem, ChangeRequest, CancellationRequest, DebitNote, BIMModel, TraceabilityLink, AgentAlert.

#### 9.2 Key relationships

- Project has one BOQ; BOQItem references an Element and may reference an Assembly.

- Order items, installed progress entries, snags and change orders reference BOQItems.

- Orders may originate from PRs, BOQ items, rate contracts or the library.

- Invoices reference Orders; payments reference Invoices.

- Tasks and Comments can attach to any entity through a generic reference.

- BOQ items are grouped into packages; RFQs, orders, GRNs and installed progress reference a package.

- An assembly has components (other assemblies or part items); each part item carries a budget rate and a client rate.

- A proposal is generated from a BOQ or a rate contract; proposal items keep a status history and change only through change or cancellation requests.

- An awarded RFQ response creates an order; traceability links tie each order, invoice and GRN back to the BOM.

#### 9.3 Data retention

Project and financial records are retained for the life of the customer account plus a configurable retention period (default 8 years for financial records, subject to legal advice).

### 10. Release Plan (Suggested)

| Phase | Content |
| --- | --- |
| MVP | Core platform, element library, BOQ, schedule (basic), DPR, snags, task manager, approvals, mobile app with offline, basic analytics |
| Phase 2 | Purchase requests, RFQ management, vendor orders and invoices, rate contracts, change orders, site expenses, materials management, vendor and client portals, Tally and Zoho integrations |
| Phase 3 | CRM, design management with markup, surveys, installed progress vs invoicing, multi-level bill of materials with margin guardrails and three-way matching, proposal workflow 2.0, Revit model viewer, AI co-pilot and agents, 50+ dashboards |
| Phase 4 | Enterprise integrations (SAP, Oracle, Microsoft Dynamics, Business Central), rule-based automations, BIM-to-BOQ, Navisworks schedule sync, labour KYC and attendance, equipment management, inter-org collaboration |

### 11. Open Questions and Risks

1. Target market and tax regime beyond India: which countries and currencies at launch?

1. Build or buy for the design file viewer (DWG support is costly) and for the Gantt component.

1. Which ERP integration should be first, and will it be built in-house or through an integration platform?

1. Pricing and licensing model (per user per year, or tiered by project volume) affects metering and plan-based feature flags.

1. WhatsApp template approval timelines and per-message costs.

1. LLM provider choice, data privacy commitments and cost control for the AI co-pilot.

1. Team size and timeline: the full scope is large, so strict MVP discipline is essential.

1. Legal: this SRS is based on a competitor's public feature list. Use original naming, UI, content and code, and take legal advice on intellectual property before launch.

Further questions raised by the product feature guide:

- Which approach fits the Revit viewer best (own build or a licensed viewer service), and what does it cost?

- How are packages defined (by trade, by area or both), and who can restructure them once orders exist?

- Should the BOM quantity cap block orders or only warn?

- Do AI agents run on a schedule or on events, and how are model costs controlled?

### 12. Acceptance Criteria (High Level)

- Every functional requirement has at least one test case traced to its ID.

- A pilot customer can run one real project end to end: BOQ, order, GRN, installed progress, invoice and DPR.

- All Phase-level exit criteria for security (NFR-SEC) and performance (NFR-PERF) are met before release.

### Appendix A: Requirement ID Prefixes

CORE, APR, TASK, LIB, NOTIF, CRM, SCH, DES, BOQ, CO, PRP, BIM, DPR, SRV, SNG, RC, PR, VO, RFQ, MM, BOM, MRG, TRC, IPT, EXP, AI, ANL, INT. Non-functional prefixes: PERF, REL, SEC, SCAL, USE, MNT.

### Appendix B: Revision History

| Version | Date | Change |
| --- | --- | --- |
| 0.1 | 3 December 2026 | Initial draft from the pricing and plans document |
| 0.2 | 3 December 2026 | Added change orders, proposal workflow, BIM, RFQ, margin guardrails, traceability, multi-level BOM, AI agents and further detail from the product feature guide |

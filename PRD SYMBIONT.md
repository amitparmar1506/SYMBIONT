# Symbiont Foundation — Product Requirements Document

| **Document ID** | SF-PRD-001 |
| :--- | :--- |
| **Product** | Symbiont Foundation |
| **Document Version** | 1.0.0 |
| **Status** | Approved — Baseline for Engineering Execution |
| **Owner** | Chief Product Officer |
| **Classification** | Internal / Controlled Distribution |
| **Traceability** | SF-ARCH-001 (Foundation Architecture) · SF-DB-001 (Database Architecture) · SF-API-001 (API Architecture) · SF-PLUGIN-001 (Plugin Architecture) · SF-DESIGN-001 (Design System) · SF-ENG-001 (Engineering Manual) · SF-QA-001 (QA Strategy) · SF-REL-001 (Version Policy) |
| **Standard Alignment** | ISO/IEC/IEEE 29148:2018 (Requirements Engineering) |

---

## How to Read This Document

This PRD is the **single source of truth** for Symbiont Foundation. Every requirement carries a unique, traceable identifier (`PRD-<MODULE>-<NUMBER>`), a MoSCoW priority, an explicit business rationale, and a reference to the architectural document that governs its implementation. Engineers should treat any code that contradicts this document as a defect in either the code or the document — never as a rounding error to be silently resolved. Where this PRD is silent, the Engineering Manual (SF-ENG-001) and QA Strategy (SF-QA-001) govern implementation and verification detail respectively.

**Terminology inherited from the Symbiont Engineering Handbook** (used consistently throughout):

| Term | Meaning |
|---|---|
| **Foundation** | The Symbiont Foundation product itself — the base platform every Symbiont product is built on. |
| **Module** | A first-class, independently testable unit of Foundation functionality (e.g., Auth Module, Billing Module). |
| **Plugin** | A packaged extension registered against the Plugin Architecture that extends or overrides Foundation behavior without forking core code. |
| **Bounded Context** | A domain boundary within Foundation's service architecture, per SF-ARCH-001. |
| **Tenant** | An Organization-scoped isolation unit within the multi-tenant data model, per SF-DB-001. |
| **Surface** | Any user-facing entry point: Web App, CLI, Admin Console, Public API, Webhooks. |
| **Core** | The non-optional, always-loaded subset of Foundation (Auth, Org, Data layer, API Gateway). |
| **Extension Point** | A defined hook in Core where Plugins may attach behavior (per SF-PLUGIN-001). |

---

# 1. Executive Summary

## 1.1 Mission

**To eliminate the first six months of every serious software product's life.**

Symbiont Foundation exists so that a competent engineering team never again spends a fiscal quarter reimplementing authentication, multi-tenancy, billing scaffolding, RBAC, audit logging, and admin tooling before they can start building the product they were actually funded to build.

## 1.2 Vision

Within five years, Symbiont Foundation becomes the default substrate on which the majority of new B2B and B2B2C software products are built — in the way that Stripe became the default substrate for payments and Vercel became the default substrate for frontend deployment. Every vertical Symbiont product (CRM, Commerce, ERP, Healthcare, LMS, and beyond — see Section 21) is proof-by-construction that the Foundation is sufficient to build production-grade software without re-litigating architecture.

## 1.3 Problem Statement

Every software company — regardless of size — re-solves an near-identical set of problems before it can ship its first differentiated feature:

1. **Identity is treated as a feature, not infrastructure.** Teams build auth as a v1 sprint task, then spend 18 months hardening it under production load and security audit pressure.
2. **Multi-tenancy is bolted on, not designed in.** Products designed single-tenant require a rewrite to sell to enterprise customers who demand data isolation, SSO, and org-level administration.
3. **Plugin-less architectures calcify.** Monolithic codebases without an extension model force every customization into the core codebase, degrading maintainability release over release.
4. **Enterprise readiness is retrofitted under duress.** RBAC, audit logs, SSO/SAML, data residency, and compliance controls are typically added only after a lost enterprise deal makes the cost of *not* having them visible.
5. **Fragmented tooling increases cognitive load.** Teams assemble 15–20 SaaS/OSS tools (auth provider, ORM, admin panel, feature flags, billing, logging) that were never designed to interoperate, producing integration debt that compounds with every dependency upgrade.

The market does not lack starter templates. It lacks a **foundation** — an opinionated, modular, production-grade base with the architectural discipline of a Series-C engineering org, available from day one to a two-person team.

## 1.4 Market Opportunity

- The global low-code/application-platform market is projected to exceed **$65B by 2027** (source: industry analyst consensus, Gartner/IDC composite), but the addressable segment for Symbiont Foundation is narrower and more defensible: **professional software teams who write code**, not citizen developers.
- The "developer infrastructure" category (Vercel, Supabase, Clerk, Retool, Stripe, PlanetScale) has demonstrated that **infrastructure-as-product** commands premium, durable revenue because it is deeply embedded and expensive to rip out.
- No incumbent currently offers a **unified, modular, self-hostable Foundation** spanning identity, multi-tenancy, plugin architecture, billing-readiness, and admin tooling as a single coherent product. Competitors solve narrow slices (Clerk = auth only; Retool = internal tools only; Supabase = data layer only).
- Symbiont Foundation's plugin architecture creates a **platform flywheel**: every vertical product built on it (Section 21) both validates and extends the Foundation, compounding its defensibility.

## 1.5 Business Objectives

| ID | Objective | Target | Horizon |
|---|---|---|---|
| BIZ-01 | Establish Foundation as the base layer for all Symbiont vertical products | 100% of vertical products built on Foundation Core | Year 1 |
| BIZ-02 | Achieve external developer adoption | 10,000 registered Foundation projects | Year 1 |
| BIZ-03 | Convert self-serve users into paid Professional/Enterprise tiers | 8% free-to-paid conversion | Year 2 |
| BIZ-04 | Land enterprise logos requiring compliance-grade features | 25 Enterprise contracts (>$50K ACV) | Year 2 |
| BIZ-05 | Establish plugin marketplace as secondary revenue stream | 200 published plugins, revenue-share model live | Year 2 |
| BIZ-06 | Reduce average customer time-to-first-production-deploy | < 5 business days | Year 1 |

## 1.6 Success Criteria

Symbiont Foundation is successful if, twelve months post-GA:

1. A new team can go from `symbiont init` to a production-deployed, multi-tenant, RBAC-secured application in **under one week**.
2. At least **three** internal Symbiont vertical products (Section 21) ship on top of Foundation without forking Core.
3. Enterprise customers can pass **SOC 2 Type I** evidentiary review using Foundation's built-in audit logging and access controls with no custom instrumentation.
4. Foundation's plugin architecture supports **at least 20 first-party plugins** and a functioning third-party submission pipeline.
5. NPS among Professional/Enterprise customers exceeds **45**.

## 1.7 Strategic Importance

Symbiont Foundation is not a product line item — it is the **load-bearing wall of the entire Symbiont corporate strategy**. Every commitment made in Section 21 (CRM, Commerce, ERP, Healthcare, Research, LMS, Booking, Inventory, Cloud, Studio, CLI, AI) is contingent on Foundation being architected correctly on the first attempt. A architectural compromise made here is a tax paid by every future Symbiont product, forever. This PRD is written under that constraint.

## 1.8 Long-Term Vision

By Year 3, Symbiont Foundation should function as an **operating system for B2B software**: Core provides identity, tenancy, and governance; the Plugin Marketplace provides vertical capability; the CLI and Studio provide the authoring experience; and Symbiont Cloud provides the managed runtime. A developer's choice to build "on Symbiont" should carry the same category-defining weight that "build on AWS" or "build on Stripe" carries today.

---

# 2. Product Overview

## 2.1 Product Description

Symbiont Foundation is a modular, production-grade application foundation comprising:

- A **Core** runtime providing Authentication, Authorization, Organizations, Teams, Projects, Billing-ready data models, Notifications, Settings, Logging, Monitoring, and File storage.
- A **Plugin Architecture** (per SF-PLUGIN-001) allowing capability to be added, replaced, or extended without modifying Core.
- A **Design System** (per SF-DESIGN-001) providing a consistent, accessible, themeable component library shared across every Symbiont surface.
- A **CLI** for project scaffolding, plugin management, environment orchestration, and release operations.
- An **Admin Console** for organization-level and platform-level administration.
- A **Public API** and **Webhook system** conforming to SF-API-001, enabling headless and integration-first usage.

Foundation ships as both a **self-hosted distribution** (open-core license) and a **managed offering** (Symbiont Cloud, Section 21), enabling customers to choose their operational posture without switching architectures.

## 2.2 Core Philosophy

1. **Modular over monolithic.** Every capability is a Module with a defined boundary (SF-ARCH-001, Bounded Contexts). Modules can be disabled without destabilizing Core.
2. **Convention over configuration, escape hatches everywhere.** Sensible opinionated defaults reduce decision fatigue; every default is overridable via the Plugin Architecture.
3. **Enterprise-grade from commit one.** RBAC, audit logs, and multi-tenancy are not "enterprise tier" bolt-ons — they exist in the free tier, gated by scale, not by capability.
4. **Boring technology, exceptional execution.** Foundation does not chase novelty; it selects proven, widely-supported technology (per Section 11) and executes it to a standard higher than teams achieve under deadline pressure.
5. **The plugin is a first-class citizen.** Foundation's own first-party modules are built using the same Plugin Architecture available to third parties — there is no "special" internal API. This is validated continuously as an architectural constraint (dogfooding as a QA gate, per SF-QA-001 §3).

## 2.3 Target Audience

- Solo developers and indie hackers building SaaS products.
- Freelancers and agencies delivering client applications repeatedly under time pressure.
- Startup founding engineering teams (pre-seed to Series B).
- Small-to-medium enterprises modernizing legacy internal tooling.
- Enterprise platform teams building internal developer platforms (IDPs) who need a governed base layer.
- Technical architects evaluating build-vs-buy for foundational infrastructure.

## 2.4 Ideal Customer Profiles (ICPs)

| ICP | Profile | Why Foundation Wins |
|---|---|---|
| **ICP-1: Seed-stage SaaS startup** | 2–8 engineers, first product, needs to ship fast and sell to enterprise within 12 months | Skips 3–6 months of infra work; multi-tenancy and RBAC exist from day one |
| **ICP-2: Digital agency** | Builds 5–20 client applications/year, needs repeatable delivery | Foundation becomes the agency's internal starter kit, cutting delivery time 40%+ |
| **ICP-3: Enterprise platform team** | Central platform team supporting 10+ internal product teams | Foundation becomes the sanctioned internal developer platform; plugin model enables governed customization |
| **ICP-4: Regulated-industry ISV** | Healthcare, fintech, legal software vendors | Built-in audit logging, RBAC, and data isolation reduce compliance lead time |

## 2.5 Primary Use Cases

1. Bootstrap a new B2B SaaS product with multi-tenant auth, billing scaffolding, and admin tooling pre-wired.
2. Replace a fragmented stack of point solutions (Auth0/Clerk + Retool + custom RBAC) with one coherent foundation.
3. Stand up an internal developer platform for an enterprise, governed centrally, extended per-team via plugins.
4. Serve as the base layer for Symbiont's own vertical product suite (Section 21).
5. Rapidly deliver client engagements for agencies without re-architecting per project.

## 2.6 Business Value

- **Time-to-market compression:** Measured reduction of 3–6 engineering-months per net-new product.
- **Reduced total cost of ownership:** Consolidates 6–10 point-solution subscriptions into one platform spend.
- **Deal velocity:** Enterprise-grade features present from day one remove late-stage procurement blockers.

## 2.7 Developer Value

- One mental model across auth, data, plugins, and UI — no context-switching between disjoint SDKs.
- CLI-first workflow consistent with modern developer expectations (`symbiont` verbs mirror `git`/`docker` ergonomics).
- Strong typing and generated SDKs (per SF-API-001) eliminate an entire class of integration bugs.

## 2.8 Enterprise Value

- SSO/SAML, audit logs, and granular RBAC reduce security review cycles from months to weeks.
- Self-hosted deployment model satisfies data residency and regulatory constraints.
- Governance controls (Section 8, Administration module) give central IT confidence to sanction Foundation as an approved platform.

## 2.9 Competitive Positioning

Symbiont Foundation is positioned as **the only unified foundation spanning identity, tenancy, plugin architecture, and admin tooling**, in contrast to point solutions that require manual integration (see Section 4.3 for full comparison).

## 2.10 Why This Product Exists

Because the Symbiont Foundation team has personally rebuilt "auth + orgs + teams + RBAC + admin panel" more than a dozen times across a combined 25+ years of engineering leadership at companies where this exact problem was solved, thrown away, and re-solved by the next team. Symbiont Foundation is the institutional memory of that repeated cost, made reusable.

---

# 3. Product Goals

## 3.1 Primary Goals

- **G1:** Deliver a Core that is production-deployable with zero custom code for Auth, Org, Team, RBAC, and Admin needs.
- **G2:** Deliver a Plugin Architecture stable enough that first-party and third-party plugins share one API surface (no privileged internal APIs).
- **G3:** Achieve sub-week onboarding: idea → authenticated, multi-tenant, deployed application.
- **G4:** Establish billing-ready data models (Section 8.13) so commerce logic (Stripe, usage metering) can be layered without schema migration pain.

## 3.2 Secondary Goals

- **G5:** Ship a CLI on par ergonomically with best-in-class developer tools (Vercel CLI, Supabase CLI, GitHub CLI).
- **G6:** Ship an Admin Console usable by non-engineering operations staff without engineering support.
- **G7:** Establish a plugin marketplace with a moderation and revenue-share pipeline.

## 3.3 Stretch Goals

- **G8:** AI-assisted scaffolding (`symbiont generate`) that produces plugin skeletons from natural-language description, feeding into Symbiont AI (Section 21).
- **G9:** Visual, low-code plugin composition via Symbiont Studio (Section 21) for non-engineering customization.

## 3.4 Non-Goals

Explicitly out of scope for Symbiont Foundation v1–v2 (see Section 7.2 for full detail):

- Foundation is **not** a no-code/citizen-developer builder. It is a code-first foundation for engineering teams.
- Foundation does **not** ship vertical business logic (CRM pipelines, inventory logic, LMS grading) — that is the responsibility of vertical products built atop it (Section 21).
- Foundation does **not** provide a general-purpose workflow/BPMN engine in v1.

## 3.5 Future Vision

Long-term, Foundation's plugin marketplace and Studio visual composition layer converge such that a business analyst can compose a vertical application from certified plugins while engineers retain full code-level control where needed — a "progressive disclosure of complexity" model consistent with the Design System's UX principles (Section 10.1).

---

# 4. Market Analysis

## 4.1 Current Market

The market is fragmented across four adjacent categories, none of which fully overlaps with Foundation's scope:

| Category | Representative Players | Overlap with Foundation |
|---|---|---|
| Auth-as-a-Service | Clerk, Auth0, WorkOS, Supabase Auth | Partial (Auth module only) |
| Internal Tool Builders | Retool, Appsmith, Budibase | Partial (Admin Console only) |
| Backend-as-a-Service | Supabase, Firebase, Appwrite | Partial (Data layer, Files) |
| SaaS Boilerplates/Starters | ShipFast, SaaS Pegasus, create-t3-app | Adjacent, but not modular/enterprise-grade |

## 4.2 Competitor Analysis

### 4.2.1 Clerk / WorkOS (Auth-as-a-Service)

**Strengths:** Excellent DX for auth specifically; strong SSO/SAML support; fast integration.
**Weaknesses:** No multi-tenancy data model beyond auth; no plugin architecture; no admin console beyond auth management; becomes one of several disconnected vendors in the stack.

### 4.2.2 Retool (Internal Tools)

**Strengths:** Fast internal admin UI construction; large component library.
**Weaknesses:** Not a foundation for customer-facing products; proprietary runtime creates lock-in without portability; no code-ownership model.

### 4.2.3 Supabase (BaaS)

**Strengths:** Strong Postgres-first data layer; generous open-source posture; good DX.
**Weaknesses:** Thin on organization/team/RBAC modeling; no first-class plugin architecture; admin tooling is data-centric, not business-process-centric.

### 4.2.4 SaaS Boilerplates (ShipFast, SaaS Pegasus)

**Strengths:** Cheap, fast to clone, popular with indie hackers.
**Weaknesses:** Single codebase forks (no update path); no plugin model — every customization is a permanent divergence; not enterprise-credible; no formal architecture, QA, or versioning discipline.

## 4.3 Feature Comparison

| Capability | Symbiont Foundation | Clerk/WorkOS | Retool | Supabase | SaaS Boilerplates |
|---|---|---|---|---|---|
| Authentication | ✅ Native | ✅ Native | ⚠️ Basic | ✅ Native | ⚠️ Basic |
| Multi-tenant Org/Team model | ✅ Native | ❌ | ❌ | ⚠️ Manual | ⚠️ Manual |
| RBAC | ✅ Native, granular | ⚠️ Basic roles | ⚠️ App-level only | ⚠️ RLS only | ❌ |
| Plugin Architecture | ✅ First-class | ❌ | ⚠️ Proprietary | ❌ | ❌ |
| Admin Console | ✅ Included | ⚠️ Auth-only | ✅ (is the product) | ⚠️ DB Studio only | ❌ |
| Billing-Ready Models | ✅ Native | ❌ | ❌ | ❌ | ⚠️ Basic Stripe hook |
| Self-Hostable | ✅ | ⚠️ Limited | ⚠️ Enterprise only | ✅ | ✅ |
| Update Path (no fork divergence) | ✅ Versioned Core + Plugins | ✅ | ✅ | ✅ | ❌ |
| Design System | ✅ Shared, themeable | ❌ | ⚠️ Proprietary | ❌ | ⚠️ Varies |

## 4.4 Pricing Analysis

Competitors price primarily on **MAU (monthly active users)** (Clerk, WorkOS, Auth0) or **seats** (Retool). This creates cost unpredictability as customers scale — a well-documented pain point (see G2 crossing $10K/mo auth bills is a common community complaint). Foundation's pricing model (Section 18) deliberately decouples cost from MAU for Core capabilities, charging instead for organizational scale, support tier, and plugin marketplace consumption — directly countering this market pain point.

## 4.5 Market Gap

No incumbent offers **modular, code-owned, plugin-extensible, multi-tenant application infrastructure** as a single coherent product with a genuine update path. The gap is specifically at the intersection of (a) code ownership/self-hostability, (b) enterprise-grade tenancy and RBAC by default, and (c) a real plugin architecture with a marketplace — not a single vendor currently occupies all three.

## 4.6 Differentiators

1. **Unified data model** across Auth, Org, Team, Billing — not bolted-together vendors.
2. **Plugin Architecture with no privileged internal API** — the same extension surface used by Symbiont's own vertical products is available to customers.
3. **Enterprise-by-default posture** (RBAC, audit logs, SSO) unlocked by scale tier, not feature-gated as a separate SKU.
4. **Ecosystem gravity** — Section 21 demonstrates a growing family of vertical products validating the same Foundation, unlike single-purpose competitors.

## 4.7 Opportunities

- Category creation around "application foundation" as distinct from BaaS/Auth-as-a-Service.
- Plugin marketplace as a two-sided revenue engine (Section 18.6).
- Agencies as a distribution channel (repeatable use across client engagements).

## 4.8 Threats

- Well-funded incumbents (Supabase, Clerk) expanding scope into Foundation's territory.
- Open-source clone risk given open-core licensing.
- Platform risk: if Core architecture proves wrong, cost of correction compounds across every vertical product (Section 1.7).

## 4.9 SWOT Analysis

```mermaid
quadrantChart
    title Symbiont Foundation SWOT Positioning
    x-axis Low Impact --> High Impact
    y-axis External --> Internal
    quadrant-1 Strengths
    quadrant-2 Opportunities
    quadrant-3 Threats
    quadrant-4 Weaknesses
    "Unified modular architecture": [0.8, 0.85]
    "Plugin ecosystem gravity": [0.75, 0.6]
    "No category incumbent yet": [0.7, 0.35]
    "Incumbent scope creep": [0.65, 0.15]
    "Open-core clone risk": [0.4, 0.1]
    "Young brand, no case studies yet": [0.55, 0.9]
    "Core architecture risk compounds downstream": [0.9, 0.95]
```

---

# 5. User Personas

Each persona below follows a consistent structure: Goals, Pain Points, Motivations, Buying Decisions, Daily Workflow, Success Metrics.

## 5.1 Solo Developer — "Maya, Indie SaaS Builder"

- **Goals:** Ship a monetizable product solo within weeks; avoid re-learning infra.
- **Pain Points:** No time to build auth/billing/admin from scratch; fragmented tutorials.
- **Motivations:** Speed to revenue; low cognitive overhead.
- **Buying Decisions:** Free tier must be genuinely usable; upgrades on Stripe MRR growth.
- **Daily Workflow:** `symbiont dev`, ships features, checks Dashboard analytics, iterates.
- **Success Metrics:** Time from `symbiont init` to first paying customer.

## 5.2 Freelancer — "Diego, Contract Engineer"

- **Goals:** Deliver client MVPs fast, look credible with polished admin UI.
- **Pain Points:** Clients expect enterprise polish on startup budgets/timelines.
- **Motivations:** Reputation, repeat contracts, hourly efficiency.
- **Buying Decisions:** Per-project licensing predictability.
- **Daily Workflow:** Clones Foundation, themes via Design System tokens, ships client demo within days.
- **Success Metrics:** Client demo readiness time; number of billable hours saved.

## 5.3 Agency — "Northwind Digital"

- **Goals:** Standardize delivery across 15+ concurrent client projects.
- **Pain Points:** Every project reinvents auth/org/RBAC; inconsistent quality across engineers.
- **Motivations:** Margin improvement, junior-engineer enablement via opinionated defaults.
- **Buying Decisions:** Multi-project/agency licensing tier; white-label capability.
- **Daily Workflow:** Internal "Northwind starter" = Foundation + agency plugin bundle.
- **Success Metrics:** Reduced project ramp-up time; consistent QA pass rate across client deliverables.

## 5.4 Startup Founder — "Priya, Technical Co-founder"

- **Goals:** Ship fast, but not paint the company into an architecture corner before Series A due diligence.
- **Pain Points:** Fear of technical debt derailing a future acquisition or fundraise.
- **Motivations:** Investor and acquirer confidence in engineering maturity.
- **Buying Decisions:** Evaluates architecture docs (SF-ARCH-001 etc.) directly before committing.
- **Daily Workflow:** Leads a 4-person team building on Foundation Core + 2–3 plugins.
- **Success Metrics:** Clean due-diligence architecture review; zero rewrite going into Series A.

## 5.5 SME — "Larkspur Logistics" (50–200 employees)

- **Goals:** Modernize a legacy internal tool without a multi-year rewrite.
- **Pain Points:** Legacy system has no RBAC, no audit trail, brittle admin scripts.
- **Motivations:** Compliance requirements from new enterprise clients.
- **Buying Decisions:** Requires self-hosted deployment option; procurement wants vendor stability.
- **Daily Workflow:** IT team manages Organizations/Teams via Admin Console; engineers extend via plugins.
- **Success Metrics:** Audit readiness; reduction in support tickets related to access control.

## 5.6 Enterprise — "Meridian Health Systems"

- **Goals:** Stand up a compliant internal platform across business units.
- **Pain Points:** Central IT cannot govern dozens of disconnected internal tools.
- **Motivations:** Risk reduction, standardization, vendor consolidation.
- **Buying Decisions:** Requires SOC 2 evidence, SSO/SAML, dedicated support SLA, security review sign-off.
- **Daily Workflow:** Platform team administers org-wide policy; business-unit teams build plugins within governed boundaries.
- **Success Metrics:** Number of internal teams onboarded; audit findings trend to zero.

## 5.7 Technical Architect — "Chidi, Principal Architect"

- **Goals:** Evaluate build-vs-buy; ensure architecture will scale to 5+ years without replatforming.
- **Pain Points:** Most "foundations" are marketing wrappers around thin functionality.
- **Motivations:** Professional credibility tied to the platform decision.
- **Buying Decisions:** Deep-reads SF-ARCH-001, SF-DB-001, SF-API-001 before recommending adoption.
- **Daily Workflow:** Defines internal standards for how teams consume Foundation and author plugins.
- **Success Metrics:** Architecture review sign-off; low incident rate post-adoption.

## 5.8 Product Teams — "Growth Squad @ Series B startup"

- **Goals:** Ship experiments fast without waiting on platform team for every schema change.
- **Pain Points:** Historically blocked by centralized backend team bottlenecks.
- **Motivations:** Autonomy within governed boundaries.
- **Buying Decisions:** Evaluates plugin authoring speed and Dashboard/Analytics quality.
- **Daily Workflow:** Builds feature plugins; ships via CI/CD pipeline (SF-REL-001 aligned).
- **Success Metrics:** Feature cycle time; experiment velocity.

## 5.9 Engineering Managers — "Sam, EM of Platform Team"

- **Goals:** Reduce onboarding time for new hires; standardize engineering practice.
- **Pain Points:** Tribal knowledge scattered across undocumented internal tools.
- **Motivations:** Team velocity and retention (less toil, more feature work).
- **Buying Decisions:** Weighs documentation quality, QA Strategy alignment, support SLAs.
- **Daily Workflow:** Reviews architecture decisions against SF-ENG-001 standards; manages release calendar per SF-REL-001.
- **Success Metrics:** New-hire time-to-first-commit; reduction in production incidents.

## 5.10 DevOps Engineers — "Ines, Platform/DevOps Lead"

- **Goals:** Predictable deployment, observability, and rollback behavior.
- **Pain Points:** Undocumented deployment topologies in typical boilerplates.
- **Motivations:** On-call sanity; SLO attainment.
- **Buying Decisions:** Requires Terraform/Helm support, observability hooks (OpenTelemetry), documented rollback strategy (SF-REL-001 §12).
- **Daily Workflow:** Manages CI/CD pipelines, monitors Dashboards, runs chaos game-days (per SF-QA-001 §14).
- **Success Metrics:** MTTR, deployment frequency, change failure rate (DORA metrics).

---

# 6. Customer Journey

```mermaid
journey
    title Symbiont Foundation Customer Journey
    section Discovery
      Finds via dev community/content: 4: Prospect
      Reads architecture docs: 5: Prospect
    section Evaluation
      Runs symbiont init locally: 5: Prospect
      Compares vs Clerk/Supabase/boilerplates: 3: Prospect
    section Purchase
      Selects tier (Section 18): 4: Buyer
      Completes checkout / self-host license: 5: Buyer
    section Installation
      symbiont init + deploy: 5: Developer
    section First Success
      First authenticated multi-tenant user created: 5: Developer
    section Daily Usage
      Builds features, ships plugins: 4: Team
    section Expansion
      Adds seats, orgs, plugins, upgrades tier: 4: Team
    section Renewal
      Annual contract renewal: 5: Buyer
    section Advocacy
      Publishes plugin, refers other teams: 5: Champion
```

## 6.1 Discovery
Primary channels: technical content marketing, open-source repository visibility, conference talks, agency word-of-mouth. Success measure: repository stars → CLI installs conversion rate.

## 6.2 Evaluation
Self-serve evaluation is mandatory — no persona in Section 5 tolerates a sales-gated trial for initial technical evaluation. `symbiont init` must produce a running application in under 5 minutes on a laptop.

## 6.3 Purchase
Self-serve checkout for Starter/Professional; sales-assisted for Enterprise (requires security questionnaire response package, pre-built per Section 12).

## 6.4 Installation
CLI-driven; Terraform/Helm modules available for self-hosted; one-click deploy for Symbiont Cloud.

## 6.5 First Success
Defined as: first real end-user successfully authenticates into a tenant-isolated application. This is the activation event tracked in Section 16.1.

## 6.6 Daily Usage
Developers interact primarily via CLI + Dashboard; end-operators interact via Admin Console.

## 6.7 Expansion
Expansion triggers: additional Organizations, additional seats, plugin marketplace purchases, tier upgrades driven by RBAC/SSO needs.

## 6.8 Renewal
Enterprise renewal gated by support SLA satisfaction and quarterly architecture review (a differentiated retention motion versus transactional SaaS renewal).

## 6.9 Advocacy
Plugin publication and community contribution are explicit advocacy mechanisms, tracked as a funnel stage (Section 17.2).

---

# 7. Product Scope

## 7.1 In Scope

- Core Modules: Authentication, Authorization, Organizations, Teams, Projects, Dashboard, Notifications, Settings, Logging, Monitoring, Files, Billing-Ready Architecture, Administration.
- Plugin Architecture and first-party reference plugins.
- CLI and Developer Tools.
- Design System integration across all first-party surfaces.
- Public API and Webhooks per SF-API-001.
- Self-hosted and Symbiont Cloud deployment models.

## 7.2 Out of Scope (v1–v2)

- Vertical business logic (CRM pipelines, inventory tracking, LMS grading, etc.) — owned by Section 21 products.
- No-code/citizen-developer visual builder (deferred to Symbiont Studio).
- Native mobile SDKs (deferred; web-first initially, mobile SDK is Should-have for v2).
- Built-in payment processing (Foundation provides billing-ready *data models and hooks*, not a payments engine — deliberately delegates to Stripe/processor integrations via plugin).

## 7.3 Future Scope

- AI-assisted scaffolding (Symbiont AI integration, Section 21).
- Visual plugin composition (Symbiont Studio).
- Native mobile SDKs.
- Marketplace revenue-share automation at scale.

## 7.4 Version Roadmap (aligned to SF-REL-001)

| Version | Theme | Target |
|---|---|---|
| v0.x (Alpha) | Core modules functional, internal dogfooding | Q1 |
| v1.0 (GA) | Core + Plugin Architecture + CLI + Admin Console stable | Q2 |
| v1.x | Marketplace launch, SSO/SAML, mobile SDK (Should) | Q3–Q4 |
| v2.0 (LTS) | Enterprise governance suite, AI-assisted scaffolding | Year 2 |

## 7.5 MVP Scope

Authentication, Authorization (RBAC), Organizations, Teams, Projects, Dashboard, Settings, Logging, CLI (`init`, `dev`, `deploy`), Plugin Architecture (load/register only — marketplace deferred).

## 7.6 Enterprise Scope

SSO/SAML, advanced audit logging, data residency controls, dedicated support SLA, custom RBAC policy engine, Admin Console governance features (Section 8.16).

---

# 8. Functional Requirements

*Requirement format follows IEEE 29148 principles: unique ID, unambiguous statement, verifiable acceptance criteria, explicit priority (MoSCoW), and traceability.*

## 8.1 Authentication Module

### PRD-AUTH-001 — Email/Password Authentication
- **Description:** Users register and authenticate via email + password with mandatory verification.
- **Business Reason:** Baseline expectation for any product; blocking launch without it is unacceptable to every persona in Section 5.
- **Acceptance Criteria:** Registration requires verified email before full access; passwords enforce NIST 800-63B complexity guidance; failed logins rate-limited (see Section 12).
- **Priority:** Must
- **Dependencies:** Notifications Module (verification email), Data Layer (SF-DB-001 `users` schema)
- **Technical Notes:** Argon2id hashing; verification tokens single-use, 24h TTL.
- **Future Enhancements:** Passwordless magic-link as default UX (v1.x).

### PRD-AUTH-002 — OAuth/Social Login
- **Description:** Support Google, GitHub, Microsoft OAuth providers.
- **Business Reason:** Reduces registration friction; Solo Developer and Freelancer personas expect this as table stakes.
- **Acceptance Criteria:** Account linking prevents duplicate identities across providers sharing an email; provider outage degrades gracefully (email/password remains available).
- **Priority:** Must
- **Dependencies:** PRD-AUTH-001
- **Technical Notes:** OAuth 2.1 / OIDC compliant; provider tokens never persisted beyond session exchange.
- **Future Enhancements:** Apple, LinkedIn providers (Could).

### PRD-AUTH-003 — Multi-Factor Authentication (MFA)
- **Description:** TOTP-based MFA, org-enforceable.
- **Business Reason:** Enterprise persona (5.6) cannot procure without MFA enforcement capability.
- **Acceptance Criteria:** Org admin can mandate MFA for all members; recovery codes issued once, single-use.
- **Priority:** Must (Enterprise tier), Should (lower tiers)
- **Dependencies:** PRD-AUTH-001, Organizations Module
- **Technical Notes:** RFC 6238 compliant; WebAuthn/passkey support tracked as PRD-AUTH-006.
- **Future Enhancements:** SMS MFA (Won't — insecure, explicitly rejected).

### PRD-AUTH-004 — Single Sign-On (SSO/SAML)
- **Description:** SAML 2.0 and OIDC-based SSO for enterprise IdPs (Okta, Azure AD, Google Workspace).
- **Business Reason:** Directly unlocks BIZ-04 (Enterprise logo acquisition); repeatedly cited as a deal-blocker in competitor gap analysis (Section 4).
- **Acceptance Criteria:** Org admin self-configures IdP metadata; Just-In-Time (JIT) provisioning creates users on first SSO login mapped to default role.
- **Priority:** Must (Enterprise tier)
- **Dependencies:** Organizations Module, Authorization Module
- **Technical Notes:** SP-initiated and IdP-initiated flows both supported.
- **Future Enhancements:** SCIM provisioning (Should, v1.x).

### PRD-AUTH-005 — Session Management
- **Description:** Configurable session duration, device/session listing, remote session revocation.
- **Business Reason:** Security-conscious personas (5.6, 5.7) require visibility and control over active sessions.
- **Acceptance Criteria:** User can view all active sessions with device/location metadata and revoke individually; org admin can revoke all sessions org-wide.
- **Priority:** Must
- **Dependencies:** PRD-AUTH-001
- **Technical Notes:** Refresh token rotation; revocation propagates within 60 seconds (see Section 12.3).
- **Future Enhancements:** Anomalous session detection (ML-based, Symbiont AI integration).

### PRD-AUTH-006 — Passkey/WebAuthn Support
- **Description:** FIDO2/WebAuthn passwordless authentication.
- **Business Reason:** Reduces credential-stuffing risk; increasingly expected by security-mature buyers.
- **Priority:** Should
- **Dependencies:** PRD-AUTH-001
- **Technical Notes:** Platform + roaming authenticator support.
- **Future Enhancements:** Default-on for new orgs once adoption data supports it.

## 8.2 Authorization Module

### PRD-AUTHZ-001 — Role-Based Access Control (RBAC)
- **Description:** Built-in roles (Owner, Admin, Member, Viewer) with granular permission overrides at Org, Team, and Project scope.
- **Business Reason:** RBAC is the single most cited enterprise procurement requirement (Section 5.6, 5.9); absence disqualifies Foundation from any regulated-industry evaluation.
- **Acceptance Criteria:** Permission checks enforced server-side on every API route (never client-only); permission matrix is auditable via Admin Console.
- **Priority:** Must
- **Dependencies:** Organizations, Teams, Projects Modules
- **Technical Notes:** Policy evaluation implemented as a pure function `can(actor, action, resource)`, unit-tested per SF-QA-001 §3 with property-based tests.
- **Future Enhancements:** ABAC (attribute-based) policy layer (Could, v2).

### PRD-AUTHZ-002 — Custom Roles
- **Description:** Org admins define custom roles composed of granular permissions.
- **Business Reason:** Default roles rarely match real organizational structures beyond 20 employees; without custom roles, enterprise customers churn to solutions like Retool that allow arbitrary permission composition.
- **Acceptance Criteria:** Custom role creation UI in Admin Console; changes take effect without requiring re-authentication.
- **Priority:** Should (Professional), Must (Enterprise)
- **Dependencies:** PRD-AUTHZ-001
- **Technical Notes:** Roles stored as versioned policy documents to support audit trail (PRD-LOG-002).

### PRD-AUTHZ-003 — API Key Scoping
- **Description:** Service-to-service API keys scoped to specific permissions and resources.
- **Business Reason:** Prevents the common anti-pattern of full-access API keys, a top OWASP-cited risk (Section 12.9).
- **Acceptance Criteria:** API key creation requires explicit scope selection; keys expire by default at 1 year unless renewed.
- **Priority:** Must
- **Dependencies:** PRD-AUTHZ-001
- **Technical Notes:** Keys hashed at rest; only shown once at creation.

## 8.3 Organizations Module

### PRD-ORG-001 — Organization Creation & Isolation
- **Description:** Every account belongs to one or more Organizations, each a strict tenant-isolation boundary.
- **Business Reason:** Multi-tenancy is the architectural difference between a boilerplate and a Foundation; retrofitting tenancy post-launch is precisely the 3–6 month cost Foundation exists to eliminate (Section 1.3).
- **Acceptance Criteria:** No query can cross Organization boundaries without explicit, audited cross-tenant permission (reserved for platform admin); verified via automated tenant-isolation test suite (SF-QA-001 §4).
- **Priority:** Must
- **Dependencies:** Data Layer (SF-DB-001 row-level security model)
- **Technical Notes:** Postgres RLS enforced at the database layer, not solely application layer, per SF-DB-001 §Tenant Isolation.
- **Future Enhancements:** Organization hierarchy (parent/child orgs) for enterprise conglomerates (Could, v2).

### PRD-ORG-002 — Organization Switching
- **Description:** Users belonging to multiple Organizations switch context without re-authentication.
- **Business Reason:** Agencies (5.3) and consultants routinely operate across multiple client Organizations.
- **Priority:** Must
- **Dependencies:** PRD-ORG-001, PRD-AUTH-005
- **Acceptance Criteria:** Org switch completes in < 500ms; all cached state scoped correctly to new context.

### PRD-ORG-003 — Organization Billing Profile
- **Description:** Each Organization holds its own billing profile, plan tier, and payment method.
- **Business Reason:** Enables per-tenant monetization consistent with Section 18 pricing strategy.
- **Priority:** Must
- **Dependencies:** Billing-Ready Architecture (8.13)

## 8.4 Teams Module

### PRD-TEAM-001 — Team Creation within Organization
- **Description:** Organizations subdivide into Teams for scoped project access and permission grouping.
- **Business Reason:** Directly addresses SME/Enterprise (5.5, 5.6) need to mirror real organizational structure rather than flat user lists.
- **Acceptance Criteria:** Team membership drives default Project access; team deletion requires explicit reassignment of owned Projects.
- **Priority:** Must
- **Dependencies:** PRD-ORG-001, PRD-AUTHZ-001

### PRD-TEAM-002 — Team-Level Permission Overrides
- **Description:** Permissions can be granted/restricted at Team scope independent of Org-wide role.
- **Business Reason:** Growth Squad persona (5.8) needs autonomy within a team without full Org-admin rights.
- **Priority:** Should
- **Dependencies:** PRD-TEAM-001, PRD-AUTHZ-001

## 8.5 Projects Module

### PRD-PROJ-001 — Project as Deployment/Config Boundary
- **Description:** A Project represents an isolated application instance (dev/staging/prod environment awareness built in).
- **Business Reason:** Aligns Foundation's data model directly with how engineering teams actually organize work, avoiding an artificial mapping layer.
- **Acceptance Criteria:** Each Project has isolated configuration, secrets, and plugin activation state; environment promotion (dev→staging→prod) is a first-class, audited action.
- **Priority:** Must
- **Dependencies:** PRD-ORG-001, PRD-TEAM-001, Plugin Architecture

### PRD-PROJ-002 — Environment Variables & Secrets per Project
- **Description:** Scoped secret storage per Project/environment.
- **Business Reason:** Prevents the common incident pattern of production secrets leaking into staging or vice versa.
- **Priority:** Must
- **Dependencies:** PRD-PROJ-001
- **Technical Notes:** Backed by Vault-compatible secret store; never returned in plaintext via API after creation (write-only field).

## 8.6 Dashboard Module

### PRD-DASH-001 — Unified Organization Dashboard
- **Description:** Landing surface summarizing usage, billing status, recent activity, and team health.
- **Business Reason:** Reduces time-to-insight for Engineering Managers (5.9) and founders (5.4) who need situational awareness without querying logs directly.
- **Acceptance Criteria:** Dashboard loads in < 2s p95 (Section 9.1); widgets are plugin-extensible (third-party plugins can register Dashboard widgets).
- **Priority:** Must
- **Dependencies:** Monitoring, Logging Modules
- **Future Enhancements:** Customizable widget layout (Should, v1.x).

## 8.7 Notifications Module

### PRD-NOTIF-001 — Multi-Channel Notification Delivery
- **Description:** Email, in-app, and webhook notification channels with user-level preference management.
- **Business Reason:** Every module (Auth verification, Billing alerts, Admin actions) depends on reliable notification delivery — building this once in Core avoids 10+ duplicate implementations across future plugins.
- **Acceptance Criteria:** Users can opt out of non-critical channels; critical security notifications (e.g., new device login) cannot be disabled.
- **Priority:** Must
- **Dependencies:** none (Core primitive)
- **Technical Notes:** Template system versioned and localizable (Section 9.6).

### PRD-NOTIF-002 — Digest & Batching
- **Description:** Non-urgent notifications batched into daily/weekly digests per user preference.
- **Business Reason:** Prevents notification fatigue, a top churn driver identified in comparable SaaS products.
- **Priority:** Should
- **Dependencies:** PRD-NOTIF-001

## 8.8 Settings Module

### PRD-SET-001 — Hierarchical Settings (Platform → Org → Team → User)
- **Description:** Settings resolve via inheritance chain, overridable at each level where policy allows.
- **Business Reason:** Mirrors real governance structures — Enterprise IT (5.6) sets platform-wide policy; teams retain configured autonomy within it.
- **Acceptance Criteria:** Settings resolution is deterministic and inspectable (Admin Console shows "effective value + source level" for every setting).
- **Priority:** Must
- **Dependencies:** PRD-ORG-001, PRD-TEAM-001

## 8.9 Plugin System

### PRD-PLUG-001 — Plugin Registration & Lifecycle
- **Description:** Plugins register via manifest declaring extension points consumed, permissions requested, and lifecycle hooks (install/enable/disable/uninstall).
- **Business Reason:** This is Foundation's core architectural bet (Section 1.7) — every vertical product in Section 21 depends on this being correct.
- **Acceptance Criteria:** Plugin installation is sandboxed; a misbehaving plugin cannot crash Core (isolated failure domain, verified via chaos testing per SF-QA-001 §14); uninstall cleanly removes all plugin-owned data or clearly flags orphaned data.
- **Priority:** Must
- **Dependencies:** SF-PLUGIN-001 (governing architecture document)
- **Technical Notes:** Plugins run in isolated execution contexts; manifest schema versioned (SemVer-aligned per SF-REL-001).
- **Future Enhancements:** WASM-based sandboxing for third-party marketplace plugins (v2, security hardening).

### PRD-PLUG-002 — Extension Points Catalog
- **Description:** Documented, stable set of Extension Points (UI slots, API middleware hooks, data lifecycle hooks, webhook triggers).
- **Business Reason:** An undocumented or unstable extension surface is a support-cost and trust liability; documentation is a product feature, not an afterthought.
- **Priority:** Must
- **Dependencies:** PRD-PLUG-001
- **Technical Notes:** Extension Points are versioned independently; breaking an Extension Point follows SF-REL-001 breaking-change policy.

### PRD-PLUG-003 — Plugin Marketplace (Discovery + Distribution)
- **Description:** Central registry for discovering, installing, and (future) purchasing plugins.
- **Business Reason:** Drives BIZ-05; converts the plugin ecosystem into a defensible, monetizable platform network effect.
- **Priority:** Should (v1.x)
- **Dependencies:** PRD-PLUG-001, PRD-PLUG-002
- **Future Enhancements:** Revenue-share billing automation (Could, v2).

## 8.10 Logging Module

### PRD-LOG-001 — Structured Application Logging
- **Description:** All Core and Plugin actions emit structured logs (JSON, correlation-ID tagged).
- **Business Reason:** Debuggability directly affects DevOps persona (5.10) MTTR, a tracked business metric (Section 16).
- **Priority:** Must
- **Dependencies:** none (Core primitive)
- **Technical Notes:** OpenTelemetry-compatible; correlation IDs propagate across service boundaries per SF-ARCH-001.

### PRD-LOG-002 — Immutable Audit Log
- **Description:** Security-relevant and administrative actions (role changes, data exports, plugin installs, login events) are recorded to an append-only audit log.
- **Business Reason:** Directly satisfies SOC 2/Enterprise procurement requirement (BIZ-04); without this, Enterprise deals are structurally unwinnable.
- **Acceptance Criteria:** Audit entries are tamper-evident (hash-chained); exportable for compliance review; retained per configurable policy (min. 1 year Enterprise tier).
- **Priority:** Must (Enterprise), Should (Professional)
- **Dependencies:** PRD-LOG-001

## 8.11 Monitoring Module

### PRD-MON-001 — Health & Uptime Monitoring
- **Description:** Built-in health check endpoints and status surfacing in Dashboard and Admin Console.
- **Business Reason:** DevOps persona (5.10) requires first-class observability, not a bolted-on plugin, to trust Foundation in production.
- **Priority:** Must
- **Dependencies:** PRD-DASH-001
- **Technical Notes:** Exposes Prometheus-compatible metrics endpoint.

### PRD-MON-002 — Usage Metering
- **Description:** Per-Organization resource usage tracked (API calls, storage, active users) for billing and capacity planning.
- **Business Reason:** Prerequisite for usage-based billing tiers (Section 18) and for proactive customer success outreach before hard limits are hit.
- **Priority:** Must
- **Dependencies:** PRD-ORG-003, Billing-Ready Architecture

## 8.12 Files Module

### PRD-FILE-001 — Tenant-Isolated Object Storage
- **Description:** File upload/storage abstraction with pluggable backend (S3-compatible default).
- **Business Reason:** Nearly every vertical product (Section 21) requires file handling; centralizing it in Core avoids repeated, inconsistent implementations with varying security postures.
- **Acceptance Criteria:** Files scoped strictly to Organization/Project; signed URL expiry enforced; virus/malware scanning hook available as Extension Point.
- **Priority:** Must
- **Dependencies:** PRD-ORG-001, PRD-PROJ-001

## 8.13 Billing-Ready Architecture

### PRD-BILL-001 — Plan & Entitlement Data Model
- **Description:** Core data model for Plans, Entitlements, and Usage — independent of any specific payment processor.
- **Business Reason:** Avoids the common failure mode where billing logic is hard-coded against a single processor's data model, making processor migration or multi-processor support a rewrite.
- **Acceptance Criteria:** Entitlement checks (`org.can_use(feature)`) are processor-agnostic; Stripe integration ships as a first-party plugin consuming this model, not baked into Core.
- **Priority:** Must
- **Dependencies:** PRD-ORG-003, PRD-MON-002

### PRD-BILL-002 — Stripe Billing Plugin (First-Party Reference)
- **Description:** Reference plugin implementing PRD-BILL-001 against Stripe.
- **Business Reason:** Demonstrates the Plugin Architecture is sufficient for a non-trivial integration (dogfooding requirement, Section 2.2).
- **Priority:** Must
- **Dependencies:** PRD-BILL-001, PRD-PLUG-001

## 8.14 CLI

### PRD-CLI-001 — Project Scaffolding (`symbiont init`)
- **Description:** Interactive and non-interactive project initialization with module/plugin selection.
- **Business Reason:** First-impression product surface; directly determines Discovery→Evaluation conversion (Section 6.2).
- **Acceptance Criteria:** Produces a running local application in < 5 minutes on a clean machine; no manual configuration file editing required for default setup.
- **Priority:** Must
- **Dependencies:** none

### PRD-CLI-002 — Environment & Deployment Commands
- **Description:** `symbiont dev`, `symbiont deploy`, `symbiont env` commands for local development and deployment orchestration.
- **Business Reason:** Establishes CLI as the canonical workflow surface, consistent with DevOps persona (5.10) expectations.
- **Priority:** Must
- **Dependencies:** PRD-CLI-001, Release Automation (SF-REL-001 §13)

### PRD-CLI-003 — Plugin Management (`symbiont plugin add/remove/list`)
- **Description:** CLI-driven plugin lifecycle management mirroring package-manager ergonomics.
- **Priority:** Must
- **Dependencies:** PRD-PLUG-001

## 8.15 Developer Tools

### PRD-DEVTOOL-001 — Local Development Sandbox
- **Description:** Fully offline-capable local dev environment (mock auth, seeded data, local plugin hot-reload).
- **Business Reason:** Removes cloud dependency for iteration speed — critical for Solo Developer and Agency personas working across unreliable networks/client environments.
- **Priority:** Must
- **Dependencies:** PRD-CLI-002

### PRD-DEVTOOL-002 — Type-Safe SDK Generation
- **Description:** Auto-generated, typed client SDKs from the API schema (SF-API-001).
- **Business Reason:** Eliminates a class of integration bugs and matches modern DX expectations (Stripe/Vercel-caliber tooling bar referenced in Section 1).
- **Priority:** Should
- **Dependencies:** SF-API-001

## 8.16 Administration

### PRD-ADMIN-001 — Organization Admin Console
- **Description:** Web UI for managing users, roles, billing, settings, and plugin activation at Org scope.
- **Business Reason:** Non-engineering operators (SME/Enterprise IT, 5.5/5.6) must be able to administer Foundation without engineering involvement — a direct driver of support-cost reduction (Section 16.6).
- **Priority:** Must
- **Dependencies:** PRD-AUTHZ-001, PRD-ORG-001

### PRD-ADMIN-002 — Platform Admin Console (Symbiont-operated tier)
- **Description:** Cross-tenant administrative surface for Symbiont Cloud operations (support impersonation with audit trail, tenant health monitoring).
- **Business Reason:** Enables support team efficiency without compromising tenant isolation guarantees (PRD-ORG-001).
- **Priority:** Must (for Symbiont Cloud offering)
- **Dependencies:** PRD-ORG-001, PRD-LOG-002
- **Technical Notes:** Impersonation sessions are time-boxed, fully audit-logged, and visible to the impersonated tenant's admins in real time.

---

# 9. Non-Functional Requirements

| ID | Category | Requirement | Target | Traceability |
|---|---|---|---|---|
| NFR-PERF-01 | Performance | API p99 latency | < 500ms | SF-QA-001 §8 |
| NFR-PERF-02 | Performance | Dashboard TTI | < 2.5s on 4G | SF-QA-001 §7 |
| NFR-SCALE-01 | Scalability | Horizontal scale of stateless services | Linear to 10x baseline load | SF-ARCH-001 |
| NFR-SCALE-02 | Scalability | Tenant count supported per deployment | 100,000+ Organizations | SF-DB-001 |
| NFR-REL-01 | Reliability | Error budget | 99.95% availability | SF-QA-001 §16 |
| NFR-AVAIL-01 | Availability | Multi-AZ deployment default | Symbiont Cloud only | SF-ARCH-001 |
| NFR-SEC-01 | Security | Zero critical/high CVEs in production | Continuous | Section 12 |
| NFR-A11Y-01 | Accessibility | WCAG 2.2 AA conformance | All first-party surfaces | SF-DESIGN-001 |
| NFR-L10N-01 | Localization | Externalized strings, RTL support | All first-party surfaces | Section 9.6 detail below |
| NFR-MAINT-01 | Maintainability | Module coupling | No Core module depends on Plugin code | SF-ARCH-001 |
| NFR-TEST-01 | Testability | Coverage floors | Per SF-QA-001 §17 | SF-QA-001 |
| NFR-OBS-01 | Observability | Distributed tracing coverage | 100% of API routes | SF-ARCH-001 |
| NFR-COMP-01 | Compliance | SOC 2 Type I readiness | GA milestone | Section 12 |
| NFR-EXT-01 | Extensibility | New module addable without Core modification | Verified via plugin dogfooding test | SF-PLUGIN-001 |

**Localization detail (9.6):** All user-facing strings externalized to resource bundles at GA; initial locales en-US, es, pt-BR, fr, de; RTL layout support (ar, he) tracked as Should for v1.x, driven by Design System token support (SF-DESIGN-001).

---

# 10. UX Requirements

## 10.1 User Experience Principles
1. **Progressive disclosure** — default views are simple; power-user configuration is one click deeper, never hidden entirely.
2. **Consistency over novelty** — every surface uses SF-DESIGN-001 components; no bespoke UI patterns without Design System review.
3. **Recoverability** — every destructive action is confirmable and, where feasible, reversible within a grace window.

## 10.2 Navigation
Persistent left-rail navigation scoped to current Organization/Project context; breadcrumb trail reflects Org → Team → Project hierarchy consistent with the data model (Section 8.3–8.5).

## 10.3 Onboarding
Guided first-run checklist (invite team, create first Project, install first plugin) surfaced on Dashboard until dismissed or completed — directly targets the "First Success" journey stage (Section 6.5).

## 10.4 Developer Experience
CLI output uses consistent color/iconography conventions (success/warn/error) matching Design System semantic tokens; error messages always include a remediation hint and documentation link.

## 10.5 Accessibility
Full keyboard operability, screen-reader landmark regions, and focus management audited per SF-QA-001 §10 on every release.

## 10.6 Responsiveness
Admin Console and Dashboard fully responsive down to tablet breakpoint (768px); mobile web is read-primarily (Should: full mobile parity, v1.x).

## 10.7 Dark Mode
System-preference-aware by default, user-overridable; enforced via Design System color tokens — no hard-coded colors permitted in any first-party component (lint-enforced).

## 10.8 Keyboard Navigation
Command palette (`Cmd/Ctrl+K`) provides keyboard-first access to all primary navigation and actions, matching modern developer-tool UX bar (Linear, Vercel).

## 10.9 Error Handling
Errors follow RFC 7807 problem-details format at the API layer (SF-API-001); UI surfaces human-readable messages mapped from error codes, never raw stack traces in production.

## 10.10 Loading States
Skeleton loading states mandatory for any view with p95 load time > 300ms; no unstyled "flash of empty content."

---

# 11. Technical Constraints

## 11.1 Supported Technologies
Backend: Node.js (TypeScript) primary runtime for Core services; Rust permitted for performance-critical/cryptographic subsystems (consistent with polyglot precedent in SF-QA-001 tooling section). Frontend: React + Design System component library. Data: PostgreSQL primary datastore (SF-DB-001), Redis for cache/session, object storage S3-compatible.

## 11.2 Supported Browsers
Per Cross-Browser Testing policy (SF-QA-001 §11): Chrome, Safari, Firefox (last 2 versions, Tier 1); Edge, Samsung Internet (Tier 2).

## 11.3 Deployment Models
- **Symbiont Cloud** (managed, multi-tenant infrastructure operated by Symbiont).
- **Self-Hosted** (customer-operated, Helm chart + Terraform modules provided).
- **Hybrid** (self-hosted data plane, Symbiont-managed control plane) — Could, v2.

## 11.4 Operating Systems
CLI supports macOS, Linux, Windows (WSL2). Server components containerized (OCI-compliant), platform-agnostic.

## 11.5 Database Requirements
PostgreSQL 15+ required; row-level security mandatory for tenant isolation (PRD-ORG-001); migrations managed via versioned, reversible migration tooling per SF-DB-001.

## 11.6 Infrastructure Assumptions
Kubernetes-native for Symbiont Cloud; self-hosted deployments may target Kubernetes or Docker Compose (reduced-scale, non-HA profile) for smaller ICPs (5.1–5.3).

## 11.7 Plugin Constraints
Plugins must declare all Extension Points and permissions in manifest (PRD-PLUG-001); no plugin may access another plugin's isolated data store directly; plugins are versioned independently under SemVer (SF-REL-001).

## 11.8 Security Constraints
No plugin runs with platform-admin privilege by default; all third-party marketplace plugins undergo automated security scan (Section 12) prior to publication.

---

# 12. Security Requirements

Traceable to SF-QA-001 §9 (Security Testing) and SF-REL-001 §10 (Security Releases).

| ID | Requirement | Priority |
|---|---|---|
| SEC-AUTH-01 | All authentication flows OWASP ASVS Level 2 compliant | Must |
| SEC-AUTHZ-01 | Authorization checks enforced server-side and at database RLS layer (defense in depth) | Must |
| SEC-ENC-01 | Data encrypted at rest (AES-256) and in transit (TLS 1.3) | Must |
| SEC-SESS-01 | Session tokens rotate on privilege escalation; idle timeout configurable per Org policy | Must |
| SEC-SECRET-01 | Secrets never logged; retrieved only via scoped, audited access | Must |
| SEC-RATE-01 | Rate limiting on all public endpoints, tiered by plan (Section 18) | Must |
| SEC-INPUT-01 | All input validated against schema (SF-API-001) before processing; no raw SQL string interpolation permitted (lint-enforced) | Must |
| SEC-OWASP-01 | Annual OWASP Top 10 gap assessment; DAST scan every release (SF-QA-001 §9) | Must |
| SEC-AUDIT-01 | Immutable audit log for all privileged actions (PRD-LOG-002) | Must |
| SEC-THREAT-01 | Threat model (STRIDE) required for every new module/plugin extension point | Must |

---

# 13. Product Architecture Overview

## 13.1 High-Level Product Architecture

```mermaid
flowchart TB
    subgraph Surfaces
        WEB[Web App / Dashboard]
        ADMIN[Admin Console]
        CLIX[CLI]
        API[Public API / Webhooks]
    end

    subgraph Core["Foundation Core"]
        AUTH[Auth Module]
        AUTHZ[Authorization Module]
        ORG[Organizations Module]
        TEAM[Teams Module]
        PROJ[Projects Module]
        NOTIF[Notifications Module]
        LOG[Logging Module]
        MON[Monitoring Module]
        FILE[Files Module]
        BILL[Billing-Ready Module]
    end

    subgraph PluginLayer["Plugin Architecture"]
        P1[First-Party Plugins]
        P2[Third-Party Plugins]
        MARKET[Plugin Marketplace]
    end

    subgraph DataLayer["Data Layer (SF-DB-001)"]
        PG[(PostgreSQL - RLS Enforced)]
        REDIS[(Redis Cache/Session)]
        S3[(Object Storage)]
    end

    Surfaces --> Core
    Core --> PluginLayer
    PluginLayer --> MARKET
    Core --> DataLayer
    PluginLayer --> DataLayer
```

## 13.2 Module Relationships

```mermaid
erDiagram
    ORGANIZATION ||--o{ TEAM : contains
    ORGANIZATION ||--o{ PROJECT : owns
    ORGANIZATION ||--|| BILLING_PROFILE : has
    TEAM ||--o{ PROJECT : "scoped access"
    ORGANIZATION ||--o{ USER : "membership"
    USER }o--o{ ROLE : assigned
    PROJECT ||--o{ PLUGIN_INSTALLATION : activates
    PROJECT ||--o{ ENVIRONMENT : "dev/stage/prod"
```

## 13.3 Product Layers

1. **Surface Layer** — Web, Admin, CLI, API/Webhooks.
2. **Core Layer** — non-optional Modules (Section 8.1–8.13, 8.16).
3. **Plugin Layer** — first-party and third-party extensions via defined Extension Points.
4. **Data Layer** — PostgreSQL (tenant-isolated via RLS), Redis, Object Storage.

## 13.4 Plugin Model

```mermaid
sequenceDiagram
    participant Dev as Plugin Developer
    participant CLI as Symbiont CLI
    participant Core as Foundation Core
    participant EP as Extension Point Registry

    Dev->>CLI: symbiont plugin init
    CLI->>Dev: scaffold manifest + hooks
    Dev->>CLI: symbiont plugin add ./my-plugin
    CLI->>Core: register manifest
    Core->>EP: validate declared Extension Points + permissions
    EP-->>Core: approved / rejected
    Core-->>CLI: installation result
    CLI-->>Dev: success / error with remediation
```

## 13.5 Integration Points
- Stripe (Billing plugin, PRD-BILL-002)
- Identity providers (Okta, Azure AD, Google Workspace — PRD-AUTH-004)
- Object storage providers (S3, GCS, R2 — pluggable backend)
- Observability backends (Datadog, Grafana — OpenTelemetry export)

## 13.6 Future Expansion
Architecture reserves Extension Points for: workflow/automation engine (Symbiont AI, Section 21), visual composition layer (Symbiont Studio), and native mobile runtime bridge — none require Core schema changes, validating NFR-EXT-01.

---

# 14. User Stories

*Representative set organized by module. Full backlog (600+ stories) is maintained in the engineering tracker under epic `SF-FOUNDATION`; this section provides the canonical, PRD-governing subset per module.*

## 14.1 Authentication

| ID | As a | I want | So that | Priority | Dependencies |
|---|---|---|---|---|---|
| US-AUTH-01 | new user | to register with email and password | I can start using the product immediately | Must | PRD-AUTH-001 |
| US-AUTH-02 | new user | to sign up with Google | I don't need to create a new password | Must | PRD-AUTH-002 |
| US-AUTH-03 | security-conscious admin | to require MFA org-wide | my organization meets its security policy | Must | PRD-AUTH-003 |
| US-AUTH-04 | enterprise IT admin | to configure SAML SSO with our Okta tenant | employees use existing corporate credentials | Must | PRD-AUTH-004 |
| US-AUTH-05 | user | to see all my active sessions | I can revoke access from a lost device | Must | PRD-AUTH-005 |
| US-AUTH-06 | user | to log in with a passkey | I don't have to remember a password | Should | PRD-AUTH-006 |
| US-AUTH-07 | user | to reset a forgotten password securely | I regain account access without support intervention | Must | PRD-AUTH-001 |
| US-AUTH-08 | developer | to test auth flows locally without hitting real providers | I can iterate quickly offline | Must | PRD-DEVTOOL-001 |

## 14.2 Authorization

| ID | As a | I want | So that | Priority | Dependencies |
|---|---|---|---|---|---|
| US-AUTHZ-01 | org owner | to assign roles to team members | access matches responsibility | Must | PRD-AUTHZ-001 |
| US-AUTHZ-02 | org admin | to create a custom role with specific permissions | I can model our real org structure | Should | PRD-AUTHZ-002 |
| US-AUTHZ-03 | developer | to generate a scoped API key | a third-party integration can't access unrelated data | Must | PRD-AUTHZ-003 |
| US-AUTHZ-04 | compliance officer | to view the full permission matrix | I can prepare for an audit | Must | PRD-AUTHZ-001 |
| US-AUTHZ-05 | engineering manager | to restrict a contractor to a single project | they cannot see unrelated client work | Must | PRD-TEAM-002 |

## 14.3 Organizations & Teams

| ID | As a | I want | So that | Priority | Dependencies |
|---|---|---|---|---|---|
| US-ORG-01 | freelancer | to belong to multiple client organizations | I can manage all my clients from one account | Must | PRD-ORG-002 |
| US-ORG-02 | org owner | to be certain my data never leaks to another tenant | I can trust the platform with sensitive data | Must | PRD-ORG-001 |
| US-ORG-03 | agency lead | to create teams matching client engagements | permissions map cleanly to project boundaries | Must | PRD-TEAM-001 |
| US-ORG-04 | org admin | to see billing status at a glance | I avoid unexpected service interruption | Must | PRD-ORG-003 |
| US-ORG-05 | platform admin | to support a customer without breaking tenant isolation guarantees | I can help without violating trust | Must | PRD-ADMIN-002 |

## 14.4 Projects

| ID | As a | I want | So that | Priority | Dependencies |
|---|---|---|---|---|---|
| US-PROJ-01 | developer | to promote config from staging to production deliberately | I avoid accidental prod changes | Must | PRD-PROJ-001 |
| US-PROJ-02 | developer | to store secrets scoped per environment | staging secrets never leak to production | Must | PRD-PROJ-002 |
| US-PROJ-03 | DevOps engineer | to see an audit trail of every environment promotion | I can trace the cause of a production incident | Must | PRD-PROJ-001, PRD-LOG-002 |

## 14.5 Dashboard & Notifications

| ID | As a | I want | So that | Priority | Dependencies |
|---|---|---|---|---|---|
| US-DASH-01 | founder | to see usage and billing at a glance | I can make informed scaling decisions | Must | PRD-DASH-001 |
| US-NOTIF-01 | user | to receive an email when someone logs in from a new device | I can detect unauthorized access quickly | Must | PRD-NOTIF-001 |
| US-NOTIF-02 | user | to batch non-urgent notifications into a daily digest | my inbox isn't overwhelmed | Should | PRD-NOTIF-002 |

## 14.6 Plugin System

| ID | As a | I want | So that | Priority | Dependencies |
|---|---|---|---|---|---|
| US-PLUG-01 | plugin developer | to scaffold a new plugin via CLI | I don't need to learn the manifest format from scratch | Must | PRD-CLI-003 |
| US-PLUG-02 | org admin | to see exactly what permissions a plugin requests before installing | I can make an informed trust decision | Must | PRD-PLUG-001 |
| US-PLUG-03 | plugin developer | to publish my plugin to the marketplace | other teams can benefit from and pay for my work | Should | PRD-PLUG-003 |
| US-PLUG-04 | org admin | to disable a misbehaving plugin without downtime to Core | one bad plugin doesn't take down my whole app | Must | PRD-PLUG-001 |

## 14.7 Billing

| ID | As a | I want | So that | Priority | Dependencies |
|---|---|---|---|---|---|
| US-BILL-01 | founder | to define custom plans and entitlements | I can monetize my product on my own terms | Must | PRD-BILL-001 |
| US-BILL-02 | developer | to check feature entitlement in one line of code | I don't hand-roll billing logic per feature | Must | PRD-BILL-001 |
| US-BILL-03 | org admin | to upgrade my plan directly from the Dashboard | I don't need to contact sales for a self-serve upgrade | Must | PRD-BILL-002 |

## 14.8 CLI & Developer Tools

| ID | As a | I want | So that | Priority | Dependencies |
|---|---|---|---|---|---|
| US-CLI-01 | new developer | to go from zero to a running app with one command | I can evaluate the product in minutes | Must | PRD-CLI-001 |
| US-CLI-02 | developer | typed SDKs generated automatically from the API | I catch integration errors at compile time | Should | PRD-DEVTOOL-002 |
| US-CLI-03 | developer | to run the full stack offline | I can work productively without internet access | Must | PRD-DEVTOOL-001 |

## 14.9 Administration

| ID | As a | I want | So that | Priority | Dependencies |
|---|---|---|---|---|---|
| US-ADMIN-01 | IT admin | to manage all users and roles from a single console | I don't need engineering help for routine admin | Must | PRD-ADMIN-001 |
| US-ADMIN-02 | support engineer | to impersonate a customer account with full audit trail | I can debug their issue without violating trust | Must | PRD-ADMIN-002 |
| US-ADMIN-03 | compliance officer | to export the full audit log for a date range | I can respond to an auditor's request | Must | PRD-LOG-002 |

---

# 15. Use Cases

## 15.1 Use Case: Enterprise SSO Onboarding

- **Actors:** Enterprise IT Admin, End Users
- **Normal Flow:**
  1. IT Admin navigates to Admin Console → Security → SSO.
  2. Admin uploads IdP metadata (SAML) or configures OIDC client credentials.
  3. Admin tests connection via "Test SSO Login" sandbox flow.
  4. Admin enables SSO enforcement for the Organization.
  5. End users are redirected to IdP login on next access; JIT provisioning creates their Foundation account mapped to default role.
- **Alternative Flow:** Admin enables SSO in "optional" mode, allowing both SSO and password login during migration period.
- **Exception Flow:** IdP metadata invalid → system rejects configuration with specific validation error (never silently accepts malformed config); existing sessions remain valid until admin explicitly enforces cutover.
- **Business Rules:** SSO enforcement cannot lock out the last remaining Org Owner without a documented emergency-access break-glass procedure (Section 12 threat mitigation).
- **Success Conditions:** End users authenticate via corporate IdP; audit log records configuration change (PRD-LOG-002).
- **Failure Conditions:** Misconfiguration blocks all org logins → break-glass recovery via platform admin (PRD-ADMIN-002), fully audited.

## 15.2 Use Case: Plugin Installation and Sandboxed Failure

- **Actors:** Developer, Foundation Core
- **Normal Flow:**
  1. Developer runs `symbiont plugin add analytics-plugin`.
  2. Core validates manifest against Extension Point Registry.
  3. Core requests confirmation of declared permissions.
  4. Plugin installs, registers Dashboard widget (Extension Point).
- **Alternative Flow:** Developer installs plugin in "dry-run" mode to preview declared permissions without activating.
- **Exception Flow:** Plugin throws unhandled exception during Dashboard widget render → Core isolates the failure to the widget's render boundary; rest of Dashboard remains functional; error reported to Logging Module (PRD-LOG-001) with plugin attribution.
- **Business Rules:** No plugin failure may propagate to Core service availability (NFR-REL-01 dependency).
- **Success Conditions:** Plugin functions as declared; failure isolation verified under chaos testing (SF-QA-001 §14).
- **Failure Conditions:** Repeated plugin crashes trigger automatic disablement with admin notification (PRD-NOTIF-001).

## 15.3 Use Case: Tenant Data Isolation Verification

- **Actors:** Automated QA Pipeline, Two Test Organizations (A, B)
- **Normal Flow:** Automated suite provisions Org A and Org B with distinct data; attempts cross-tenant queries via every API route; asserts zero-result or 403 for all cross-tenant access attempts.
- **Business Rules:** This test suite is a mandatory release gate (SF-QA-001 §22, SF-REL-001 §13) — no release proceeds if any tenant-isolation assertion fails.
- **Success Conditions:** 100% of cross-tenant access attempts blocked.
- **Failure Conditions:** Any leak halts the release pipeline automatically; treated as Severity 1 (SF-QA-001 §21).

---

# 16. Success Metrics

| Category | Metric | Target |
|---|---|---|
| **Activation** | % of `symbiont init` sessions reaching first authenticated user within 24h | ≥ 60% |
| **Retention** | 90-day project retention (project still active) | ≥ 70% |
| **Customer Satisfaction** | NPS (Professional/Enterprise) | ≥ 45 |
| **Performance** | API p99 latency | < 500ms (NFR-PERF-01) |
| **Revenue** | Free-to-paid conversion | ≥ 8% (BIZ-03) |
| **Support Requests** | Tickets per 100 active Organizations/month | < 5 |
| **Developer Productivity** | Time from init to production deploy | < 5 business days (BIZ-06) |
| **Time Saved** | Estimated engineering-months saved per adopting team (survey-based) | ≥ 3 months |

---

# 17. Product Analytics

## 17.1 Events (representative taxonomy)
`org.created`, `user.registered`, `user.authenticated`, `plugin.installed`, `plugin.failed`, `project.environment_promoted`, `billing.plan_upgraded`, `role.assigned`, `sso.configured`, `audit_log.exported`.

## 17.2 Funnels
- **Activation Funnel:** CLI download → `init` complete → first deploy → first authenticated end-user.
- **Expansion Funnel:** Single Org → multiple Projects → plugin installed → plan upgrade.
- **Advocacy Funnel:** Active usage ≥ 90 days → plugin published → marketplace revenue generated.

## 17.3 KPIs
Activation rate, weekly active Organizations, plugin install rate per Organization, time-to-value, DORA metrics for teams building on Foundation (deployment frequency, change failure rate — mirrors internal engineering metrics per SF-QA-001 §23).

## 17.4 Usage Metrics
Tracked per Organization via Monitoring Module (PRD-MON-002): API call volume, storage consumption, active seats, plugin count.

## 17.5 Telemetry
Opt-out, privacy-respecting product telemetry (anonymized by default) governs product decisions; Enterprise self-hosted deployments default telemetry **off** (data residency posture, Section 11.3).

## 17.6 Dashboards
Internal Grafana dashboards mirror Dashboard Module's own architecture (dogfooding, Section 2.2), tracking the metrics in Section 16 in real time for the Product and Engineering leadership team.

---

# 18. Pricing Strategy

| Tier | Price | Includes | Target Persona |
|---|---|---|---|
| **Free** | $0 | 1 Organization, 3 seats, Core modules, community support | Solo Developer (5.1) |
| **Starter** | $49/mo per Organization | Unlimited seats (fair-use), Core + basic plugins, email support | Freelancer, early Startup (5.2, 5.4) |
| **Professional** | $199/mo per Organization | Custom Roles, Audit Log (90-day), Plugin Marketplace purchases, priority support | Agency, SME (5.3, 5.5) |
| **Enterprise** | Custom (Sales-assisted) | SSO/SAML, unlimited audit retention, dedicated support SLA, self-hosted option, custom RBAC policy engine | Enterprise (5.6) |
| **Lifetime (Founders Deal)** | One-time, limited cohort | Starter-tier features, permanent license | Early-adopter Solo Developers |
| **Bundle (Agency Pack)** | Custom | Multi-Organization management, white-label Admin Console | Agency (5.3) |

**Business Justification:** Pricing decouples cost from MAU (Section 4.4 market gap), instead scaling with organizational sophistication (seats, custom roles, compliance features) — aligning price with the value driver enterprise buyers actually care about (governance and risk reduction), not raw usage volume, which directly counters the #1 competitor pricing complaint identified in market analysis.

---

# 19. Risks

## 19.1 Business Risks
- **R-BIZ-01:** Slow enterprise sales cycle delays BIZ-04. *Mitigation:* Pre-built security review package (SOC 2 evidence, pen-test reports) to shortcut procurement.

## 19.2 Technical Risks
- **R-TECH-01:** Plugin Architecture flaw discovered post-GA requires breaking change. *Mitigation:* Extensive pre-GA dogfooding (three internal vertical products building on Plugin Architecture before external GA, per Success Criteria 1.6.2).
- **R-TECH-02:** Tenant isolation defect. *Mitigation:* Mandatory automated isolation test suite as release gate (Section 15.3); RLS enforced at database layer as defense-in-depth.

## 19.3 Market Risks
- **R-MKT-01:** Incumbent (Supabase/Clerk) rapidly expands scope into Foundation's territory. *Mitigation:* Compress GA timeline for Plugin Marketplace (unique differentiator, Section 4.6) to establish category ownership first.

## 19.4 Legal Risks
- **R-LEG-01:** Data residency requirements in regulated industries (Healthcare persona, Section 21) unmet by initial deployment model. *Mitigation:* Self-hosted deployment model prioritized as Must for Enterprise Scope (Section 7.6).

## 19.5 Operational Risks
- **R-OPS-01:** Support burden from self-hosted deployment diversity. *Mitigation:* Reference Helm/Terraform modules constrain supported topologies; unsupported custom topologies explicitly out of SLA scope.

## 19.6 Mitigation Summary Table

| Risk ID | Severity | Likelihood | Mitigation Owner |
|---|---|---|---|
| R-BIZ-01 | High | Medium | Sales Engineering |
| R-TECH-01 | Critical | Medium | Principal Architect |
| R-TECH-02 | Critical | Low | QA Architecture |
| R-MKT-01 | High | Medium | CPO |
| R-LEG-01 | High | Low | Legal + Product |
| R-OPS-01 | Medium | Medium | DevOps Lead |

---

# 20. Release Plan

Aligned to SF-REL-001 version lifecycle definitions.

```mermaid
gantt
    title Symbiont Foundation Release Plan
    dateFormat  YYYY-MM-DD
    section Alpha
    Core Modules Functional (Internal)     :a1, 2024-06-01, 60d
    section Beta
    Plugin Architecture + CLI Public Beta  :b1, after a1, 60d
    section RC
    Release Candidate + Security Audit     :rc1, after b1, 30d
    section GA
    v1.0 General Availability              :g1, after rc1, 15d
    section LTS
    v2.0 LTS - Enterprise Governance Suite :lts1, after g1, 180d
```

- **Alpha:** Internal dogfooding only; at least one internal vertical product (Section 21) built end-to-end.
- **Beta:** Public, invite-gated; Plugin Marketplace in "submission only" mode (no purchases yet).
- **RC:** Feature-frozen; full security audit (SF-QA-001 §9) and performance baseline (SF-QA-001 §8) required for exit.
- **GA:** Public availability, SLA commitments active, pricing tiers live (Section 18).
- **LTS (v2.0):** Enterprise governance suite, marketplace revenue-share automation; 12-month minimum support window per SF-REL-001 §3.4.
- **Future Versions:** AI-assisted scaffolding, Studio visual composition (Section 3.3 stretch goals).

---

# 21. Future Product Ecosystem

Symbiont Foundation is the **shared substrate**, not a sibling product, to every vertical listed below. Each vertical consumes Foundation Core unmodified and extends behavior exclusively through the Plugin Architecture (PRD-PLUG-001/002) — this is a hard architectural constraint, not a suggestion, enforced by the dogfooding requirement in Section 1.6.2.

```mermaid
flowchart TB
    CORE["Symbiont Foundation Core<br/>(Auth · Org · Team · RBAC · Billing-Ready · Admin)"]

    CORE --> CRM[Symbiont CRM]
    CORE --> COMMERCE[Symbiont Commerce]
    CORE --> ERP[Symbiont ERP]
    CORE --> HEALTH[Symbiont Healthcare]
    CORE --> RESEARCH[Symbiont Research]
    CORE --> LMS[Symbiont LMS]
    CORE --> BOOKING[Symbiont Booking]
    CORE --> INVENTORY[Symbiont Inventory]
    CORE --> CLOUD[Symbiont Cloud]
    CORE --> STUDIO[Symbiont Studio]
    CORE --> CLI2[Symbiont CLI]
    CORE --> AI[Symbiont AI]
```

| Vertical Product | Foundation Reuse | Vertical-Specific Plugin Extensions |
|---|---|---|
| **Symbiont CRM** | Org/Team model → Sales Teams & Territories; RBAC → Pipeline permissions | Deal Pipeline plugin, Contact Enrichment plugin |
| **Symbiont Commerce** | Billing-Ready Architecture (PRD-BILL-001) extended for storefronts; Files Module for product media | Catalog plugin, Checkout plugin, Inventory-sync hook |
| **Symbiont ERP** | Projects Module → Business Units; Audit Log (PRD-LOG-002) → Financial controls | General Ledger plugin, Procurement plugin |
| **Symbiont Healthcare** | Org isolation (PRD-ORG-001) → Facility-level data segregation; Audit Log → HIPAA-aligned access trail | Patient Records plugin, Scheduling plugin (extends Booking) |
| **Symbiont Research** | Teams Module → Research Groups; Files Module → Dataset storage | Data Provenance plugin, Collaboration/Peer-Review plugin |
| **Symbiont LMS** | Org/Team → Institutions/Cohorts; Notifications → Assignment reminders | Course Authoring plugin, Grading plugin |
| **Symbiont Booking** | Projects Module → Resources/Calendars; Notifications → Reminders | Availability Engine plugin, Payments-on-booking hook (via Commerce Billing plugin) |
| **Symbiont Inventory** | Org isolation → Warehouse segregation; Monitoring → Stock-level alerting | Stock Tracking plugin, Supplier Integration plugin |
| **Symbiont Cloud** | *Is* the managed runtime for Foundation itself | Platform Admin Console extensions (PRD-ADMIN-002) |
| **Symbiont Studio** | Plugin Architecture → Visual composition targets Extension Points directly | Low-code plugin composer, consumes PRD-PLUG-002 catalog |
| **Symbiont CLI** | *Is* the Foundation's own CLI (Section 8.14), extended per-vertical via custom command plugins | Vertical-specific scaffolding templates |
| **Symbiont AI** | Consumes Audit Log + Usage Metering (PRD-MON-002) for anomaly detection; Extension Points for AI-assisted scaffolding (Section 3.3) | Natural-language plugin generator, Support co-pilot in Admin Console |

**Governing principle:** If a vertical product ever requires modifying Foundation Core to function, that is treated as a **Foundation architecture defect**, escalated to the Principal Architect, and resolved by adding a new Extension Point — never by a vertical-specific Core fork. This principle is the direct operationalization of the Strategic Importance stated in Section 1.7.

---

# 22. Appendices

## 22.1 Glossary

| Term | Definition |
|---|---|
| Core | The always-loaded, non-optional subset of Foundation functionality. |
| Module | An independently testable, bounded unit of Core functionality. |
| Plugin | A packaged extension registered against a defined Extension Point. |
| Extension Point | A stable hook in Core where Plugin behavior attaches. |
| Tenant | An Organization-scoped data isolation boundary. |
| Bounded Context | A domain boundary per SF-ARCH-001's service decomposition. |
| Entitlement | A processor-agnostic representation of what a Plan permits an Organization to do. |

## 22.2 Definitions
Priority terms follow MoSCoW (Must/Should/Could/Won't) as defined in SF-ENG-001 Engineering Manual, Section "Prioritization Standards."

## 22.3 Architecture References
- SF-ARCH-001 — Foundation Architecture
- SF-DB-001 — Database Architecture
- SF-API-001 — API Architecture
- SF-PLUGIN-001 — Plugin Architecture
- SF-DESIGN-001 — Design System
- SF-ENG-001 — Engineering Manual
- SF-QA-001 — QA Strategy
- SF-REL-001 — Versioning and Release Policy

## 22.4 Referenced Engineering Documents
All documents listed in 22.3 are considered **normative** — where this PRD and a referenced architecture document conflict, the conflict is escalated to the Principal Architect and CPO jointly for resolution; neither document silently overrides the other.

## 22.5 Engineering Standards
Coding standards, review requirements, and branching strategy per SF-ENG-001. Test coverage floors and CI gates per SF-QA-001 §17, §22.

## 22.6 Decision Log

| Date | Decision | Rationale |
|---|---|---|
| 2024-04-02 | Foundation ships as open-core, not fully open-source | Preserves Enterprise-tier monetization while enabling self-serve evaluation (Section 6.2) |
| 2024-04-18 | RLS enforced at database layer, not application-only | Defense-in-depth against tenant isolation defects (R-TECH-02) |
| 2024-05-01 | No privileged internal-only plugin API | Forces architectural discipline; validated via internal dogfooding (Section 2.2) |

## 22.7 Revision History

| Version | Date | Author | Description |
|---|---|---|---|
| 1.0.0 | Current | Chief Product Officer | Initial baseline PRD |

## 22.8 Assumptions
- Postgres RLS performance at 100K+ tenant scale meets NFR-SCALE-02 (to be validated under load testing, SF-QA-001 §12).
- Enterprise buyers will accept self-hosted deployment as a substitute for full SaaS multi-tenancy where data residency demands it.

## 22.9 Dependencies
Foundation GA is dependent on: SF-PLUGIN-001 finalization, SOC 2 Type I audit engagement completion, Stripe billing plugin reference implementation (PRD-BILL-002).

## 22.10 Open Questions
- OQ-01: Should Marketplace revenue-share be flat-rate or tiered by plugin category? (Owner: CPO + Finance, resolve pre-Beta)
- OQ-02: Native mobile SDK — build in-house or partner? (Owner: Principal Architect, resolve by v1.x planning)

## 22.11 Future Improvements
- ABAC policy layer (Section 8.2 future enhancement)
- WASM sandboxing for marketplace plugins (Section 8.9 future enhancement)
- AI-assisted scaffolding (Section 3.3, Section 21 Symbiont AI integration)

---

**End of Document — SF-PRD-001 v1.0.0**
*This PRD is a controlled document. Material changes require CPO and Principal Architect co-sign per the Decision Log process (Appendix 22.6).*
# Symbiont Foundation: Official Versioning and Release Policy

**Document ID:** REL-POL-001  
**Version:** 2.4.0  
**Effective Date:** October 24, 2023  
**Owner:** Release Engineering Lead & Core Governance Committee  
**Classification:** Enterprise Standard (Public / Engineering Internal)  

---

## 1. Purpose and Scope

This policy governs the versioning, release mechanics, lifecycle management, and communication protocols for all software artifacts produced by Symbiont Foundation. As a foundation ecosystem powering mission-critical distributed infrastructure, absolute reliability, contract stability, and predictable operational lifecycles are paramount. 

This policy applies to all core services, client SDKs, APIs, command-line interfaces (CLIs), and foundational infrastructure components developed and maintained by Symbiont Foundation engineers and open-source contributors.

---

## 2. Semantic Versioning Specification

Symbiont Foundation strictly adheres to **Semantic Versioning 2.0.0 (SemVer)**. Every public release artifact is assigned an immutable version identifier formatted as:

$$\text{MAJOR}.\text{MINOR}.\text{PATCH}-\text{PRERELEASE}+\text{BUILDMETADATA}$$

### 2.1 Version Increment Rules
*   **MAJOR (`X.0.0`):** Incremented when incompatible API changes, schema alterations, or breaking architectural updates are introduced.
*   **MINOR (`0.Y.0`):** Incremented when backward-compatible functionality, endpoints, or features are added, or when internal deprecation markers are applied.
*   **PATCH (`0.0.Z`):** Incremented when backward-compatible bug fixes, security patches, or internal performance optimizations are shipped.

### 2.2 Pre-release Identifiers
Pre-release builds must append a hyphen and a dot-separated alphanumeric identifier:
*   **Alpha (`X.Y.Z-alpha.N`):** Feature-incomplete builds deployed to isolated development environments for internal verification.
*   **Beta (`X.Y.Z-beta.N`):** Feature-complete builds deployed to staging environments for integration, contract, and chaos testing.
*   **Release Candidate (`X.Y.Z-rc.N`):** Production-ready builds undergoing final soak testing and external stakeholder sign-off. Zero feature additions permitted.

---

## 3. Release Taxonomy & Cadence

| Release Type | Target Cadence | Branch Origin | Target Audience | Support Window |
| :--- | :--- | :--- | :--- | :--- |
| **Major Release** | Annual (Q4) | `release/vX.0` | Global Ecosystem | 36 Months (via LTS) |
| **Minor Release** | Monthly | `release/vX.Y` | Active Upgraders | Current Major Cycle |
| **Patch Release** | Bi-Weekly / On-Demand | `release/vX.Y` | All Users | Current Minor Cycle |
| **LTS Release** | Annual (Designated Major) | `lts/vX.0` | Enterprise / Mission-Critical | 36 Months |
| **Hotfix Release** | Immediate (< 24h SLA) | `hotfix/*` | Affected Deployments | Rolled into next Patch |
| **Security Release** | Immediate (CVSS Driven) | `sec/*` | All Supported Versions | Immediate Deployment |

### 3.1 Long-Term Support (LTS)
Every designated Major release (`X.0.0`) becomes an LTS release upon stabilization. LTS releases guarantee:
*   **No breaking changes** or API modifications for 36 months.
*   Backporting of all **Critical** and **High** security patches.
*   Backporting of critical data-corruption or deadlock fixes.
*   No feature backports; absolute functional stability is preserved.

---

## 4. Backward Compatibility & Deprecation Governance

As foundational software, Symbiont prioritizes non-breaking evolution. Breaking changes are considered architectural failures unless approved via formal Request for Comment (RFC) procedures.

```mermaid
graph LR
    A[Feature Introduced] --> B[Active Support]
    B --> C[Deprecation Announced<br/>Minor Release vX.Y]
    C -->|Minimum 12 Months / 2 Minor Cycles| D[Removal Executed<br/>Major Release vX+1.0]
```

### 4.1 Deprecation Policy
1.  **Notification:** Deprecations must be formally announced in a Minor release release notes and marked in code via standardized attributes (e.g., `@Deprecated`, runtime warning headers `X-Symbiont-Deprecated: true`).
2.  **Grace Period:** Deprecated features, APIs, or configuration flags must remain fully functional for a **minimum of 12 months** or **two Minor release cycles**, whichever is longer.
3.  **Removal:** Removal of deprecated components is strictly restricted to **Major releases**.

### 4.2 Breaking Changes
A breaking change is defined as any change that requires a consumer to modify their code, configuration, or data schemas to upgrade safely.
*   **Prohibition:** Breaking changes are strictly prohibited in Minor and Patch releases.
*   **Approval Gate:** Any proposed breaking change requires unanimous approval from the Core Governance Committee and must be backed by a comprehensive **Migration Strategy**.

### 4.3 Migration Strategy Requirements
Before shipping a Major release containing breaking changes, release engineering must deliver:
*   **Automated Codemods / Scripts:** CLI tools to programmatically migrate client configurations or database schemas.
*   **Dual-Write / Compatibility Layers:** Intermediate network shims or proxy modes allowing progressive upgrades without downtime.
*   **Step-by-Step Upgrade Guide:** Exhaustive, validated documentation detailing pre-flight checks, upgrade steps, and verification procedures.

---

## 5. Release Execution & Automation

### 5.1 Trunk-Based Development & Feature Flags
Symbiont operates on a **Trunk-Based Development** model. `main` is always deployable.
*   **Decoupling Deployment from Release:** All incomplete or unverified features must be wrapped in **Feature Flags** (via LaunchDarkly/Unleash).
*   **Flag Governance:** Flags must default to `OFF` in staging and production. Stale feature flags must be removed within two sprint cycles post-GA enablement.

### 5.2 CI/CD Release Pipeline
Releases are entirely automated; manual artifact generation is strictly prohibited and violates compliance.

```mermaid
graph TD
    A[Developer Tag Commit / PR Merge] --> B[CI: Lint, Unit & Mutation Tests]
    B --> C[CI: Consumer-Driven Contract Tests]
    C --> D[CI: SAST, SCA & Container Scan]
    D --> E[Artifact Build & Sign Cosign/SLSA L3]
    E --> F[Deploy to Staging Environment]
    F --> G[Automated DAST, E2E & Chaos Experiments]
    G --> H{Release Gate Sign-off}
    H -->|Pass| I[Promote to Production Canary 5%]
    I --> J[Automated Telemetry Verification 4h]
    J -->|Healthy| K[Progressive Rollout 25% -> 100%]
    J -->|Anomalous| L[Automated Rollback Triggered]
```

### 5.3 Git Tagging Standards
*   All releases must be tagged directly on the merge commit of the release branch.
*   Tags must use annotated Git tags (`git tag -a v2.4.0 -m "Release v2.4.0"`).
*   Tags are protected rulesets; force-pushing or deleting tags is restricted to the Release Engineering Lead under emergency audit control.

---

## 6. Emergency Protocols: Hotfixes & Security Releases

### 6.1 Hotfix Process
Hotfixes address production-impacting incidents (Sev-1) that cannot wait for the standard bi-weekly Patch cadence.
1.  **Branching:** Branch directly from the tagged release commit (`git checkout -b hotfix/v2.4.1 v2.4.0`).
2.  **Scope:** Contain *only* the absolute minimum code required to mitigate the incident.
3.  **Validation:** Must pass fast-track regression, targeted integration tests, and security scans.
4.  **Backporting:** Once verified and deployed, the fix must immediately be cherry-picked back to `main` and any active LTS branches.

### 6.2 Security Releases
Security vulnerabilities identified via internal auditing, bug bounties, or CVE disclosures follow an out-of-band workflow:
*   **Embargo Period:** Patches are developed in private forks/repositories under strict access control.
*   **CVSS SLAs:**
    *   **Critical (9.0 - 10.0):** Patch developed, verified, and shipped within **24 hours**.
    *   **High (7.0 - 8.9):** Patch shipped within **72 hours**.
    *   **Medium (4.0 - 6.9):** Shipped in the next scheduled Patch release.
*   **Simultaneous Disclosure:** The security patch release occurs concurrently with the publication of the official GitHub Security Advisory (GHSA) and CVE assignment.

---

## 7. Rollback Strategy

Every release must be engineered for reversible execution. Forward-only deployments are strictly prohibited for core foundation services.

### 7.1 Automated Rollback Triggers
The deployment controller will automatically abort and roll back a release if any of the following thresholds are breached during Canary evaluation:
*   **Error Rate:** HTTP `5xx` or gRPC internal errors increase by > 0.05% above baseline.
*   **Latency:** P99 request latency degrades by > 15% over a 15-minute window.
*   **Contract Violations:** Any runtime consumer-driven contract verification failure is logged.

### 7.2 Execution Mechanics
*   **Stateless Services:** Traffic is instantaneously shifted back to the previous stable ReplicaSet/Task Definition (Blue/Green switch < 5 seconds).
*   **Stateful Services / Databases:** Schemas must adhere to the **Expand and Contract** pattern. Database changes must be forward-compatible with the $N-1$ version of the application code, ensuring instant rollback capability without data loss.

---

## 8. Communication & Documentation Standards

### 8.1 Changelog Standards
We strictly adhere to [Keep a Changelog 1.1.0](https://keepachangelog.com/). The `CHANGELOG.md` is automatically generated during the CI release pipeline by parsing developer commit messages conforming to the **Conventional Commits** specification (`feat:`, `fix:`, `perf:`, `sec:`, `deprecation:`).

#### Standard Sections Required:
*   `Added` for new features.
*   `Changed` for changes in existing functionality.
*   `Deprecated` for soon-to-be removed features.
*   `Removed` for now removed features.
*   `Fixed` for any bug fixes.
*   `Security` in case of vulnerabilities.

### 8.2 Customer & Ecosystem Notification Process

| Event Type | Timeline | Notification Channel | Responsible Party |
| :--- | :--- | :--- | :--- |
| **Major Release GA** | 60 days prior | Engineering Blog, Email Broadcast, Developer Portal | Product Marketing / DevRel |
| **Minor Release** | On release day | GitHub Release, Discord/Slack Announce Channel | Release Automation Bot |
| **Patch Release** | On release day | GitHub Release, RSS Feed | Release Automation Bot |
| **Security Advisory** | Immediate | Direct Security Email List, GHSA Advisory, CVE Board | Security Engineering Lead |
| **Deprecation Notice** | 12 months prior | Compiler/API Warnings, Release Notes, Direct Outreach | Product Management |

---

## 9. Version Lifecycle & End-of-Life (EOL)

Every version progresses through four distinct phases:

```
[ Active Development ] ---> [ Active Maintenance ] ---> [ Security-Only Support ] ---> [ End of Life (EOL) ]
      (Current Minor)        (Current Major / LTS)           (LTS Years 2-3)             (Archived / No Support)
```

1.  **Active Development:** The latest minor release receiving all new features, bug fixes, and performance improvements.
2.  **Active Maintenance:** Prior minor releases within the current major cycle, receiving routine bug fixes and security patches.
3.  **Security-Only Support:** Older LTS versions receiving only Critical/High vulnerability fixes.
4.  **End of Life (EOL):** The version is formally deprecated. No patches, support, or updates will be generated. Images and artifacts remain in registries for historical reproduction only.

---

## 10. Governance and Enforcement

*   **Exceptions:** Any deviation from this policy (e.g., emergency breaking change required to resolve an unmitigable zero-day vulnerability) requires formal written sign-off from the **Principal QA Architect**, **Release Engineering Lead**, and **Chief Technology Officer**.
*   **Enforcement:** CI/CD pipelines enforce this policy programmatically via automated semantic validation tools (`semantic-release`, `commitlint`), contract verifiers (`Pact`), and deployment gates. Manual overrides trigger critical audit alerts.

---

## 11. Concrete Examples

### Example A: Safe Feature Addition
*   **Current State:** Latest release is `v2.4.1`.
*   **Change:** A developer adds a new, non-breaking GraphQL query endpoint `getSymbiontNodeStatus()` to the public API.
*   **Resulting Version:** `v2.5.0` (Minor increment).
*   **Action:** Merged to `main`. CI runs full regression. Deployed via Canary. Changelog automatically populated under `### Added`.

### Example B: Architectural Breaking Change
*   **Current State:** Latest release is `v2.8.4`.
*   **Change:** Engineering decides to replace the core authentication token format from JWT to PASETO, invalidating all existing active client tokens without a fallback mechanism.
*   **Governance Action:** 
    1. RFC submitted and approved.
    2. Deprecation header added to `v2.9.0` warning JWT is deprecated.
    3. 12 months elapse.
*   **Resulting Version:** `v3.0.0-rc.1` deployed to staging, followed by `v3.0.0` GA.
*   **Action:** Requires major release broadcast, migration script delivery, and immediate establishment of `v2.x` as a 36-month LTS branch (`lts/v2.0`).
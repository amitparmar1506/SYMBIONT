# Symbiont Foundation — Complete Testing Strategy

**Document Owner:** Principal QA Architect
**Status:** Approved Baseline (v1.0)
**Scope:** End-to-end quality strategy across platform, protocol, SDKs, APIs, and UI surfaces.

---

## 1. Testing Philosophy

Symbiont Foundation operates as a **trust-critical distributed system**. Our testing philosophy is anchored in three principles:

1. **Shift-Left + Shift-Right Symmetry** — Defects prevented in design cost 100× less than in production. We invest equally in early validation (contracts, TDD, static analysis) and production observability (synthetic monitoring, chaos, canary analysis).
2. **Trust Through Verification** — Every claim (functional, security, performance) must be independently reproducible via automated tests. "It works on my machine" is a defect.
3. **Quality is a Shared Contract** — QA architects the safety net; engineers own test authorship; SRE owns runtime signal; Product owns acceptance criteria. QA does not "gate" — QA *equips*.

**Core tenets:**
- Tests are first-class code (reviewed, versioned, refactored).
- Flaky tests are P1 bugs.
- Every bug fixed = at least one new automated test.
- Prefer fast, deterministic tests over exhaustive slow ones.

---

## 2. Testing Pyramid

```
                    ▲
                   ╱ ╲     Manual Exploratory (~2%)
                  ╱───╲    Chaos / Game Days (~3%)
                 ╱─────╲   E2E / UI (~5%)
                ╱───────╲  Contract + API (~15%)
               ╱─────────╲ Integration (~20%)
              ╱───────────╲Unit (~55%)
             ─────────────
```

| Layer | Target % | Execution Time Budget | Owner |
|---|---|---|---|
| Unit | 55% | < 5 min full suite | Dev |
| Integration | 20% | < 15 min | Dev + QA |
| Contract | 10% | < 3 min | Dev |
| API | 5% | < 10 min | QA |
| UI/E2E | 5% | < 20 min critical path | QA |
| Chaos / Exploratory | 5% | Scheduled / on-demand | SRE + QA |

**Rejected inversion patterns:** Ice-cream cone (UI-heavy), hourglass (missing integration).

---

## 3. Unit Testing

**Objective:** Verify pure logic in isolation, deterministically, at millisecond speed.

- **Frameworks:**
  - TypeScript/Node: **Vitest** (preferred), Jest (legacy)
  - Rust (protocol/core): `cargo test` + `proptest` for property-based
  - Python (data/ML): **pytest** + `hypothesis`
  - Go (services): built-in `testing` + `testify`
- **Standards:**
  - AAA pattern (Arrange, Act, Assert)
  - One assertion concept per test
  - Mocks only at architectural boundaries (I/O, network, clock)
  - Deterministic clocks (`sinon.useFakeTimers`, `MockClock`)
- **Coverage floor:** 85% line, 80% branch for `core/`, `protocol/`, `crypto/`
- **Property-based testing** mandatory for: serialization, cryptographic primitives, state machines.

---

## 4. Integration Testing

**Objective:** Verify collaboration between internal modules and real infrastructure (DBs, caches, queues).

- **Approach:** Testcontainers for ephemeral Postgres, Redis, Kafka, IPFS nodes.
- **Test scope:**
  - Service ↔ DB persistence & migrations
  - Service ↔ Message broker (publish/consume semantics)
  - Cross-module workflows within a bounded context
- **Data:** Seeded via fixtures; each test in its own transaction (rolled back).
- **Frameworks:** Vitest + Testcontainers-node, pytest + `pytest-docker`, Rust `sqlx::test`.
- **Anti-patterns:** No shared mutable state between tests; no reliance on external staging endpoints.

---

## 5. Contract Testing

**Objective:** Prevent breaking changes between producer/consumer services and SDKs.

- **Tool:** **Pact** (consumer-driven) + **Pact Broker** hosted internally.
- **Coverage:**
  - Every internal microservice pair
  - Every published SDK (JS, Python, Rust, Go) vs. public API
  - Webhook payloads (Symbiont → partner endpoints)
- **Schema contracts:**
  - REST: OpenAPI 3.1 validated in CI
  - gRPC/Protobuf: `buf breaking` check
  - Events: JSON Schema + Avro registry (Confluent Schema Registry)
- **Gate:** Producer cannot deploy if consumer contract verification fails.

---

## 6. API Testing

**Objective:** Validate REST/GraphQL/gRPC endpoints against specification and behavior.

- **Tools:** **Postman/Newman**, **Schemathesis** (fuzz from OpenAPI), **k6** for functional runs, **Playwright APIRequest** for auth flows.
- **Categories:**
  - Positive/negative path
  - Auth & authz matrix (role × endpoint)
  - Rate limiting & quotas
  - Pagination, filtering, sorting invariants
  - Idempotency key behavior
  - Error envelope compliance (RFC 7807)
- **Test suite structured by:** Domain → Endpoint → Scenario.
- **Contract drift detection:** Schemathesis nightly against staging.

---

## 7. UI Testing

**Objective:** Validate end-user journeys across web/mobile.

- **Framework:** **Playwright** (web), **Detox** (React Native), **Storybook + Chromatic** (visual regression per component).
- **Layers:**
  1. **Component tests** (Storybook interactions) — 70% of UI test volume
  2. **Page-level integration** (mocked APIs via MSW) — 25%
  3. **True E2E** (real backend on ephemeral env) — 5%, restricted to critical journeys
- **Critical journeys (E2E-mandatory):**
  - Onboarding + KYC
  - Wallet connect + first transaction
  - Governance proposal & vote
  - Delegation flow
  - Emergency withdrawal
- **Selectors:** `data-testid` only; no CSS/XPath coupling.
- **Visual regression:** Chromatic + Percy on PR builds.

---

## 8. Performance Testing

**Objective:** Ensure latency, throughput, and resource usage meet SLOs.

- **SLOs (baseline):**
  - p50 API latency < 100ms, p99 < 500ms
  - Transaction submission < 1.5s p95
  - UI TTI < 2.5s on 4G
- **Tools:** **k6** (load), **Grafana k6 Cloud**, **Lighthouse CI**, **WebPageTest**.
- **Profiling:** `pprof`, `clinic.js`, `flamegraph` for hotspot analysis.
- **Cadence:**
  - Perf smoke on every PR (10-user, 60s)
  - Full perf suite nightly on staging
  - Baseline perf report per release

---

## 9. Security Testing

**Objective:** Defense-in-depth verification across code, dependencies, infra, and runtime.

| Layer | Tool | Frequency |
|---|---|---|
| SAST | **Semgrep**, **CodeQL** | Every PR |
| DAST | **OWASP ZAP**, **Burp Suite Enterprise** | Nightly staging |
| SCA (deps) | **Snyk**, **Dependabot**, `cargo audit` | Continuous |
| Container scan | **Trivy**, **Grype** | Build-time |
| IaC scan | **Checkov**, **tfsec** | PR |
| Secrets | **Gitleaks**, **TruffleHog** | Pre-commit + CI |
| Fuzzing | `cargo-fuzz`, `AFL++` for protocol/crypto | Continuous cluster |
| Smart contract | **Slither**, **Mythril**, **Foundry invariant tests**, **Certora** formal verification | Every contract PR |
| Pentest | External firm | Quarterly + pre-major-release |
| Bug bounty | **Immunefi** (protocol) + **HackerOne** (surface) | Continuous |

- **Threat modeling** (STRIDE) mandatory per new service.
- **Zero critical/high CVEs** to production; SLA: critical <24h, high <7d.

---

## 10. Accessibility Testing

**Objective:** WCAG 2.2 AA conformance across all user-facing surfaces.

- **Automated:** **axe-core** integrated in Playwright + Storybook; **Lighthouse a11y** in CI.
- **Manual:** Screen reader (NVDA, VoiceOver, TalkBack) monthly audits.
- **Standards:**
  - Keyboard navigation for all interactive elements
  - Contrast ratio ≥ 4.5:1 (text), 3:1 (UI)
  - Focus visible; skip links; landmark regions
  - Reduced-motion & high-contrast modes tested
- **Gate:** No accessibility regressions permitted in production releases.

---

## 11. Cross-browser Testing

**Support matrix:**

| Browser | Versions | Priority |
|---|---|---|
| Chrome | Last 2 | Tier 1 |
| Safari | Last 2 (macOS + iOS) | Tier 1 |
| Firefox | Last 2 | Tier 1 |
| Edge | Last 2 | Tier 2 |
| Samsung Internet | Latest | Tier 2 |
| Brave | Latest | Tier 2 (crypto users) |

- **Tools:** **BrowserStack** / **Sauce Labs** for real devices; Playwright multi-browser project config.
- **Cadence:** Tier 1 every PR (headless); Tier 2 nightly; real-device weekly.

---

## 12. Load Testing

**Objective:** Validate system under expected + peak realistic load.

- **Profiles:**
  - **Baseline:** average production traffic
  - **Peak:** 3× baseline (launch, market events)
  - **Sustained:** peak held for 4 hours (soak test)
- **Tool:** k6 with distributed executors on k8s.
- **Metrics tracked:** RPS, latency percentiles, error rate, saturation (CPU, mem, connection pools), DB query times.
- **Cadence:** Weekly on staging; pre-release mandatory.

---

## 13. Stress Testing

**Objective:** Find breaking points and validate graceful degradation.

- **Approach:** Ramp until failure; measure knee-point and recovery.
- **Scenarios:**
  - 10× traffic burst (thundering herd)
  - DB connection exhaustion
  - Payload size limits (max message, max batch)
  - Sustained CPU saturation
- **Assertions:**
  - Circuit breakers open correctly
  - No cascading failures across services
  - System recovers within RTO after load removed

---

## 14. Chaos Engineering

**Objective:** Build confidence in resilience through controlled failure injection.

- **Platform:** **Chaos Mesh** (k8s), **Gremlin**, **AWS FIS**.
- **Steady-state hypothesis** defined per experiment.
- **Experiments (Game Days quarterly):**
  - Pod kills (random & targeted)
  - Network latency injection (100ms–5s)
  - DNS failures
  - AZ outage simulation
  - DB primary failover
  - Redis eviction storms
  - Clock skew
  - Certificate expiration
- **Governance:** Every experiment has abort criteria and rollback plan. Blast radius controlled (start in staging → prod dark → prod live).

---

## 15. Regression Testing

**Objective:** Ensure changes don't break existing functionality.

- **Strategy:**
  - **Automated regression pack** = full unit + integration + contract + API + critical E2E (runs on every merge to main).
  - **Risk-based selection** for hotfixes (test impact analysis via **Launchable** or custom coverage-diff).
  - **Bug-derived tests:** Every fixed defect adds a regression test tagged `@regression:BUG-ID`.
- **Full regression cycle:** Nightly on main; on-demand pre-release.

---

## 16. CI Testing

**Pipeline stages (fail-fast ordering):**

```
1. Lint + Format          (< 30s)
2. Static Analysis + SAST (< 2m)
3. Unit Tests             (< 5m)
4. Contract Tests         (< 3m)
5. Build + Container      (< 5m)
6. Integration Tests      (< 15m)
7. Security Scans         (< 5m parallel)
8. Deploy to Ephemeral    (< 3m)
9. API + E2E Smoke        (< 10m)
10. Perf Smoke            (< 2m)
```

- **Platform:** GitHub Actions + self-hosted runners; **Buildkite** for heavy jobs.
- **Parallelization:** Test sharding via Playwright/Vitest projects.
- **Cache:** Turborepo + remote cache; Docker layer cache.
- **Ephemeral environments:** One per PR via Argo CD + preview namespaces.

---

## 17. Code Coverage

| Scope | Line | Branch | Mutation Score |
|---|---|---|---|
| Core protocol / crypto | 90% | 85% | 75% (Stryker) |
| Backend services | 85% | 80% | 60% |
| Frontend components | 80% | 75% | — |
| SDKs | 90% | 85% | 70% |
| Scripts / tooling | 60% | — | — |

- **Tools:** `c8`/Istanbul, `tarpaulin` (Rust), `coverage.py`, `go test -cover`.
- **Reporting:** Codecov with PR annotations; coverage regressions block merge.
- **Mutation testing** (Stryker, `cargo-mutants`) nightly to detect assertion-weak tests.

---

## 18. Testing Tools (Consolidated)

| Category | Primary | Secondary |
|---|---|---|
| Unit | Vitest, pytest, cargo test | Jest, Go testing |
| Integration | Testcontainers | Docker Compose |
| Contract | Pact | Buf, JSON Schema |
| API | Schemathesis, Postman | REST-assured |
| E2E UI | Playwright | Cypress (legacy) |
| Visual | Chromatic, Percy | — |
| Mobile | Detox, Maestro | Appium |
| Perf | k6, Lighthouse CI | Gatling |
| Security | Semgrep, ZAP, Snyk, Slither | CodeQL, Burp |
| Chaos | Chaos Mesh, Gremlin | Litmus |
| Fuzzing | cargo-fuzz, Schemathesis | AFL++ |
| Observability | Grafana, Datadog, Sentry, OpenTelemetry | Honeycomb |
| Test Management | TestRail | Xray (Jira) |

---

## 19. Automation Strategy

- **Automate by risk × frequency × stability.** High-risk + high-frequency + stable → automate first.
- **Ownership:** Devs write unit/integration/contract; QA owns E2E/API frameworks; SRE owns chaos/perf infra.
- **Design principles:**
  - Page Object Model / Screen Object for UI
  - Test-data-as-code (factories, not fixtures)
  - Independent, parallelizable tests
  - Explicit waits, never `sleep()`
- **Flaky test policy:** Quarantine after 3 flakes in 7 days; owner has 5 business days to fix or delete.
- **Automation KPIs:** % automated regression, mean feedback time, flake rate < 1%.

---

## 20. Test Data Management

- **Principles:** Realistic, minimal, isolated, disposable, compliant.
- **Approaches:**
  - **Factories** (`Fishery`, `factory_boy`) for programmatic generation
  - **Synthetic data generation** for volume (Faker, custom generators for on-chain data)
  - **Production data**: never used raw; **anonymized snapshots** via Tonic.ai / custom PII scrubber
- **Isolation:** Per-test schema/namespace in integration; per-suite tenants in E2E.
- **Secrets:** Vault-injected at runtime; never in repo; test-only credentials.
- **Compliance:** GDPR/CCPA — no PII outside prod; data retention 30d in non-prod.

---

## 21. Bug Lifecycle

```
New → Triaged → Prioritized → In Progress → In Review →
   → In Test → Verified → Closed
                    ↘ Reopened ↗
```

**Severity × Priority matrix:**

| Sev | Definition | SLA (fix) |
|---|---|---|
| S1 | Data loss, security breach, outage | < 4h |
| S2 | Major feature broken, no workaround | < 2 days |
| S3 | Feature degraded, workaround exists | < 2 weeks |
| S4 | Cosmetic / minor | Backlog |

**Requirements per bug:**
- Reproduction steps, environment, expected vs. actual, logs/screenshots
- Root cause analysis (5 Whys) for S1/S2
- Regression test authored before close
- Post-mortem (blameless) for all S1

**Tooling:** Jira + Linear; Sentry auto-creates issues; PagerDuty for S1.

---

## 22. Release Gates

**Mandatory gates for production promotion:**

1. ✅ All CI stages green on release candidate
2. ✅ Coverage ≥ threshold; no regression
3. ✅ Zero open S1/S2 bugs
4. ✅ Security scan clean (no critical/high)
5. ✅ Contract tests passing against production consumers
6. ✅ Performance smoke within SLO budget (no >10% regression)
7. ✅ Accessibility scan clean
8. ✅ Smart contract audit sign-off (if applicable)
9. ✅ Runbook + rollback plan reviewed
10. ✅ Feature flags configured; canary plan defined

**Deployment strategy:** Canary (5% → 25% → 50% → 100%) with automated rollback on SLO breach (via Argo Rollouts + Prometheus analysis).

---

## 23. Quality Metrics

**Leading indicators:**
- Test coverage %, mutation score
- Flake rate
- Mean CI feedback time
- % PRs with tests
- Static analysis debt trend

**Lagging indicators:**
- Escaped defects (bugs found in prod / total bugs)
- MTTR (mean time to restore)
- Change failure rate (DORA)
- Deployment frequency (DORA)
- Lead time for changes (DORA)
- Customer-reported bugs / release
- Availability (SLO attainment %)

**Targets (Year-1):**
- Escaped defect rate < 5%
- Change failure rate < 15%
- MTTR < 30 min
- Availability ≥ 99.95%
- Flake rate < 1%

**Reporting:** Live Grafana dashboard; weekly quality review; monthly executive scorecard.

---

## 24. Future Scaling Strategy

**Horizon 1 (0–6 months): Foundation**
- Establish test pyramid baselines, CI < 20 min, coverage thresholds enforced
- Contract testing across all services
- Bug bounty live

**Horizon 2 (6–18 months): Scale**
- **Test impact analysis** — run only tests affected by diff (Launchable / Bazel)
- **AI-assisted test generation** (Copilot for unit, Diffblue-style for Java-analog, LLM-based E2E draft)
- **Self-healing UI tests** (Playwright + healenium-style selectors)
- **Ephemeral prod-like environments** on demand (< 5 min spin-up)
- **Formal verification** expanded across critical protocol invariants (TLA+, Certora)

**Horizon 3 (18–36 months): Autonomous Quality**
- **Continuous verification in production** (progressive delivery + auto-rollback everywhere)
- **Chaos-as-a-service** integrated into every service's SLO validation
- **Predictive quality** — ML models flag risky PRs before merge based on historical defect data
- **Distributed test grid** (100k+ tests in < 5 min via massive parallelism)
- **Shift-right maturity:** Real-user monitoring drives test prioritization

**Organizational scaling:**
- Ratio target: 1 QA architect per 30 engineers (embedded, not gatekeeping)
- **Quality guilds** cross-team for shared frameworks
- **Testing Center of Excellence** owning tooling, standards, training
- Quarterly external audit of quality practices

---

**End of Document**
*This strategy is a living document — reviewed quarterly, evolved continuously.*
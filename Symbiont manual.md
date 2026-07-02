

# Symbiont Foundation — Engineering Standards Manual

**Codename:** Meridian
**Version:** 2.0.0
**Classification:** Internal — All Engineering Staff
**Effective Date:** 2025-01-15
**Owner:** Office of the Engineering Director
**Review Cadence:** Quarterly

---

> *"Standards are not constraints on creativity. They are the foundation that makes creativity sustainable at scale."*

---

## Table of Contents

1. [Engineering Culture & Philosophy](#1-engineering-culture--philosophy)
2. [Naming Conventions](#2-naming-conventions)
3. [Folder & Project Structure](#3-folder--project-structure)
4. [Architecture Rules](#4-architecture-rules)
5. [Coding Style](#5-coding-style)
6. [Documentation Standards](#6-documentation-standards)
7. [Git Workflow & Branch Strategy](#7-git-workflow--branch-strategy)
8. [Commit Message Standards](#8-commit-message-standards)
9. [Pull Request Standards](#9-pull-request-standards)
10. [Code Review Checklist](#10-code-review-checklist)
11. [Testing Rules](#11-testing-rules)
12. [Security Rules](#12-security-rules)
13. [Performance Rules](#13-performance-rules)
14. [Logging Rules](#14-logging-rules)
15. [Error Handling](#15-error-handling)
16. [Dependency Management](#16-dependency-management)
17. [Configuration Management](#17-configuration-management)
18. [Secrets Management](#18-secrets-management)
19. [Code Smells & Anti-Patterns](#19-code-smells--anti-patterns)
20. [Refactoring Guidelines](#20-refactoring-guidelines)
21. [Release Process](#21-release-process)
22. [Developer Onboarding](#22-developer-onboarding)

---

## 1. Engineering Culture & Philosophy

### 1.1 Core Principles

These principles are listed in priority order. When two principles conflict, the higher-ranked one wins.

| Rank | Principle | What It Means in Practice |
|------|-----------|---------------------------|
| 1 | **Correctness over speed** | A slow correct system beats a fast wrong one. Never ship known-broken behavior. |
| 2 | **Clarity over cleverness** | Write code that a new hire can debug at 2 AM during an incident. |
| 3 | **Explicit over implicit** | Declare intent. Named constants over magic numbers. Typed contracts over `any`. |
| 4 | **Small, reversible changes** | Prefer 10 small PRs over 1 massive rewrite. Make rollback trivial. |
| 5 | **Ownership is end-to-end** | If you built it, you monitor it, you page for it, you improve it. |
| 6 | **Automate the repeatable** | If a human does it twice, a machine should do it forever. |
| 7 | **Measure before optimizing** | No performance work without a profile, a benchmark, and a target number. |

### 1.2 Decision-Making Framework

When making architectural or technical decisions, apply this hierarchy:

```
1. Does it serve the user?
2. Does it protect the system?
3. Is it maintainable by the team?
4. Is it consistent with existing patterns?
5. Is it the simplest approach that works?
```

If any answer is "no" to an earlier question and "yes" to a later one, reconsider.

### 1.3 Technical Disagreement Resolution

```
Step 1: Discuss in the PR / design doc
Step 2: If unresolved → Write an RFC with tradeoff analysis
Step 3: If unresolved → Tech Lead makes the call, documents reasoning
Step 4: Disagree and commit — no guerrilla rewrites
```

Every significant decision is recorded in the **Architecture Decision Records** (`docs/adr/`) directory.

### 1.4 Definition of Done

No work item is considered complete unless:

- [ ] Code compiles and all tests pass
- [ ] Unit test coverage meets threshold (≥80% line, ≥70% branch)
- [ ] Integration tests cover the happy path + primary error paths
- [ ] Documentation updated (API docs, ADRs, README if applicable)
- [ ] Security review complete (for auth, data access, external input)
- [ ] Performance impact assessed (latency, memory, bundle size)
- [ ] Logs and metrics emit correctly
- [ ] Accessibility verified (for UI changes)
- [ ] PR approved by at least one domain owner
- [ ] Deployed to staging and verified manually or via smoke tests
- [ ] Feature flag configured (if applicable)
- [ ] Monitoring/alerting configured for new services or endpoints

---

## 2. Naming Conventions

### 2.1 Universal Rules

| Rule | Rationale |
|------|-----------|
| Names describe **what** something is or **what** it does, never **how** | `userRepository` not `userPostgresHelper` |
| Avoid abbreviations unless universally understood | `org` ✅, `usr` ❌, `prj` ❌ |
| Boolean names start with `is`, `has`, `can`, `should`, `was` | `isActive`, `hasPermission`, `canDelete` |
| Collections use plural nouns | `users`, `projectIds`, `notifications` |
| Single items use singular nouns | `user`, `projectId`, `notification` |
| Acronyms follow casing of their context | `userId` (camelCase), `UserId` (PascalCase), `user_id` (snake_case) |

### 2.2 Language-Specific Conventions

```typescript
// ── TypeScript / JavaScript ──────────────────────────────────

// Variables and functions: camelCase
const userCount = 42;
function calculateTotalRevenue(invoices: Invoice[]): number { /* … */ }

// Classes, interfaces, types, enums: PascalCase
class TimelineService { /* … */ }
interface PluginManifest { /* … */ }
type ProjectStatus = 'draft' | 'active' | 'archived';
enum AuditAction { CREATED = 'CREATED', UPDATED = 'UPDATED' }

// Constants (true compile-time constants): SCREAMING_SNAKE_CASE
const MAX_RETRY_ATTEMPTS = 5;
const DEFAULT_PAGE_SIZE = 25;
const API_VERSION = 'v1';

// Configuration keys and environment variables: SCREAMING_SNAKE_CASE
// DATABASE_URL, REDIS_HOST, SYMBIONT_API_KEY

// Private class members: leading underscore (convention, not enforced by TS)
class UserService {
  private _cache: Map<string, User>;
  private _validateEmail(email: string): boolean { /* … */ }
}

// React components: PascalCase
function ProjectCard({ project }: ProjectCardProps) { /* … */ }

// React hooks: use- prefix, camelCase
function useProjectList(orgId: string) { /* … */ }

// Event handlers: handle- prefix
function handleSubmit(event: FormEvent) { /* … */ }
function handleProjectCreated(event: ProjectCreatedEvent) { /* … */ }

// Higher-order components: with- prefix
function withAuth<P>(Component: React.ComponentType<P>) { /* … */ }

// Context providers: -Provider suffix
const AuthProvider = ({ children }) => { /* … */ };
const ThemeProvider = ({ children }) => { /* … */ };

// Test files: mirror source file name + .test or .spec
// user.service.ts → user.service.test.ts
// ProjectCard.tsx → ProjectCard.test.tsx
```

```python
# ── Python (data pipelines, ML services) ─────────────────────

# Variables and functions: snake_case
user_count = 42
def calculate_total_revenue(invoices: list[Invoice]) -> Decimal:
    pass

# Classes: PascalCase
class TimelineService:
    pass

# Constants: SCREAMING_SNAKE_CASE
MAX_RETRY_ATTEMPTS = 5
DEFAULT_PAGE_SIZE = 25

# Private members: single leading underscore
class UserService:
    def _validate_email(self, email: str) -> bool:
        pass

# Module-level "private": single leading underscore
_internal_cache = {}
```

```sql
-- ── SQL / Database ───────────────────────────────────────────

-- Tables: snake_case, plural
CREATE TABLE audit_logs (...);
CREATE TABLE project_members (...);

-- Columns: snake_case
-- Primary keys: id (uuid)
-- Foreign keys: {referenced_table_singular}_id
-- Timestamps: created_at, updated_at, deleted_at
-- Booleans: is_active, has_mfa_enabled

CREATE TABLE projects (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id UUID NOT NULL REFERENCES organizations(id),
    name VARCHAR(200) NOT NULL,
    slug VARCHAR(200) NOT NULL,
    status VARCHAR(50) NOT NULL DEFAULT 'draft',
    is_archived BOOLEAN NOT NULL DEFAULT false,
    created_by UUID NOT NULL REFERENCES users(id),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at TIMESTAMPTZ
);

-- Indexes: idx_{table}_{column(s)}
CREATE INDEX idx_projects_org_id ON projects(org_id);
CREATE INDEX idx_projects_slug ON projects(slug);
CREATE UNIQUE INDEX idx_projects_org_slug ON projects(org_id, slug);

-- Constraints: chk_{table}_{description} or fk_{table}_{column}
ALTER TABLE projects ADD CONSTRAINT chk_projects_status
    CHECK (status IN ('draft', 'active', 'archived'));
```

```css
/* ── CSS / Design Tokens ───────────────────────────────────── */

/* CSS custom properties: --{namespace}-{category}-{variant} */
--sf-color-bg-surface: #ffffff;
--sf-color-text-primary: #17181c;
--sf-space-4: 16px;
--sf-radius-md: 8px;

/* CSS class names: BEM with kebab-case */
.card { }
.card__header { }
.card__header--compact { }
.card__body { }
.card__footer { }

/* Utility classes: kebab-case */
.text-sm { }
.mt-4 { }
.flex-center { }
```

### 2.3 File and Directory Naming

```
# Files: kebab-case for all source files
user-service.ts        ✅
UserService.ts         ❌ (except React component files → PascalCase)
user_service.ts        ❌

# React component files: PascalCase (matches export name)
ProjectCard.tsx        ✅
project-card.tsx       ❌

# Test files: same name as source + .test.ts / .spec.ts
user-service.test.ts   ✅
user-service.spec.ts   ✅

# Directories: kebab-case, always plural for collections
components/            ✅
services/              ✅
utils/                 ✅ (or helpers/, but pick one and be consistent)

# Configuration files: standard names
tsconfig.json
.eslintrc.cjs
docker-compose.yml
Dockerfile
Makefile
```

### 2.4 API & URL Naming

```
# REST endpoints: kebab-case, plural nouns, no verbs
GET    /v1/projects                    ✅
GET    /v1/projects/:projectId         ✅
POST   /v1/projects                    ✅
GET    /v1/projects/:projectId/members ✅

GET    /v1/getProjects                 ❌ (verb in URL)
GET    /v1/project/:id                 ❌ (singular)
GET    /v1/projects/:project_id        ❌ (snake_case in URL)

# Query parameters: camelCase
?pageSize=25&sortBy=createdAt&filterStatus=active

# Request/response bodies: camelCase (JSON)
{
  "projectId": "proj_123",
  "orgId": "org_456",
  "createdAt": "2024-01-15T10:30:00Z"
}

# Event names: dot-separated, past-tense for facts, imperative for commands
project.created        ✅ (fact: something happened)
project.updated        ✅
user.password.reset    ✅
send.welcome.email     ✅ (command: do something)
```

### 2.5 Naming Anti-Patterns

```typescript
// ❌ Generic names that convey no meaning
const data = await fetch('/api/stuff');
const result = process(data);
const temp = calculate();
const info = getInfo();
function handle(x: any) { }

// ✅ Descriptive names
const activeProjects = await fetchActiveProjects(orgId);
const monthlyRevenue = calculateMonthlyRevenue(invoices);
const criticalPath = computeCriticalPath(timeline);
function handleProjectArchived(event: ProjectArchivedEvent) { }

// ❌ Encoding type in the name (Hungarian notation)
const strName = 'Alice';
const arrUsers = [user1, user2];
const boolIsActive = true;
const iCount = 42;

// ✅ Let the type system do its job
const name = 'Alice';
const users = [user1, user2];
const isActive = true;
const count = 42;

// ❌ Negated boolean names (causes double negatives)
const isNotActive = false;
if (!isNotActive) { } // What does this mean?

// ✅ Positive boolean names
const isActive = true;
if (isActive) { }

// ❌ Numbered suffixes (code smell for arrays or refactoring need)
const user1 = getUser(1);
const user2 = getUser(2);
const handler2 = () => { };

// ✅ Meaningful differentiation
const adminUser = getUser(adminId);
const targetUser = getUser(targetId);
const retryHandler = () => { };
```

---

## 3. Folder & Project Structure

### 3.1 Monorepo Layout

Symbiont uses a monorepo managed by **Turborepo** with **pnpm workspaces**.

```
symbiont/
├── .github/
│   ├── workflows/                  # CI/CD pipelines
│   │   ├── ci.yml                  # Lint, test, build on every PR
│   │   ├── deploy-staging.yml
│   │   ├── deploy-production.yml
│   │   └── security-scan.yml
│   ├── PULL_REQUEST_TEMPLATE.md
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.yml
│   │   ├── feature_request.yml
│   │   └── rfc.yml
│   └── CODEOWNERS
│
├── docs/
│   ├── adr/                        # Architecture Decision Records
│   │   ├── 001-use-cursor-pagination.md
│   │   ├── 002-event-sourcing-for-audit.md
│   │   └── template.md
│   ├── onboarding/                 # Developer onboarding guides
│   │   ├── day-1-setup.md
│   │   ├── week-1-orientation.md
│   │   └── architecture-overview.md
│   ├── runbooks/                   # Operational runbooks
│   │   ├── incident-response.md
│   │   ├── database-migration.md
│   │   └── rollback-procedure.md
│   └── standards/                  # This manual and related docs
│       └── engineering-standards.md
│
├── packages/                       # Shared libraries
│   ├── ui/                         # @symbiont/ui — Design system components
│   │   ├── src/
│   │   │   ├── components/
│   │   │   │   ├── Button/
│   │   │   │   │   ├── Button.tsx
│   │   │   │   │   ├── Button.test.tsx
│   │   │   │   │   ├── Button.stories.tsx
│   │   │   │   │   ├── Button.module.css
│   │   │   │   │   └── index.ts
│   │   │   │   ├── Dialog/
│   │   │   │   ├── DataGrid/
│   │   │   │   └── index.ts        # Barrel export
│   │   │   ├── tokens/
│   │   │   │   ├── colors.css
│   │   │   │   ├── typography.css
│   │   │   │   └── spacing.css
│   │   │   └── hooks/
│   │   ├── package.json
│   │   └── tsconfig.json
│   │
│   ├── sdk/                        # @symbiont/plugin-sdk
│   │   ├── src/
│   │   │   ├── core/
│   │   │   ├── hooks/
│   │   │   ├── events/
│   │   │   ├── db/
│   │   │   ├── testing/
│   │   │   └── index.ts
│   │   └── package.json
│   │
│   ├── shared/                     # @symbiont/shared — Cross-app utilities
│   │   ├── src/
│   │   │   ├── types/              # Shared TypeScript types
│   │   │   │   ├── api.types.ts
│   │   │   │   ├── user.types.ts
│   │   │   │   ├── project.types.ts
│   │   │   │   └── index.ts
│   │   │   ├── constants/
│   │   │   │   ├── http-status.ts
│   │   │   │   ├── permissions.ts
│   │   │   │   └── index.ts
│   │   │   ├── utils/
│   │   │   │   ├── date.ts
│   │   │   │   ├── string.ts
│   │   │   │   ├── validation.ts
│   │   │   │   └── index.ts
│   │   │   └── errors/
│   │   │       ├── base-error.ts
│   │   │       ├── api-errors.ts
│   │   │       └── index.ts
│   │   └── package.json
│   │
│   ├── config/                     # @symbiont/config — Shared configs
│   │   ├── eslint/
│   │   │   ├── base.cjs
│   │   │   ├── react.cjs
│   │   │   └── node.cjs
│   │   ├── tsconfig/
│   │   │   ├── base.json
│   │   │   ├── react.json
│   │   │   └── node.json
│   │   └── prettier/
│   │       └── index.cjs
│   │
│   └── database/                   # @symbiont/database — DB utilities
│       ├── src/
│       │   ├── client.ts
│       │   ├── migrations/
│       │   ├── seeds/
│       │   └── types.ts
│       └── package.json
│
├── apps/                           # Deployable applications
│   ├── api/                        # Main API server
│   │   ├── src/
│   │   │   ├── modules/            # Domain modules (see 3.2)
│   │   │   │   ├── auth/
│   │   │   │   ├── users/
│   │   │   │   ├── organizations/
│   │   │   │   ├── projects/
│   │   │   │   ├── billing/
│   │   │   │   ├── notifications/
│   │   │   │   └── audit-logs/
│   │   │   ├── common/             # Cross-cutting concerns
│   │   │   │   ├── middleware/
│   │   │   │   │   ├── auth.middleware.ts
│   │   │   │   │   ├── rate-limit.middleware.ts
│   │   │   │   │   ├── error-handler.middleware.ts
│   │   │   │   │   ├── request-id.middleware.ts
│   │   │   │   │   └── correlation.middleware.ts
│   │   │   │   ├── guards/
│   │   │   │   │   ├── permission.guard.ts
│   │   │   │   │   └── org-membership.guard.ts
│   │   │   │   ├── interceptors/
│   │   │   │   │   ├── logging.interceptor.ts
│   │   │   │   │   └── transform.interceptor.ts
│   │   │   │   ├── decorators/
│   │   │   │   ├── filters/
│   │   │   │   └── pipes/
│   │   │   ├── infrastructure/     # Technical adapters
│   │   │   │   ├── database/
│   │   │   │   ├── cache/
│   │   │   │   ├── queue/
│   │   │   │   ├── email/
│   │   │   │   └── storage/
│   │   │   ├── config/
│   │   │   │   ├── app.config.ts
│   │   │   │   ├── database.config.ts
│   │   │   │   └── index.ts
│   │   │   ├── app.module.ts
│   │   │   └── main.ts
│   │   ├── test/
│   │   │   ├── unit/
│   │   │   ├── integration/
│   │   │   ├── e2e/
│   │   │   ├── fixtures/
│   │   │   └── helpers/
│   │   ├── Dockerfile
│   │   ├── package.json
│   │   └── tsconfig.json
│   │
│   ├── web/                        # Web application (React/Next.js)
│   │   ├── src/
│   │   │   ├── app/                # Next.js app router
│   │   │   │   ├── (auth)/         # Auth route group
│   │   │   │   │   ├── login/
│   │   │   │   │   │   └── page.tsx
│   │   │   │   │   ├── signup/
│   │   │   │   │   │   └── page.tsx
│   │   │   │   │   └── layout.tsx
│   │   │   │   ├── (dashboard)/    # Authenticated route group
│   │   │   │   │   ├── projects/
│   │   │   │   │   │   ├── page.tsx
│   │   │   │   │   │   ├── [projectId]/
│   │   │   │   │   │   │   └── page.tsx
│   │   │   │   │   │   └── loading.tsx
│   │   │   │   │   ├── settings/
│   │   │   │   │   └── layout.tsx
│   │   │   │   ├── layout.tsx      # Root layout
│   │   │   │   └── global-error.tsx
│   │   │   ├── components/         # App-specific components
│   │   │   │   ├── layouts/
│   │   │   │   │   ├── AppShell.tsx
│   │   │   │   │   ├── Sidebar.tsx
│   │   │   │   │   └── TopNav.tsx
│   │   │   │   ├── features/       # Feature-specific components
│   │   │   │   │   ├── projects/
│   │   │   │   │   │   ├── ProjectCard.tsx
│   │   │   │   │   │   ├── ProjectList.tsx
│   │   │   │   │   │   └── CreateProjectDialog.tsx
│   │   │   │   │   └── billing/
│   │   │   │   └── shared/         # Cross-feature app components
│   │   │   ├── hooks/
│   │   │   │   ├── use-projects.ts
│   │   │   │   ├── use-auth.ts
│   │   │   │   └── use-debounce.ts
│   │   │   ├── lib/
│   │   │   │   ├── api-client.ts
│   │   │   │   ├── analytics.ts
│   │   │   │   └── feature-flags.ts
│   │   │   ├── providers/
│   │   │   │   ├── auth-provider.tsx
│   │   │   │   ├── theme-provider.tsx
│   │   │   │   └── query-provider.tsx
│   │   │   └── styles/
│   │   │       └── globals.css
│   │   ├── public/
│   │   ├── Dockerfile
│   │   ├── next.config.ts
│   │   ├── package.json
│   │   └── tsconfig.json
│   │
│   └── workers/                    # Background job workers
│       ├── src/
│       │   ├── jobs/
│       │   │   ├── send-email.job.ts
│       │   │   ├── generate-report.job.ts
│       │   │   └── cleanup-expired.job.ts
│       │   ├── processors/
│       │   └── main.ts
│       ├── Dockerfile
│       └── package.json
│
├── infrastructure/                 # IaC definitions
│   ├── terraform/
│   ├── kubernetes/
│   └── docker/
│
├── scripts/                        # Development & build scripts
│   ├── setup.sh
│   ├── seed-db.ts
│   └── generate-types.ts
│
├── turbo.json                      # Turborepo config
├── pnpm-workspace.yaml
├── package.json                    # Root package.json
├── .env.example
├── .gitignore
├── .nvmrc                          # Node version
└── Makefile
```

### 3.2 Domain Module Structure (API)

Each domain module is self-contained. No module may import directly from another module's internal files. Inter-module communication happens through exported services or events.

```
modules/
└── projects/
    ├── project.module.ts          # Module registration (DI, routes)
    ├── project.controller.ts      # HTTP layer (request/response only)
    ├── project.service.ts         # Business logic
    ├── project.repository.ts      # Data access
    ├── project.types.ts           # DTOs, interfaces, schemas
    ├── project.events.ts          # Event definitions + handlers
    ├── project.permissions.ts     # Permission constants
    ├── project.errors.ts          # Domain-specific error classes
    ├── project.validators.ts      # Zod schemas for validation
    ├── __tests__/
    │   ├── project.service.test.ts
    │   ├── project.controller.test.ts
    │   └── project.repository.test.ts
    └── index.ts                   # Public API barrel export
```

**Dependency rule within a module:**

```
Controller → Service → Repository → Database
     │            │
     │            └── Events (publish/subscribe)
     └── Validators (request validation)
```

- Controllers never access Repositories directly.
- Repositories never contain business logic.
- Services never handle HTTP request/response objects.
- Events are the only mechanism for cross-module side effects.

### 3.3 Component Structure (UI)

```
components/
└── Button/
    ├── Button.tsx               # Component implementation
    ├── Button.test.tsx          # Unit tests
    ├── Button.stories.tsx       # Storybook stories
    ├── Button.module.css        # Scoped styles
    └── index.ts                 # Re-export
```

```typescript
// index.ts — Always re-export for clean imports
export { Button } from './Button';
export type { ButtonProps, ButtonVariant } from './Button';
```

### 3.4 Import Order Convention

```typescript
// 1. Node built-ins (always at top)
import path from 'node:path';
import { readFile } from 'node:fs/promises';

// 2. External packages
import { z } from 'zod';
import { Injectable, Inject } from '@nestjs/common';

// 3. Internal packages (monorepo)
import { Button, Dialog } from '@symbiont/ui';
import { ApiError, NotFoundError } from '@symbiont/shared/errors';
import type { User, Project } from '@symbiont/shared/types';

// 4. Parent directory imports
import { AuthGuard } from '../common/guards/auth.guard';

// 5. Same-module sibling imports
import { ProjectRepository } from './project.repository';
import { ProjectValidator } from './project.validators';
import type { CreateProjectDTO } from './project.types';

// 6. Styles (always last)
import styles from './ProjectCard.module.css';
```

Enforced by ESLint's `import/order` rule with auto-fix on save.

---

## 4. Architecture Rules

### 4.1 Service Architecture

Symbiont follows a **modular monolith** architecture with clear module boundaries that can be extracted to microservices if needed.

```
┌─────────────────────────────────────────────────────────────┐
│                        API Gateway                           │
│  (Rate limiting, JWT validation, CORS, request routing)      │
└─────────────────────────┬───────────────────────────────────┘
                          │
┌─────────────────────────┴───────────────────────────────────┐
│                    Application Layer                         │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐      │
│  │   Auth   │ │  Users   │ │ Projects │ │ Billing  │ …    │
│  │  Module  │ │  Module  │ │  Module  │ │  Module  │      │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘      │
│       │             │            │             │              │
│  ┌────┴─────────────┴────────────┴─────────────┴──────────┐ │
│  │                   Event Bus (NATS/Redis)                │ │
│  └────────────────────────────────────────────────────────┘ │
│       │             │            │             │              │
│  ┌────┴─────────────┴────────────┴─────────────┴──────────┐ │
│  │              Infrastructure Layer                       │ │
│  │  PostgreSQL │ Redis │ S3 │ SMTP │ Queue                │ │
│  └────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

### 4.2 Module Boundary Rules

```typescript
// ✅ CORRECT: Module A calls Module B through its public service interface
import { UserService } from '../users';

class ProjectService {
  constructor(private userService: UserService) {}

  async createProject(dto: CreateProjectDTO): Promise<Project> {
    const creator = await this.userService.findById(dto.createdBy);
    if (!creator) throw new NotFoundError('User not found');
    // …
  }
}

// ❌ WRONG: Module A reaches into Module B's internal files
import { UserRepository } from '../users/user.repository';   // NEVER
import { hashPassword } from '../users/utils/password-utils'; // NEVER

// ❌ WRONG: Module A directly queries Module B's tables
const users = await db.query('SELECT * FROM users WHERE …');  // NEVER from Projects module
```

### 4.3 Architectural Constraints

| Constraint | Rule |
|-----------|------|
| **No circular module dependencies** | Detected by CI via `madge --circular`. Break cycles with events. |
| **Database per module (logical)** | Each module owns its tables. Cross-module reads go through service interfaces. |
| **No shared mutable state** | No global variables, no singletons holding request-scoped state. |
| **Stateless services** | Application services hold no session state. All state lives in DB/cache/queue. |
| **API gateway is the only entry point** | No direct database access from the web app. All data flows through the API. |
| **Event-driven side effects** | When Module A's action triggers work in Module B, use events, not direct calls. |
| **No business logic in controllers** | Controllers only: parse request → call service → format response. |
| **No HTTP concepts in services** | Services never import `Request`, `Response`, or HTTP status codes. |
| **Infrastructure is swappable** | Repository interfaces are defined in the module; implementations are in `infrastructure/`. |

### 4.4 Data Flow Rules

```typescript
// ── Request Flow ─────────────────────────────────────────────

// Controller: HTTP concerns only
@Post('/')
async createProject(@Body() body: unknown, @CurrentUser() user: AuthUser) {
  // 1. Validate
  const dto = CreateProjectSchema.parse(body);

  // 2. Delegate to service
  const project = await this.projectService.create(dto, user.id);

  // 3. Return response
  return { data: project };
}

// Service: Business logic only
async create(dto: CreateProjectDTO, userId: string): Promise<Project> {
  // 1. Business rules
  await this.enforceProjectQuota(dto.orgId);
  const slug = this.generateSlug(dto.name);

  // 2. Persistence
  const project = await this.projectRepo.create({
    ...dto,
    slug,
    createdBy: userId,
    status: 'draft',
  });

  // 3. Side effects via events
  await this.eventBus.publish('project.created', {
    projectId: project.id,
    orgId: project.orgId,
    createdBy: userId,
  });

  return project;
}

// Repository: Data access only
async create(data: ProjectInsert): Promise<Project> {
  const [row] = await this.db
    .insert(projectsTable)
    .values(data)
    .returning();
  return this.toDomain(row);
}
```

### 4.5 Architecture Decision Records (ADR)

Every significant architectural decision is documented in `docs/adr/` using this template:

```markdown
# ADR-{number}: {Title}

## Status
Proposed | Accepted | Deprecated | Superseded by ADR-{n}

## Context
What is the issue we are trying to solve? What forces are at play?

## Decision
What is the change being proposed or decided?

## Consequences

### Positive
- …

### Negative
- …

### Risks
- …

## Alternatives Considered
1. **Alternative A** — Why rejected
2. **Alternative B** — Why rejected
```

---

## 5. Coding Style

### 5.1 TypeScript Rules

```typescript
// ── Strict mode: always ──────────────────────────────────────
// tsconfig.json: "strict": true — non-negotiable

// ── Never use `any` ──────────────────────────────────────────
// Use `unknown` when the type is truly unknown, then narrow.

// ❌
function processData(data: any) {
  return data.foo.bar;
}

// ✅
function processData(data: unknown): ProcessedData {
  if (!isValidPayload(data)) {
    throw new ValidationError('Invalid payload');
  }
  return transform(data); // data is narrowed by type guard
}

// ── Prefer interfaces for object shapes, types for unions ────

// ✅ Interface for object shapes (extendable)
interface User {
  id: string;
  email: string;
  name: string;
  orgId: string;
}

// ✅ Type for unions, intersections, mapped types
type ProjectStatus = 'draft' | 'active' | 'archived';
type ApiResponse<T> = { data: T; meta: PaginationMeta };

// ── Exhaustive switch/case ───────────────────────────────────
// Every switch on a union type must handle all cases.

function getStatusLabel(status: ProjectStatus): string {
  switch (status) {
    case 'draft':    return 'Draft';
    case 'active':   return 'Active';
    case 'archived': return 'Archived';
    default: {
      // This line ensures a compile error if a new status is added
      // but not handled here.
      const _exhaustive: never = status;
      throw new Error(`Unhandled status: ${_exhaustive}`);
    }
  }
}

// ── Null handling ────────────────────────────────────────────
// Never use null/undefined interchangeably. Convention:
// - null: explicit absence (intentionally set to "nothing")
// - undefined: not provided / not initialized

// ✅ Function that may not find a result
async function findUserById(id: string): Promise<User | null> {
  const row = await db.query('SELECT * FROM users WHERE id = $1', [id]);
  return row ?? null;
}

// ✅ Optional parameter
function formatName(first: string, last?: string): string {
  return last ? `${first} ${last}` : first;
}

// ── Return early, avoid deep nesting ─────────────────────────

// ❌ Deeply nested
async function processOrder(orderId: string) {
  const order = await findOrder(orderId);
  if (order) {
    if (order.status === 'pending') {
      if (order.items.length > 0) {
        const total = calculateTotal(order);
        if (total > 0) {
          await chargeCustomer(order.customerId, total);
          await updateOrderStatus(orderId, 'completed');
          return { success: true };
        }
      }
    }
  }
  return { success: false };
}

// ✅ Early return (guard clause pattern)
async function processOrder(orderId: string) {
  const order = await findOrder(orderId);
  if (!order) throw new NotFoundError('Order not found');
  if (order.status !== 'pending') throw new ConflictError('Order is not pending');
  if (order.items.length === 0) throw new ValidationError('Order has no items');

  const total = calculateTotal(order);
  if (total <= 0) throw new ValidationError('Order total must be positive');

  await chargeCustomer(order.customerId, total);
  await updateOrderStatus(orderId, 'completed');
  return { success: true };
}

// ── Prefer const, then let; never var ────────────────────────
const immutableValue = 42;            // ✅ default
let mutableCounter = 0;              // ✅ when reassignment is needed
var oldSchool = 'no';                // ❌ never

// ── Prefer template literals over concatenation ──────────────
const message = `Hello ${user.name}, you have ${count} notifications`;  // ✅
const message = 'Hello ' + user.name + ', you have ' + count + ' notifications'; // ❌

// ── Use optional chaining and nullish coalescing ─────────────
const city = user?.address?.city ?? 'Unknown';   // ✅
const city = user && user.address && user.address.city || 'Unknown'; // ❌
```

### 5.2 Function Design Rules

```typescript
// ── Functions should do one thing ────────────────────────────

// ❌ Does three things
async function createUserAndSendEmailAndLogAudit(data: CreateUserDTO) {
  const user = await db.insert(users).values(data);
  await sendWelcomeEmail(user.email);
  await auditLog.record('user.created', user.id);
  return user;
}

// ✅ One function, one responsibility; side effects via events
async function createUser(data: CreateUserDTO): Promise<User> {
  const user = await this.userRepo.create(data);
  await this.events.publish('user.created', { userId: user.id, email: user.email });
  return user;
}
// Event handlers (separate):
// onUserCreated → sendWelcomeEmail
// onUserCreated → recordAuditLog

// ── Max 3 parameters; use an object for more ────────────────

// ❌ Too many positional args
function createProject(
  name: string, orgId: string, userId: string,
  description: string, status: string, template: string
) { }

// ✅ Options object
interface CreateProjectOptions {
  name: string;
  orgId: string;
  createdBy: string;
  description?: string;
  status?: ProjectStatus;
  templateId?: string;
}
function createProject(options: CreateProjectOptions): Promise<Project> { }

// ── Pure functions where possible ────────────────────────────

// ✅ Pure: same input always produces same output, no side effects
function calculateDiscount(subtotal: number, couponPercent: number): number {
  return Math.round(subtotal * (couponPercent / 100));
}

// ── Async functions must have error handling ─────────────────
// Every async call site must either:
// 1. Try/catch
// 2. .catch()
// 3. Be in a scope with a parent error handler (middleware, error boundary)
// Unhandled rejections cause process crashes in production.
```

### 5.3 React Rules

```tsx
// ── Functional components only (no class components) ─────────

// ✅
function ProjectCard({ project }: ProjectCardProps) {
  return <div>{project.name}</div>;
}

// ❌
class ProjectCard extends React.Component { }

// ── Props interface naming: {ComponentName}Props ─────────────
interface ProjectCardProps {
  project: Project;
  onSelect?: (projectId: string) => void;
  variant?: 'compact' | 'full';
}

// ── Destructure props in the function signature ──────────────
// ✅
function ProjectCard({ project, onSelect, variant = 'full' }: ProjectCardProps) { }

// ❌
function ProjectCard(props: ProjectCardProps) {
  const project = props.project; // unnecessary indirection
}

// ── Colocation: keep state as close to where it's used ───────
// Don't lift state to a parent unless multiple children need it.

// ── Hooks rules ──────────────────────────────────────────────
// - Custom hooks extract reusable stateful logic
// - Never call hooks conditionally or in loops
// - Hooks that fetch data return { data, loading, error }

function useProjects(orgId: string) {
  const { data, isLoading, error } = useQuery({
    queryKey: ['projects', orgId],
    queryFn: () => api.projects.list(orgId),
    staleTime: 30_000,
  });

  return {
    projects: data?.data ?? [],
    loading: isLoading,
    error: error ? toUserError(error) : null,
  };
}

// ── Component file structure ─────────────────────────────────
// 1. Imports
// 2. Types/interfaces
// 3. Constants
// 4. Component function
// 5. Sub-components (if small and tightly coupled)
// 6. Styled components / utility functions
// 7. Default export

// ── Keys in lists ────────────────────────────────────────────
// Always use a stable, unique ID. Never use array index.
// ✅
{projects.map(project => <ProjectCard key={project.id} project={project} />)}
// ❌
{projects.map((project, index) => <ProjectCard key={index} project={project} />)}
```

### 5.4 Code Formatting

Formatting is automated. Engineers should never manually format code or debate style.

| Tool | Scope | Run |
|------|-------|-----|
| **Prettier** | All files (TS, TSX, JSON, CSS, MD, YAML) | On save (editor), pre-commit hook |
| **ESLint** | TypeScript, JavaScript | On save (editor), pre-commit hook, CI |
| **Stylelint** | CSS, CSS Modules | On save (editor), pre-commit hook, CI |

```jsonc
// .prettierrc
{
  "semi": true,
  "singleQuote": true,
  "trailingComma": "all",
  "printWidth": 100,
  "tabWidth": 2,
  "arrowParens": "always",
  "bracketSpacing": true,
  "endOfLine": "lf"
}
```

**Editor setup is mandatory.** The onboarding script configures VS Code settings via `.vscode/settings.json`:

```jsonc
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": "explicit",
    "source.organizeImports": "explicit"
  }
}
```

---

## 6. Documentation Standards

### 6.1 Code Comments

```typescript
// ── When to comment ──────────────────────────────────────────
// Comment WHY, not WHAT. The code tells you what; the comment
// tells you why it's done this way.

// ❌ Useless comment (repeats the code)
// Set the user's name
user.name = name;

// ❌ Useless comment (obvious from function name)
// This function validates the email
function validateEmail(email: string) { }

// ✅ Useful comment (explains WHY)
// We use a 5-second delay because the payment processor's webhook
// can arrive before their API reflects the updated status.
await sleep(5000);

// ✅ Useful comment (warns about non-obvious behavior)
// IMPORTANT: This must run BEFORE the auth middleware because
// health check endpoints must be accessible without authentication.
app.get('/health', healthController.check);
app.use(authMiddleware);

// ✅ Useful comment (documents a business rule)
// Users on the free plan are limited to 3 projects.
// This is enforced here (server-side) and in the UI (client-side).
// The source of truth for limits is the plans table in the database.
if (currentProjectCount >= plan.maxProjects) {
  throw new QuotaExceededError('Project limit reached');
}
```

### 6.2 JSDoc for Public APIs

Every public function, class, and interface in shared packages (`@symbiont/*`) must have JSDoc documentation:

```typescript
/**
 * Creates a new project within an organization.
 *
 * Validates the organization's project quota before creation.
 * Publishes a `project.created` event on success.
 *
 * @param options - Project creation parameters
 * @returns The created project with generated ID and slug
 * @throws {QuotaExceededError} If the organization has reached its project limit
 * @throws {ConflictError} If a project with the same slug already exists
 * @throws {NotFoundError} If the organization does not exist
 *
 * @example
 * ```typescript
 * const project = await projectService.create({
 *   name: 'CRISPR Phase III',
 *   orgId: 'org_abc123',
 *   createdBy: 'user_xyz789',
 * });
 * ```
 */
async create(options: CreateProjectOptions): Promise<Project> { }
```

### 6.3 README Standards

Every deployable app and shared package must have a README with:

```markdown
# Package Name

> One-line description

## Quick Start
How to run/use this package in 3 commands or fewer.

## Architecture
Brief explanation of how this package fits into the system.

## API Reference
Or link to generated docs.

## Configuration
Environment variables, config files.

## Development
How to develop, test, and debug locally.

## Deployment
How this gets deployed (link to CI/CD pipeline docs).
```

### 6.4 Changelog Standards

Follow [Keep a Changelog](https://keepachangelog.com/) format:

```markdown
# Changelog

## [1.2.0] - 2025-01-15

### Added
- Gantt view plugin support for project timelines (#1234)
- Bulk export of audit logs to CSV (#1245)

### Changed
- Improved pagination performance for large datasets (#1250)

### Fixed
- Fixed race condition in notification delivery (#1260)

### Security
- Updated `jsonwebtoken` to patch CVE-2024-XXXXX (#1270)
```

---

## 7. Git Workflow & Branch Strategy

### 7.1 Branch Model

Symbiont uses **trunk-based development** with short-lived feature branches.

```
main ─────────────────────────────────────────────────▶
  │         │              │         │
  ├─ feat/  ├─ fix/        ├─ feat/  ├─ release/
  │  user-  │  rate-       │  gantt- │  v1.2.0
  │  avatar │  limit-fix   │  export │
  │         │              │         │
  └─ merge  └─ merge       └─ merge  └─ tag v1.2.0
     (squash)  (squash)       (squash)
```

### 7.2 Branch Naming

```bash
# Format: {type}/{ticket-id}-{short-description}

feat/SYM-1234-project-archive           # New feature
fix/SYM-1245-rate-limit-bypass          # Bug fix
refactor/SYM-1250-user-service-cleanup  # Refactoring (no behavior change)
chore/SYM-1260-update-dependencies      # Maintenance
docs/SYM-1270-api-pagination-guide      # Documentation
perf/SYM-1280-query-optimization        # Performance improvement
test/SYM-1290-billing-integration-tests # Test additions
hotfix/SYM-1300-auth-token-expiry       # Production hotfix
release/v1.2.0                          # Release branch

# Anti-patterns
my-branch                               # ❌ No type prefix
feat/stuff                              # ❌ No ticket ID, vague name
FEAT/SYM-1234-PROJECT-ARCHIVE           # ❌ Uppercase
feat/SYM-1234                           # ❌ No description
```

### 7.3 Branch Rules

| Rule | Detail |
|------|--------|
| **`main` is always deployable** | Every commit on `main` has passed CI and is production-ready |
| **Branch from `main`** | Always. Never branch from a feature branch (exception: stacked PRs with explicit dependency chain) |
| **Max branch lifetime: 3 days** | If a feature takes longer, break it into smaller PRs behind a feature flag |
| **Squash merge** | All feature branches are squash-merged to main for a clean linear history |
| **Delete after merge** | Branches are automatically deleted after merge |
| **Force push allowed on feature branches only** | Never force-push `main` or `release/*` |
| **Linear history on `main`** | No merge commits. Rebase before merge if behind. |

### 7.4 Protected Branch Configuration

```yaml
# main branch protection
main:
  required_reviews: 1
  require_code_owner_review: true
  dismiss_stale_reviews: true
  require_status_checks:
    - ci/lint
    - ci/test
    - ci/build
    - ci/security-scan
  require_linear_history: true
  require_signed_commits: false  # aspirational, not yet enforced
  restrict_push: [deploy-bot]
  allow_force_push: false
  allow_deletion: false
```

---

## 8. Commit Message Standards

### 8.1 Format

Symbiont uses **Conventional Commits** strictly. This enables automated changelog generation, semantic versioning, and machine-parseable history.

```
<type>(<scope>): <description>

[optional body]

[optional footer(s)]
```

### 8.2 Types

| Type | When to Use | SemVer Impact |
|------|-------------|---------------|
| `feat` | New feature for the user | MINOR |
| `fix` | Bug fix for the user | PATCH |
| `docs` | Documentation only | None |
| `style` | Formatting, no logic change | None |
| `refactor` | Code restructure, no behavior change | None |
| `perf` | Performance improvement | PATCH |
| `test` | Adding or correcting tests | None |
| `chore` | Maintenance, build, CI changes | None |
| `ci` | CI/CD configuration | None |
| `revert` | Reverting a previous commit | Depends |

### 8.3 Scopes

Scopes map to modules and packages:

```
auth, users, projects, organizations, billing, notifications,
audit-logs, teams, files, plugins, search, settings,
ui, sdk, shared, api, web, workers, infra, ci
```

### 8.4 Examples

```bash
# ✅ Good commit messages

feat(projects): add project archival with 30-day retention policy

Archived projects are soft-deleted and retained for 30 days
before permanent deletion by the cleanup worker.

- Add archive endpoint (POST /projects/:id/archive)
- Add restore endpoint (POST /projects/:id/restore)
- Add cleanup job for expired archived projects
- Update project list filters to exclude archived by default

Closes SYM-1234

fix(auth): prevent token refresh race condition on concurrent requests

Multiple tabs refreshing tokens simultaneously could invalidate
each other's refresh tokens, causing logout loops.

Uses a mutex lock (Redis SETNX) to serialize refresh operations
per user session.

Fixes SYM-1245

refactor(users): extract email validation into shared utility

Moves email validation logic from UserService into
@symbiont/shared/utils/validation for reuse across modules.

No behavior change. All existing tests pass without modification.

perf(audit-logs): add composite index for time-range queries

Adds (org_id, timestamp DESC) composite index to audit_logs table.
Reduces p95 query time from 850ms to 45ms for 90-day range scans.

Benchmark: test/benchmarks/audit-query-benchmark.ts

chore(deps): update @nestjs/* to 10.4.0

BREAKING CHANGE: NestJS 10.4 drops support for Node 16.
Minimum Node version is now 18.18.0. Updated .nvmrc accordingly.

# ❌ Bad commit messages

update stuff                        # No type, vague
fix: fix the bug                    # What bug?
feat: changes                       # What changes?
wip                                 # Not a valid commit
feat(projects): added ability to create projects and also
  updated the UI and fixed a bug with notifications and
  refactored the billing module     # Multiple concerns — should be 4 commits
```

### 8.5 Commit Message Enforcement

```jsonc
// commitlint.config.cjs
module.exports = {
  extends: ['@commitlint/config-conventional'],
  rules: {
    'type-enum': [2, 'always', [
      'feat', 'fix', 'docs', 'style', 'refactor',
      'perf', 'test', 'chore', 'ci', 'revert'
    ]],
    'scope-enum': [2, 'always', [
      'auth', 'users', 'projects', 'organizations', 'billing',
      'notifications', 'audit-logs', 'teams', 'files', 'plugins',
      'search', 'settings', 'ui', 'sdk', 'shared', 'api', 'web',
      'workers', 'infra', 'ci', 'deps'
    ]],
    'subject-max-length': [2, 'always', 72],
    'body-max-line-length': [2, 'always', 100],
    'subject-case': [2, 'always', 'lower-case'],
    'subject-empty': [2, 'never'],
    'type-empty': [2, 'never'],
  },
};
```

Enforced via a `commit-msg` Git hook (Husky).

---

## 9. Pull Request Standards

### 9.1 PR Template

```markdown
## Summary

<!-- What does this PR do? One paragraph. -->

## Type

- [ ] Feature
- [ ] Bug Fix
- [ ] Refactor
- [ ] Performance
- [ ] Documentation
- [ ] Chore / Maintenance

## Ticket

<!-- Link to Jira/Linear ticket -->
SYM-XXXX

## Changes

<!-- Bullet list of specific changes -->
-
-
-

## Screenshots / Recordings

<!-- For UI changes: before/after screenshots or Loom recording -->

## Testing

<!-- How was this tested? -->
- [ ] Unit tests added/updated
- [ ] Integration tests added/updated
- [ ] Manual testing performed
- [ ] Tested on mobile viewport (if UI)
- [ ] Tested in dark mode (if UI)

## Checklist

- [ ] My code follows the [Engineering Standards Manual](docs/standards/engineering-standards.md)
- [ ] I have performed a self-review of my code
- [ ] I have added/updated tests that prove my fix/feature works
- [ ] I have updated documentation (if applicable)
- [ ] My changes generate no new warnings or errors
- [ ] I have checked for accessibility compliance (if UI)
- [ ] I have considered security implications
- [ ] I have considered performance impact
- [ ] This change is backward compatible (or flagged/documented as breaking)
- [ ] Database migrations are reversible

## Deployment Notes

<!-- Anything the reviewer/deployer needs to know? -->
<!-- Feature flags? Environment variables? Migration order? -->

## Rollback Plan

<!-- How to undo this change if something goes wrong -->
```

### 9.2 PR Rules

| Rule | Detail |
|------|--------|
| **Max 400 lines changed** | Excluding auto-generated files, test fixtures, and lockfiles. Split larger work into stacked PRs. |
| **One concern per PR** | A PR does one thing. Never mix feature + refactor + dependency update. |
| **Title follows commit format** | `feat(projects): add project archival` (becomes the squash commit message) |
| **Description is required** | The "Summary" section must explain the *why*, not just the *what*. |
| **Self-review before requesting** | Author reviews their own diff before requesting reviews. |
| **No "WIP" PRs for review** | Use Draft PRs for visibility, but don't request review until ready. |
| **Respond to all comments** | Every review comment must be addressed (resolved, fixed, or explained). |
| **Minimum 1 approval** | 2 required for security-sensitive changes, data migrations, or infrastructure. |
| **CI must pass** | All status checks green before merge. No overriding failed checks. |
| **Merge within 48 hours** | Approved PRs should be merged promptly. Stale PRs rot. |

### 9.3 PR Size Guidelines

```
< 50 lines   → Trivial (config change, typo fix) → 1 reviewer, fast-track
50-200 lines  → Standard → 1 reviewer, normal cycle
200-400 lines → Large → 2 reviewers, schedule review time
> 400 lines   → Too large → SPLIT IT. Exceptions require tech lead approval.
```

---

## 10. Code Review Checklist

### 10.1 For the Author (Self-Review)

Before requesting review, verify:

```
□ I've re-read every line of my diff as if I were the reviewer
□ I've removed all console.log, debugger, TODO-without-ticket-number
□ I've run the full test suite locally
□ I've tested the happy path AND primary error paths manually
□ I've checked that error messages are user-friendly (no stack traces, no jargon)
□ I've verified no secrets or PII are committed
□ I've tested with realistic data (not just "test" and "asdf")
```

### 10.2 For the Reviewer

Review in this order: **Architecture → Logic → Edge Cases → Style → Nits**

#### Architecture (High-Level)

```
□ Does this change belong in this module/package?
□ Does it follow the established data flow (Controller → Service → Repository)?
□ Are module boundaries respected (no cross-module internal imports)?
□ Is the abstraction level appropriate (not over-engineered, not under-abstracted)?
□ If adding a new pattern, is it documented and does it replace the old one?
□ Are events used for cross-module side effects (not direct calls)?
```

#### Logic & Correctness

```
□ Does the happy path work correctly?
□ Are edge cases handled (empty arrays, null values, concurrent access)?
□ Are race conditions possible (concurrent requests, stale reads)?
□ Are error cases handled explicitly (not swallowed silently)?
□ Is input validated and sanitized at the boundary?
□ Are database transactions used where atomicity is required?
□ Is the error handling specific (not catch-all with generic message)?
```

#### Security

```
□ Is user input validated and sanitized before use?
□ Are SQL queries parameterized (no string interpolation)?
□ Are authorization checks in place (not just authentication)?
□ Is sensitive data encrypted/masked in logs?
□ Are rate limits configured for new endpoints?
□ Is CSRF protection maintained for state-changing operations?
□ Are new dependencies audited for vulnerabilities?
```

#### Performance

```
□ Are database queries efficient (indexed, no N+1)?
□ Are large datasets paginated?
□ Are expensive operations cached (with appropriate TTL)?
□ Is the bundle size impact acceptable (for frontend changes)?
□ Are there any unbounded loops or recursive calls?
□ Is lazy loading used for non-critical UI components?
```

#### Testing

```
□ Are tests meaningful (not just testing that the mock was called)?
□ Are edge cases tested (boundary values, empty inputs, errors)?
□ Are tests isolated (no dependency on test execution order)?
□ Are test names descriptive ("should return 404 when project does not exist")?
□ Is the test coverage adequate for the risk level of the change?
```

#### Readability & Style

```
□ Are names clear and descriptive?
□ Is the code self-documenting (minimal need for comments)?
□ Are comments explaining WHY (not WHAT)?
□ Is the code DRY without over-abstracting?
□ Is the import order correct?
□ Are magic numbers replaced with named constants?
```

### 10.3 Review Etiquette

```markdown
# Comment Prefixes (explicit severity):

**blocking:** This must be fixed before merge.
> blocking: This SQL query is vulnerable to injection. Use parameterized query.

**suggestion:** Consider this improvement (optional but recommended).
> suggestion: This could be simplified with Array.flatMap().

**nit:** Minor style preference (feel free to ignore).
> nit: I'd name this `activeUserCount` instead of `count`.

**question:** I'm genuinely asking (not a passive-aggressive request).
> question: Why do we need to re-fetch here instead of using the cache?

**praise:** Call out good work explicitly.
> praise: This error handling is excellent — great use of the Result pattern.

# Rules:
# - Be specific (point to the line, suggest an alternative)
# - Be kind (critique the code, not the person)
# - Be timely (review within 4 business hours of request)
# - Approve when it's "good enough" — don't block on perfection
```

---

## 11. Testing Rules

### 11.1 Testing Philosophy

```
"A test that doesn't fail when the behavior is broken is worse than no test —
it gives false confidence."
```

### 11.2 Test Pyramid

```
                    ╱╲
                   ╱  ╲        E2E Tests (5-10%)
                  ╱    ╲       Critical user journeys only
                 ╱──────╲
                ╱        ╲     Integration Tests (20-30%)
               ╱          ╲    API routes, DB queries, event handlers
              ╱────────────╲
             ╱              ╲  Unit Tests (60-70%)
            ╱                ╲ Business logic, utilities, transforms
           ╱──────────────────╲
```

### 11.3 Coverage Thresholds

| Scope | Line | Branch | Function |
|-------|------|--------|----------|
| **Shared packages** (`@symbiont/*`) | 90% | 80% | 90% |
| **API modules** (services, repos) | 80% | 70% | 85% |
| **Controllers/routes** | 75% | 65% | 80% |
| **UI components** | 70% | 60% | 75% |
| **Overall per-package** | 80% | 70% | 80% |

Coverage is enforced in CI. PRs that reduce coverage below thresholds are blocked.

### 11.4 Unit Test Rules

```typescript
// ── Test file naming ─────────────────────────────────────────
// Source: src/services/project.service.ts
// Test:   src/services/__tests__/project.service.test.ts
// OR:     src/services/project.service.test.ts (colocated)

// ── Test structure: Arrange → Act → Assert ───────────────────

describe('ProjectService', () => {
  describe('create', () => {
    it('should create a project with a generated slug', async () => {
      // Arrange
      const mockRepo = createMockProjectRepository();
      const mockEvents = createMockEventBus();
      const service = new ProjectService(mockRepo, mockEvents);

      const input: CreateProjectOptions = {
        name: 'CRISPR Phase III',
        orgId: 'org_123',
        createdBy: 'user_456',
      };

      mockRepo.create.mockResolvedValue({
        id: 'proj_789',
        ...input,
        slug: 'crispr-phase-iii',
        status: 'draft',
        createdAt: new Date(),
      });

      // Act
      const result = await service.create(input);

      // Assert
      expect(result.slug).toBe('crispr-phase-iii');
      expect(result.status).toBe('draft');
      expect(mockRepo.create).toHaveBeenCalledWith(
        expect.objectContaining({
          name: 'CRISPR Phase III',
          slug: 'crispr-phase-iii',
          orgId: 'org_123',
        }),
      );
    });

    it('should throw QuotaExceededError when org is at project limit', async () => {
      // Arrange
      const mockRepo = createMockProjectRepository();
      mockRepo.countByOrg.mockResolvedValue(10); // at limit
      const service = new ProjectService(mockRepo, createMockEventBus());

      // Act & Assert
      await expect(
        service.create({ name: 'New', orgId: 'org_123', createdBy: 'user_456' }),
      ).rejects.toThrow(QuotaExceededError);
    });

    it('should publish project.created event on success', async () => {
      // Arrange
      const mockEvents = createMockEventBus();
      const service = new ProjectService(createMockProjectRepository(), mockEvents);

      // Act
      await service.create({ name: 'Test', orgId: 'org_123', createdBy: 'user_456' });

      // Assert
      expect(mockEvents.publish).toHaveBeenCalledWith(
        'project.created',
        expect.objectContaining({
          projectId: expect.any(String),
          orgId: 'org_123',
        }),
      );
    });
  });
});
```

### 11.5 Test Naming Convention

```typescript
// Format: "should {expected behavior} when {condition}"

// ✅ Descriptive test names
it('should return 404 when project does not exist');
it('should prevent deletion when project has active timelines');
it('should generate unique slug when name contains special characters');
it('should retry failed webhook delivery up to 3 times');
it('should rate-limit to 10 requests per minute per user');

// ❌ Bad test names
it('works');
it('test create');
it('project service');
it('should work correctly');
```

### 11.6 Integration Test Rules

```typescript
// Integration tests use a real database (Docker test container)
// and real service instances, but mock external APIs.

describe('POST /v1/projects', () => {
  let app: TestApp;

  beforeAll(async () => {
    app = await createTestApp(); // Starts test DB, seeds data
  });

  afterAll(async () => {
    await app.teardown();
  });

  beforeEach(async () => {
    await app.resetDatabase(); // Truncate and re-seed between tests
  });

  it('should create a project and return 201', async () => {
    const response = await app
      .request('POST', '/v1/projects')
      .auth(testUser.token)
      .send({
        name: 'Integration Test Project',
        orgId: testOrg.id,
      });

    expect(response.status).toBe(201);
    expect(response.body.data).toMatchObject({
      name: 'Integration Test Project',
      slug: 'integration-test-project',
      status: 'draft',
    });
    expect(response.headers.location).toMatch(/\/v1\/projects\/.+/);
  });

  it('should return 403 when user lacks permission', async () => {
    const response = await app
      .request('POST', '/v1/projects')
      .auth(readOnlyUser.token)
      .send({
        name: 'Unauthorized Project',
        orgId: testOrg.id,
      });

    expect(response.status).toBe(403);
    expect(response.body.title).toBe('Forbidden');
  });

  it('should return 400 when name is empty', async () => {
    const response = await app
      .request('POST', '/v1/projects')
      .auth(testUser.token)
      .send({
        name: '',
        orgId: testOrg.id,
      });

    expect(response.status).toBe(400);
    expect(response.body.errors).toContainEqual(
      expect.objectContaining({ path: 'name' }),
    );
  });
});
```

### 11.7 Testing Anti-Patterns

```typescript
// ❌ Testing implementation details (fragile)
it('should call repository.save exactly once', () => {
  expect(mockRepo.save).toHaveBeenCalledTimes(1);
});
// If the service changes to batch saves, this breaks even though
// behavior is identical. Test the OUTCOME, not the implementation.

// ✅ Test the outcome
it('should persist the project in the database', async () => {
  await service.create(input);
  const saved = await repo.findById(expectedId);
  expect(saved).not.toBeNull();
  expect(saved.name).toBe(input.name);
});

// ❌ Shared mutable state between tests
let sharedProject: Project;
beforeAll(async () => {
  sharedProject = await createProject(); // other tests depend on this
});
// Tests become order-dependent and flaky

// ✅ Each test creates its own data
it('should archive a project', async () => {
  const project = await createTestProject(); // isolated setup
  await service.archive(project.id);
  const archived = await repo.findById(project.id);
  expect(archived.status).toBe('archived');
});

// ❌ Overly broad assertions
expect(result).toEqual(expected); // compares entire large object
// Fails on unrelated field additions, hard to debug

// ✅ Assert on relevant fields only
expect(result).toMatchObject({
  status: 'active',
  name: 'Expected Name',
});

// ❌ No assertion (test always passes)
it('should do something', async () => {
  await service.doSomething();
  // No expect() — this test is worthless
});

// ❌ Sleeping in tests
it('should process eventually', async () => {
  await service.enqueue(job);
  await sleep(5000); // arbitrary wait
  const result = await getResult();
  expect(result).toBeDefined();
});

// ✅ Use polling/waitFor utilities
it('should process eventually', async () => {
  await service.enqueue(job);
  const result = await waitFor(() => getResult(), {
    timeout: 5000,
    interval: 100,
  });
  expect(result).toBeDefined();
});
```

---

## 12. Security Rules

### 12.1 OWASP Top 10 Checklist

Every engineer must understand and guard against these threats:

| # | Threat | Our Defense |
|---|--------|-------------|
| 1 | **Injection** | Parameterized queries (never string interpolation). Zod validation at API boundary. |
| 2 | **Broken Auth** | JWT with short TTL (15min), refresh rotation, MFA enforcement for admin. |
| 3 | **Sensitive Data Exposure** | AES-256-GCM at rest, TLS 1.2+ in transit, PII masked in logs. |
| 4 | **XXE** | JSON-only API (no XML parsing). |
| 5 | **Broken Access Control** | RBAC enforced at service layer + middleware. Row-level org scoping. |
| 6 | **Security Misconfiguration** | Hardened defaults, no debug mode in prod, security headers enforced. |
| 7 | **XSS** | React auto-escaping, CSP headers, no `dangerouslySetInnerHTML` without review. |
| 8 | **Insecure Deserialization** | Schema validation (Zod) before any deserialization. No `eval()`. |
| 9 | **Known Vulnerabilities** | `pnpm audit` in CI, Dependabot/Renovate for dependency updates. |
| 10 | **Insufficient Logging** | All auth events, permission checks, data access logged with request ID. |

### 12.2 Input Validation

```typescript
// RULE: Validate ALL external input at the API boundary.
// Never trust client data. Ever.

import { z } from 'zod';

// ✅ Strict schema validation
const CreateProjectSchema = z.object({
  name: z.string()
    .min(1, 'Name is required')
    .max(200, 'Name cannot exceed 200 characters')
    .trim()
    .refine(
      (val) => !/<script/i.test(val),
      'Name contains invalid characters'
    ),
  description: z.string()
    .max(2000)
    .trim()
    .optional(),
  orgId: z.string().uuid('Invalid organization ID'),
});

// ✅ Validate in controller/middleware before service layer
const dto = CreateProjectSchema.parse(req.body);
// Zod throws ZodError if validation fails → caught by error handler → 400

// ❌ NEVER trust input without validation
const project = await projectService.create(req.body); // RAW BODY — DANGEROUS
```

### 12.3 SQL Injection Prevention

```typescript
// ✅ Parameterized queries (always)
const user = await db.query(
  'SELECT * FROM users WHERE email = $1 AND org_id = $2',
  [email, orgId]
);

// ✅ Query builder with parameterization
const projects = await db
  .select()
  .from(projectsTable)
  .where(eq(projectsTable.orgId, orgId))
  .limit(pageSize);

// ❌ NEVER string interpolation in SQL
const user = await db.query(
  `SELECT * FROM users WHERE email = '${email}'` // SQL INJECTION VULNERABILITY
);
```

### 12.4 Authentication & Authorization

```typescript
// RULE: Authentication (who are you?) and Authorization (what can you do?)
// are separate concerns. Both are required for every protected endpoint.

// Authentication: verified by middleware
// Authorization: checked in the service or guard

// ✅ Permission check at service layer
async deleteProject(projectId: string, userId: string): Promise<void> {
  const project = await this.projectRepo.findById(projectId);
  if (!project) throw new NotFoundError('Project not found');

  // Authorization: check ownership AND permission
  const hasPermission = await this.permissionService.check(userId, 'projects.delete', {
    resourceId: projectId,
    orgId: project.orgId,
  });

  if (!hasPermission) {
    throw new ForbiddenError('You do not have permission to delete this project');
  }

  await this.projectRepo.softDelete(projectId);
}

// ❌ NEVER skip authorization
async deleteProject(projectId: string): Promise<void> {
  await this.projectRepo.delete(projectId); // Anyone can delete anything!
}

// ❌ NEVER use client-side-only auth checks
// The UI can hide a button, but the API must ALWAYS enforce permissions.
```

### 12.5 Secrets in Code

```typescript
// ❌ NEVER commit secrets, API keys, or credentials
const API_KEY = 'sk_live_abc123xyz';  // CAREER-ENDING MISTAKE
const dbPassword = 'p@ssw0rd!';       // ABSOLUTELY NOT

// ✅ Load from environment
const API_KEY = process.env.STRIPE_API_KEY;
if (!API_KEY) throw new Error('STRIPE_API_KEY environment variable is required');

// ✅ Use the config service
const dbConfig = configService.get<DatabaseConfig>('database');
```

Pre-commit hooks scan for common secret patterns (API keys, tokens, passwords).

### 12.6 Security Headers

All API responses include:

```
Strict-Transport-Security: max-age=63072000; includeSubDomains; preload
Content-Security-Policy: default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
X-XSS-Protection: 0
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=(), geolocation=()
```

---

## 13. Performance Rules

### 13.1 API Performance Budgets

| Metric | Target | Alert Threshold |
|--------|--------|-----------------|
| p50 response time | < 50ms | > 100ms |
| p95 response time | < 200ms | > 500ms |
| p99 response time | < 500ms | > 1s |
| Error rate | < 0.1% | > 1% |
| Throughput | > 1000 rps per instance | < 500 rps |

### 13.2 Frontend Performance Budgets

| Metric | Target |
|--------|--------|
| First Contentful Paint (FCP) | < 1.2s |
| Largest Contentful Paint (LCP) | < 2.5s |
| Cumulative Layout Shift (CLS) | < 0.1 |
| Total Blocking Time (TBT) | < 200ms |
| JavaScript bundle (initial load) | < 200 KB gzipped |
| JavaScript bundle (per route chunk) | < 50 KB gzipped |

### 13.3 Database Performance Rules

```sql
-- ✅ Rule: Every WHERE clause column must have an index (for tables > 1000 rows)
-- Detected by EXPLAIN ANALYZE in integration tests and slow query monitoring

-- ✅ Rule: Every query must have a LIMIT
SELECT * FROM projects WHERE org_id = $1 ORDER BY created_at DESC LIMIT 25;

-- ❌ NEVER: Unbounded queries
SELECT * FROM audit_logs WHERE org_id = $1; -- could return millions of rows

-- ✅ Rule: Use COUNT estimates for large tables
SELECT reltuples::bigint AS estimate FROM pg_class WHERE relname = 'audit_logs';
-- NOT: SELECT COUNT(*) FROM audit_logs; (sequential scan on millions of rows)

-- ✅ Rule: Foreign key columns always have indexes
CREATE INDEX idx_projects_org_id ON projects(org_id);
CREATE INDEX idx_project_members_user_id ON project_members(user_id);

-- ✅ Rule: Use pagination (cursor-based preferred)
SELECT * FROM projects
WHERE org_id = $1
  AND created_at < $2  -- cursor from previous page
ORDER BY created_at DESC
LIMIT 26;             -- fetch N+1 to determine hasNext
```

### 13.4 N+1 Query Prevention

```typescript
// ❌ N+1 pattern (1 query + N queries)
const projects = await projectRepo.findByOrg(orgId);
for (const project of projects) {
  project.owner = await userRepo.findById(project.ownerId); // N queries!
}

// ✅ Batch loading (2 queries total)
const projects = await projectRepo.findByOrg(orgId);
const ownerIds = [...new Set(projects.map(p => p.ownerId))];
const owners = await userRepo.findByIds(ownerIds);
const ownerMap = new Map(owners.map(o => [o.id, o]));

for (const project of projects) {
  project.owner = ownerMap.get(project.ownerId) ?? null;
}

// ✅ Or use a JOIN in the repository
const projects = await db.query(`
  SELECT p.*, u.name AS owner_name, u.email AS owner_email
  FROM projects p
  JOIN users u ON u.id = p.created_by
  WHERE p.org_id = $1
  ORDER BY p.created_at DESC
  LIMIT $2
`, [orgId, pageSize]);

// ✅ Or use a DataLoader (for GraphQL-style batching)
const userLoader = new DataLoader((ids: string[]) =>
  userRepo.findByIds(ids)
);
// Later: const owner = await userLoader.load(project.ownerId);
```

### 13.5 Caching Strategy

```typescript
// ── Cache hierarchy ──────────────────────────────────────────
// L1: In-memory (per-process, Map/LRU, TTL < 60s) — hot data
// L2: Redis (shared across processes, TTL < 5min) — warm data
// L3: Database (source of truth) — cold data

// ✅ Cache with explicit TTL and invalidation
const cacheKey = `projects:${orgId}:list`;
let projects = await cache.get<Project[]>(cacheKey);

if (!projects) {
  projects = await projectRepo.findByOrg(orgId);
  await cache.set(cacheKey, projects, { ttl: 30 }); // 30 seconds
}

// ✅ Invalidate on mutation
async updateProject(id: string, data: UpdateProjectDTO): Promise<Project> {
  const project = await this.projectRepo.update(id, data);
  await this.cache.delete(`projects:${project.orgId}:list`);
  await this.cache.delete(`project:${id}`);
  return project;
}

// ❌ NEVER cache without TTL (stale data forever)
await cache.set(cacheKey, data); // No TTL — data becomes permanently stale

// ❌ NEVER cache user-specific data in a shared key
await cache.set('projects', data); // Which org? Which user?
```

---

## 14. Logging Rules

### 14.1 Log Levels

| Level | When to Use | Example |
|-------|-------------|---------|
| `error` | Something failed and needs attention. Action required. | Database connection lost, payment processing failed |
| `warn` | Something unexpected happened but was handled. Worth investigating. | Rate limit approached, retry succeeded after failure, deprecated API used |
| `info` | Normal operational events. Business-meaningful actions. | User logged in, project created, deployment completed |
| `debug` | Detailed diagnostic info for development. Never in production by default. | Request payload, query parameters, cache hit/miss |

### 14.2 Structured Logging

All logs are structured JSON. Never use unstructured `console.log` in production code.

```typescript
// ✅ Structured logging with context
logger.info('Project created', {
  projectId: project.id,
  orgId: project.orgId,
  createdBy: userId,
  slug: project.slug,
  duration: endTime - startTime,
});

// Output:
// {
//   "level": "info",
//   "message": "Project created",
//   "timestamp": "2025-01-15T10:30:00.000Z",
//   "service": "api",
//   "module": "projects",
//   "requestId": "req_abc123",
//   "traceId": "trace_xyz789",
//   "projectId": "proj_456",
//   "orgId": "org_123",
//   "createdBy": "user_789",
//   "slug": "crispr-phase-iii",
//   "duration": 42
// }

// ❌ Unstructured logging
console.log('Created project ' + project.id + ' for org ' + orgId);

// ❌ Logging sensitive data
logger.info('User login', { email, password: password }); // NEVER LOG PASSWORDS
logger.info('Payment processed', { cardNumber: '4111...' }); // NEVER LOG CARD NUMBERS

// ✅ Mask sensitive data
logger.info('User login', {
  email: maskEmail(email), // j***e@example.com
  ip: req.ip,
  userAgent: req.headers['user-agent'],
});
```

### 14.3 What to Log

```
✅ Always log:
  - Authentication events (login, logout, failed login, token refresh)
  - Authorization failures (permission denied)
  - Resource creation/modification/deletion
  - External API calls (URL, method, status, duration — NOT body)
  - Background job start/completion/failure
  - Database migration execution
  - Configuration changes
  - Error details (with request context, WITHOUT stack traces to users)

❌ Never log:
  - Passwords, tokens, API keys, secrets
  - Full credit card numbers (log last 4 only)
  - Personal health information (PHI)
  - Full request/response bodies in production (truncate to 1KB max)
  - Stack traces in user-facing responses (log internally, return reference ID)
```

### 14.4 Request Logging

Every API request is logged with correlation IDs:

```typescript
// Middleware automatically adds:
{
  "requestId": "req_abc123",     // Unique per request (X-Request-Id header)
  "traceId": "trace_xyz789",    // Distributed trace ID (OpenTelemetry)
  "spanId": "span_def456",      // Current span ID
  "userId": "user_123",         // Authenticated user (if any)
  "orgId": "org_456",           // User's organization
  "method": "POST",
  "path": "/v1/projects",
  "statusCode": 201,
  "duration": 42,               // Response time in ms
  "userAgent": "Mozilla/5.0…",
  "ip": "203.0.113.50"
}
```

---

## 15. Error Handling

### 15.1 Error Hierarchy

```typescript
// @symbiont/shared/errors/

// ── Base Error ───────────────────────────────────────────────
export abstract class AppError extends Error {
  abstract readonly statusCode: number;
  abstract readonly code: string;
  readonly isOperational: boolean = true;
  readonly timestamp: string = new Date().toISOString();

  constructor(
    message: string,
    readonly details?: Record<string, unknown>,
  ) {
    super(message);
    this.name = this.constructor.name;
    Error.captureStackTrace(this, this.constructor);
  }

  toJSON() {
    return {
      type: `https://api.symbiontfoundation.io/errors/${this.code}`,
      title: this.name,
      status: this.statusCode,
      detail: this.message,
      ...(this.details && { errors: this.details }),
    };
  }
}

// ── Specific Error Classes ───────────────────────────────────

export class ValidationError extends AppError {
  readonly statusCode = 400;
  readonly code = 'validation-error';

  constructor(message: string, fieldErrors?: FieldError[]) {
    super(message, { fields: fieldErrors });
  }
}

export class NotFoundError extends AppError {
  readonly statusCode = 404;
  readonly code = 'not-found';

  constructor(resource: string, identifier?: string) {
    super(
      identifier
        ? `${resource} with ID "${identifier}" was not found`
        : `${resource} not found`,
    );
  }
}

export class ForbiddenError extends AppError {
  readonly statusCode = 403;
  readonly code = 'forbidden';
}

export class ConflictError extends AppError {
  readonly statusCode = 409;
  readonly code = 'conflict';
}

export class QuotaExceededError extends AppError {
  readonly statusCode = 429;
  readonly code = 'quota-exceeded';
}

export class ExternalServiceError extends AppError {
  readonly statusCode = 502;
  readonly code = 'external-service-error';
  readonly isOperational = true;
}

// ── Non-operational errors (bugs, not expected conditions) ────
// These indicate programmer errors, not user errors.
// They should crash the process (in a controlled way) so we
// detect and fix them immediately.
```

### 15.2 Error Handling Patterns

```typescript
// ── Service layer: throw domain errors ───────────────────────

async archiveProject(projectId: string, userId: string): Promise<Project> {
  const project = await this.projectRepo.findById(projectId);

  // Specific, actionable error
  if (!project) {
    throw new NotFoundError('Project', projectId);
  }

  if (project.status === 'archived') {
    throw new ConflictError('Project is already archived');
  }

  if (!await this.canUserArchive(userId, project)) {
    throw new ForbiddenError('You do not have permission to archive this project');
  }

  return this.projectRepo.update(projectId, { status: 'archived' });
}

// ── Controller layer: let errors propagate to global handler ─

@Post('/:id/archive')
async archive(@Param('id') id: string, @CurrentUser() user: AuthUser) {
  // No try/catch needed — global error handler catches everything
  const project = await this.projectService.archiveProject(id, user.id);
  return { data: project };
}

// ── Global error handler middleware ──────────────────────────

function errorHandler(error: Error, req: Request, res: Response, next: NextFunction) {
  // Generate a reference ID for support
  const referenceId = generateReferenceId();

  if (error instanceof AppError && error.isOperational) {
    // Operational error: expected condition (validation, not found, etc.)
    logger.warn('Operational error', {
      referenceId,
      code: error.code,
      message: error.message,
      statusCode: error.statusCode,
      requestId: req.id,
      userId: req.user?.id,
      path: req.path,
    });

    return res.status(error.statusCode).json({
      ...error.toJSON(),
      instance: req.path,
      referenceId,
    });
  }

  // Non-operational error: bug, unexpected condition
  logger.error('Unhandled error', {
    referenceId,
    error: error.message,
    stack: error.stack,
    requestId: req.id,
    userId: req.user?.id,
    path: req.path,
    method: req.method,
  });

  // Never expose internal details to the client
  return res.status(500).json({
    type: 'https://api.symbiontfoundation.io/errors/internal',
    title: 'Internal Server Error',
    status: 500,
    detail: 'An unexpected error occurred. Please try again or contact support.',
    referenceId,    // client can share this with support for debugging
    instance: req.path,
  });
}
```

### 15.3 Error Handling Anti-Patterns

```typescript
// ❌ Swallowing errors silently
try {
  await riskyOperation();
} catch (error) {
  // error is silently ignored — we'll never know it happened
}

// ❌ Catching and logging but continuing in a broken state
try {
  const config = await loadConfig();
} catch (error) {
  console.log('Config load failed');
  // config is undefined — everything after this is broken
}

// ❌ Generic error messages
throw new Error('Something went wrong'); // Useless for debugging

// ❌ Exposing internal details to users
res.status(500).json({
  error: error.message,
  stack: error.stack,       // NEVER expose stack traces
  query: 'SELECT * FROM…', // NEVER expose SQL
});

// ❌ Using try/catch as control flow
try {
  const user = await findUser(id);
} catch (e) {
  // Using exception for expected "not found" case
  // This is expensive and unclear
}

// ✅ Use explicit checks for expected conditions
const user = await findUser(id);
if (!user) {
  throw new NotFoundError('User', id);
}

// ❌ Catching too broadly
try {
  await complexOperation();
} catch (error) {
  // We don't know if this is a validation error, a DB error,
  // a network error, or a programmer mistake.
  // Each requires a different response.
  res.status(500).json({ error: 'Failed' });
}
```

---

## 16. Dependency Management

### 16.1 Rules

| Rule | Detail |
|------|--------|
| **pnpm only** | Not npm, not yarn. `pnpm` for deterministic installs, efficient disk usage, and strict dependency isolation. |
| **Lockfile is committed** | `pnpm-lock.yaml` is always committed. Drift between lockfile and `package.json` breaks CI. |
| **Exact versions for direct dependencies** | Use `1.2.3`, not `^1.2.3`, in apps. Ranges `^` are acceptable in library packages. |
| **Weekly audit** | `pnpm audit` runs in CI. Critical/high vulnerabilities block merge. |
| **Automated updates** | Renovate Bot opens PRs for dependency updates, grouped by category. |
| **No duplicate packages** | `pnpm` strict mode prevents installing the same package at different versions. |
| **Evaluate before adding** | New dependencies require justification (see 16.2). |

### 16.2 Dependency Evaluation Checklist

Before adding a new dependency, ask:

```
□ Is the stdlib/existing dependency sufficient? Can we write this in < 50 lines?
□ Is the package actively maintained? (commits in last 6 months, responsive to issues)
□ Does it have a reasonable number of downloads? (proxy for community vetting)
□ Is the bundle size acceptable? (check via bundlephobia.com)
□ Does it have TypeScript types (built-in or @types)?
□ Is the license compatible? (MIT, Apache 2.0, BSD — check with legal for others)
□ Does `pnpm audit` report any vulnerabilities?
□ Are there fewer than 20 transitive dependencies? (dependency chain risk)
□ Would a team member be able to maintain a fork if the project is abandoned?
```

### 16.3 Prohibited Packages

| Package | Reason | Alternative |
|---------|--------|-------------|
| `moment` | Massive bundle, deprecated | `date-fns` or `dayjs` |
| `lodash` (full) | 72KB gzipped for 2 functions | `lodash-es` individual imports or native JS |
| `request` | Deprecated | `undici` (Node built-in), `ky` |
| `express` ≤ v4 | Security issues | `express@5`, `fastify`, or `hono` |
| `uuid` v3 | Deprecated | `crypto.randomUUID()` (Node built-in) |
| Any package with known critical CVE | Security | Patched version or alternative |

---

## 17. Configuration Management

### 17.1 Configuration Hierarchy

```
1. Default values (in code)           ← lowest priority
2. Config file (config/default.ts)
3. Environment-specific config (config/production.ts)
4. Environment variables               ← highest priority
```

### 17.2 Configuration Module

```typescript
// config/app.config.ts

import { z } from 'zod';

const AppConfigSchema = z.object({
  // Server
  port: z.coerce.number().int().min(1).max(65535).default(3000),
  host: z.string().default('0.0.0.0'),
  env: z.enum(['development', 'staging', 'production']).default('development'),

  // Database
  database: z.object({
    host: z.string(),
    port: z.coerce.number().default(5432),
    name: z.string(),
    user: z.string(),
    password: z.string(),
    ssl: z.boolean().default(false),
    poolMin: z.coerce.number().default(2),
    poolMax: z.coerce.number().default(10),
    connectionTimeoutMs: z.coerce.number().default(5000),
  }),

  // Redis
  redis: z.object({
    url: z.string().url(),
    keyPrefix: z.string().default('symbiont:'),
  }),

  // Auth
  auth: z.object({
    jwtSecret: z.string().min(32),
    jwtExpiresIn: z.string().default('15m'),
    refreshTokenExpiresIn: z.string().default('7d'),
    bcryptRounds: z.coerce.number().default(12),
  }),

  // Rate Limiting
  rateLimit: z.object({
    windowMs: z.coerce.number().default(60000),
    maxRequests: z.coerce.number().default(100),
  }),

  // Feature Flags
  features: z.object({
    pluginMarketplace: z.boolean().default(false),
    aiAssistant: z.boolean().default(false),
    advancedAnalytics: z.boolean().default(false),
  }),
});

type AppConfig = z.infer<typeof AppConfigSchema>;

// Load and validate configuration at startup
export function loadConfig(): AppConfig {
  const raw = {
    port: process.env.PORT,
    host: process.env.HOST,
    env: process.env.NODE_ENV,
    database: {
      host: process.env.DB_HOST,
      port: process.env.DB_PORT,
      name: process.env.DB_NAME,
      user: process.env.DB_USER,
      password: process.env.DB_PASSWORD,
      ssl: process.env.DB_SSL === 'true',
      poolMin: process.env.DB_POOL_MIN,
      poolMax: process.env.DB_POOL_MAX,
    },
    redis: {
      url: process.env.REDIS_URL,
    },
    auth: {
      jwtSecret: process.env.JWT_SECRET,
      jwtExpiresIn: process.env.JWT_EXPIRES_IN,
      refreshTokenExpiresIn: process.env.REFRESH_TOKEN_EXPIRES_IN,
    },
    rateLimit: {
      windowMs: process.env.RATE_LIMIT_WINDOW_MS,
      maxRequests: process.env.RATE_LIMIT_MAX,
    },
    features: {
      pluginMarketplace: process.env.FEATURE_PLUGIN_MARKETPLACE === 'true',
      aiAssistant: process.env.FEATURE_AI_ASSISTANT === 'true',
      advancedAnalytics: process.env.FEATURE_ADVANCED_ANALYTICS === 'true',
    },
  };

  const result = AppConfigSchema.safeParse(raw);

  if (!result.success) {
    console.error('❌ Configuration validation failed:');
    for (const error of result.error.errors) {
      console.error(`  ${error.path.join('.')}: ${error.message}`);
    }
    process.exit(1);
  }

  return result.data;
}
```

### 17.3 Environment Variables

```bash
# .env.example — COMMITTED to git (no real values)
# Copy to .env and fill in values

# Server
PORT=3000
HOST=0.0.0.0
NODE_ENV=development

# Database
DB_HOST=localhost
DB_PORT=5432
DB_NAME=symbiont_dev
DB_USER=symbiont
DB_PASSWORD=          # ← set locally, never committed
DB_SSL=false

# Redis
REDIS_URL=redis://localhost:6379

# Auth
JWT_SECRET=           # ← set locally, min 32 characters
JWT_EXPIRES_IN=15m
REFRESH_TOKEN_EXPIRES_IN=7d

# Feature Flags
FEATURE_PLUGIN_MARKETPLACE=false
FEATURE_AI_ASSISTANT=false
```

### 17.4 Feature Flags

```typescript
// Feature flags control rollout of incomplete or risky features.
// They are NOT a substitute for proper branching/PRs.

// ✅ Check feature flag
if (config.features.pluginMarketplace) {
  router.use('/marketplace', marketplaceRoutes);
}

// ✅ UI: conditional rendering based on feature flag
function Sidebar() {
  const { features } = useConfig();

  return (
    <nav>
      <NavItem to="/projects">Projects</NavItem>
      {features.pluginMarketplace && (
        <NavItem to="/marketplace">Marketplace</NavItem>
      )}
    </nav>
  );
}

// Rules for feature flags:
// 1. Flags are boolean. No multi-variate flags without explicit approval.
// 2. Flags have an owner and an expiration date (max 90 days).
// 3. When a flag is fully rolled out, the code is cleaned up within 2 sprints.
// 4. Dead flags (expired, never cleaned up) are a code smell tracked in tech debt backlog.
```

---

## 18. Secrets Management

### 18.1 Rules

| Rule | Detail |
|------|--------|
| **Never commit secrets** | No API keys, tokens, passwords, certificates in source control. Ever. |
| **Use a secrets manager** | Production secrets stored in HashiCorp Vault, AWS Secrets Manager, or GCP Secret Manager. |
| **Rotate regularly** | API keys rotated quarterly. JWT signing keys rotated monthly. |
| **Least privilege** | Each service gets only the secrets it needs. No shared "master key." |
| **Pre-commit scanning** | `gitleaks` runs as a pre-commit hook to prevent accidental secret commits. |
| **Encrypted at rest** | Secrets encrypted with AES-256-GCM in the secrets manager. |
| **Audit access** | Every secret access is logged with identity, timestamp, and context. |

### 18.2 Secret Detection

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.18.0
    hooks:
      - id: gitleaks
        args: ['--config', '.gitleaks.toml']
```

```toml
# .gitleaks.toml
[allowlist]
  paths = [
    '''\.env\.example$''',
    '''test/fixtures/''',
  ]

[[rules]]
  id = "generic-api-key"
  description = "Generic API Key"
  regex = '''(?i)(api[_-]?key|apikey)\s*[:=]\s*['\"]?([a-z0-9]{32,})'''

[[rules]]
  id = "aws-access-key"
  description = "AWS Access Key"
  regex = '''AKIA[0-9A-Z]{16}'''

[[rules]]
  id = "jwt-token"
  description = "JWT Token"
  regex = '''eyJ[a-zA-Z0-9_-]*\.eyJ[a-zA-Z0-9_-]*\.[a-zA-Z0-9_-]+'''
```

### 18.3 Incident Response for Leaked Secrets

If a secret is accidentally committed:

```
1. IMMEDIATELY rotate the secret (don't wait for the PR to be merged)
2. Remove the commit from history (git filter-branch or BFG Repo Cleaner)
3. Force push to all affected branches
4. Audit access logs for the exposed secret
5. Report to Security Team via #security-incidents Slack channel
6. Post-mortem within 48 hours
```

---

## 19. Code Smells & Anti-Patterns

### 19.1 Code Smells (Warning Signs)

```typescript
// ── God Object ───────────────────────────────────────────────
// A class that knows too much or does too much.

// ❌ God object
class ProjectManager {
  createProject() { }
  deleteProject() { }
  sendProjectNotification() { }
  calculateProjectBilling() { }
  renderProjectChart() { }
  migrateProjectDatabase() { }
  validateProjectPermissions() { }
  exportProjectToCSV() { }
}

// ✅ Split by responsibility
class ProjectService { create() { } delete() { } archive() { } }
class ProjectNotificationService { send() { } }
class ProjectBillingService { calculate() { } }
class ProjectExportService { toCSV() { } toPDF() { } }

// ── Primitive Obsession ──────────────────────────────────────
// Using primitives where domain objects communicate intent better.

// ❌ Stringly typed
function createUser(name: string, email: string, role: string, orgId: string) { }
createUser('Alice', 'alice@example.com', 'admin', 'org_123');
// Easy to swap arguments — role and orgId are both strings

// ✅ Use typed objects
interface CreateUserCommand {
  name: string;
  email: Email;        // Branded type
  role: UserRole;      // Enum/union
  orgId: OrgId;        // Branded type
}
function createUser(command: CreateUserCommand) { }

// ── Feature Envy ─────────────────────────────────────────────
// A method that uses more data from another class than its own.

// ❌ Feature envy
class InvoiceRenderer {
  render(invoice: Invoice) {
    const subtotal = invoice.items.reduce((sum, i) => sum + i.price * i.quantity, 0);
    const tax = subtotal * invoice.taxRate;
    const total = subtotal + tax;
    // ^^^ This calculation belongs in Invoice, not InvoiceRenderer
  }
}

// ✅ Move logic to the owning class
class Invoice {
  get subtotal(): number {
    return this.items.reduce((sum, i) => sum + i.price * i.quantity, 0);
  }
  get tax(): number { return this.subtotal * this.taxRate; }
  get total(): number { return this.subtotal + this.tax; }
}

class InvoiceRenderer {
  render(invoice: Invoice) {
    const { subtotal, tax, total } = invoice; // Just read the values
  }
}

// ── Shotgun Surgery ──────────────────────────────────────────
// Making one conceptual change requires editing many files.
// Symptom: "To add a new status, I need to change 8 files."
// Solution: Centralize the status definition and derive all behavior from it.

// ── Dead Code ────────────────────────────────────────────────
// Unreachable code, unused imports, commented-out blocks.
// Rule: Delete it. Git remembers. Commented-out code is noise.

// ── Magic Numbers ────────────────────────────────────────────
// ❌
if (retryCount > 5) { }
await sleep(3000);
const items = data.slice(0, 25);

// ✅
const MAX_RETRIES = 5;
const RETRY_DELAY_MS = 3000;
const DEFAULT_PAGE_SIZE = 25;

if (retryCount > MAX_RETRIES) { }
await sleep(RETRY_DELAY_MS);
const items = data.slice(0, DEFAULT_PAGE_SIZE);
```

### 19.2 Architectural Anti-Patterns

```typescript
// ── Distributed Monolith ─────────────────────────────────────
// Microservices that can't be deployed independently because
// they share databases, require synchronized deployments,
// or have tight temporal coupling.
// Solution: If services can't be deployed independently, they
// should be in the same module (modular monolith).

// ── Chatty Services ──────────────────────────────────────────
// Service A makes 20 HTTP calls to Service B to render one page.
// Solution: Aggregate data at the source, use events, or merge the services.

// ── Anemic Domain Model ─────────────────────────────────────
// Domain objects that are just data bags (structs) with no behavior.
// All logic lives in "service" classes that manipulate the data.

// ❌ Anemic model
class Project {
  id: string;
  name: string;
  status: string;
  // Just data, no behavior
}

class ProjectService {
  archive(project: Project) {
    if (project.status === 'archived') throw new Error('Already archived');
    project.status = 'archived';
    // All logic external to the domain object
  }
}

// ✅ Rich domain model (where complexity warrants it)
class Project {
  private _status: ProjectStatus;

  archive(): void {
    if (this._status === 'archived') {
      throw new ConflictError('Project is already archived');
    }
    this._status = 'archived';
    this.addDomainEvent(new ProjectArchivedEvent(this.id));
  }
}

// ── Premature Abstraction ────────────────────────────────────
// Creating interfaces, factories, and abstractions "just in case"
// before there's a concrete need.
// Rule of Three: Don't abstract until you have 3 concrete cases.

// ❌ Over-abstracted (for a single implementation)
interface IProjectRepository { }
interface IProjectRepositoryFactory { }
class ProjectRepositoryFactoryImpl implements IProjectRepositoryFactory { }
class PostgresProjectRepository implements IProjectRepository { }

// ✅ Start simple
class ProjectRepository { } // concrete class
// Extract interface WHEN you need a second implementation (e.g., for testing)
```

---

## 20. Refactoring Guidelines

### 20.1 When to Refactor

```
✅ Refactor when:
  - You're about to add a feature and the current structure makes it hard
  - A code review identifies a smell that's blocking understanding
  - Test coverage reveals untestable code due to tight coupling
  - Performance profiling shows a structural bottleneck
  - You've touched the same spaghetti code 3 times and keep introducing bugs

❌ Don't refactor when:
  - "I don't like the style" (apply via formatter, not manual refactoring)
  - The code works, is tested, and nobody needs to change it
  - You're in the middle of a feature branch (refactor first, then feature)
  - It's a drive-by refactor in an unrelated PR (separate PR please)
  - You don't have test coverage to validate the refactor
```

### 20.2 Refactoring Process

```
1. Identify the smell or structural problem
2. Ensure test coverage exists (add tests first if not)
3. Create a separate PR for the refactor (never mix with feature work)
4. Make changes in small, compilable steps (each commit compiles and tests pass)
5. Run the full test suite after each step
6. Verify no behavior change (tests pass without modification)
7. Document the refactoring rationale in the PR description
```

### 20.3 Common Refactoring Moves

```typescript
// ── Extract Function ─────────────────────────────────────────
// Before: one large function doing too much

// ❌
async function handleOrderSubmission(req, res) {
  // 50 lines of validation
  // 30 lines of discount calculation
  // 20 lines of inventory check
  // 40 lines of payment processing
  // 15 lines of notification
}

// ✅ After: small, focused functions
async function handleOrderSubmission(req, res) {
  const order = validateOrder(req.body);
  const pricing = calculatePricing(order);
  await verifyInventory(order.items);
  const payment = await processPayment(pricing);
  await notifyOrderConfirmation(order, payment);
  res.status(201).json({ orderId: order.id });
}

// ── Replace Conditional with Polymorphism ─────────────────────
// Before: type-switching with if/else chains

// ❌
function calculateShipping(order: Order): number {
  if (order.type === 'standard') {
    return order.weight * 0.5;
  } else if (order.type === 'express') {
    return order.weight * 1.5 + 10;
  } else if (order.type === 'overnight') {
    return order.weight * 3.0 + 25;
  }
  throw new Error('Unknown order type');
}

// ✅ After: strategy pattern
const shippingStrategies: Record<OrderType, ShippingCalculator> = {
  standard:  (order) => order.weight * 0.5,
  express:   (order) => order.weight * 1.5 + 10,
  overnight: (order) => order.weight * 3.0 + 25,
};

function calculateShipping(order: Order): number {
  const calculator = shippingStrategies[order.type];
  if (!calculator) throw new ValidationError(`Unknown order type: ${order.type}`);
  return calculator(order);
}

// ── Introduce Parameter Object ───────────────────────────────
// Before: functions with many parameters

// ❌
function searchProjects(
  orgId: string, query: string, status: string,
  page: number, pageSize: number, sortBy: string,
  sortOrder: string, createdAfter: Date, createdBefore: Date
) { }

// ✅ After: grouped into an options object
interface SearchProjectsOptions {
  orgId: string;
  query?: string;
  status?: ProjectStatus;
  pagination: { page: number; pageSize: number };
  sort?: { field: string; order: 'asc' | 'desc' };
  dateRange?: { after?: Date; before?: Date };
}

function searchProjects(options: SearchProjectsOptions) { }
```

---

## 21. Release Process

### 21.1 Release Workflow

```
main branch (continuous delivery to staging)
  │
  ├─ Every merge to main → auto-deploy to staging
  │
  ├─ Weekly release cadence (Tuesday 10:00 UTC)
  │
  ├─ Release branch: release/v{major}.{minor}.{patch}
  │     ├─ Cherry-pick fixes if needed (no new features)
  │     ├─ Final QA on staging
  │     ├─ Changelog generated from conventional commits
  │     └─ Tag: v{major}.{minor}.{patch}
  │
  ├─ Deploy to production (automated, triggered by tag)
  │     ├─ Rolling deployment (zero downtime)
  │     ├─ Canary: 5% traffic for 15 minutes
  │     ├─ Monitor error rates, latency, key metrics
  │     ├─ Auto-rollback if error rate > 1%
  │     └─ Full rollout if canary passes
  │
  └─ Post-release
        ├─ Merge release branch back to main
        ├─ Close release milestone
        ├─ Notify stakeholders (#releases channel)
        └─ Update documentation site
```

### 21.2 Semantic Versioning Rules

```
Given version MAJOR.MINOR.PATCH:

MAJOR: Breaking API changes (existing clients may break)
  - Removing an API endpoint
  - Changing a response schema in incompatible ways
  - Removing a public function from a shared package
  
MINOR: New features (backward-compatible)
  - Adding a new API endpoint
  - Adding optional fields to a response
  - Adding a new component to @symbiont/ui
  
PATCH: Bug fixes, security patches (backward-compatible)
  - Fixing a calculation error
  - Patching a security vulnerability
  - Correcting a typo in an error message
```

### 21.3 Hotfix Process

```
Production issue detected
  │
  ├─ 1. Acknowledge in #incidents (< 15 min)
  │
  ├─ 2. Branch from latest release tag
  │     hotfix/SYM-XXXX-description
  │
  ├─ 3. Implement minimal fix (smallest possible change)
  │     - Include regression test
  │     - No refactoring, no feature work
  │
  ├─ 4. PR review (expedited: 1 reviewer, can be synchronous)
  │
  ├─ 5. Merge to release branch AND main
  │
  ├─ 6. Deploy to production (skip canary for critical fixes)
  │
  ├─ 7. Verify fix in production
  │
  └─ 8. Post-mortem within 48 hours
```

### 21.4 Database Migration in Releases

```
Migration Safety Checklist:
  □ Migration is backward-compatible with current code AND new code
  □ Migration has been tested against a production-size dataset
  □ Migration completes within 60 seconds
  □ Migration has a rollback script (down migration)
  □ No exclusive locks on large tables (use ALTER TABLE … NOT VALID)
  □ Deploy code first (handles both old and new schema), then migrate
  □ For large tables: use background migration (pt-online-schema-change)
```

```
Safe migration order for schema changes:
  
  Adding a column:
    1. Deploy code that handles column being absent (default values)
    2. Run migration to add column (nullable, with default)
    3. Deploy code that writes to new column
    4. Backfill existing rows (background job)
    5. Deploy code that reads from new column
    6. (Later) Add NOT NULL constraint if needed

  Removing a column:
    1. Deploy code that no longer reads the column
    2. Deploy code that no longer writes the column
    3. Run migration to drop column
    
  Renaming a column:
    1. Add new column
    2. Dual-write to both columns
    3. Backfill old → new
    4. Switch reads to new column
    5. Stop writing to old column
    6. Drop old column
```

---

## 22. Developer Onboarding

### 22.1 Day 1: Environment Setup

```bash
# 1. Clone the repository
git clone git@github.com:symbiont-foundation/symbiont.git
cd symbiont

# 2. Run the setup script (installs tools, dependencies, configures editors)
make setup
# This script:
#   - Checks Node.js version (nvm use)
#   - Installs pnpm
#   - Runs pnpm install
#   - Copies .env.example to .env
#   - Starts Docker containers (Postgres, Redis)
#   - Runs database migrations
#   - Seeds development data
#   - Installs Git hooks (Husky)
#   - Configures VS Code settings

# 3. Start the development server
make dev
# Starts API on :3000, Web on :3001, Storybook on :6006

# 4. Verify everything works
make test        # Run all tests
make lint        # Run all linters
make typecheck   # Run TypeScript compiler

# 5. Open the app
open http://localhost:3001
# Login: dev@symbiont.local / development-password-123
```

### 22.2 Week 1: Orientation Checklist

```markdown
## Week 1 Onboarding Checklist

### Day 1-2: Setup & Exploration
- [ ] Development environment running (make dev works)
- [ ] All tests passing locally
- [ ] Read this Engineering Standards Manual (you're doing it now 🎉)
- [ ] Read the Architecture Overview (docs/onboarding/architecture-overview.md)
- [ ] Explore the codebase: identify the module you'll be working in
- [ ] Join Slack channels: #engineering, #code-reviews, #incidents, #releases

### Day 3-4: First Contribution
- [ ] Pick a "good first issue" from the backlog
- [ ] Create a feature branch following naming conventions
- [ ] Make changes, write tests
- [ ] Open a PR following the PR template
- [ ] Respond to review feedback
- [ ] Merge your first PR 🎉

### Day 5: Deep Dive
- [ ] Shadow an on-call rotation (observe, don't act)
- [ ] Read 3 recent ADRs to understand past decisions
- [ ] Review 2 open PRs from teammates (practice the review checklist)
- [ ] Set up your monitoring dashboard (Grafana/Datadog)
- [ ] 1:1 with your tech lead: discuss team practices and expectations
```

### 22.3 Onboarding Buddy System

Every new engineer is paired with an **onboarding buddy** for their first 30 days:

```
Buddy responsibilities:
  - Available for questions (no question is too basic)
  - First reviewer on new hire's PRs (provides detailed feedback)
  - Walks through a recent incident post-mortem
  - Introduces team rituals (standup, retro, design review)
  - Checks in daily for first week, then weekly
  - Shares "unwritten knowledge" (shortcuts, gotchas, tribal wisdom)
```

### 22.4 Access Request Checklist

```markdown
## New Engineer Access Requests

Automated via onboarding ticket (manager submits):

- [ ] GitHub: added to `symbiont-foundation` org, appropriate team
- [ ] CI/CD: read access to pipelines
- [ ] Cloud console: read-only access to staging (no production initially)
- [ ] Secrets manager: no access (request per-service as needed)
- [ ] Error tracking (Sentry): team member access
- [ ] Monitoring (Datadog/Grafana): viewer access
- [ ] Internal docs (Notion/Confluence): full access
- [ ] Slack: added to all engineering channels
- [ ] Calendar: added to team ceremonies
- [ ] VPN: configured and tested
- [ ] 1Password/Vault: team vault access

Production access granted after:
  - 30 days on the team
  - Completed the security awareness module
  - Shadowed at least one on-call shift
  - Approved by team lead
```

### 22.5 Recommended Learning Path

```
Month 1: Foundations
  ├─ Complete 3-5 "good first issues"
  ├─ Read all ADRs for your team's domain
  ├─ Understand the CI/CD pipeline end-to-end
  └─ Give your first code review

Month 2: Depth
  ├─ Own a medium-sized feature (with buddy support)
  ├─ Write your first ADR
  ├─ Participate in a design review
  └─ Shadow on-call for one rotation

Month 3: Independence
  ├─ Own a feature end-to-end (design through deployment)
  ├─ Mentor a newer team member on a small task
  ├─ Contribute to the engineering standards (propose improvement)
  └─ Take on-call responsibility (with backup)
```

---

## Appendix A: Tool Inventory

| Category | Tool | Purpose |
|----------|------|---------|
| **Language** | TypeScript 5.x | Primary language |
| **Runtime** | Node.js 20 LTS | Server runtime |
| **Package Manager** | pnpm 9.x | Dependency management |
| **Monorepo** | Turborepo | Build orchestration |
| **API Framework** | NestJS / Hono | HTTP server |
| **Frontend** | React 18, Next.js 14 | UI |
| **Testing** | Vitest, Playwright | Unit/integration/E2E |
| **Linting** | ESLint, Prettier, Stylelint | Code quality |
| **Database** | PostgreSQL 16 | Primary store |
| **Cache** | Redis 7 | Caching, sessions, rate limits |
| **Queue** | BullMQ (Redis) | Background jobs |
| **Events** | NATS / Redis Streams | Event bus |
| **Container** | Docker, Docker Compose | Local development |
| **Orchestration** | Kubernetes | Production deployment |
| **CI/CD** | GitHub Actions | Automation |
| **Monitoring** | OpenTelemetry, Grafana | Observability |
| **Error Tracking** | Sentry | Error aggregation |
| **Secrets** | HashiCorp Vault | Secrets management |
| **CDN** | Cloudflare | Static assets, edge |
| **Documentation** | Storybook, Typedoc | Component/API docs |

---

## Appendix B: Quick Reference Card

```
╔══════════════════════════════════════════════════════╗
║             SYMBIONT ENGINEERING CHEAT SHEET          ║
╠══════════════════════════════════════════════════════╣
║                                                      ║
║  Branch:  feat/SYM-1234-short-description            ║
║  Commit:  feat(projects): add project archival       ║
║  PR:      < 400 lines, 1 concern, 1+ approval       ║
║  Tests:   ≥80% line coverage, no flaky tests         ║
║  Logs:    Structured JSON, never log secrets         ║
║  Errors:  Domain errors, RFC 7807 responses          ║
║  SQL:     Parameterized, indexed, paginated          ║
║  Config:  Validated at startup, env vars override    ║
║  Deploy:  main → staging (auto), tag → prod (canary) ║
║                                                      ║
║  When in doubt:                                      ║
║    1. Does it serve the user?                        ║
║    2. Is it correct?                                 ║
║    3. Is it clear?                                   ║
║    4. Is it tested?                                  ║
║    5. Is it secure?                                  ║
║                                                      ║
╚══════════════════════════════════════════════════════╝
```

---

**End of Document — Symbiont Engineering Standards Manual v2.0.0 (Meridian)**

*This document is a living standard. Propose changes via PR to `docs/standards/engineering-standards.md`. All engineers are encouraged to contribute improvements.*
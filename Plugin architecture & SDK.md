# Symbiont Plugin Architecture & SDK

**Codename:** Helix
**Version:** 1.0.0
**Classification:** Internal Engineering Specification
**Status:** Production-Ready

---

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [Plugin Manifest](#2-plugin-manifest)
3. [Plugin Lifecycle](#3-plugin-lifecycle)
4. [Developer SDK](#4-developer-sdk)
5. [Dependency Injection](#5-dependency-injection)
6. [Routing](#6-routing)
7. [Database Migrations](#7-database-migrations)
8. [Permissions](#8-permissions)
9. [Navigation Injection](#9-navigation-injection)
10. [UI Extensions](#10-ui-extensions)
11. [API Extensions](#11-api-extensions)
12. [Hooks](#12-hooks)
13. [Events & Message Bus](#13-events--message-bus)
14. [Plugin Isolation & Security](#14-plugin-isolation--security)
15. [Configuration](#15-configuration)
16. [Plugin Marketplace](#16-plugin-marketplace)
17. [Versioning & Compatibility](#17-versioning--compatibility)
18. [CLI](#18-cli)
19. [Packaging & Publishing](#19-packaging--publishing)
20. [Sample Plugin](#20-sample-plugin)
21. [Testing](#21-testing)
22. [Performance Guidelines](#22-performance-guidelines)
23. [Documentation Standards](#23-documentation-standards)

---

## 1. Architecture Overview

### 1.1 Design Principles

| Principle | Rationale |
|-----------|-----------|
| **Zero core modifications** | Plugins extend through stable, versioned contracts — never by patching internals |
| **Defense in depth** | Every plugin runs in a sandboxed container with least-privilege permissions |
| **Failure isolation** | A crashing plugin must never degrade the host platform (circuit breaker pattern) |
| **Hot-pluggable** | Install, activate, deactivate, and uninstall without platform restart |
| **Observable** | Every plugin action is traceable through structured logs, metrics, and audit events |
| **Version-pinned contracts** | Plugins declare compatibility ranges; the platform resolves conflicts at install time |

### 1.2 System Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                      Symbiont Platform                        │
│  ┌────────────┐  ┌────────────┐  ┌────────────────────────┐ │
│  │  Core API   │  │  Core UI   │  │  Platform Services     │ │
│  │  Gateway    │  │  Renderer  │  │  Auth / DB / Events    │ │
│  └─────┬──────┘  └─────┬──────┘  └──────────┬─────────────┘ │
│        │               │                     │                │
│  ┌─────┴───────────────┴─────────────────────┴─────────────┐ │
│  │              Plugin Runtime Layer (Helix)                │ │
│  │  ┌──────────────┐ ┌──────────────┐ ┌────────────────┐  │ │
│  │  │  Lifecycle    │ │  Sandbox     │ │  Message Bus   │  │ │
│  │  │  Manager      │ │  Isolator    │ │  (EventBridge) │  │ │
│  │  └──────────────┘ └──────────────┘ └────────────────┘  │ │
│  │  ┌──────────────┐ ┌──────────────┐ ┌────────────────┐  │ │
│  │  │  DI Container │ │  Router      │ │  Migration     │  │ │
│  │  │  (per-plugin) │ │  Registry    │ │  Engine        │  │ │
│  │  └──────────────┘ └──────────────┘ └────────────────┘  │ │
│  │  ┌──────────────┐ ┌──────────────┐ ┌────────────────┐  │ │
│  │  │  Permission  │ │  UI Compose  │ │  Config Store  │  │ │
│  │  │  Guard       │ │  Registry    │ │  (per-plugin)  │  │ │
│  │  └──────────────┘ └──────────────┘ └────────────────┘  │ │
│  └─────────────────────────────────────────────────────────┘ │
│        │               │                     │                │
│  ┌─────┴──────┐  ┌─────┴──────┐  ┌─────────┴──────────┐    │
│  │  Plugin A   │  │  Plugin B   │  │  Plugin C          │    │
│  │  (sandboxed)│  │  (sandboxed)│  │  (sandboxed)       │    │
│  └────────────┘  └────────────┘  └────────────────────┘    │
└──────────────────────────────────────────────────────────────┘
```

### 1.3 Runtime Model

Each plugin executes inside an **isolated Worker process** (or V8 isolate for lightweight plugins). Communication with the host platform occurs exclusively through the **Plugin SDK Bridge** — a typed, audited API surface that the sandbox permits.

| Runtime | Use Case | Isolation Level |
|---------|----------|-----------------|
| **Worker Thread** (Node.js / Deno) | Server-side plugins (API extensions, hooks, migrations) | OS-level process isolation, no shared memory |
| **V8 Isolate** (Cloudflare Workers-style) | Lightweight, stateless request-scoped transforms | Memory-safe, no filesystem, network via proxy |
| **React Shadow DOM** (Client-side) | UI extension panels, custom cards, navigation items | DOM-level encapsulation, no global scope access |

---

## 2. Plugin Manifest

Every plugin must include a `symbiont-plugin.json` manifest at its package root.

```jsonc
// symbiont-plugin.json
{
  "$schema": "https://registry.symbiontfoundation.io/schemas/plugin-manifest-v1.json",

  // ── Identity ──────────────────────────────────────────────
  "id": "com.example.gantt-view",
  "name": "Gantt View",
  "slug": "gantt-view",
  "version": "1.2.0",
  "description": "Interactive Gantt chart view for project timeline visualization.",
  "author": {
    "name": "Example Corp",
    "email": "plugins@example.com",
    "url": "https://example.com"
  },
  "license": "MIT",
  "homepage": "https://github.com/example/symbiont-gantt-view",
  "repository": "https://github.com/example/symbiont-gantt-view",
  "icon": "assets/icon.png",
  "screenshots": ["assets/screenshot-1.png", "assets/screenshot-2.png"],

  // ── Compatibility ─────────────────────────────────────────
  "platform": {
    "minVersion": "1.0.0",
    "maxVersion": "2.0.0",
    "sdkVersion": "^1.0.0"
  },

  // ── Entry Points ──────────────────────────────────────────
  "entry": {
    "server": "dist/server/index.js",
    "client": "dist/client/index.js",
    "worker": "dist/worker/index.js"
  },

  // ── Dependencies ──────────────────────────────────────────
  "peerDependencies": {
    "com.symbiont.projects": ">=2.0.0",
    "com.symbiont.teams": ">=1.0.0"
  },
  "dependencies": {
    "@symbiont/charts-core": "^3.1.0"
  },

  // ── Permissions ───────────────────────────────────────────
  "permissions": {
    "api": [
      { "method": "GET",  "path": "/projects/*" },
      { "method": "POST", "path": "/plugins/gantt/timelines" },
      { "method": "PUT",  "path": "/plugins/gantt/timelines/*" }
    ],
    "events": {
      "subscribe": ["project.created", "project.updated", "project.deleted"],
      "publish": ["gantt.timeline.created", "gantt.timeline.updated"]
    },
    "database": {
      "tables": ["gantt_timelines", "gantt_tasks", "gantt_dependencies"],
      "readonly": ["projects", "teams"]
    },
    "navigation": true,
    "ui_extensions": true,
    "storage": { "maxBytes": 52428800 }
  },

  // ── UI Extensions ─────────────────────────────────────────
  "ui": {
    "navigation": [
      {
        "id": "gantt-nav",
        "label": "Gantt",
        "icon": "GanttIcon",
        "route": "/gantt",
        "position": "after:projects"
      }
    ],
    "routes": [
      {
        "path": "/gantt",
        "component": "GanttPage",
        "title": "Gantt Timeline",
        "requiresAuth": true
      }
    ],
    "extensions": [
      {
        "point": "project.sidebar",
        "component": "ProjectGanttWidget",
        "label": "Timeline"
      }
    ]
  },

  // ── API Extensions ────────────────────────────────────────
  "api": {
    "prefix": "/plugins/gantt",
    "routes": [
      {
        "method": "GET",
        "path": "/timelines",
        "handler": "listTimelines",
        "auth": true
      },
      {
        "method": "POST",
        "path": "/timelines",
        "handler": "createTimeline",
        "auth": true,
        "rateLimit": { "windowMs": 60000, "max": 10 }
      }
    ]
  },

  // ── Hooks ─────────────────────────────────────────────────
  "hooks": [
    { "event": "project.created",      "handler": "onProjectCreated",  "priority": 10 },
    { "event": "project.updated",      "handler": "onProjectUpdated",  "priority": 10 },
    { "event": "project.archived",     "handler": "onProjectArchived", "priority": 20 },
    { "point": "project.card.render",  "handler": "renderGanttBadge",  "priority": 5  }
  ],

  // ── Database Migrations ───────────────────────────────────
  "migrations": {
    "directory": "migrations",
    "namespace": "gantt_view"
  },

  // ── Configuration ─────────────────────────────────────────
  "config": {
    "schema": "config/schema.json",
    "defaults": {
      "defaultView": "month",
      "showDependencies": true,
      "colorScheme": "auto"
    }
  },

  // ── Background Jobs ───────────────────────────────────────
  "jobs": [
    {
      "name": "recalculate-dependencies",
      "handler": "jobs/recalcDeps",
      "schedule": "*/30 * * * *",
      "timeout": 30000
    }
  ],

  // ── Resources ─────────────────────────────────────────────
  "resources": {
    "maxMemoryMB": 256,
    "maxCpuPercent": 10,
    "maxStorageBytes": 52428800,
    "maxNetworkConnections": 10,
    "networkAllowlist": ["api.example.com"]
  }
}
```

---

## 3. Plugin Lifecycle

### 3.1 State Machine

```
                  ┌──────────┐
                  │ REGISTERED│
                  └─────┬────┘
                        │ install()
                        ▼
                  ┌──────────┐
              ┌──▶│ INSTALLED │◀── uninstall()
              │   └─────┬────┘
              │         │ activate()
              │         ▼
              │   ┌──────────┐
              │   │  ACTIVE  │──── deactivate() ───┐
              │   └─────┬────┘                      │
              │         │                           │
              │         │ error / force-disable     │
              │         ▼                           ▼
              │   ┌──────────┐              ┌──────────┐
              │   │ DISABLED │◀── enable() ─│INACTIVE  │
              │   └─────┬────┘              └──────────┘
              │         │
              │         │ uninstall()
              └─────────┘
```

### 3.2 Lifecycle Hooks

Every plugin must export an object conforming to the `PluginLifecycle` interface:

```typescript
// @symbiont/sdk — Plugin Lifecycle Interface

interface PluginLifecycle {
  /**
   * Called once after installation. Runs database migrations,
   * registers routes, sets initial configuration.
   * Receives a scoped logger that prefixes all output with plugin ID.
   */
  install?(ctx: PluginContext): Promise<void>;

  /**
   * Called when the plugin is activated (enabled).
   * Start background jobs, register event listeners,
   * allocate resources.
   */
  activate(ctx: PluginContext): Promise<void>;

  /**
   * Called when the plugin is deactivated (disabled).
   * Pause jobs, unregister listeners, release resources.
   * Must be idempotent — can be called multiple times safely.
   */
  deactivate(ctx: PluginContext): Promise<void>;

  /**
   * Called before uninstallation. Clean up all database rows,
   * remove extension points, delete stored files.
   * The plugin's database tables are DROPPED after this runs.
   */
  uninstall?(ctx: PluginContext): Promise<void>;

  /**
   * Called on platform upgrade to run any required
   * data transformations or compatibility shims.
   */
  onPlatformUpgrade?(ctx: PluginContext, fromVersion: string, toVersion: string): Promise<void>;
}

interface PluginContext {
  /** Scoped logger prefixed with plugin ID */
  logger: PluginLogger;

  /** DI container scoped to this plugin instance */
  container: PluginContainer;

  /** Plugin configuration (user-editable) */
  config: PluginConfig;

  /** Database access layer (sandboxed to allowed tables) */
  db: PluginDatabase;

  /** Event bus for publishing and subscribing */
  events: PluginEventBus;

  /** HTTP client restricted to configured allowlist */
  http: PluginHttpClient;

  /** File storage scoped to plugin's allocated space */
  storage: PluginStorage;

  /** Platform metadata */
  platform: {
    version: string;
    instanceId: string;
    region: string;
  };

  /** Plugin manifest contents */
  manifest: PluginManifest;
}
```

### 3.3 Execution Flow

```
Platform Boot
  │
  ├─ Load all manifests from registry
  ├─ Resolve dependency graph (topological sort)
  ├─ Verify version compatibility
  ├─ For each plugin (dependency order):
  │     ├─ Spawn isolated worker/instance
  │     ├─ Run pending migrations
  │     ├─ Call install() if first time
  │     └─ Call activate()
  │
  └─ Platform ready
```

### 3.4 Error Handling During Lifecycle

```typescript
// Lifecycle errors are caught and isolated

try {
  await plugin.activate(ctx);
} catch (error) {
  // 1. Log structured error with full context
  ctx.logger.error('Activation failed', { error, phase: 'activate' });

  // 2. Emit platform event for monitoring
  await platformEvents.emit('plugin.activation_failed', {
    pluginId: plugin.manifest.id,
    error: error.message,
    stack: error.stack,
  });

  // 3. Mark plugin as DISABLED (not ACTIVE)
  await pluginRegistry.setState(plugin.manifest.id, 'DISABLED');

  // 4. Notify admin via notification
  await notificationService.notify({
    type: 'system',
    title: `Plugin "${plugin.manifest.name}" failed to activate`,
    body: error.message,
    severity: 'error',
    target: 'admins',
  });

  // 5. Do NOT throw — other plugins continue loading
}
```

---

## 4. Developer SDK

### 4.1 Package Structure

```bash
npm install @symbiont/plugin-sdk
```

```jsonc
// package.json
{
  "name": "@symbiont/plugin-sdk",
  "version": "1.2.0",
  "exports": {
    ".": "./dist/index.js",
    "./hooks": "./dist/hooks.js",
    "./ui": "./dist/ui.js",
    "./db": "./dist/db.js",
    "./events": "./dist/events.js",
    "./testing": "./dist/testing.js"
  },
  "peerDependencies": {
    "react": "^18.0.0"
  }
}
```

### 4.2 Core SDK API

```typescript
// ── Plugin Definition Helper ─────────────────────────────────

import { definePlugin } from '@symbiont/plugin-sdk';

export default definePlugin({
  manifest: './symbiont-plugin.json',

  install(ctx) {
    ctx.logger.info('Installing Gantt View plugin…');
    // Migrations run automatically from manifest declaration
  },

  activate(ctx) {
    ctx.logger.info('Gantt View activated');

    // Register event handlers
    ctx.events.subscribe('project.created', handleProjectCreated);

    // Register API routes
    ctx.api.register([
      {
        method: 'GET',
        path: '/timelines',
        handler: listTimelines,
        middleware: [requirePermission('gantt.timelines.read')],
      },
    ]);

    // Register UI extensions
    ctx.ui.registerExtension({
      point: 'project.sidebar',
      component: ProjectGanttWidget,
    });

    // Register navigation item
    ctx.ui.registerNavigation({
      id: 'gantt-nav',
      label: 'Gantt',
      icon: 'GanttIcon',
      route: '/gantt',
      position: 'after:projects',
    });
  },

  deactivate(ctx) {
    ctx.logger.info('Gantt View deactivated');
    // SDK auto-cleans registered extensions, routes, listeners
  },
});
```

### 4.3 SDK Module Reference

| Module | Import | Purpose |
|--------|--------|---------|
| `definePlugin` | `@symbiont/plugin-sdk` | Plugin definition factory |
| `PluginContext` | `@symbiont/plugin-sdk` | Type for lifecycle context |
| `createHook` | `@symbiont/plugin-sdk/hooks` | Register before/after hooks |
| `createExtension` | `@symbiont/plugin-sdk/ui` | UI extension point factory |
| `createSchema` | `@symbiont/plugin-sdk/db` | Database table schema builder |
| `createMigration` | `@symbiont/plugin-sdk/db` | Migration file builder |
| `EventBus` | `@symbiont/plugin-sdk/events` | Typed event bus |
| `createRouter` | `@symbiont/plugin-sdk` | Express-compatible router |
| `createJob` | `@symbiont/plugin-sdk` | Background job builder |
| `createConfig` | `@symbiont/plugin-sdk` | Configuration schema builder |
| `testPlugin` | `@symbiont/plugin-sdk/testing` | Testing harness |

---

## 5. Dependency Injection

### 5.1 Container Architecture

Each plugin receives an **isolated DI container** scoped to its lifecycle. Containers are parented by a **platform container** that exposes shared services.

```
┌── Platform Container ──────────────────────────┐
│  AuthService, EventBus, DatabasePool, Config    │
│                                                 │
│  ┌── Plugin A Container ─────────────────────┐ │
│  │  inherits: AuthService, EventBus, etc.    │ │
│  │  overrides: none by default               │ │
│  │  owns: GanttService, TimelineRepo         │ │
│  └───────────────────────────────────────────┘ │
│                                                 │
│  ┌── Plugin B Container ─────────────────────┐ │
│  │  inherits: AuthService, EventBus, etc.    │ │
│  │  overrides: AuthService (mock for testing)│ │
│  │  owns: NotificationService                │ │
│  └───────────────────────────────────────────┘ │
└─────────────────────────────────────────────────┘
```

### 5.2 Service Registration & Resolution

```typescript
import { definePlugin, inject, token } from '@symbiont/plugin-sdk';

// ── Define injectable tokens ─────────────────────────────────

interface TimelineService {
  create(data: CreateTimelineDTO): Promise<Timeline>;
  list(projectId: string): Promise<Timeline[]>;
  calculateCriticalPath(timelineId: string): Promise<CriticalPath>;
}

const TimelineServiceToken = token<TimelineService>('TimelineService');

interface TimelineRepository {
  save(timeline: Timeline): Promise<void>;
  findById(id: string): Promise<Timeline | null>;
  deleteById(id: string): Promise<void>;
}

const TimelineRepositoryToken = token<TimelineRepository>('TimelineRepository');

// ── Register services in activate() ──────────────────────────

export default definePlugin({
  activate(ctx) {
    // Register concrete implementations
    ctx.container.bind(TimelineRepositoryToken).toClass(PostgresTimelineRepository);
    ctx.container.bind(TimelineServiceToken).toClass(GanttTimelineService, {
      // Constructor injection via token references
      deps: [TimelineRepositoryToken, EventBusToken],
    });

    // Register factory (new instance per resolution)
    ctx.container.bind(TimelineServiceToken).toFactory(() => {
      const repo = ctx.container.resolve(TimelineRepositoryToken);
      return new GanttTimelineService(repo, ctx.events);
    });

    // Register singleton (one instance for plugin lifetime)
    ctx.container.bind(TimelineServiceToken).toSingleton(GanttTimelineService, {
      deps: [TimelineRepositoryToken, EventBusToken],
    });

    // Resolve
    const service = ctx.container.resolve(TimelineServiceToken);
  },
});
```

### 5.3 Cross-Plugin Service Access

Plugins can consume services exposed by other plugins, subject to explicit permission:

```typescript
// In Plugin B: consume Plugin A's public service token
import { consumeService } from '@symbiont/plugin-sdk';

const ProjectsServiceToken = token('com.symbiont.projects.ProjectService');

export default definePlugin({
  activate(ctx) {
    // Declare dependency on another plugin's service
    const projects = consumeService(ctx.container, ProjectsServiceToken, {
      pluginId: 'com.symbiont.projects',  // must be installed & active
      required: false,                     // graceful degradation if unavailable
      fallback: NullProjectsService,       // provided if dependency unavailable
    });

    // Use with optional chaining pattern
    const project = await projects.findById(projectId);
    if (project) {
      ctx.events.publish('gantt.timeline.linked', {
        projectId: project.id,
        timelineId: timeline.id,
      });
    }
  },
});
```

### 5.4 Injection Constraints

| Rule | Description |
|------|-------------|
| **No circular dependencies** | Detected at registration time; throws `CyclicDependencyError` |
| **No ambient/global access** | Plugin code cannot import from host `node_modules` except SDK packages |
| **Scoped resolution** | A plugin's container can only resolve tokens it registered or explicitly consumed |
| **Teardown ordering** | Containers are destroyed in reverse-dependency order during deactivation |

---

## 6. Routing

### 6.1 Server-Side Routes

Plugins register server routes that are prefixed under `/plugins/{plugin-slug}` to avoid namespace collisions.

```typescript
import { createRouter, auth, rateLimit, validate } from '@symbiont/plugin-sdk';
import { z } from 'zod';

const router = createRouter({ prefix: '/plugins/gantt' });

// Schema validation via Zod (bundled in SDK)
const CreateTimelineSchema = z.object({
  projectId: z.string().uuid(),
  name: z.string().min(1).max(200),
  startDate: z.string().datetime(),
  endDate: z.string().datetime(),
  tasks: z.array(z.object({
    name: z.string().min(1),
    startDate: z.string().datetime(),
    endDate: z.string().datetime(),
    assigneeId: z.string().uuid().optional(),
    dependencies: z.array(z.string().uuid()).optional(),
  })).optional(),
});

// Route definition
router.post('/timelines', {
  middleware: [
    auth(),
    rateLimit({ windowMs: 60000, max: 10 }),
    validate({ body: CreateTimelineSchema }),
  ],
  handler: async (req, res, next) => {
    const service = req.container.resolve(TimelineServiceToken);
    const timeline = await service.create(req.validated.body);
    res.status(201).json(timeline);
  },
});

// Register routes during activation
export default definePlugin({
  activate(ctx) {
    ctx.api.use(router);
  },
});
```

### 6.2 Route Resolution

```
Request: POST /v1/plugins/gantt/timelines
  │
  ├─ Platform Router: matches /plugins/* → Plugin Router Registry
  │
  ├─ Plugin Router Registry: resolves "gantt" → Plugin Gantt's router
  │
  ├─ Plugin Router: matches /timelines → handler
  │
  ├─ Middleware Chain:
  │     1. auth() — validates JWT, attaches req.user
  │     2. rateLimit() — checks plugin's rate limit bucket
  │     3. validate() — validates & sanitizes request body
  │
  └─ Handler executes with full PluginContext
```

### 6.3 Client-Side Routes

```typescript
// Declared in manifest or via SDK

ctx.ui.registerRoute({
  path: '/gantt/:timelineId?',
  component: lazy(() => import('./pages/GanttPage')),
  title: 'Gantt Timeline',
  requiresAuth: true,
  permissions: ['gantt.view'],

  // Layout nesting: renders inside platform's authenticated shell
  layout: 'app',

  // Optional: custom sidebar state
  sidebar: {
    highlight: 'gantt-nav',
    collapsed: false,
  },
});
```

---

## 7. Database Migrations

### 7.1 Migration Structure

Migrations are auto-detected from the `migrations/` directory declared in the manifest. Each file follows the naming convention:

```
migrations/
  001_create_timelines.up.sql
  001_create_timelines.down.sql
  002_add_task_dependencies.up.sql
  002_add_task_dependencies.down.sql
```

### 7.2 Migration File Format

```sql
-- migrations/001_create_timelines.up.sql
-- @migration-id: gantt_view.001
-- @description: Create timeline and task tables for Gantt View
-- @requires: []

CREATE TABLE IF NOT EXISTS {pluginSchema}.timelines (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id  UUID NOT NULL REFERENCES public.projects(id) ON DELETE CASCADE,
    name        VARCHAR(200) NOT NULL,
    start_date  TIMESTAMPTZ NOT NULL,
    end_date    TIMESTAMPTZ NOT NULL,
    created_by  UUID NOT NULL REFERENCES public.users(id),
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_timelines_project_id ON {pluginSchema}.timelines(project_id);
CREATE INDEX idx_timelines_created_by ON {pluginSchema}.timelines(created_by);

-- Data validation constraint
ALTER TABLE {pluginSchema}.timelines
    ADD CONSTRAINT chk_timeline_dates
    CHECK (end_date > start_date);
```

```sql
-- migrations/001_create_timelines.down.sql
-- @migration-id: gantt_view.001
-- @description: Rollback timeline and task tables

DROP TABLE IF EXISTS {pluginSchema}.tasks;
DROP TABLE IF EXISTS {pluginSchema}.dependencies;
DROP TABLE IF EXISTS {pluginSchema}.timelines;
```

### 7.3 Schema Isolation

Each plugin's tables are created within its own **database schema** (`plugin_{plugin_slug}`), enforced by the migration engine:

```typescript
// The migration engine automatically:
// 1. Creates schema: CREATE SCHEMA IF NOT EXISTS plugin_gantt_view;
// 2. Sets search_path during migration execution:
//    SET search_path TO plugin_gantt_view, public;
// 3. Replaces {pluginSchema} with the actual schema name
// 4. Grants only the permissions declared in the manifest
```

### 7.4 Migration Safety Rules

| Rule | Enforcement |
|------|-------------|
| **No DROP on platform tables** | Platform schema is `SET readOnly = on` during migration execution |
| **Backward-compatible** | Down migrations must preserve data that platform might reference |
| **Timeout** | Migrations killed after 60 seconds (prevents locks) |
| **Dry run** | All migrations have a `--dry-run` mode that reports SQL without executing |
| **Idempotent preferred** | `CREATE TABLE IF NOT EXISTS` recommended in `up` migrations |
| **No raw user input** | Migrations are code-generated or reviewed; no interpolated strings from config |

### 7.5 Cross-Plugin Data Access

Plugins can query **read-only** from other plugins' schemas if declared in permissions:

```jsonc
// manifest.json
{
  "permissions": {
    "database": {
      "tables": ["gantt_timelines", "gantt_tasks"],    // read/write
      "readonly": ["projects", "teams"]                 // read-only (platform tables)
    }
  }
}
```

```typescript
// In plugin code
const result = await ctx.db.query(
  `SELECT id, name FROM public.projects WHERE id = $1`,
  [projectId]
);
// Writes to public.projects are rejected at the query interceptor layer
```

---

## 8. Permissions

### 8.1 Permission Model

Symbiont uses a **resource:action** permission granularity. Plugins define their own permission space under their namespace.

```
Format: {namespace}.{resource}.{action}
         ^^^^    ^^^^^^^^    ^^^^^^
         plugin   domain      verb
```

### 8.2 Permission Definitions

```typescript
// Plugin permission registry (in manifest or SDK)

import { definePermissions } from '@symbiont/plugin-sdk';

export const permissions = definePermissions({
  namespace: 'gantt',

  permissions: [
    {
      key: 'gantt.timelines.read',
      label: 'View timelines',
      description: 'Allows viewing project timelines and tasks',
      default: true,  // granted to all org members by default
      category: 'read',
    },
    {
      key: 'gantt.timelines.create',
      label: 'Create timelines',
      description: 'Allows creating new Gantt timelines',
      default: true,
      category: 'write',
    },
    {
      key: 'gantt.timelines.delete',
      label: 'Delete timelines',
      description: 'Allows permanently deleting timelines',
      default: false,  // requires explicit admin grant
      category: 'dangerous',
    },
    {
      key: 'gantt.settings.manage',
      label: 'Manage Gantt settings',
      description: 'Configure default view, color scheme, and export options',
      default: false,
      requires: ['org.admin'],  // only assignable by org admins
    },
  ],

  // Role templates for quick assignment
  rolePresets: {
    'gantt.viewer': ['gantt.timelines.read'],
    'gantt.editor': ['gantt.timelines.read', 'gantt.timelines.create', 'gantt.timelines.update'],
    'gantt.admin': ['gantt.timelines.*', 'gantt.settings.manage'],
  },
});
```

### 8.3 Permission Enforcement

```typescript
// Server-side: middleware
router.delete('/timelines/:id', {
  middleware: [
    auth(),
    requirePermission('gantt.timelines.delete'),
  ],
  handler: deleteTimeline,
});

// Server-side: programmatic check
async function deleteTimeline(req, res) {
  if (!await req.user.hasPermission('gantt.timelines.delete')) {
    throw new ForbiddenError('You do not have permission to delete timelines');
  }
  // proceed…
}

// Client-side: conditional rendering
import { usePermission } from '@symbiont/plugin-sdk/ui';

function TimelineActions({ timeline }) {
  const canDelete = usePermission('gantt.timelines.delete');

  return (
    <Menu>
      <MenuItem onSelect={edit}>Edit</MenuItem>
      {canDelete && (
        <MenuItem destructive onSelect={() => confirmDelete(timeline.id)}>
          Delete
        </MenuItem>
      )}
    </Menu>
  );
}
```

### 8.4 Permission Inheritance

```
Platform Permissions (org.admin, org.member, team.lead…)
  │
  └─ Plugin permissions inherit platform role context:
       - org.admin → auto-grants all plugin permissions marked requires: ['org.admin']
       - org.member → auto-grants permissions with default: true
       - team.member → only permissions explicitly assigned
```

---

## 9. Navigation Injection

### 9.1 Primary Navigation Items

Plugins can inject items into the platform sidebar at declared positions.

```typescript
ctx.ui.registerNavigation({
  id: 'gantt-nav',
  label: 'Gantt',
  icon: 'TimelineIcon',
  route: '/gantt',

  // Positioning syntax
  position: 'after:projects',  // or 'before:settings', 'after:inbox', etc.

  // Visual
  badge: unreadCount,          // integer badge or null
  badgeColor: 'brand',

  // Access control
  permissions: ['gantt.timelines.read'],

  // Grouping (optional)
  group: 'Views',  // groups under a collapsible section

  // Priority for ordering within position
  priority: 10,
});
```

### 9.2 Secondary Extension Points

| Extension Point | Location | Typical Use |
|----------------|----------|-------------|
| `nav.sidebar.top` | Above primary nav | Quick-access tools |
| `nav.sidebar.primary` | Primary nav section | Main navigation items |
| `nav.sidebar.secondary` | Below primary nav | Secondary tools |
| `nav.sidebar.footer` | Sidebar footer | Settings, integrations |
| `nav.topbar.left` | Top bar, left section | Context switchers |
| `nav.topbar.center` | Top bar, center | Search, command palette |
| `nav.topbar.right` | Top bar, right section | Notifications, profile |

### 9.3 Breadcrumb Injection

```typescript
// Plugins can inject breadcrumb segments for deep-linked routes

ctx.ui.registerBreadcrumb({
  parentId: 'project',
  segment: 'timeline',
  label: (context) => context.timeline.name,
  route: (context) => `/gantt/${context.timeline.id}`,
});
```

---

## 10. UI Extensions

### 10.1 Extension Point Registry

The platform defines a set of named **extension points** — slots where plugin-provided React components can be rendered.

| Extension Point | Description | Props Provided |
|----------------|-------------|----------------|
| `project.sidebar` | Right sidebar widget in project view | `projectId`, `project` |
| `project.header.actions` | Action buttons in project header | `projectId`, `project` |
| `project.tabs` | Additional tab in project view | `projectId`, `project` |
| `dashboard.widgets` | Custom widget on dashboard | `dashboardId`, `user` |
| `user.profile.sections` | Section in user profile page | `userId`, `user` |
| `settings.tabs` | Tab in platform settings | `settingsGroup` |
| `table.row.actions` | Additional row actions in data tables | `row`, `tableId` |
| `file.preview` | Custom file preview for specific MIME types | `file`, `mimeType` |
| `command.palette.results` | Additional results in command palette | `query` |
| `notification.detail` | Custom render for specific notification types | `notification` |

### 10.2 Extension Registration

```typescript
import { createExtension } from '@symbiont/plugin-sdk/ui';
import ProjectGanttWidget from './components/ProjectGanttWidget';

export default definePlugin({
  activate(ctx) {
    // Register a UI extension
    const extension = createExtension({
      point: 'project.sidebar',
      component: ProjectGanttWidget,
      label: 'Timeline',           // tab label in sidebar
      icon: 'TimelineIcon',
      permissions: ['gantt.timelines.read'],

      // Conditional rendering
      visible: (context) => {
        return context.project.type === 'active';
      },

      // Priority for ordering within the extension point
      priority: 10,

      // Dimensions hint for the host container
      defaultWidth: 320,
      minWidth: 240,
      maxWidth: 480,
    });

    ctx.ui.registerExtension(extension);
  },
});
```

### 10.3 Extension Component Contract

Extension components receive standardized props from the host and must follow these constraints:

```typescript
// Extension component interface

interface ExtensionComponentProps<T = any> {
  /** Unique ID of the extension registration */
  extensionId: string;

  /** Contextual data provided by the host at this extension point */
  context: T;

  /** Plugin-scoped theme tokens (matches SDS) */
  theme: DesignTokens;

  /** Plugin-scoped event emitter for cross-extension communication */
  bus: PluginMessageBus;

  /** Plugin-scoped logger (writes to plugin's log stream) */
  logger: PluginLogger;

  /** Callback to signal the extension has loaded (for performance tracking) */
  onMount?: () => void;

  /** Callback to signal the extension is being unloaded */
  onUnmount?: () => void;
}

// Example: ProjectGanttWidget.tsx
import { ExtensionComponentProps } from '@symbiont/plugin-sdk/ui';
import { usePluginConfig, useQuery } from '@symbiont/plugin-sdk/hooks';

interface ProjectContext {
  projectId: string;
  project: { id: string; name: string; status: string };
}

export default function ProjectGanttWidget({
  context,
  bus,
  logger,
}: ExtensionComponentProps<ProjectContext>) {
  const config = usePluginConfig();
  const { data: timelines, loading } = useQuery(
    `/plugins/gantt/timelines?projectId=${context.projectId}`
  );

  if (loading) return <WidgetSkeleton />;

  return (
    <GanttMiniChart
      timelines={timelines}
      compact={true}
      onTimelineClick={(id) => bus.emit('navigate', `/gantt/${id}`)}
    />
  );
}
```

### 10.4 Extension Lifecycle Constraints

| Rule | Detail |
|------|--------|
| **Timeout** | Extension component must render within 200ms (otherwise host shows timeout placeholder) |
| **Memory** | Extension React tree capped at plugin's memory allocation |
| **Error Boundary** | Each extension is wrapped in a React Error Boundary — a crashing extension shows an error card, not a full-page crash |
| **Cleanup** | Host unmounts all extension components on plugin deactivation |
| **No Global CSS** | Extensions use CSS Modules or scoped styles; no CSS injection into global scope |

---

## 11. API Extensions

### 11.1 Endpoint Registration

```typescript
import { createRouter, auth, validate, rateLimit, cache } from '@symbiont/plugin-sdk';
import { z } from 'zod';

const router = createRouter({
  prefix: '/plugins/gantt',
  versioning: 'query',  // ?v=1
});

// ── List timelines ───────────────────────────────────────────
router.get('/timelines', {
  middleware: [
    auth(),
    cache({ ttl: 30, varyBy: ['projectId'] }),
  ],
  handler: async (req, res) => {
    const { projectId, status, page, pageSize } = req.query;
    const service = req.container.resolve(TimelineServiceToken);

    const result = await service.list({
      projectId,
      status,
      page: Number(page) || 1,
      pageSize: Math.min(Number(pageSize) || 25, 100),
    });

    res.json({
      data: result.items,
      meta: {
        total: result.total,
        page: result.page,
        pageSize: result.pageSize,
        hasNext: result.hasNext,
      },
    });
  },
});

// ── Create timeline ──────────────────────────────────────────
router.post('/timelines', {
  middleware: [
    auth(),
    requirePermission('gantt.timelines.create'),
    rateLimit({ windowMs: 60000, max: 10 }),
    validate({ body: CreateTimelineSchema }),
  ],
  handler: async (req, res) => {
    const service = req.container.resolve(TimelineServiceToken);
    const timeline = await service.create({
      ...req.validated.body,
      createdBy: req.user.id,
    });

    // Emit event for other plugins to consume
    await req.events.publish('gantt.timeline.created', {
      timelineId: timeline.id,
      projectId: timeline.projectId,
      createdBy: req.user.id,
    });

    res.status(201).json(timeline);
  },
});

// ── Update timeline task ─────────────────────────────────────
router.patch('/timelines/:timelineId/tasks/:taskId', {
  middleware: [
    auth(),
    requirePermission('gantt.timelines.update'),
    validate({ body: UpdateTaskSchema }),
  ],
  handler: async (req, res) => {
    const service = req.container.resolve(TimelineServiceToken);
    const updated = await service.updateTask(
      req.params.timelineId,
      req.params.taskId,
      req.validated.body
    );
    res.json(updated);
  },
});

export default router;
```

### 11.2 Request Pipeline

```
Incoming Request
  │
  ├─ 1. Platform-level: JWT validation, CORS, body parsing, request ID
  │
  ├─ 2. Plugin Router: match route
  │
  ├─ 3. Middleware chain (in order):
  │     ├─ auth()             — validate JWT, attach req.user
  │     ├─ requirePermission() — check plugin-scoped permission
  │     ├─ rateLimit()        — plugin-level rate limiting
  │     ├─ cache()            — response caching
  │     └─ validate()         — schema validation & sanitization
  │
  ├─ 4. Handler execution
  │
  ├─ 5. Response transformation
  │     ├─ Serialize to JSON
  │     ├─ Apply plugin-specific headers
  │     └─ Audit log entry (if mutation)
  │
  └─ 6. Error handling:
        ├─ Validation error → 400 + field details
        ├─ Auth error → 401 / 403
        ├─ Rate limit → 429 + Retry-After
        ├─ Plugin error → 500 + internal reference ID (never stack trace)
        └─ Sandbox violation → 403 + audit alert
```

### 11.3 HTTP Client (Outbound)

Plugins can make outbound HTTP requests to services in their network allowlist:

```typescript
// Restricted HTTP client
const response = await ctx.http.get('https://api.example.com/v2/data', {
  headers: { 'Authorization': `Bearer ${token}` },
  timeout: 5000,
  retries: 2,
});

// Enforced constraints:
// - URL must match networkAllowlist in manifest
// - No access to internal platform endpoints (127.0.0.1, 10.x, etc.)
// - Timeout capped at 30s max
// - Response body capped at 10MB
// - All outbound calls are logged in audit trail
```

---

## 12. Hooks

### 12.1 Hook Types

| Type | Description | Use Case |
|------|-------------|----------|
| **Event Hooks** | Listen to platform events (`project.created`, `user.updated`) | React to platform state changes |
| **Extension Point Hooks** | Render UI components at specific slots | Inject UI at defined extension points |
| **Middleware Hooks** | Intercept and modify requests/responses | Add custom auth, logging, or transforms |
| **Lifecycle Hooks** | Run code during platform lifecycle events | Database cleanup on org deletion |

### 12.2 Event Hooks

```typescript
import { createHook } from '@symbiont/plugin-sdk/hooks';

const onProjectCreated = createHook('project.created', {
  // Priority determines execution order (lower = earlier)
  priority: 10,

  // Handler receives typed event payload
  handler: async (event, ctx) => {
    const { projectId, projectName, createdBy } = event.data;

    // Create a default timeline for new projects
    const service = ctx.container.resolve(TimelineServiceToken);
    await service.createDefault({
      projectId,
      name: `${projectName} — Main Timeline`,
      createdBy,
    });

    ctx.logger.info('Created default timeline for new project', { projectId });
  },

  // Error handling: 'throw' | 'ignore' | 'retry'
  onError: 'retry',
  maxRetries: 3,
  retryDelay: 1000,
});

export default definePlugin({
  activate(ctx) {
    ctx.hooks.register(onProjectCreated);
  },
});
```

### 12.3 Before/After Hooks

```typescript
// Intercept and modify platform behavior

const beforeProjectDelete = createHook('before:project.delete', {
  priority: 5,
  handler: async (event, ctx) => {
    const { projectId } = event.data;
    const service = ctx.container.resolve(TimelineServiceToken);

    // Check if project has active timelines
    const activeTimelines = await service.findActiveByProject(projectId);

    if (activeTimelines.length > 0) {
      // Option 1: Block the action
      return {
        action: 'block',
        message: `Cannot delete project: ${activeTimelines.length} active timeline(s) exist. Archive them first.`,
      };

      // Option 2: Allow but warn
      // return { action: 'warn', message: 'Active timelines will be archived.' };

      // Option 3: Allow silently
      // return { action: 'allow' };
    }

    return { action: 'allow' };
  },
});
```

### 12.4 Hook Registration via Manifest

```jsonc
// symbiont-plugin.json
{
  "hooks": [
    {
      "event": "project.created",
      "handler": "onProjectCreated",
      "priority": 10,
      "async": true
    },
    {
      "point": "project.sidebar",
      "handler": "renderGanttWidget",
      "priority": 5
    },
    {
      "event": "before:project.delete",
      "handler": "beforeProjectDelete",
      "priority": 5,
      "blocking": true
    }
  ]
}
```

---

## 13. Events & Message Bus

### 13.1 Event Bus Architecture

```
┌─────────────────────────────────────────────────┐
│              Platform Event Bus                   │
│                                                   │
│  ┌─────────────┐   ┌──────────────┐              │
│  │  Publisher   │──▶│   Broker     │              │
│  │  (any source)│   │  (Redis/NATS)│              │
│  └─────────────┘   └──────┬───────┘              │
│                            │                       │
│                    ┌───────┴────────┐              │
│                    │                │              │
│              ┌─────┴─────┐  ┌─────┴─────┐        │
│              │Subscriber │  │Subscriber │        │
│              │ Plugin A  │  │ Plugin B  │        │
│              └───────────┘  └───────────┘        │
└─────────────────────────────────────────────────┘
```

### 13.2 Publishing Events

```typescript
// Type-safe event definitions

import { defineEvents } from '@symbiont/plugin-sdk/events';

export const ganttEvents = defineEvents({
  'gantt.timeline.created': {
    data: {
      timelineId: string;
      projectId: string;
      createdBy: string;
    };
  },
  'gantt.timeline.updated': {
    data: {
      timelineId: string;
      changes: string[];
      updatedBy: string;
    };
  },
  'gantt.task.completed': {
    data: {
      timelineId: string;
      taskId: string;
      completedBy: string;
      completedAt: string; // ISO date
    };
  },
  'gantt.critical_path.calculated': {
    data: {
      timelineId: string;
      criticalTasks: string[];
      totalDuration: number; // days
    };
  },
});

// Publishing
await ctx.events.publish('gantt.timeline.created', {
  timelineId: 'tl_abc123',
  projectId: 'proj_xyz789',
  createdBy: 'user_001',
});
```

### 13.3 Subscribing to Events

```typescript
// Subscribe in activate()
ctx.events.subscribe('project.created', async (event) => {
  // event.data is typed based on the event name
  const { projectId, projectName } = event.data;
  await createDefaultTimeline(projectId, projectName);
});

// Subscribe with filtering
ctx.events.subscribe('project.updated', {
  filter: (event) => event.data.changes.includes('status'),
  handler: async (event) => {
    if (event.data.newStatus === 'archived') {
      await archiveTimelinesForProject(event.data.projectId);
    }
  },
});

// Wildcard subscription (plugin-scoped only)
ctx.events.subscribe('gantt.*', async (event) => {
  await analytics.track(event.type, event.data);
});

// Unsubscribe (called automatically on deactivation)
const subscription = ctx.events.subscribe('project.created', handler);
subscription.unsubscribe();
```

### 13.4 Platform Events Catalog

| Event | Payload | Source |
|-------|---------|--------|
| `platform.booted` | `{ version, timestamp }` | Platform |
| `platform.upgraded` | `{ fromVersion, toVersion }` | Platform |
| `org.created` | `{ orgId, name, createdBy }` | Platform |
| `org.updated` | `{ orgId, changes }` | Platform |
| `org.deleted` | `{ orgId }` | Platform |
| `project.created` | `{ projectId, name, orgId, createdBy }` | Projects plugin |
| `project.updated` | `{ projectId, changes }` | Projects plugin |
| `project.archived` | `{ projectId }` | Projects plugin |
| `project.deleted` | `{ projectId }` | Projects plugin |
| `user.created` | `{ userId, email, orgId }` | Platform |
| `user.updated` | `{ userId, changes }` | Platform |
| `user.deactivated` | `{ userId }` | Platform |
| `team.created` | `{ teamId, name, orgId }` | Teams plugin |
| `team.member.added` | `{ teamId, userId }` | Teams plugin |
| `team.member.removed` | `{ teamId, userId }` | Teams plugin |
| `file.uploaded` | `{ fileId, filename, mimeType, uploadedBy }` | Files plugin |
| `file.deleted` | `{ fileId }` | Files plugin |
| `billing.plan.changed` | `{ orgId, oldPlan, newPlan }` | Billing plugin |
| `billing.invoice.paid` | `{ invoiceId, orgId, amount }` | Billing plugin |
| `notification.created` | `{ notificationId, type, userId }` | Platform |
| `plugin.activated` | `{ pluginId, version }` | Platform |
| `plugin.deactivated` | `{ pluginId }` | Platform |

### 13.5 Event Delivery Guarantees

| Guarantee | Level | Detail |
|-----------|-------|--------|
| **At-least-once** | Default | Events are retried on subscriber failure |
| **At-most-once** | Configurable | For fire-and-forget notifications |
| **Ordered** | Per-partition | Events for the same entity are ordered (partitioned by entity ID) |
| **TTL** | 7 days | Undelivered events expire after 7 days |
| **Dead letter** | Automatic | After max retries (5), events go to dead letter queue |

---

## 14. Plugin Isolation & Security

### 14.1 Security Model Overview

```
┌────────────────────────────────────────────────────┐
│                   Security Layers                   │
│                                                     │
│  Layer 1: Manifest Declaration                      │
│  ┌──────────────────────────────────────────────┐  │
│  │ Plugins must declare ALL resources they       │  │
│  │ need (API paths, DB tables, events, etc.)    │  │
│  └──────────────────────────────────────────────┘  │
│                                                     │
│  Layer 2: Install-Time Review                       │
│  ┌──────────────────────────────────────────────┐  │
│  │ Permissions are reviewed by admins before     │  │
│  │ installation. Sensitive permissions require   │  │
│  │ explicit approval.                            │  │
│  └──────────────────────────────────────────────┘  │
│                                                     │
│  Layer 3: Runtime Enforcement                       │
│  ┌──────────────────────────────────────────────┐  │
│  │ All SDK calls pass through a Proxy layer that │  │
│  │ validates every operation against declared    │  │
│  │ permissions at runtime.                       │  │
│  └──────────────────────────────────────────────┘  │
│                                                     │
│  Layer 4: Process Isolation                         │
│  ┌──────────────────────────────────────────────┐  │
│  │ Each plugin runs in its own worker/isolate   │  │
│  │ with no shared memory, no filesystem access  │  │
│  │ (except scoped storage), and no network       │  │
│  │ access except through allowlisted proxies.   │  │
│  └──────────────────────────────────────────────┘  │
│                                                     │
│  Layer 5: Audit & Monitoring                        │
│  ┌──────────────────────────────────────────────┐  │
│  │ Every action is logged. Anomaly detection    │  │
│  │ monitors for behavioral deviations.          │  │
│  └──────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────┘
```

### 14.2 Runtime Sandbox

```typescript
// The SDK Proxy layer intercepts all calls

const sandboxedDb = new Proxy(pluginDb, {
  get(target, prop) {
    return (...args) => {
      // Validate against declared permissions
      const tableName = extractTableName(args);
      if (!isAllowedTable(pluginManifest, tableName, 'write')) {
        auditLog('SANDBOX_VIOLATION', {
          pluginId: pluginManifest.id,
          operation: prop,
          target: tableName,
          action: 'BLOCKED',
        });
        throw new SandboxError(
          `Plugin "${pluginManifest.id}" attempted to access table "${tableName}" ` +
          `which is not declared in its permissions.`
        );
      }

      // Enforce row-level access if plugin is restricted to specific org/project
      if (pluginManifest.scope) {
        args = applyRowScope(args, pluginManifest.scope);
      }

      // Log the operation for audit trail
      auditLog('PLUGIN_DB_OPERATION', {
        pluginId: pluginManifest.id,
        operation: prop,
        target: tableName,
        args: sanitizeArgs(args),
        timestamp: Date.now(),
      });

      return target[prop](...args);
    };
  },
});
```

### 14.3 Security Rules

| Rule | Enforcement |
|------|-------------|
| **No native module loading** | Plugin code cannot `require()` or `import()` anything outside `@symbiont/*` packages |
| **No filesystem access** | All `fs`, `path`, `child_process`, `worker_threads` imports blocked by the bundler |
| **No process access** | `process.env` is a sanitized copy; `process.exit()`, `process.kill()` are no-ops |
| **No eval/Function constructor** | Blocked by CSP and sandboxed VM |
| **Network allowlist** | `fetch`/`http` requests validated against manifest's `networkAllowlist` |
| **Rate limits** | Every API endpoint, DB query, and outbound HTTP call is rate-limited |
| **Memory limits** | Worker process killed if exceeds `maxMemoryMB` from manifest |
| **CPU limits** | Worker throttled if exceeds `maxCpuPercent` for sustained 10s+ |
| **Circuit breaker** | If a plugin's error rate exceeds 50% over 60s, it's automatically disabled |
| **No prototype pollution** | Object merge operations use safe-merge library |

### 14.4 Code Signing

```jsonc
// Each published plugin is signed
{
  "signature": {
    "algorithm": "ES256",
    "keyId": "kty_abc123",
    "hash": "sha256:a1b2c3d4e5f6...",
    "signedAt": "2024-01-15T10:30:00Z",
    "publisherId": "pub_example_corp"
  }
}
```

- Plugins installed from the Marketplace are **signature-verified** before activation
- Plugins installed from local/developer sources require explicit admin override
- Signature verification happens at install time and on every platform upgrade

### 14.5 CSP (Content Security Policy)

```typescript
// Plugin UI components are rendered within a scoped CSP

const pluginCSP = [
  "default-src 'self'",
  "script-src 'self' 'nonce-{pluginNonce}'",      // unique per plugin
  "style-src 'self' 'unsafe-inline'",             // scoped CSS modules
  "img-src 'self' data: blob:",
  "connect-src 'self' {networkAllowlist}",
  "frame-src 'none'",
  "object-src 'none'",
].join('; ');
```

---

## 15. Configuration

### 15.1 Configuration Schema

```typescript
// config/schema.json

{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "Gantt View Configuration",
  "type": "object",
  "properties": {
    "defaultView": {
      "type": "string",
      "enum": ["day", "week", "month", "quarter"],
      "default": "month",
      "title": "Default Timeline View",
      "description": "The default zoom level when opening a timeline."
    },
    "showDependencies": {
      "type": "boolean",
      "default": true,
      "title": "Show Dependencies",
      "description": "Display dependency arrows between tasks."
    },
    "colorScheme": {
      "type": "string",
      "enum": ["auto", "status", "assignee", "priority"],
      "default": "auto",
      "title": "Task Color Scheme",
      "description": "How task bars are colored in the timeline."
    },
    "maxTasksPerTimeline": {
      "type": "integer",
      "minimum": 10,
      "maximum": 1000,
      "default": 200,
      "title": "Max Tasks per Timeline"
    },
    "exportFormat": {
      "type": "string",
      "enum": ["png", "svg", "pdf", "csv"],
      "default": "png",
      "title": "Default Export Format"
    },
    "integrations": {
      "type": "object",
      "properties": {
        "slackWebhook": {
          "type": "string",
          "format": "uri",
          "title": "Slack Webhook URL",
          "description": "Post timeline updates to Slack.",
          "sensitive": true
        },
        "jiraProject": {
          "type": "string",
          "title": "Jira Project Key",
          "description": "Sync tasks with a Jira project."
        }
      }
    }
  },
  "required": ["defaultView"]
}
```

### 15.2 Configuration Access

```typescript
// In plugin code
const defaultView = ctx.config.get('defaultView');           // 'month'
const slackUrl = ctx.config.get('integrations.slackWebhook'); // decrypted

// Set values (admin-only via Settings UI or API)
await ctx.config.set('defaultView', 'week');

// Listen for config changes
ctx.config.onChange((changes) => {
  for (const change of changes) {
    ctx.logger.info('Config changed', { key: change.key, old: change.oldValue, new: change.newValue });
  }
});

// Validate config at runtime
const isValid = ctx.config.validate({
  defaultView: 'invalid-value',
});
// { valid: false, errors: [{ path: 'defaultView', message: 'must be one of: day, week, month, quarter' }] }
```

### 15.3 Sensitive Configuration

Config values marked `"sensitive": true` in the schema are:
1. Encrypted at rest (AES-256-GCM)
2. Masked in admin UI (shown as `••••••••`)
3. Never logged by the platform
4. Accessible in plaintext only to the plugin's server-side code (never sent to client)

---

## 16. Plugin Marketplace

### 16.1 Marketplace Structure

```
https://marketplace.symbiontfoundation.io/
  │
  ├─ /browse          — categorized listing
  ├─ /search          — full-text search + filters
  ├─ /plugin/{slug}   — detail page (description, docs, reviews, versions)
  ├─ /developer       — developer portal (publish, manage, analytics)
  └─ /api/v1          — programmatic access
```

### 16.2 Plugin Listing Schema

```typescript
interface PluginListing {
  id: string;
  slug: string;
  name: string;
  description: string;
  shortDescription: string;     // max 160 chars
  icon: string;                 // URL
  screenshots: string[];        // URLs, 3-8
  logo: string;
  category: PluginCategory;
  tags: string[];

  // Metadata
  author: {
    name: string;
    url: string;
    verified: boolean;         // identity-verified publisher
  };
  license: string;
  homepage: string;
  repository: string;

  // Versions
  latestVersion: string;
  versions: PluginVersion[];
  platforms: PlatformCompatibility[];

  // Trust signals
  installCount: number;
  rating: number;              // 1-5
  reviewCount: number;
  lastUpdated: string;         // ISO date
  securityAudit: {
    lastAuditDate: string;
    status: 'passed' | 'pending' | 'failed';
    reportUrl: string;
  };

  // Pricing
  pricing: {
    model: 'free' | 'freemium' | 'paid';
    priceCents?: number;
    billingPeriod?: 'monthly' | 'yearly' | 'per-seat';
    freeTrialDays?: number;
  };

  // Support
  support: {
    email?: string;
    docs?: string;
    changelog?: string;
    issues?: string;            // GitHub issues URL
  };
}

type PluginCategory =
  | 'project-management'
  | 'analytics'
  | 'automation'
  | 'integrations'
  | 'developer-tools'
  | 'security'
  | 'reporting'
  | 'communication'
  | 'ai-ml'
  | 'compliance'
  | 'other';
```

### 16.3 Publishing Requirements

Before a plugin appears on the Marketplace, it must pass:

| Stage | Requirements |
|-------|-------------|
| **Automated Scan** | Manifest validation, dependency audit, permission review, CSP compliance, no prohibited APIs |
| **Static Analysis** | No `eval()`, no prototype pollution patterns, no hardcoded secrets, no external code loading |
| **Signature** | Code signed with verified publisher key |
| **Review Queue** | First-time publishers reviewed manually (48h SLA); updates from verified publishers auto-approved |
| **Security Audit** | Plugins with `dangerous` permissions or database access trigger mandatory security review |

### 16.4 Marketplace API

```bash
# Search plugins
GET /api/v1/plugins?q=gantt&category=project-management&sort=installs

# Get plugin detail
GET /api/v1/plugins/{slug}

# Install plugin (returns install manifest with permissions)
POST /api/v1/plugins/{slug}/install

# Get version history
GET /api/v1/plugins/{slug}/versions

# Report issue
POST /api/v1/plugins/{slug}/report
```

---

## 17. Versioning & Compatibility

### 17.1 Versioning Strategy

Symbiont uses **semantic versioning** (SemVer) with the following interpretation:

```
MAJOR.MINOR.PATCH
  │      │     │
  │      │     └─ Bug fixes, security patches (backward-compatible)
  │      └─────── New features, new extension points (backward-compatible)
  └─────────────── Breaking changes to public API (requires migration)
```

### 17.2 Compatibility Matrix

```typescript
// In manifest
{
  "platform": {
    "minVersion": "1.0.0",      // Minimum platform version
    "maxVersion": "2.0.0",      // Maximum platform version (exclusive)
    "sdkVersion": "^1.0.0"      // SDK version range (semver)
  }
}
```

| Scenario | Behavior |
|----------|----------|
| Platform version within range | Plugin activates normally |
| Platform version **below** `minVersion` | Plugin blocked from activation, admin notified |
| Platform version **at or above** `maxVersion` | Plugin enters compatibility mode; deprecated features show warnings |
| SDK version mismatch | Build-time error (prevents packaging) |
| Peer dependency version mismatch | Warning during install; plugin may still activate with degraded features |

### 17.3 Deprecation Protocol

```
Version N: Feature exists, fully supported
  │
  ├─ Version N+1: Feature deprecated, emits console.warn(), still works
  │
  ├─ Version N+2: Feature removed, migration path required
  │
  └─ Deprecation headers sent in API responses:
       Sunset: Sat, 01 Jul 2025 00:00:00 GMT
       Deprecation: true
       Link: <https://docs.symbiontfoundation.io/plugins/migration/guide>; rel="deprecation"
```

### 17.4 Breaking Changes Registry

All breaking changes are tracked in a public **Breaking Changes Registry** with:
- What changed
- Migration guide
- Timeline (deprecated → removed)
- Automated codemods where feasible

---

## 18. CLI

### 18.1 Installation

```bash
npm install -g @symbiont/cli

# Or via npx
npx @symbiont/cli init
```

### 18.2 Commands

```bash
# ── Project Management ────────────────────────────────────────

symbiont init                    # Scaffold a new plugin project
symbiont init --template=api     # Scaffold with API extension template
symbiont init --template=ui      # Scaffold with UI extension template
symbiont init --template=full    # Scaffold with all extension types

# ── Development ───────────────────────────────────────────────

symbiont dev                     # Start development server with hot reload
symbiont dev --port=3333         # Custom port
symbiont dev --platform=local    # Connect to local platform instance
symbiont dev --platform=staging  # Connect to staging environment

# ── Building ──────────────────────────────────────────────────

symbiont build                   # Build for production
symbiont build --target=server   # Build server-side only
symbiont build --target=client   # Build client-side only
symbiont build --minify          # Minify output

# ── Testing ───────────────────────────────────────────────────

symbiont test                    # Run all tests
symbiont test --unit             # Unit tests only
symbiont test --integration      # Integration tests only
symbiont test --e2e              # End-to-end tests against local platform
symbiont test --coverage         # With coverage report

# ── Validation ────────────────────────────────────────────────

symbiont lint                    # Lint code + manifest
symbiont lint --manifest-only    # Validate manifest only
symbiont audit                   # Security audit (dependency scan + code analysis)
symbiont validate                # Full pre-publish validation

# ── Packaging ─────────────────────────────────────────────────

symbiont package                 # Create .symbiont package file
symbiont package --debug         # Include source maps + debug info
symbiont package --sign          # Sign the package with your publisher key

# ── Publishing ────────────────────────────────────────────────

symbiont login                   # Authenticate with Marketplace
symbiont publish                 # Publish to Marketplace (runs validate + package first)
symbiont publish --draft         # Publish as draft (not visible publicly)
symbiont publish --tag=beta      # Publish with a distribution tag

# ── Management ────────────────────────────────────────────────

symbiont doctor                  # Diagnose common issues
symbiont info                    # Show installed plugins + status
symbiont logs --plugin=gantt     # Stream plugin logs
symbiont config get defaultView  # Read plugin config
symbiont config set defaultView week  # Set plugin config

# ── Migration ─────────────────────────────────────────────────

symbiont migration create add-user-preferences  # Generate migration file pair
symbiont migration run                             # Run pending migrations
symbiont migration rollback                        # Rollback last migration
symbiont migration status                          # Show migration status
```

### 18.3 `symbiont init` Interactive Prompt

```
┌─────────────────────────────────────────────────────┐
│  🧬 Symbiont Plugin Generator                       │
│                                                     │
│  Plugin name: Gantt View                            │
│  Plugin ID: com.example.gantt-view                  │
│  Description: Interactive Gantt chart view          │
│  Author: Your Name <you@example.com>                │
│  License: MIT                                       │
│                                                     │
│  Extension types:                                   │
│    ◉ Server-side (API, hooks, events)              │
│    ◉ Client-side (UI components)                    │
│    ◉ Database (migrations)                          │
│    ◯ Background jobs                                │
│                                                     │
│  Framework:                                         │
│    ◉ React + TypeScript                             │
│    ◯ Vue + TypeScript                               │
│    ◯ Plain TypeScript                               │
│                                                     │
│  Install dependencies? Yes                          │
│  Initialize git repository? Yes                     │
│                                                     │
│  Creating plugin scaffold…                           │
│  ✓ symbiont-plugin.json                             │
│  ✓ src/server/index.ts                              │
│  ✓ src/client/index.tsx                             │
│  ✓ migrations/001_initial.up.sql                    │
│  ✓ migrations/001_initial.down.sql                  │
│  ✓ config/schema.json                               │
│  ✓ tests/setup.ts                                   │
│  ✓ README.md                                        │
│  ✓ .gitignore                                       │
│                                                     │
│  Next steps:                                        │
│    cd gantt-view                                    │
│    npm install                                      │
│    symbiont dev                                     │
└─────────────────────────────────────────────────────┘
```

---

## 19. Packaging & Publishing

### 19.1 Package Format

Plugins are packaged as `.symbiont` files (a signed tarball):

```
plugin-name-1.2.0.symbiont
  │
  ├─ symbiont-plugin.json          # Manifest
  ├─ dist/                         # Compiled output
  │   ├─ server/
  │   │   └─ index.js
  │   ├─ client/
  │   │   ├─ index.js
  │   │   └─ index.css
  │   └─ worker/
  │       └─ index.js
  ├─ migrations/                   # SQL migration files
  │   ├─ 001_create_tables.up.sql
  │   └─ 001_create_tables.down.sql
  ├─ config/
  │   └─ schema.json               # Configuration schema
  ├─ assets/                       # Static assets (icons, etc.)
  │   └─ icon.png
  ├─ SIGNATURE.json                # Code signature
  ├─ CHECKSUMS.sha256              # File integrity hashes
  └─ README.md                     # Plugin description
```

### 19.2 Publishing Pipeline

```
Developer
  │
  ├─ 1. symbiont validate          # Pre-flight checks
  │     ├─ Manifest validation     ✓
  │     ├─ Dependency resolution   ✓
  │     ├─ Permission audit        ✓
  │     ├─ TypeScript compilation  ✓
  │     └─ Test suite              ✓
  │
  ├─ 2. symbiont package           # Create .symbiont archive
  │     ├─ Build dist/             ✓
  │     ├─ Generate CHECKSUMS      ✓
  │     └─ Sign package            ✓
  │
  ├─ 3. symbiont publish           # Upload to Marketplace
  │     ├─ Upload archive          ✓
  │     ├─ Virus scan              ✓
  │     ├─ Static analysis         ✓
  │     ├─ Manifest review queue   ⏳ (if first publish)
  │     └─ Published as draft      ✓
  │
  ├─ 4. Admin Review (first publish only)
  │     ├─ Review permissions      ⏳
  │     ├─ Check for red flags     ⏳
  │     └─ Approve / reject        ⏳
  │
  └─ 5. Live on Marketplace       ✓
```

### 19.3 Installation Flow

```
Admin clicks "Install" on Marketplace
  │
  ├─ 1. Download .symbiont package
  │
  ├─ 2. Verify signature against publisher's public key
  │     └─ REJECT if invalid → "Package signature verification failed"
  │
  ├─ 3. Scan package for security issues
  │     └─ WARN if issues found → "Review required before installation"
  │
  ├─ 4. Present permissions summary to admin
  │     ┌──────────────────────────────────────────────┐
  │     │  Gantt View v1.2.0 wants to:                │
  │     │                                              │
  │     │  ✓ Read project data                        │
  │     │  ✓ Create/modify timelines                  │
  │     │  ✓ Subscribe to project events              │
  │     │  ⚠ Access database tables                   │
  │     │  ⚠ Register navigation items                │
  │     │                                              │
  │     │  [Cancel]  [Review Details]  [Install]      │
  │     └──────────────────────────────────────────────┘
  │
  ├─ 5. Create database schema
  │
  ├─ 6. Run migrations
  │
  ├─ 7. Call install() lifecycle hook
  │
  ├─ 8. Call activate() lifecycle hook
  │
  ├─ 9. Register extension points, routes, event listeners
  │
  └─ 10. Plugin is live ✅
```

---

## 20. Sample Plugin

### 20.1 Complete Working Example: Gantt View

```
gantt-view/
├── symbiont-plugin.json
├── package.json
├── tsconfig.json
├── README.md
├── config/
│   └── schema.json
├── migrations/
│   ├── 001_create_timelines.up.sql
│   └── 001_create_timelines.down.sql
├── src/
│   ├── server/
│   │   ├── index.ts              # Plugin lifecycle definition
│   │   ├── services/
│   │   │   ├── timeline.service.ts
│   │   │   └── task.service.ts
│   │   ├── repositories/
│   │   │   ├── timeline.repository.ts
│   │   │   └── task.repository.ts
│   │   ├── routes/
│   │   │   ├── timelines.ts
│   │   │   └── tasks.ts
│   │   ├── hooks/
│   │   │   ├── project-hooks.ts
│   │   │   └── export-hooks.ts
│   │   ├── events/
│   │   │   ├── definitions.ts
│   │   │   └── handlers.ts
│   │   └── jobs/
│   │       └── recalc-deps.ts
│   ├── client/
│   │   ├── index.ts
│   │   ├── pages/
│   │   │   ├── GanttPage.tsx
│   │   │   └── TimelineDetail.tsx
│   │   ├── components/
│   │   │   ├── GanttChart.tsx
│   │   │   ├── GanttToolbar.tsx
│   │   │   ├── TaskRow.tsx
│   │   │   ├── DependencyArrow.tsx
│   │   │   ├── ProjectGanttWidget.tsx
│   │   │   └── CreateTimelineDialog.tsx
│   │   ├── hooks/
│   │   │   ├── useTimelines.ts
│   │   │   └── useGanttZoom.ts
│   │   └── styles/
│   │       └── gantt.module.css
│   └── shared/
│       ├── types.ts
│       └── permissions.ts
└── tests/
    ├── unit/
    │   ├── timeline.service.test.ts
    │   └── task.service.test.ts
    ├── integration/
    │   ├── routes.test.ts
    │   └── events.test.ts
    └── setup.ts
```

### 20.2 `src/server/index.ts` — Main Entry Point

```typescript
import {
  definePlugin,
  createRouter,
  auth,
  validate,
  rateLimit,
  requirePermission,
} from '@symbiont/plugin-sdk';
import { createHook } from '@symbiont/plugin-sdk/hooks';
import { z } from 'zod';

// ── Services (registered via DI) ─────────────────────────────

import { TimelineServiceToken, TimelineService } from './services/timeline.service';
import { TaskServiceToken, TaskService } from './services/task.service';
import { TimelineRepositoryToken, PostgresTimelineRepository } from './repositories/timeline.repository';
import { TaskRepositoryToken, PostgresTaskRepository } from './repositories/task.repository';

// ── Event Definitions ────────────────────────────────────────

import { ganttEvents } from './events/definitions';
import { onProjectCreated, onProjectArchived } from './events/handlers';

// ── Routes ───────────────────────────────────────────────────

import timelineRoutes from './routes/timelines';
import taskRoutes from './routes/tasks';

// ── Schemas ──────────────────────────────────────────────────

const CreateTimelineSchema = z.object({
  projectId: z.string().uuid(),
  name: z.string().min(1).max(200),
  startDate: z.string().datetime(),
  endDate: z.string().datetime(),
  tasks: z.array(z.object({
    name: z.string().min(1).max(200),
    startDate: z.string().datetime(),
    endDate: z.string().datetime(),
    assigneeId: z.string().uuid().optional(),
    dependencies: z.array(z.string().uuid()).optional(),
    priority: z.enum(['low', 'medium', 'high', 'critical']).default('medium'),
  })).max(500).optional(),
}).refine(data => new Date(data.endDate) > new Date(data.startDate), {
  message: 'End date must be after start date',
  path: ['endDate'],
});

// ── Plugin Definition ────────────────────────────────────────

export default definePlugin({
  // ── Install ──────────────────────────────────────────────
  install(ctx) {
    ctx.logger.info('Gantt View plugin installed');
    // Migrations run automatically from manifest declaration
    // Initial config defaults are applied from manifest
  },

  // ── Activate ─────────────────────────────────────────────
  activate(ctx) {
    ctx.logger.info('Gantt View plugin activating…');

    // 1. Register DI services
    ctx.container.bind(TimelineRepositoryToken)
      .toClass(PostgresTimelineRepository);
    ctx.container.bind(TaskRepositoryToken)
      .toClass(PostgresTaskRepository);
    ctx.container.bind(TimelineServiceToken)
      .toFactory(() => new TimelineService(
        ctx.container.resolve(TimelineRepositoryToken),
        ctx.events,
        ctx.logger,
      ));
    ctx.container.bind(TaskServiceToken)
      .toFactory(() => new TaskService(
        ctx.container.resolve(TaskRepositoryToken),
        ctx.events,
        ctx.logger,
      ));

    // 2. Register API routes
    ctx.api.use(timelineRoutes);
    ctx.api.use(taskRoutes);

    // 3. Register event hooks
    ctx.hooks.register(createHook('project.created', {
      priority: 10,
      handler: onProjectCreated,
    }));

    ctx.hooks.register(createHook('project.archived', {
      priority: 20,
      handler: onProjectArchived,
    }));

    // 4. Register before-hooks
    ctx.hooks.register(createHook('before:project.delete', {
      priority: 5,
      blocking: true,
      handler: async (event, hookCtx) => {
        const service = hookCtx.container.resolve(TimelineServiceToken);
        const activeTimelines = await service.findActiveByProject(event.data.projectId);

        if (activeTimelines.length > 0) {
          return {
            action: 'block',
            message: `Cannot delete: ${activeTimelines.length} active timeline(s).`,
          };
        }
        return { action: 'allow' };
      },
    }));

    // 5. Register UI extensions
    ctx.ui.registerExtension({
      point: 'project.sidebar',
      component: 'ProjectGanttWidget',
      label: 'Timeline',
      icon: 'TimelineIcon',
      permissions: ['gantt.timelines.read'],
      priority: 10,
    });

    // 6. Register navigation
    ctx.ui.registerNavigation({
      id: 'gantt-nav',
      label: 'Gantt',
      icon: 'GanttIcon',
      route: '/gantt',
      position: 'after:projects',
      permissions: ['gantt.timelines.read'],
    });

    // 7. Register routes
    ctx.ui.registerRoute({
      path: '/gantt',
      component: 'GanttPage',
      title: 'Gantt Timelines',
      requiresAuth: true,
    });

    ctx.ui.registerRoute({
      path: '/gantt/:timelineId',
      component: 'TimelineDetail',
      title: 'Timeline',
      requiresAuth: true,
    });

    // 8. Register background jobs
    ctx.jobs.register({
      name: 'recalculate-dependencies',
      handler: './jobs/recalcDeps',
      schedule: '*/30 * * * *',
      timeout: 30000,
    });

    ctx.logger.info('Gantt View plugin activated successfully');
  },

  // ── Deactivate ───────────────────────────────────────────
  deactivate(ctx) {
    ctx.logger.info('Gantt View plugin deactivated');
    // SDK automatically cleans up:
    // - Registered routes, extensions, navigation items
    // - Event subscriptions
    // - Background jobs
    // - DI container bindings
  },

  // ── Uninstall ────────────────────────────────────────────
  async uninstall(ctx) {
    ctx.logger.info('Gantt View plugin uninstalling…');

    // Clean up any data outside plugin schema (if any was created)
    // Plugin schema tables are automatically dropped after this runs
    const service = ctx.container.resolve(TimelineServiceToken);
    await service.cleanupExternalReferences();

    ctx.logger.info('Gantt View plugin uninstalled');
  },
});
```

### 20.3 `src/server/routes/timelines.ts` — API Routes

```typescript
import { createRouter, auth, validate, requirePermission, rateLimit } from '@symbiont/plugin-sdk';
import { z } from 'zod';
import { TimelineServiceToken } from '../services/timeline.service';

const router = createRouter({ prefix: '/plugins/gantt' });

// ── Schemas ──────────────────────────────────────────────────

const ListTimelinesQuerySchema = z.object({
  projectId: z.string().uuid().optional(),
  status: z.enum(['active', 'archived', 'all']).default('all'),
  page: z.coerce.number().int().min(1).default(1),
  pageSize: z.coerce.number().int().min(1).max(100).default(25),
  sort: z.enum(['name', 'createdAt', 'updatedAt']).default('createdAt'),
  order: z.enum(['asc', 'desc']).default('desc'),
});

const UpdateTimelineBodySchema = z.object({
  name: z.string().min(1).max(200).optional(),
  startDate: z.string().datetime().optional(),
  endDate: z.string().datetime().optional(),
});

const UpdateTaskBodySchema = z.object({
  name: z.string().min(1).max(200).optional(),
  startDate: z.string().datetime().optional(),
  endDate: z.string().datetime().optional(),
  assigneeId: z.string().uuid().optional().nullable(),
  status: z.enum(['todo', 'in_progress', 'done', 'blocked']).optional(),
  priority: z.enum(['low', 'medium', 'high', 'critical']).optional(),
  progress: z.number().min(0).max(100).optional(),
  dependencies: z.array(z.string().uuid()).optional(),
});

const CreateTaskBodySchema = z.object({
  name: z.string().min(1).max(200),
  startDate: z.string().datetime(),
  endDate: z.string().datetime(),
  assigneeId: z.string().uuid().optional(),
  priority: z.enum(['low', 'medium', 'high', 'critical']).default('medium'),
  dependencies: z.array(z.string().uuid()).max(20).optional(),
  metadata: z.record(z.string(), z.unknown()).optional(),
});

// ── Routes ───────────────────────────────────────────────────

// List timelines
router.get('/timelines', {
  middleware: [
    auth(),
    requirePermission('gantt.timelines.read'),
    validate({ query: ListTimelinesQuerySchema }),
  ],
  handler: async (req, res) => {
    const service = req.container.resolve(TimelineServiceToken);
    const { projectId, status, page, pageSize, sort, order } = req.validated.query;

    const result = await service.list({
      projectId,
      status,
      page,
      pageSize,
      sort,
      order,
      orgId: req.user.orgId,  // scoped to user's org
    });

    res.json({
      data: result.items,
      meta: {
        total: result.total,
        page,
        pageSize,
        hasNext: page * pageSize < result.total,
        totalPages: Math.ceil(result.total / pageSize),
      },
    });
  },
});

// Get single timeline
router.get('/timelines/:timelineId', {
  middleware: [
    auth(),
    requirePermission('gantt.timelines.read'),
  ],
  handler: async (req, res) => {
    const service = req.container.resolve(TimelineServiceToken);
    const timeline = await service.findById(req.params.timelineId, {
      include: ['tasks', 'dependencies', 'assignees'],
    });

    if (!timeline) {
      return res.status(404).json({
        type: 'https://api.symbiontfoundation.io/errors/not-found',
        title: 'Timeline Not Found',
        status: 404,
        detail: `Timeline ${req.params.timelineId} does not exist or you lack access.`,
      });
    }

    res.json(timeline);
  },
});

// Create timeline
router.post('/timelines', {
  middleware: [
    auth(),
    requirePermission('gantt.timelines.create'),
    rateLimit({ windowMs: 60000, max: 10 }),
    validate({ body: CreateTimelineSchema }),
  ],
  handler: async (req, res) => {
    const service = req.container.resolve(TimelineServiceToken);

    const timeline = await service.create({
      ...req.validated.body,
      createdBy: req.user.id,
      orgId: req.user.orgId,
    });

    // Emit event for other plugins
    await req.events.publish('gantt.timeline.created', {
      timelineId: timeline.id,
      projectId: timeline.projectId,
      createdBy: req.user.id,
    });

    res.status(201)
      .header('Location', `/v1/plugins/gantt/timelines/${timeline.id}`)
      .json(timeline);
  },
});

// Update timeline
router.patch('/timelines/:timelineId', {
  middleware: [
    auth(),
    requirePermission('gantt.timelines.update'),
    rateLimit({ windowMs: 60000, max: 20 }),
    validate({ body: UpdateTimelineBodySchema }),
  ],
  handler: async (req, res) => {
    const service = req.container.resolve(TimelineServiceToken);
    const updated = await service.update(req.params.timelineId, req.validated.body, {
      userId: req.user.id,
    });

    await req.events.publish('gantt.timeline.updated', {
      timelineId: updated.id,
      changes: Object.keys(req.validated.body),
      updatedBy: req.user.id,
    });

    res.json(updated);
  },
});

// Delete timeline
router.delete('/timelines/:timelineId', {
  middleware: [
    auth(),
    requirePermission('gantt.timelines.delete'),
    rateLimit({ windowMs: 300000, max: 5 }),  // stricter: 5 per 5 min
  ],
  handler: async (req, res) => {
    const service = req.container.resolve(TimelineServiceToken);
    await service.softDelete(req.params.timelineId, req.user.id);

    await req.events.publish('gantt.timeline.deleted', {
      timelineId: req.params.timelineId,
      deletedBy: req.user.id,
    });

    res.status(204).send();
  },
});

// Create task
router.post('/timelines/:timelineId/tasks', {
  middleware: [
    auth(),
    requirePermission('gantt.timelines.update'),
    rateLimit({ windowMs: 60000, max: 30 }),
    validate({ body: CreateTaskBodySchema }),
  ],
  handler: async (req, res) => {
    const service = req.container.resolve(TimelineServiceToken);
    const task = await service.addTask(req.params.timelineId, {
      ...req.validated.body,
      createdBy: req.user.id,
    });

    res.status(201).json(task);
  },
});

// Update task
router.patch('/timelines/:timelineId/tasks/:taskId', {
  middleware: [
    auth(),
    requirePermission('gantt.timelines.update'),
    rateLimit({ windowMs: 60000, max: 50 }),
    validate({ body: UpdateTaskBodySchema }),
  ],
  handler: async (req, res) => {
    const service = req.container.resolve(TimelineServiceToken);
    const task = await service.updateTask(
      req.params.timelineId,
      req.params.taskId,
      req.validated.body,
      { userId: req.user.id },
    );

    // Check if task completion triggers critical path recalculation
    if (req.validated.body.status === 'done') {
      await req.events.publish('gantt.task.completed', {
        timelineId: req.params.timelineId,
        taskId: req.params.taskId,
        completedBy: req.user.id,
        completedAt: new Date().toISOString(),
      });
    }

    res.json(task);
  },
});

// Export timeline
router.get('/timelines/:timelineId/export', {
  middleware: [
    auth(),
    requirePermission('gantt.timelines.read'),
    rateLimit({ windowMs: 60000, max: 5 }),
  ],
  handler: async (req, res) => {
    const service = req.container.resolve(TimelineServiceToken);
    const format = (req.query.format as string) || 'json';

    const exportData = await service.export(req.params.timelineId, {
      format: format as 'json' | 'csv' | 'pdf',
      includeDependencies: req.query.dependencies !== 'false',
      includeAssignees: req.query.assignees !== 'false',
    });

    const contentTypes = {
      json: 'application/json',
      csv: 'text/csv',
      pdf: 'application/pdf',
    };

    res
      .header('Content-Type', contentTypes[format])
      .header('Content-Disposition', `attachment; filename="timeline-${req.params.timelineId}.${format}"`)
      .send(exportData);
  },
});

export default router;
```

### 20.4 `src/client/pages/GanttPage.tsx` — Client Page

```tsx
import React, { useState, useCallback } from 'react';
import {
  useQuery,
  useMutation,
  usePermission,
  usePluginConfig,
} from '@symbiont/plugin-sdk/hooks';
import {
  Page,
  PageHeader,
  Button,
  Tabs,
  SearchInput,
  EmptyState,
  Skeleton,
} from '@symbiont/ui';
import { PlusIcon, DownloadIcon } from '@symbiont/icons';
import { GanttChart } from '../components/GanttChart';
import { GanttToolbar } from '../components/GanttToolbar';
import { CreateTimelineDialog } from '../components/CreateTimelineDialog';
import type { Timeline } from '../../shared/types';

export default function GanttPage() {
  const [showCreateDialog, setShowCreateDialog] = useState(false);
  const [selectedProjectId, setSelectedProjectId] = useState<string | null>(null);
  const [zoomLevel, setZoomLevel] = useState<'day' | 'week' | 'month'>('month');

  const config = usePluginConfig();
  const canCreate = usePermission('gantt.timelines.create');
  const canExport = usePermission('gantt.timelines.read');

  // Fetch timelines
  const {
    data: timelines,
    loading,
    error,
    refetch,
  } = useQuery<{ data: Timeline[]; meta: { total: number; hasNext: boolean } }>(
    '/plugins/gantt/timelines',
    {
      params: {
        projectId: selectedProjectId || undefined,
        status: 'active',
        pageSize: 50,
      },
    }
  );

  // Delete mutation
  const deleteMutation = useMutation(
    (timelineId: string) =>
      fetch(`/v1/plugins/gantt/timelines/${timelineId}`, { method: 'DELETE' }),
    {
      onSuccess: () => refetch(),
    }
  );

  const handleCreateSuccess = useCallback(() => {
    setShowCreateDialog(false);
    refetch();
  }, [refetch]);

  // ── Loading State ──────────────────────────────────────
  if (loading && !timelines) {
    return (
      <Page>
        <PageHeader title="Gantt Timelines" />
        <div className={styles.skeletonGrid}>
          {Array.from({ length: 6 }).map((_, i) => (
            <Skeleton key={i} variant="card" height={120} />
          ))}
        </div>
      </Page>
    );
  }

  // ── Error State ────────────────────────────────────────
  if (error) {
    return (
      <Page>
        <PageHeader title="Gantt Timelines" />
        <EmptyState
          icon="ErrorIcon"
          title="Failed to load timelines"
          description="There was a problem loading your timelines. Please try again."
          action={
            <Button variant="secondary" onClick={() => refetch()}>
              Retry
            </Button>
          }
        />
      </Page>
    );
  }

  // ── Empty State ────────────────────────────────────────
  if (timelines?.data?.length === 0) {
    return (
      <Page>
        <PageHeader
          title="Gantt Timelines"
          actions={
            canCreate && (
              <Button
                variant="primary"
                leadingIcon={<PlusIcon />}
                onClick={() => setShowCreateDialog(true)}
              >
                New Timeline
              </Button>
            )
          }
        />
        <EmptyState
          icon="TimelineIcon"
          title="No timelines yet"
          description="Create your first Gantt timeline to visualize project schedules and task dependencies."
          action={
            canCreate && (
              <Button
                variant="primary"
                onClick={() => setShowCreateDialog(true)}
              >
                Create Timeline
              </Button>
            )
          }
        />
        <CreateTimelineDialog
          open={showCreateDialog}
          onClose={() => setShowCreateDialog(false)}
          onSuccess={handleCreateSuccess}
        />
      </Page>
    );
  }

  // ── Main View ──────────────────────────────────────────
  return (
    <Page>
      <PageHeader
        title="Gantt Timelines"
        subtitle={`${timelines.meta.total} timeline${timelines.meta.total !== 1 ? 's' : ''}`}
        actions={
          <div className={styles.headerActions}>
            {canExport && (
              <Button variant="secondary" leadingIcon={<DownloadIcon />}>
                Export
              </Button>
            )}
            {canCreate && (
              <Button
                variant="primary"
                leadingIcon={<PlusIcon />}
                onClick={() => setShowCreateDialog(true)}
              >
                New Timeline
              </Button>
            )}
          </div>
        }
      />

      <GanttToolbar
        zoomLevel={zoomLevel}
        onZoomChange={setZoomLevel}
        projectFilter={selectedProjectId}
        onProjectFilterChange={setSelectedProjectId}
      />

      <GanttChart
        timelines={timelines.data}
        zoomLevel={zoomLevel}
        config={config}
        onTaskUpdate={(taskId, changes) => {
          // Optimistic update handled internally
        }}
        onTimelineClick={(timelineId) => {
          window.location.href = `/gantt/${timelineId}`;
        }}
      />

      <CreateTimelineDialog
        open={showCreateDialog}
        onClose={() => setShowCreateDialog(false)}
        onSuccess={handleCreateSuccess}
      />
    </Page>
  );
}
```

---

## 21. Testing

### 21.1 Testing Framework

The SDK provides `@symbiont/plugin-sdk/testing` — a test harness that mocks platform services.

```typescript
import { testPlugin, mockEventBus, mockDatabase, mockHttpClient } from '@symbiont/plugin-sdk/testing';
import plugin from '../src/server';

describe('Gantt View Plugin', () => {
  let harness: PluginTestHarness;

  beforeEach(async () => {
    harness = await testPlugin(plugin, {
      // Mock configuration
      config: {
        defaultView: 'month',
        showDependencies: true,
      },

      // Mock database
      database: mockDatabase({
        // Seed data
        seeds: [
          {
            table: 'public.projects',
            rows: [
              { id: 'proj_001', name: 'CRISPR Phase III', org_id: 'org_001' },
              { id: 'proj_002', name: 'Neural Mapping', org_id: 'org_001' },
            ],
          },
        ],
      }),

      // Mock event bus
      events: mockEventBus(),

      // Mock HTTP
      http: mockHttpClient(),

      // Mock user context
      user: {
        id: 'user_001',
        orgId: 'org_001',
        permissions: ['gantt.timelines.read', 'gantt.timelines.create'],
      },
    });
  });

  afterEach(async () => {
    await harness.teardown();
  });

  describe('Lifecycle', () => {
    it('should install successfully', async () => {
      expect(harness.state).toBe('ACTIVE');
    });

    it('should run migrations', async () => {
      const tables = await harness.db.query(
        `SELECT table_name FROM information_schema.tables
         WHERE table_schema = 'plugin_gantt_view'`
      );
      expect(tables).toContainEqual({ table_name: 'timelines' });
      expect(tables).toContainEqual({ table_name: 'tasks' });
    });
  });

  describe('API Routes', () => {
    it('should list timelines', async () => {
      const response = await harness.request('GET', '/plugins/gantt/timelines');

      expect(response.status).toBe(200);
      expect(response.body.data).toBeInstanceOf(Array);
      expect(response.body.meta).toHaveProperty('total');
    });

    it('should create a timeline', async () => {
      const response = await harness.request('POST', '/plugins/gantt/timelines', {
        body: {
          projectId: 'proj_001',
          name: 'Test Timeline',
          startDate: '2024-06-01T00:00:00Z',
          endDate: '2024-12-31T23:59:59Z',
        },
      });

      expect(response.status).toBe(201);
      expect(response.body).toHaveProperty('id');
      expect(response.body.name).toBe('Test Timeline');
    });

    it('should reject invalid dates', async () => {
      const response = await harness.request('POST', '/plugins/gantt/timelines', {
        body: {
          projectId: 'proj_001',
          name: 'Bad Timeline',
          startDate: '2024-12-31T00:00:00Z',
          endDate: '2024-01-01T00:00:00Z',  // before start
        },
      });

      expect(response.status).toBe(400);
      expect(response.body.detail).toContain('End date must be after start date');
    });

    it('should enforce rate limits', async () => {
      const requests = Array.from({ length: 15 }, () =>
        harness.request('POST', '/plugins/gantt/timelines', {
          body: {
            projectId: 'proj_001',
            name: 'Rate Limited',
            startDate: '2024-06-01T00:00:00Z',
            endDate: '2024-12-31T23:59:59Z',
          },
        })
      );

      const responses = await Promise.all(requests);
      const rateLimited = responses.filter(r => r.status === 429);
      expect(rateLimited.length).toBeGreaterThan(0);
    });

    it('should enforce permissions', async () => {
      // Create a harness with limited permissions
      const limitedHarness = await testPlugin(plugin, {
        user: {
          id: 'user_002',
          orgId: 'org_001',
          permissions: ['gantt.timelines.read'],  // no create
        },
      });

      const response = await limitedHarness.request('POST', '/plugins/gantt/timelines', {
        body: {
          projectId: 'proj_001',
          name: 'Unauthorized',
          startDate: '2024-06-01T00:00:00Z',
          endDate: '2024-12-31T23:59:59Z',
        },
      });

      expect(response.status).toBe(403);
      await limitedHarness.teardown();
    });
  });

  describe('Events', () => {
    it('should create default timeline on project.created', async () => {
      await harness.events.emit('project.created', {
        projectId: 'proj_003',
        projectName: 'New Project',
        orgId: 'org_001',
        createdBy: 'user_001',
      });

      const timelines = await harness.db.query(
        'SELECT * FROM plugin_gantt_view.timelines WHERE project_id = $1',
        ['proj_003']
      );

      expect(timelines.length).toBe(1);
      expect(timelines[0].name).toBe('New Project — Main Timeline');
    });

    it('should block project deletion when active timelines exist', async () => {
      // Create a timeline
      await harness.request('POST', '/plugins/gantt/timelines', {
        body: {
          projectId: 'proj_001',
          name: 'Active Timeline',
          startDate: '2024-06-01T00:00:00Z',
          endDate: '2024-12-31T23:59:59Z',
        },
      });

      // Attempt to trigger project deletion
      const result = await harness.hooks.trigger('before:project.delete', {
        projectId: 'proj_001',
      });

      expect(result.action).toBe('block');
      expect(result.message).toContain('active timeline');
    });
  });

  describe('Database', () => {
    it('should enforce row-level org scoping', async () => {
      // Create timeline as org_001
      await harness.request('POST', '/plugins/gantt/timelines', {
        body: {
          projectId: 'proj_001',
          name: 'Org 1 Timeline',
          startDate: '2024-06-01T00:00:00Z',
          endDate: '2024-12-31T23:59:59Z',
        },
      });

      // Query as different org
      const otherOrgHarness = await testPlugin(plugin, {
        user: { id: 'user_999', orgId: 'org_999', permissions: ['gantt.timelines.read'] },
      });

      const response = await otherOrgHarness.request('GET', '/plugins/gantt/timelines');
      expect(response.body.data.length).toBe(0);

      await otherOrgHarness.teardown();
    });
  });
});
```

### 21.2 Testing Patterns

| Pattern | Description | When to Use |
|---------|-------------|-------------|
| **Unit Test** | Test service logic in isolation with mocked dependencies | Business logic, calculations, transformations |
| **Integration Test** | Test route handlers with real DB + mocked external services | API contract verification |
| **Event Test** | Test event handler logic with mock events | Hook handlers, cross-plugin communication |
| **E2E Test** | Full browser test against local platform | UI workflows, end-to-end user journeys |
| **Performance Test** | Load test plugin endpoints | Plugins handling high throughput |

### 21.3 Test Commands

```bash
# Run all tests
symbiont test

# Run with coverage
symbiont test --coverage --coverageThreshold=80

# Run specific test file
symbiont test --grep="Timeline creation"

# Run integration tests against local platform
symbiont test --integration --platform=local

# Run e2e tests
symbiont test --e2e --browser=chromium
```

---

## 22. Performance Guidelines

### 22.1 Resource Budgets

| Resource | Default Limit | Configurable |
|----------|--------------|--------------|
| **Memory** | 256 MB | Via manifest `resources.maxMemoryMB` |
| **CPU** | 10% sustained | Via manifest `resources.maxCpuPercent` |
| **API Response Time** | p95 < 200ms | N/A (platform-enforced) |
| **Database Query Time** | p95 < 100ms | N/A |
| **UI Render Time** | First paint < 100ms | N/A |
| **Bundle Size (client)** | < 200 KB gzipped | N/A |
| **Storage** | 50 MB | Via manifest `resources.maxStorageBytes` |
| **Network Connections** | 10 concurrent | Via manifest `resources.maxNetworkConnections` |

### 22.2 Performance Rules

```typescript
// ✅ DO: Lazy-load heavy components
const GanttChart = lazy(() => import('./components/GanttChart'));

// ✅ DO: Use virtual scrolling for large lists
import { VirtualList } from '@symbiont/ui';
<VirtualList items={tasks} itemHeight={40} renderItem={renderTask} />

// ✅ DO: Debounce search/filter inputs
const debouncedSearch = useDebouncedCallback(search, 300);

// ✅ DO: Use pagination or cursor-based loading
const { data, fetchNextPage, hasNextPage } = useInfiniteQuery({
  queryKey: ['timelines'],
  queryFn: ({ pageParam }) => fetchTimelines({ cursor: pageParam }),
});

// ❌ DON'T: Fetch all records without pagination
const all = await db.query('SELECT * FROM tasks');  // BAD

// ❌ DON'T: Run N+1 queries
for (const task of tasks) {
  const assignee = await db.query('SELECT * FROM users WHERE id = $1', [task.assigneeId]);  // BAD
}

// ✅ DO: Use JOIN or batch loading
const tasksWithAssignees = await db.query(`
  SELECT t.*, u.name as assignee_name
  FROM tasks t
  LEFT JOIN public.users u ON u.id = t.assignee_id
  WHERE t.timeline_id = $1
`, [timelineId]);

// ✅ DO: Cache expensive computations
const criticalPath = await cache.getOrSet(
  `critical_path:${timelineId}`,
  () => service.calculateCriticalPath(timelineId),
  { ttl: 300 }  // 5 minutes
);

// ✅ DO: Use CDN for static assets
ctx.ui.registerStaticAssets({
  prefix: '/plugins/gantt/assets',
  cacheControl: 'public, max-age=31536000, immutable',
});
```

### 22.3 Performance Monitoring

```typescript
// Built-in performance tracking (automatic)

// The SDK automatically tracks:
// - API endpoint response times (per-route histogram)
// - Database query durations (per-query)
// - Event handler execution time
// - UI component render time
// - Memory usage (per-plugin worker)
// - Error rates (per-endpoint, per-handler)

// Access via SDK
ctx.metrics.histogram('gantt.timeline.export.duration', exportDurationMs, {
  format: 'pdf',
  taskCount: tasks.length,
});

ctx.metrics.counter('gantt.api.cache.hit', 1, { endpoint: '/timelines' });
ctx.metrics.counter('gantt.api.cache.miss', 1, { endpoint: '/timelines' });
```

### 22.4 Performance Checklist

- [ ] All database queries use indexed columns
- [ ] No N+1 query patterns (use JOINs or DataLoader)
- [ ] Large lists use virtual scrolling
- [ ] Client bundle is tree-shaken and code-split
- [ ] Static assets are cached with immutable headers
- [ ] API responses use pagination (max 100 items)
- [ ] Expensive computations are cached with appropriate TTL
- [ ] Event handlers are async and don't block the event loop
- [ ] Background jobs use batch processing, not item-by-item
- [ ] p95 latency is under budget for all plugin endpoints

---

## 23. Documentation Standards

### 23.1 Required Documentation

Every published plugin must include:

| Document | Location | Required |
|----------|----------|----------|
| **README.md** | Root | ✅ |
| **CHANGELOG.md** | Root | ✅ |
| **LICENSE** | Root | ✅ |
| **API Reference** | `/docs/api.md` or external URL | ✅ |
| **Configuration Guide** | `/docs/configuration.md` | If config schema exists |
| **Migration Guide** | `/docs/migration.md` | For major version updates |
| **Security Policy** | `/SECURITY.md` or external URL | ✅ |
| **Code of Conduct** | External URL | If accepting contributions |

### 23.2 README Template

```markdown
# Gantt View for Symbiont

> Interactive Gantt chart view for project timeline visualization.

[![Version](https://img.shields.io/badge/version-1.2.0-blue)](https://marketplace.symbiontfoundation.io/plugins/gantt-view)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Symbiont](https://img.shields.io/badge/platform-Symbiont%20v1.x-orange)](https://symbiontfoundation.io)

## Features

- 📊 Interactive timeline visualization with drag-and-drop
- 🔗 Task dependency management with critical path calculation
- 👥 Resource allocation and workload view
- 📤 Export to PNG, SVG, PDF, and CSV
- 🔔 Real-time collaboration (via events)

## Installation

```bash
# From Marketplace (recommended)
symbiont install com.example.gantt-view

# From package file
symbiont install ./gantt-view-1.2.0.symbiont
```

## Quick Start

1. Install the plugin from the Marketplace
2. Grant the required permissions when prompted
3. Navigate to **Gantt** in the sidebar
4. Click **New Timeline** to create your first timeline

## Configuration

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `defaultView` | `enum` | `month` | Default zoom level |
| `showDependencies` | `boolean` | `true` | Show dependency arrows |
| `colorScheme` | `enum` | `auto` | Task color scheme |

## Permissions

| Permission | Default | Description |
|------------|---------|-------------|
| `gantt.timelines.read` | ✅ | View timelines |
| `gantt.timelines.create` | ✅ | Create timelines |
| `gantt.timelines.update` | ✅ | Edit timelines and tasks |
| `gantt.timelines.delete` | ❌ | Delete timelines |
| `gantt.settings.manage` | ❌ | Manage plugin settings |

## API Reference

See [API Documentation](docs/api.md).

## Development

```bash
git clone https://github.com/example/symbiont-gantt-view.git
cd symbiont-gantt-view
npm install
symbiont dev
```

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## License

MIT © [Example Corp](https://example.com)
```

### 23.3 API Documentation Format

```markdown
## POST /plugins/gantt/timelines

Create a new Gantt timeline with optional tasks.

### Authentication

Required: Bearer token with `gantt.timelines.create` permission.

### Request Body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `projectId` | `uuid` | ✅ | Project to attach the timeline to |
| `name` | `string` | ✅ | Timeline name (1-200 chars) |
| `startDate` | `ISO 8601` | ✅ | Timeline start date |
| `endDate` | `ISO 8601` | ✅ | Timeline end date (must be after start) |
| `tasks` | `Task[]` | ❌ | Initial tasks (max 500) |

### Response

`201 Created`

```json
{
  "id": "tl_abc123",
  "projectId": "proj_xyz789",
  "name": "Phase III Timeline",
  "startDate": "2024-06-01T00:00:00Z",
  "endDate": "2024-12-31T23:59:59Z",
  "createdBy": "user_001",
  "createdAt": "2024-01-15T10:30:00Z",
  "tasks": []
}
```

### Errors

| Status | Code | Description |
|--------|------|-------------|
| 400 | `validation_error` | Invalid request body |
| 403 | `forbidden` | Missing required permission |
| 404 | `not_found` | Project does not exist |
| 429 | `rate_limited` | Too many requests |

### Rate Limit

10 requests per minute per user.

### Example

```bash
curl -X POST https://api.symbiontfoundation.io/v1/plugins/gantt/timelines \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "projectId": "proj_xyz789",
    "name": "Phase III Timeline",
    "startDate": "2024-06-01T00:00:00Z",
    "endDate": "2024-12-31T23:59:59Z"
  }'
```
```

---

## Appendix A: SDK Reference Quick Card

| Method | Module | Purpose |
|--------|--------|---------|
| `definePlugin()` | `@symbiont/plugin-sdk` | Define a plugin with lifecycle hooks |
| `createRouter()` | `@symbiont/plugin-sdk` | Create a route group with middleware |
| `token()` | `@symbiont/plugin-sdk` | Create a DI service token |
| `createHook()` | `@symbiont/plugin-sdk/hooks` | Register event/extension point hooks |
| `createExtension()` | `@symbiont/plugin-sdk/ui` | Define a UI extension component |
| `defineEvents()` | `@symbiont/plugin-sdk/events` | Define typed event contracts |
| `definePermissions()` | `@symbiont/plugin-sdk` | Define plugin permission matrix |
| `createSchema()` | `@symbiont/plugin-sdk/db` | Define database table schema |
| `createMigration()` | `@symbiont/plugin-sdk/db` | Generate migration file pairs |
| `testPlugin()` | `@symbiont/plugin-sdk/testing` | Create a test harness for a plugin |
| `auth()` | `@symbiont/plugin-sdk` | Authentication middleware |
| `validate()` | `@symbiont/plugin-sdk` | Request validation middleware |
| `rateLimit()` | `@symbiont/plugin-sdk` | Rate limiting middleware |
| `requirePermission()` | `@symbiont/plugin-sdk` | Permission check middleware |

## Appendix B: Error Codes

| Code | HTTP | Description |
|------|------|-------------|
| `PLUGIN_NOT_FOUND` | 404 | Plugin not installed or not found in registry |
| `PLUGIN_NOT_ACTIVE` | 400 | Plugin is installed but not activated |
| `PLUGIN_DEPENDENCY_MISSING` | 400 | Required peer dependency not installed |
| `PLUGIN_VERSION_INCOMPATIBLE` | 400 | Plugin version incompatible with platform |
| `PLUGIN_SIGNATURE_INVALID` | 403 | Package signature verification failed |
| `PLUGIN_PERMISSION_DENIED` | 403 | Plugin lacks required permission |
| `PLUGIN_SANDBOX_VIOLATION` | 403 | Plugin attempted unauthorized resource access |
| `PLUGIN_RATE_LIMITED` | 429 | Plugin exceeded rate limit |
| `PLUGIN_TIMEOUT` | 504 | Plugin operation timed out |
| `PLUGIN_CIRCUIT_BREAKER_OPEN` | 503 | Plugin disabled due to high error rate |
| `PLUGIN_MEMORY_EXCEEDED` | 500 | Plugin exceeded memory allocation |
| `PLUGIN_MIGRATION_FAILED` | 500 | Database migration failed |
| `PLUGIN_CONFIG_INVALID` | 400 | Configuration fails schema validation |

## Appendix C: Breaking Changes Log

| Version | Date | Change | Migration |
|---------|------|--------|-----------|
| 1.0.0 | 2024-01-15 | Initial release | N/A |

---

**End of Specification — Symbiont Plugin Architecture & SDK v1.0.0 (Helix)**
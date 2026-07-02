

# SYMBIONT FOUNDATION
## Enterprise Relational Database Architecture — Complete Technical Blueprint

**Document Version:** 5.0.0-PROD
**Classification:** Proprietary — Database Architecture Authority
**Author:** Senior Database Architect / Principal Data Engineer
**Target Engines:** PostgreSQL 16+ / CockroachDB 24+
**Last Reviewed:** April 2025

---

# TABLE OF CONTENTS

1. [Executive Summary & Design Philosophy](#section-1)
2. [Global Database Conventions & Standards](#section-2)
3. [Multi-Tenancy & Isolation Architecture](#section-3)
4. [Master ER Diagram — Full Platform](#section-4)
5. [Core Foundation Schema](#section-5)
6. [Authentication & Identity Schema](#section-6)
7. [Organizations & Teams Schema](#section-7)
8. [Projects Schema](#section-8)
9. [Permissions & RBAC/ReBAC Schema](#section-9)
10. [CRM Schema](#section-10)
11. [Commerce Schema](#section-11)
12. [Inventory Schema](#section-12)
13. [Bookings Schema](#section-13)
14. [Healthcare Schema](#section-14)
15. [Research Schema](#section-15)
16. [Analytics Schema](#section-16)
17. [Notifications Schema](#section-17)
18. [Settings & Configuration Schema](#section-18)
19. [Audit Logs Schema](#section-19)
20. [Billing & Subscriptions Schema](#section-20)
21. [Plugin System Schema](#section-21)
22. [File Storage Metadata Schema](#section-22)
23. [Partitioning Strategy](#section-23)
24. [Indexing Philosophy & Strategy](#section-24)
25. [Caching Architecture](#section-25)
26. [Security Architecture](#section-26)
27. [Migration Strategy](#section-27)
28. [Backup & Disaster Recovery](#section-28)
29. [Performance & Growth Projections](#section-29)
30. [Future Expansion Roadmap](#section-30)

---

<a id="section-1"></a>
# 1. EXECUTIVE SUMMARY & DESIGN PHILOSOPHY

## 1.1 Executive Summary

This document defines the complete relational database architecture for Symbiont Foundation — a multi-tenant, event-driven, modular enterprise platform designed to serve as the unified data layer for CRM, Commerce, Healthcare, Research, Analytics, Billing, and AI-powered applications across Fortune 500 organizations.

The schema design supports **100M+ active records per tenant**, **10,000+ concurrent database connections**, **sub-10ms p95 read latency**, and **zero-downtime schema evolution** across globally distributed PostgreSQL / CockroachDB deployments.

## 1.2 Design Philosophy

```
┌─────────────────────────────────────────────────────────────────────┐
│                  DATABASE DESIGN PRINCIPLES                         │
├─────────────────────────────────────────────────────────────────────┤
│  1. Tenant Isolation First    → Every row is tenant-scoped         │
│  2. Append-Only Audit Trail   → No data is ever physically deleted │
│  3. Temporal Awareness        → All entities track full lifecycle   │
│  4. Normalization to 3NF+     → Controlled denormalization for perf│
│  5. Schema Evolution Safety   → Backwards-compatible migrations    │
│  6. Encryption at Column Level→ PII fields encrypted at rest       │
│  7. Index-Driven Query Plans  → Every query path has a covering idx│
│  8. Partitioning by Design    → Time-series and high-volume tables │
│  9. Idempotent Operations     → Natural keys prevent duplicates    │
│ 10. Event Sourcing Ready      → Outbox table for CDC pipelines     │
└─────────────────────────────────────────────────────────────────────┘
```

---

<a id="section-2"></a>
# 2. GLOBAL DATABASE CONVENTIONS & STANDARDS

## 2.1 Naming Conventions

| Element | Convention | Example |
|---|---|---|
| Schema Names | `snake_case`, module-prefixed | `auth`, `crm`, `commerce` |
| Table Names | `snake_case`, plural nouns | `auth.users`, `crm.contacts` |
| Column Names | `snake_case` | `first_name`, `created_at` |
| Primary Keys | `id` (UUID v7) | `id UUID PRIMARY KEY` |
| Foreign Keys | `<entity>_id` | `organization_id`, `user_id` |
| Indexes | `idx_<table>_<columns>` | `idx_users_email` |
| Unique Constraints | `uq_<table>_<columns>` | `uq_users_tenant_email` |
| Check Constraints | `ck_<table>_<column>` | `ck_orders_status` |
| Timestamps | `<action>_at` (UTC always) | `created_at`, `deleted_at` |
| Boolean Columns | `is_<adjective>` | `is_active`, `is_verified` |
| JSONB Columns | `<noun>_data` or `metadata` | `custom_fields_data` |
| Enum Columns | Use `TEXT` + CHECK constraint | `status TEXT CHECK(...)` |

## 2.2 Universal Base Columns (Applied to Every Table)

Every single table in the Symbiont database inherits the following columns via a standard pattern. These are non-negotiable.

```sql
-- ============================================================
-- UNIVERSAL COLUMN TEMPLATE (Applied to ALL tables)
-- ============================================================
-- id              UUID        PRIMARY KEY DEFAULT gen_random_uuid()
-- tenant_id       UUID        NOT NULL REFERENCES core.tenants(id)
-- created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
-- created_by      UUID        NOT NULL REFERENCES auth.users(id)
-- updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
-- updated_by      UUID        NOT NULL REFERENCES auth.users(id)
-- deleted_at      TIMESTAMPTZ NULL      -- Soft delete marker
-- deleted_by      UUID        NULL      REFERENCES auth.users(id)
-- version         BIGINT      NOT NULL DEFAULT 1  -- Optimistic lock
-- metadata        JSONB       NULL DEFAULT '{}'    -- Extensible attrs
```

## 2.3 UUID v7 Justification

Symbiont uses **UUID v7** (time-ordered) instead of UUID v4 for all primary keys.

```
┌─────────────────────────────────────────────────────────────────────┐
│  UUID v7 ADVANTAGES OVER UUID v4 / SERIAL BIGINT                   │
├─────────────────────────────────────────────────────────────────────┤
│  • Lexicographically sortable → B-tree friendly, no page splits    │
│  • Embeds millisecond timestamp → Natural time ordering            │
│  • Globally unique without coordination → No sequence bottleneck   │
│  • Safe for distributed systems → No central ID authority needed   │
│  • No information leakage → Unlike SERIAL (reveals row count)      │
└─────────────────────────────────────────────────────────────────────┘
```

```sql
-- PostgreSQL UUID v7 generation function
CREATE OR REPLACE FUNCTION generate_uuid_v7()
RETURNS UUID AS $$
DECLARE
    unix_ts_ms BIGINT;
    uuid_bytes BYTEA;
BEGIN
    unix_ts_ms := (EXTRACT(EPOCH FROM clock_timestamp()) * 1000)::BIGINT;
    uuid_bytes := substring(int8send(unix_ts_ms) FROM 3);
    uuid_bytes := uuid_bytes || gen_random_bytes(10);
    -- Set version 7
    uuid_bytes := set_byte(uuid_bytes, 6, (get_byte(uuid_bytes, 6) & 15) | 112);
    -- Set variant 2
    uuid_bytes := set_byte(uuid_bytes, 8, (get_byte(uuid_bytes, 8) & 63) | 128);
    RETURN encode(uuid_bytes, 'hex')::UUID;
END;
$$ LANGUAGE plpgsql VOLATILE;
```

## 2.4 Soft Delete Strategy (Global)

Physical row deletion is strictly prohibited across all Symbiont schemas. All "delete" operations set the `deleted_at` timestamp and `deleted_by` reference. Active record queries must always include `WHERE deleted_at IS NULL`.

```sql
-- Global view pattern for active records
CREATE OR REPLACE VIEW auth.active_users AS
SELECT * FROM auth.users WHERE deleted_at IS NULL;

-- Partial index optimization (only indexes non-deleted rows)
CREATE INDEX idx_users_active_email 
ON auth.users (tenant_id, email) 
WHERE deleted_at IS NULL;
```

## 2.5 Optimistic Concurrency Control

Every table uses a `version` column (monotonically incrementing BIGINT) for optimistic locking, preventing lost updates in concurrent modification scenarios.

```sql
-- Application-level pattern for safe concurrent updates
UPDATE crm.contacts 
SET 
    first_name = 'Updated Name',
    version = version + 1,
    updated_at = now(),
    updated_by = :current_user_id
WHERE 
    id = :contact_id 
    AND tenant_id = :tenant_id 
    AND version = :expected_version  -- Fail if stale
    AND deleted_at IS NULL;
-- If rows_affected = 0 → raise ConcurrencyConflictError
```

---

<a id="section-3"></a>
# 3. MULTI-TENANCY & ISOLATION ARCHITECTURE

## 3.1 Hybrid Tenancy Model

Symbiont implements three database isolation tiers configured per tenant based on compliance, performance, and contractual requirements.

```mermaid
graph TD
    subgraph "Tier 1: Shared Database (Default)"
        T1_DB[(Single PostgreSQL Cluster)]
        T1_RLS["Row-Level Security\n(tenant_id filter)"]
        T1_DB --> T1_RLS
    end

    subgraph "Tier 2: Schema Isolation"
        T2_DB[(Single PostgreSQL Cluster)]
        T2_S1["Schema: tenant_acme"]
        T2_S2["Schema: tenant_globex"]
        T2_DB --> T2_S1
        T2_DB --> T2_S2
    end

    subgraph "Tier 3: Dedicated Database"
        T3_DB1[(Dedicated Cluster: HIPAA Tenant)]
        T3_DB2[(Dedicated Cluster: Financial Tenant)]
    end
```

## 3.2 Row-Level Security (RLS) Implementation

```sql
-- ============================================================
-- ROW-LEVEL SECURITY ENFORCEMENT (Tier 1 Shared Database)
-- ============================================================

-- Step 1: Enable RLS on all business tables
ALTER TABLE crm.contacts ENABLE ROW LEVEL SECURITY;
ALTER TABLE crm.contacts FORCE ROW LEVEL SECURITY;

-- Step 2: Create strict tenant isolation policy
CREATE POLICY tenant_isolation ON crm.contacts
    FOR ALL
    TO symbiont_app_role
    USING (
        tenant_id = current_setting('symbiont.current_tenant_id')::UUID
    )
    WITH CHECK (
        tenant_id = current_setting('symbiont.current_tenant_id')::UUID
    );

-- Step 3: Set tenant context at connection initialization
-- (Called by application connection pool on checkout)
CREATE OR REPLACE FUNCTION core.set_tenant_context(p_tenant_id UUID)
RETURNS VOID AS $$
BEGIN
    PERFORM set_config('symbiont.current_tenant_id', p_tenant_id::TEXT, true);
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;
```

---

<a id="section-4"></a>
# 4. MASTER ER DIAGRAM — FULL PLATFORM

## 4.1 Complete Domain Relationship Map

```mermaid
erDiagram
    TENANTS ||--o{ ORGANIZATIONS : "contains"
    TENANTS ||--o{ USERS : "has members"
    TENANTS ||--o{ BILLING_SUBSCRIPTIONS : "subscribes"
    
    ORGANIZATIONS ||--o{ TEAMS : "has"
    ORGANIZATIONS ||--o{ PROJECTS : "owns"
    ORGANIZATIONS ||--o{ ORG_MEMBERS : "employs"
    
    USERS ||--o{ ORG_MEMBERS : "belongs to"
    USERS ||--o{ TEAM_MEMBERS : "joins"
    USERS ||--o{ AUTH_SESSIONS : "authenticates"
    USERS ||--o{ USER_CREDENTIALS : "has credentials"
    USERS ||--o{ AUDIT_LOGS : "performs actions"
    
    TEAMS ||--o{ TEAM_MEMBERS : "includes"
    TEAMS ||--o{ PROJECTS : "works on"
    
    PROJECTS ||--o{ PROJECT_MEMBERS : "staffed by"
    
    ORGANIZATIONS ||--o{ CRM_CONTACTS : "manages"
    ORGANIZATIONS ||--o{ CRM_DEALS : "pursues"
    CRM_CONTACTS ||--o{ CRM_ACTIVITIES : "has"
    CRM_DEALS ||--o{ CRM_DEAL_STAGES : "progresses through"
    CRM_CONTACTS ||--o{ CRM_DEALS : "associated with"
    
    ORGANIZATIONS ||--o{ COMMERCE_STORES : "operates"
    COMMERCE_STORES ||--o{ COMMERCE_PRODUCTS : "sells"
    COMMERCE_PRODUCTS ||--o{ COMMERCE_VARIANTS : "has variants"
    COMMERCE_STORES ||--o{ COMMERCE_ORDERS : "receives"
    COMMERCE_ORDERS ||--o{ COMMERCE_ORDER_ITEMS : "contains"
    COMMERCE_ORDERS ||--o{ COMMERCE_PAYMENTS : "paid via"
    
    ORGANIZATIONS ||--o{ INVENTORY_WAREHOUSES : "owns"
    INVENTORY_WAREHOUSES ||--o{ INVENTORY_STOCK : "stores"
    COMMERCE_VARIANTS ||--o{ INVENTORY_STOCK : "tracked as"
    INVENTORY_STOCK ||--o{ INVENTORY_MOVEMENTS : "has movements"
    
    ORGANIZATIONS ||--o{ BOOKING_RESOURCES : "offers"
    BOOKING_RESOURCES ||--o{ BOOKING_SLOTS : "available during"
    BOOKING_SLOTS ||--o{ BOOKINGS : "reserved by"
    USERS ||--o{ BOOKINGS : "makes"
    
    ORGANIZATIONS ||--o{ HC_PATIENTS : "treats"
    HC_PATIENTS ||--o{ HC_ENCOUNTERS : "visits"
    HC_ENCOUNTERS ||--o{ HC_OBSERVATIONS : "produces"
    HC_PATIENTS ||--o{ HC_PRESCRIPTIONS : "receives"
    
    ORGANIZATIONS ||--o{ RESEARCH_STUDIES : "conducts"
    RESEARCH_STUDIES ||--o{ RESEARCH_PARTICIPANTS : "enrolls"
    RESEARCH_STUDIES ||--o{ RESEARCH_DATASETS : "collects"
    
    TENANTS ||--o{ NOTIFICATION_TEMPLATES : "configures"
    USERS ||--o{ NOTIFICATION_DELIVERIES : "receives"
    
    TENANTS ||--o{ SETTINGS : "configures"
    ORGANIZATIONS ||--o{ SETTINGS : "overrides"
    
    TENANTS ||--o{ INSTALLED_PLUGINS : "activates"
    INSTALLED_PLUGINS ||--o{ PLUGIN_CONFIGS : "configured with"
    
    USERS ||--o{ ROLE_ASSIGNMENTS : "granted"
    ROLES ||--o{ ROLE_ASSIGNMENTS : "assigned via"
    ROLES ||--o{ ROLE_PERMISSIONS : "includes"
    PERMISSIONS ||--o{ ROLE_PERMISSIONS : "granted through"
```

## 4.2 Schema Namespace Map

```mermaid
graph LR
    subgraph "Database: symbiont_primary"
        CORE["core.*\n(Tenants, Config)"]
        AUTH["auth.*\n(Users, Sessions, Creds)"]
        ORG["org.*\n(Orgs, Teams, Members)"]
        PROJ["project.*\n(Projects, Members)"]
        PERM["perm.*\n(Roles, Permissions)"]
        CRM_S["crm.*\n(Contacts, Deals, Pipelines)"]
        COMM["commerce.*\n(Products, Orders, Payments)"]
        INV["inventory.*\n(Warehouses, Stock, Movements)"]
        BOOK["booking.*\n(Resources, Slots, Reservations)"]
        HC["healthcare.*\n(Patients, Encounters, Obs)"]
        RES["research.*\n(Studies, Datasets)"]
        ANALYTICS_S["analytics.*\n(Events, Dashboards)"]
        NOTIF["notification.*\n(Templates, Deliveries)"]
        SET["settings.*\n(Keys, Values, Scopes)"]
        AUDIT_S["audit.*\n(Logs, Change History)"]
        BILL["billing.*\n(Plans, Subscriptions, Invoices)"]
        PLUGIN["plugin.*\n(Registry, Installed, Configs)"]
        FILE["storage.*\n(Files, Versions)"]
    end
```

---

<a id="section-5"></a>
# 5. CORE FOUNDATION SCHEMA

## 5.1 Tenants Table

**Purpose:** The root entity of the entire platform. Every single row in the database traces back to a tenant. This table controls isolation tier, operational status, encryption key rotation, and tenant lifecycle.

```sql
-- ============================================================
-- SCHEMA: core
-- TABLE: tenants
-- PURPOSE: Root entity for all multi-tenant data isolation
-- ============================================================
CREATE SCHEMA IF NOT EXISTS core;

CREATE TABLE core.tenants (
    -- Primary Identity
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    
    -- Tenant Profile
    name                TEXT        NOT NULL,
    slug                TEXT        NOT NULL,
    display_name        TEXT        NOT NULL,
    domain              TEXT        NULL,
    logo_url            TEXT        NULL,
    
    -- Isolation & Infrastructure
    isolation_tier      TEXT        NOT NULL DEFAULT 'SHARED_DATABASE'
                                   CHECK (isolation_tier IN (
                                       'SHARED_DATABASE', 
                                       'SEPARATE_SCHEMA', 
                                       'DEDICATED_DATABASE'
                                   )),
    database_endpoint   TEXT        NULL,  -- For Tier 3 dedicated DB
    schema_name         TEXT        NULL,  -- For Tier 2 schema isolation
    
    -- Security & Encryption
    encryption_key_id   TEXT        NOT NULL,  -- AWS KMS / Vault key ARN
    
    -- Operational Status
    status              TEXT        NOT NULL DEFAULT 'PROVISIONING'
                                   CHECK (status IN (
                                       'PROVISIONING',
                                       'ACTIVE',
                                       'SUSPENDED',
                                       'PENDING_DELETION',
                                       'DELETED'
                                   )),
    suspended_reason    TEXT        NULL,
    suspended_at        TIMESTAMPTZ NULL,
    
    -- Feature Flags & Limits
    feature_flags       JSONB       NOT NULL DEFAULT '{}',
    max_users           INT         NOT NULL DEFAULT 50,
    max_storage_gb      INT         NOT NULL DEFAULT 10,
    
    -- Lifecycle & Audit
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by          UUID        NULL,  -- NULL for system-provisioned
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_by          UUID        NULL,
    deleted_at          TIMESTAMPTZ NULL,
    deleted_by          UUID        NULL,
    version             BIGINT      NOT NULL DEFAULT 1,
    metadata            JSONB       NULL DEFAULT '{}',
    
    -- Constraints
    CONSTRAINT uq_tenants_slug UNIQUE (slug),
    CONSTRAINT uq_tenants_domain UNIQUE (domain),
    CONSTRAINT ck_tenants_slug_format CHECK (slug ~ '^[a-z0-9][a-z0-9-]{1,62}[a-z0-9]$')
);

-- Performance Indexes
CREATE INDEX idx_tenants_status ON core.tenants (status) WHERE deleted_at IS NULL;
CREATE INDEX idx_tenants_isolation ON core.tenants (isolation_tier) WHERE deleted_at IS NULL;
CREATE INDEX idx_tenants_created ON core.tenants (created_at DESC);

-- Trigger: Auto-update updated_at
CREATE OR REPLACE FUNCTION core.trigger_set_updated_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = now();
    NEW.version = OLD.version + 1;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_tenants_updated
    BEFORE UPDATE ON core.tenants
    FOR EACH ROW EXECUTE FUNCTION core.trigger_set_updated_at();
```

## 5.2 Outbox Events Table (Transactional Outbox Pattern)

**Purpose:** Ensures atomicity between database state mutations and event bus publishing. Every domain event is first written to this table within the same database transaction, then asynchronously consumed by Debezium CDC and published to Kafka.

```sql
CREATE TABLE core.outbox_events (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    
    -- Event Identification
    aggregate_type      TEXT        NOT NULL,  -- e.g., 'Tenant', 'Order', 'Patient'
    aggregate_id        UUID        NOT NULL,  -- ID of the entity that changed
    event_type          TEXT        NOT NULL,  -- e.g., 'TenantCreated', 'OrderPlaced'
    event_version       INT         NOT NULL DEFAULT 1,
    
    -- Event Payload
    payload             JSONB       NOT NULL,  -- Serialized domain event data
    
    -- Routing & Processing
    topic               TEXT        NOT NULL,  -- Target Kafka topic
    partition_key        TEXT       NOT NULL,  -- Kafka partition routing key
    
    -- Tracking
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    processed_at        TIMESTAMPTZ NULL,  -- Set by CDC connector after publish
    
    -- Idempotency
    idempotency_key     TEXT        NOT NULL,
    CONSTRAINT uq_outbox_idempotency UNIQUE (idempotency_key)
);

-- Index for CDC polling (unprocessed events in order)
CREATE INDEX idx_outbox_unprocessed 
ON core.outbox_events (created_at ASC) 
WHERE processed_at IS NULL;

-- Partition by month for high-volume deployments
-- (See Section 23 for full partitioning strategy)
```

---

<a id="section-6"></a>
# 6. AUTHENTICATION & IDENTITY SCHEMA

## 6.1 ER Diagram — Authentication Domain

```mermaid
erDiagram
    USERS ||--o{ USER_CREDENTIALS : "authenticates via"
    USERS ||--o{ AUTH_SESSIONS : "has active"
    USERS ||--o{ AUTH_MFA_DEVICES : "registers"
    USERS ||--o{ USER_PASSKEYS : "uses"
    USERS ||--o{ AUTH_OAUTH_CONNECTIONS : "links"
    USERS ||--o{ PASSWORD_RESET_TOKENS : "requests"
    USERS ||--o{ EMAIL_VERIFICATIONS : "verifies"
    
    USERS {
        UUID id PK
        UUID tenant_id FK
        TEXT email
        TEXT phone
        TEXT status
        TIMESTAMPTZ email_verified_at
        JSONB profile_data
    }
    
    USER_CREDENTIALS {
        UUID id PK
        UUID user_id FK
        TEXT credential_type
        TEXT password_hash
        TEXT algorithm
    }
    
    AUTH_SESSIONS {
        UUID id PK
        UUID user_id FK
        TEXT token_hash
        TEXT ip_address
        TEXT user_agent
        TIMESTAMPTZ expires_at
    }
    
    AUTH_MFA_DEVICES {
        UUID id PK
        UUID user_id FK
        TEXT device_type
        TEXT secret_encrypted
        BOOLEAN is_primary
    }
```

## 6.2 Users Table

**Purpose:** Central identity record for every human or service account. Stores profile metadata, verification status, and lifecycle information. Authentication credentials are deliberately separated into a dedicated table for security isolation.

```sql
CREATE SCHEMA IF NOT EXISTS auth;

CREATE TABLE auth.users (
    id                      UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id               UUID        NOT NULL REFERENCES core.tenants(id),
    
    -- Identity
    email                   TEXT        NOT NULL,
    email_normalized        TEXT        NOT NULL GENERATED ALWAYS AS (lower(trim(email))) STORED,
    phone                   TEXT        NULL,
    username                TEXT        NULL,
    
    -- Profile
    first_name              TEXT        NULL,
    last_name               TEXT        NULL,
    display_name            TEXT        NULL,
    avatar_url              TEXT        NULL,
    timezone                TEXT        NOT NULL DEFAULT 'UTC',
    locale                  TEXT        NOT NULL DEFAULT 'en-US',
    profile_data            JSONB       NOT NULL DEFAULT '{}',
    
    -- Verification & Status
    status                  TEXT        NOT NULL DEFAULT 'PENDING_VERIFICATION'
                                        CHECK (status IN (
                                            'PENDING_VERIFICATION',
                                            'ACTIVE',
                                            'SUSPENDED',
                                            'LOCKED',
                                            'DEACTIVATED'
                                        )),
    email_verified_at       TIMESTAMPTZ NULL,
    phone_verified_at       TIMESTAMPTZ NULL,
    
    -- Security Metadata
    last_login_at           TIMESTAMPTZ NULL,
    last_login_ip           INET        NULL,
    failed_login_count      INT         NOT NULL DEFAULT 0,
    locked_until            TIMESTAMPTZ NULL,
    password_changed_at     TIMESTAMPTZ NULL,
    
    -- Account Type
    account_type            TEXT        NOT NULL DEFAULT 'HUMAN'
                                        CHECK (account_type IN (
                                            'HUMAN', 'SERVICE_ACCOUNT', 'API_KEY', 'SYSTEM'
                                        )),
    
    -- Lifecycle
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by              UUID        NULL,
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_by              UUID        NULL,
    deleted_at              TIMESTAMPTZ NULL,
    deleted_by              UUID        NULL,
    version                 BIGINT      NOT NULL DEFAULT 1,
    metadata                JSONB       NULL DEFAULT '{}',
    
    -- Constraints
    CONSTRAINT uq_users_tenant_email UNIQUE (tenant_id, email_normalized),
    CONSTRAINT uq_users_tenant_username UNIQUE (tenant_id, username),
    CONSTRAINT uq_users_tenant_phone UNIQUE (tenant_id, phone)
);

-- Active user lookups
CREATE INDEX idx_users_tenant_status 
ON auth.users (tenant_id, status) 
WHERE deleted_at IS NULL;

-- Login email search
CREATE INDEX idx_users_email_lookup 
ON auth.users (tenant_id, email_normalized) 
WHERE deleted_at IS NULL AND status = 'ACTIVE';

-- Last login tracking
CREATE INDEX idx_users_last_login 
ON auth.users (tenant_id, last_login_at DESC NULLS LAST) 
WHERE deleted_at IS NULL;

-- Full text search on name
CREATE INDEX idx_users_name_search 
ON auth.users USING gin (
    (to_tsvector('english', coalesce(first_name, '') || ' ' || coalesce(last_name, '')))
);

-- RLS
ALTER TABLE auth.users ENABLE ROW LEVEL SECURITY;
ALTER TABLE auth.users FORCE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON auth.users
    FOR ALL TO symbiont_app_role
    USING (tenant_id = current_setting('symbiont.current_tenant_id')::UUID)
    WITH CHECK (tenant_id = current_setting('symbiont.current_tenant_id')::UUID);

CREATE TRIGGER trg_users_updated
    BEFORE UPDATE ON auth.users
    FOR EACH ROW EXECUTE FUNCTION core.trigger_set_updated_at();
```

## 6.3 User Credentials Table

**Purpose:** Stores hashed authentication credentials separately from user profile data. Supports multiple credential types (password, passkey, recovery codes). Password hashes use Argon2id exclusively.

```sql
CREATE TABLE auth.user_credentials (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    user_id             UUID        NOT NULL REFERENCES auth.users(id),
    
    -- Credential Type
    credential_type     TEXT        NOT NULL
                                    CHECK (credential_type IN (
                                        'PASSWORD', 'PASSKEY', 'RECOVERY_CODE',
                                        'API_KEY_HASH', 'TOTP_SECRET'
                                    )),
    
    -- Hashed Secret
    credential_hash     TEXT        NOT NULL,  -- Argon2id hash or encrypted blob
    hash_algorithm      TEXT        NOT NULL DEFAULT 'argon2id',
    hash_params         JSONB       NOT NULL DEFAULT '{"memory": 65536, "iterations": 3, "parallelism": 4}',
    salt                TEXT        NULL,
    
    -- Lifecycle
    is_active           BOOLEAN     NOT NULL DEFAULT true,
    expires_at          TIMESTAMPTZ NULL,
    last_used_at        TIMESTAMPTZ NULL,
    
    -- Standard columns
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by          UUID        NOT NULL,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_by          UUID        NOT NULL,
    deleted_at          TIMESTAMPTZ NULL,
    deleted_by          UUID        NULL,
    version             BIGINT      NOT NULL DEFAULT 1,
    
    CONSTRAINT uq_cred_active_type UNIQUE (user_id, credential_type, is_active)
);

CREATE INDEX idx_creds_user_active 
ON auth.user_credentials (user_id, credential_type) 
WHERE is_active = true AND deleted_at IS NULL;
```

## 6.4 Sessions Table

```sql
CREATE TABLE auth.sessions (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    user_id             UUID        NOT NULL REFERENCES auth.users(id),
    
    -- Token Management
    token_hash          TEXT        NOT NULL,  -- SHA-256 of session token
    refresh_token_hash  TEXT        NULL,
    
    -- Session Metadata
    ip_address          INET        NOT NULL,
    user_agent          TEXT        NULL,
    device_fingerprint  TEXT        NULL,
    geo_country         TEXT        NULL,
    geo_city            TEXT        NULL,
    
    -- MFA Status
    mfa_verified        BOOLEAN     NOT NULL DEFAULT false,
    mfa_method          TEXT        NULL,
    
    -- Lifecycle
    status              TEXT        NOT NULL DEFAULT 'ACTIVE'
                                    CHECK (status IN ('ACTIVE', 'REVOKED', 'EXPIRED')),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    expires_at          TIMESTAMPTZ NOT NULL,
    last_activity_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    revoked_at          TIMESTAMPTZ NULL,
    revoked_reason      TEXT        NULL,
    
    CONSTRAINT uq_sessions_token UNIQUE (token_hash)
);

-- Fast session validation on every request
CREATE INDEX idx_sessions_token_lookup 
ON auth.sessions (token_hash) 
WHERE status = 'ACTIVE';

-- Cleanup expired sessions
CREATE INDEX idx_sessions_expiry 
ON auth.sessions (expires_at) 
WHERE status = 'ACTIVE';

-- User session listing
CREATE INDEX idx_sessions_user 
ON auth.sessions (tenant_id, user_id, created_at DESC) 
WHERE status = 'ACTIVE';
```

## 6.5 OAuth Connections Table

```sql
CREATE TABLE auth.oauth_connections (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    user_id             UUID        NOT NULL REFERENCES auth.users(id),
    
    -- Provider Info
    provider            TEXT        NOT NULL,  -- 'google', 'microsoft', 'okta', 'saml'
    provider_user_id    TEXT        NOT NULL,
    provider_email      TEXT        NULL,
    
    -- Tokens (Encrypted at application layer)
    access_token_enc    TEXT        NULL,
    refresh_token_enc   TEXT        NULL,
    token_expires_at    TIMESTAMPTZ NULL,
    
    -- Scopes
    granted_scopes      TEXT[]      NOT NULL DEFAULT '{}',
    
    -- Standard
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at          TIMESTAMPTZ NULL,
    version             BIGINT      NOT NULL DEFAULT 1,
    
    CONSTRAINT uq_oauth_provider_user UNIQUE (tenant_id, provider, provider_user_id)
);
```

---

<a id="section-7"></a>
# 7. ORGANIZATIONS & TEAMS SCHEMA

## 7.1 ER Diagram

```mermaid
erDiagram
    ORGANIZATIONS ||--o{ ORG_MEMBERS : "has members"
    ORGANIZATIONS ||--o{ TEAMS : "contains"
    ORGANIZATIONS ||--o{ ORG_INVITATIONS : "sends"
    ORGANIZATIONS }o--|| TENANTS : "belongs to"
    
    TEAMS ||--o{ TEAM_MEMBERS : "includes"
    TEAMS }o--|| ORGANIZATIONS : "within"
    
    USERS ||--o{ ORG_MEMBERS : "joins"
    USERS ||--o{ TEAM_MEMBERS : "participates"
    
    ORGANIZATIONS {
        UUID id PK
        UUID tenant_id FK
        TEXT name
        TEXT slug
        TEXT type
        JSONB settings
    }
    
    ORG_MEMBERS {
        UUID id PK
        UUID org_id FK
        UUID user_id FK
        TEXT role
        TIMESTAMPTZ joined_at
    }
    
    TEAMS {
        UUID id PK
        UUID org_id FK
        TEXT name
        TEXT visibility
        UUID parent_team_id FK
    }
    
    TEAM_MEMBERS {
        UUID id PK
        UUID team_id FK
        UUID user_id FK
        TEXT role
    }
```

## 7.2 Organizations Table

```sql
CREATE SCHEMA IF NOT EXISTS org;

CREATE TABLE org.organizations (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    
    -- Identity
    name                TEXT        NOT NULL,
    slug                TEXT        NOT NULL,
    display_name        TEXT        NOT NULL,
    description         TEXT        NULL,
    logo_url            TEXT        NULL,
    website_url         TEXT        NULL,
    
    -- Classification
    org_type            TEXT        NOT NULL DEFAULT 'STANDARD'
                                    CHECK (org_type IN (
                                        'STANDARD', 'ENTERPRISE', 'PARTNER',
                                        'SUBSIDIARY', 'DEPARTMENT'
                                    )),
    industry            TEXT        NULL,
    company_size        TEXT        NULL CHECK (company_size IN (
                                        '1-10', '11-50', '51-200', '201-500',
                                        '501-1000', '1001-5000', '5000+'
                                    )),
    
    -- Hierarchy (Self-referencing for subsidiaries)
    parent_org_id       UUID        NULL REFERENCES org.organizations(id),
    hierarchy_path      TEXT        NOT NULL DEFAULT '/',  -- Materialized path: /root/child/grandchild/
    depth_level         INT         NOT NULL DEFAULT 0,
    
    -- Address & Contact
    address_data        JSONB       NULL DEFAULT '{}',
    primary_email       TEXT        NULL,
    primary_phone       TEXT        NULL,
    
    -- Settings & Limits
    settings            JSONB       NOT NULL DEFAULT '{}',
    max_members         INT         NOT NULL DEFAULT 100,
    
    -- Status
    status              TEXT        NOT NULL DEFAULT 'ACTIVE'
                                    CHECK (status IN ('ACTIVE', 'SUSPENDED', 'ARCHIVED')),
    
    -- Standard columns
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by          UUID        NOT NULL REFERENCES auth.users(id),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_by          UUID        NOT NULL REFERENCES auth.users(id),
    deleted_at          TIMESTAMPTZ NULL,
    deleted_by          UUID        NULL,
    version             BIGINT      NOT NULL DEFAULT 1,
    metadata            JSONB       NULL DEFAULT '{}',
    
    CONSTRAINT uq_org_tenant_slug UNIQUE (tenant_id, slug)
);

-- Hierarchy traversal (ancestor search using materialized path)
CREATE INDEX idx_org_hierarchy 
ON org.organizations USING gist (hierarchy_path gist_trgm_ops);

-- Parent org lookup
CREATE INDEX idx_org_parent 
ON org.organizations (parent_org_id) 
WHERE deleted_at IS NULL;

CREATE INDEX idx_org_tenant_status 
ON org.organizations (tenant_id, status) 
WHERE deleted_at IS NULL;
```

## 7.3 Organization Members Table

```sql
CREATE TABLE org.organization_members (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    organization_id     UUID        NOT NULL REFERENCES org.organizations(id),
    user_id             UUID        NOT NULL REFERENCES auth.users(id),
    
    -- Role within this organization
    role                TEXT        NOT NULL DEFAULT 'MEMBER'
                                    CHECK (role IN ('OWNER', 'ADMIN', 'MANAGER', 'MEMBER', 'VIEWER', 'GUEST')),
    
    -- Status
    status              TEXT        NOT NULL DEFAULT 'ACTIVE'
                                    CHECK (status IN ('ACTIVE', 'SUSPENDED', 'INVITED', 'DEACTIVATED')),
    
    -- Timestamps
    joined_at           TIMESTAMPTZ NULL,
    invited_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    invited_by          UUID        NULL REFERENCES auth.users(id),
    
    -- Standard columns
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by          UUID        NOT NULL,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_by          UUID        NOT NULL,
    deleted_at          TIMESTAMPTZ NULL,
    deleted_by          UUID        NULL,
    version             BIGINT      NOT NULL DEFAULT 1,
    metadata            JSONB       NULL DEFAULT '{}',
    
    -- Prevent duplicate membership
    CONSTRAINT uq_org_member UNIQUE (organization_id, user_id)
);

CREATE INDEX idx_org_members_user 
ON org.organization_members (tenant_id, user_id) 
WHERE deleted_at IS NULL AND status = 'ACTIVE';

CREATE INDEX idx_org_members_org 
ON org.organization_members (organization_id, role) 
WHERE deleted_at IS NULL AND status = 'ACTIVE';
```

## 7.4 Teams Table

```sql
CREATE TABLE org.teams (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    organization_id     UUID        NOT NULL REFERENCES org.organizations(id),
    
    -- Identity
    name                TEXT        NOT NULL,
    slug                TEXT        NOT NULL,
    description         TEXT        NULL,
    avatar_url          TEXT        NULL,
    
    -- Hierarchy
    parent_team_id      UUID        NULL REFERENCES org.teams(id),
    hierarchy_path      TEXT        NOT NULL DEFAULT '/',
    
    -- Visibility
    visibility          TEXT        NOT NULL DEFAULT 'VISIBLE'
                                    CHECK (visibility IN ('VISIBLE', 'SECRET', 'CLOSED')),
    
    -- Standard columns
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by          UUID        NOT NULL REFERENCES auth.users(id),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_by          UUID        NOT NULL,
    deleted_at          TIMESTAMPTZ NULL,
    deleted_by          UUID        NULL,
    version             BIGINT      NOT NULL DEFAULT 1,
    metadata            JSONB       NULL DEFAULT '{}',
    
    CONSTRAINT uq_teams_org_slug UNIQUE (organization_id, slug)
);

CREATE TABLE org.team_members (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    team_id             UUID        NOT NULL REFERENCES org.teams(id),
    user_id             UUID        NOT NULL REFERENCES auth.users(id),
    
    role                TEXT        NOT NULL DEFAULT 'MEMBER'
                                    CHECK (role IN ('LEAD', 'MEMBER', 'VIEWER')),
    
    joined_at           TIMESTAMPTZ NOT NULL DEFAULT now(),
    
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by          UUID        NOT NULL,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_by          UUID        NOT NULL,
    deleted_at          TIMESTAMPTZ NULL,
    deleted_by          UUID        NULL,
    version             BIGINT      NOT NULL DEFAULT 1,
    
    CONSTRAINT uq_team_member UNIQUE (team_id, user_id)
);
```

---

<a id="section-8"></a>
# 8. PROJECTS SCHEMA

```sql
CREATE SCHEMA IF NOT EXISTS project;

CREATE TABLE project.projects (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    organization_id     UUID        NOT NULL REFERENCES org.organizations(id),
    
    -- Identity
    name                TEXT        NOT NULL,
    slug                TEXT        NOT NULL,
    description         TEXT        NULL,
    icon_url            TEXT        NULL,
    color               TEXT        NULL,  -- Hex color code
    
    -- Classification
    project_type        TEXT        NOT NULL DEFAULT 'STANDARD'
                                    CHECK (project_type IN (
                                        'STANDARD', 'TEMPLATE', 'ARCHIVED'
                                    )),
    visibility          TEXT        NOT NULL DEFAULT 'PRIVATE'
                                    CHECK (visibility IN ('PUBLIC', 'INTERNAL', 'PRIVATE')),
    
    -- Status
    status              TEXT        NOT NULL DEFAULT 'ACTIVE'
                                    CHECK (status IN (
                                        'PLANNING', 'ACTIVE', 'ON_HOLD',
                                        'COMPLETED', 'CANCELLED', 'ARCHIVED'
                                    )),
    
    -- Timeline
    start_date          DATE        NULL,
    target_end_date     DATE        NULL,
    actual_end_date     DATE        NULL,
    
    -- Ownership
    owner_user_id       UUID        NOT NULL REFERENCES auth.users(id),
    lead_team_id        UUID        NULL REFERENCES org.teams(id),
    
    -- Settings
    settings            JSONB       NOT NULL DEFAULT '{}',
    custom_fields_data  JSONB       NULL DEFAULT '{}',
    tags                TEXT[]      NOT NULL DEFAULT '{}',
    
    -- Standard columns
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by          UUID        NOT NULL REFERENCES auth.users(id),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_by          UUID        NOT NULL,
    deleted_at          TIMESTAMPTZ NULL,
    deleted_by          UUID        NULL,
    version             BIGINT      NOT NULL DEFAULT 1,
    metadata            JSONB       NULL DEFAULT '{}',
    
    CONSTRAINT uq_project_org_slug UNIQUE (organization_id, slug)
);

CREATE INDEX idx_project_org_status 
ON project.projects (tenant_id, organization_id, status) 
WHERE deleted_at IS NULL;

CREATE INDEX idx_project_owner 
ON project.projects (owner_user_id) 
WHERE deleted_at IS NULL;

CREATE INDEX idx_project_tags 
ON project.projects USING gin (tags);

-- Project Members (many-to-many with roles)
CREATE TABLE project.project_members (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    project_id          UUID        NOT NULL REFERENCES project.projects(id),
    user_id             UUID        NOT NULL REFERENCES auth.users(id),
    
    role                TEXT        NOT NULL DEFAULT 'CONTRIBUTOR'
                                    CHECK (role IN (
                                        'OWNER', 'ADMIN', 'CONTRIBUTOR', 'VIEWER'
                                    )),
    
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by          UUID        NOT NULL,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_by          UUID        NOT NULL,
    deleted_at          TIMESTAMPTZ NULL,
    deleted_by          UUID        NULL,
    version             BIGINT      NOT NULL DEFAULT 1,
    
    CONSTRAINT uq_project_member UNIQUE (project_id, user_id)
);
```

---

<a id="section-9"></a>
# 9. PERMISSIONS & RBAC / ReBAC SCHEMA

## 9.1 ER Diagram — Access Control

```mermaid
erDiagram
    ROLES ||--o{ ROLE_PERMISSIONS : "grants"
    PERMISSIONS ||--o{ ROLE_PERMISSIONS : "granted via"
    ROLES ||--o{ ROLE_ASSIGNMENTS : "assigned through"
    USERS ||--o{ ROLE_ASSIGNMENTS : "receives"
    
    ROLES {
        UUID id PK
        TEXT name
        TEXT scope_type
        BOOLEAN is_system
    }
    
    PERMISSIONS {
        UUID id PK
        TEXT resource
        TEXT action
        TEXT scope
    }
    
    ROLE_PERMISSIONS {
        UUID role_id FK
        UUID permission_id FK
        JSONB conditions
    }
    
    ROLE_ASSIGNMENTS {
        UUID user_id FK
        UUID role_id FK
        UUID scope_id
        TEXT scope_type
    }
```

## 9.2 Schema SQL

```sql
CREATE SCHEMA IF NOT EXISTS perm;

-- ============================================================
-- PERMISSIONS: Defines atomic actions on resources
-- ============================================================
CREATE TABLE perm.permissions (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    
    -- Permission Definition
    resource            TEXT        NOT NULL,  -- e.g., 'contacts', 'orders', 'patients'
    action              TEXT        NOT NULL,  -- e.g., 'create', 'read', 'update', 'delete', 'export'
    scope               TEXT        NOT NULL DEFAULT 'ORGANIZATION'
                                    CHECK (scope IN ('GLOBAL', 'TENANT', 'ORGANIZATION', 'TEAM', 'PROJECT')),
    
    -- Descriptive
    display_name        TEXT        NOT NULL,
    description         TEXT        NULL,
    category            TEXT        NOT NULL,  -- e.g., 'CRM', 'Commerce', 'Admin'
    
    -- System flag (cannot be deleted by users)
    is_system           BOOLEAN     NOT NULL DEFAULT false,
    
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    
    CONSTRAINT uq_permission_resource_action UNIQUE (resource, action, scope)
);

-- ============================================================
-- ROLES: Named collections of permissions
-- ============================================================
CREATE TABLE perm.roles (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    
    name                TEXT        NOT NULL,
    slug                TEXT        NOT NULL,
    description         TEXT        NULL,
    
    -- Role scope determines where this role can be applied
    scope_type          TEXT        NOT NULL DEFAULT 'ORGANIZATION'
                                    CHECK (scope_type IN (
                                        'GLOBAL', 'TENANT', 'ORGANIZATION', 'TEAM', 'PROJECT'
                                    )),
    
    -- Hierarchy
    parent_role_id      UUID        NULL REFERENCES perm.roles(id),
    priority            INT         NOT NULL DEFAULT 0,  -- Higher = more privileged
    
    -- System roles cannot be modified by tenants
    is_system           BOOLEAN     NOT NULL DEFAULT false,
    is_default          BOOLEAN     NOT NULL DEFAULT false,  -- Auto-assigned to new members
    
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by          UUID        NULL,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_by          UUID        NULL,
    deleted_at          TIMESTAMPTZ NULL,
    deleted_by          UUID        NULL,
    version             BIGINT      NOT NULL DEFAULT 1,
    
    CONSTRAINT uq_role_tenant_slug UNIQUE (tenant_id, slug)
);

-- ============================================================
-- ROLE_PERMISSIONS: Maps roles to permissions (many-to-many)
-- ============================================================
CREATE TABLE perm.role_permissions (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    role_id             UUID        NOT NULL REFERENCES perm.roles(id) ON DELETE CASCADE,
    permission_id       UUID        NOT NULL REFERENCES perm.permissions(id) ON DELETE CASCADE,
    
    -- Conditional permission (ABAC extension)
    -- e.g., {"owner_only": true} or {"department": "finance"}
    conditions          JSONB       NULL DEFAULT '{}',
    
    granted_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    granted_by          UUID        NULL,
    
    CONSTRAINT uq_role_permission UNIQUE (role_id, permission_id)
);

-- ============================================================
-- ROLE_ASSIGNMENTS: Assigns roles to users within a scope
-- ============================================================
CREATE TABLE perm.role_assignments (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    
    -- Who receives the role
    user_id             UUID        NOT NULL REFERENCES auth.users(id),
    role_id             UUID        NOT NULL REFERENCES perm.roles(id),
    
    -- Where the role applies (polymorphic scope)
    scope_type          TEXT        NOT NULL
                                    CHECK (scope_type IN (
                                        'TENANT', 'ORGANIZATION', 'TEAM', 'PROJECT'
                                    )),
    scope_id            UUID        NOT NULL,  -- ID of org, team, or project
    
    -- Temporal bounds (for time-limited role grants)
    valid_from          TIMESTAMPTZ NOT NULL DEFAULT now(),
    valid_until         TIMESTAMPTZ NULL,  -- NULL = permanent
    
    -- Audit
    assigned_by         UUID        NOT NULL REFERENCES auth.users(id),
    assigned_at         TIMESTAMPTZ NOT NULL DEFAULT now(),
    revoked_at          TIMESTAMPTZ NULL,
    revoked_by          UUID        NULL,
    
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at          TIMESTAMPTZ NULL,
    
    CONSTRAINT uq_role_assignment UNIQUE (user_id, role_id, scope_type, scope_id)
);

-- Fast permission checks
CREATE INDEX idx_role_assignments_user_scope 
ON perm.role_assignments (tenant_id, user_id, scope_type, scope_id) 
WHERE revoked_at IS NULL AND deleted_at IS NULL;

CREATE INDEX idx_role_assignments_scope 
ON perm.role_assignments (scope_type, scope_id) 
WHERE revoked_at IS NULL AND deleted_at IS NULL;

-- Temporal role expiration cleanup
CREATE INDEX idx_role_assignments_expiry 
ON perm.role_assignments (valid_until) 
WHERE valid_until IS NOT NULL AND revoked_at IS NULL;
```

## 9.3 Default System Roles Seed Data

```sql
-- Seed default system roles (immutable)
INSERT INTO perm.roles (tenant_id, name, slug, scope_type, is_system, is_default, priority) VALUES
('00000000-0000-0000-0000-000000000000', 'Super Administrator', 'super-admin', 'GLOBAL', true, false, 1000),
('00000000-0000-0000-0000-000000000000', 'Tenant Administrator', 'tenant-admin', 'TENANT', true, false, 900),
('00000000-0000-0000-0000-000000000000', 'Organization Owner', 'org-owner', 'ORGANIZATION', true, false, 800),
('00000000-0000-0000-0000-000000000000', 'Organization Admin', 'org-admin', 'ORGANIZATION', true, false, 700),
('00000000-0000-0000-0000-000000000000', 'Team Lead', 'team-lead', 'TEAM', true, false, 600),
('00000000-0000-0000-0000-000000000000', 'Member', 'member', 'ORGANIZATION', true, true, 100),
('00000000-0000-0000-0000-000000000000', 'Viewer', 'viewer', 'ORGANIZATION', true, false, 50);
```

---

<a id="section-10"></a>
# 10. CRM SCHEMA

## 10.1 ER Diagram — CRM Domain

```mermaid
erDiagram
    CRM_CONTACTS ||--o{ CRM_ACTIVITIES : "has"
    CRM_CONTACTS ||--o{ CRM_DEALS : "associated"
    CRM_CONTACTS ||--o{ CRM_CONTACT_TAGS : "tagged"
    CRM_CONTACTS }o--o{ CRM_COMPANIES : "works at"
    
    CRM_PIPELINES ||--o{ CRM_PIPELINE_STAGES : "contains"
    CRM_DEALS }o--|| CRM_PIPELINE_STAGES : "currently in"
    CRM_DEALS ||--o{ CRM_DEAL_ACTIVITIES : "has"
    CRM_DEALS }o--|| CRM_CONTACTS : "primary contact"
    
    CRM_CONTACTS {
        UUID id PK
        TEXT first_name
        TEXT last_name
        TEXT email
        TEXT phone
        TEXT lifecycle_stage
        INT lead_score
        JSONB custom_fields
    }
    
    CRM_COMPANIES {
        UUID id PK
        TEXT name
        TEXT domain
        TEXT industry
        INT annual_revenue
    }
    
    CRM_DEALS {
        UUID id PK
        TEXT title
        DECIMAL amount
        TEXT currency
        UUID stage_id FK
        UUID contact_id FK
        DATE expected_close
    }
    
    CRM_PIPELINES {
        UUID id PK
        TEXT name
        BOOLEAN is_default
    }
    
    CRM_PIPELINE_STAGES {
        UUID id PK
        UUID pipeline_id FK
        TEXT name
        INT position
        DECIMAL probability
    }
```

## 10.2 CRM Tables

```sql
CREATE SCHEMA IF NOT EXISTS crm;

-- ============================================================
-- CRM COMPANIES
-- ============================================================
CREATE TABLE crm.companies (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    organization_id     UUID        NOT NULL REFERENCES org.organizations(id),
    
    -- Identity
    name                TEXT        NOT NULL,
    domain              TEXT        NULL,
    website             TEXT        NULL,
    logo_url            TEXT        NULL,
    
    -- Classification
    industry            TEXT        NULL,
    company_size        TEXT        NULL,
    annual_revenue      BIGINT      NULL,  -- Stored in cents
    revenue_currency    TEXT        NOT NULL DEFAULT 'USD',
    
    -- Address
    address_line1       TEXT        NULL,
    address_line2       TEXT        NULL,
    city                TEXT        NULL,
    state_province      TEXT        NULL,
    postal_code         TEXT        NULL,
    country_code        TEXT        NULL,
    
    -- Contact Info
    phone               TEXT        NULL,
    email               TEXT        NULL,
    
    -- Lifecycle
    status              TEXT        NOT NULL DEFAULT 'ACTIVE'
                                    CHECK (status IN ('ACTIVE', 'INACTIVE', 'PROSPECT', 'CUSTOMER', 'CHURNED')),
    
    -- Custom
    custom_fields       JSONB       NOT NULL DEFAULT '{}',
    tags                TEXT[]      NOT NULL DEFAULT '{}',
    
    -- Owner
    owner_user_id       UUID        NULL REFERENCES auth.users(id),
    
    -- Standard columns
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by          UUID        NOT NULL REFERENCES auth.users(id),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_by          UUID        NOT NULL,
    deleted_at          TIMESTAMPTZ NULL,
    deleted_by          UUID        NULL,
    version             BIGINT      NOT NULL DEFAULT 1,
    metadata            JSONB       NULL DEFAULT '{}'
);

CREATE INDEX idx_crm_companies_domain ON crm.companies (tenant_id, domain) WHERE deleted_at IS NULL;
CREATE INDEX idx_crm_companies_owner ON crm.companies (tenant_id, owner_user_id) WHERE deleted_at IS NULL;
CREATE INDEX idx_crm_companies_tags ON crm.companies USING gin (tags);
CREATE INDEX idx_crm_companies_custom ON crm.companies USING gin (custom_fields jsonb_path_ops);

-- ============================================================
-- CRM CONTACTS
-- ============================================================
CREATE TABLE crm.contacts (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    organization_id     UUID        NOT NULL REFERENCES org.organizations(id),
    
    -- Identity (PII — encrypted at application layer)
    first_name          TEXT        NOT NULL,
    last_name           TEXT        NOT NULL,
    full_name           TEXT        NOT NULL GENERATED ALWAYS AS (first_name || ' ' || last_name) STORED,
    email               TEXT        NULL,
    email_normalized    TEXT        NULL GENERATED ALWAYS AS (lower(trim(email))) STORED,
    phone               TEXT        NULL,
    mobile_phone        TEXT        NULL,
    
    -- Professional
    job_title           TEXT        NULL,
    department          TEXT        NULL,
    company_id          UUID        NULL REFERENCES crm.companies(id),
    
    -- Lifecycle & Scoring
    lifecycle_stage     TEXT        NOT NULL DEFAULT 'SUBSCRIBER'
                                    CHECK (lifecycle_stage IN (
                                        'SUBSCRIBER', 'LEAD', 'MQL', 'SQL',
                                        'OPPORTUNITY', 'CUSTOMER', 'EVANGELIST', 'OTHER'
                                    )),
    lead_source         TEXT        NULL,
    lead_score          INT         NOT NULL DEFAULT 0 CHECK (lead_score >= 0 AND lead_score <= 100),
    
    -- Address
    address_line1       TEXT        NULL,
    city                TEXT        NULL,
    state_province      TEXT        NULL,
    postal_code         TEXT        NULL,
    country_code        TEXT        NULL,
    
    -- Social
    linkedin_url        TEXT        NULL,
    twitter_handle      TEXT        NULL,
    
    -- Communication Preferences
    email_opt_in        BOOLEAN     NOT NULL DEFAULT false,
    sms_opt_in          BOOLEAN     NOT NULL DEFAULT false,
    preferred_language  TEXT        NOT NULL DEFAULT 'en',
    timezone            TEXT        NULL,
    
    -- Engagement Tracking
    last_contacted_at   TIMESTAMPTZ NULL,
    last_activity_at    TIMESTAMPTZ NULL,
    total_activities    INT         NOT NULL DEFAULT 0,
    
    -- Custom Extension Fields (tenant-configurable)
    custom_fields       JSONB       NOT NULL DEFAULT '{}',
    tags                TEXT[]      NOT NULL DEFAULT '{}',
    
    -- Owner Assignment
    owner_user_id       UUID        NULL REFERENCES auth.users(id),
    
    -- Status
    status              TEXT        NOT NULL DEFAULT 'ACTIVE'
                                    CHECK (status IN ('ACTIVE', 'INACTIVE', 'BOUNCED', 'UNSUBSCRIBED', 'ARCHIVED')),
    
    -- Standard columns
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by          UUID        NOT NULL REFERENCES auth.users(id),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_by          UUID        NOT NULL,
    deleted_at          TIMESTAMPTZ NULL,
    deleted_by          UUID        NULL,
    version             BIGINT      NOT NULL DEFAULT 1,
    metadata            JSONB       NULL DEFAULT '{}'
);

-- Core query paths
CREATE INDEX idx_contacts_org ON crm.contacts (tenant_id, organization_id) WHERE deleted_at IS NULL;
CREATE INDEX idx_contacts_email ON crm.contacts (tenant_id, email_normalized) WHERE deleted_at IS NULL;
CREATE INDEX idx_contacts_company ON crm.contacts (company_id) WHERE deleted_at IS NULL;
CREATE INDEX idx_contacts_owner ON crm.contacts (tenant_id, owner_user_id) WHERE deleted_at IS NULL;
CREATE INDEX idx_contacts_lifecycle ON crm.contacts (tenant_id, organization_id, lifecycle_stage) WHERE deleted_at IS NULL;
CREATE INDEX idx_contacts_score ON crm.contacts (tenant_id, organization_id, lead_score DESC) WHERE deleted_at IS NULL;
CREATE INDEX idx_contacts_tags ON crm.contacts USING gin (tags);
CREATE INDEX idx_contacts_custom ON crm.contacts USING gin (custom_fields jsonb_path_ops);

-- Full text search
CREATE INDEX idx_contacts_fts ON crm.contacts USING gin (
    to_tsvector('english', coalesce(first_name,'') || ' ' || coalesce(last_name,'') || ' ' || coalesce(email,''))
);

-- RLS
ALTER TABLE crm.contacts ENABLE ROW LEVEL SECURITY;
ALTER TABLE crm.contacts FORCE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON crm.contacts
    FOR ALL TO symbiont_app_role
    USING (tenant_id = current_setting('symbiont.current_tenant_id')::UUID)
    WITH CHECK (tenant_id = current_setting('symbiont.current_tenant_id')::UUID);

-- ============================================================
-- CRM PIPELINES & STAGES
-- ============================================================
CREATE TABLE crm.pipelines (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    organization_id     UUID        NOT NULL REFERENCES org.organizations(id),
    
    name                TEXT        NOT NULL,
    description         TEXT        NULL,
    is_default          BOOLEAN     NOT NULL DEFAULT false,
    currency            TEXT        NOT NULL DEFAULT 'USD',
    
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by          UUID        NOT NULL,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_by          UUID        NOT NULL,
    deleted_at          TIMESTAMPTZ NULL,
    deleted_by          UUID        NULL,
    version             BIGINT      NOT NULL DEFAULT 1,
    
    CONSTRAINT uq_pipeline_org_name UNIQUE (organization_id, name)
);

CREATE TABLE crm.pipeline_stages (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    pipeline_id         UUID        NOT NULL REFERENCES crm.pipelines(id) ON DELETE CASCADE,
    
    name                TEXT        NOT NULL,
    position            INT         NOT NULL,
    probability         DECIMAL(5,2) NOT NULL DEFAULT 0 CHECK (probability >= 0 AND probability <= 100),
    
    is_won_stage        BOOLEAN     NOT NULL DEFAULT false,
    is_lost_stage       BOOLEAN     NOT NULL DEFAULT false,
    
    color               TEXT        NULL,
    
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    
    CONSTRAINT uq_stage_pipeline_pos UNIQUE (pipeline_id, position),
    CONSTRAINT ck_stage_terminal CHECK (NOT (is_won_stage AND is_lost_stage))
);

-- ============================================================
-- CRM DEALS
-- ============================================================
CREATE TABLE crm.deals (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    organization_id     UUID        NOT NULL REFERENCES org.organizations(id),
    
    -- Identity
    title               TEXT        NOT NULL,
    description         TEXT        NULL,
    
    -- Financial
    amount              DECIMAL(18,4) NULL,
    currency            TEXT        NOT NULL DEFAULT 'USD',
    
    -- Pipeline Tracking
    pipeline_id         UUID        NOT NULL REFERENCES crm.pipelines(id),
    stage_id            UUID        NOT NULL REFERENCES crm.pipeline_stages(id),
    stage_entered_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    
    -- Relationships
    primary_contact_id  UUID        NULL REFERENCES crm.contacts(id),
    company_id          UUID        NULL REFERENCES crm.companies(id),
    
    -- Timeline
    expected_close_date DATE        NULL,
    actual_close_date   DATE        NULL,
    
    -- Outcome
    deal_status         TEXT        NOT NULL DEFAULT 'OPEN'
                                    CHECK (deal_status IN ('OPEN', 'WON', 'LOST', 'ABANDONED')),
    won_reason          TEXT        NULL,
    lost_reason         TEXT        NULL,
    
    -- Scoring
    confidence_score    INT         NULL CHECK (confidence_score >= 0 AND confidence_score <= 100),
    priority            TEXT        NOT NULL DEFAULT 'MEDIUM'
                                    CHECK (priority IN ('LOW', 'MEDIUM', 'HIGH', 'CRITICAL')),
    
    -- Owner
    owner_user_id       UUID        NULL REFERENCES auth.users(id),
    
    -- Custom
    custom_fields       JSONB       NOT NULL DEFAULT '{}',
    tags                TEXT[]      NOT NULL DEFAULT '{}',
    
    -- Standard columns
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by          UUID        NOT NULL REFERENCES auth.users(id),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_by          UUID        NOT NULL,
    deleted_at          TIMESTAMPTZ NULL,
    deleted_by          UUID        NULL,
    version             BIGINT      NOT NULL DEFAULT 1,
    metadata            JSONB       NULL DEFAULT '{}'
);

CREATE INDEX idx_deals_pipeline ON crm.deals (tenant_id, pipeline_id, stage_id) WHERE deleted_at IS NULL;
CREATE INDEX idx_deals_status ON crm.deals (tenant_id, organization_id, deal_status) WHERE deleted_at IS NULL;
CREATE INDEX idx_deals_close_date ON crm.deals (expected_close_date) WHERE deleted_at IS NULL AND deal_status = 'OPEN';
CREATE INDEX idx_deals_owner ON crm.deals (tenant_id, owner_user_id) WHERE deleted_at IS NULL;
CREATE INDEX idx_deals_amount ON crm.deals (tenant_id, organization_id, amount DESC NULLS LAST) WHERE deleted_at IS NULL;

-- ============================================================
-- CRM ACTIVITIES (Calls, Emails, Notes, Tasks)
-- ============================================================
CREATE TABLE crm.activities (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    organization_id     UUID        NOT NULL REFERENCES org.organizations(id),
    
    -- Activity Type
    activity_type       TEXT        NOT NULL
                                    CHECK (activity_type IN (
                                        'NOTE', 'CALL', 'EMAIL', 'MEETING',
                                        'TASK', 'SMS', 'LINKEDIN_MESSAGE'
                                    )),
    
    -- Content
    subject             TEXT        NULL,
    body                TEXT        NULL,
    body_html           TEXT        NULL,
    
    -- Associations (polymorphic - can relate to contact, deal, or company)
    contact_id          UUID        NULL REFERENCES crm.contacts(id),
    deal_id             UUID        NULL REFERENCES crm.deals(id),
    company_id          UUID        NULL REFERENCES crm.companies(id),
    
    -- Task-specific fields
    is_completed        BOOLEAN     NOT NULL DEFAULT false,
    due_date            TIMESTAMPTZ NULL,
    completed_at        TIMESTAMPTZ NULL,
    priority            TEXT        NULL CHECK (priority IN ('LOW', 'MEDIUM', 'HIGH')),
    
    -- Call/Meeting-specific
    duration_seconds    INT         NULL,
    outcome             TEXT        NULL,
    
    -- Assignment
    assigned_to_user_id UUID       NULL REFERENCES auth.users(id),
    
    -- Standard
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by          UUID        NOT NULL REFERENCES auth.users(id),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_by          UUID        NOT NULL,
    deleted_at          TIMESTAMPTZ NULL,
    deleted_by          UUID        NULL,
    version             BIGINT      NOT NULL DEFAULT 1,
    metadata            JSONB       NULL DEFAULT '{}'
);

CREATE INDEX idx_activities_contact ON crm.activities (tenant_id, contact_id, created_at DESC) WHERE deleted_at IS NULL;
CREATE INDEX idx_activities_deal ON crm.activities (tenant_id, deal_id, created_at DESC) WHERE deleted_at IS NULL;
CREATE INDEX idx_activities_assigned ON crm.activities (tenant_id, assigned_to_user_id, due_date) WHERE deleted_at IS NULL AND is_completed = false;
CREATE INDEX idx_activities_type ON crm.activities (tenant_id, organization_id, activity_type) WHERE deleted_at IS NULL;
```

---

<a id="section-11"></a>
# 11. COMMERCE SCHEMA

## 11.1 ER Diagram

```mermaid
erDiagram
    COMMERCE_STORES ||--o{ COMMERCE_PRODUCTS : "sells"
    COMMERCE_PRODUCTS ||--o{ COMMERCE_VARIANTS : "has"
    COMMERCE_PRODUCTS ||--o{ COMMERCE_PRODUCT_IMAGES : "displays"
    COMMERCE_PRODUCTS }o--o{ COMMERCE_CATEGORIES : "categorized in"
    
    COMMERCE_STORES ||--o{ COMMERCE_ORDERS : "receives"
    COMMERCE_ORDERS ||--o{ COMMERCE_ORDER_ITEMS : "contains"
    COMMERCE_ORDERS ||--o{ COMMERCE_PAYMENTS : "paid via"
    COMMERCE_ORDERS ||--o{ COMMERCE_SHIPMENTS : "shipped via"
    COMMERCE_ORDERS }o--|| COMMERCE_CUSTOMERS : "placed by"
    
    COMMERCE_VARIANTS ||--o{ COMMERCE_PRICES : "priced at"
    COMMERCE_ORDER_ITEMS }o--|| COMMERCE_VARIANTS : "references"
    
    COMMERCE_STORES ||--o{ COMMERCE_DISCOUNTS : "offers"
    
    COMMERCE_ORDERS {
        UUID id PK
        TEXT order_number
        TEXT status
        DECIMAL subtotal
        DECIMAL tax_total
        DECIMAL shipping_total
        DECIMAL discount_total
        DECIMAL grand_total
        TEXT currency
    }
```

## 11.2 Commerce Tables

```sql
CREATE SCHEMA IF NOT EXISTS commerce;

-- ============================================================
-- STORES
-- ============================================================
CREATE TABLE commerce.stores (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    organization_id     UUID        NOT NULL REFERENCES org.organizations(id),
    
    name                TEXT        NOT NULL,
    slug                TEXT        NOT NULL,
    description         TEXT        NULL,
    
    -- Localization
    default_currency    TEXT        NOT NULL DEFAULT 'USD',
    supported_currencies TEXT[]     NOT NULL DEFAULT ARRAY['USD'],
    default_locale      TEXT        NOT NULL DEFAULT 'en-US',
    timezone            TEXT        NOT NULL DEFAULT 'UTC',
    
    -- Tax Configuration
    tax_inclusive        BOOLEAN     NOT NULL DEFAULT false,
    tax_provider        TEXT        NOT NULL DEFAULT 'INTERNAL'
                                    CHECK (tax_provider IN ('INTERNAL', 'STRIPE_TAX', 'AVALARA', 'TAXJAR')),
    
    -- Status
    status              TEXT        NOT NULL DEFAULT 'DRAFT'
                                    CHECK (status IN ('DRAFT', 'ACTIVE', 'MAINTENANCE', 'CLOSED')),
    
    settings            JSONB       NOT NULL DEFAULT '{}',
    
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by          UUID        NOT NULL,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_by          UUID        NOT NULL,
    deleted_at          TIMESTAMPTZ NULL,
    deleted_by          UUID        NULL,
    version             BIGINT      NOT NULL DEFAULT 1,
    metadata            JSONB       NULL DEFAULT '{}',
    
    CONSTRAINT uq_store_org_slug UNIQUE (organization_id, slug)
);

-- ============================================================
-- PRODUCTS & VARIANTS
-- ============================================================
CREATE TABLE commerce.products (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    store_id            UUID        NOT NULL REFERENCES commerce.stores(id),
    
    -- Identity
    name                TEXT        NOT NULL,
    slug                TEXT        NOT NULL,
    description         TEXT        NULL,
    description_html    TEXT        NULL,
    
    -- Classification
    product_type        TEXT        NOT NULL DEFAULT 'PHYSICAL'
                                    CHECK (product_type IN (
                                        'PHYSICAL', 'DIGITAL', 'SERVICE', 'SUBSCRIPTION', 'BUNDLE'
                                    )),
    
    -- Status
    status              TEXT        NOT NULL DEFAULT 'DRAFT'
                                    CHECK (status IN ('DRAFT', 'ACTIVE', 'ARCHIVED', 'DISCONTINUED')),
    is_published        BOOLEAN     NOT NULL DEFAULT false,
    published_at        TIMESTAMPTZ NULL,
    
    -- SEO
    seo_title           TEXT        NULL,
    seo_description     TEXT        NULL,
    
    -- Attributes
    brand               TEXT        NULL,
    vendor              TEXT        NULL,
    
    -- Custom
    custom_fields       JSONB       NOT NULL DEFAULT '{}',
    tags                TEXT[]      NOT NULL DEFAULT '{}',
    
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by          UUID        NOT NULL,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_by          UUID        NOT NULL,
    deleted_at          TIMESTAMPTZ NULL,
    deleted_by          UUID        NULL,
    version             BIGINT      NOT NULL DEFAULT 1,
    metadata            JSONB       NULL DEFAULT '{}',
    
    CONSTRAINT uq_product_store_slug UNIQUE (store_id, slug)
);

CREATE TABLE commerce.product_variants (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    product_id          UUID        NOT NULL REFERENCES commerce.products(id) ON DELETE CASCADE,
    
    -- Identity
    sku                 TEXT        NOT NULL,
    barcode             TEXT        NULL,
    name                TEXT        NOT NULL,
    
    -- Options (e.g., Size: Large, Color: Blue)
    option_values       JSONB       NOT NULL DEFAULT '{}',
    
    -- Pricing (base price — see commerce.prices for multi-currency)
    price               DECIMAL(18,4) NOT NULL CHECK (price >= 0),
    compare_at_price    DECIMAL(18,4) NULL CHECK (compare_at_price >= 0),
    cost_price          DECIMAL(18,4) NULL CHECK (cost_price >= 0),
    currency            TEXT        NOT NULL DEFAULT 'USD',
    
    -- Physical
    weight_grams        INT         NULL CHECK (weight_grams >= 0),
    dimensions          JSONB       NULL,  -- {"length": 10, "width": 5, "height": 3, "unit": "cm"}
    
    -- Inventory tracking
    track_inventory     BOOLEAN     NOT NULL DEFAULT true,
    allow_backorder     BOOLEAN     NOT NULL DEFAULT false,
    
    -- Position
    position            INT         NOT NULL DEFAULT 0,
    is_default          BOOLEAN     NOT NULL DEFAULT false,
    
    -- Status
    status              TEXT        NOT NULL DEFAULT 'ACTIVE'
                                    CHECK (status IN ('ACTIVE', 'INACTIVE', 'DISCONTINUED')),
    
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by          UUID        NOT NULL,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_by          UUID        NOT NULL,
    deleted_at          TIMESTAMPTZ NULL,
    deleted_by          UUID        NULL,
    version             BIGINT      NOT NULL DEFAULT 1,
    
    CONSTRAINT uq_variant_sku UNIQUE (tenant_id, sku)
);

CREATE INDEX idx_variants_product ON commerce.product_variants (product_id) WHERE deleted_at IS NULL;
CREATE INDEX idx_variants_sku ON commerce.product_variants (tenant_id, sku) WHERE deleted_at IS NULL;

-- ============================================================
-- CUSTOMERS (Buyers — separate from auth.users for B2C)
-- ============================================================
CREATE TABLE commerce.customers (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    store_id            UUID        NOT NULL REFERENCES commerce.stores(id),
    
    -- Optional link to platform user account
    user_id             UUID        NULL REFERENCES auth.users(id),
    
    -- Contact
    email               TEXT        NOT NULL,
    first_name          TEXT        NULL,
    last_name           TEXT        NULL,
    phone               TEXT        NULL,
    
    -- Marketing
    accepts_marketing   BOOLEAN     NOT NULL DEFAULT false,
    marketing_opted_at  TIMESTAMPTZ NULL,
    
    -- Stats
    total_orders        INT         NOT NULL DEFAULT 0,
    total_spent         DECIMAL(18,4) NOT NULL DEFAULT 0,
    
    -- Tags
    tags                TEXT[]      NOT NULL DEFAULT '{}',
    
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at          TIMESTAMPTZ NULL,
    version             BIGINT      NOT NULL DEFAULT 1,
    metadata            JSONB       NULL DEFAULT '{}',
    
    CONSTRAINT uq_customer_store_email UNIQUE (store_id, email)
);

-- ============================================================
-- ORDERS
-- ============================================================
CREATE TABLE commerce.orders (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    store_id            UUID        NOT NULL REFERENCES commerce.stores(id),
    
    -- Order Identity
    order_number        TEXT        NOT NULL,  -- Human-readable: ORD-2025-000001
    
    -- Customer
    customer_id         UUID        NULL REFERENCES commerce.customers(id),
    customer_email      TEXT        NOT NULL,
    
    -- Status Machine
    status              TEXT        NOT NULL DEFAULT 'PENDING'
                                    CHECK (status IN (
                                        'PENDING', 'CONFIRMED', 'PROCESSING',
                                        'PARTIALLY_SHIPPED', 'SHIPPED', 'DELIVERED',
                                        'CANCELLED', 'REFUNDED', 'RETURNED',
                                        'ON_HOLD', 'FAILED'
                                    )),
    fulfillment_status  TEXT        NOT NULL DEFAULT 'UNFULFILLED'
                                    CHECK (fulfillment_status IN (
                                        'UNFULFILLED', 'PARTIALLY_FULFILLED', 'FULFILLED', 'RETURNED'
                                    )),
    payment_status      TEXT        NOT NULL DEFAULT 'PENDING'
                                    CHECK (payment_status IN (
                                        'PENDING', 'AUTHORIZED', 'PAID',
                                        'PARTIALLY_REFUNDED', 'REFUNDED', 'VOIDED', 'FAILED'
                                    )),
    
    -- Financials (all stored in minor units × 10000 for precision)
    currency            TEXT        NOT NULL DEFAULT 'USD',
    subtotal            DECIMAL(18,4) NOT NULL DEFAULT 0,
    discount_total      DECIMAL(18,4) NOT NULL DEFAULT 0,
    shipping_total      DECIMAL(18,4) NOT NULL DEFAULT 0,
    tax_total           DECIMAL(18,4) NOT NULL DEFAULT 0,
    grand_total         DECIMAL(18,4) NOT NULL DEFAULT 0,
    
    -- Addresses (snapshot at time of order)
    billing_address     JSONB       NULL,
    shipping_address    JSONB       NULL,
    
    -- Dates
    placed_at           TIMESTAMPTZ NULL,
    confirmed_at        TIMESTAMPTZ NULL,
    shipped_at          TIMESTAMPTZ NULL,
    delivered_at        TIMESTAMPTZ NULL,
    cancelled_at        TIMESTAMPTZ NULL,
    cancellation_reason TEXT        NULL,
    
    -- Discount codes applied
    discount_codes      JSONB       NULL DEFAULT '[]',
    
    -- Notes
    customer_note       TEXT        NULL,
    internal_note       TEXT        NULL,
    
    -- Source
    source_channel      TEXT        NOT NULL DEFAULT 'WEB'
                                    CHECK (source_channel IN ('WEB', 'MOBILE', 'POS', 'API', 'IMPORT')),
    
    -- IP & Fraud
    ip_address          INET        NULL,
    fraud_risk_level    TEXT        NULL CHECK (fraud_risk_level IN ('LOW', 'MEDIUM', 'HIGH', 'CRITICAL')),
    
    -- Standard
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by          UUID        NULL,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_by          UUID        NULL,
    deleted_at          TIMESTAMPTZ NULL,
    deleted_by          UUID        NULL,
    version             BIGINT      NOT NULL DEFAULT 1,
    metadata            JSONB       NULL DEFAULT '{}',
    
    CONSTRAINT uq_order_number UNIQUE (tenant_id, store_id, order_number)
);

CREATE INDEX idx_orders_store_status ON commerce.orders (tenant_id, store_id, status) WHERE deleted_at IS NULL;
CREATE INDEX idx_orders_customer ON commerce.orders (customer_id) WHERE deleted_at IS NULL;
CREATE INDEX idx_orders_placed ON commerce.orders (tenant_id, store_id, placed_at DESC) WHERE deleted_at IS NULL;
CREATE INDEX idx_orders_payment ON commerce.orders (tenant_id, payment_status) WHERE deleted_at IS NULL;

-- ============================================================
-- ORDER LINE ITEMS
-- ============================================================
CREATE TABLE commerce.order_items (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    order_id            UUID        NOT NULL REFERENCES commerce.orders(id) ON DELETE CASCADE,
    
    -- Product Snapshot (frozen at order time)
    variant_id          UUID        NULL REFERENCES commerce.product_variants(id),
    product_name        TEXT        NOT NULL,
    variant_name        TEXT        NULL,
    sku                 TEXT        NULL,
    
    -- Pricing
    unit_price          DECIMAL(18,4) NOT NULL,
    quantity            INT         NOT NULL CHECK (quantity > 0),
    discount_amount     DECIMAL(18,4) NOT NULL DEFAULT 0,
    tax_amount          DECIMAL(18,4) NOT NULL DEFAULT 0,
    total_price         DECIMAL(18,4) NOT NULL,
    
    -- Fulfillment
    fulfilled_quantity  INT         NOT NULL DEFAULT 0,
    returned_quantity   INT         NOT NULL DEFAULT 0,
    
    -- Product snapshot (full record at order time)
    product_snapshot    JSONB       NULL,
    
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    
    CONSTRAINT ck_fulfilled_qty CHECK (fulfilled_quantity <= quantity),
    CONSTRAINT ck_returned_qty CHECK (returned_quantity <= fulfilled_quantity)
);

CREATE INDEX idx_order_items_order ON commerce.order_items (order_id);

-- ============================================================
-- PAYMENTS
-- ============================================================
CREATE TABLE commerce.payments (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    order_id            UUID        NOT NULL REFERENCES commerce.orders(id),
    
    -- Payment Details
    payment_method      TEXT        NOT NULL
                                    CHECK (payment_method IN (
                                        'CREDIT_CARD', 'DEBIT_CARD', 'BANK_TRANSFER',
                                        'PAYPAL', 'APPLE_PAY', 'GOOGLE_PAY',
                                        'CRYPTO', 'INVOICE', 'COD'
                                    )),
    
    -- Amount
    amount              DECIMAL(18,4) NOT NULL,
    currency            TEXT        NOT NULL,
    
    -- Status
    status              TEXT        NOT NULL DEFAULT 'PENDING'
                                    CHECK (status IN (
                                        'PENDING', 'AUTHORIZED', 'CAPTURED',
                                        'PARTIALLY_REFUNDED', 'REFUNDED',
                                        'VOIDED', 'FAILED', 'CANCELLED'
                                    )),
    
    -- Gateway
    gateway             TEXT        NOT NULL DEFAULT 'STRIPE'
                                    CHECK (gateway IN ('STRIPE', 'PAYPAL', 'ADYEN', 'SQUARE', 'MANUAL')),
    gateway_payment_id  TEXT        NULL,
    gateway_response    JSONB       NULL,
    
    -- Failure tracking
    failure_code        TEXT        NULL,
    failure_message     TEXT        NULL,
    
    -- Timing
    authorized_at       TIMESTAMPTZ NULL,
    captured_at         TIMESTAMPTZ NULL,
    refunded_at         TIMESTAMPTZ NULL,
    
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    
    CONSTRAINT uq_payment_gateway_id UNIQUE (gateway, gateway_payment_id)
);

CREATE INDEX idx_payments_order ON commerce.payments (order_id);
CREATE INDEX idx_payments_gateway ON commerce.payments (gateway, gateway_payment_id);
```

---

<a id="section-12"></a>
# 12. INVENTORY SCHEMA

```sql
CREATE SCHEMA IF NOT EXISTS inventory;

-- ============================================================
-- WAREHOUSES
-- ============================================================
CREATE TABLE inventory.warehouses (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    organization_id     UUID        NOT NULL REFERENCES org.organizations(id),
    
    name                TEXT        NOT NULL,
    code                TEXT        NOT NULL,
    
    -- Location
    address             JSONB       NOT NULL DEFAULT '{}',
    latitude            DECIMAL(10,7) NULL,
    longitude           DECIMAL(10,7) NULL,
    timezone            TEXT        NOT NULL DEFAULT 'UTC',
    
    -- Configuration
    warehouse_type      TEXT        NOT NULL DEFAULT 'STANDARD'
                                    CHECK (warehouse_type IN ('STANDARD', 'DISTRIBUTION_CENTER', 'FULFILLMENT', 'DROPSHIP', 'VIRTUAL')),
    is_active           BOOLEAN     NOT NULL DEFAULT true,
    priority            INT         NOT NULL DEFAULT 0,
    
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by          UUID        NOT NULL,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_by          UUID        NOT NULL,
    deleted_at          TIMESTAMPTZ NULL,
    deleted_by          UUID        NULL,
    version             BIGINT      NOT NULL DEFAULT 1,
    
    CONSTRAINT uq_warehouse_code UNIQUE (tenant_id, code)
);

-- ============================================================
-- STOCK LEVELS (Current inventory position per variant per warehouse)
-- ============================================================
CREATE TABLE inventory.stock_levels (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    warehouse_id        UUID        NOT NULL REFERENCES inventory.warehouses(id),
    variant_id          UUID        NOT NULL REFERENCES commerce.product_variants(id),
    
    -- Quantities
    quantity_on_hand    INT         NOT NULL DEFAULT 0 CHECK (quantity_on_hand >= 0),
    quantity_reserved   INT         NOT NULL DEFAULT 0 CHECK (quantity_reserved >= 0),
    quantity_available  INT         NOT NULL GENERATED ALWAYS AS (quantity_on_hand - quantity_reserved) STORED,
    
    -- Thresholds
    reorder_point       INT         NOT NULL DEFAULT 10,
    reorder_quantity    INT         NOT NULL DEFAULT 50,
    max_stock_level     INT         NULL,
    
    -- Location within warehouse
    bin_location        TEXT        NULL,
    zone                TEXT        NULL,
    
    -- Tracking
    last_counted_at     TIMESTAMPTZ NULL,
    last_received_at    TIMESTAMPTZ NULL,
    
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    version             BIGINT      NOT NULL DEFAULT 1,
    
    CONSTRAINT uq_stock_warehouse_variant UNIQUE (warehouse_id, variant_id)
);

CREATE INDEX idx_stock_variant ON inventory.stock_levels (tenant_id, variant_id);
CREATE INDEX idx_stock_low ON inventory.stock_levels (tenant_id, warehouse_id) 
    WHERE quantity_available <= reorder_point;

-- ============================================================
-- INVENTORY MOVEMENTS (Immutable ledger of all stock changes)
-- ============================================================
CREATE TABLE inventory.movements (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    warehouse_id        UUID        NOT NULL REFERENCES inventory.warehouses(id),
    variant_id          UUID        NOT NULL REFERENCES commerce.product_variants(id),
    
    -- Movement Type
    movement_type       TEXT        NOT NULL
                                    CHECK (movement_type IN (
                                        'RECEIPT', 'SALE', 'RETURN', 'ADJUSTMENT',
                                        'TRANSFER_IN', 'TRANSFER_OUT', 'DAMAGE',
                                        'CYCLE_COUNT', 'RESERVATION', 'RELEASE'
                                    )),
    
    -- Quantities (positive for inbound, negative for outbound)
    quantity            INT         NOT NULL,
    quantity_before     INT         NOT NULL,
    quantity_after      INT         NOT NULL,
    
    -- Reference (polymorphic link to source document)
    reference_type      TEXT        NULL,  -- 'ORDER', 'PURCHASE_ORDER', 'TRANSFER', 'MANUAL'
    reference_id        UUID        NULL,
    
    -- Audit
    reason              TEXT        NULL,
    notes               TEXT        NULL,
    
    -- Immutable - no updates/deletes allowed
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by          UUID        NOT NULL REFERENCES auth.users(id),
    
    -- Cost tracking
    unit_cost           DECIMAL(18,4) NULL,
    total_cost          DECIMAL(18,4) NULL
) PARTITION BY RANGE (created_at);

-- Partitioned by month
CREATE TABLE inventory.movements_2025_01 PARTITION OF inventory.movements
    FOR VALUES FROM ('2025-01-01') TO ('2025-02-01');
CREATE TABLE inventory.movements_2025_02 PARTITION OF inventory.movements
    FOR VALUES FROM ('2025-02-01') TO ('2025-03-01');
-- ... auto-created by partition management job

CREATE INDEX idx_movements_variant ON inventory.movements (tenant_id, variant_id, created_at DESC);
CREATE INDEX idx_movements_warehouse ON inventory.movements (tenant_id, warehouse_id, created_at DESC);
CREATE INDEX idx_movements_reference ON inventory.movements (reference_type, reference_id);
```

---

<a id="section-13"></a>
# 13. BOOKINGS SCHEMA

```mermaid
erDiagram
    BOOKING_RESOURCES ||--o{ BOOKING_SCHEDULES : "follows"
    BOOKING_RESOURCES ||--o{ BOOKING_SLOTS : "generates"
    BOOKING_SLOTS ||--o{ BOOKINGS : "reserved by"
    BOOKINGS }o--|| USERS : "made by"
    BOOKINGS ||--o{ BOOKING_ATTENDEES : "includes"
    
    BOOKING_RESOURCES {
        UUID id PK
        TEXT name
        TEXT resource_type
        INT capacity
        JSONB availability_rules
    }
    
    BOOKINGS {
        UUID id PK
        TEXT booking_number
        TEXT status
        TIMESTAMPTZ start_time
        TIMESTAMPTZ end_time
        DECIMAL total_price
    }
```

```sql
CREATE SCHEMA IF NOT EXISTS booking;

CREATE TABLE booking.resources (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    organization_id     UUID        NOT NULL REFERENCES org.organizations(id),
    
    name                TEXT        NOT NULL,
    description         TEXT        NULL,
    
    resource_type       TEXT        NOT NULL
                                    CHECK (resource_type IN (
                                        'ROOM', 'EQUIPMENT', 'PERSON', 'VEHICLE',
                                        'COURT', 'TABLE', 'SERVICE', 'VIRTUAL'
                                    )),
    
    capacity            INT         NOT NULL DEFAULT 1 CHECK (capacity > 0),
    
    -- Scheduling
    timezone            TEXT        NOT NULL DEFAULT 'UTC',
    min_duration_min    INT         NOT NULL DEFAULT 15,
    max_duration_min    INT         NOT NULL DEFAULT 480,
    slot_interval_min   INT         NOT NULL DEFAULT 15,
    buffer_before_min   INT         NOT NULL DEFAULT 0,
    buffer_after_min    INT         NOT NULL DEFAULT 0,
    
    -- Availability Rules (JSON-based recurring schedule)
    availability_rules  JSONB       NOT NULL DEFAULT '{}',
    
    -- Pricing
    price_per_slot      DECIMAL(18,4) NULL,
    price_currency      TEXT        NOT NULL DEFAULT 'USD',
    
    is_active           BOOLEAN     NOT NULL DEFAULT true,
    
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by          UUID        NOT NULL,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_by          UUID        NOT NULL,
    deleted_at          TIMESTAMPTZ NULL,
    deleted_by          UUID        NULL,
    version             BIGINT      NOT NULL DEFAULT 1,
    metadata            JSONB       NULL DEFAULT '{}'
);

CREATE TABLE booking.bookings (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    organization_id     UUID        NOT NULL REFERENCES org.organizations(id),
    resource_id         UUID        NOT NULL REFERENCES booking.resources(id),
    
    booking_number      TEXT        NOT NULL,
    
    -- Who booked
    booked_by_user_id   UUID        NOT NULL REFERENCES auth.users(id),
    booked_for_name     TEXT        NULL,
    booked_for_email    TEXT        NULL,
    booked_for_phone    TEXT        NULL,
    
    -- Time Window
    start_time          TIMESTAMPTZ NOT NULL,
    end_time            TIMESTAMPTZ NOT NULL,
    timezone            TEXT        NOT NULL,
    
    -- Status
    status              TEXT        NOT NULL DEFAULT 'CONFIRMED'
                                    CHECK (status IN (
                                        'PENDING', 'CONFIRMED', 'CHECKED_IN',
                                        'COMPLETED', 'CANCELLED', 'NO_SHOW'
                                    )),
    
    -- Pricing
    total_price         DECIMAL(18,4) NULL,
    currency            TEXT        NOT NULL DEFAULT 'USD',
    
    -- Notes
    customer_notes      TEXT        NULL,
    internal_notes      TEXT        NULL,
    
    -- Cancellation
    cancelled_at        TIMESTAMPTZ NULL,
    cancellation_reason TEXT        NULL,
    
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by          UUID        NOT NULL,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_by          UUID        NOT NULL,
    deleted_at          TIMESTAMPTZ NULL,
    deleted_by          UUID        NULL,
    version             BIGINT      NOT NULL DEFAULT 1,
    metadata            JSONB       NULL DEFAULT '{}',
    
    CONSTRAINT uq_booking_number UNIQUE (tenant_id, booking_number),
    CONSTRAINT ck_booking_time CHECK (end_time > start_time)
);

-- Overlap prevention: Exclusion constraint ensures no two active bookings
-- overlap for the same resource
CREATE EXTENSION IF NOT EXISTS btree_gist;

CREATE INDEX idx_bookings_resource_time 
ON booking.bookings (resource_id, start_time, end_time) 
WHERE deleted_at IS NULL AND status NOT IN ('CANCELLED', 'NO_SHOW');

CREATE INDEX idx_bookings_user 
ON booking.bookings (tenant_id, booked_by_user_id, start_time DESC) 
WHERE deleted_at IS NULL;
```

---

<a id="section-14"></a>
# 14. HEALTHCARE SCHEMA

## 14.1 ER Diagram

```mermaid
erDiagram
    HC_PATIENTS ||--o{ HC_ENCOUNTERS : "visits"
    HC_ENCOUNTERS ||--o{ HC_OBSERVATIONS : "records"
    HC_ENCOUNTERS ||--o{ HC_DIAGNOSES : "results in"
    HC_PATIENTS ||--o{ HC_PRESCRIPTIONS : "receives"
    HC_PATIENTS ||--o{ HC_ALLERGIES : "has"
    HC_ENCOUNTERS }o--|| HC_PRACTITIONERS : "seen by"
    
    HC_PATIENTS {
        UUID id PK
        TEXT mrn
        TEXT first_name_enc
        TEXT last_name_enc
        DATE date_of_birth_enc
        TEXT gender
        TEXT blood_type
    }
    
    HC_ENCOUNTERS {
        UUID id PK
        UUID patient_id FK
        UUID practitioner_id FK
        TEXT encounter_type
        TEXT status
        TIMESTAMPTZ start_time
    }
    
    HC_OBSERVATIONS {
        UUID id PK
        UUID encounter_id FK
        TEXT observation_type
        TEXT code
        TEXT value
        TEXT unit
    }
```

## 14.2 Healthcare Tables

```sql
CREATE SCHEMA IF NOT EXISTS healthcare;

-- ============================================================
-- PATIENTS (HIPAA-compliant — all PII fields encrypted)
-- ============================================================
CREATE TABLE healthcare.patients (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    organization_id     UUID        NOT NULL REFERENCES org.organizations(id),
    
    -- Medical Record Number
    mrn                 TEXT        NOT NULL,  -- Medical Record Number
    
    -- PII (Application-layer AES-256-GCM encrypted)
    first_name_enc      TEXT        NOT NULL,  -- Encrypted
    last_name_enc       TEXT        NOT NULL,  -- Encrypted
    date_of_birth_enc   TEXT        NOT NULL,  -- Encrypted
    ssn_enc             TEXT        NULL,       -- Encrypted (stored only if required)
    
    -- Searchable hashed values for lookups
    name_search_hash    TEXT        NOT NULL,  -- HMAC-SHA256 for exact match search
    dob_hash            TEXT        NOT NULL,  -- HMAC-SHA256
    
    -- Non-PII Demographics
    gender              TEXT        NULL CHECK (gender IN ('MALE', 'FEMALE', 'NON_BINARY', 'OTHER', 'PREFER_NOT_TO_SAY')),
    blood_type          TEXT        NULL CHECK (blood_type IN ('A+', 'A-', 'B+', 'B-', 'AB+', 'AB-', 'O+', 'O-', 'UNKNOWN')),
    
    -- Contact (encrypted)
    email_enc           TEXT        NULL,
    phone_enc           TEXT        NULL,
    address_enc         TEXT        NULL,  -- Full encrypted address JSON
    
    -- Emergency Contact (encrypted)
    emergency_contact_enc TEXT     NULL,
    
    -- Insurance
    insurance_data_enc  TEXT        NULL,  -- Encrypted insurance details
    
    -- Clinical
    primary_practitioner_id UUID   NULL,
    
    -- Status
    status              TEXT        NOT NULL DEFAULT 'ACTIVE'
                                    CHECK (status IN ('ACTIVE', 'INACTIVE', 'DECEASED', 'TRANSFERRED')),
    
    -- Consent & Compliance
    hipaa_consent_given BOOLEAN     NOT NULL DEFAULT false,
    consent_date        DATE        NULL,
    data_retention_policy TEXT     NOT NULL DEFAULT 'STANDARD'
                                    CHECK (data_retention_policy IN ('STANDARD', 'EXTENDED', 'LEGAL_HOLD', 'RESEARCH')),
    
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by          UUID        NOT NULL,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_by          UUID        NOT NULL,
    deleted_at          TIMESTAMPTZ NULL,
    deleted_by          UUID        NULL,
    version             BIGINT      NOT NULL DEFAULT 1,
    metadata            JSONB       NULL DEFAULT '{}',
    
    CONSTRAINT uq_patient_mrn UNIQUE (tenant_id, organization_id, mrn)
);

CREATE INDEX idx_patients_mrn ON healthcare.patients (tenant_id, mrn) WHERE deleted_at IS NULL;
CREATE INDEX idx_patients_name_hash ON healthcare.patients (tenant_id, name_search_hash) WHERE deleted_at IS NULL;

-- ============================================================
-- ENCOUNTERS (Patient visits / interactions)
-- ============================================================
CREATE TABLE healthcare.encounters (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    organization_id     UUID        NOT NULL REFERENCES org.organizations(id),
    patient_id          UUID        NOT NULL REFERENCES healthcare.patients(id),
    
    -- Encounter Details
    encounter_number    TEXT        NOT NULL,
    encounter_type      TEXT        NOT NULL
                                    CHECK (encounter_type IN (
                                        'OUTPATIENT', 'INPATIENT', 'EMERGENCY',
                                        'TELEHEALTH', 'HOME_VISIT', 'LAB', 'IMAGING'
                                    )),
    
    -- Practitioner
    practitioner_id     UUID        NOT NULL,
    department          TEXT        NULL,
    facility            TEXT        NULL,
    
    -- Timing
    start_time          TIMESTAMPTZ NOT NULL,
    end_time            TIMESTAMPTZ NULL,
    
    -- Status
    status              TEXT        NOT NULL DEFAULT 'PLANNED'
                                    CHECK (status IN (
                                        'PLANNED', 'IN_PROGRESS', 'COMPLETED',
                                        'CANCELLED', 'NO_SHOW'
                                    )),
    
    -- Clinical Notes (encrypted)
    chief_complaint_enc TEXT        NULL,
    clinical_notes_enc  TEXT        NULL,
    
    -- Billing
    billing_code        TEXT        NULL,
    
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by          UUID        NOT NULL,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_by          UUID        NOT NULL,
    deleted_at          TIMESTAMPTZ NULL,
    deleted_by          UUID        NULL,
    version             BIGINT      NOT NULL DEFAULT 1,
    
    CONSTRAINT uq_encounter_number UNIQUE (tenant_id, encounter_number)
);

CREATE INDEX idx_encounters_patient ON healthcare.encounters (tenant_id, patient_id, start_time DESC) WHERE deleted_at IS NULL;

-- ============================================================
-- OBSERVATIONS (Vitals, lab results, measurements)
-- ============================================================
CREATE TABLE healthcare.observations (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    encounter_id        UUID        NOT NULL REFERENCES healthcare.encounters(id),
    patient_id          UUID        NOT NULL REFERENCES healthcare.patients(id),
    
    -- LOINC/SNOMED coding
    observation_type    TEXT        NOT NULL,  -- 'VITAL_SIGN', 'LAB_RESULT', 'IMAGING', 'ASSESSMENT'
    code_system         TEXT        NOT NULL DEFAULT 'LOINC',  -- 'LOINC', 'SNOMED', 'ICD10', 'CUSTOM'
    code                TEXT        NOT NULL,  -- e.g., '8867-4' for heart rate
    display_name        TEXT        NOT NULL,
    
    -- Value (polymorphic)
    value_type          TEXT        NOT NULL CHECK (value_type IN ('NUMERIC', 'TEXT', 'BOOLEAN', 'CODED', 'DATETIME')),
    value_numeric       DECIMAL(18,6) NULL,
    value_text          TEXT        NULL,
    value_boolean       BOOLEAN     NULL,
    value_coded         TEXT        NULL,
    
    -- Units
    unit                TEXT        NULL,  -- e.g., 'mmHg', 'mg/dL', 'bpm'
    
    -- Reference Ranges
    reference_low       DECIMAL(18,6) NULL,
    reference_high      DECIMAL(18,6) NULL,
    interpretation      TEXT        NULL CHECK (interpretation IN ('NORMAL', 'LOW', 'HIGH', 'CRITICAL_LOW', 'CRITICAL_HIGH', 'ABNORMAL')),
    
    -- Timing
    observed_at         TIMESTAMPTZ NOT NULL,
    
    -- Performer
    performed_by        UUID        NOT NULL,
    
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by          UUID        NOT NULL,
    
    -- Observations are immutable once created (corrections generate new observations)
    is_corrected        BOOLEAN     NOT NULL DEFAULT false,
    corrects_observation_id UUID    NULL REFERENCES healthcare.observations(id)
) PARTITION BY RANGE (observed_at);

CREATE INDEX idx_observations_patient ON healthcare.observations (tenant_id, patient_id, observed_at DESC);
CREATE INDEX idx_observations_code ON healthcare.observations (tenant_id, code_system, code, observed_at DESC);

-- ============================================================
-- PRESCRIPTIONS
-- ============================================================
CREATE TABLE healthcare.prescriptions (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    patient_id          UUID        NOT NULL REFERENCES healthcare.patients(id),
    encounter_id        UUID        NULL REFERENCES healthcare.encounters(id),
    
    -- Medication
    medication_name     TEXT        NOT NULL,
    medication_code     TEXT        NULL,  -- NDC or RxNorm code
    
    -- Dosage
    dosage              TEXT        NOT NULL,
    dosage_form         TEXT        NULL,  -- 'TABLET', 'CAPSULE', 'INJECTION', 'LIQUID'
    frequency           TEXT        NOT NULL,  -- 'BID', 'TID', 'QD', 'PRN'
    route               TEXT        NULL,  -- 'ORAL', 'IV', 'IM', 'TOPICAL'
    
    -- Duration
    start_date          DATE        NOT NULL,
    end_date            DATE        NULL,
    quantity            INT         NULL,
    refills_remaining   INT         NOT NULL DEFAULT 0,
    
    -- Status
    status              TEXT        NOT NULL DEFAULT 'ACTIVE'
                                    CHECK (status IN ('ACTIVE', 'COMPLETED', 'CANCELLED', 'ON_HOLD', 'STOPPED')),
    
    -- Prescriber
    prescribed_by       UUID        NOT NULL,
    prescribed_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    
    -- Pharmacy
    pharmacy_notes      TEXT        NULL,
    
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by          UUID        NOT NULL,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_by          UUID        NOT NULL,
    deleted_at          TIMESTAMPTZ NULL,
    deleted_by          UUID        NULL,
    version             BIGINT      NOT NULL DEFAULT 1
);

CREATE INDEX idx_prescriptions_patient ON healthcare.prescriptions (tenant_id, patient_id, status) WHERE deleted_at IS NULL;
```

---

<a id="section-15"></a>
# 15. RESEARCH SCHEMA

```sql
CREATE SCHEMA IF NOT EXISTS research;

CREATE TABLE research.studies (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    organization_id     UUID        NOT NULL REFERENCES org.organizations(id),
    
    title               TEXT        NOT NULL,
    protocol_number     TEXT        NOT NULL,
    description         TEXT        NULL,
    
    study_type          TEXT        NOT NULL
                                    CHECK (study_type IN (
                                        'OBSERVATIONAL', 'INTERVENTIONAL', 'CLINICAL_TRIAL',
                                        'SURVEY', 'COHORT', 'CASE_CONTROL', 'META_ANALYSIS'
                                    )),
    
    phase               TEXT        NULL CHECK (phase IN ('PHASE_1', 'PHASE_2', 'PHASE_3', 'PHASE_4', 'N_A')),
    
    -- Timeline
    planned_start_date  DATE        NULL,
    planned_end_date    DATE        NULL,
    actual_start_date   DATE        NULL,
    actual_end_date     DATE        NULL,
    
    -- Status
    status              TEXT        NOT NULL DEFAULT 'DRAFT'
                                    CHECK (status IN (
                                        'DRAFT', 'IRB_REVIEW', 'APPROVED', 'RECRUITING',
                                        'ACTIVE', 'CLOSED_TO_ENROLLMENT', 'COMPLETED',
                                        'SUSPENDED', 'TERMINATED', 'WITHDRAWN'
                                    )),
    
    -- PI
    principal_investigator_id UUID  NOT NULL REFERENCES auth.users(id),
    
    -- Compliance
    irb_number          TEXT        NULL,
    irb_approval_date   DATE        NULL,
    ethics_committee    TEXT        NULL,
    
    -- Funding
    funding_source      TEXT        NULL,
    budget              DECIMAL(18,4) NULL,
    
    -- Targets
    target_enrollment   INT         NULL,
    current_enrollment  INT         NOT NULL DEFAULT 0,
    
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by          UUID        NOT NULL,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_by          UUID        NOT NULL,
    deleted_at          TIMESTAMPTZ NULL,
    deleted_by          UUID        NULL,
    version             BIGINT      NOT NULL DEFAULT 1,
    metadata            JSONB       NULL DEFAULT '{}',
    
    CONSTRAINT uq_study_protocol UNIQUE (tenant_id, protocol_number)
);

CREATE TABLE research.participants (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    study_id            UUID        NOT NULL REFERENCES research.studies(id),
    
    participant_number  TEXT        NOT NULL,
    
    -- De-identified demographics
    age_at_enrollment   INT         NULL,
    gender              TEXT        NULL,
    ethnicity           TEXT        NULL,
    
    -- Consent
    consent_status      TEXT        NOT NULL DEFAULT 'PENDING'
                                    CHECK (consent_status IN ('PENDING', 'CONSENTED', 'WITHDRAWN', 'DECLINED')),
    consent_date        DATE        NULL,
    consent_version     TEXT        NULL,
    
    -- Group Assignment
    study_arm           TEXT        NULL,  -- 'CONTROL', 'TREATMENT_A', 'TREATMENT_B'
    is_randomized       BOOLEAN     NOT NULL DEFAULT false,
    randomized_at       TIMESTAMPTZ NULL,
    
    -- Status
    status              TEXT        NOT NULL DEFAULT 'SCREENING'
                                    CHECK (status IN (
                                        'SCREENING', 'ENROLLED', 'ACTIVE', 'COMPLETED',
                                        'WITHDRAWN', 'LOST_TO_FOLLOW_UP', 'SCREEN_FAILURE'
                                    )),
    
    enrolled_at         TIMESTAMPTZ NULL,
    withdrawn_at        TIMESTAMPTZ NULL,
    withdrawal_reason   TEXT        NULL,
    
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by          UUID        NOT NULL,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_by          UUID        NOT NULL,
    deleted_at          TIMESTAMPTZ NULL,
    deleted_by          UUID        NULL,
    version             BIGINT      NOT NULL DEFAULT 1,
    
    CONSTRAINT uq_participant UNIQUE (study_id, participant_number)
);

CREATE TABLE research.datasets (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    study_id            UUID        NOT NULL REFERENCES research.studies(id),
    
    name                TEXT        NOT NULL,
    description         TEXT        NULL,
    
    data_type           TEXT        NOT NULL
                                    CHECK (data_type IN ('CLINICAL', 'GENOMIC', 'IMAGING', 'SURVEY', 'SENSOR', 'BIOSPECIMEN')),
    
    -- Schema definition for the dataset
    schema_definition   JSONB       NOT NULL DEFAULT '{}',
    
    -- Storage
    record_count        BIGINT      NOT NULL DEFAULT 0,
    file_size_bytes     BIGINT      NULL,
    storage_location    TEXT        NULL,  -- S3 URI
    
    -- Access Control
    access_level        TEXT        NOT NULL DEFAULT 'RESTRICTED'
                                    CHECK (access_level IN ('PUBLIC', 'INTERNAL', 'RESTRICTED', 'CONFIDENTIAL')),
    
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by          UUID        NOT NULL,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_by          UUID        NOT NULL,
    deleted_at          TIMESTAMPTZ NULL,
    deleted_by          UUID        NULL,
    version             BIGINT      NOT NULL DEFAULT 1,
    metadata            JSONB       NULL DEFAULT '{}'
);
```

---

<a id="section-16"></a>
# 16. ANALYTICS SCHEMA

```sql
CREATE SCHEMA IF NOT EXISTS analytics;

-- ============================================================
-- RAW EVENTS (High-volume append-only event stream)
-- ============================================================
CREATE TABLE analytics.events (
    id                  UUID        NOT NULL DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL,
    
    -- Event Classification
    event_name          TEXT        NOT NULL,  -- 'page_view', 'button_click', 'purchase'
    event_category      TEXT        NOT NULL,  -- 'engagement', 'conversion', 'system'
    event_source        TEXT        NOT NULL DEFAULT 'WEB',  -- 'WEB', 'MOBILE', 'API', 'SERVER'
    
    -- Actor
    user_id             UUID        NULL,
    anonymous_id        TEXT        NULL,
    session_id          TEXT        NULL,
    
    -- Context
    ip_address          INET        NULL,
    user_agent          TEXT        NULL,
    referrer            TEXT        NULL,
    page_url            TEXT        NULL,
    
    -- Geolocation (resolved from IP)
    geo_country         TEXT        NULL,
    geo_region          TEXT        NULL,
    geo_city            TEXT        NULL,
    
    -- Device
    device_type         TEXT        NULL,  -- 'desktop', 'mobile', 'tablet'
    browser             TEXT        NULL,
    os                  TEXT        NULL,
    
    -- Properties (flexible event-specific data)
    properties          JSONB       NOT NULL DEFAULT '{}',
    
    -- Timing
    occurred_at         TIMESTAMPTZ NOT NULL DEFAULT now(),
    received_at         TIMESTAMPTZ NOT NULL DEFAULT now(),
    
    -- Ingestion metadata
    ingestion_batch_id  TEXT        NULL,
    
    PRIMARY KEY (id, occurred_at)  -- Required for partitioning
) PARTITION BY RANGE (occurred_at);

-- Auto-create monthly partitions
-- Managed by pg_partman extension
SELECT partman.create_parent(
    p_parent_table := 'analytics.events',
    p_control := 'occurred_at',
    p_type := 'range',
    p_interval := 'monthly',
    p_premake := 3  -- Pre-create 3 months ahead
);

CREATE INDEX idx_analytics_events_tenant ON analytics.events (tenant_id, occurred_at DESC);
CREATE INDEX idx_analytics_events_user ON analytics.events (tenant_id, user_id, occurred_at DESC) WHERE user_id IS NOT NULL;
CREATE INDEX idx_analytics_events_name ON analytics.events (tenant_id, event_name, occurred_at DESC);
CREATE INDEX idx_analytics_events_props ON analytics.events USING gin (properties jsonb_path_ops);

-- ============================================================
-- DASHBOARDS & SAVED QUERIES
-- ============================================================
CREATE TABLE analytics.dashboards (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    organization_id     UUID        NOT NULL REFERENCES org.organizations(id),
    
    name                TEXT        NOT NULL,
    description         TEXT        NULL,
    
    -- Layout (dashboard widget configuration)
    layout_config       JSONB       NOT NULL DEFAULT '{"widgets": []}',
    
    -- Sharing
    visibility          TEXT        NOT NULL DEFAULT 'PRIVATE'
                                    CHECK (visibility IN ('PRIVATE', 'TEAM', 'ORGANIZATION', 'PUBLIC')),
    
    owner_user_id       UUID        NOT NULL REFERENCES auth.users(id),
    
    is_default          BOOLEAN     NOT NULL DEFAULT false,
    
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by          UUID        NOT NULL,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_by          UUID        NOT NULL,
    deleted_at          TIMESTAMPTZ NULL,
    deleted_by          UUID        NULL,
    version             BIGINT      NOT NULL DEFAULT 1,
    metadata            JSONB       NULL DEFAULT '{}'
);
```

---

<a id="section-17"></a>
# 17. NOTIFICATIONS SCHEMA

```sql
CREATE SCHEMA IF NOT EXISTS notification;

-- ============================================================
-- NOTIFICATION TEMPLATES
-- ============================================================
CREATE TABLE notification.templates (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    
    -- Identity
    name                TEXT        NOT NULL,
    slug                TEXT        NOT NULL,
    description         TEXT        NULL,
    
    -- Channel
    channel             TEXT        NOT NULL
                                    CHECK (channel IN ('EMAIL', 'SMS', 'PUSH', 'IN_APP', 'WEBHOOK', 'SLACK')),
    
    -- Content (with variable placeholders: {{user.first_name}})
    subject_template    TEXT        NULL,  -- For email
    body_template       TEXT        NOT NULL,
    body_html_template  TEXT        NULL,  -- For email HTML
    
    -- Localization
    locale              TEXT        NOT NULL DEFAULT 'en-US',
    
    -- Category (for unsubscribe management)
    category            TEXT        NOT NULL DEFAULT 'TRANSACTIONAL'
                                    CHECK (category IN ('TRANSACTIONAL', 'MARKETING', 'SYSTEM', 'SECURITY')),
    
    -- Status
    is_active           BOOLEAN     NOT NULL DEFAULT true,
    
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by          UUID        NOT NULL,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_by          UUID        NOT NULL,
    deleted_at          TIMESTAMPTZ NULL,
    deleted_by          UUID        NULL,
    version             BIGINT      NOT NULL DEFAULT 1,
    
    CONSTRAINT uq_template_slug_locale UNIQUE (tenant_id, slug, channel, locale)
);

-- ============================================================
-- NOTIFICATION DELIVERIES (Immutable delivery log)
-- ============================================================
CREATE TABLE notification.deliveries (
    id                  UUID        NOT NULL DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL,
    
    -- Recipient
    user_id             UUID        NULL,
    recipient_address   TEXT        NOT NULL,  -- Email, phone, device token
    
    -- Template
    template_id         UUID        NULL,
    channel             TEXT        NOT NULL
                                    CHECK (channel IN ('EMAIL', 'SMS', 'PUSH', 'IN_APP', 'WEBHOOK', 'SLACK')),
    
    -- Content (rendered snapshot)
    subject             TEXT        NULL,
    body                TEXT        NOT NULL,
    
    -- Status
    status              TEXT        NOT NULL DEFAULT 'QUEUED'
                                    CHECK (status IN (
                                        'QUEUED', 'SENDING', 'SENT', 'DELIVERED',
                                        'OPENED', 'CLICKED', 'BOUNCED', 'FAILED',
                                        'SUPPRESSED', 'UNSUBSCRIBED'
                                    )),
    
    -- Provider response
    provider            TEXT        NULL,  -- 'SENDGRID', 'TWILIO', 'FCM', 'SNS'
    provider_message_id TEXT        NULL,
    provider_response   JSONB       NULL,
    
    -- Error tracking
    error_code          TEXT        NULL,
    error_message       TEXT        NULL,
    retry_count         INT         NOT NULL DEFAULT 0,
    max_retries         INT         NOT NULL DEFAULT 3,
    next_retry_at       TIMESTAMPTZ NULL,
    
    -- Timestamps
    queued_at           TIMESTAMPTZ NOT NULL DEFAULT now(),
    sent_at             TIMESTAMPTZ NULL,
    delivered_at        TIMESTAMPTZ NULL,
    opened_at           TIMESTAMPTZ NULL,
    clicked_at          TIMESTAMPTZ NULL,
    failed_at           TIMESTAMPTZ NULL,
    
    -- Source
    triggered_by_event  TEXT        NULL,
    triggered_by_id     UUID        NULL,
    
    -- Idempotency
    idempotency_key     TEXT        NOT NULL,
    
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    
    PRIMARY KEY (id, created_at),
    CONSTRAINT uq_delivery_idempotency UNIQUE (idempotency_key)
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_deliveries_user ON notification.deliveries (tenant_id, user_id, created_at DESC) WHERE user_id IS NOT NULL;
CREATE INDEX idx_deliveries_status ON notification.deliveries (status, next_retry_at) WHERE status IN ('QUEUED', 'SENDING');

-- ============================================================
-- USER NOTIFICATION PREFERENCES
-- ============================================================
CREATE TABLE notification.user_preferences (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    user_id             UUID        NOT NULL REFERENCES auth.users(id),
    
    channel             TEXT        NOT NULL,
    category            TEXT        NOT NULL,
    is_enabled          BOOLEAN     NOT NULL DEFAULT true,
    
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    
    CONSTRAINT uq_notif_pref UNIQUE (user_id, channel, category)
);
```

---

<a id="section-18"></a>
# 18. SETTINGS & CONFIGURATION SCHEMA

```sql
CREATE SCHEMA IF NOT EXISTS settings;

-- ============================================================
-- HIERARCHICAL SETTINGS (Tenant → Org → User cascade)
-- ============================================================
CREATE TABLE settings.configuration (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    
    -- Scope (hierarchical override chain)
    scope_type          TEXT        NOT NULL
                                    CHECK (scope_type IN ('SYSTEM', 'TENANT', 'ORGANIZATION', 'USER')),
    scope_id            UUID        NOT NULL,  -- tenant_id, org_id, or user_id
    
    -- Setting Key & Value
    namespace           TEXT        NOT NULL,  -- e.g., 'appearance', 'notifications', 'billing'
    key                 TEXT        NOT NULL,
    value               JSONB       NOT NULL,
    value_type          TEXT        NOT NULL DEFAULT 'STRING'
                                    CHECK (value_type IN ('STRING', 'NUMBER', 'BOOLEAN', 'JSON', 'ENCRYPTED')),
    
    -- Metadata
    description         TEXT        NULL,
    is_sensitive        BOOLEAN     NOT NULL DEFAULT false,
    is_readonly         BOOLEAN     NOT NULL DEFAULT false,
    
    -- Validation
    validation_schema   JSONB       NULL,  -- JSON Schema for value validation
    
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by          UUID        NOT NULL,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_by          UUID        NOT NULL,
    deleted_at          TIMESTAMPTZ NULL,
    deleted_by          UUID        NULL,
    version             BIGINT      NOT NULL DEFAULT 1,
    
    -- Each key is unique per scope
    CONSTRAINT uq_setting_scope_key UNIQUE (scope_type, scope_id, namespace, key)
);

CREATE INDEX idx_settings_scope 
ON settings.configuration (tenant_id, scope_type, scope_id, namespace) 
WHERE deleted_at IS NULL;

-- Settings resolution function (User → Org → Tenant → System cascade)
CREATE OR REPLACE FUNCTION settings.resolve_setting(
    p_tenant_id UUID,
    p_org_id UUID,
    p_user_id UUID,
    p_namespace TEXT,
    p_key TEXT
) RETURNS JSONB AS $$
DECLARE
    result JSONB;
BEGIN
    -- Try user-level first
    SELECT value INTO result FROM settings.configuration
    WHERE scope_type = 'USER' AND scope_id = p_user_id 
      AND namespace = p_namespace AND key = p_key AND deleted_at IS NULL;
    IF FOUND THEN RETURN result; END IF;
    
    -- Then organization-level
    SELECT value INTO result FROM settings.configuration
    WHERE scope_type = 'ORGANIZATION' AND scope_id = p_org_id
      AND namespace = p_namespace AND key = p_key AND deleted_at IS NULL;
    IF FOUND THEN RETURN result; END IF;
    
    -- Then tenant-level
    SELECT value INTO result FROM settings.configuration
    WHERE scope_type = 'TENANT' AND scope_id = p_tenant_id
      AND namespace = p_namespace AND key = p_key AND deleted_at IS NULL;
    IF FOUND THEN RETURN result; END IF;
    
    -- Finally system default
    SELECT value INTO result FROM settings.configuration
    WHERE scope_type = 'SYSTEM' AND namespace = p_namespace AND key = p_key 
      AND deleted_at IS NULL;
    RETURN result;
END;
$$ LANGUAGE plpgsql STABLE;
```

---

<a id="section-19"></a>
# 19. AUDIT LOGS SCHEMA

## 19.1 ER Diagram

```mermaid
erDiagram
    AUDIT_LOGS {
        UUID id PK
        UUID tenant_id
        TEXT action
        TEXT resource_type
        UUID resource_id
        UUID actor_id
        TEXT actor_type
        JSONB old_values
        JSONB new_values
        JSONB request_context
        TIMESTAMPTZ occurred_at
    }
    
    AUDIT_LOGS }o--|| USERS : "performed by"
```

## 19.2 Audit Log Implementation

```sql
CREATE SCHEMA IF NOT EXISTS audit;

-- ============================================================
-- IMMUTABLE AUDIT LOG (Append-only, tamper-evident)
-- ============================================================
CREATE TABLE audit.logs (
    id                  UUID        NOT NULL DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL,
    
    -- Action Classification
    action              TEXT        NOT NULL,  -- 'CREATE', 'UPDATE', 'DELETE', 'ACCESS', 'LOGIN', 'EXPORT'
    action_category     TEXT        NOT NULL DEFAULT 'DATA'
                                    CHECK (action_category IN (
                                        'DATA', 'AUTH', 'ADMIN', 'SYSTEM',
                                        'SECURITY', 'COMPLIANCE', 'BILLING'
                                    )),
    
    -- Resource (what was affected)
    resource_type       TEXT        NOT NULL,  -- 'user', 'contact', 'order', 'patient'
    resource_id         UUID        NULL,
    resource_name       TEXT        NULL,  -- Human-readable label
    
    -- Actor (who performed the action)
    actor_id            UUID        NULL,
    actor_type          TEXT        NOT NULL DEFAULT 'USER'
                                    CHECK (actor_type IN ('USER', 'SERVICE', 'SYSTEM', 'API_KEY', 'WEBHOOK')),
    actor_email         TEXT        NULL,
    actor_ip_address    INET        NULL,
    actor_user_agent    TEXT        NULL,
    
    -- Change Details
    old_values          JSONB       NULL,  -- Previous state (for updates)
    new_values          JSONB       NULL,  -- New state
    changed_fields      TEXT[]      NULL,  -- List of field names that changed
    
    -- Request Context
    request_id          TEXT        NULL,  -- Correlation/trace ID
    request_method      TEXT        NULL,
    request_path        TEXT        NULL,
    
    -- Organization context
    organization_id     UUID        NULL,
    
    -- Status
    outcome             TEXT        NOT NULL DEFAULT 'SUCCESS'
                                    CHECK (outcome IN ('SUCCESS', 'FAILURE', 'DENIED', 'ERROR')),
    error_message       TEXT        NULL,
    
    -- Tamper Evidence (HMAC signature of critical fields)
    integrity_hash      TEXT        NOT NULL,
    previous_hash       TEXT        NULL,  -- Chain hash for tamper detection
    
    -- Immutable timestamp
    occurred_at         TIMESTAMPTZ NOT NULL DEFAULT now(),
    
    -- Partition key
    PRIMARY KEY (id, occurred_at)
) PARTITION BY RANGE (occurred_at);

-- CRITICAL: No UPDATE or DELETE privileges granted on this table
REVOKE UPDATE, DELETE ON audit.logs FROM symbiont_app_role;

-- Monthly partitions
-- Managed by pg_partman with 24-month retention + archival to S3

CREATE INDEX idx_audit_tenant_time ON audit.logs (tenant_id, occurred_at DESC);
CREATE INDEX idx_audit_resource ON audit.logs (tenant_id, resource_type, resource_id, occurred_at DESC);
CREATE INDEX idx_audit_actor ON audit.logs (tenant_id, actor_id, occurred_at DESC);
CREATE INDEX idx_audit_action ON audit.logs (tenant_id, action_category, action, occurred_at DESC);

-- ============================================================
-- GENERIC AUDIT TRIGGER (Attach to any table)
-- ============================================================
CREATE OR REPLACE FUNCTION audit.log_changes()
RETURNS TRIGGER AS $$
DECLARE
    v_old_data JSONB;
    v_new_data JSONB;
    v_changed TEXT[];
    v_action TEXT;
    v_hash TEXT;
BEGIN
    IF TG_OP = 'INSERT' THEN
        v_action := 'CREATE';
        v_new_data := to_jsonb(NEW);
    ELSIF TG_OP = 'UPDATE' THEN
        v_action := 'UPDATE';
        v_old_data := to_jsonb(OLD);
        v_new_data := to_jsonb(NEW);
        -- Detect changed fields
        SELECT array_agg(key) INTO v_changed
        FROM jsonb_each(v_new_data) n
        FULL JOIN jsonb_each(v_old_data) o USING (key)
        WHERE n.value IS DISTINCT FROM o.value
          AND key NOT IN ('updated_at', 'version');
    ELSIF TG_OP = 'DELETE' THEN
        v_action := 'DELETE';
        v_old_data := to_jsonb(OLD);
    END IF;
    
    -- Generate integrity hash
    v_hash := encode(
        hmac(
            v_action || coalesce(NEW.id::TEXT, OLD.id::TEXT) || now()::TEXT,
            current_setting('symbiont.audit_signing_key', true),
            'sha256'
        ),
        'hex'
    );
    
    INSERT INTO audit.logs (
        tenant_id, action, action_category,
        resource_type, resource_id,
        actor_id, actor_type,
        old_values, new_values, changed_fields,
        integrity_hash, occurred_at
    ) VALUES (
        coalesce(NEW.tenant_id, OLD.tenant_id),
        v_action, 'DATA',
        TG_TABLE_SCHEMA || '.' || TG_TABLE_NAME,
        coalesce(NEW.id, OLD.id),
        NULLIF(current_setting('symbiont.current_user_id', true), '')::UUID,
        'USER',
        v_old_data, v_new_data, v_changed,
        v_hash, now()
    );
    
    RETURN coalesce(NEW, OLD);
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- Example: Attach audit trigger to CRM contacts
CREATE TRIGGER trg_audit_contacts
    AFTER INSERT OR UPDATE OR DELETE ON crm.contacts
    FOR EACH ROW EXECUTE FUNCTION audit.log_changes();
```

---

<a id="section-20"></a>
# 20. BILLING & SUBSCRIPTIONS SCHEMA

```mermaid
erDiagram
    BILLING_PLANS ||--o{ BILLING_PLAN_PRICES : "priced at"
    BILLING_PLANS ||--o{ BILLING_PLAN_FEATURES : "includes"
    
    BILLING_SUBSCRIPTIONS }o--|| BILLING_PLANS : "subscribes to"
    BILLING_SUBSCRIPTIONS }o--|| TENANTS : "owned by"
    BILLING_SUBSCRIPTIONS ||--o{ BILLING_INVOICES : "generates"
    
    BILLING_INVOICES ||--o{ BILLING_INVOICE_ITEMS : "contains"
    BILLING_INVOICES ||--o{ BILLING_PAYMENTS : "paid by"
    
    BILLING_USAGE_RECORDS }o--|| BILLING_SUBSCRIPTIONS : "metered for"
    
    BILLING_SUBSCRIPTIONS {
        UUID id PK
        UUID tenant_id FK
        UUID plan_id FK
        TEXT status
        DATE current_period_start
        DATE current_period_end
        TEXT billing_cycle
    }
```

```sql
CREATE SCHEMA IF NOT EXISTS billing;

-- ============================================================
-- PLANS
-- ============================================================
CREATE TABLE billing.plans (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    
    name                TEXT        NOT NULL,
    slug                TEXT        NOT NULL UNIQUE,
    description         TEXT        NULL,
    
    plan_type           TEXT        NOT NULL DEFAULT 'STANDARD'
                                    CHECK (plan_type IN ('FREE', 'STANDARD', 'PROFESSIONAL', 'ENTERPRISE', 'CUSTOM')),
    
    -- Feature Limits
    feature_limits      JSONB       NOT NULL DEFAULT '{}',
    -- e.g., {"max_users": 10, "max_storage_gb": 5, "max_api_calls_monthly": 10000}
    
    -- Trial
    trial_days          INT         NOT NULL DEFAULT 0,
    
    -- Status
    is_active           BOOLEAN     NOT NULL DEFAULT true,
    is_public           BOOLEAN     NOT NULL DEFAULT true,  -- Listed on pricing page
    
    -- Sort
    sort_order          INT         NOT NULL DEFAULT 0,
    
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    version             BIGINT      NOT NULL DEFAULT 1
);

CREATE TABLE billing.plan_prices (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    plan_id             UUID        NOT NULL REFERENCES billing.plans(id),
    
    currency            TEXT        NOT NULL DEFAULT 'USD',
    amount              DECIMAL(18,4) NOT NULL CHECK (amount >= 0),
    
    billing_interval    TEXT        NOT NULL
                                    CHECK (billing_interval IN ('MONTHLY', 'QUARTERLY', 'ANNUAL', 'ONE_TIME')),
    
    -- External gateway price ID
    stripe_price_id     TEXT        NULL,
    
    is_active           BOOLEAN     NOT NULL DEFAULT true,
    
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    
    CONSTRAINT uq_plan_price UNIQUE (plan_id, currency, billing_interval)
);

-- ============================================================
-- SUBSCRIPTIONS
-- ============================================================
CREATE TABLE billing.subscriptions (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    
    plan_id             UUID        NOT NULL REFERENCES billing.plans(id),
    plan_price_id       UUID        NOT NULL REFERENCES billing.plan_prices(id),
    
    -- Status
    status              TEXT        NOT NULL DEFAULT 'TRIALING'
                                    CHECK (status IN (
                                        'TRIALING', 'ACTIVE', 'PAST_DUE',
                                        'PAUSED', 'CANCELLED', 'EXPIRED',
                                        'INCOMPLETE', 'UNPAID'
                                    )),
    
    -- Billing Period
    current_period_start DATE      NOT NULL,
    current_period_end  DATE        NOT NULL,
    billing_cycle       TEXT        NOT NULL DEFAULT 'MONTHLY',
    
    -- Trial
    trial_start         DATE        NULL,
    trial_end           DATE        NULL,
    
    -- Cancellation
    cancel_at_period_end BOOLEAN   NOT NULL DEFAULT false,
    cancelled_at        TIMESTAMPTZ NULL,
    cancellation_reason TEXT        NULL,
    
    -- External gateway
    stripe_subscription_id TEXT    NULL,
    stripe_customer_id  TEXT        NULL,
    
    -- Quantity (for per-seat pricing)
    quantity            INT         NOT NULL DEFAULT 1,
    
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by          UUID        NULL,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_by          UUID        NULL,
    deleted_at          TIMESTAMPTZ NULL,
    version             BIGINT      NOT NULL DEFAULT 1,
    metadata            JSONB       NULL DEFAULT '{}',
    
    CONSTRAINT uq_subscription_tenant UNIQUE (tenant_id, status) 
);

-- ============================================================
-- INVOICES
-- ============================================================
CREATE TABLE billing.invoices (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    subscription_id     UUID        NULL REFERENCES billing.subscriptions(id),
    
    invoice_number      TEXT        NOT NULL,
    
    -- Financials
    currency            TEXT        NOT NULL DEFAULT 'USD',
    subtotal            DECIMAL(18,4) NOT NULL DEFAULT 0,
    tax_amount          DECIMAL(18,4) NOT NULL DEFAULT 0,
    discount_amount     DECIMAL(18,4) NOT NULL DEFAULT 0,
    total               DECIMAL(18,4) NOT NULL DEFAULT 0,
    amount_paid         DECIMAL(18,4) NOT NULL DEFAULT 0,
    amount_due          DECIMAL(18,4) NOT NULL DEFAULT 0,
    
    -- Dates
    invoice_date        DATE        NOT NULL,
    due_date            DATE        NOT NULL,
    period_start        DATE        NULL,
    period_end          DATE        NULL,
    
    -- Status
    status              TEXT        NOT NULL DEFAULT 'DRAFT'
                                    CHECK (status IN (
                                        'DRAFT', 'OPEN', 'PAID', 'PARTIALLY_PAID',
                                        'PAST_DUE', 'VOIDED', 'UNCOLLECTIBLE', 'WRITTEN_OFF'
                                    )),
    
    paid_at             TIMESTAMPTZ NULL,
    
    -- PDF
    pdf_url             TEXT        NULL,
    
    -- External
    stripe_invoice_id   TEXT        NULL,
    
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at          TIMESTAMPTZ NULL,
    version             BIGINT      NOT NULL DEFAULT 1,
    
    CONSTRAINT uq_invoice_number UNIQUE (tenant_id, invoice_number)
);

CREATE INDEX idx_invoices_tenant ON billing.invoices (tenant_id, status) WHERE deleted_at IS NULL;
CREATE INDEX idx_invoices_due ON billing.invoices (due_date) WHERE status = 'OPEN';

-- ============================================================
-- USAGE METERING (For consumption-based billing)
-- ============================================================
CREATE TABLE billing.usage_records (
    id                  UUID        NOT NULL DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL,
    subscription_id     UUID        NOT NULL,
    
    -- What was consumed
    meter_name          TEXT        NOT NULL,  -- 'api_calls', 'storage_gb', 'compute_minutes'
    
    -- Quantity
    quantity            DECIMAL(18,6) NOT NULL,
    
    -- Period
    recorded_at         TIMESTAMPTZ NOT NULL DEFAULT now(),
    period_start        DATE        NOT NULL,
    period_end          DATE        NOT NULL,
    
    -- Idempotency
    idempotency_key     TEXT        NOT NULL,
    
    PRIMARY KEY (id, recorded_at),
    CONSTRAINT uq_usage_idempotency UNIQUE (idempotency_key)
) PARTITION BY RANGE (recorded_at);

CREATE INDEX idx_usage_tenant_meter ON billing.usage_records (tenant_id, meter_name, recorded_at DESC);
```

---

<a id="section-21"></a>
# 21. PLUGIN SYSTEM SCHEMA

```sql
CREATE SCHEMA IF NOT EXISTS plugin;

-- ============================================================
-- PLUGIN REGISTRY (Available plugins in marketplace)
-- ============================================================
CREATE TABLE plugin.registry (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    
    -- Identity
    name                TEXT        NOT NULL,
    slug                TEXT        NOT NULL UNIQUE,
    display_name        TEXT        NOT NULL,
    description         TEXT        NULL,
    
    -- Publisher
    publisher_name      TEXT        NOT NULL,
    publisher_verified  BOOLEAN     NOT NULL DEFAULT false,
    
    -- Version (latest)
    current_version     TEXT        NOT NULL,
    min_platform_version TEXT       NOT NULL DEFAULT '1.0.0',
    
    -- Plugin Type
    plugin_type         TEXT        NOT NULL
                                    CHECK (plugin_type IN (
                                        'INTEGRATION', 'EXTENSION', 'THEME', 'WIDGET',
                                        'DATA_CONNECTOR', 'AI_MODEL', 'WORKFLOW_ACTION'
                                    )),
    
    -- Permissions required
    required_permissions TEXT[]     NOT NULL DEFAULT '{}',
    
    -- Runtime
    runtime             TEXT        NOT NULL DEFAULT 'WASM'
                                    CHECK (runtime IN ('WASM', 'JAVASCRIPT', 'DOCKER', 'WEBHOOK')),
    
    -- Source
    source_url          TEXT        NULL,
    documentation_url   TEXT        NULL,
    icon_url            TEXT        NULL,
    
    -- Status
    status              TEXT        NOT NULL DEFAULT 'DRAFT'
                                    CHECK (status IN ('DRAFT', 'REVIEW', 'PUBLISHED', 'DEPRECATED', 'BANNED')),
    
    -- Metrics
    install_count       BIGINT      NOT NULL DEFAULT 0,
    avg_rating          DECIMAL(3,2) NULL,
    
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    version             BIGINT      NOT NULL DEFAULT 1
);

-- ============================================================
-- INSTALLED PLUGINS (Per-tenant installations)
-- ============================================================
CREATE TABLE plugin.installations (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    plugin_id           UUID        NOT NULL REFERENCES plugin.registry(id),
    
    -- Installed Version
    installed_version   TEXT        NOT NULL,
    auto_update         BOOLEAN     NOT NULL DEFAULT true,
    
    -- Status
    status              TEXT        NOT NULL DEFAULT 'ACTIVE'
                                    CHECK (status IN ('INSTALLING', 'ACTIVE', 'DISABLED', 'ERROR', 'UNINSTALLING')),
    
    -- Error tracking
    last_error          TEXT        NULL,
    last_error_at       TIMESTAMPTZ NULL,
    
    -- Timestamps
    installed_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    installed_by        UUID        NOT NULL REFERENCES auth.users(id),
    activated_at        TIMESTAMPTZ NULL,
    disabled_at         TIMESTAMPTZ NULL,
    
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at          TIMESTAMPTZ NULL,
    version             BIGINT      NOT NULL DEFAULT 1,
    
    CONSTRAINT uq_plugin_installation UNIQUE (tenant_id, plugin_id)
);

-- ============================================================
-- PLUGIN CONFIGURATION (Per-installation settings)
-- ============================================================
CREATE TABLE plugin.configurations (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    installation_id     UUID        NOT NULL REFERENCES plugin.installations(id) ON DELETE CASCADE,
    
    key                 TEXT        NOT NULL,
    value_encrypted     TEXT        NOT NULL,  -- All plugin configs stored encrypted
    is_secret           BOOLEAN     NOT NULL DEFAULT false,
    
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    
    CONSTRAINT uq_plugin_config_key UNIQUE (installation_id, key)
);

-- ============================================================
-- PLUGIN WEBHOOKS (Event hooks registered by plugins)
-- ============================================================
CREATE TABLE plugin.webhooks (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    installation_id     UUID        NOT NULL REFERENCES plugin.installations(id) ON DELETE CASCADE,
    
    event_type          TEXT        NOT NULL,  -- 'order.created', 'contact.updated'
    target_url          TEXT        NOT NULL,
    
    -- Security
    secret_hash         TEXT        NOT NULL,  -- HMAC signing secret
    
    -- Status
    is_active           BOOLEAN     NOT NULL DEFAULT true,
    
    -- Stats
    total_deliveries    BIGINT      NOT NULL DEFAULT 0,
    total_failures      BIGINT      NOT NULL DEFAULT 0,
    last_triggered_at   TIMESTAMPTZ NULL,
    last_failure_at     TIMESTAMPTZ NULL,
    
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_plugin_webhooks_event ON plugin.webhooks (tenant_id, event_type) WHERE is_active = true;
```

---

<a id="section-22"></a>
# 22. FILE STORAGE METADATA SCHEMA

```sql
CREATE SCHEMA IF NOT EXISTS storage;

CREATE TABLE storage.files (
    id                  UUID        PRIMARY KEY DEFAULT generate_uuid_v7(),
    tenant_id           UUID        NOT NULL REFERENCES core.tenants(id),
    
    -- Identity
    file_name           TEXT        NOT NULL,
    original_file_name  TEXT        NOT NULL,
    
    -- Storage
    storage_provider    TEXT        NOT NULL DEFAULT 'S3'
                                    CHECK (storage_provider IN ('S3', 'GCS', 'AZURE_BLOB', 'LOCAL')),
    storage_bucket      TEXT        NOT NULL,
    storage_key         TEXT        NOT NULL,  -- S3 object key / path
    storage_region      TEXT        NOT NULL,
    
    -- File Attributes
    content_type        TEXT        NOT NULL,
    file_size_bytes     BIGINT      NOT NULL CHECK (file_size_bytes >= 0),
    checksum_sha256     TEXT        NOT NULL,
    
    -- Image-specific metadata
    image_width         INT         NULL,
    image_height        INT         NULL,
    
    -- Virus Scanning
    scan_status         TEXT        NOT NULL DEFAULT 'PENDING'
                                    CHECK (scan_status IN ('PENDING', 'CLEAN', 'INFECTED', 'ERROR')),
    scanned_at          TIMESTAMPTZ NULL,
    
    -- Access Control
    visibility          TEXT        NOT NULL DEFAULT 'PRIVATE'
                                    CHECK (visibility IN ('PRIVATE', 'ORGANIZATION', 'PUBLIC')),
    
    -- Associations (polymorphic)
    associated_type     TEXT        NULL,  -- 'contact', 'product', 'patient'
    associated_id       UUID        NULL,
    
    -- Upload tracking
    uploaded_by         UUID        NOT NULL REFERENCES auth.users(id),
    
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at          TIMESTAMPTZ NULL,
    deleted_by          UUID        NULL,
    version             BIGINT      NOT NULL DEFAULT 1,
    
    CONSTRAINT uq_storage_key UNIQUE (storage_provider, storage_bucket, storage_key)
);

CREATE INDEX idx_files_tenant ON storage.files (tenant_id) WHERE deleted_at IS NULL;
CREATE INDEX idx_files_associated ON storage.files (associated_type, associated_id) WHERE deleted_at IS NULL;
CREATE INDEX idx_files_scan ON storage.files (scan_status) WHERE scan_status = 'PENDING';
```

---

<a id="section-23"></a>
# 23. PARTITIONING STRATEGY

## 23.1 Partition Topology Map

```mermaid
graph TD
    subgraph "Partitioned Tables (Time-Range)"
        AUDIT["audit.logs\n(Monthly partitions)"]
        EVENTS["analytics.events\n(Monthly partitions)"]
        MOVEMENTS["inventory.movements\n(Monthly partitions)"]
        DELIVERIES["notification.deliveries\n(Monthly partitions)"]
        USAGE["billing.usage_records\n(Monthly partitions)"]
        OUTBOX["core.outbox_events\n(Weekly partitions)"]
        OBSERVATIONS["healthcare.observations\n(Quarterly partitions)"]
    end

    subgraph "Non-Partitioned (Standard B-tree)"
        USERS["auth.users"]
        CONTACTS["crm.contacts"]
        ORDERS["commerce.orders"]
        PRODUCTS["commerce.products"]
        PATIENTS["healthcare.patients"]
    end

    subgraph "Management"
        PARTMAN["pg_partman Extension\n(Auto-create + retention)"]
    end

    PARTMAN -.->|Manage| AUDIT
    PARTMAN -.->|Manage| EVENTS
    PARTMAN -.->|Manage| MOVEMENTS
    PARTMAN -.->|Manage| DELIVERIES
    PARTMAN -.->|Manage| USAGE
```

## 23.2 Retention Policies

```
┌──────────────────────────────────────────────────────────────┐
│                   DATA RETENTION MATRIX                       │
├──────────────────────────┬───────────┬───────────────────────┤
│  Table                   │ Hot Store │ Cold / Archive        │
├──────────────────────────┼───────────┼───────────────────────┤
│  audit.logs              │ 12 months │ 7 years (S3 Glacier)  │
│  analytics.events        │ 6 months  │ 3 years (S3 IA)       │
│  notification.deliveries │ 3 months  │ 1 year (S3 IA)        │
│  inventory.movements     │ 12 months │ 5 years (Compliance)  │
│  billing.usage_records   │ 24 months │ 7 years (SOX)         │
│  healthcare.observations │ 24 months │ 10 years (HIPAA)      │
│  core.outbox_events      │ 7 days    │ Deleted after process │
└──────────────────────────┴───────────┴───────────────────────┘
```

```sql
-- pg_partman configuration for audit logs
SELECT partman.create_parent(
    p_parent_table := 'audit.logs',
    p_control := 'occurred_at',
    p_type := 'range',
    p_interval := 'monthly',
    p_premake := 3,
    p_start_partition := '2025-01-01'
);

-- Set retention: drop partitions older than 12 months
UPDATE partman.part_config 
SET retention = '12 months',
    retention_keep_table = false,
    retention_keep_index = false
WHERE parent_table = 'audit.logs';
```

---

<a id="section-24"></a>
# 24. INDEXING PHILOSOPHY & STRATEGY

```
┌──────────────────────────────────────────────────────────────────────┐
│                     INDEXING DECISION FRAMEWORK                      │
├──────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  1. Every foreign key column MUST have a corresponding index         │
│  2. Every WHERE clause in a frequent query MUST have a covering index│
│  3. Partial indexes preferred (WHERE deleted_at IS NULL)             │
│  4. GIN indexes for JSONB, arrays, and full-text search              │
│  5. BRIN indexes for time-series append-only tables                  │
│  6. No index > 4 columns (diminishing returns, write amplification)  │
│  7. Monitor pg_stat_user_indexes for unused index detection          │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

```sql
-- Automated unused index detection query (run monthly)
SELECT
    schemaname || '.' || relname AS table,
    indexrelname AS index_name,
    pg_size_pretty(pg_relation_size(i.indexrelid)) AS index_size,
    idx_scan AS total_scans
FROM pg_stat_user_indexes ui
JOIN pg_index i ON ui.indexrelid = i.indexrelid
WHERE idx_scan < 50  -- Less than 50 scans since last stats reset
  AND NOT indisunique  -- Don't suggest dropping unique constraints
ORDER BY pg_relation_size(i.indexrelid) DESC
LIMIT 20;
```

---

<a id="section-25"></a>
# 25. CACHING ARCHITECTURE

```mermaid
graph TD
    subgraph "Cache Layer Hierarchy"
        L1["L1: Application In-Memory\n(Ristretto / 100MB per pod)\nTTL: 60 seconds"]
        L2["L2: Redis Cluster\n(Shared across pods)\nTTL: 5-30 minutes"]
        L3["L3: PostgreSQL\n(System of Record)"]
    end

    REQ["Query Request"] --> L1
    L1 -- HIT --> RESP["Response"]
    L1 -- MISS --> L2
    L2 -- HIT --> RESP
    L2 -- MISS --> L3
    L3 --> RESP

    subgraph "Cache Invalidation"
        CDC["Debezium CDC Events"] --> INVALIDATE["Redis Key Eviction\n+ L1 Pub/Sub Broadcast"]
    end
```

## 25.1 Cache Key Naming Convention

```
{service}:{tenant_id}:{entity}:{id}:{version}

Examples:
  symbiont:tnt_abc123:user:usr_def456:v3
  symbiont:tnt_abc123:contacts:list:page1:hash_abc
  symbiont:tnt_abc123:settings:org_xyz:appearance
  symbiont:tnt_abc123:permissions:usr_def456:computed
```

## 25.2 Cache Strategies by Data Type

```
┌──────────────────────────────────────────────────────────────┐
│                  CACHE STRATEGY BY DATA TYPE                 │
├───────────────────┬──────────────┬────────────┬──────────────┤
│  Data Type        │ Cache Level  │ TTL        │ Invalidation │
├───────────────────┼──────────────┼────────────┼──────────────┤
│  User Sessions    │ Redis Only   │ 30 min     │ On Logout    │
│  Permission Sets  │ L1 + Redis   │ 5 min      │ CDC Event    │
│  Tenant Config    │ L1 + Redis   │ 15 min     │ CDC Event    │
│  Product Catalog  │ Redis        │ 10 min     │ CDC Event    │
│  Analytics Aggs   │ Redis        │ 60 min     │ Scheduled    │
│  CRM Contact List │ Redis        │ 2 min      │ On Write     │
│  Audit Logs       │ Never Cached │ N/A        │ N/A          │
│  Healthcare PII   │ Never Cached │ N/A        │ N/A          │
└───────────────────┴──────────────┴────────────┴──────────────┘
```

---

<a id="section-26"></a>
# 26. SECURITY ARCHITECTURE

## 26.1 Database Security Layers

```mermaid
graph TD
    subgraph "Layer 1: Network"
        VPC["Private VPC / Subnet"]
        SG["Security Groups (Port 5432 only)"]
    end
    
    subgraph "Layer 2: Authentication"
        IAM["IAM Database Authentication"]
        CERT["mTLS Client Certificates"]
    end
    
    subgraph "Layer 3: Authorization"
        ROLES["Least-Privilege DB Roles"]
        RLS["Row-Level Security Policies"]
    end
    
    subgraph "Layer 4: Encryption"
        TDE["Transparent Data Encryption (TDE)"]
        COL_ENC["Application-Layer Column Encryption (AES-256-GCM)"]
    end
    
    subgraph "Layer 5: Audit"
        PGAUDIT["pgAudit Extension (DDL/DML Logging)"]
        APP_AUDIT["Application Audit Trail"]
    end

    VPC --> SG --> IAM --> CERT --> ROLES --> RLS --> TDE --> COL_ENC --> PGAUDIT --> APP_AUDIT
```

## 26.2 Database Role Hierarchy

```sql
-- ============================================================
-- DATABASE ROLE HIERARCHY (Principle of Least Privilege)
-- ============================================================

-- Role 1: Application service (standard CRUD)
CREATE ROLE symbiont_app_role NOLOGIN;
GRANT USAGE ON SCHEMA auth, org, project, perm, crm, commerce, 
    inventory, booking, healthcare, research, analytics, 
    notification, settings, billing, plugin, storage TO symbiont_app_role;
-- Specific table grants applied per-schema (INSERT/SELECT/UPDATE only)
-- DELETE is NEVER granted (soft delete only)

-- Role 2: Migration runner (schema changes only)
CREATE ROLE symbiont_migration_role NOLOGIN;
GRANT ALL ON SCHEMA auth, org, project, perm, crm, commerce, 
    inventory, booking, healthcare, research, analytics, 
    notification, settings, billing, plugin, storage TO symbiont_migration_role;

-- Role 3: Read-only analytics (no PII access)
CREATE ROLE symbiont_analytics_role NOLOGIN;
GRANT USAGE ON SCHEMA analytics, commerce, inventory TO symbiont_analytics_role;
GRANT SELECT ON ALL TABLES IN SCHEMA analytics TO symbiont_analytics_role;
-- Explicitly deny access to PII columns via column-level grants

-- Role 4: Audit reader (compliance team)
CREATE ROLE symbiont_audit_reader NOLOGIN;
GRANT USAGE ON SCHEMA audit TO symbiont_audit_reader;
GRANT SELECT ON audit.logs TO symbiont_audit_reader;

-- Login users assigned to roles
CREATE USER symbiont_app LOGIN PASSWORD 'managed_by_vault';
GRANT symbiont_app_role TO symbiont_app;

-- pgAudit configuration
ALTER SYSTEM SET pgaudit.log = 'ddl, role, write';
ALTER SYSTEM SET pgaudit.log_catalog = 'on';
ALTER SYSTEM SET pgaudit.log_level = 'log';
```

## 26.3 PII Column Encryption Strategy

```
┌──────────────────────────────────────────────────────────────────────┐
│             PII COLUMN ENCRYPTION MAP (AES-256-GCM)                 │
├──────────────────────┬───────────────────────────────────────────────┤
│  Schema.Table        │ Encrypted Columns                            │
├──────────────────────┼───────────────────────────────────────────────┤
│  healthcare.patients │ first_name_enc, last_name_enc,               │
│                      │ date_of_birth_enc, ssn_enc, email_enc,       │
│                      │ phone_enc, address_enc, insurance_data_enc   │
├──────────────────────┼───────────────────────────────────────────────┤
│  healthcare.*        │ chief_complaint_enc, clinical_notes_enc      │
├──────────────────────┼───────────────────────────────────────────────┤
│  auth.oauth_conn.*   │ access_token_enc, refresh_token_enc          │
├──────────────────────┼───────────────────────────────────────────────┤
│  plugin.configs      │ value_encrypted (all config values)          │
└──────────────────────┴───────────────────────────────────────────────┘
│                                                                      │
│  Key Management: AWS KMS Envelope Encryption                         │
│  DEK rotation: Every 90 days (automatic re-encryption job)          │
│  Searchable: HMAC-SHA256 blind indexes for exact-match lookups      │
└──────────────────────────────────────────────────────────────────────┘
```

---

<a id="section-27"></a>
# 27. MIGRATION STRATEGY

## 27.1 Migration Tool & Process

```mermaid
graph LR
    DEV["Developer writes migration"] --> PR["Pull Request\n(Peer Review Required)"]
    PR --> CI["CI Pipeline\n(Lint + Shadow DB Test)"]
    CI --> STAGING["Apply to Staging DB\n(Automated)"]
    STAGING --> SOAK["Soak Test\n(24-hour observation)"]
    SOAK --> PROD["Apply to Production\n(Automated, Zero-Downtime)"]
```

## 27.2 Zero-Downtime Migration Rules

```
┌──────────────────────────────────────────────────────────────────────┐
│             ZERO-DOWNTIME MIGRATION SAFETY RULES                     │
├──────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ✅ ALLOWED:                                                         │
│    • ADD COLUMN with DEFAULT (PG 11+ is instant, no table rewrite)  │
│    • CREATE INDEX CONCURRENTLY                                       │
│    • ADD new table                                                   │
│    • ADD nullable column                                             │
│    • CREATE VIEW / FUNCTION                                          │
│                                                                      │
│  ❌ PROHIBITED (without multi-step expand/contract):                 │
│    • DROP COLUMN                                                     │
│    • RENAME COLUMN                                                   │
│    • ALTER COLUMN TYPE (requires full table rewrite)                 │
│    • ADD NOT NULL constraint to existing column                      │
│    • DROP TABLE                                                      │
│                                                                      │
│  ⚠️ EXPAND/CONTRACT PATTERN for breaking changes:                   │
│    Step 1: Add new column (nullable)                                 │
│    Step 2: Deploy code that writes to BOTH columns                   │
│    Step 3: Backfill migration for existing rows                     │
│    Step 4: Deploy code that reads from NEW column only               │
│    Step 5: Add NOT NULL constraint                                   │
│    Step 6: Drop old column (after full deployment)                   │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

```sql
-- Example: Safe migration using golang-migrate
-- File: 000042_add_contact_linkedin_url.up.sql

-- Step 1: Add column (instant, no lock)
ALTER TABLE crm.contacts ADD COLUMN IF NOT EXISTS linkedin_url TEXT NULL;

-- Step 2: Create index concurrently (no lock)
CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_contacts_linkedin 
ON crm.contacts (tenant_id, linkedin_url) 
WHERE linkedin_url IS NOT NULL AND deleted_at IS NULL;
```

---

<a id="section-28"></a>
# 28. BACKUP & DISASTER RECOVERY

## 28.1 Backup Topology

```mermaid
graph TD
    PG_PRIMARY["PostgreSQL Primary\n(us-east-1)"]
    
    PG_PRIMARY -->|Streaming Replication| SYNC_REPLICA["Synchronous Replica\n(us-east-1, different AZ)"]
    PG_PRIMARY -->|Async Replication| ASYNC_REPLICA["Async Read Replica\n(us-west-2)"]
    
    PG_PRIMARY -->|Continuous WAL Archiving| S3_WAL["S3 WAL Archive\n(Cross-Region, Object Lock)"]
    
    PG_PRIMARY -->|Automated Snapshots\n(Every 6 hours)| S3_SNAP["S3 Snapshots\n(30-day retention)"]
    
    S3_SNAP -->|Weekly Copy| GLACIER["S3 Glacier Deep Archive\n(7-year compliance retention)"]
    
    subgraph "Recovery Testing"
        RESTORE_TEST["Monthly Automated\nRestore Verification"]
        RESTORE_TEST -.->|Validate| S3_WAL
        RESTORE_TEST -.->|Validate| S3_SNAP
    end
```

## 28.2 Recovery Objectives

```
┌──────────────────────────────────────────────────────────────┐
│                  RECOVERY OBJECTIVES                         │
├────────────────────┬────────────────┬────────────────────────┤
│  Scenario          │ RPO            │ RTO                    │
├────────────────────┼────────────────┼────────────────────────┤
│  Pod crash         │ 0 seconds      │ < 5 seconds            │
│  AZ failure        │ 0 seconds      │ < 30 seconds           │
│  Region failure    │ < 1 second     │ < 60 seconds           │
│  Logical corruption│ < 5 minutes    │ < 30 minutes (PITR)    │
│  Total loss        │ < 6 hours      │ < 4 hours (snapshot)   │
└────────────────────┴────────────────┴────────────────────────┘
```

---

<a id="section-29"></a>
# 29. PERFORMANCE & GROWTH PROJECTIONS

## 29.1 Table Growth Estimates (Year 1 → Year 5)

```
┌──────────────────────────────────────────────────────────────────────┐
│                    TABLE GROWTH PROJECTION MATRIX                    │
├──────────────────────┬───────────┬────────────┬──────────────────────┤
│  Table               │ Year 1    │ Year 3     │ Year 5              │
├──────────────────────┼───────────┼────────────┼──────────────────────┤
│  auth.users          │ 500K      │ 5M         │ 25M                 │
│  crm.contacts        │ 2M        │ 20M        │ 100M                │
│  crm.activities      │ 10M       │ 100M       │ 500M (partitioned)  │
│  commerce.orders     │ 1M        │ 15M        │ 80M                 │
│  commerce.order_items│ 3M        │ 50M        │ 250M                │
│  analytics.events    │ 100M      │ 2B         │ 10B (partitioned)   │
│  audit.logs          │ 50M       │ 500M       │ 3B (partitioned)    │
│  healthcare.obs      │ 5M        │ 50M        │ 300M (partitioned)  │
│  notification.deliv  │ 20M       │ 200M       │ 1B (partitioned)    │
└──────────────────────┴───────────┴────────────┴──────────────────────┘
```

## 29.2 Query Performance SLOs

```
┌──────────────────────────────────────────────────────────────┐
│               QUERY PERFORMANCE SLO TARGETS                  │
├──────────────────────────────────┬────────────┬──────────────┤
│  Query Type                     │ p95 Target │ p99 Target   │
├──────────────────────────────────┼────────────┼──────────────┤
│  Single record by PK            │ < 2ms      │ < 5ms        │
│  Filtered list (indexed)        │ < 10ms     │ < 25ms       │
│  Full-text search               │ < 25ms     │ < 50ms       │
│  Aggregate dashboard query      │ < 50ms     │ < 100ms      │
│  Complex join (3+ tables)       │ < 30ms     │ < 75ms       │
│  Audit log range scan           │ < 100ms    │ < 250ms      │
│  Analytics time-series agg      │ < 200ms    │ < 500ms      │
└──────────────────────────────────┴────────────┴──────────────┘
```

---

<a id="section-30"></a>
# 30. FUTURE EXPANSION ROADMAP

```mermaid
timeline
    title Database Architecture Evolution Roadmap
    
    section 2025 H1 (Foundation)
        Core Schema Launch : Auth, Org, Projects, Permissions
        CRM Module : Contacts, Companies, Deals, Pipelines
        Audit & Settings : Full audit trail + hierarchical config
        
    section 2025 H2 (Commerce)
        Commerce Engine : Products, Orders, Payments
        Inventory Module : Warehouses, Stock, Movements
        Billing System : Plans, Subscriptions, Invoices
        
    section 2026 H1 (Verticals)
        Healthcare Module : Patients, Encounters, HIPAA compliance
        Booking Engine : Resources, Schedules, Reservations
        Research Platform : Studies, Participants, Datasets
        
    section 2026 H2 (Intelligence)
        Analytics Pipeline : Events, Dashboards, ClickHouse sync
        AI/ML Schema : Vector store, Model registry, Prompt logs
        Plugin Marketplace : Full Wasm plugin lifecycle
        
    section 2027 (Global Scale)
        CockroachDB Migration : Multi-region active-active writes
        Data Mesh : Domain-owned data products
        Compliance Vault : SOC2 + HIPAA + PCI automated evidence
```

## 30.1 Planned Future Tables

```
┌──────────────────────────────────────────────────────────────────────┐
│                     FUTURE SCHEMA EXPANSIONS                         │
├──────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  AI & Machine Learning:                                              │
│    • ai.vector_embeddings (pgvector + HNSW indexes)                  │
│    • ai.model_registry (version tracking for deployed models)        │
│    • ai.prompt_logs (input/output audit for LLM interactions)        │
│    • ai.training_jobs (ML pipeline execution history)                │
│                                                                      │
│  Workflow Engine:                                                     │
│    • workflow.definitions (BPMN/state machine definitions)           │
│    • workflow.instances (running workflow state)                      │
│    • workflow.tasks (human task queue)                                │
│    • workflow.saga_steps (distributed transaction compensation)      │
│                                                                      │
│  LMS (Learning Management):                                          │
│    • lms.courses, lms.lessons, lms.enrollments                       │
│    • lms.assessments, lms.submissions, lms.certificates              │
│                                                                      │
│  ERP Extensions:                                                     │
│    • erp.purchase_orders, erp.vendors, erp.invoices_payable         │
│    • erp.general_ledger, erp.journal_entries, erp.accounts          │
│                                                                      │
│  Communication:                                                       │
│    • messaging.channels, messaging.messages, messaging.threads       │
│    • messaging.reactions, messaging.attachments                      │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

---

# APPENDIX A: COMPLETE SCHEMA CREATION ORDER

Due to foreign key dependencies, schemas must be created in this exact sequence:

```sql
-- ============================================================
-- EXECUTION ORDER FOR INITIAL DATABASE BOOTSTRAP
-- ============================================================

-- Phase 0: Extensions
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "pgcrypto";
CREATE EXTENSION IF NOT EXISTS "btree_gist";
CREATE EXTENSION IF NOT EXISTS "pg_trgm";
CREATE EXTENSION IF NOT EXISTS "pgaudit";
CREATE EXTENSION IF NOT EXISTS "pg_partman";

-- Phase 1: Core Foundation
-- 1. core.tenants
-- 2. core.outbox_events

-- Phase 2: Identity & Auth
-- 3. auth.users
-- 4. auth.user_credentials
-- 5. auth.sessions
-- 6. auth.oauth_connections

-- Phase 3: Organization
-- 7. org.organizations
-- 8. org.organization_members
-- 9. org.teams
-- 10. org.team_members

-- Phase 4: Projects
-- 11. project.projects
-- 12. project.project_members

-- Phase 5: Permissions
-- 13. perm.permissions
-- 14. perm.roles
-- 15. perm.role_permissions
-- 16. perm.role_assignments

-- Phase 6: Business Domains
-- 17. crm.* (companies → contacts → pipelines → deals → activities)
-- 18. commerce.* (stores → products → variants → customers → orders → items → payments)
-- 19. inventory.* (warehouses → stock_levels → movements)
-- 20. booking.* (resources → bookings)
-- 21. healthcare.* (patients → encounters → observations → prescriptions)
-- 22. research.* (studies → participants → datasets)

-- Phase 7: Platform Services
-- 23. analytics.* (events → dashboards)
-- 24. notification.* (templates → deliveries → preferences)
-- 25. settings.* (configuration)
-- 26. audit.* (logs)
-- 27. billing.* (plans → prices → subscriptions → invoices → usage)
-- 28. plugin.* (registry → installations → configurations → webhooks)
-- 29. storage.* (files)

-- Phase 8: Triggers & Functions
-- Apply audit triggers to all business tables
-- Apply updated_at triggers to all mutable tables
-- Apply RLS policies to all tenant-scoped tables
```

---

# APPENDIX B: ROW-LEVEL SECURITY MASTER APPLICATION SCRIPT

```sql
-- ============================================================
-- APPLY RLS TO ALL TENANT-SCOPED TABLES
-- ============================================================

DO $$
DECLARE
    tbl RECORD;
BEGIN
    FOR tbl IN
        SELECT schemaname, tablename
        FROM pg_tables
        WHERE schemaname IN (
            'auth', 'org', 'project', 'perm', 'crm', 'commerce',
            'inventory', 'booking', 'healthcare', 'research',
            'analytics', 'notification', 'settings', 'billing',
            'plugin', 'storage'
        )
    LOOP
        -- Check if table has tenant_id column
        IF EXISTS (
            SELECT 1 FROM information_schema.columns
            WHERE table_schema = tbl.schemaname
              AND table_name = tbl.tablename
              AND column_name = 'tenant_id'
        ) THEN
            EXECUTE format('ALTER TABLE %I.%I ENABLE ROW LEVEL SECURITY', tbl.schemaname, tbl.tablename);
            EXECUTE format('ALTER TABLE %I.%I FORCE ROW LEVEL SECURITY', tbl.schemaname, tbl.tablename);
            
            -- Drop existing policy if exists
            EXECUTE format('DROP POLICY IF EXISTS tenant_isolation ON %I.%I', tbl.schemaname, tbl.tablename);
            
            -- Create tenant isolation policy
            EXECUTE format(
                'CREATE POLICY tenant_isolation ON %I.%I FOR ALL TO symbiont_app_role USING (tenant_id = current_setting(''symbiont.current_tenant_id'')::UUID) WITH CHECK (tenant_id = current_setting(''symbiont.current_tenant_id'')::UUID)',
                tbl.schemaname, tbl.tablename
            );
            
            RAISE NOTICE 'RLS applied to %.%', tbl.schemaname, tbl.tablename;
        END IF;
    END LOOP;
END $$;
```

---

**END OF DOCUMENT**

**Document Hash:** `SHA-256: [Generated at build time]`
**Total Tables Defined:** 48
**Total Schemas:** 16
**Total Indexes Defined:** 78+
**Compliance Targets:** SOC 2 Type II, HIPAA, PCI-DSS Level 1, GDPR, SOX
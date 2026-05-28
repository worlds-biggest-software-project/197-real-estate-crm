# Data Model Suggestion 2: Event-Sourced / Audit-First (CQRS)

> Project: Real Estate CRM · Created: 2026-05-20

## Philosophy

This model treats every state change as an immutable event appended to a single event store. The event stream is the source of truth; the "current state" of any entity (a contact, a deal, a property) is a materialised projection built by replaying events. This pattern is widely used in financial systems, healthcare records, and compliance-heavy platforms where the ability to answer "what was true at time T?" is non-negotiable.

For a real estate CRM, event sourcing solves several domain-specific problems naturally. Agents need to understand the full history of a lead — every call, email, score change, stage transition, and property view — not just the current snapshot. Brokerages face regulatory audits (TCPA, CCPA) that require proving exactly what happened and when. AI systems benefit from rich temporal event data for lead scoring and behavioural prediction. And transaction coordination demands a complete trail of every document, deadline change, and approval.

The architecture uses CQRS (Command Query Responsibility Segregation): writes go to the event store, reads come from materialised views optimised for each query pattern. This separation allows the read models to be denormalised, cached, and rebuilt without losing the authoritative event history.

**Best for:** Deployments that require tamper-proof audit trails, temporal queries, AI training on historical behavioural data, and regulatory compliance (TCPA, CCPA).

**Trade-offs:**
- (+) Complete, immutable audit trail — every change is permanently recorded with timestamp, actor, and context
- (+) Temporal queries are natural — "what was this lead's score on March 15?" is a simple event replay
- (+) AI/ML training data — the event stream is a rich source of behavioural patterns for lead scoring models
- (+) Projections can be rebuilt — if a read model has a bug, replay events to correct it without data loss
- (+) Excellent for debugging — every state transition is traceable
- (-) Higher write complexity — every mutation requires creating an event, then updating projections
- (-) Eventual consistency between event store and read models (typically milliseconds, but not zero)
- (-) More infrastructure — requires event store, projection builders, and materialised read models
- (-) Harder to query ad-hoc across entities without pre-built projections
- (-) Event schema evolution requires versioning and upcasting logic

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| RESO Data Dictionary 2.x | Read model `properties_view` fields map to RESO field names; MLS sync events carry RESO-aligned payloads |
| RESO Web API / OData v4 | API layer serves from read models; OData `$filter`/`$select` supported on materialised views |
| ISO 8601 | All event timestamps in UTC ISO 8601 format; temporal queries use ISO date ranges |
| MISMO 3.6 | Transaction milestone events align with MISMO transaction event taxonomy |
| CAN-SPAM / TCPA | Consent events create an immutable, timestamped consent record — ideal for regulatory proof |
| CCPA / CPRA | Event replay can reconstruct exactly what data was held at any point in time for data subject access requests |
| CloudEvents 1.0 | Event envelope structure follows CloudEvents spec for interoperability with external event systems |
| OpenAPI 3.x | Command endpoints (write) and query endpoints (read) documented separately in the OpenAPI spec |

---

## Event Store (Core)

```sql
-- The single, append-only event store
-- This is the ONLY source of truth in the system
CREATE TABLE events (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    aggregate_type  VARCHAR(50) NOT NULL,  -- 'contact', 'deal', 'property', 'transaction', 'campaign', 'user'
    aggregate_id    UUID NOT NULL,         -- the entity this event belongs to
    org_id          UUID NOT NULL,         -- tenant isolation
    event_type      VARCHAR(100) NOT NULL, -- e.g., 'contact.created', 'deal.stage_changed', 'lead.scored'
    event_version   INTEGER NOT NULL DEFAULT 1,  -- schema version for upcasting
    payload         JSONB NOT NULL,        -- event-specific data
    metadata        JSONB NOT NULL DEFAULT '{}',  -- actor, ip, user_agent, correlation_id
    caused_by       UUID,                  -- the event that triggered this event (causation chain)
    sequence_number BIGSERIAL,             -- global ordering guarantee
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    
    -- Optimistic concurrency: ensure no two events for the same aggregate have the same version
    aggregate_version INTEGER NOT NULL
);

-- Primary query patterns on the event store
CREATE UNIQUE INDEX idx_events_aggregate_version 
    ON events(aggregate_type, aggregate_id, aggregate_version);
CREATE INDEX idx_events_aggregate ON events(aggregate_type, aggregate_id, sequence_number);
CREATE INDEX idx_events_org_type ON events(org_id, event_type, created_at);
CREATE INDEX idx_events_org_time ON events(org_id, created_at);
CREATE INDEX idx_events_sequence ON events(sequence_number);
CREATE INDEX idx_events_caused_by ON events(caused_by) WHERE caused_by IS NOT NULL;

-- Partition by month for performance at scale
-- (In production, use declarative partitioning on created_at)

-- Event type registry (documentation table, not enforced)
CREATE TABLE event_type_registry (
    event_type      VARCHAR(100) PRIMARY KEY,
    aggregate_type  VARCHAR(50) NOT NULL,
    description     TEXT,
    payload_schema  JSONB,  -- JSON Schema defining the expected payload structure
    introduced_in   VARCHAR(20),  -- version when this event type was added
    deprecated_in   VARCHAR(20),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Snapshot store (performance optimisation — cache aggregate state at a point in time)
CREATE TABLE snapshots (
    aggregate_type  VARCHAR(50) NOT NULL,
    aggregate_id    UUID NOT NULL,
    aggregate_version INTEGER NOT NULL,
    state           JSONB NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (aggregate_type, aggregate_id)
);
```

### Example Event Payloads

```sql
-- Event: contact.created
-- {
--   "first_name": "Sarah",
--   "last_name": "Johnson",
--   "email": "sarah@example.com",
--   "phone_primary": "+15551234567",
--   "contact_type": "lead",
--   "buyer_seller": "buyer",
--   "lead_source": "zillow",
--   "lead_source_detail": "123 Oak St listing inquiry"
-- }
-- metadata: {"actor_id": "system", "source": "zillow_webhook", "ip": "203.0.113.42"}

-- Event: deal.stage_changed
-- {
--   "previous_stage_id": "uuid-stage-inquiry",
--   "previous_stage_name": "Initial Inquiry",
--   "new_stage_id": "uuid-stage-showing",
--   "new_stage_name": "Showing Scheduled",
--   "reason": "Agent scheduled first showing"
-- }
-- metadata: {"actor_id": "uuid-agent-jane", "correlation_id": "uuid-showing-request"}

-- Event: lead.scored
-- {
--   "previous_score": 45,
--   "new_score": 72,
--   "model_version": "v2.3",
--   "factors": {
--     "email_engagement": 25,
--     "property_views": 30,
--     "response_speed": 12,
--     "market_timing": 5
--   }
-- }
-- metadata: {"actor_id": "system:ai-scorer", "model_run_id": "run-2026-05-20-001"}

-- Event: consent.granted
-- {
--   "channel": "sms",
--   "consent_type": "express_written",
--   "consented_to_user_id": "uuid-agent-jane",
--   "source": "web_form",
--   "ip_address": "198.51.100.12",
--   "form_url": "https://example.com/contact-us"
-- }
-- metadata: {"actor_id": "uuid-lead-sarah", "source": "web_form"}

-- Event: transaction.milestone_reached
-- {
--   "milestone": "inspection_complete",
--   "previous_status": "inspection",
--   "new_status": "appraisal",
--   "inspection_result": "passed_with_repairs",
--   "repair_credit_requested": 5000.00
-- }
-- metadata: {"actor_id": "uuid-tc-maria", "document_id": "uuid-inspection-report"}
```

---

## Read Models (Materialised Projections)

These tables are built and maintained by projection handlers that consume events from the event store. They can be dropped and rebuilt at any time by replaying events.

```sql
-- ============================================================
-- READ MODEL: Contacts (current state)
-- Built from: contact.created, contact.updated, contact.merged,
--             contact.tagged, contact.untagged, lead.scored,
--             contact.assigned, contact.contacted
-- ============================================================
CREATE TABLE contacts_view (
    id              UUID PRIMARY KEY,
    org_id          UUID NOT NULL,
    first_name      VARCHAR(100),
    last_name       VARCHAR(100),
    email           VARCHAR(255),
    phone_primary   VARCHAR(30),
    phone_secondary VARCHAR(30),
    contact_type    VARCHAR(50),
    buyer_seller    VARCHAR(20),
    lead_source     VARCHAR(100),
    lead_source_detail VARCHAR(255),
    lead_score      INTEGER DEFAULT 0,
    lead_temperature VARCHAR(20),
    assigned_user_id UUID,
    assigned_user_name VARCHAR(200),  -- denormalised for display
    address_line1   VARCHAR(255),
    city            VARCHAR(100),
    state_province  VARCHAR(100),
    postal_code     VARCHAR(20),
    tags            TEXT[],           -- denormalised array of tag names
    last_contacted_at TIMESTAMPTZ,
    last_contacted_channel VARCHAR(20),
    next_followup_at TIMESTAMPTZ,
    total_communications INTEGER DEFAULT 0,
    total_showings  INTEGER DEFAULT 0,
    total_property_views INTEGER DEFAULT 0,
    days_since_last_contact INTEGER,
    current_version INTEGER NOT NULL,  -- matches latest aggregate_version
    created_at      TIMESTAMPTZ NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL
);
CREATE INDEX idx_contacts_v_org ON contacts_view(org_id);
CREATE INDEX idx_contacts_v_assigned ON contacts_view(org_id, assigned_user_id);
CREATE INDEX idx_contacts_v_score ON contacts_view(org_id, lead_score DESC);
CREATE INDEX idx_contacts_v_email ON contacts_view(org_id, email);
CREATE INDEX idx_contacts_v_followup ON contacts_view(org_id, next_followup_at) WHERE next_followup_at IS NOT NULL;
CREATE INDEX idx_contacts_v_tags ON contacts_view USING gin(tags);

-- ============================================================
-- READ MODEL: Deals Pipeline (current state)
-- Built from: deal.created, deal.stage_changed, deal.value_updated,
--             deal.assigned, deal.closed_won, deal.closed_lost
-- ============================================================
CREATE TABLE deals_view (
    id              UUID PRIMARY KEY,
    org_id          UUID NOT NULL,
    contact_id      UUID NOT NULL,
    contact_name    VARCHAR(200),     -- denormalised
    property_id     UUID,
    property_address VARCHAR(500),    -- denormalised
    pipeline_id     UUID NOT NULL,
    pipeline_name   VARCHAR(100),     -- denormalised
    stage_id        UUID NOT NULL,
    stage_name      VARCHAR(100),     -- denormalised
    stage_order     INTEGER,
    assigned_user_id UUID,
    assigned_user_name VARCHAR(200),  -- denormalised
    title           VARCHAR(255),
    deal_type       VARCHAR(30),
    deal_value      NUMERIC(12,2),
    commission_rate NUMERIC(5,4),
    commission_amount NUMERIC(10,2),
    expected_close_date DATE,
    actual_close_date DATE,
    probability     INTEGER,
    days_in_stage   INTEGER,          -- computed
    total_days      INTEGER,          -- computed: days since deal created
    is_closed       BOOLEAN DEFAULT FALSE,
    is_won          BOOLEAN DEFAULT FALSE,
    lost_reason     VARCHAR(255),
    current_version INTEGER NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL
);
CREATE INDEX idx_deals_v_org ON deals_view(org_id);
CREATE INDEX idx_deals_v_pipeline ON deals_view(org_id, pipeline_id, stage_order);
CREATE INDEX idx_deals_v_assigned ON deals_view(org_id, assigned_user_id);
CREATE INDEX idx_deals_v_close ON deals_view(org_id, expected_close_date) WHERE NOT is_closed;

-- ============================================================
-- READ MODEL: Properties (current state)
-- Built from: property.created, property.updated, property.mls_synced,
--             property.status_changed, property.price_changed
-- ============================================================
CREATE TABLE properties_view (
    id              UUID PRIMARY KEY,
    org_id          UUID NOT NULL,
    mls_id          VARCHAR(50),
    mls_source      VARCHAR(100),
    standard_status VARCHAR(30),       -- RESO: StandardStatus
    property_type   VARCHAR(50),       -- RESO: PropertyType
    list_price      NUMERIC(12,2),     -- RESO: ListPrice
    close_price     NUMERIC(12,2),
    address_full    VARCHAR(500),      -- denormalised full address string
    city            VARCHAR(100),
    state_province  VARCHAR(100),
    postal_code     VARCHAR(20),
    latitude        NUMERIC(10,7),
    longitude       NUMERIC(10,7),
    bedrooms        INTEGER,
    bathrooms_full  INTEGER,
    bathrooms_half  INTEGER,
    living_area     INTEGER,
    year_built      INTEGER,
    list_date       DATE,
    close_date      DATE,
    days_on_market  INTEGER,
    photo_count     INTEGER DEFAULT 0,
    primary_photo_url VARCHAR(1000),   -- denormalised
    price_change_count INTEGER DEFAULT 0,
    interested_contacts_count INTEGER DEFAULT 0,
    current_version INTEGER NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL
);
CREATE INDEX idx_properties_v_org ON properties_view(org_id);
CREATE INDEX idx_properties_v_status ON properties_view(org_id, standard_status);
CREATE INDEX idx_properties_v_price ON properties_view(org_id, list_price);
CREATE INDEX idx_properties_v_mls ON properties_view(mls_source, mls_id);

-- ============================================================
-- READ MODEL: Transactions (current state)
-- Built from: transaction.created, transaction.status_changed,
--             transaction.milestone_reached, transaction.document_added,
--             transaction.checklist_item_completed, transaction.closed
-- ============================================================
CREATE TABLE transactions_view (
    id              UUID PRIMARY KEY,
    org_id          UUID NOT NULL,
    deal_id         UUID,
    property_id     UUID NOT NULL,
    property_address VARCHAR(500),
    transaction_type VARCHAR(30),
    status          VARCHAR(30),
    contract_date   DATE,
    contract_price  NUMERIC(12,2),
    closing_date    DATE,
    actual_closing_date DATE,
    buyer_name      VARCHAR(200),
    seller_name     VARCHAR(200),
    listing_agent_name VARCHAR(200),
    buying_agent_name VARCHAR(200),
    tc_name         VARCHAR(200),
    checklist_total INTEGER DEFAULT 0,
    checklist_completed INTEGER DEFAULT 0,
    checklist_pct   NUMERIC(5,2) DEFAULT 0,
    document_count  INTEGER DEFAULT 0,
    days_to_close   INTEGER,
    overdue_items   INTEGER DEFAULT 0,
    next_deadline   DATE,
    next_deadline_label VARCHAR(100),
    current_version INTEGER NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL
);
CREATE INDEX idx_transactions_v_org ON transactions_view(org_id);
CREATE INDEX idx_transactions_v_status ON transactions_view(org_id, status);
CREATE INDEX idx_transactions_v_closing ON transactions_view(org_id, closing_date);

-- ============================================================
-- READ MODEL: Activity Timeline (per contact)
-- Built from: ALL events where aggregate_id = contact_id or related entity
-- ============================================================
CREATE TABLE contact_timeline_view (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL,
    contact_id      UUID NOT NULL,
    event_id        UUID NOT NULL,     -- reference back to event store
    event_type      VARCHAR(100) NOT NULL,
    event_category  VARCHAR(30) NOT NULL,  -- 'communication', 'pipeline', 'property', 'ai', 'system'
    summary         TEXT NOT NULL,     -- human-readable: "Email opened: 'New listings in your area'"
    actor_name      VARCHAR(200),
    related_entity_type VARCHAR(50),
    related_entity_id UUID,
    occurred_at     TIMESTAMPTZ NOT NULL
);
CREATE INDEX idx_timeline_contact ON contact_timeline_view(contact_id, occurred_at DESC);
CREATE INDEX idx_timeline_org ON contact_timeline_view(org_id, occurred_at DESC);

-- ============================================================
-- READ MODEL: Agent Performance Dashboard
-- Built from: deal.created, deal.closed_won, communication.sent,
--             appointment.completed, lead.assigned
-- ============================================================
CREATE TABLE agent_performance_view (
    user_id         UUID NOT NULL,
    org_id          UUID NOT NULL,
    period_start    DATE NOT NULL,     -- monthly rollup
    leads_received  INTEGER DEFAULT 0,
    leads_contacted_within_60s INTEGER DEFAULT 0,
    avg_response_time_seconds INTEGER,
    calls_made      INTEGER DEFAULT 0,
    emails_sent     INTEGER DEFAULT 0,
    sms_sent        INTEGER DEFAULT 0,
    showings_completed INTEGER DEFAULT 0,
    deals_created   INTEGER DEFAULT 0,
    deals_closed    INTEGER DEFAULT 0,
    total_volume    NUMERIC(14,2) DEFAULT 0,
    total_commission NUMERIC(12,2) DEFAULT 0,
    avg_days_to_close INTEGER,
    conversion_rate NUMERIC(5,4),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (user_id, period_start)
);
CREATE INDEX idx_agent_perf_org ON agent_performance_view(org_id, period_start);
```

---

## Command Processing Infrastructure

```sql
-- Command log (optional: track every command for debugging)
CREATE TABLE commands (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL,
    command_type    VARCHAR(100) NOT NULL,  -- 'CreateContact', 'ChangeStage', 'SendEmail'
    aggregate_type  VARCHAR(50),
    aggregate_id    UUID,
    payload         JSONB NOT NULL,
    actor_id        UUID,
    status          VARCHAR(20) NOT NULL CHECK (status IN ('received', 'processed', 'failed', 'rejected')),
    error_message   TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    processed_at    TIMESTAMPTZ
);
CREATE INDEX idx_commands_org ON commands(org_id, created_at DESC);

-- Projection checkpoints (track how far each projection has processed)
CREATE TABLE projection_checkpoints (
    projection_name VARCHAR(100) PRIMARY KEY,
    last_sequence_number BIGINT NOT NULL DEFAULT 0,
    last_processed_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    status          VARCHAR(20) NOT NULL DEFAULT 'running',
    error_message   TEXT
);

-- Idempotency keys (prevent duplicate command processing)
CREATE TABLE idempotency_keys (
    key             VARCHAR(255) PRIMARY KEY,
    command_id      UUID NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    expires_at      TIMESTAMPTZ NOT NULL DEFAULT (now() + INTERVAL '24 hours')
);
CREATE INDEX idx_idempotency_expires ON idempotency_keys(expires_at);
```

---

## Supporting Read Models

```sql
-- Consent state (built from consent.granted, consent.revoked events)
CREATE TABLE consent_state_view (
    contact_id      UUID NOT NULL,
    channel         VARCHAR(20) NOT NULL,
    consented_to_user_id UUID,
    is_active       BOOLEAN NOT NULL,
    consent_type    VARCHAR(30),
    consent_given_at TIMESTAMPTZ,
    consent_revoked_at TIMESTAMPTZ,
    consent_source  VARCHAR(255),
    PRIMARY KEY (contact_id, channel, consented_to_user_id)
);

-- Organisation / user reference data (built from org/user events)
CREATE TABLE organisations_view (
    id              UUID PRIMARY KEY,
    name            VARCHAR(255),
    slug            VARCHAR(100),
    org_type        VARCHAR(50),
    timezone        VARCHAR(50),
    settings        JSONB,
    created_at      TIMESTAMPTZ,
    updated_at      TIMESTAMPTZ
);

CREATE TABLE users_view (
    id              UUID PRIMARY KEY,
    org_id          UUID NOT NULL,
    email           VARCHAR(255),
    first_name      VARCHAR(100),
    last_name       VARCHAR(100),
    role            VARCHAR(50),
    is_active       BOOLEAN,
    created_at      TIMESTAMPTZ,
    updated_at      TIMESTAMPTZ
);
```

---

## Example Queries

### Temporal query: "What was this lead's score on March 15?"

```sql
SELECT payload->>'new_score' AS score,
       payload->'factors' AS score_factors,
       created_at
FROM events
WHERE aggregate_type = 'contact'
  AND aggregate_id = '{{contact_id}}'
  AND event_type = 'lead.scored'
  AND created_at <= '2026-03-15T23:59:59Z'
ORDER BY created_at DESC
LIMIT 1;
```

### Rebuild contact state from events

```sql
SELECT event_type, payload, created_at
FROM events
WHERE aggregate_type = 'contact'
  AND aggregate_id = '{{contact_id}}'
ORDER BY aggregate_version ASC;
-- Application code replays these events to reconstruct current state
```

### Audit query: "Show all changes to this deal in the last 30 days"

```sql
SELECT event_type,
       payload,
       metadata->>'actor_id' AS actor,
       created_at
FROM events
WHERE aggregate_type = 'deal'
  AND aggregate_id = '{{deal_id}}'
  AND created_at >= now() - INTERVAL '30 days'
ORDER BY created_at ASC;
```

### Speed-to-lead metric from events

```sql
WITH lead_created AS (
    SELECT aggregate_id AS contact_id,
           created_at AS lead_time
    FROM events
    WHERE event_type = 'contact.created'
      AND org_id = '{{org_id}}'
      AND created_at >= '2026-05-01'
),
first_response AS (
    SELECT aggregate_id AS contact_id,
           MIN(created_at) AS response_time
    FROM events
    WHERE event_type IN ('communication.email_sent', 'communication.sms_sent')
      AND org_id = '{{org_id}}'
      AND created_at >= '2026-05-01'
    GROUP BY aggregate_id
)
SELECT AVG(EXTRACT(EPOCH FROM (fr.response_time - lc.lead_time))) AS avg_response_seconds,
       COUNT(*) FILTER (WHERE fr.response_time - lc.lead_time <= INTERVAL '60 seconds') AS within_60s,
       COUNT(*) AS total_leads
FROM lead_created lc
LEFT JOIN first_response fr ON lc.contact_id = fr.contact_id;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Store (core) | 3 | events, event_type_registry, snapshots |
| Command Infrastructure | 3 | commands, projection_checkpoints, idempotency_keys |
| Read Model: Contacts | 1 | contacts_view |
| Read Model: Deals | 1 | deals_view |
| Read Model: Properties | 1 | properties_view |
| Read Model: Transactions | 1 | transactions_view |
| Read Model: Timeline | 1 | contact_timeline_view |
| Read Model: Analytics | 1 | agent_performance_view |
| Read Model: Supporting | 3 | consent_state_view, organisations_view, users_view |
| **Total** | **15** | 3 core + 3 infra + 9 read models |

---

## Key Design Decisions

1. **Single `events` table as the sole source of truth** — all mutations flow through event creation. Read models are disposable projections that can be rebuilt by replaying the event stream. This guarantees a complete, tamper-proof history.

2. **Optimistic concurrency via `aggregate_version`** — the unique index on `(aggregate_type, aggregate_id, aggregate_version)` prevents conflicting concurrent writes to the same aggregate. If two agents update the same contact simultaneously, one will receive a concurrency conflict and must retry.

3. **CloudEvents-aligned envelope** — the event structure (`id`, `type`, `source`, `time`, `data`) aligns with the CloudEvents 1.0 specification, making it straightforward to publish events to external systems (Kafka, webhooks, MCP endpoints).

4. **Denormalised read models** — each read model is optimised for a specific UI view or API query pattern. `deals_view` includes `contact_name` and `property_address` so the pipeline board renders with a single query, no joins needed.

5. **Projection checkpoints** — each projection handler tracks its last-processed sequence number, enabling crash recovery and parallel projection processing without data loss.

6. **Snapshot store for performance** — for contacts with thousands of events (high-activity leads), snapshots cache the aggregate state at a known version, so replay only needs to process events after the snapshot.

7. **Consent as immutable events** — consent grants and revocations are events, not mutable rows. This creates a permanent, timestamped record that satisfies TCPA and CCPA audit requirements without relying on a separate audit log.

8. **Event-driven AI scoring** — lead scoring events include the model version and factor breakdown, enabling A/B testing of scoring models and historical analysis of model accuracy against actual conversion outcomes.

9. **Low table count (15 vs 35 in normalised model)** — the event store absorbs most structural complexity. Adding a new entity type means defining new event types and a new read model, not migrating a dozen tables.

10. **Monthly partitioning strategy** — the `events` table should be partitioned by `created_at` month in production. Old partitions can be moved to cheaper storage or archived while keeping recent events on fast SSDs.

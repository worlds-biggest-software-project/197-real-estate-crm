# Data Model Suggestion 4: Graph-Relational Hybrid

> Project: Real Estate CRM · Created: 2026-05-20

## Philosophy

This model uses a property graph layer (implemented as `graph_nodes` and `graph_edges` tables in PostgreSQL) for relationship-heavy queries, while keeping operational CRUD data in conventional relational tables. The graph captures the dense, multi-hop relationship network that is central to real estate: referral chains, agent-client relationships, contact-property-showing connections, team hierarchies, and co-listing/co-buying arrangements.

Real estate is fundamentally a relationship business. An agent's database is a network: past clients refer new clients, who become buyers linked to properties listed by other agents at the same brokerage, whose transactions involve lenders, inspectors, and title companies who also serve other clients in the network. The value of this network — and the AI insights that can be extracted from it — is poorly served by traditional relational joins that max out at 3-4 hops before becoming unwieldy. A graph model makes queries like "find all contacts within 2 degrees of separation from my top 10 clients" or "which referral sources have generated the most closed transactions within 3 hops?" trivial.

The hybrid approach keeps transactional data (deals, communications, campaigns) in relational tables optimised for CRUD operations, while projecting entity relationships into the graph layer for traversal queries. The graph can be rebuilt from relational data at any time — it is an index over relationships, not a separate source of truth.

**Best for:** Brokerages and teams where referral networks, sphere-of-influence marketing, and relationship intelligence are competitive advantages; deployments that want AI-powered relationship scoring and network analysis.

**Trade-offs:**
- (+) Multi-hop relationship queries are natural and fast (referral chains, sphere of influence)
- (+) AI/ML relationship features: network centrality, influence scoring, community detection
- (+) Referral attribution across unlimited depth — trace the original referral source through N generations
- (+) Conflict-of-interest detection for dual agency scenarios
- (+) Co-listing, co-buying, and team collaboration modelled as graph edges
- (+) Visual network graph UIs are compelling for agents ("your sphere of influence")
- (-) Two data layers to maintain — relational tables AND graph projections
- (-) Graph queries require different skills and mental models from SQL
- (-) PostgreSQL-based graph (recursive CTEs, ltree) is slower than native graph databases for large traversals
- (-) Edge synchronisation adds write-path complexity
- (-) Less mature tooling for PostgreSQL-as-graph compared to Neo4j or Amazon Neptune

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| RESO Data Dictionary 2.x | Relational `properties` table maps to RESO fields; graph edges link agents to listings using RESO Member/Office identifiers |
| RESO Web API / OData v4 | API layer serves from relational tables; graph queries exposed via custom API endpoints |
| ISO 3166-1/2 | Location nodes in graph carry ISO country/subdivision codes |
| MISMO 3.6 | Transaction milestone data in relational tables; transaction-party relationships as graph edges |
| CAN-SPAM / TCPA | Consent tracking in relational tables (not graph) |
| W3C RDF / Property Graph Model | Graph schema follows the Labeled Property Graph model (nodes with labels and properties, directed edges with types and properties) |
| OpenAPI 3.x | Relational CRUD endpoints + graph traversal endpoints documented in separate API sections |

---

## Graph Layer

```sql
-- ============================================================
-- GRAPH LAYER: Nodes and Edges
-- Implements a labeled property graph in PostgreSQL
-- ============================================================

-- Graph nodes (every entity that participates in relationships)
CREATE TABLE graph_nodes (
    id              UUID PRIMARY KEY,      -- matches the entity's relational table PK
    org_id          UUID NOT NULL,
    node_type       VARCHAR(50) NOT NULL,  -- 'contact', 'user', 'property', 'organisation', 'vendor', 'location'
    label           VARCHAR(255) NOT NULL, -- display label: "Sarah Johnson", "123 Oak St", "Chase Home Lending"
    properties      JSONB NOT NULL DEFAULT '{}',
    -- Cached key attributes for graph-only queries without joining relational tables:
    -- Contact: {"email": "...", "phone": "...", "contact_type": "lead", "lead_score": 72}
    -- Property: {"address": "123 Oak St", "city": "Pasadena", "list_price": 750000, "status": "Active"}
    -- User: {"role": "agent", "team": "Westside Team"}
    -- Vendor: {"vendor_type": "lender", "company": "Chase"}
    -- Location: {"type": "zip", "code": "91101", "city": "Pasadena", "state": "CA"}
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_graph_nodes_org ON graph_nodes(org_id);
CREATE INDEX idx_graph_nodes_type ON graph_nodes(org_id, node_type);
CREATE INDEX idx_graph_nodes_props ON graph_nodes USING gin(properties jsonb_path_ops);

-- Graph edges (relationships between entities)
CREATE TABLE graph_edges (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL,
    source_node_id  UUID NOT NULL REFERENCES graph_nodes(id) ON DELETE CASCADE,
    target_node_id  UUID NOT NULL REFERENCES graph_nodes(id) ON DELETE CASCADE,
    edge_type       VARCHAR(50) NOT NULL,
    -- Edge types include:
    -- 'referred_by'      — contact A was referred by contact B
    -- 'assigned_to'      — contact assigned to agent
    -- 'showed'           — agent showed property to contact
    -- 'interested_in'    — contact interested in property
    -- 'bought'           — contact bought property
    -- 'sold'             — contact sold property
    -- 'listed_by'        — property listed by agent
    -- 'co_listed_by'     — property co-listed by agent
    -- 'works_with'       — agent works with vendor (lender, inspector, etc.)
    -- 'member_of'        — user is member of team/org
    -- 'manages'          — broker manages agent
    -- 'knows'            — social/professional connection
    -- 'lives_in'         — contact lives in location
    -- 'targets'          — contact is searching in location
    
    weight          NUMERIC(5,2) DEFAULT 1.0,  -- relationship strength/recency score
    properties      JSONB NOT NULL DEFAULT '{}',
    -- Edge-specific data:
    -- referred_by: {"referral_date": "2026-01-15", "referral_type": "past_client", "resulting_deal_value": 800000}
    -- showed: {"showing_date": "2026-05-18", "feedback": "Loved the kitchen", "interested": true}
    -- bought: {"close_date": "2026-03-01", "price": 750000, "transaction_id": "uuid"}
    -- works_with: {"relationship_since": "2024-06-01", "deals_together": 12, "avg_rating": 4.8}
    
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_graph_edges_org ON graph_edges(org_id);
CREATE INDEX idx_graph_edges_source ON graph_edges(source_node_id, edge_type);
CREATE INDEX idx_graph_edges_target ON graph_edges(target_node_id, edge_type);
CREATE INDEX idx_graph_edges_type ON graph_edges(org_id, edge_type);
CREATE INDEX idx_graph_edges_props ON graph_edges USING gin(properties jsonb_path_ops);

-- Prevent duplicate edges of the same type between the same nodes
CREATE UNIQUE INDEX idx_graph_edges_unique 
    ON graph_edges(source_node_id, target_node_id, edge_type) 
    WHERE is_active = TRUE;
```

---

## Relational Layer (Operational CRUD)

```sql
-- ============================================================
-- RELATIONAL LAYER: Standard operational tables
-- These are the source of truth; graph layer is a projection
-- ============================================================

CREATE TABLE organisations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) UNIQUE NOT NULL,
    org_type        VARCHAR(50) NOT NULL,
    parent_org_id   UUID REFERENCES organisations(id),
    license_number  VARCHAR(100),
    phone           VARCHAR(30),
    email           VARCHAR(255),
    website         VARCHAR(500),
    timezone        VARCHAR(50) DEFAULT 'America/New_York',
    settings        JSONB DEFAULT '{}',
    address         JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    email           VARCHAR(255) NOT NULL,
    password_hash   VARCHAR(255),
    first_name      VARCHAR(100) NOT NULL,
    last_name       VARCHAR(100) NOT NULL,
    phone           VARCHAR(30),
    role            VARCHAR(50) NOT NULL,
    license_number  VARCHAR(100),
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    profile         JSONB DEFAULT '{}',
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(org_id, email)
);
CREATE INDEX idx_users_org ON users(org_id);
CREATE INDEX idx_users_email ON users(email);

CREATE TABLE teams (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    name            VARCHAR(255) NOT NULL,
    lead_user_id    UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE team_members (
    team_id         UUID NOT NULL REFERENCES teams(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role            VARCHAR(50) DEFAULT 'member',
    PRIMARY KEY (team_id, user_id)
);

CREATE TABLE contacts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    first_name      VARCHAR(100),
    last_name       VARCHAR(100),
    email           VARCHAR(255),
    phone_primary   VARCHAR(30),
    contact_type    VARCHAR(50) NOT NULL,
    buyer_seller    VARCHAR(20),
    lead_source     VARCHAR(100),
    lead_score      INTEGER DEFAULT 0,
    lead_temperature VARCHAR(20),
    assigned_user_id UUID REFERENCES users(id),
    referred_by_contact_id UUID REFERENCES contacts(id),  -- direct referral link
    last_contacted_at TIMESTAMPTZ,
    next_followup_at TIMESTAMPTZ,
    tags            TEXT[] DEFAULT '{}',
    details         JSONB DEFAULT '{}',
    search_preferences JSONB DEFAULT '{}',
    ai_insights     JSONB DEFAULT '{}',
    custom_fields   JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_contacts_org ON contacts(org_id);
CREATE INDEX idx_contacts_assigned ON contacts(org_id, assigned_user_id);
CREATE INDEX idx_contacts_email ON contacts(org_id, email);
CREATE INDEX idx_contacts_score ON contacts(org_id, lead_score DESC);
CREATE INDEX idx_contacts_tags ON contacts USING gin(tags);
CREATE INDEX idx_contacts_referred ON contacts(referred_by_contact_id) WHERE referred_by_contact_id IS NOT NULL;

-- Vendors (lenders, inspectors, title companies, contractors)
-- Separate from contacts — these are B2B relationships
CREATE TABLE vendors (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    name            VARCHAR(255) NOT NULL,
    vendor_type     VARCHAR(50) NOT NULL CHECK (vendor_type IN (
        'lender', 'inspector', 'appraiser', 'title_company', 'escrow',
        'contractor', 'photographer', 'stager', 'attorney', 'other'
    )),
    company         VARCHAR(255),
    email           VARCHAR(255),
    phone           VARCHAR(30),
    website         VARCHAR(500),
    notes           TEXT,
    rating          NUMERIC(2,1),
    details         JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_vendors_org ON vendors(org_id, vendor_type);

CREATE TABLE properties (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    mls_id          VARCHAR(50),
    mls_source      VARCHAR(100),
    standard_status VARCHAR(30),
    property_type   VARCHAR(50),
    list_price      NUMERIC(12,2),
    close_price     NUMERIC(12,2),
    city            VARCHAR(100),
    state_province  VARCHAR(100),
    postal_code     VARCHAR(20),
    latitude        NUMERIC(10,7),
    longitude       NUMERIC(10,7),
    bedrooms        INTEGER,
    bathrooms_full  INTEGER,
    living_area     INTEGER,
    year_built      INTEGER,
    list_date       DATE,
    close_date      DATE,
    days_on_market  INTEGER,
    address         JSONB DEFAULT '{}',
    mls_data        JSONB DEFAULT '{}',
    media           JSONB DEFAULT '[]',
    last_mls_sync_at TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_properties_org ON properties(org_id);
CREATE INDEX idx_properties_mls ON properties(mls_source, mls_id);
CREATE INDEX idx_properties_status ON properties(org_id, standard_status);
CREATE INDEX idx_properties_price ON properties(org_id, list_price);
CREATE INDEX idx_properties_location ON properties(org_id, state_province, city);

CREATE TABLE pipelines (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    name            VARCHAR(100) NOT NULL,
    pipeline_type   VARCHAR(30) NOT NULL,
    stages          JSONB NOT NULL DEFAULT '[]',
    is_default      BOOLEAN DEFAULT FALSE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE deals (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    contact_id      UUID NOT NULL REFERENCES contacts(id),
    property_id     UUID REFERENCES properties(id),
    pipeline_id     UUID NOT NULL REFERENCES pipelines(id),
    stage_id        VARCHAR(100) NOT NULL,
    assigned_user_id UUID REFERENCES users(id),
    title           VARCHAR(255) NOT NULL,
    deal_type       VARCHAR(30),
    deal_value      NUMERIC(12,2),
    expected_close_date DATE,
    actual_close_date DATE,
    is_closed       BOOLEAN DEFAULT FALSE,
    is_won          BOOLEAN DEFAULT FALSE,
    financials      JSONB DEFAULT '{}',
    metadata        JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_deals_org ON deals(org_id);
CREATE INDEX idx_deals_contact ON deals(contact_id);
CREATE INDEX idx_deals_assigned ON deals(org_id, assigned_user_id);

CREATE TABLE transactions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    deal_id         UUID REFERENCES deals(id),
    property_id     UUID NOT NULL REFERENCES properties(id),
    transaction_type VARCHAR(30) NOT NULL,
    status          VARCHAR(30) NOT NULL,
    contract_date   DATE,
    contract_price  NUMERIC(12,2),
    closing_date    DATE,
    actual_closing_date DATE,
    buyer_contact_id UUID REFERENCES contacts(id),
    seller_contact_id UUID REFERENCES contacts(id),
    parties         JSONB DEFAULT '{}',
    financing       JSONB DEFAULT '{}',
    deadlines       JSONB DEFAULT '{}',
    checklist       JSONB DEFAULT '[]',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_transactions_org ON transactions(org_id);
CREATE INDEX idx_transactions_status ON transactions(org_id, status);

CREATE TABLE communications (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    contact_id      UUID NOT NULL REFERENCES contacts(id),
    user_id         UUID REFERENCES users(id),
    channel         VARCHAR(20) NOT NULL,
    direction       VARCHAR(10) NOT NULL,
    status          VARCHAR(20) NOT NULL,
    sent_at         TIMESTAMPTZ,
    content         JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_comms_contact ON communications(contact_id, created_at DESC);

CREATE TABLE campaigns (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    name            VARCHAR(255) NOT NULL,
    campaign_type   VARCHAR(30) NOT NULL,
    status          VARCHAR(20) NOT NULL,
    steps           JSONB DEFAULT '[]',
    stats           JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE campaign_enrolments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    campaign_id     UUID NOT NULL REFERENCES campaigns(id) ON DELETE CASCADE,
    contact_id      UUID NOT NULL REFERENCES contacts(id) ON DELETE CASCADE,
    current_step    INTEGER DEFAULT 0,
    status          VARCHAR(20) NOT NULL,
    enrolled_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(campaign_id, contact_id)
);

CREATE TABLE communication_consents (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contact_id      UUID NOT NULL REFERENCES contacts(id) ON DELETE CASCADE,
    channel         VARCHAR(20) NOT NULL,
    consent_type    VARCHAR(30) NOT NULL,
    consented_to_user_id UUID REFERENCES users(id),
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    consent_given_at TIMESTAMPTZ NOT NULL,
    details         JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_consents_contact ON communication_consents(contact_id, channel, is_active);

CREATE TABLE activities (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    user_id         UUID REFERENCES users(id),
    contact_id      UUID REFERENCES contacts(id),
    deal_id         UUID REFERENCES deals(id),
    activity_type   VARCHAR(30) NOT NULL,
    title           VARCHAR(255) NOT NULL,
    due_date        TIMESTAMPTZ,
    is_completed    BOOLEAN DEFAULT FALSE,
    details         JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_activities_user ON activities(user_id, is_completed, due_date);
CREATE INDEX idx_activities_contact ON activities(contact_id);

CREATE TABLE documents (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    transaction_id  UUID REFERENCES transactions(id),
    document_type   VARCHAR(50) NOT NULL,
    file_name       VARCHAR(255) NOT NULL,
    file_url        VARCHAR(1000) NOT NULL,
    uploaded_by     UUID REFERENCES users(id),
    metadata        JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_documents_transaction ON documents(transaction_id);

CREATE TABLE lead_routing_rules (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    name            VARCHAR(255) NOT NULL,
    priority        INTEGER DEFAULT 0,
    is_active       BOOLEAN DEFAULT TRUE,
    config          JSONB NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL,
    user_id         UUID,
    entity_type     VARCHAR(50) NOT NULL,
    entity_id       UUID NOT NULL,
    action          VARCHAR(20) NOT NULL,
    changes         JSONB,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_audit_entity ON audit_log(entity_type, entity_id);
```

---

## Graph Synchronisation Triggers

```sql
-- Trigger function: when a contact is created/updated, sync to graph_nodes
CREATE OR REPLACE FUNCTION sync_contact_to_graph() RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO graph_nodes (id, org_id, node_type, label, properties, is_active, created_at, updated_at)
    VALUES (
        NEW.id, NEW.org_id, 'contact',
        COALESCE(NEW.first_name, '') || ' ' || COALESCE(NEW.last_name, ''),
        jsonb_build_object(
            'email', NEW.email,
            'phone', NEW.phone_primary,
            'contact_type', NEW.contact_type,
            'lead_score', NEW.lead_score,
            'buyer_seller', NEW.buyer_seller,
            'lead_source', NEW.lead_source
        ),
        TRUE, now(), now()
    )
    ON CONFLICT (id) DO UPDATE SET
        label = EXCLUDED.label,
        properties = EXCLUDED.properties,
        updated_at = now();
    
    -- If referred_by is set, create a referral edge
    IF NEW.referred_by_contact_id IS NOT NULL THEN
        INSERT INTO graph_edges (org_id, source_node_id, target_node_id, edge_type, properties)
        VALUES (NEW.org_id, NEW.id, NEW.referred_by_contact_id, 'referred_by',
                jsonb_build_object('referral_date', to_char(now(), 'YYYY-MM-DD')))
        ON CONFLICT DO NOTHING;
    END IF;
    
    -- Create assignment edge
    IF NEW.assigned_user_id IS NOT NULL THEN
        INSERT INTO graph_edges (org_id, source_node_id, target_node_id, edge_type, properties)
        VALUES (NEW.org_id, NEW.id, NEW.assigned_user_id, 'assigned_to',
                jsonb_build_object('assigned_date', to_char(now(), 'YYYY-MM-DD')))
        ON CONFLICT DO NOTHING;
    END IF;
    
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_contact_graph_sync
    AFTER INSERT OR UPDATE ON contacts
    FOR EACH ROW EXECUTE FUNCTION sync_contact_to_graph();

-- Similar triggers for users, properties, vendors, transactions, deals
-- (abbreviated for space — same pattern: INSERT INTO graph_nodes ON CONFLICT DO UPDATE)

-- Trigger: when a transaction closes, create bought/sold edges
CREATE OR REPLACE FUNCTION sync_transaction_to_graph() RETURNS TRIGGER AS $$
BEGIN
    IF NEW.status = 'closed' AND (OLD IS NULL OR OLD.status != 'closed') THEN
        -- Buyer bought property
        IF NEW.buyer_contact_id IS NOT NULL THEN
            INSERT INTO graph_edges (org_id, source_node_id, target_node_id, edge_type, properties)
            VALUES (NEW.org_id, NEW.buyer_contact_id, NEW.property_id, 'bought',
                    jsonb_build_object('close_date', to_char(NEW.actual_closing_date, 'YYYY-MM-DD'),
                                       'price', NEW.contract_price, 'transaction_id', NEW.id))
            ON CONFLICT DO NOTHING;
        END IF;
        -- Seller sold property
        IF NEW.seller_contact_id IS NOT NULL THEN
            INSERT INTO graph_edges (org_id, source_node_id, target_node_id, edge_type, properties)
            VALUES (NEW.org_id, NEW.seller_contact_id, NEW.property_id, 'sold',
                    jsonb_build_object('close_date', to_char(NEW.actual_closing_date, 'YYYY-MM-DD'),
                                       'price', NEW.contract_price, 'transaction_id', NEW.id))
            ON CONFLICT DO NOTHING;
        END IF;
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_transaction_graph_sync
    AFTER INSERT OR UPDATE ON transactions
    FOR EACH ROW EXECUTE FUNCTION sync_transaction_to_graph();
```

---

## Example Graph Queries

### Referral chain: trace who referred whom, up to 5 levels deep

```sql
WITH RECURSIVE referral_chain AS (
    -- Start from a specific contact
    SELECT 
        gn.id, gn.label, gn.properties,
        0 AS depth,
        ARRAY[gn.id] AS path
    FROM graph_nodes gn
    WHERE gn.id = '{{contact_id}}'
    
    UNION ALL
    
    -- Walk UP the referral chain (who referred this person?)
    SELECT 
        gn2.id, gn2.label, gn2.properties,
        rc.depth + 1,
        rc.path || gn2.id
    FROM referral_chain rc
    JOIN graph_edges ge ON ge.source_node_id = rc.id AND ge.edge_type = 'referred_by'
    JOIN graph_nodes gn2 ON gn2.id = ge.target_node_id
    WHERE rc.depth < 5
      AND NOT gn2.id = ANY(rc.path)  -- prevent cycles
)
SELECT depth, label, properties->>'contact_type' AS contact_type
FROM referral_chain
ORDER BY depth ASC;
```

### Sphere of influence: find all contacts within 2 degrees of a contact

```sql
WITH RECURSIVE sphere AS (
    SELECT gn.id, gn.label, gn.properties, 0 AS degree, ARRAY[gn.id] AS path
    FROM graph_nodes gn WHERE gn.id = '{{contact_id}}'
    
    UNION ALL
    
    SELECT gn2.id, gn2.label, gn2.properties, s.degree + 1, s.path || gn2.id
    FROM sphere s
    JOIN graph_edges ge ON (ge.source_node_id = s.id OR ge.target_node_id = s.id)
                       AND ge.edge_type IN ('referred_by', 'knows', 'bought', 'sold')
    JOIN graph_nodes gn2 ON gn2.id = CASE 
        WHEN ge.source_node_id = s.id THEN ge.target_node_id 
        ELSE ge.source_node_id END
    WHERE s.degree < 2
      AND gn2.node_type = 'contact'
      AND NOT gn2.id = ANY(s.path)
)
SELECT DISTINCT ON (id) id, label, degree, properties
FROM sphere
WHERE degree > 0
ORDER BY id, degree ASC;
```

### Top referral sources by total downstream deal value

```sql
WITH RECURSIVE referral_tree AS (
    SELECT ge.target_node_id AS referrer_id,
           ge.source_node_id AS referred_id,
           1 AS depth
    FROM graph_edges ge
    WHERE ge.edge_type = 'referred_by'
      AND ge.org_id = '{{org_id}}'
    
    UNION ALL
    
    SELECT rt.referrer_id,
           ge.source_node_id AS referred_id,
           rt.depth + 1
    FROM referral_tree rt
    JOIN graph_edges ge ON ge.target_node_id = rt.referred_id
                       AND ge.edge_type = 'referred_by'
    WHERE rt.depth < 5
)
SELECT 
    gn.label AS referrer_name,
    gn.properties->>'contact_type' AS referrer_type,
    COUNT(DISTINCT rt.referred_id) AS total_referrals,
    COUNT(DISTINCT d.id) AS deals_generated,
    COALESCE(SUM(d.deal_value), 0) AS total_deal_value
FROM referral_tree rt
JOIN graph_nodes gn ON gn.id = rt.referrer_id
LEFT JOIN deals d ON d.contact_id = rt.referred_id AND d.is_won = TRUE
GROUP BY gn.id, gn.label, gn.properties->>'contact_type'
ORDER BY total_deal_value DESC
LIMIT 20;
```

### Agent-vendor collaboration: which lenders has this agent closed the most deals with?

```sql
SELECT 
    v.name AS vendor_name,
    v.vendor_type,
    ge.properties->>'deals_together' AS deals_together,
    ge.properties->>'avg_rating' AS avg_rating,
    ge.weight AS relationship_strength
FROM graph_edges ge
JOIN graph_nodes gn_agent ON gn_agent.id = ge.source_node_id AND gn_agent.node_type = 'user'
JOIN vendors v ON v.id = ge.target_node_id
WHERE ge.edge_type = 'works_with'
  AND ge.source_node_id = '{{agent_user_id}}'
  AND v.vendor_type = 'lender'
ORDER BY ge.weight DESC;
```

### Conflict of interest check: does this agent have relationships with both buyer and seller?

```sql
SELECT 
    ge_buyer.source_node_id AS buyer_id,
    gn_buyer.label AS buyer_name,
    ge_seller.source_node_id AS seller_id,
    gn_seller.label AS seller_name,
    '{{agent_user_id}}' AS agent_id
FROM graph_edges ge_buyer
JOIN graph_edges ge_seller ON ge_seller.target_node_id = ge_buyer.target_node_id
JOIN graph_nodes gn_buyer ON gn_buyer.id = ge_buyer.source_node_id
JOIN graph_nodes gn_seller ON gn_seller.id = ge_seller.source_node_id
WHERE ge_buyer.target_node_id = '{{agent_user_id}}'
  AND ge_buyer.edge_type = 'assigned_to'
  AND ge_seller.edge_type = 'assigned_to'
  AND ge_buyer.source_node_id != ge_seller.source_node_id
  -- Check if buyer and seller are on opposite sides of same property
  AND EXISTS (
      SELECT 1 FROM graph_edges ge_b
      WHERE ge_b.source_node_id = ge_buyer.source_node_id
        AND ge_b.edge_type = 'interested_in'
        AND ge_b.target_node_id IN (
            SELECT ge_s.target_node_id FROM graph_edges ge_s
            WHERE ge_s.source_node_id = ge_seller.source_node_id
              AND ge_s.edge_type IN ('sold', 'listed_by')
        )
  );
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Graph Layer | 2 | graph_nodes, graph_edges |
| Identity & Multi-Tenancy | 4 | organisations, users, teams, team_members |
| Contact & Lead Management | 2 | contacts, vendors |
| Property & Listings | 1 | properties |
| Pipeline & Transactions | 3 | pipelines, deals, transactions |
| Communication & Campaigns | 4 | communications, campaigns, campaign_enrolments, communication_consents |
| Activities & Routing | 2 | activities, lead_routing_rules |
| Documents & Audit | 2 | documents, audit_log |
| **Total** | **20** | 2 graph + 18 relational |

---

## Key Design Decisions

1. **Graph as a projection, not source of truth** — the relational tables own the data. Graph nodes and edges are synchronised via database triggers. The graph can be rebuilt from relational data at any time using a batch projection job, making it a risk-free addition.

2. **PostgreSQL-native graph, not a separate database** — using `graph_nodes` and `graph_edges` tables with recursive CTEs rather than Neo4j or Amazon Neptune. This keeps the stack simple (one database), avoids cross-database synchronisation, and is sufficient for the expected graph size (10K-100K nodes per org). If graph query performance becomes a bottleneck at scale, the same edge data can be exported to a native graph database.

3. **Vendor entity as a first-class concept** — unlike Models 1-3, this model gives vendors (lenders, inspectors, title companies) their own table and graph node type. This enables agent-vendor relationship tracking, preferred vendor recommendations, and vendor rating/review features — all of which are high-value real estate CRM features.

4. **Edge `weight` for relationship scoring** — the weight field enables AI-driven relationship strength scoring. Weights can be updated periodically based on recency of interaction, transaction history, and communication frequency. This powers features like "suggested contacts to nurture" and "fading relationships."

5. **Referral tracking as graph edges** — referral chains of arbitrary depth are natural graph traversals. The `referred_by` edge carries properties like referral date and resulting deal value, enabling multi-generational referral attribution that would require complex recursive CTEs on a flat relational schema.

6. **Trigger-based synchronisation** — database triggers automatically keep graph_nodes and graph_edges in sync when relational records change. This is simpler than application-level sync and ensures consistency even for direct SQL operations.

7. **Conflict-of-interest detection** — the graph makes dual-agency detection trivial: check if any agent node has `assigned_to` edges from both the buyer and seller sides of the same property. This is a compliance requirement under NAR Code of Ethics that is difficult to implement efficiently in a purely relational schema.

8. **Location nodes enable geographic analysis** — ZIP codes, cities, and neighbourhoods are graph nodes with `lives_in` and `targets` edges from contacts. This enables queries like "which ZIP codes are most connected to my sphere of influence?" for geographic farming decisions.

9. **Hybrid JSONB on relational tables** — the relational layer borrows the JSONB approach from Model 3 for variable fields, keeping the relational table count low while the graph layer handles the relationship complexity.

10. **Designed for future AI features** — the graph structure directly supports network centrality algorithms (PageRank, betweenness centrality), community detection (Louvain), and link prediction — all of which can power features like "who in your network is most likely to refer a buyer in the next 90 days?"

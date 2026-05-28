# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Real Estate CRM · Created: 2026-05-20

## Philosophy

This model follows classical third-normal-form (3NF) relational design, giving every domain concept its own table with strict foreign key constraints. Every relationship is explicit, every field has a defined type and constraint, and referential integrity is enforced at the database level. This is the approach used by enterprise CRMs like Salesforce (under the hood) and by government property registries worldwide.

The design prioritises data integrity and query flexibility over write throughput. Because every entity is a first-class table, complex cross-entity queries (e.g., "find all leads who viewed properties in ZIP 90210 that were listed by agents on my team in the last 90 days") can be expressed as standard SQL joins without denormalisation hacks. The schema aligns directly with the RESO Data Dictionary resource model, making MLS integration a matter of field mapping rather than structural transformation.

The trade-off is schema rigidity: adding a new entity type or a jurisdiction-specific field requires a migration. For a team that values data correctness and has predictable schema evolution, this is the strongest foundation.

**Best for:** Teams that prioritise data integrity, complex reporting, and direct alignment with RESO/MLS standards over rapid schema evolution.

**Trade-offs:**
- (+) Maximum referential integrity — the database prevents orphaned records and invalid relationships
- (+) Complex cross-entity queries are natural SQL joins
- (+) Direct mapping to RESO Data Dictionary resources
- (+) Well-understood by most developers; excellent tooling support
- (-) Schema changes require migrations — adding jurisdiction-specific fields is heavyweight
- (-) High table count increases migration complexity
- (-) Many-to-many junction tables add insert overhead
- (-) Less flexible for multi-region deployments where field requirements vary by jurisdiction

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| RESO Data Dictionary 2.x | `properties` table field names map directly to RESO Property resource fields (`list_price`, `living_area`, `standard_status`, `property_type`). `agents` maps to RESO Member resource. |
| RESO Web API / OData v4 | API layer can expose these tables as OData resources with native `$filter`/`$select`/`$orderby` support |
| ISO 3166-1/2 | `jurisdictions` table stores country and subdivision codes for multi-region compliance |
| MISMO 3.6 | `transactions` table includes loan-origination milestone fields aligned with MISMO transaction events |
| CAN-SPAM / TCPA | `communication_consents` table stores per-channel, per-sender consent records with timestamps |
| CCPA / CPRA | `data_subject_requests` table tracks consumer privacy rights requests with statutory deadlines |
| OAuth 2.0 / OIDC | `users` and `oauth_tokens` tables support multi-provider authentication |
| OpenAPI 3.x | Each table maps to an OpenAPI schema component for auto-generated API documentation |

---

## Core Identity & Multi-Tenancy

```sql
-- Organisations (brokerages, teams, agencies)
CREATE TABLE organisations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) UNIQUE NOT NULL,
    org_type        VARCHAR(50) NOT NULL CHECK (org_type IN ('brokerage', 'team', 'individual')),
    parent_org_id   UUID REFERENCES organisations(id),
    license_number  VARCHAR(100),
    address_line1   VARCHAR(255),
    address_line2   VARCHAR(255),
    city            VARCHAR(100),
    state_province  VARCHAR(100),
    postal_code     VARCHAR(20),
    country_code    CHAR(2) DEFAULT 'US',  -- ISO 3166-1 alpha-2
    phone           VARCHAR(30),
    email           VARCHAR(255),
    website         VARCHAR(500),
    timezone        VARCHAR(50) DEFAULT 'America/New_York',
    settings        JSONB DEFAULT '{}',    -- org-level config (branding, defaults)
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_organisations_parent ON organisations(parent_org_id);
CREATE INDEX idx_organisations_slug ON organisations(slug);

-- Users (agents, admins, TCs, brokers)
CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    email           VARCHAR(255) NOT NULL,
    password_hash   VARCHAR(255),
    first_name      VARCHAR(100) NOT NULL,
    last_name       VARCHAR(100) NOT NULL,
    phone           VARCHAR(30),
    role            VARCHAR(50) NOT NULL CHECK (role IN ('admin', 'broker', 'agent', 'tc', 'assistant', 'readonly')),
    license_number  VARCHAR(100),
    license_state   VARCHAR(10),
    avatar_url      VARCHAR(500),
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(org_id, email)
);
CREATE INDEX idx_users_org ON users(org_id);
CREATE INDEX idx_users_email ON users(email);

-- Teams within an organisation
CREATE TABLE teams (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    name            VARCHAR(255) NOT NULL,
    lead_user_id    UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE team_members (
    team_id         UUID NOT NULL REFERENCES teams(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role            VARCHAR(50) DEFAULT 'member',
    joined_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (team_id, user_id)
);
```

---

## Contact & Lead Management

```sql
-- Contacts (leads, clients, past clients, referral sources)
CREATE TABLE contacts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    first_name      VARCHAR(100),
    last_name       VARCHAR(100),
    email           VARCHAR(255),
    phone_primary   VARCHAR(30),
    phone_secondary VARCHAR(30),
    contact_type    VARCHAR(50) NOT NULL CHECK (contact_type IN (
        'lead', 'prospect', 'active_client', 'past_client',
        'referral_source', 'vendor', 'other'
    )),
    buyer_seller    VARCHAR(20) CHECK (buyer_seller IN ('buyer', 'seller', 'both', 'investor', 'renter')),
    lead_source     VARCHAR(100),          -- e.g., 'zillow', 'realtor_com', 'facebook', 'referral'
    lead_source_detail VARCHAR(255),       -- specific campaign or referral name
    lead_score      INTEGER DEFAULT 0 CHECK (lead_score BETWEEN 0 AND 100),
    lead_temperature VARCHAR(20) CHECK (lead_temperature IN ('hot', 'warm', 'cold', 'dead')),
    assigned_user_id UUID REFERENCES users(id),
    address_line1   VARCHAR(255),
    address_line2   VARCHAR(255),
    city            VARCHAR(100),
    state_province  VARCHAR(100),
    postal_code     VARCHAR(20),
    country_code    CHAR(2) DEFAULT 'US',
    date_of_birth   DATE,
    preferred_contact_method VARCHAR(20) CHECK (preferred_contact_method IN ('email', 'sms', 'phone', 'any')),
    notes           TEXT,
    last_contacted_at TIMESTAMPTZ,
    next_followup_at  TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_contacts_org ON contacts(org_id);
CREATE INDEX idx_contacts_assigned ON contacts(org_id, assigned_user_id);
CREATE INDEX idx_contacts_email ON contacts(org_id, email);
CREATE INDEX idx_contacts_phone ON contacts(org_id, phone_primary);
CREATE INDEX idx_contacts_type ON contacts(org_id, contact_type);
CREATE INDEX idx_contacts_score ON contacts(org_id, lead_score DESC);
CREATE INDEX idx_contacts_next_followup ON contacts(org_id, next_followup_at) WHERE next_followup_at IS NOT NULL;

-- Contact tags (many-to-many)
CREATE TABLE tags (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    name            VARCHAR(100) NOT NULL,
    colour          VARCHAR(7),  -- hex colour code
    UNIQUE(org_id, name)
);

CREATE TABLE contact_tags (
    contact_id      UUID NOT NULL REFERENCES contacts(id) ON DELETE CASCADE,
    tag_id          UUID NOT NULL REFERENCES tags(id) ON DELETE CASCADE,
    tagged_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (contact_id, tag_id)
);
CREATE INDEX idx_contact_tags_tag ON contact_tags(tag_id);

-- Custom fields (per-organisation extensibility)
CREATE TABLE custom_field_definitions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    entity_type     VARCHAR(50) NOT NULL CHECK (entity_type IN ('contact', 'property', 'transaction')),
    field_name      VARCHAR(100) NOT NULL,
    field_label     VARCHAR(200) NOT NULL,
    field_type      VARCHAR(50) NOT NULL CHECK (field_type IN ('text', 'number', 'date', 'boolean', 'select', 'multiselect', 'url', 'email', 'phone')),
    options         JSONB,  -- for select/multiselect: ["Option A", "Option B"]
    is_required     BOOLEAN DEFAULT FALSE,
    display_order   INTEGER DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(org_id, entity_type, field_name)
);

CREATE TABLE custom_field_values (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    field_def_id    UUID NOT NULL REFERENCES custom_field_definitions(id) ON DELETE CASCADE,
    entity_id       UUID NOT NULL,  -- references contact, property, or transaction
    value_text      TEXT,
    value_number    NUMERIC,
    value_date      DATE,
    value_boolean   BOOLEAN,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(field_def_id, entity_id)
);
CREATE INDEX idx_custom_field_values_entity ON custom_field_values(entity_id);

-- Contact search preferences (what they are looking for)
CREATE TABLE contact_search_preferences (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contact_id      UUID NOT NULL REFERENCES contacts(id) ON DELETE CASCADE,
    min_price       NUMERIC(12,2),
    max_price       NUMERIC(12,2),
    min_bedrooms    INTEGER,
    max_bedrooms    INTEGER,
    min_bathrooms   NUMERIC(3,1),
    min_sqft        INTEGER,
    max_sqft        INTEGER,
    property_types  TEXT[],       -- ARRAY of RESO PropertyType values
    target_zips     TEXT[],
    target_cities   TEXT[],
    target_neighborhoods TEXT[],
    move_timeline   VARCHAR(50),  -- 'immediate', '1-3months', '3-6months', '6-12months', '12plus'
    financing_type  VARCHAR(50),  -- 'cash', 'conventional', 'fha', 'va', 'other'
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_search_prefs_contact ON contact_search_preferences(contact_id);
```

---

## Property & Listing Management

```sql
-- Properties (listings synced from MLS or manually entered)
CREATE TABLE properties (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    mls_id          VARCHAR(50),           -- RESO: ListingId
    mls_source      VARCHAR(100),          -- which MLS this came from
    reso_key        VARCHAR(100),          -- RESO: ListingKey (unique across MLS)
    standard_status VARCHAR(30),           -- RESO: StandardStatus (Active, Pending, Closed, etc.)
    property_type   VARCHAR(50),           -- RESO: PropertyType
    property_sub_type VARCHAR(50),         -- RESO: PropertySubType
    list_price      NUMERIC(12,2),         -- RESO: ListPrice
    close_price     NUMERIC(12,2),         -- RESO: ClosePrice
    original_list_price NUMERIC(12,2),     -- RESO: OriginalListPrice
    address_line1   VARCHAR(255),
    address_line2   VARCHAR(255),
    city            VARCHAR(100),          -- RESO: City
    state_province  VARCHAR(100),          -- RESO: StateOrProvince
    postal_code     VARCHAR(20),           -- RESO: PostalCode
    county          VARCHAR(100),          -- RESO: CountyOrParish
    country_code    CHAR(2) DEFAULT 'US',
    latitude        NUMERIC(10,7),         -- RESO: Latitude
    longitude       NUMERIC(10,7),         -- RESO: Longitude
    bedrooms        INTEGER,               -- RESO: BedroomsTotal
    bathrooms_full  INTEGER,               -- RESO: BathroomsFull
    bathrooms_half  INTEGER,               -- RESO: BathroomsHalf
    living_area     INTEGER,               -- RESO: LivingArea (sqft)
    lot_size_sqft   INTEGER,               -- RESO: LotSizeSquareFeet
    year_built      INTEGER,               -- RESO: YearBuilt
    stories         INTEGER,               -- RESO: Stories
    parking_spaces  INTEGER,               -- RESO: ParkingTotal
    hoa_fee         NUMERIC(8,2),          -- RESO: AssociationFee
    tax_annual      NUMERIC(10,2),         -- RESO: TaxAnnualAmount
    description     TEXT,                  -- RESO: PublicRemarks
    private_remarks TEXT,                  -- RESO: PrivateRemarks (agent only)
    virtual_tour_url VARCHAR(500),         -- RESO: VirtualTourURLUnbranded
    list_date       DATE,                  -- RESO: ListingContractDate
    close_date      DATE,                  -- RESO: CloseDate
    days_on_market  INTEGER,               -- RESO: DaysOnMarket
    listing_agent_mls_id VARCHAR(50),      -- RESO: ListAgentMlsId
    listing_office_mls_id VARCHAR(50),     -- RESO: ListOfficeMlsId
    last_mls_sync_at TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_properties_org ON properties(org_id);
CREATE INDEX idx_properties_mls ON properties(mls_source, mls_id);
CREATE INDEX idx_properties_status ON properties(org_id, standard_status);
CREATE INDEX idx_properties_location ON properties(org_id, state_province, city, postal_code);
CREATE INDEX idx_properties_price ON properties(org_id, list_price);
CREATE INDEX idx_properties_geo ON properties USING gist (
    point(longitude, latitude)
) WHERE latitude IS NOT NULL AND longitude IS NOT NULL;

-- Property media (photos, videos, documents)
CREATE TABLE property_media (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    property_id     UUID NOT NULL REFERENCES properties(id) ON DELETE CASCADE,
    media_type      VARCHAR(30) NOT NULL CHECK (media_type IN ('photo', 'video', 'floor_plan', 'virtual_tour', 'document')),
    url             VARCHAR(1000) NOT NULL,
    caption         VARCHAR(500),
    display_order   INTEGER DEFAULT 0,
    is_primary      BOOLEAN DEFAULT FALSE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_property_media_property ON property_media(property_id);

-- Contact-Property interest (which contacts are interested in which properties)
CREATE TABLE contact_property_interests (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contact_id      UUID NOT NULL REFERENCES contacts(id) ON DELETE CASCADE,
    property_id     UUID NOT NULL REFERENCES properties(id) ON DELETE CASCADE,
    interest_type   VARCHAR(30) NOT NULL CHECK (interest_type IN ('viewed', 'saved', 'showing_requested', 'showed', 'offered')),
    interest_date   TIMESTAMPTZ NOT NULL DEFAULT now(),
    notes           TEXT,
    UNIQUE(contact_id, property_id, interest_type)
);
CREATE INDEX idx_cpi_contact ON contact_property_interests(contact_id);
CREATE INDEX idx_cpi_property ON contact_property_interests(property_id);
```

---

## Pipeline & Transaction Management

```sql
-- Pipelines (buyer pipeline, seller pipeline, investor pipeline, etc.)
CREATE TABLE pipelines (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    name            VARCHAR(100) NOT NULL,
    pipeline_type   VARCHAR(30) NOT NULL CHECK (pipeline_type IN ('buyer', 'seller', 'rental', 'investor', 'general')),
    is_default      BOOLEAN DEFAULT FALSE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Pipeline stages
CREATE TABLE pipeline_stages (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    pipeline_id     UUID NOT NULL REFERENCES pipelines(id) ON DELETE CASCADE,
    name            VARCHAR(100) NOT NULL,
    display_order   INTEGER NOT NULL,
    colour          VARCHAR(7),
    is_closed_won   BOOLEAN DEFAULT FALSE,
    is_closed_lost  BOOLEAN DEFAULT FALSE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_pipeline_stages_pipeline ON pipeline_stages(pipeline_id, display_order);

-- Deals (opportunities in the pipeline)
CREATE TABLE deals (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    contact_id      UUID NOT NULL REFERENCES contacts(id),
    property_id     UUID REFERENCES properties(id),
    pipeline_id     UUID NOT NULL REFERENCES pipelines(id),
    stage_id        UUID NOT NULL REFERENCES pipeline_stages(id),
    assigned_user_id UUID REFERENCES users(id),
    title           VARCHAR(255) NOT NULL,
    deal_type       VARCHAR(30) CHECK (deal_type IN ('buy', 'sell', 'lease', 'invest')),
    deal_value      NUMERIC(12,2),
    commission_rate NUMERIC(5,4),          -- e.g., 0.0300 = 3%
    commission_amount NUMERIC(10,2),
    expected_close_date DATE,
    actual_close_date DATE,
    probability     INTEGER CHECK (probability BETWEEN 0 AND 100),
    lost_reason     VARCHAR(255),
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_deals_org ON deals(org_id);
CREATE INDEX idx_deals_contact ON deals(contact_id);
CREATE INDEX idx_deals_property ON deals(property_id);
CREATE INDEX idx_deals_stage ON deals(org_id, stage_id);
CREATE INDEX idx_deals_assigned ON deals(org_id, assigned_user_id);
CREATE INDEX idx_deals_close ON deals(org_id, expected_close_date);

-- Transactions (post-contract execution through closing)
CREATE TABLE transactions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    deal_id         UUID REFERENCES deals(id),
    property_id     UUID NOT NULL REFERENCES properties(id),
    transaction_type VARCHAR(30) NOT NULL CHECK (transaction_type IN ('purchase', 'sale', 'lease')),
    status          VARCHAR(30) NOT NULL CHECK (status IN (
        'pending', 'under_contract', 'inspection', 'appraisal',
        'financing', 'clear_to_close', 'closed', 'cancelled', 'fell_through'
    )),
    contract_date   DATE,
    contract_price  NUMERIC(12,2),
    earnest_money   NUMERIC(10,2),
    inspection_deadline DATE,
    appraisal_deadline DATE,
    financing_deadline DATE,
    closing_date    DATE,
    actual_closing_date DATE,
    buyer_contact_id UUID REFERENCES contacts(id),
    seller_contact_id UUID REFERENCES contacts(id),
    listing_agent_id UUID REFERENCES users(id),
    buying_agent_id  UUID REFERENCES users(id),
    tc_user_id      UUID REFERENCES users(id),  -- transaction coordinator
    title_company   VARCHAR(255),
    escrow_company  VARCHAR(255),
    lender_name     VARCHAR(255),
    loan_type       VARCHAR(50),           -- MISMO-aligned: conventional, fha, va, usda, jumbo
    loan_amount     NUMERIC(12,2),
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_transactions_org ON transactions(org_id);
CREATE INDEX idx_transactions_deal ON transactions(deal_id);
CREATE INDEX idx_transactions_status ON transactions(org_id, status);
CREATE INDEX idx_transactions_closing ON transactions(org_id, closing_date);

-- Transaction checklist items
CREATE TABLE transaction_checklist_items (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    transaction_id  UUID NOT NULL REFERENCES transactions(id) ON DELETE CASCADE,
    title           VARCHAR(255) NOT NULL,
    description     TEXT,
    due_date        DATE,
    is_completed    BOOLEAN DEFAULT FALSE,
    completed_at    TIMESTAMPTZ,
    completed_by    UUID REFERENCES users(id),
    display_order   INTEGER DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_checklist_transaction ON transaction_checklist_items(transaction_id);

-- Transaction documents
CREATE TABLE transaction_documents (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    transaction_id  UUID NOT NULL REFERENCES transactions(id) ON DELETE CASCADE,
    document_type   VARCHAR(50) NOT NULL,  -- 'contract', 'addendum', 'disclosure', 'inspection_report', etc.
    file_name       VARCHAR(255) NOT NULL,
    file_url        VARCHAR(1000) NOT NULL,
    file_size_bytes BIGINT,
    mime_type       VARCHAR(100),
    uploaded_by     UUID REFERENCES users(id),
    ai_review_status VARCHAR(30) CHECK (ai_review_status IN ('pending', 'reviewed', 'flagged')),
    ai_extracted_data JSONB,  -- AI-extracted key dates, clauses, etc.
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_tx_docs_transaction ON transaction_documents(transaction_id);
```

---

## Communication & Campaigns

```sql
-- Communication log (all emails, SMS, calls)
CREATE TABLE communications (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    contact_id      UUID NOT NULL REFERENCES contacts(id),
    user_id         UUID REFERENCES users(id),
    channel         VARCHAR(20) NOT NULL CHECK (channel IN ('email', 'sms', 'phone', 'video_email')),
    direction       VARCHAR(10) NOT NULL CHECK (direction IN ('inbound', 'outbound')),
    subject         VARCHAR(500),
    body            TEXT,
    status          VARCHAR(20) NOT NULL CHECK (status IN ('sent', 'delivered', 'opened', 'clicked', 'bounced', 'failed', 'received')),
    sent_at         TIMESTAMPTZ,
    opened_at       TIMESTAMPTZ,
    clicked_at      TIMESTAMPTZ,
    call_duration_seconds INTEGER,
    call_recording_url VARCHAR(500),
    campaign_id     UUID,  -- FK added after campaign table
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_comms_org ON communications(org_id);
CREATE INDEX idx_comms_contact ON communications(contact_id);
CREATE INDEX idx_comms_user ON communications(org_id, user_id);
CREATE INDEX idx_comms_channel ON communications(org_id, channel, sent_at);

-- Drip campaigns
CREATE TABLE campaigns (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    name            VARCHAR(255) NOT NULL,
    campaign_type   VARCHAR(30) NOT NULL CHECK (campaign_type IN ('drip_email', 'drip_sms', 'drip_mixed', 'one_time_email', 'one_time_sms')),
    status          VARCHAR(20) NOT NULL CHECK (status IN ('draft', 'active', 'paused', 'completed', 'archived')),
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
ALTER TABLE communications ADD CONSTRAINT fk_comms_campaign FOREIGN KEY (campaign_id) REFERENCES campaigns(id);

-- Campaign steps (sequence of messages)
CREATE TABLE campaign_steps (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    campaign_id     UUID NOT NULL REFERENCES campaigns(id) ON DELETE CASCADE,
    step_order      INTEGER NOT NULL,
    channel         VARCHAR(20) NOT NULL CHECK (channel IN ('email', 'sms')),
    delay_days      INTEGER NOT NULL DEFAULT 0,
    delay_hours     INTEGER NOT NULL DEFAULT 0,
    subject_template VARCHAR(500),
    body_template   TEXT NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_campaign_steps ON campaign_steps(campaign_id, step_order);

-- Campaign enrolments (which contacts are in which campaigns)
CREATE TABLE campaign_enrolments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    campaign_id     UUID NOT NULL REFERENCES campaigns(id) ON DELETE CASCADE,
    contact_id      UUID NOT NULL REFERENCES contacts(id) ON DELETE CASCADE,
    current_step    INTEGER DEFAULT 0,
    status          VARCHAR(20) NOT NULL CHECK (status IN ('active', 'paused', 'completed', 'unsubscribed', 'bounced')),
    enrolled_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at    TIMESTAMPTZ,
    UNIQUE(campaign_id, contact_id)
);
CREATE INDEX idx_enrolments_contact ON campaign_enrolments(contact_id);

-- Communication consent (TCPA / CAN-SPAM compliance)
CREATE TABLE communication_consents (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contact_id      UUID NOT NULL REFERENCES contacts(id) ON DELETE CASCADE,
    channel         VARCHAR(20) NOT NULL CHECK (channel IN ('email', 'sms', 'phone')),
    consent_type    VARCHAR(30) NOT NULL CHECK (consent_type IN ('express_written', 'express_oral', 'implied', 'opt_out')),
    consented_to_user_id UUID REFERENCES users(id),  -- TCPA 2025: per-sender consent
    consent_given_at TIMESTAMPTZ NOT NULL,
    consent_revoked_at TIMESTAMPTZ,
    consent_source  VARCHAR(255),  -- 'web_form', 'paper_sign', 'verbal_recorded'
    ip_address      INET,
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_consents_contact ON communication_consents(contact_id);
CREATE INDEX idx_consents_active ON communication_consents(contact_id, channel, is_active) WHERE is_active = TRUE;
```

---

## Tasks, Activities & Scheduling

```sql
-- Tasks
CREATE TABLE tasks (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    assigned_user_id UUID NOT NULL REFERENCES users(id),
    contact_id      UUID REFERENCES contacts(id),
    deal_id         UUID REFERENCES deals(id),
    transaction_id  UUID REFERENCES transactions(id),
    title           VARCHAR(255) NOT NULL,
    description     TEXT,
    task_type       VARCHAR(30) CHECK (task_type IN ('call', 'email', 'sms', 'meeting', 'showing', 'follow_up', 'document', 'other')),
    priority        VARCHAR(10) CHECK (priority IN ('low', 'medium', 'high', 'urgent')),
    due_date        TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    is_completed    BOOLEAN DEFAULT FALSE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_tasks_org ON tasks(org_id);
CREATE INDEX idx_tasks_assigned ON tasks(assigned_user_id, is_completed, due_date);
CREATE INDEX idx_tasks_contact ON tasks(contact_id);
CREATE INDEX idx_tasks_deal ON tasks(deal_id);

-- Appointments / Showings
CREATE TABLE appointments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    user_id         UUID NOT NULL REFERENCES users(id),
    contact_id      UUID REFERENCES contacts(id),
    property_id     UUID REFERENCES properties(id),
    appointment_type VARCHAR(30) NOT NULL CHECK (appointment_type IN ('showing', 'listing_appointment', 'buyer_consultation', 'closing', 'inspection', 'appraisal', 'general')),
    title           VARCHAR(255) NOT NULL,
    location        VARCHAR(500),
    start_time      TIMESTAMPTZ NOT NULL,
    end_time        TIMESTAMPTZ NOT NULL,
    status          VARCHAR(20) CHECK (status IN ('scheduled', 'confirmed', 'completed', 'cancelled', 'no_show')),
    notes           TEXT,
    external_calendar_id VARCHAR(255),  -- Google/Outlook calendar event ID
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_appointments_user ON appointments(user_id, start_time);
CREATE INDEX idx_appointments_contact ON appointments(contact_id);

-- Action plans (multi-step automated follow-up templates)
CREATE TABLE action_plans (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    trigger_event   VARCHAR(50),  -- 'new_lead', 'showing_completed', 'contract_signed', etc.
    is_active       BOOLEAN DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE action_plan_steps (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    action_plan_id  UUID NOT NULL REFERENCES action_plans(id) ON DELETE CASCADE,
    step_order      INTEGER NOT NULL,
    action_type     VARCHAR(30) NOT NULL CHECK (action_type IN ('email', 'sms', 'task', 'wait', 'condition')),
    delay_minutes   INTEGER DEFAULT 0,
    template_subject VARCHAR(500),
    template_body   TEXT,
    task_title      VARCHAR(255),
    condition_expression JSONB,  -- for branching logic
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_ap_steps ON action_plan_steps(action_plan_id, step_order);
```

---

## AI & Analytics

```sql
-- AI lead scores (history of score changes)
CREATE TABLE lead_score_history (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contact_id      UUID NOT NULL REFERENCES contacts(id) ON DELETE CASCADE,
    score           INTEGER NOT NULL CHECK (score BETWEEN 0 AND 100),
    model_version   VARCHAR(50),
    score_factors   JSONB,  -- {"email_engagement": 25, "property_views": 30, "response_speed": 15, ...}
    scored_at       TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_lead_scores_contact ON lead_score_history(contact_id, scored_at DESC);

-- AI-generated content log
CREATE TABLE ai_content_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    user_id         UUID REFERENCES users(id),
    contact_id      UUID REFERENCES contacts(id),
    content_type    VARCHAR(30) NOT NULL CHECK (content_type IN ('email_draft', 'sms_draft', 'market_report', 'contract_review', 'query_response')),
    prompt          TEXT,
    generated_content TEXT NOT NULL,
    was_used        BOOLEAN DEFAULT FALSE,
    was_edited      BOOLEAN DEFAULT FALSE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_ai_content_org ON ai_content_log(org_id, created_at DESC);

-- Data subject requests (CCPA/CPRA compliance)
CREATE TABLE data_subject_requests (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    contact_id      UUID REFERENCES contacts(id),
    request_type    VARCHAR(30) NOT NULL CHECK (request_type IN ('access', 'delete', 'opt_out_sale', 'correct')),
    requestor_email VARCHAR(255) NOT NULL,
    status          VARCHAR(20) NOT NULL CHECK (status IN ('received', 'verified', 'in_progress', 'completed', 'denied')),
    due_date        DATE NOT NULL,
    completed_at    TIMESTAMPTZ,
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_dsr_org ON data_subject_requests(org_id, status);

-- Audit log (simple append-only log for compliance)
CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    user_id         UUID REFERENCES users(id),
    entity_type     VARCHAR(50) NOT NULL,
    entity_id       UUID NOT NULL,
    action          VARCHAR(20) NOT NULL CHECK (action IN ('create', 'update', 'delete', 'view', 'export')),
    changes         JSONB,  -- {"field": "lead_score", "old": 45, "new": 72}
    ip_address      INET,
    user_agent      VARCHAR(500),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_audit_org ON audit_log(org_id, created_at DESC);
CREATE INDEX idx_audit_entity ON audit_log(entity_type, entity_id, created_at DESC);
```

---

## Lead Routing

```sql
-- Lead routing rules
CREATE TABLE lead_routing_rules (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    name            VARCHAR(255) NOT NULL,
    rule_type       VARCHAR(30) NOT NULL CHECK (rule_type IN ('round_robin', 'zip_code', 'lead_source', 'price_range', 'custom')),
    priority        INTEGER DEFAULT 0,
    is_active       BOOLEAN DEFAULT TRUE,
    conditions      JSONB NOT NULL,  -- {"lead_source": "zillow", "zip_codes": ["90210", "90211"]}
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Lead routing rule assignments (which agents receive leads from which rules)
CREATE TABLE lead_routing_assignments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    rule_id         UUID NOT NULL REFERENCES lead_routing_rules(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id),
    weight          INTEGER DEFAULT 1,  -- for weighted round-robin
    is_active       BOOLEAN DEFAULT TRUE,
    last_assigned_at TIMESTAMPTZ,
    UNIQUE(rule_id, user_id)
);

-- Speed-to-lead auto-response templates
CREATE TABLE auto_response_templates (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    name            VARCHAR(255) NOT NULL,
    channel         VARCHAR(20) NOT NULL CHECK (channel IN ('email', 'sms')),
    trigger_source  VARCHAR(100),  -- lead source to match, or NULL for all
    subject_template VARCHAR(500),
    body_template   TEXT NOT NULL,
    delay_seconds   INTEGER DEFAULT 0,  -- 0 = immediate
    is_active       BOOLEAN DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Identity & Multi-Tenancy | 4 | organisations, users, teams, team_members |
| Contact & Lead Management | 6 | contacts, tags, contact_tags, custom_field_definitions, custom_field_values, contact_search_preferences |
| Property & Listings | 3 | properties, property_media, contact_property_interests |
| Pipeline & Transactions | 6 | pipelines, pipeline_stages, deals, transactions, transaction_checklist_items, transaction_documents |
| Communication & Campaigns | 5 | communications, campaigns, campaign_steps, campaign_enrolments, communication_consents |
| Tasks & Scheduling | 4 | tasks, appointments, action_plans, action_plan_steps |
| AI & Analytics | 3 | lead_score_history, ai_content_log, data_subject_requests |
| Audit & Compliance | 1 | audit_log |
| Lead Routing | 3 | lead_routing_rules, lead_routing_assignments, auto_response_templates |
| **Total** | **35** | |

---

## Key Design Decisions

1. **UUID primary keys everywhere** — enables distributed ID generation, simplifies API design, and avoids sequential ID enumeration attacks. The `gen_random_uuid()` function is native to PostgreSQL 13+.

2. **`org_id` on every tenant-scoped table** — supports Row-Level Security policies and composite indexes with `org_id` as the leading column for optimal multi-tenant query performance.

3. **RESO Data Dictionary field alignment on `properties`** — field names like `list_price`, `standard_status`, `living_area`, `bedrooms` map directly to RESO names, minimising transformation logic when syncing MLS data.

4. **Separate `deals` and `transactions` tables** — a deal tracks the sales opportunity (pipeline stage, probability, expected close); a transaction tracks the post-contract execution process (inspection, appraisal, financing deadlines). This mirrors how real estate agents think about their workflow.

5. **Per-sender consent tracking** — the `communication_consents` table includes `consented_to_user_id` to comply with the 2025 TCPA one-to-one consent rule requiring consent specific to each sender, not just per-brokerage.

6. **Custom fields via EAV pattern** — `custom_field_definitions` and `custom_field_values` let each organisation extend the schema without migrations. The typed value columns (`value_text`, `value_number`, `value_date`, `value_boolean`) preserve type safety at the database level.

7. **Action plans as reusable templates** — separate from campaigns, action plans define trigger-based multi-step workflows (e.g., "when a new lead arrives from Zillow, send SMS immediately, wait 2 hours, create a call task"). This mirrors the Follow Up Boss action plan model.

8. **Simple audit log** — a single `audit_log` table with JSONB `changes` column provides compliance-grade traceability without the complexity of full event sourcing. Sufficient for CCPA audit requirements.

9. **GiST index on property coordinates** — enables spatial queries (e.g., "find all properties within 5 miles of this location") without requiring PostGIS, using PostgreSQL's native geometric point indexing.

10. **Lead score history as a separate table** — rather than overwriting the score on the contact record, historical scores are preserved for trend analysis and AI model validation.

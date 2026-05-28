# Data Model Suggestion 3: Hybrid Relational + JSONB

> Project: Real Estate CRM · Created: 2026-05-20

## Philosophy

This model keeps core, frequently queried fields in typed relational columns while using PostgreSQL JSONB columns for variable, jurisdiction-specific, and rapidly evolving data. It is the pragmatic middle ground between strict normalisation (Model 1) and full event sourcing (Model 2). The approach is inspired by how platforms like HubSpot and Salesforce actually store custom properties — a defined relational core with a flexible extension layer.

For a real estate CRM, this hybrid is particularly natural. The core entities (contacts, properties, deals) have a stable set of fields that every agent needs. But real estate varies enormously by jurisdiction: California requires different disclosures than Texas, commercial transactions have different fields than residential, and investor workflows track metrics (ARV, rehab budget) that have no meaning for a residential buyer's agent. Rather than creating separate tables or an EAV pattern for every variant, JSONB columns absorb this variability while preserving the ability to index and query specific nested fields using GIN indexes.

This design also accelerates MVP development. New fields can be added to the JSONB column immediately, without a migration. Once a field proves stable and widely used, it can be promoted to a typed relational column in a future migration. The schema evolves from flexible to rigid over time as the domain solidifies.

**Best for:** Rapid MVP development, multi-jurisdiction deployments with varying field requirements, teams that want relational integrity for core data but flexibility for extensions.

**Trade-offs:**
- (+) Fast schema evolution — new fields added instantly via JSONB without migrations
- (+) Multi-jurisdiction flexibility — jurisdiction-specific fields live in JSONB without table proliferation
- (+) Core fields remain typed and indexed for performance
- (+) GIN indexes on JSONB enable efficient queries on nested fields
- (+) Fewer tables than full normalisation (22 vs 35), simpler to understand
- (+) Natural path from MVP to production: start flexible, rigidify as domain stabilises
- (-) JSONB fields lack database-level type enforcement — validation must happen in application code
- (-) JSONB queries are slower than native column queries for complex predicates
- (-) Schema documentation requires discipline — JSONB structures must be documented separately
- (-) Migrations to promote JSONB fields to columns require backfill logic
- (-) Partial indexing on JSONB paths consumes more storage than typed column indexes

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| RESO Data Dictionary 2.x | Core property columns map to RESO fields; additional RESO fields stored in `mls_data` JSONB for full-fidelity MLS sync |
| RESO Web API / OData v4 | API layer maps core columns to OData properties; JSONB fields exposed as dynamic properties |
| ISO 3166-1/2 | `country_code` and `state_province` as relational columns; jurisdiction-specific rules in `jurisdiction_config` JSONB |
| MISMO 3.6 | Transaction milestone fields in relational columns; MISMO-specific loan detail in `financing_details` JSONB |
| CAN-SPAM / TCPA | Consent tracking uses relational columns for channel/type/timestamp; consent metadata in JSONB |
| CCPA / CPRA | Privacy request tracking with relational status fields; request-specific details in JSONB |
| JSON Schema (Draft 2020-12) | JSONB column structures validated against JSON Schema definitions in application code |
| OpenAPI 3.x | API schema uses `additionalProperties` and discriminated unions to document JSONB structures |

---

## Core Identity & Multi-Tenancy

```sql
CREATE TABLE organisations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) UNIQUE NOT NULL,
    org_type        VARCHAR(50) NOT NULL CHECK (org_type IN ('brokerage', 'team', 'individual')),
    parent_org_id   UUID REFERENCES organisations(id),
    license_number  VARCHAR(100),
    timezone        VARCHAR(50) DEFAULT 'America/New_York',
    -- Core contact info as relational columns
    phone           VARCHAR(30),
    email           VARCHAR(255),
    website         VARCHAR(500),
    -- Variable org settings, branding, jurisdiction config in JSONB
    settings        JSONB NOT NULL DEFAULT '{}',
    -- Example settings JSONB:
    -- {
    --   "branding": {"logo_url": "...", "primary_colour": "#1a73e8"},
    --   "default_pipeline_id": "uuid",
    --   "jurisdiction": "CA",
    --   "jurisdiction_config": {
    --     "required_disclosures": ["TDS", "NHD", "Megan's Law"],
    --     "commission_structure": "negotiable",
    --     "dual_agency_allowed": true
    --   },
    --   "speed_to_lead": {"enabled": true, "max_delay_seconds": 60},
    --   "integrations": {"zillow_api_key": "...", "mls_board_id": "CRMLS"}
    -- }
    address         JSONB DEFAULT '{}',
    -- Example address JSONB:
    -- {"line1": "123 Main St", "line2": "Suite 400", "city": "Los Angeles",
    --  "state": "CA", "postal_code": "90001", "country": "US"}
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_orgs_slug ON organisations(slug);
CREATE INDEX idx_orgs_parent ON organisations(parent_org_id);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    email           VARCHAR(255) NOT NULL,
    password_hash   VARCHAR(255),
    first_name      VARCHAR(100) NOT NULL,
    last_name       VARCHAR(100) NOT NULL,
    phone           VARCHAR(30),
    role            VARCHAR(50) NOT NULL CHECK (role IN ('admin', 'broker', 'agent', 'tc', 'assistant', 'readonly')),
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    -- Variable user preferences, license info, notification settings
    profile         JSONB NOT NULL DEFAULT '{}',
    -- Example profile JSONB:
    -- {
    --   "license_number": "DRE#01234567",
    --   "license_state": "CA",
    --   "license_expiry": "2027-03-31",
    --   "avatar_url": "https://...",
    --   "bio": "Specialising in luxury homes...",
    --   "notification_prefs": {"email": true, "sms": true, "push": true},
    --   "calendar_integration": {"provider": "google", "calendar_id": "primary"},
    --   "specialties": ["residential", "luxury", "first_time_buyer"]
    -- }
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
    settings        JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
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
CREATE TABLE contacts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    -- Core fields that every contact has (relational, indexed)
    first_name      VARCHAR(100),
    last_name       VARCHAR(100),
    email           VARCHAR(255),
    phone_primary   VARCHAR(30),
    contact_type    VARCHAR(50) NOT NULL CHECK (contact_type IN (
        'lead', 'prospect', 'active_client', 'past_client',
        'referral_source', 'vendor', 'other'
    )),
    buyer_seller    VARCHAR(20) CHECK (buyer_seller IN ('buyer', 'seller', 'both', 'investor', 'renter')),
    lead_source     VARCHAR(100),
    lead_score      INTEGER DEFAULT 0,
    lead_temperature VARCHAR(20),
    assigned_user_id UUID REFERENCES users(id),
    last_contacted_at TIMESTAMPTZ,
    next_followup_at  TIMESTAMPTZ,
    tags            TEXT[] DEFAULT '{}',  -- denormalised tag array for fast filtering
    
    -- JSONB: variable contact details, preferences, and extension fields
    details         JSONB NOT NULL DEFAULT '{}',
    -- Example details JSONB:
    -- {
    --   "phone_secondary": "+15559876543",
    --   "address": {"line1": "456 Elm Ave", "city": "Pasadena", "state": "CA", "postal_code": "91101"},
    --   "date_of_birth": "1985-07-22",
    --   "preferred_contact_method": "sms",
    --   "lead_source_detail": "Zillow listing 123 Oak St",
    --   "referral_source_contact_id": "uuid-referring-contact",
    --   "employer": "Tech Corp",
    --   "pre_approval_amount": 750000,
    --   "pre_approval_lender": "Chase",
    --   "notes": "Relocating from Seattle, needs to sell first."
    -- }
    
    -- JSONB: buyer/seller search preferences
    search_preferences JSONB DEFAULT '{}',
    -- Example search_preferences JSONB:
    -- {
    --   "min_price": 500000, "max_price": 800000,
    --   "min_bedrooms": 3, "min_bathrooms": 2,
    --   "property_types": ["Residential", "Condominium"],
    --   "target_zips": ["91101", "91103", "91106"],
    --   "target_neighborhoods": ["South Pasadena", "San Marino"],
    --   "move_timeline": "3-6months",
    --   "financing_type": "conventional",
    --   "must_haves": ["pool", "garage", "updated_kitchen"],
    --   "deal_breakers": ["hoa_over_500", "busy_street"]
    -- }
    
    -- JSONB: AI-generated insights
    ai_insights     JSONB DEFAULT '{}',
    -- Example ai_insights JSONB:
    -- {
    --   "score_factors": {"email_engagement": 25, "property_views": 30, "response_speed": 12},
    --   "predicted_timeline": "60-90_days",
    --   "recommended_action": "Schedule showing for 789 Pine St — matches criteria and new price reduction",
    --   "last_scored_at": "2026-05-20T14:30:00Z",
    --   "model_version": "v2.3"
    -- }
    
    -- JSONB: custom fields defined by the organisation
    custom_fields   JSONB DEFAULT '{}',
    -- Example custom_fields JSONB:
    -- {
    --   "wedding_anniversary": "2015-06-14",
    --   "kids_names": "Emma, Jack",
    --   "favorite_restaurant": "Mastro's",
    --   "investment_properties_owned": 3
    -- }
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_contacts_org ON contacts(org_id);
CREATE INDEX idx_contacts_assigned ON contacts(org_id, assigned_user_id);
CREATE INDEX idx_contacts_email ON contacts(org_id, email);
CREATE INDEX idx_contacts_phone ON contacts(org_id, phone_primary);
CREATE INDEX idx_contacts_type ON contacts(org_id, contact_type);
CREATE INDEX idx_contacts_score ON contacts(org_id, lead_score DESC);
CREATE INDEX idx_contacts_followup ON contacts(org_id, next_followup_at) WHERE next_followup_at IS NOT NULL;
CREATE INDEX idx_contacts_tags ON contacts USING gin(tags);
CREATE INDEX idx_contacts_search_prefs ON contacts USING gin(search_preferences jsonb_path_ops);
CREATE INDEX idx_contacts_details ON contacts USING gin(details jsonb_path_ops);
```

---

## Property & Listing Management

```sql
CREATE TABLE properties (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    -- Core RESO-aligned fields (relational, indexed)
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
    
    -- JSONB: full address and location details
    address         JSONB NOT NULL DEFAULT '{}',
    -- {"line1": "123 Oak St", "line2": "Unit 4B", "city": "Pasadena",
    --  "county": "Los Angeles", "state": "CA", "postal_code": "91101", "country": "US"}
    
    -- JSONB: full MLS data dump (all 1700+ RESO fields not in core columns)
    mls_data        JSONB DEFAULT '{}',
    -- {
    --   "property_sub_type": "SingleFamilyResidence",
    --   "stories": 2, "parking_total": 2, "lot_size_sqft": 7500,
    --   "association_fee": 0, "tax_annual": 8500,
    --   "listing_agent_mls_id": "AGT123", "listing_office_mls_id": "OFF456",
    --   "public_remarks": "Beautiful updated home...",
    --   "private_remarks": "Seller motivated, will consider offers 5% below ask",
    --   "virtual_tour_url": "https://...",
    --   "appliances": ["Dishwasher", "Microwave", "Oven"],
    --   "heating": ["Central"], "cooling": ["Central Air"],
    --   "water_source": ["Public"], "sewer": ["Public Sewer"],
    --   "elementary_school": "Washington Elementary",
    --   "high_school": "Pasadena High"
    -- }
    
    -- JSONB: media gallery metadata
    media           JSONB DEFAULT '[]',
    -- [
    --   {"url": "https://...", "type": "photo", "caption": "Front exterior", "order": 1, "is_primary": true},
    --   {"url": "https://...", "type": "photo", "caption": "Kitchen", "order": 2},
    --   {"url": "https://...", "type": "virtual_tour", "caption": "3D Tour", "order": 10}
    -- ]
    
    last_mls_sync_at TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_properties_org ON properties(org_id);
CREATE INDEX idx_properties_mls ON properties(mls_source, mls_id);
CREATE INDEX idx_properties_status ON properties(org_id, standard_status);
CREATE INDEX idx_properties_price ON properties(org_id, list_price);
CREATE INDEX idx_properties_location ON properties(org_id, state_province, city, postal_code);
CREATE INDEX idx_properties_mls_data ON properties USING gin(mls_data jsonb_path_ops);
CREATE INDEX idx_properties_geo ON properties USING gist (
    point(longitude, latitude)
) WHERE latitude IS NOT NULL;
```

---

## Pipeline & Transaction Management

```sql
CREATE TABLE pipelines (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    name            VARCHAR(100) NOT NULL,
    pipeline_type   VARCHAR(30) NOT NULL,
    stages          JSONB NOT NULL DEFAULT '[]',
    -- Example stages JSONB:
    -- [
    --   {"id": "uuid-1", "name": "New Lead", "order": 1, "colour": "#94a3b8"},
    --   {"id": "uuid-2", "name": "Contacted", "order": 2, "colour": "#60a5fa"},
    --   {"id": "uuid-3", "name": "Showing Scheduled", "order": 3, "colour": "#34d399"},
    --   {"id": "uuid-4", "name": "Offer Made", "order": 4, "colour": "#fbbf24"},
    --   {"id": "uuid-5", "name": "Under Contract", "order": 5, "colour": "#f97316"},
    --   {"id": "uuid-6", "name": "Closed Won", "order": 6, "colour": "#22c55e", "is_closed_won": true},
    --   {"id": "uuid-7", "name": "Closed Lost", "order": 7, "colour": "#ef4444", "is_closed_lost": true}
    -- ]
    is_default      BOOLEAN DEFAULT FALSE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_pipelines_org ON pipelines(org_id);

CREATE TABLE deals (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    contact_id      UUID NOT NULL REFERENCES contacts(id),
    property_id     UUID REFERENCES properties(id),
    pipeline_id     UUID NOT NULL REFERENCES pipelines(id),
    stage_id        VARCHAR(100) NOT NULL,  -- references a stage UUID within pipeline.stages JSONB
    assigned_user_id UUID REFERENCES users(id),
    title           VARCHAR(255) NOT NULL,
    deal_type       VARCHAR(30),
    deal_value      NUMERIC(12,2),
    expected_close_date DATE,
    actual_close_date DATE,
    is_closed       BOOLEAN DEFAULT FALSE,
    is_won          BOOLEAN DEFAULT FALSE,
    lost_reason     VARCHAR(255),
    
    -- JSONB: commission details, deal-specific data
    financials      JSONB DEFAULT '{}',
    -- {
    --   "commission_rate": 0.03,
    --   "commission_amount": 24000,
    --   "commission_split": {"agent": 0.70, "brokerage": 0.30},
    --   "referral_fee_pct": 0.25,
    --   "referral_to": "uuid-referring-agent"
    -- }
    
    -- JSONB: deal notes, history summary
    metadata        JSONB DEFAULT '{}',
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_deals_org ON deals(org_id);
CREATE INDEX idx_deals_contact ON deals(contact_id);
CREATE INDEX idx_deals_pipeline ON deals(org_id, pipeline_id);
CREATE INDEX idx_deals_assigned ON deals(org_id, assigned_user_id);
CREATE INDEX idx_deals_close ON deals(org_id, expected_close_date) WHERE NOT is_closed;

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
    
    -- JSONB: all parties involved
    parties         JSONB DEFAULT '{}',
    -- {
    --   "listing_agent": {"user_id": "uuid", "name": "Jane Smith"},
    --   "buying_agent": {"user_id": "uuid", "name": "Bob Jones"},
    --   "tc": {"user_id": "uuid", "name": "Maria Garcia"},
    --   "title_company": {"name": "First American", "contact": "John Doe", "phone": "+15551234567"},
    --   "escrow": {"name": "Stewart Escrow", "number": "ESC-2026-1234"},
    --   "lender": {"name": "Chase", "loan_officer": "Sarah Lee", "phone": "+15559876543"}
    -- }
    
    -- JSONB: financing details (MISMO-aligned)
    financing       JSONB DEFAULT '{}',
    -- {
    --   "loan_type": "conventional",
    --   "loan_amount": 640000,
    --   "down_payment": 160000,
    --   "interest_rate": 6.25,
    --   "earnest_money": 15000,
    --   "appraisal_value": null,
    --   "loan_status": "pre_approved"
    -- }
    
    -- JSONB: key dates / deadlines
    deadlines       JSONB DEFAULT '{}',
    -- {
    --   "inspection_deadline": "2026-06-01",
    --   "appraisal_deadline": "2026-06-15",
    --   "financing_deadline": "2026-06-20",
    --   "title_search_deadline": "2026-06-10",
    --   "final_walkthrough": "2026-06-28"
    -- }
    
    -- JSONB: checklist items
    checklist       JSONB DEFAULT '[]',
    -- [
    --   {"id": "uuid", "title": "Receive signed contract", "due": "2026-05-20", "completed": true, "completed_at": "2026-05-19T10:30:00Z", "completed_by": "uuid"},
    --   {"id": "uuid", "title": "Order home inspection", "due": "2026-05-25", "completed": false},
    --   {"id": "uuid", "title": "Submit loan application", "due": "2026-05-22", "completed": true, "completed_at": "2026-05-21T14:00:00Z"}
    -- ]
    
    -- JSONB: AI contract review results
    ai_review       JSONB DEFAULT '{}',
    -- {
    --   "status": "reviewed",
    --   "reviewed_at": "2026-05-20T12:00:00Z",
    --   "key_dates_extracted": {"closing": "2026-06-30", "inspection": "2026-06-01"},
    --   "flags": [
    --     {"severity": "warning", "clause": "Section 4.2", "description": "Non-standard repair credit language"},
    --     {"severity": "info", "clause": "Section 7", "description": "Seller to provide home warranty"}
    --   ]
    -- }
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_transactions_org ON transactions(org_id);
CREATE INDEX idx_transactions_status ON transactions(org_id, status);
CREATE INDEX idx_transactions_closing ON transactions(org_id, closing_date);
CREATE INDEX idx_transactions_deadlines ON transactions USING gin(deadlines jsonb_path_ops);

-- Transaction documents (kept relational for file management)
CREATE TABLE documents (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    transaction_id  UUID REFERENCES transactions(id),
    contact_id      UUID REFERENCES contacts(id),
    document_type   VARCHAR(50) NOT NULL,
    file_name       VARCHAR(255) NOT NULL,
    file_url        VARCHAR(1000) NOT NULL,
    file_size_bytes BIGINT,
    mime_type       VARCHAR(100),
    uploaded_by     UUID REFERENCES users(id),
    metadata        JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_documents_transaction ON documents(transaction_id);
CREATE INDEX idx_documents_contact ON documents(contact_id);
```

---

## Communication & Campaigns

```sql
CREATE TABLE communications (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    contact_id      UUID NOT NULL REFERENCES contacts(id),
    user_id         UUID REFERENCES users(id),
    channel         VARCHAR(20) NOT NULL CHECK (channel IN ('email', 'sms', 'phone', 'video_email')),
    direction       VARCHAR(10) NOT NULL CHECK (direction IN ('inbound', 'outbound')),
    status          VARCHAR(20) NOT NULL,
    sent_at         TIMESTAMPTZ,
    
    -- JSONB: message content and tracking data
    content         JSONB NOT NULL DEFAULT '{}',
    -- Email example:
    -- {"subject": "New listings in Pasadena", "body_html": "...", "body_text": "...",
    --  "opened_at": "2026-05-20T15:30:00Z", "clicked_at": "2026-05-20T15:35:00Z",
    --  "links_clicked": ["https://listing.com/123"]}
    -- SMS example:
    -- {"body": "Hi Sarah, just listed a 3BR in your target area...", "delivered_at": "2026-05-20T10:01:00Z"}
    -- Phone example:
    -- {"duration_seconds": 340, "recording_url": "https://...", "outcome": "left_voicemail",
    --  "summary": "Called to discuss showing at 123 Oak St — no answer, left VM."}
    
    campaign_id     UUID,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_comms_org ON communications(org_id);
CREATE INDEX idx_comms_contact ON communications(contact_id, created_at DESC);
CREATE INDEX idx_comms_user ON communications(org_id, user_id, sent_at);

CREATE TABLE campaigns (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    name            VARCHAR(255) NOT NULL,
    campaign_type   VARCHAR(30) NOT NULL,
    status          VARCHAR(20) NOT NULL,
    created_by      UUID REFERENCES users(id),
    
    -- JSONB: campaign steps, enrolment criteria
    steps           JSONB NOT NULL DEFAULT '[]',
    -- [
    --   {"order": 1, "channel": "email", "delay_hours": 0,
    --    "subject": "Welcome {{first_name}}!", "body": "Thanks for your interest..."},
    --   {"order": 2, "channel": "sms", "delay_hours": 4,
    --    "body": "Hi {{first_name}}, did you get my email? I'd love to help..."},
    --   {"order": 3, "channel": "email", "delay_days": 3,
    --    "subject": "New listings in {{target_area}}", "body": "..."}
    -- ]
    
    enrolment_criteria JSONB DEFAULT '{}',
    -- {"lead_source": "zillow", "contact_type": "lead", "buyer_seller": "buyer"}
    
    stats           JSONB DEFAULT '{}',
    -- {"enrolled": 150, "active": 87, "completed": 45, "unsubscribed": 18,
    --  "open_rate": 0.42, "click_rate": 0.12, "response_rate": 0.08}
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
ALTER TABLE communications ADD CONSTRAINT fk_comms_campaign FOREIGN KEY (campaign_id) REFERENCES campaigns(id);

CREATE TABLE campaign_enrolments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    campaign_id     UUID NOT NULL REFERENCES campaigns(id) ON DELETE CASCADE,
    contact_id      UUID NOT NULL REFERENCES contacts(id) ON DELETE CASCADE,
    current_step    INTEGER DEFAULT 0,
    status          VARCHAR(20) NOT NULL,
    enrolled_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at    TIMESTAMPTZ,
    UNIQUE(campaign_id, contact_id)
);
CREATE INDEX idx_enrolments_contact ON campaign_enrolments(contact_id);

-- Communication consent (TCPA compliance — relational for enforceability)
CREATE TABLE communication_consents (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contact_id      UUID NOT NULL REFERENCES contacts(id) ON DELETE CASCADE,
    channel         VARCHAR(20) NOT NULL,
    consent_type    VARCHAR(30) NOT NULL,
    consented_to_user_id UUID REFERENCES users(id),
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    consent_given_at TIMESTAMPTZ NOT NULL,
    consent_revoked_at TIMESTAMPTZ,
    details         JSONB DEFAULT '{}',
    -- {"source": "web_form", "ip": "198.51.100.12", "form_url": "https://...", "signed_pdf_url": "https://..."}
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_consents_contact ON communication_consents(contact_id, channel, is_active) WHERE is_active = TRUE;
```

---

## Tasks, Activities & Lead Routing

```sql
CREATE TABLE activities (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    user_id         UUID REFERENCES users(id),
    contact_id      UUID REFERENCES contacts(id),
    deal_id         UUID REFERENCES deals(id),
    transaction_id  UUID REFERENCES transactions(id),
    activity_type   VARCHAR(30) NOT NULL CHECK (activity_type IN (
        'task', 'appointment', 'showing', 'note', 'call_log', 'email_log'
    )),
    title           VARCHAR(255) NOT NULL,
    due_date        TIMESTAMPTZ,
    start_time      TIMESTAMPTZ,
    end_time        TIMESTAMPTZ,
    is_completed    BOOLEAN DEFAULT FALSE,
    completed_at    TIMESTAMPTZ,
    priority        VARCHAR(10),
    
    -- JSONB: activity-specific details
    details         JSONB DEFAULT '{}',
    -- Task: {"description": "Call to discuss offer strategy"}
    -- Showing: {"property_id": "uuid", "property_address": "123 Oak St", "feedback": "Loved the kitchen, concern about yard size"}
    -- Note: {"body": "Client mentioned they need to sell their current home first"}
    -- Appointment: {"location": "456 Elm Ave", "external_calendar_id": "google_evt_123"}
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_activities_org ON activities(org_id);
CREATE INDEX idx_activities_user ON activities(user_id, is_completed, due_date);
CREATE INDEX idx_activities_contact ON activities(contact_id, created_at DESC);
CREATE INDEX idx_activities_deal ON activities(deal_id);

-- Lead routing (JSONB-driven rule engine)
CREATE TABLE lead_routing_rules (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    name            VARCHAR(255) NOT NULL,
    priority        INTEGER DEFAULT 0,
    is_active       BOOLEAN DEFAULT TRUE,
    
    -- JSONB: rule conditions and assignments
    config          JSONB NOT NULL,
    -- {
    --   "type": "zip_code",
    --   "conditions": {"zip_codes": ["91101", "91103"], "lead_source": "zillow"},
    --   "assignments": [
    --     {"user_id": "uuid-agent-1", "weight": 2},
    --     {"user_id": "uuid-agent-2", "weight": 1}
    --   ],
    --   "auto_response": {
    --     "enabled": true, "channel": "sms", "delay_seconds": 0,
    --     "template": "Hi {{first_name}}, thanks for your interest in {{property_address}}! I'm {{agent_name}} and I'd love to help. When's a good time to chat?"
    --   }
    -- }
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_routing_org ON lead_routing_rules(org_id, is_active, priority);

-- Audit log (append-only)
CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL,
    user_id         UUID,
    entity_type     VARCHAR(50) NOT NULL,
    entity_id       UUID NOT NULL,
    action          VARCHAR(20) NOT NULL,
    changes         JSONB,
    metadata        JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_audit_org ON audit_log(org_id, created_at DESC);
CREATE INDEX idx_audit_entity ON audit_log(entity_type, entity_id);
```

---

## Example Queries

### Find contacts whose search preferences match a new listing

```sql
SELECT c.id, c.first_name, c.last_name, c.email, c.lead_score
FROM contacts c
WHERE c.org_id = '{{org_id}}'
  AND c.contact_type IN ('lead', 'prospect', 'active_client')
  AND c.buyer_seller IN ('buyer', 'both')
  AND c.search_preferences @> '{"property_types": ["Residential"]}'
  AND (c.search_preferences->>'min_price')::numeric <= 750000
  AND (c.search_preferences->>'max_price')::numeric >= 750000
  AND c.search_preferences->'target_zips' ? '91101'
ORDER BY c.lead_score DESC;
```

### Find overdue checklist items across all active transactions

```sql
SELECT t.id AS transaction_id,
       t.status,
       item->>'title' AS checklist_item,
       item->>'due' AS due_date,
       p.city || ', ' || p.state_province AS location
FROM transactions t
CROSS JOIN LATERAL jsonb_array_elements(t.checklist) AS item
JOIN properties p ON p.id = t.property_id
WHERE t.org_id = '{{org_id}}'
  AND t.status NOT IN ('closed', 'cancelled', 'fell_through')
  AND (item->>'completed')::boolean = false
  AND (item->>'due')::date < CURRENT_DATE
ORDER BY (item->>'due')::date ASC;
```

### Query MLS data stored in JSONB

```sql
SELECT id, mls_id, list_price, city,
       mls_data->>'property_sub_type' AS sub_type,
       mls_data->>'lot_size_sqft' AS lot_sqft,
       mls_data->>'elementary_school' AS school
FROM properties
WHERE org_id = '{{org_id}}'
  AND standard_status = 'Active'
  AND mls_data @> '{"heating": ["Central"]}'
  AND (mls_data->>'lot_size_sqft')::int > 5000
ORDER BY list_price ASC;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Identity & Multi-Tenancy | 4 | organisations, users, teams, team_members |
| Contact & Lead Management | 1 | contacts (search prefs, custom fields, AI insights all in JSONB) |
| Property & Listings | 1 | properties (media, full MLS data in JSONB) |
| Pipeline & Transactions | 4 | pipelines (stages in JSONB), deals, transactions, documents |
| Communication & Campaigns | 4 | communications, campaigns (steps in JSONB), campaign_enrolments, communication_consents |
| Activities & Routing | 2 | activities (unified tasks/appointments/notes), lead_routing_rules |
| Audit | 1 | audit_log |
| **Total** | **17** | |

---

## Key Design Decisions

1. **Core fields relational, variable fields JSONB** — every table has a clear boundary. Fields that are queried in WHERE clauses, used in indexes, or need referential integrity are relational columns. Fields that vary by record type, jurisdiction, or user customisation are JSONB. This boundary is documented per-table.

2. **Pipeline stages stored as JSONB array within `pipelines`** — eliminates the junction table. Stage reordering is a single JSONB update. The trade-off is that `deals.stage_id` references a UUID inside the JSONB array rather than a foreign key, so referential integrity is application-enforced.

3. **`contacts.tags` as a PostgreSQL text array** — avoids the tags/contact_tags junction table pattern. GIN index on the array enables fast `@>` containment queries. Adding or removing a tag is a single array operation.

4. **`mls_data` JSONB absorbs all 1700+ RESO fields** — only the 15-20 most queried RESO fields are relational columns. The rest live in `mls_data` with a GIN `jsonb_path_ops` index for ad-hoc queries. When syncing from MLS, the entire RESO response can be stored without field-by-field mapping.

5. **Transaction checklist as JSONB array** — checklist items are tightly coupled to their transaction and rarely queried across transactions. Storing them as JSONB within the transaction row simplifies the schema and reduces join complexity for the transaction detail view.

6. **Unified `activities` table** — tasks, appointments, showings, notes, and log entries share one table with a `details` JSONB column for type-specific data. This simplifies the contact timeline query to a single table scan.

7. **Campaign steps as JSONB** — drip campaign sequences are authored as a unit and rarely queried individually. Storing them as a JSONB array within the campaign row makes the campaign editor a single read/write operation.

8. **Lead routing rules as JSONB config** — routing logic (conditions, assignments, auto-response templates) is complex and varies widely. A JSONB `config` column lets the routing engine evaluate rules without joins while keeping the schema simple.

9. **AI insights as a dedicated JSONB column on contacts** — separates AI-generated data from user-entered data, making it clear which fields are machine-generated. The column can be rebuilt by the AI pipeline without affecting user data.

10. **17 tables total vs 35 normalised** — the JSONB columns absorb what would be 18 additional tables (tags, contact_tags, custom_field_definitions, custom_field_values, search_preferences, property_media, pipeline_stages, campaign_steps, action_plans, action_plan_steps, transaction_checklist_items, etc.). The trade-off is application-level validation for JSONB structures.

# FullStory — Product Documentation

## 📋 Product Overview

FullStory is a **digital experience intelligence (DXI) platform** that captures and analyzes user interactions across web applications. It enables product, engineering, and UX teams to understand user behavior through session replay, analytics dashboards, error detection, and behavioral insights.

> **MVP Scope:** Web-only metrics tracking. No mobile SDKs. No AI/ML features.

**UI Conventions:** Blue primary accent (`#2563EB`), white/slate card-based layouts, Inter font, glassmorphism on overlays only. Personalized greeting on home. Persistent collapsible left sidebar (240px expanded / 64px collapsed). ⌘K opens omnisearch. See **Design System** section for full spec.

---

## 🧭 Platform Pages

### Home (Dashboard)

Personalized welcome greeting + comprehensive analytics overview organized into vertical sections:

| Section | Content |
|---|---|
| **Happening Now** | 4 metric cards (Users Today, Sessions Today, Error Rate, Avg Page Load Time) — each with value + sparkline + trend badge |
| **Hourly Active Users** | Line chart — hourly volume for current day |
| **Recent Sessions** | Live session list with "Include Live Sessions" toggle, user IDs, page URLs, pagination |
| **Understand Engagement** | 4 metric cards (New Users This Week, Mobile Sessions, Sessions/User, Clicks/Session) |
| **Top Entry Pages** | Table — page URLs ranked by entry count with percentages |
| **Sessions by Device** | Bar chart — PC, Phone, Tablet, TV, Unknown breakdown |
| **Find & Fix** | 4 friction cards (Dead Clicks, Error Clicks, Uncaught Exceptions, Network Errors) + Dead Clicks by Element table + Rage Clicks by Page table |
| **Monitor Performance** | 4 performance cards (DOM Load, Page Load, FCP, Scroll Depth) |
| **Slow Page Loads** | URL list with load times, filterable by dimension |
| **Problematic Sessions by Device** | Multi-line trend chart by device type |
| **Uncaught Exceptions** | Time-series chart of JS exceptions by error message |
| **Discover New Signals** | Top Highlighted Pages table + Aggregated Text Searches list |

**Templates section** at top: "Just watch sessions", "Web Configuration Guide", "All templates →".

---

### Search (Omnisearch)

Modal overlay (⌘K shortcut). Contains: search input, recent items list, "Start a New" tabs (Segment / Metric / Funnel / Heatmap).

**Search filter categories** (when creating a Segment): User Identification (4 filters), Defined Events (6+), Friction auto-detection (6: dead click, error click, rage click, thrashed cursor, abandoned form, crashed), Device (9+), Pages, Engagement (6+), API Events, Page Properties, Performance (6 Web Vitals), Sources, Location (4).

---

### Library

Central asset management hub. Header with "Create" button.

**Filters:** Status (Active) + Spaces (All) + Search input.

**Content type tabs:** All | Dashboards | Tables | Segments | Metrics | Funnels | Retention | Journeys | Heatmaps.

**Asset list table columns:** Icon (type-specific) | Name (with star toggle) | Recent Insights | Space | Creator | Last modified | Actions (⋮).

---

### Opportunities

Issue detection with kanban-style tracking. *(MVP: rule-based heuristics, not AI.)*

**Sub-tabs:** Overview | Spiking Issues | Funnel Drops.

**Summary panel:** Digest of recent issues with affected user counts and severity. *(AI-generated in full product; template-based in MVP.)*

**Metrics bar:** Total Opportunities | Lost Conversions | Funnel Drops | Resolved.

**Kanban columns:** Open → In Progress → Resolved. Each card: issue ID, title, timestamp, severity (Low/Medium/Critical), color-coded status dot (red=active, pink=intermittent, green=resolved).

---

### + Create Menu

Blue "+ Create" button in sidebar opens a modal with 8 asset types:

| Asset Type | Description |
|---|---|
| **Segment** | Group of users that can be analyzed across the platform |
| **Metric** | Capture key interactions and track KPIs |
| **Funnel** | Monitor and analyze actions towards a goal |
| **Retention** | Understand frequency and actions of returning users |
| **Journey** | Most common paths from an entry or exit point |
| **Heatmap** | Visual, aggregated engagement data on pages |
| **Dashboard** | Custom visualization using platform data |
| **Table** | Compare metrics and funnel conversion rates |

**Sidebar context:** When inside a Space, sub-nav appears: Dashboards, Tables, Segments, Metrics, Funnels, Retention, Journeys.

---

## 🔧 Segment Detail Page

The Segment page is the richest view — it defines a user cohort and displays a full analytics dashboard.

**Filters:** Platform tabs (Any/Web/Mobile) → User Filters (match criteria + property dropdowns) → Event Filters (behavioral conditions with "Any Activity" selector) → Exclude Filter.

**Data summary bar:** All Data count | Filtered count | Fulfill count — with percentages.

**Session list:** Live session entries with user ID, timestamp, events, page URL, pagination.

**Analytics widget grid** (20+ widgets, each expandable):

| Category | Widgets |
|---|---|
| **Users & Health** | Top Users (ranked), Segment Health (trend chart), Event Sequence (flow visualization) |
| **Friction & Pages** | Frustrated Sessions, Slowest Pages, Entry Pages, Top Pages, Error/Rage/Dead Clicks |
| **Device & Browser** | Device Breakdown, Browser Breakdown, Screen Resolution, Mobile Devices/OS/App Versions |
| **Traffic Sources** | Top Referrers, UTM Sources/Mediums/Campaigns |

---

## 📐 Creation Pages (Metric, Funnel, Retention, Journey, Heatmap, Dashboard, Table)

All creation pages share a common layout (see **Shared Components** below). This section documents only what's **unique** per asset type.

| Asset | Unique Filters | Visualization | Unique Elements |
|---|---|---|---|
| **Metric** | Metric type (Unique users/Events), Event selector, Operator, Format (Number/Decimal) | Line chart (time-series, blue solid + dashed projected) | Chart type toggles (line/table/grid), "Compare to past" toggle, "Annotations" toggle (saved only) |
| **Funnel** | Count of (Unique users), ordered Funnel Events (Step 1, 2... + Add event), session scope | Bar chart (step-by-step drop-off, 0-100%) | 3 summary metrics (conversion rate, users, median time), "Summary and funnel step breakdown" expandable, Conversion Opportunities table (saved only), Session Playlist filters: Completion + Step |
| **Retention** | Starting Event, Returning Events, Display cadence (On/Within × Day/Week/Month) | Retention curve (line, 100% → decay) + Retention Table (cohort grid: Day 0-N percentages) | Session Playlist filters: Cohort date + Return period. Duration badges instead of "Live" badges |
| **Journey** | Direction toggle (Starts with / Ends with), Page or Event selector, Advanced settings | Sankey/flow diagram (after filters applied) | "What's a Page?" help link. No Session Playlist |
| **Heatmap** | Platform tabs (Web/iOS/Android — Web only in MVP), Page or URL selector, Advanced settings | Page screenshot + click/scroll overlay | Scoping controls on saved: Segment + Device Type + Time range. Heatmap type selector (Click map/Scroll map). Click Type filter (All/Dead/Error/Rage). Element Rankings panel. Page-level metrics (Pageviews, Scroll depth, Time on page, Clicks, Users) |
| **Dashboard** | Global filter pills (Device type, Browser, Page, + Other), Segment scope, Time range scope | Grid canvas of cards | "Add a card ▾" button, "+ Add Card" in empty state, green "+" for row addition. Help footer linking to guides |
| **Table** | No filter panel — controlled via Compare Users + Group By + Date dropdowns only | No chart — pure tabular data | Addable metric columns via "+" button, expandable segment rows, sort arrows + column menu (⋮). No Session Playlist |

---

## 🔁 Shared Components

### Common Creation Page Layout

| Element | Description |
|---|---|
| Breadcrumb | ← Home > {AssetType} / New |
| Title | Editable, default "Untitled {Type}", gray placeholder background |
| Description | Optional, "Add a description... (optional)" |
| Show preview | Eye icon toggle, 0/200 character counter |
| Filters panel | Asset-specific, blue "Filters" toggle (enabled by default) |
| Apply Filters | Blue button |
| Results area | Chart/table + action buttons (Add to Home, Add to Dashboard, Export) |
| Compare users | Segment selector, default "Everyone", with Group by property dropdown |
| Session Playlist | Present on Metric, Funnel, Retention, Segment (not Journey, Heatmap, Dashboard, Table) |
| Save | Blue button, top-right |

### Saved Asset vs Creation State

| Element | Creation | Saved |
|---|---|---|
| Star/Favorite | ❌ | ✅ |
| Owner attribution | ❌ | ✅ |
| Share button | ❌ | ✅ |
| Three-dot menu (⋮) | ❌ | ✅ |
| Revert / Save As | ❌ | ✅ (Heatmap) |
| Create Alert (🔔) | ❌ | ✅ (Metric) |
| Annotations toggle | ❌ | ✅ (Metric, Dashboard) |
| Conversion Opportunities | ❌ | ✅ (Funnel) |

### Session Playlist

Present on Metric, Funnel, Retention, Segment pages. Structure: "Session Playlist (ⓘ)" header → "Include Live Sessions" toggle → AI summary prompt *(out of MVP)* → paginated session rows (Status badge → User ID → Timestamp · Events → Session type → Page URL → Location → Device).

---

## 🎨 UI/UX Design System

### Design Principles

1. **Breathable density** — Rich data + generous white space. Min 24px between cards, 16px internal padding.
2. **Progressive disclosure** — Summary first (value + trend + sparkline). Detail on click.
3. **Glassmorphism with restraint** — Only on overlays (heatmap tooltip, replay controls, modals). Never on standard cards.
4. **Data-first** — Every number gets a visual companion (sparkline, gauge, trend badge).
5. **Warm personalization** — "Good Morning, {name}" + time-contextual greeting + status summary.

### Color System

| Token | Value | Usage |
|---|---|---|
| `--color-primary` | `#2563EB` | Actions, active states, charts |
| `--color-primary-light` | `#DBEAFE` | Selected backgrounds, badges |
| `--color-primary-dark` | `#1E40AF` | Dark nav, hover states |
| `--color-surface` | `#FFFFFF` | Cards, modals, inputs |
| `--color-background` | `#F8FAFC` | Page/sidebar background |
| `--color-text-primary` | `#0F172A` | Headings, metric values |
| `--color-text-secondary` | `#64748B` | Labels, descriptions |
| `--color-success` | `#10B981` | Positive trends, resolved |
| `--color-danger` | `#EF4444` | Negative trends, errors |
| `--color-warning` | `#F59E0B` | Medium severity |
| `--color-border` | `#E2E8F0` | Card borders, dividers |
| `--color-glass` | `rgba(255,255,255,0.7)` | Glassmorphism (`backdrop-filter: blur(12px)`) |
| `--color-gradient-cta` | `linear-gradient(135deg, #2563EB, #7C3AED)` | CTA banners (max 1 per page) |

### Typography

Font: **Inter** (Google Fonts, preloaded). Fallback: `-apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif`.

| Token | Size | Weight | Use |
|---|---|---|---|
| `--text-greeting` | 28px | 600 | Personalized greeting |
| `--text-page-title` | 24px | 600 | Page titles |
| `--text-section-title` | 18px | 600 | Section headings |
| `--text-card-title` | 14px | 600 | Card headers |
| `--text-metric-value` | 32px | 700 | Large metric numbers |
| `--text-body` | 14px | 400 | Body text, table cells |
| `--text-label` | 12px | 500 | Form labels, badges |
| `--text-caption` | 11px | 400 | Timestamps, helper text |

### Spacing & Layout

| Token | Value |
|---|---|
| `--space-xs/sm/md/lg/xl/2xl` | 4 / 8 / 16 / 24 / 32 / 48 px |
| `--radius-sm/md/lg/full` | 8 / 12 / 16 / 9999 px |

**Grid:** `repeat(auto-fit, minmax(320px, 1fr))` with 24px gap. Breakpoints: ≥1280px (3-4 col + full sidebar) / 768-1279px (2 col + icon sidebar) / <768px (1 col + hamburger).

**Sidebar:** 240px expanded / 64px collapsed. Active item: pill-shaped highlight (`--color-primary-light`).

### Card Anatomy

```
┌─────────────────────────────────────────┐
│  Card Title           [Detail] [⋮]     │  14px semibold
│─────────────────────────────────────────│
│  Subtitle              target value     │  optional
│  ████  127 ml  ▐▐▐▐▐▐▐                │  32px bold + sparkline
│  ↑ 4.2% vs last week                   │  trend badge (green/red)
└─────────────────────────────────────────┘
  radius: 12px | shadow: 0 1px 3px rgba(0,0,0,0.08)
  padding: 20px | border: 1px solid var(--color-border)
```

**Variants:** Metric (value+sparkline), Chart (full chart+legend), Table (sortable data), List (scrollable items), Status (colored indicator), Composite (multiple sub-metrics in one row).

**Hover:** `translateY(-2px)` + shadow intensifies. **Loading:** Skeleton shimmer. **Empty:** Illustration + CTA. **Error:** Red left border.

### Micro-Visualizations

Embedded inline in metric cards, not separate components.

| Type | Size | Use |
|---|---|---|
| Sparkline | 80×32px | 7-30 day trend (thin blue line, no axes) |
| Waveform | 80×32px | Live/high-frequency data |
| Circular gauge | 48-96px ⌀ | Percentage/progress |
| Trend badge | inline pill | "↑4.2%" green or "↓13.8%" red |

### Chart Standards

Primary library: **Recharts**. Complex flows: **D3**.

Color palette: `#2563EB` → `#7C3AED` → `#06B6D4` → `#10B981` → `#F59E0B` → `#EF4444` (max 6). Grid lines: `--color-border` at 0.5 opacity. Tooltips: glass-panel styled.

---

## 🏗 Technical Architecture

> **MVP Scope:** Web-only tracking, Node.js/TypeScript backend, no AI/ML features.

### Tech Stack

| Layer | Technology |
|---|---|
| Frontend | TypeScript + React (SPA) |
| Backend | Node.js + TypeScript (microservices on GKE) |
| Browser SDK | JavaScript (CDN-served snippet) |
| Orchestration | Google Kubernetes Engine (GKE, auto-scaling) |
| Database | Google Cloud Bigtable (wide-column, high-throughput) |
| Blob Storage | Google Cloud Storage (session recordings, DOM snapshots) |
| Message Queue | Google Cloud Pub/Sub (async pipeline backbone) |
| Stream Processing | Google Cloud Dataflow (real-time, seconds-after-capture) |
| Data Warehouse | Google BigQuery (internal BI) |
| Export Format | Apache Parquet (Hive-partitioned) |
| Monitoring | Cloud Monitoring + PagerDuty + Slack |

### Core System Design

| Concept | Implementation |
|---|---|
| **Scalability** | Horizontal auto-scaling via GKE. Bigtable + GCS for high-throughput storage. Pub/Sub + Dataflow for streaming. |
| **Availability** | Multi-tenant cloud-only. Multi-region GCP. Hourly warehouse syncs auto-reconcile missing events. |
| **Reliability** | At-least-once delivery (<1% duplication). Dead letter queues + retry mechanisms. |
| **SPOF** | Microservices on GKE decoupled via Pub/Sub. No single service failure blocks the pipeline. |
| **Latency vs Throughput** | Stream-first for real-time analytics (seconds). Batch for warehouse sync (hourly). |
| **CAP Theorem** | AP system — prioritizes availability. Analytics eventually consistent (seconds). Replay strongly consistent. |
| **Fault Tolerance** | Dead letter queues, retry with backoff, circuit breaker pattern. |
| **Multi-Tenancy** | Exclusively multi-tenant. Logical isolation by org_id. |

### Network

| Concept | Implementation |
|---|---|
| **Protocol** | HTTPS/TLS for all client-server communication |
| **DNS/CDN** | Capture snippet via CDN. API at `api.{domain}`. Data center encoded in API key prefix. |
| **Load Balancing** | GKE built-in L7 across service pods |
| **Proxy** | GCP load balancers as reverse proxies. Optional customer-side proxy for first-party collection. |

### API (Server API v2, REST/JSON)

**Auth:** API key via `Authorization: Basic {KEY}`. Admin/Architect permissions for data retrieval.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/v2/users` | Create/update user |
| POST | `/v2/users/batch` | Batch import (up to 50K) |
| POST | `/v2/users/stream` | Async stream import |
| GET/DELETE | `/v2/users` | List/delete users |
| POST | `/v2/events` | Create custom events |
| POST | `/v2/events/batch` | Batch create events |
| GET | `/v2/sessions/{id}` | Get session details |
| GET | `/v2/sessions/{id}/events` | Get full captured events |
| GET | `/sessions/v2?email={email}` | List sessions for user |
| GET | `/v2/organization/quotas` | Get quota usage |

**Browser API:** `FS.identify(uid, vars)`, `FS.event(name, props)`, `FS.setUserVars(vars)`, `FS.getCurrentSessionURL()`, `FS.shutdown()` / `FS.restart()`.

**Rate limiting:** 429 on quota exceeded. Quotas are org-level (500K events/mo on paid plans).

**Idempotency:** Duplicate prevention via session.id + event timestamp. Server events stitched to sessions via `session.id` or `session.use_most_recent`.

**Webhooks (Streams):** Push-based, event-driven. Up to 25 concurrent streams. Supports single-event and multi-event pattern matching.

### Data Model

**Storage:**

| Store | Technology | Purpose |
|---|---|---|
| Bigtable | Wide-column NoSQL | Events, users, sessions (high-throughput) |
| GCS | Object storage | DOM snapshots, page assets, heatmap screenshots |
| BigQuery | Data warehouse | Internal analytics, BI via Looker |

**Entities:**

| Entity | Key Fields |
|---|---|
| Organization | org_id, name, plan, quotas, data_center |
| User | user_id, uid, email, display_name, custom_properties |
| Session | session_id, user_id, device_id, start_time, platform |
| Event | event_id, session_id, event_type, event_time, properties |
| Segment | segment_id, name, filter_criteria, space_id |
| Metric | metric_id, metric_type, event_filter, format |
| Funnel | funnel_id, steps[], count_type |
| Retention | retention_id, starting_event, returning_events, cadence |
| Journey | journey_id, direction, page_or_event |
| Heatmap | heatmap_id, platform, page_or_url |
| Dashboard | dashboard_id, cards[], global_filters, segment_scope |
| Table | table_id, columns[], compare_users, group_by |

### Data Pipeline

```
Browser SDK → [HTTPS] → Ingestion (GKE) → [Pub/Sub] → Dataflow
    ├──▶ Bigtable (real-time analytics) → Dashboard/Search UI
    ├──▶ GCS (session replay storage) → Replay Player
    ├──▶ Bigtable (heatmap aggregation) → Page Snapshot + Overlay
    └──▶ Warehouse Sync (hourly batch) → BigQuery / Snowflake / Redshift / S3
```

**Dashboard rendering:** Client-side parallel queries per card. Global filters (segment, time range) applied to all cards. Partial loading — fast cards appear immediately.

### Caching

| Layer | Strategy |
|---|---|
| CDN | JS snippet + static assets |
| Dashboard cards | Independent per-card caching, incremental refresh on filter change |
| Heatmap | Page snapshot reused across configs; coordinates cached per page×time×segment |
| Table columns | Each column metric cached independently; adding columns doesn't recompute existing |
| Warehouse sync | Lookup tables for events/pages/elements synced hourly |

### Key Tradeoffs

| Tradeoff | Choice | Rationale |
|---|---|---|
| Vertical vs Horizontal | Horizontal (GKE) | Elastic scale for high event throughput |
| Batch vs Stream | Both | Stream for real-time; batch for warehouse reliability |
| Strong vs Eventual consistency | Eventual (analytics), Strong (replay) | Analytics tolerates seconds of lag; replay must be exact |
| Push vs Pull | Push (Streams) for real-time; Pull (REST) on demand | Push eliminates polling waste |
| Multi vs Single tenant | Multi-tenant only | Cost-efficient logical isolation via org_id |

### Security

**Auth:** OAuth 2.0 (web app), API key (Server API). Keys encode data center region. **Privacy:** Configurable PII masking via CSS selectors / data attributes. Audit Trails API for change history. **Deletion:** Async user deletion removes all data (sessions, events, properties). **Compliance:** GDPR support via deletion APIs and privacy controls.

### Integrations

Data warehouses (BigQuery, Snowflake, Redshift, Databricks), cloud storage (S3, GCS, Azure Blob), analytics (Google Analytics, Segment, Adobe), error monitoring (Sentry, New Relic), CRM (Salesforce, Intercom), automation (Zapier, Adobe Experience Platform).

### User Roles

| Role | Access |
|---|---|
| Admin | Full platform + full API |
| Architect | Technical features (API, Data Export, Page Definitions) |
| Standard | Core analytics (segments, metrics, dashboards, replay) |

---

## 📂 Project Folder Structure

This section maps the project structure, organized by service boundary.

```
fullstory/
│
├── docs/                                        # Documentation & specs
│   ├── claude-md/                               # This document
│   │   └── CLAUDE.md
│   ├── api/
│   │   ├── openapi-v2.yaml                      # Server API v2 OpenAPI spec
│   │   ├── browser-api.md                       # FS.identify, FS.event, FS.setUserVars
│   │   └── deprecation-notices/
│   │       └── v1-sunset.md                     # V1 API sunset (June 2022)
│   ├── architecture/
│   │   ├── system-overview.md                   # High-level architecture diagram
│   │   ├── data-pipeline.md                     # Ingestion → Pub/Sub → Dataflow → Bigtable/GCS
│   │   └── decisions/
│   │       ├── ADR-001-bigtable-over-sql.md
│   │       ├── ADR-002-pubsub-over-cloud-tasks.md
│   │       └── ADR-003-multi-tenant-only.md
│   ├── data-model/
│   │   ├── entities.md                          # Organization, User, Session, Event, + 8 asset types
│   │   ├── event-types.md                       # navigate, click, change, console-error, custom, etc.
│   │   └── warehouse-schema/
│   │       ├── parquet-format.md                 # Hive-partitioned layout
│   │       ├── bigquery-schema.sql
│   │       ├── snowflake-schema.sql
│   │       └── redshift-schema.sql
│   └── runbooks/
│       ├── deployment.md
│       ├── incident-response.md
│       └── capacity-planning.md
│
├── frontend/                                    # React SPA (TypeScript)
│   ├── package.json
│   ├── vite.config.ts
│   ├── tsconfig.json
│   ├── public/
│   │   ├── index.html
│   │   └── favicon.ico
│   └── src/
│       ├── main.tsx                             # React entry point
│       ├── App.tsx                              # Root router + layout shell
│       ├── routes.tsx                           # Route definitions
│       │
│       ├── layouts/
│       │   ├── AppLayout.tsx                    # Sidebar + top bar + main content area
│       │   ├── Sidebar/
│       │   │   ├── Sidebar.tsx                  # Persistent left sidebar
│       │   │   ├── PrimaryNav.tsx               # Home, Search, Library, Opportunities, Conversions
│       │   │   ├── SpacesNav.tsx                # Private, {space_name} + sub-items (Dashboards, Tables, etc.)
│       │   │   ├── StarredNav.tsx               # Starred segments (Everyone, Mobile, New this week, etc.)
│       │   │   ├── ToolsNav.tsx                 # Inventories, Alerts, Metrics
│       │   │   └── SidebarToggle.tsx            # Collapse/expand (« icon)
│       │   └── TopBar/
│       │       ├── TopBar.tsx
│       │       ├── WorkspaceSelector.tsx        # "{workspace_name} ▾" dropdown
│       │       ├── GlobalSearch.tsx             # Search bar (⌘K shortcut)
│       │       └── UserMenu.tsx                 # Notifications, help, profile icons
│       │
│       ├── pages/
│       │   ├── home/
│       │   │   ├── HomePage.tsx                 # Dashboard overview page
│       │   │   ├── sections/
│       │   │   │   ├── TemplatesSection.tsx     # "Not sure where to start?" cards
│       │   │   │   ├── HappeningNow.tsx         # Users Today, Sessions Today, Error Rate, Avg Load Time
│       │   │   │   ├── HourlyActiveUsers.tsx    # Line chart — hourly user activity
│       │   │   │   ├── RecentSessions.tsx       # Live session list with "Include Live Sessions" toggle
│       │   │   │   ├── EngagementSection.tsx    # New Users, Mobile Sessions, Sessions/User, Clicks/Session
│       │   │   │   ├── TopEntryPages.tsx        # Entry pages table with pagination
│       │   │   │   ├── SessionsByDevice.tsx     # Device distribution chart (PC, Phone, TV, Tablet)
│       │   │   │   ├── FindAndFix.tsx           # Dead Clicks, Error Clicks, Uncaught Exceptions, Network Errors
│       │   │   │   ├── DeadClicksByElement.tsx  # Dead clicks table by element text
│       │   │   │   ├── RageClicksByPage.tsx     # Rage clicks table by page URL
│       │   │   │   ├── PerformanceMonitor.tsx   # DOM Load, Page Load, FCP, Scroll Depth
│       │   │   │   ├── SlowPageLoads.tsx        # Slow page URLs with load times
│       │   │   │   ├── ProblematicSessions.tsx  # Multi-line chart by device type
│       │   │   │   ├── UncaughtExceptions.tsx   # Time-series exception chart
│       │   │   │   └── DiscoverSignals.tsx      # Top Highlighted Pages, Aggregated Text Searches
│       │   │   └── hooks/
│       │   │       └── useHomeDashboard.ts      # Data fetching for home metrics
│       │   │
│       │   ├── search/
│       │   │   ├── SearchPage.tsx               # Omnisearch modal (⌘K)
│       │   │   ├── RecentItems.tsx              # "Pick up where you left off"
│       │   │   ├── CreateNew.tsx                # Segment | Metric | Funnel | Heatmap tabs
│       │   │   └── filters/
│       │   │       ├── UserIdentification.tsx   # Email, Name, Signed-up status, User ID
│       │   │       ├── DefinedEvents.tsx        # Add to Cart, Console errors, etc.
│       │   │       ├── FrictionFilters.tsx      # Dead clicked, Error clicked, Rage clicked, etc.
│       │   │       ├── DeviceFilters.tsx        # Device type, Browser, OS, Display dimensions
│       │   │       ├── PageFilters.tsx          # Visited Page is: ...
│       │   │       ├── EngagementFilters.tsx    # Clicked text, Visited Page, Total sessions
│       │   │       ├── ApiEventFilters.tsx      # Custom API events
│       │   │       ├── PerformanceFilters.tsx   # Page load, FCP, CLS, FID, LCP thresholds
│       │   │       ├── SourceFilters.tsx        # Referrer URL
│       │   │       └── LocationFilters.tsx      # City, State/region, Country, IP
│       │   │
│       │   ├── library/
│       │   │   ├── LibraryPage.tsx              # Asset management hub
│       │   │   ├── TemplateCards.tsx            # Just watch sessions, Web Config Guide, All templates
│       │   │   ├── AssetFilters.tsx             # Status (Active), Spaces (All spaces), Search
│       │   │   ├── ContentTypeTabs.tsx          # All | Dashboards | Tables | Segments | Metrics | Funnels | etc.
│       │   │   └── AssetListTable.tsx           # Paginated table (Name, Insights, Space, Creator, Modified)
│       │   │
│       │   ├── opportunities/
│       │   │   ├── OpportunitiesPage.tsx        # Rule-based issue detection (heuristics)
│       │   │   ├── SubNavTabs.tsx               # Overview | Spiking Issues | Funnel Drops
│       │   │   ├── SummaryPanel.tsx             # "Summary of Recent Opportunities"
│       │   │   ├── SummaryMetrics.tsx           # Total Opportunities, Lost Conversions, Funnel Drops, Resolved
│       │   │   ├── KanbanBoard.tsx              # Open | In Progress | Resolved columns
│       │   │   └── IssueCard.tsx                # FS-{id}, title, severity, timestamp, status dot
│       │   │
│       │   └── conversions/                     # ❌ Not yet documented
│       │       └── ConversionsPage.tsx
│       │
│       ├── assets/                              # Analytics asset creation & detail pages
│       │   ├── shared/
│       │   │   ├── AssetHeader.tsx              # Title (editable), Description, Show preview (0/200)
│       │   │   ├── SaveButton.tsx               # Blue "Save" button (top-right)
│       │   │   ├── ShareButton.tsx              # "Share" (visible on saved assets only)
│       │   │   ├── OwnerAttribution.tsx         # "Owner {asset_owner}" (saved assets only)
│       │   │   ├── FilterToggle.tsx             # Blue "Filters" toggle (enabled by default)
│       │   │   ├── ApplyFiltersButton.tsx       # "Apply Filters" button
│       │   │   ├── SessionPlaylist/
│       │   │   │   ├── SessionPlaylist.tsx      # Shared session list component
│       │   │   │   ├── SessionRow.tsx           # Live badge / duration → User ID → events → URL → location
│       │   │   │   ├── LiveToggle.tsx           # "Include Live Sessions" blue toggle
│       │   │   │   └── GenerateSummary.tsx      # "Summarize highlights from last 10 sessions" + link
│       │   │   ├── ResultsActions/
│       │   │   │   ├── AddToHome.tsx            # "Add to Home ▾" dropdown
│       │   │   │   ├── AddToDashboard.tsx       # "Add to Dashboard 📊" button
│       │   │   │   ├── ExportButton.tsx         # "Export ▾" (blue outline)
│       │   │   │   └── CreateAlertButton.tsx    # 🔔 "Create Alert" (saved Metrics only)
│       │   │   ├── CompareUsers.tsx             # Segment selector (default: "Everyone")
│       │   │   ├── GroupBySelector.tsx          # "Choose property..." / "Group by" dropdown
│       │   │   ├── TimeRangeSelector.tsx        # "Past 7 days ▾" / "Past 30 days ▾"
│       │   │   ├── ChartTypeToggle.tsx          # Line | Table | Grid view icons
│       │   │   └── AnnotationsToggle.tsx        # "Annotations" toggle (saved Metrics/Dashboards)
│       │   │
│       │   ├── segments/
│       │   │   ├── SegmentCreate.tsx            # Creation page
│       │   │   ├── SegmentDetail.tsx            # Saved segment view
│       │   │   ├── filters/
│       │   │   │   ├── PlatformFilter.tsx       # Web only in MVP (UI shows Any Platform | Web | Mobile Apps)
│       │   │   │   ├── UserFilters.tsx          # Match criteria + filter fields (Email, Name, etc.)
│       │   │   │   ├── EventFilters.tsx         # Event conditions (Console error, Custom Event, etc.)
│       │   │   │   └── ExcludeFilter.tsx        # "and also performs..." exclusion
│       │   │   ├── DataSummaryBar.tsx           # All Data / Filtered / Fulfill tabs with counts
│       │   │   └── widgets/                     # Analytics dashboard grid (20+ widgets)
│       │   │       ├── TopUsers.tsx
│       │   │       ├── SegmentHealth.tsx
│       │   │       ├── EventSequence.tsx        # Flow visualization with "Explore in Funnel" button
│       │   │       ├── FrustratedSessions.tsx
│       │   │       ├── SlowestPages.tsx
│       │   │       ├── MostCommonEntryPages.tsx
│       │   │       ├── TopPages.tsx
│       │   │       ├── ErrorClicks.tsx
│       │   │       ├── RageClicks.tsx
│       │   │       ├── DeadClicks.tsx
│       │   │       ├── DeviceBreakdown.tsx
│       │   │       ├── BrowserBreakdown.tsx
│       │   │       ├── ScreenResolutionBreakdown.tsx
│       │   │       ├── MobileDevices.tsx
│       │   │       ├── MobileAppVersions.tsx
│       │   │       ├── MobileOSVersions.tsx
│       │   │       ├── TopReferrers.tsx
│       │   │       ├── TopUTMSources.tsx
│       │   │       ├── TopUTMMediums.tsx
│       │   │       ├── TopUTMCampaigns.tsx
│       │   │       └── UserTrends.tsx
│       │   │
│       │   ├── metrics/
│       │   │   ├── MetricCreate.tsx             # Creation page
│       │   │   ├── MetricDetail.tsx             # Saved view
│       │   │   ├── MetricFilters.tsx            # Metric type (Unique users/Events), Event selector, Operator, Format
│       │   │   └── MetricChart.tsx              # Line chart with Compare to past, Daily/Weekly toggle
│       │   │
│       │   ├── funnels/
│       │   │   ├── FunnelCreate.tsx             # Creation page
│       │   │   ├── FunnelDetail.tsx             # Saved view
│       │   │   ├── FunnelFilters.tsx            # Count of, Funnel Events (ordered steps), + Add event
│       │   │   ├── FunnelStepConfig.tsx         # Per-step: Event type ▾ → Condition ▾ → PATH ▾ → value
│       │   │   ├── FunnelBarChart.tsx           # Bar visualization with step labels and counts
│       │   │   ├── FunnelSummaryMetrics.tsx     # Conversion rate, Users, Median time to convert
│       │   │   ├── FunnelStepBreakdown.tsx      # Expandable "Summary and funnel step breakdown"
│       │   │   └── ConversionOpportunities.tsx  # Table: Event, Impact, Affected Users, Lost Conversions
│       │   │
│       │   ├── retention/
│       │   │   ├── RetentionCreate.tsx          # Creation page
│       │   │   ├── RetentionDetail.tsx          # Saved view
│       │   │   ├── RetentionFilters.tsx         # Starting Event, Returning Events, Display cadence
│       │   │   ├── RetentionCurve.tsx           # Line chart (100% → decay over Day 0-6+)
│       │   │   └── RetentionTable.tsx           # Cohort table: Date, Users, Day 0-6 percentages
│       │   │
│       │   ├── journeys/
│       │   │   ├── JourneyCreate.tsx            # Creation page
│       │   │   ├── JourneyDetail.tsx            # Saved view with Sankey/flow diagram
│       │   │   └── JourneyFilters.tsx           # Starts with / Ends with toggle, Page or event, Advanced settings
│       │   │
│       │   ├── heatmaps/
│       │   │   ├── HeatmapCreate.tsx            # Creation page
│       │   │   ├── HeatmapDetail.tsx            # Saved view
│       │   │   ├── HeatmapFilters.tsx           # Platform tabs (Web only in MVP), Page or URL selector
│       │   │   ├── HeatmapCanvas.tsx            # Page screenshot + color overlay rendering
│       │   │   ├── HeatmapMetrics.tsx           # Pageviews, Scroll depth, Time on page, Clicks, Users
│       │   │   ├── ClickTypeFilter.tsx          # All clicks | Dead clicks | Error clicks | Rage clicks
│       │   │   ├── HeatmapTypeSelector.tsx      # "Click map ▾" dropdown (click/scroll/attention)
│       │   │   └── ElementRankings.tsx          # Right panel: ranked clicked elements with CSS selectors
│       │   │
│       │   ├── dashboards/
│       │   │   ├── DashboardCreate.tsx          # Creation page
│       │   │   ├── DashboardDetail.tsx          # Saved view
│       │   │   ├── DashboardFilters.tsx         # Filter pills (Device, Browser, Page) + Segment/Time scope
│       │   │   ├── DashboardCanvas.tsx          # Grid layout for card placement
│       │   │   ├── AddCardButton.tsx            # "+ Add Card" button + "Add a card ▾" dropdown
│       │   │   ├── DashboardCard.tsx            # Individual card wrapper (metric/funnel/chart reference)
│       │   │   └── sections/                    # Template dashboard sections
│       │   │       ├── KPISection.tsx            # Total Dead Clicks, Mobile %, Page Load, Console Errors
│       │   │       ├── EngagementSection.tsx     # Scroll Depth by Device, Page Load by Browser
│       │   │       ├── FunnelSection.tsx         # Define Funnels, Compare Your Funnel by device
│       │   │       ├── FrictionSection.tsx       # Error Click %, Slow Page Load %, Rage Clicks, Pinch-to-zoom
│       │   │       └── ErrorsSection.tsx         # Network Errors by Status, Top Uncaught Exceptions
│       │   │
│       │   └── tables/
│       │       ├── TableCreate.tsx              # Creation page
│       │       ├── TableDetail.tsx              # Saved view
│       │       ├── TableControls.tsx            # Compare Users, Group By, Date (no filter panel)
│       │       ├── DataTable.tsx                # Expandable rows (segments) × addable columns (metrics)
│       │       └── AddColumnButton.tsx          # Blue "+" to add metric columns
│       │
│       ├── components/                          # Global reusable components
│       │   ├── CreateMenu/
│       │   │   ├── CreateMenu.tsx               # "+ Create" dropdown modal
│       │   │   └── CreateMenuItem.tsx           # Icon + name + description per asset type
│       │   ├── MetricCard.tsx                   # Small stat card (value + trend + sparkline)
│       │   ├── Pagination.tsx                   # "1-10 of {N}" with prev/next arrows
│       │   ├── StarToggle.tsx                   # Favorite/bookmark toggle
│       │   ├── ThreeDotMenu.tsx                 # ⋮ contextual actions menu
│       │   ├── InfoTooltip.tsx                  # ⓘ icon with tooltip content
│       │   ├── EmptyState.tsx                   # Illustration + CTA for empty views
│       │   ├── LoadingSpinner.tsx               # "Loading..." indicator
│       │   ├── charts/
│       │   │   ├── LineChart.tsx                # Time-series line chart (Metrics, Retention, etc.)
│       │   │   ├── BarChart.tsx                 # Vertical bar chart (Funnels)
│       │   │   ├── HorizontalBar.tsx            # Horizontal bar chart (Browser breakdown, UTM sources)
│       │   │   ├── StackedBar.tsx               # Stacked bar (Compare Funnel by device)
│       │   │   └── MultiLineChart.tsx           # Multi-series line (Problematic Sessions by Device)
│       │   └── filters/
│       │       ├── FilterPill.tsx               # Blue outline pill button (Device type, Browser, Page)
│       │       ├── SegmentSelector.tsx          # Segment dropdown (default: "Everyone")
│       │       └── DateRangePicker.tsx          # Time range dropdown with presets
│       │
│       ├── context/
│       │   ├── AuthContext.tsx                  # JWT-based auth state, user session, permissions
│       │   ├── WorkspaceContext.tsx             # Active workspace, org_id
│       │   ├── SpaceContext.tsx                 # Active space
│       │   └── FilterContext.tsx                # Global filter state (segment, time range)
│       │
│       ├── services/
│       │   ├── api.ts                           # Base API client
│       │   ├── auth.ts                          # Login, token refresh, API key management
│       │   ├── users.ts                         # /v2/users, /v2/users/batch, /v2/users/stream
│       │   ├── events.ts                        # /v2/events, /v2/events/batch
│       │   ├── sessions.ts                      # /v2/sessions/{id}, /v2/sessions/{id}/events
│       │   ├── segments.ts                      # Segment CRUD + analytics queries
│       │   ├── metrics.ts                       # Metric CRUD + time-series queries
│       │   ├── funnels.ts                       # Funnel CRUD + step-by-step conversion queries
│       │   ├── retention.ts                     # Retention CRUD + cohort curve computation
│       │   ├── journeys.ts                      # Journey CRUD + path analysis queries
│       │   ├── heatmaps.ts                      # Heatmap CRUD + coordinate aggregation + screenshot
│       │   ├── dashboards.ts                    # Dashboard CRUD + card management
│       │   ├── tables.ts                        # Table CRUD + cross-entity aggregation
│       │   ├── opportunities.ts                 # Issue detection queries
│       │   ├── search.ts                        # Omnisearch queries across all asset types
│       │   ├── library.ts                       # Library listing, filtering, sorting
│       │   ├── alerts.ts                        # Alert CRUD (linked from Metrics)
│       │   └── organization.ts                  # /v2/organization/quotas, settings
│       │
│       ├── hooks/
│       │   ├── useSessionPlaylist.ts            # Shared hook for session playlist data + pagination
│       │   ├── useMetricChart.ts                # Time-series data fetching with compare/group
│       │   ├── useFunnelData.ts                 # Funnel step computation + conversion metrics
│       │   ├── useRetentionCohort.ts            # Retention curve + table computation
│       │   ├── useHeatmapData.ts                # Click coordinates + page snapshot loading
│       │   ├── useLiveSessions.ts               # WebSocket/polling for live session updates
│       │   ├── useCreateAsset.ts                # Shared creation flow (save, validate, redirect)
│       │   └── useExport.ts                     # Export data as CSV/PDF
│       │
│       ├── types/
│       │   ├── user.ts                          # User, uid, email, display_name, custom_properties
│       │   ├── session.ts                       # Session, device_id, platform, event_count
│       │   ├── event.ts                         # Event, event_type, event_time, event_properties
│       │   ├── segment.ts                       # Segment, filter_criteria, space_id
│       │   ├── metric.ts                        # Metric, metric_type, event_filter, format
│       │   ├── funnel.ts                        # Funnel, steps[], count_type, conversion_rate
│       │   ├── retention.ts                     # Retention, starting_event, returning_events, cadence
│       │   ├── journey.ts                       # Journey, direction, page_or_event
│       │   ├── heatmap.ts                       # Heatmap, platform, page_or_url, click_type
│       │   ├── dashboard.ts                     # Dashboard, cards[], global_filters
│       │   ├── table.ts                         # Table, columns[], compare_users, group_by
│       │   ├── opportunity.ts                   # Opportunity, severity, status (Open/InProgress/Resolved)
│       │   └── organization.ts                  # Organization, plan, quotas, data_center
│       │
│       └── styles/
│           ├── globals.css                      # CSS variables, color tokens, typography (Inter font)
│           ├── sidebar.css
│           ├── cards.css                        # Metric card, dashboard card styles
│           └── charts.css                       # Chart container responsive styles
│
├── backend/                                     # Microservices (GKE, Node.js/TypeScript)
│   ├── service-template/                        # Shared service template (inherited by all services)
│   │   ├── Dockerfile
│   │   ├── k8s/
│   │   │   ├── deployment.yaml
│   │   │   ├── service.yaml
│   │   │   └── hpa.yaml                         # Horizontal Pod Autoscaler
│   │   ├── health/
│   │   │   ├── liveness.ts
│   │   │   └── readiness.ts
│   │   ├── middleware/
│   │   │   ├── auth.ts                          # API key validation, permission checks
│   │   │   ├── rateLimiter.ts                   # Per-org quota enforcement (429 responses)
│   │   │   ├── tenantContext.ts                 # Org-ID extraction and row-level isolation
│   │   │   └── requestId.ts                     # Trace ID propagation
│   │   └── pubsub/
│   │       ├── publisher.ts                     # Cloud Pub/Sub publish helpers
│   │       └── subscriber.ts                    # Cloud Pub/Sub pull subscription consumer
│   │
│   ├── api-gateway/                             # API Gateway
│   │   ├── package.json
│   │   ├── tsconfig.json
│   │   ├── src/
│   │   │   ├── app.ts                           # Express/Fastify app setup
│   │   │   ├── routes/
│   │   │   │   ├── v2Users.ts                   # POST/GET/DELETE /v2/users
│   │   │   │   ├── v2UsersBatch.ts              # POST /v2/users/batch (50K max)
│   │   │   │   ├── v2UsersStream.ts             # POST /v2/users/stream (async)
│   │   │   │   ├── v2Events.ts                  # POST /v2/events, /v2/events/batch
│   │   │   │   ├── v2Sessions.ts                # GET /v2/sessions/{id}, /{id}/events
│   │   │   │   ├── v2SessionsList.ts            # GET /sessions/v2?email= (up to 20 sessions)
│   │   │   │   ├── v2Organization.ts            # GET /v2/organization/quotas
│   │   │   │   └── health.ts                    # GET /health
│   │   │   └── middleware/
│   │   │       └── datacenterRouter.ts          # Route by API key prefix (na1, eu1, etc.)
│   │   └── Dockerfile
│   │
│   ├── ingestion-service/                       # High-throughput web event ingestion
│   │   ├── package.json
│   │   ├── src/
│   │   │   ├── receiver/
│   │   │   │   ├── browserEvents.ts             # Browser SDK event stream receiver
│   │   │   │   └── serverEvents.ts              # Server API event receiver (stitch to sessions)
│   │   │   ├── enrichment/
│   │   │   │   ├── deviceDetection.ts           # Device type, browser, OS parsing
│   │   │   │   ├── geoLocation.ts               # IP → City, State, Country
│   │   │   │   ├── utmExtraction.ts             # UTM source/medium/campaign from referrer
│   │   │   │   └── elementMatching.ts           # Match events against defined elements/pages
│   │   │   └── publisher/
│   │   │       └── eventPublisher.ts            # Publish to Pub/Sub topics
│   │   └── Dockerfile
│   │
│   ├── session-service/                         # Session management & replay
│   │   ├── package.json
│   │   ├── src/
│   │   │   ├── sessionBuilder.ts                # Assemble session from event stream
│   │   │   ├── replayRenderer.ts                # DOM snapshot reconstruction for pixel-perfect replay
│   │   │   └── storage/
│   │   │       ├── bigtableStore.ts             # Session metadata in Bigtable
│   │   │       └── gcsStore.ts                  # Raw DOM snapshots, assets in GCS
│   │   └── Dockerfile
│   │
│   ├── analytics-service/                       # Query engine for segments, metrics, funnels, etc.
│   │   ├── package.json
│   │   ├── src/
│   │   │   ├── segments/
│   │   │   │   ├── segmentEngine.ts             # Filter evaluation (user + event + exclude)
│   │   │   │   └── segmentWidgets.ts            # 20+ widget computations (top users, friction, etc.)
│   │   │   ├── metrics/
│   │   │   │   ├── metricEngine.ts              # Time-series aggregation (unique users, events, ratios)
│   │   │   │   └── metricAlerts.ts              # Threshold-based alert triggering
│   │   │   ├── funnels/
│   │   │   │   ├── funnelEngine.ts              # Ordered step evaluation within session scope
│   │   │   │   └── conversionOpportunities.ts   # Conversion impact analysis (rule-based)
│   │   │   ├── retention/
│   │   │   │   └── cohortEngine.ts              # Cohort curve computation (Day 0-N retention %)
│   │   │   ├── journeys/
│   │   │   │   └── pathEngine.ts                # Common paths from entry/exit via Sankey aggregation
│   │   │   ├── heatmaps/
│   │   │   │   ├── coordinateAggregator.ts      # Click/scroll coordinate aggregation per page
│   │   │   │   └── pageRenderer.ts              # Server-side web page snapshot rendering
│   │   │   ├── dashboards/
│   │   │   │   └── cardResolver.ts              # Parallel card query resolution with global filters
│   │   │   ├── tables/
│   │   │   │   └── crossAggregator.ts           # Segment (rows) × Metric (columns) cross-join
│   │   │   └── search/
│   │   │       └── omnisearch.ts                # Cross-entity search (dashboards, segments, metrics, etc.)
│   │   └── Dockerfile
│   │
│   ├── opportunities-service/                   # Issue detection (rule-based, no AI in MVP)
│   │   ├── package.json
│   │   ├── src/
│   │   │   ├── issueDetector.ts                 # Rule-based UX issue detection (spiking errors, friction)
│   │   │   ├── severityClassifier.ts            # Low / Medium / Critical classification
│   │   │   └── summaryGenerator.ts              # Template-based summary (no AI in MVP)
│   │   └── Dockerfile
│   │
│   ├── streams-service/                         # Real-time behavioral webhooks (Anywhere: Activation)
│   │   ├── package.json
│   │   ├── src/
│   │   │   ├── streamManager.ts                 # Up to 25 concurrent streams per org
│   │   │   ├── patternMatcher.ts                # Single-event + multi-event pattern matching
│   │   │   └── webhookDispatcher.ts             # HTTP POST to customer webhook endpoints
│   │   └── Dockerfile
│   │
│   ├── warehouse-sync-service/                  # Hourly batch sync (Anywhere: Warehouse)
│   │   ├── package.json
│   │   ├── src/
│   │   │   ├── syncScheduler.ts                 # Hourly sync orchestration
│   │   │   ├── exporters/
│   │   │   │   ├── bigqueryExporter.ts
│   │   │   │   ├── snowflakeExporter.ts
│   │   │   │   ├── redshiftExporter.ts
│   │   │   │   ├── s3Exporter.ts
│   │   │   │   ├── gcsExporter.ts
│   │   │   │   ├── azureBlobExporter.ts
│   │   │   │   └── databricksExporter.ts
│   │   │   ├── transforms/
│   │   │   │   ├── parquetWriter.ts             # Hive-partitioned parquet format
│   │   │   │   └── lookupTables.ts              # Events/pages/elements definition sync
│   │   │   └── reconciliation/
│   │   │       └── missingEventBackfill.ts      # Auto-reconcile missing events in subsequent syncs
│   │   └── Dockerfile
│   │
│   └── notification-service/                    # Alerts & notifications
│       ├── package.json
│       ├── src/
│       │   ├── alertEvaluator.ts                # Metric threshold evaluation
│       │   ├── channels/
│       │   │   ├── email.ts
│       │   │   ├── slack.ts
│       │   │   └── inApp.ts                     # Bell icon notifications
│       │   └── digestBuilder.ts                 # Periodic summary digests
│       └── Dockerfile
│
├── sdks/                                        # Client-side capture SDK (web only in MVP)
│   └── browser/
│       ├── src/
│       │   ├── capture/
│       │   │   ├── dom_observer.js              # MutationObserver for DOM changes
│       │   │   ├── click_tracker.js             # Click, dead click, rage click detection
│       │   │   ├── scroll_tracker.js            # Scroll depth, scroll events
│       │   │   ├── network_observer.js          # XHR/Fetch network request capture
│       │   │   ├── console_observer.js          # Console.log/error/warn capture
│       │   │   └── performance_observer.js      # FCP, LCP, CLS, FID, page load metrics
│       │   ├── api/
│       │   │   ├── identify.js                  # FS.identify(uid, vars)
│       │   │   ├── event.js                     # FS.event(name, properties)
│       │   │   ├── setUserVars.js               # FS.setUserVars(vars)
│       │   │   ├── getCurrentSessionURL.js      # FS.getCurrentSessionURL()
│       │   │   └── shutdown.js                  # FS.shutdown() / FS.restart()
│       │   ├── privacy/
│       │   │   ├── element_blocker.js           # CSS selector-based PII masking
│       │   │   └── data_attribute_rules.js      # data-fs-* attribute privacy controls
│       │   └── transport/
│       │       └── event_sender.js              # Compressed HTTPS event stream to ingestion
│       └── dist/
│           └── fullstory.min.js                 # CDN-distributed capture snippet
│
├── infrastructure/                              # GCP Infrastructure-as-Code
│   ├── terraform/
│   │   ├── gke/
│   │   │   ├── cluster.tf                       # GKE cluster (auto-scaling)
│   │   │   ├── node_pools.tf                    # Node pool configurations per service tier
│   │   │   └── networking.tf                    # VPC, firewall rules, load balancers
│   │   ├── bigtable/
│   │   │   ├── instance.tf                      # Bigtable instance
│   │   │   ├── tables.tf                        # Table schemas (events, sessions, users)
│   │   │   └── column_families.tf
│   │   ├── gcs/
│   │   │   └── buckets.tf                       # Session replay, page assets, warehouse staging
│   │   ├── pubsub/
│   │   │   ├── topics.tf                        # Event topics (ingestion, processing, export)
│   │   │   └── subscriptions.tf                 # Pull subscriptions per consumer service
│   │   ├── dataflow/
│   │   │   └── pipelines.tf                     # Streaming pipeline definitions
│   │   └── monitoring/
│   │       ├── dashboards.tf                    # Cloud Monitoring dashboards
│   │       ├── alerts.tf                        # PagerDuty/Slack alert policies
│   │       └── slos.tf                          # SLO definitions
│   │
│   ├── kubernetes/
│   │   ├── namespaces/
│   │   │   ├── ingestion.yaml
│   │   │   ├── analytics.yaml
│   │   │   ├── export.yaml
│   │   │   └── frontend.yaml
│   │   └── config/
│   │       ├── quotas.yaml                      # Per-namespace resource quotas
│   │       └── network-policies.yaml            # Inter-service communication rules
│   │
│   └── cost-management/
│       ├── billing-pipeline/                    # Cloud billing → BigQuery → Looker
│       │   ├── transform.sql
│       │   └── looker_dashboard.lookml
│       └── slack-alerting/
│           └── cost_spike_alert.py              # Day/week/month cost spike notifications
│
├── integrations/                                # Third-party integration connectors
│   ├── segment/                                 # Segment CDP middleware
│   ├── google-analytics/                        # GA Universal custom dimension integration
│   ├── sentry/                                  # Error monitoring session linking
│   ├── new-relic/                               # Trace → session URL mapping
│   ├── salesforce/                              # CRM session data push
│   ├── intercom/                                # Session summaries
│   ├── adobe-experience-platform/               # AEP event streaming
│   ├── zapier/                                  # Webhook-based automation
│   └── datalayer-observer/                      # DLO library (Google Tag Manager, Adobe)
│
└── emulators/                                   # Local dev emulators
    ├── bigtable-emulator/                       # Google Bigtable emulator with persistence
    └── gcs-emulator/                            # Google Cloud Storage emulator with persistence
```

### Folder Structure — Key Design Decisions

**TypeScript everywhere (MVP):** TypeScript for both frontend (React) and backend (Node.js), enabling shared type definitions, validation logic, and developer velocity.

**Frontend is a single React SPA** with route-based code splitting. All 8 asset types follow a consistent `{Type}Create.tsx` + `{Type}Detail.tsx` pattern, sharing components via `assets/shared/`.

**Backend follows a microservices architecture** on GKE, with a shared `service-template` that all services inherit. Provides health checks, auth middleware, Pub/Sub helpers, rate limiting, and tenant isolation.

**Analytics computations are centralized** in `analytics-service/` rather than distributed per asset type. Shared Bigtable scan patterns across segments, metrics, funnels, and heatmaps.

**Infrastructure-as-Code (Terraform)** mirrors the data pipeline: GKE for compute, Bigtable for storage, GCS for blobs, Pub/Sub for messaging, Dataflow for streaming.

---

*End of document.*
# Killer Prompt: Phase-1 MVP Concept & Specification Document (MBD Travel Multi-Destination Upgrade)

## Use Case
Generate an internal, engineering-grade Phase-1 MVP Concept & Specification Document for upgrading **mbdtravel.ae** from **single-destination (Dubai-centric)** to a **multi-destination commerce platform** that can scale to Qatar, Saudi Arabia, and Oman, including a **multi-step checkout** redesign. Output must be testable, implementation-oriented, and Phase-2 ready.

---

## Prompt (copy/paste)

You are a principal product architect + senior software analyst + solution designer with deep experience building travel commerce marketplaces.

Produce an expert-grade **“Phase-1 MVP Concept & Specification Document”** for **mbdtravel.ae**. Write as a serious internal product/engineering document, not marketing copy.

### Absolute rules
- **No hype, no vague statements.** Every requirement must be **testable** (include acceptance criteria / measurable conditions).
- Make explicit **assumptions** when needed, and list unknowns as **“Open Questions”**.
- Prioritize **speed-to-launch** for Phase-1, but keep a clear upgrade path for Phase-2 and future destinations.
- Use clear sections, bullet points, and tables where helpful.

---

## Updated Pre-Assessment Scope (must be treated as the canonical scope)

### 1) Current State (mbdtravel.ae)
Existing platform characteristics:
- **Focus:** Dubai-centered, comprehensive tourism services.
- **Existing product modules (Dubai):**
  - Tours (Dubai + Abu Dhabi)
  - Hotels (Dubai inventory)
  - Activities (categorized)
  - Car rental
  - Visa services
  - Packages (tour + hotel + visa combinations)
  - Transfers (available in the offering)
- **Infrastructure:** single-destination oriented structure
- **Payments:** active booking + payment system already exists
- **Languages:** English, Arabic, Turkish, Russian

### 2) New Destinations & Product Scope
#### Dubai (existing, must be migrated to the new multi-destination structure)
- Tours, Hotels, Activities (categorized), Car Rental, Visa, Transfers, Packages

#### Qatar
- Tours:
  - Doha City Tour
  - Inland Sea Full Day Desert Safari
  - Meryal Water Park
  - National Museum of Qatar & Souq Wakra Tour
  - Whale Sharks Explore
- Hotels: Doha hotel inventory (multiple categories)
- Packages: Tour + Hotel combinations
- (No activities / car rental / visa / transfer as standalone modules unless explicitly added later)

#### Saudi Arabia
- Hotels in these locations:
  - AlUla (Desert Rock region)
  - Mecca
  - Medina
  - Jeddah
  - Riyadh
- Visa services:
  - Tourist visa
  - Umrah visa
  - E-visa support
- Packages:
  - Hotel + Visa
  - Umrah packages
  - Special tour packages
- (Transfers are in the matrix; treat as a sellable component or bundled item depending on constraints)

#### Oman
- Products:
  - Ready-made tour packages
  - Combined multi-destination packages (multi-country)

### 3) Product Matrix (must be reflected in requirements)
| Destination | Tours | Hotels | Activities | Car Rental | Visa | Transfer | Packages |
|---|---:|---:|---:|---:|---:|---:|---:|
| Dubai (existing) | ✓ | ✓ | ✓ (categorized) | ✓ | ✓ | ✓ | ✓ |
| Qatar | ✓ | ✓ | - | - | - | - | ✓ |
| Saudi Arabia | - | ✓ | - | - | ✓ | ✓ | ✓ |
| Oman | - | - | - | - | - | - | ✓ |

---

## Technical Transformation Requirements (non-negotiable)

### A) Platform transition
- Convert from single-destination structure to **multi-destination architecture**
- Destination-based product categorization
- Independent inventory management per destination
- Extendable structure for Activities categorization (initially Dubai, scalable to others)
- Expandable design for Car Rental and Transfer modules

### B) Checkout redesign (must be specified with workflows and acceptance criteria)
Current: single-step checkout  
New: **multi-step checkout**
- Step 1: Product selection + date
- Step 2: Traveler details
- Step 3: Add-ons (car rental, transfer, visa, etc. where applicable)
- Step 4: Payment

### C) Data layer improvements
- Destination-based pricing
- Multi-currency support
- Inventory synchronization approach
- Visa process tracking system

---

## Phased Scaling Plan (must be represented in release plan)

- **Phase-1: Core foundation**
  - Multi-destination architecture live
  - Multi-step checkout live
  - Destination-based CMS + inventory management live
  - Dubai: migrate existing modules into the new structure
- **Phase-2: Qatar**
  - Qatar tours (5) + hotels + packages
  - Multi-destination search + booking tests
  - Dubai: expand activity categories (if needed)
- **Phase-3: Saudi Arabia**
  - Hotels across 5 cities + visa system integration
  - Umrah package system
- **Phase-4: Oman**
  - Ready packages + multi-country itinerary builder
- **Phase-5: Consolidation**
  - Optimization, automation, performance improvements

---

## Success Criteria (must be measurable and testable)
- Multi-destination platform operates without critical errors across defined flows
- Checkout conversion improves by **30%** (define baseline + measurement method)
- Average booking completion time decreases (define baseline + target)
- Uptime per destination at least **85%** (define measurement window + monitoring)
- Increase in customer satisfaction score (define metric and collection method)

---

## Output requirements (document structure)
Return a clean markdown document with (at minimum) the following sections:

1) Executive Summary (max 1 page)
2) Scope
   - Phase-1 In Scope
   - Phase-1 Out of Scope
   - Explicit constraints
3) Assumptions
4) Open Questions
5) Personas & User Journeys
   - B2C (by destination/product)
   - Admin
6) Information Architecture
   - Destinations
   - Product types
   - Category taxonomy (especially activities)
   - URL structure mapping
7) Functional Requirements (numbered)
   - For each: description + acceptance criteria + priority (P0/P1)
8) Data Model
   - Entities, relationships, key fields
   - Multi-currency model
   - Visa tracking objects
9) Admin & CMS Requirements
   - Screens list (field-by-field)
   - Roles/permissions
   - Inventory and pricing management per destination
10) Search, Filtering, and Merchandising
    - Destination-level + product-level browsing
11) Checkout & Payment Workflows
    - Multi-step checkout details
    - Edge cases (partial completion, cart expiration, currency conversion, failed payment, retries)
12) Refunds, Cancellations, and Change Policies
    - Must reflect destination/product-specific policies
13) Notifications & Messaging
    - Email/WhatsApp triggers
    - Template list + required variables
14) Non-Functional Requirements
    - Performance targets, reliability, security, privacy, logging, audit trails
15) Analytics & Event Tracking
    - Event taxonomy (names + payload examples)
    - Funnel definitions per destination/product
16) SEO Requirements
    - Canonicals, hreflang, schema types, indexing rules, multilingual constraints
17) Release Plan & Milestones (Phase-1 focus)
    - Deliverables, dependencies, risks, mitigation
18) Phase-2 Upgrade Path
    - What must be designed now to avoid rework
    - Marketplace readiness notes (vendor model, settlement model placeholders)
19) Definition of Done (Phase-1)

### Constraints
- Prefer simple architecture and proven components.
- Avoid unnecessary microservices in Phase-1.
- Document must be implementation-ready (no generic statements).

Return only the specification document in markdown.

---

## Notes (optional)
If any part of the scope is contradictory, do not guess. Flag it explicitly under **Open Questions** and propose 2-3 resolution options with tradeoffs.

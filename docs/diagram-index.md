# Diagram Index & Specifications

Complete listing of all diagrams to be created for the RP Disciplemaking Pathway project.

---

## 🔴 Priority 1: Essential Architecture Diagrams

### 1. System Architecture Overview
- **Location:** `diagrams/01-architecture/system-overview.mmd`
- **Type:** System architecture diagram (Mermaid)
- **Source:** Part 1, Design Specifications (Page 2)
- **Shows:**
  - Pathway Map (UI Layer)
  - Waypoint Details
  - Signup Flow
  - Progress Tracking
  - Admin Dashboards
- **Deliverable:** High-level product architecture
- **Status:** 📋 Not Started

### 2. Three-System Integration Architecture
- **Location:** `diagrams/01-architecture/three-system-integration.mmd`
- **Type:** Data flow diagram (Mermaid)
- **Source:** Part 4, Section 2 & 3 (Pages 14-15)
- **Shows:**
  - Pathway UI (WordPress + Divi)
  - Integration Service (middleware)
  - ChMeetings API (system of record)
  - Disciple.Tools (discipleship backend)
  - Bidirectional data flows
- **Deliverable:** Integration architecture for hybrid backend
- **Status:** 📋 Not Started

### 3. User Journey: Guest Explores & Signs Up
- **Location:** `diagrams/03-workflows/guest-signup-journey.mmd`
- **Type:** User journey flowchart (Mermaid)
- **Source:** Part 1, Section 6.A (Page 4)
- **Shows:**
  1. Open page from website
  2. Tap waypoint
  3. Read explanation
  4. Tap "Sign up"
  5. Submit form
  6. See confirmation + next step
- **Deliverable:** Guest conversion flow
- **Status:** 📋 Not Started

### 4. User Journey: Member Tracks Progress
- **Location:** `diagrams/03-workflows/member-progress-journey.mmd`
- **Type:** User journey flowchart (Mermaid)
- **Source:** Part 1, Section 6.B (Page 4)
- **Shows:**
  1. Login
  2. Map shows progress markers
  3. Tap waypoint
  4. Mark "Started"
  5. Later mark "Completed"
  6. Next waypoint highlighted
- **Deliverable:** Member engagement flow
- **Status:** 📋 Not Started

### 5. User Journey: Companion Offering
- **Location:** `diagrams/03-workflows/companion-offer-journey.mmd`
- **Type:** User journey flowchart (Mermaid)
- **Source:** Part 1, Section 6.C (Page 4)
- **Shows:**
  1. Login
  2. Tap waypoint
  3. Toggle "I can walk with someone"
  4. Add availability
  5. Admin notification & matching
- **Deliverable:** Mentorship workflow
- **Status:** 📋 Not Started

---

## 🟡 Priority 2: Data Models & Technical Diagrams

### 6. WordPress Data Model
- **Location:** `diagrams/02-data-models/wordpress-data-model.mmd`
- **Type:** Entity-relationship diagram (Mermaid ER)
- **Source:** Part 2, Section 3 (Page 7)
- **Shows:**
  - **CPTs:** rp_waypoint, rp_pathway, rp_resource
  - **Taxonomies:** rp_stage, rp_language, rp_category
  - **Custom Tables:** wp_rp_signups, wp_rp_progress, wp_rp_companion_offers, wp_rp_matches
  - Relationships between entities
- **Deliverable:** Complete WordPress data schema
- **Status:** 📋 Not Started

### 7. Identity Resolution & ID Mapping
- **Location:** `diagrams/02-data-models/identity-mapping.mmd`
- **Type:** Data mapping diagram (Mermaid)
- **Source:** Part 4, Section 4.2 (Page 17)
- **Shows:**
  - ChMeetings Person ID (canonical)
  - Disciple.Tools Contact ID
  - Mapping table structure
  - Deduplication logic (email → phone → name)
- **Deliverable:** Identity resolution strategy
- **Status:** 📋 Not Started

### 8. Guest Signup Integration Workflow
- **Location:** `diagrams/03-workflows/guest-signup-integration.mmd`
- **Type:** Sequence diagram (Mermaid)
- **Source:** Part 4, Section 5.1 (Pages 17-18)
- **Shows:**
  1. Form submission → Integration Service
  2. Upsert to ChMeetings People API
  3. Create/update Disciple.Tools contact
  4. Create intake item in DT
  5. Notify admins
- **Deliverable:** API integration sequence
- **Status:** 📋 Not Started

### 9. Cohort Registration Workflow
- **Location:** `diagrams/03-workflows/cohort-registration.mmd`
- **Type:** Sequence diagram (Mermaid)
- **Source:** Part 4, Section 5.2 (Page 18)
- **Shows:**
  1. Cohort signup → ChMeetings Event
  2. DT cohort group membership
  3. Assign group coach/mentor
  4. Metadata sync
- **Deliverable:** Cohort signup integration
- **Status:** 📋 Not Started

### 10. Companion Matching Workflow
- **Location:** `diagrams/03-workflows/companion-matching.mmd`
- **Type:** Sequence diagram (Mermaid)
- **Source:** Part 4, Section 5.3 (Pages 18-19)
- **Shows:**
  1. Member requests companion
  2. Log in Disciple.Tools (tag: needs_companion)
  3. Dispatcher assigns mentor
  4. Mentor accepts
  5. Optional: reflect in ChMeetings
- **Deliverable:** Mentorship matching flow
- **Status:** 📋 Not Started

### 11. Sync Strategy Process
- **Location:** `diagrams/02-data-models/sync-strategy.mmd`
- **Type:** Process flowchart (Mermaid)
- **Source:** Part 3, Section 3.6 (Pages 12-13)
- **Shows:**
  - Step 1: Baseline sync (one-time)
  - Step 2: Webhook updates (incremental)
  - Step 3: Nightly reconciliation
  - Rate limit handling
- **Deliverable:** Data synchronization strategy
- **Status:** 📋 Not Started

---

## 🟢 Priority 3: UI/UX Wireframes

### 12. Map Interaction States
- **Location:** `diagrams/04-ui-ux/map-states.excalidraw`
- **Type:** UI state diagram (Excalidraw)
- **Source:** Part 1, Section 7 (Pages 4-5)
- **Shows:**
  - Default state
  - Hover state (desktop)
  - Selected state
  - Completed state
  - Recommended next state
- **Deliverable:** Visual design spec for map hotspots
- **Status:** 📋 Not Started

### 13. Responsive Layouts
- **Location:** `diagrams/04-ui-ux/responsive-layouts.excalidraw`
- **Type:** Wireframe mockups (Excalidraw)
- **Source:** Part 2, Section 5 (Pages 7-8)
- **Shows:**
  - **Portrait (mobile):** Map + bottom sheet detail panel
  - **Landscape (desktop):** Map + side panel detail
- **Deliverable:** Responsive design spec
- **Status:** 📋 Not Started

### 14. Waypoint Detail Panel
- **Location:** `diagrams/04-ui-ux/waypoint-panel.excalidraw`
- **Type:** Component wireframe (Excalidraw)
- **Source:** Part 1, Section 7 (Page 5)
- **Shows:**
  - Title + short description
  - "What this is" / "What this is not"
  - Expected commitment
  - Prerequisites
  - Primary CTA (Sign up)
  - Secondary actions (Mark started/completed, Request companion)
- **Deliverable:** Detail panel component spec
- **Status:** 📋 Not Started

---

## 📊 Priority 4: Process & Phase Diagrams

### 15. Implementation Timeline
- **Location:** `diagrams/05-phases/implementation-timeline.mmd`
- **Type:** Gantt chart (Mermaid)
- **Source:** Part 1 (Page 6), Part 2 (Page 9), Part 4 (Pages 22-23)
- **Shows:**
  - **MVP (Weeks 1-2):** Map + Waypoint detail + Signup + Export
  - **Phase 2 (Weeks 3-4):** Login + Progress tracking
  - **Phase 3 (Weeks 5+):** Cohorts + Companion matching
  - **Phase 4 (Ongoing):** Measurement + Scaling + Multi-language
- **Deliverable:** Project timeline with milestones
- **Status:** 📋 Not Started

### 16. REST API Endpoints Map
- **Location:** `diagrams/01-architecture/rest-api-endpoints.mmd`
- **Type:** API diagram (Mermaid)
- **Source:** Part 2, Section 6 (Page 8)
- **Shows:**
  - **Public:** GET waypoints, GET waypoint/{id}, POST signups
  - **Authenticated:** GET/POST me/progress, POST me/companion-offers
  - **Admin:** GET admin/signups, POST admin/matches
- **Deliverable:** API surface documentation
- **Status:** 📋 Not Started

---

## Diagram Format Guide

### Mermaid Diagrams (.mmd)
```mermaid
graph TD
    A[Start] --> B[Process]
    B --> C[End]
```

**Viewing:**
- VS Code: Install "Mermaid Preview" extension
- Web: https://mermaid.live
- CLI: `mmdc -i diagram.mmd -o diagram.svg`

### Excalidraw Diagrams (.excalidraw)
**Viewing:**
- Web: https://excalidraw.com (drag & drop file)
- VS Code: Install "Excalidraw" extension

---

## Export Checklist

For each completed diagram:
- [ ] Source file saved in appropriate folder
- [ ] SVG exported to `exports/` subfolder
- [ ] PNG exported (if needed for documentation)
- [ ] Referenced in main documentation
- [ ] Status updated in this index

---

## Status Legend

- 📋 **Not Started** - Planned but not yet created
- 🚧 **In Progress** - Currently being worked on
- ✅ **Complete** - Finished and exported
- 🔄 **Needs Revision** - Requires updates based on feedback

# Report Management System — Documentation Architecture & Timeline

**Purpose:** Documentation-first delivery plan for the Report Management System (RMS).  
**Source narrative:** [plan.md](plan.md)  
**Scope:** Specs and documentation only (no application implementation in this phase)  
**Duration:** 3–4 weeks  
**Outcome:** Signed-off documentation pack ready for a later implementation phase

---

## 1. System context (from plan.md)

RMS supports two parallel but connected reporting pipelines across **Kebele → Woreda → Zone**:

| Pipeline | Who | Path | Output |
|----------|-----|------|--------|
| **Sector (single) report** | Sector Officer → Head Office | Same chain at each administrative level | Sector-specific report (e.g. Agriculture) |
| **Aggregated report** | Administrator at each level | Kebele Admin → Woreda Admin → Zone Admin | Consolidated multi-sector / multi-unit report |

**Sectors (examples):** Agriculture, Health, Education, Water, Finance, Women's Affairs, Trade, Social Affairs, and others.

```mermaid
flowchart TB
  subgraph sector [Sector_Pipeline]
    Officer --> HeadOffice
    HeadOffice --> NextLevelSector
  end
  subgraph admin [Aggregation_Pipeline]
    SectorApproved --> KebeleAdmin
    KebeleAdmin --> WoredaAdmin
    WoredaAdmin --> ZoneAdmin
    ZoneAdmin --> FinalZoneReport
  end
  sector --> SectorApproved
```

```mermaid
flowchart TB
  subgraph kebele [Kebele]
    KSector["Sector: Officer to Head"]
    KAdmin["Administrator aggregates"]
  end
  subgraph woreda [Woreda]
    WSector["Sector: Officer to Head"]
    WAdmin["Administrator aggregates"]
  end
  subgraph zone [Zone]
    ZSector["Sector: Officer to Head"]
    ZAdmin["Administrator final Zone report"]
  end
  KSector --> WSector --> ZSector
  KAdmin --> WAdmin --> ZAdmin
  KSector -.->|approved sector reports| KAdmin
```

---

## 2. Documentation architecture

### 2.1 Folder tree

```text
docs/
├── README.md                          # Doc index, status board, changelog links
├── 01-overview/
│   ├── product-overview.md            # Purpose, scope, out-of-scope
│   └── glossary.md                    # Kebele, Woreda, Zone, Officer, Head, Admin, Sector, Aggregate
├── 02-architecture/
│   ├── system-architecture.md         # Two pipelines, level hierarchy
│   ├── pipeline-diagrams.md           # Mermaid / sequence diagrams
│   └── algorithms-and-data-structures.md  # DSA for sector + aggregation (DOC-16)
├── 03-workflows/
│   ├── sector-report-workflow.md      # Officer → Head → escalate levels
│   ├── aggregated-report-workflow.md  # Kebele → Woreda → Zone aggregation
│   └── workflow-comparison.md         # Side-by-side differences
├── 04-roles-permissions/
│   └── rbac-matrix.md                 # Draft / approve / aggregate / submit by role & level
├── 05-data-model/
│   └── entities.md                    # Report, Sector, AdminUnit, User, Role, Status, Aggregation
├── 06-statuses-rules/
│   └── report-lifecycle.md            # Draft → submitted → approved/rejected → aggregated → forwarded
├── 07-ui-screens/
│   └── screen-inventory.md            # Screens mapped to roles
├── 08-api-contracts/
│   └── api-outline.md                 # Spec-level endpoints (not code)
├── 09-nonfunctional/
│   └── nfr.md                         # Audit, notifications, access control, export
└── 10-acceptance/
    ├── acceptance-criteria.md
    └── e2e-scenarios.md
```

### 2.2 Document catalog

| ID | Path | Purpose | Audience | Status |
|----|------|---------|----------|--------|
| DOC-01 | `docs/01-overview/product-overview.md` | Product purpose, in/out of scope, success criteria | PM, BA, stakeholders | Planned |
| DOC-02 | `docs/01-overview/glossary.md` | Shared vocabulary for levels, roles, report types | All | Planned |
| DOC-03 | `docs/02-architecture/system-architecture.md` | Overall architecture; parallel pipelines | Architect, Dev, BA | Planned |
| DOC-04 | `docs/02-architecture/pipeline-diagrams.md` | Visual flows for sector and aggregation | Architect, Dev, QA | Planned |
| DOC-16 | `docs/02-architecture/algorithms-and-data-structures.md` | DSA and algorithms for sector + aggregation pipelines; parallel join rules | Architect, Dev | Planned |
| DOC-05 | `docs/03-workflows/sector-report-workflow.md` | End-to-end sector reporting rules | BA, Dev, QA | Planned |
| DOC-06 | `docs/03-workflows/aggregated-report-workflow.md` | Aggregation at Kebele / Woreda / Zone | BA, Dev, QA | Planned |
| DOC-07 | `docs/03-workflows/workflow-comparison.md` | Sector vs aggregated differences | PM, BA, stakeholders | Planned |
| DOC-08 | `docs/04-roles-permissions/rbac-matrix.md` | Who can do what at which level | BA, Dev, Security | Planned |
| DOC-09 | `docs/05-data-model/entities.md` | Core entities and relationships | Architect, Dev | Planned |
| DOC-10 | `docs/06-statuses-rules/report-lifecycle.md` | Statuses, transitions, business rules | BA, Dev, QA | Planned |
| DOC-11 | `docs/07-ui-screens/screen-inventory.md` | UI inventory by role | UX, Dev, QA | Planned |
| DOC-12 | `docs/08-api-contracts/api-outline.md` | High-level API contracts | Dev, QA | Planned |
| DOC-13 | `docs/09-nonfunctional/nfr.md` | Audit, notifications, ACL, export | Architect, Dev | Planned |
| DOC-14 | `docs/10-acceptance/acceptance-criteria.md` | Testable acceptance criteria | QA, PM | Planned |
| DOC-15 | `docs/10-acceptance/e2e-scenarios.md` | End-to-end test scenarios | QA, BA | Planned |
| DOC-00 | `docs/README.md` | Master index, status board, changelog | All | Planned |

**Status values:** `Planned` → `In progress` → `In review` → `Done`

### 2.3 Ownership model

| Role | Responsibility |
|------|----------------|
| **BA / Product** | DOC-01, DOC-02, DOC-05–07, DOC-14–15; final business sign-off |
| **Architect** | DOC-03, DOC-04, DOC-16, DOC-09, DOC-13; technical consistency |
| **Dev lead** | DOC-08, DOC-10–12; feasibility review |
| **QA** | DOC-14–15; scenario completeness and testability |
| **Stakeholder (admin / sector lead)** | Review Week 2 workflows and Week 4 freeze |

---

## 3. Core content outlines

What each major document **must** cover (derived from plan.md).

### 3.1 DOC-01 — Product overview

- Problem: sector silos vs need for consolidated administrative views
- Solution: dual pipelines (sector detail + administrative aggregation)
- Administrative levels: Kebele, Woreda, Zone
- In scope: sector reports, aggregation, approvals, escalation
- Out of scope (this doc phase): implementation, hosting, vendor selection

### 3.2 DOC-02 — Glossary

- **Kebele / Woreda / Zone** — administrative hierarchy
- **Sector** — domain (Agriculture, Health, Education, Water, Finance, etc.)
- **Officer** — prepares sector report
- **Head Office** — reviews/approves sector report at a level
- **Administrator** — aggregates and forwards consolidated reports
- **Sector report** — single-sector artifact
- **Aggregated report** — multi-sector (Kebele) or multi-unit (Woreda/Zone) consolidated artifact

### 3.3 DOC-03 / DOC-04 — Architecture & diagrams

Must document:

1. **Sector Reporting Pipeline:** Officer → Head Office at each level, Kebele → Woreda → Zone  
2. **Administrative Aggregation Pipeline:** approved sector reports → Kebele Admin merge → Woreda Admin merge → Zone Admin final report  
3. Connection point: aggregation consumes **approved** sector reports  
4. Reference **§3.5A / DOC-16** for algorithms: tree aggregation, state machine, completeness checks, parallel join/barrier rules  

Required diagrams (at minimum):

```mermaid
sequenceDiagram
  participant Officer
  participant Head
  participant KebeleAdmin
  participant WoredaAdmin
  participant ZoneAdmin
  Officer->>Head: Submit sector report
  Head->>Head: Approve or reject
  Head->>KebeleAdmin: Approved sector report available
  Note over Officer,Head: Repeat per sector
  KebeleAdmin->>KebeleAdmin: Merge all approved sectors
  KebeleAdmin->>WoredaAdmin: Submit Kebele aggregate
  WoredaAdmin->>WoredaAdmin: Merge Kebele aggregates
  WoredaAdmin->>ZoneAdmin: Submit Woreda aggregate
  ZoneAdmin->>ZoneAdmin: Produce Final Zone Report
```

### 3.4 DOC-05 — Sector report workflow

- Same workflow for all sectors (Agriculture, Health, Education, Water, Finance, Women's Affairs, Trade, etc.)
- Steps: prepare → submit → Head review → approve/reject → escalate to next level’s sector chain
- Levels: Kebele → Woreda → Zone
- Rejection / resubmission rules (to be finalized in Week 2 review)

### 3.5 DOC-06 — Aggregated report workflow

| Level | Inputs | Actor | Output | Next |
|-------|--------|-------|--------|------|
| Kebele | Approved reports from all sectors | Kebele Administrator | Kebele Aggregate Report | Woreda Administrator |
| Woreda | Aggregate reports from all Kebeles | Woreda Administrator | Aggregated Woreda Report | Zone Administrator |
| Zone | Aggregate reports from all Woredas | Zone Administrator | Final Zone Report | Decision / archive |

**Complete aggregation chain:**

```text
Sectors (Agriculture, Education, Health, Finance, Water, …)
        → Kebele Administrator → Aggregated Kebele Report
        → Woreda Administrator → Aggregated Woreda Report
        → Zone Administrator   → Final Zone Report
```

### 3.5A — Algorithms and data structures (sector + aggregation)

Technical patterns that implement the two pipelines. Full write-up belongs in **DOC-16** (`docs/02-architecture/algorithms-and-data-structures.md`).

#### Shared (both pipelines)

| DSA / concept | Why |
|---------------|-----|
| **Tree (hierarchy)** | Zone → Woreda → Kebele; traverse up to submit, down to list children |
| **Graph / adjacency list** | Parent–child admin units; “all Kebeles under this Woreda” |
| **Hash map / dictionary** | Fast lookup: report by id, user→role, unit→children, sector→report |
| **State machine** | `draft → submitted → approved/rejected → aggregated → forwarded` |
| **Queue / priority queue** | Head/Admin review lists (FIFO or by deadline) |
| **Stack / audit log (append-only list)** | Status history; who approved what |
| **Set** | “Which sectors already approved?”; uniqueness checks |

#### Sector Reporting Pipeline

Focus: linear approval chain + status checks (Officer → Head → escalate Kebele → Woreda → Zone).

| Algorithm / pattern | Use |
|---------------------|-----|
| **Linear / sequential workflow** | Officer submit → Head approve/reject → escalate |
| **BFS/DFS on the admin tree** | Find next higher unit when escalating |
| **Filtering + sorting** | Head queue: filter by status=`submitted`, sort by date |
| **Validation rules** | Required fields, period lock, role allowed at this unit |
| **Idempotent transitions** | Prevent double-approve; only valid edges in the state machine |

Data shape: each sector report has `unitId`, `sectorId`, `status`, `period`. Escalation creates or links a report at the parent unit.

#### Administrative Aggregation Pipeline

Focus: collect children → merge → forward (bottom-up).

| Algorithm / pattern | Use |
|---------------------|-----|
| **Tree aggregation (bottom-up / post-order)** | Kebele merges sectors → Woreda merges Kebeles → Zone merges Woredas |
| **Reduce / fold / map-reduce style merge** | Combine many child reports into one parent aggregate |
| **Completeness check with Set / counting** | All required sectors present and `approved` before Kebele can aggregate |
| **Join / group-by** | Group reports by `period` + `parentUnit` + type |
| **Composite / nested document** | Aggregate holds references (or copies) of child report ids |
| **Transactional all-or-nothing** | Create aggregate + link children + update statuses together |

**Kebele completeness + merge (pseudocode):**

```text
inputs = approved sector reports for this Kebele + period
if set(sectors_present) ⊇ required_sectors:
    aggregate = merge(inputs)
    submit(aggregate → Woreda Admin)
else:
    block submit; show waiting sectors
```

Woreda / Zone use the same pattern; children are aggregates, not sector reports.

#### What matters most by pipeline

```text
Sector:     State machine + Queue + Map lookups (+ climb parent tree)
Aggregate:  Tree bottom-up merge + Set completeness + Reduce/group-by
```

#### Practical implementation mapping

1. **Admin units** → tree (adjacency list in DB: `parent_id`)
2. **Reports** → records + indexes on `(unit, sector, period, status)`
3. **Workflow** → explicit state machine
4. **Aggregation** → bottom-up tree reduce with a completeness set
5. **Review inbox** → queue (or sorted list by `submitted_at`)

#### Parallel execution (join / barrier)

The two pipelines run **in parallel** across sectors and sibling units, but aggregation **waits** on approved inputs:

| What | Parallel? |
|------|-----------|
| Different sectors (Agriculture vs Health vs …) | Yes |
| Different Kebeles / Woredas | Yes |
| Sector pipeline and aggregation pipeline overall | Yes, side by side |
| Aggregate a Kebele before its sector reports are approved | No |
| Woreda/Zone aggregate before child aggregates exist | No |

```mermaid
flowchart LR
  subgraph parallelSectors [Parallel_sector_work]
    Ag[Agriculture]
    He[Health]
    Ed[Education]
  end
  subgraph join [Join_point]
    KA[Kebele_Admin_merge]
  end
  subgraph up [Upward_aggregation]
    WA[Woreda_Admin]
    ZA[Zone_Admin]
  end
  Ag --> KA
  He --> KA
  Ed --> KA
  KA --> WA --> ZA
```

#### Usually not needed (unless analytics later)

- Heavy graph shortest-path algorithms
- Sorting beyond list UIs
- ML / search indexing (unless full-text report search)

### 3.6 DOC-07 — Workflow comparison

| Dimension | Sector (single) report | Aggregated report |
|-----------|------------------------|-------------------|
| Prepared by | One sector | Combines all sectors / child units |
| Path | Officer → Head Office at each level | Administrators |
| Example | Agriculture report | Monthly consolidated report (multi-sector) |
| Reviewed by | Sector experts | Administrative management |
| Final output | Sector-specific report | Consolidated administrative report |

### 3.7 DOC-08 — RBAC matrix (outline)

Document permissions for at least:

| Action | Sector Officer | Sector Head | Kebele Admin | Woreda Admin | Zone Admin |
|--------|----------------|-------------|--------------|--------------|------------|
| Draft sector report | Yes | — | — | — | — |
| Approve/reject sector report | — | Yes | — | — | — |
| View approved sector reports | Level-scoped | Level-scoped | Yes (own level) | Yes (own level) | Yes |
| Create/edit aggregate | — | — | Yes (Kebele) | Yes (Woreda) | Yes (Zone) |
| Submit aggregate upward | — | — | Yes | Yes | — (final) |
| View final Zone report | Policy TBD | Policy TBD | Policy TBD | Policy TBD | Yes |

*(Cells refined in Week 2; “Policy TBD” closed by stakeholder review.)*

### 3.8 DOC-09 — Data model (entities)

Minimum entities to specify:

- **AdministrativeUnit** — type (Kebele/Woreda/Zone), parent link  
- **Sector** — name/code  
- **User** / **Role** — Officer, Head, Administrator (+ level scope)  
- **Report** — type (sector | aggregate), period, unit, sector (nullable for aggregate), status, payload/sections  
- **ReportStatusHistory** — audit of transitions  
- **AggregationLink** — parent aggregate ↔ child reports  

### 3.9 DOC-10 — Status / lifecycle

Canonical lifecycle to document:

```text
draft → submitted → approved | rejected
approved → (included in) aggregated → forwarded
rejected → draft (resubmit)
```

Rules to capture: who may transition; whether aggregation requires **all** sectors; partial-aggregate policy; period locking.

### 3.10 DOC-11 — UI screen inventory (outline)

- Login / role home  
- Sector report list / create / edit / submit  
- Head review queue / approve / reject  
- Admin: pending sector approvals for aggregation  
- Admin: build aggregate / preview / submit  
- Report history / status trail  
- Zone final report view  

Map each screen to role(s) and DOC-05/06 steps.

### 3.11 DOC-12 — API outline (spec-level)

Illustrative resource groups (not implementation):

- `POST/GET/PATCH /reports` — sector reports  
- `POST /reports/{id}/submit|approve|reject`  
- `GET /units/{id}/approved-sector-reports`  
- `POST/GET /aggregates` — create/list aggregates  
- `POST /aggregates/{id}/submit`  
- `GET /aggregates/zone/{id}/final`  

Include auth scope notes (unit + role).

### 3.12 DOC-13 — Non-functional

- Audit trail for approvals and aggregation  
- Notifications on submit / approve / reject / aggregate ready  
- Access control by administrative unit  
- Export (PDF/Excel) if required by stakeholders  
- Retention / period lock (as agreed in Week 3)

### 3.13 DOC-14 / DOC-15 — Acceptance & E2E

Must include scenarios for:

1. Full sector path for one sector across Kebele → Woreda → Zone  
2. Kebele aggregation only after all required sectors approved  
3. Woreda aggregation from multiple Kebeles  
4. Zone final report from multiple Woredas  
5. Rejection and resubmission on sector path  
6. Permission denial (Officer cannot aggregate; Admin cannot approve as Head)

---

## 4. Timeline (3–4 weeks) — documentation only

### Overview

| Week | Focus | Primary deliverables | Exit criteria |
|------|--------|----------------------|---------------|
| **Week 1** | Foundations | DOC-00, DOC-01, DOC-02, DOC-03, DOC-04, DOC-16 | Architecture + glossary + algorithms reviewed by Architect + BA |
| **Week 2** | Workflows & roles | DOC-05, DOC-06, DOC-07, DOC-08 | Stakeholder sign-off on workflows & RBAC draft |
| **Week 3** | Data & product specs | DOC-09, DOC-10, DOC-11, DOC-12, DOC-13 | Dev lead feasibility OK; no open blockers on entities/API |
| **Week 4** | Validation & freeze | DOC-14, DOC-15, index/changelog, full pack review | Formal sign-off; all DOC statuses = Done |

### Week 1 — Foundations (Days 1–5)

| Day | Activity | Output |
|-----|----------|--------|
| 1 | Kickoff; confirm scope from plan.md; create `docs/` tree | Folder structure; DOC-00 stub |
| 2 | Draft product overview + glossary | DOC-01, DOC-02 drafts |
| 3 | Draft system architecture narrative + algorithms outline | DOC-03 draft; DOC-16 draft start |
| 4 | Draw pipeline & sequence diagrams; complete DSA section | DOC-04 draft; DOC-16 draft |
| 5 | Peer review; revise; mark Week 1 docs In review → Done | Week 1 exit checklist |

**Week 1 checkpoint:** BA + Architect approve DOC-01–04 and DOC-16.

### Week 2 — Workflows & roles (Days 6–10)

| Day | Activity | Output |
|-----|----------|--------|
| 6 | Sector workflow (all sectors, all levels) | DOC-05 draft |
| 7 | Aggregation workflow (Kebele / Woreda / Zone) | DOC-06 draft |
| 8 | Comparison table + edge cases | DOC-07 draft |
| 9 | RBAC matrix by role and level | DOC-08 draft |
| 10 | Stakeholder walkthrough; revise | Week 2 sign-off notes |

**Week 2 checkpoint:** Stakeholder + BA approve DOC-05–08.

### Week 3 — Data & product specs (Days 11–15)

| Day | Activity | Output |
|-----|----------|--------|
| 11 | Entities & relationships | DOC-09 draft |
| 12 | Status lifecycle & business rules | DOC-10 draft |
| 13 | UI screen inventory mapped to roles | DOC-11 draft |
| 14 | API contract outline + NFR | DOC-12, DOC-13 drafts |
| 15 | Dev lead review; resolve gaps | Week 3 exit checklist |

**Week 3 checkpoint:** Architect + Dev lead approve DOC-09–13.

### Week 4 — Validation & freeze (Days 16–20)

| Day | Activity | Output |
|-----|----------|--------|
| 16 | Acceptance criteria from workflows | DOC-14 draft |
| 17 | E2E scenarios (sector + aggregation) | DOC-15 draft |
| 18 | Cross-doc consistency pass (glossary, statuses, RBAC) | Updated DOC-00 status board |
| 19 | Formal review meeting; collect sign-offs | Sign-off record in DOC-00 |
| 20 | Freeze pack; changelog; handoff note for implementation phase | All docs **Done** |

**Week 4 checkpoint:** PM + BA + Architect + QA sign off; documentation pack frozen.

### Buffer (optional days 21–22)

Use only if Week 2/3 reviews raise material gaps (missing sector rules, partial aggregation policy, Zone visibility). Do not start coding in this buffer.

---

## 5. Quality process (every document)

```text
Draft → Peer review → Revise → Mark "In review" → Approver sign-off → Mark "Done" in DOC-00
```

| Checkpoint | When | Who | Pass rule |
|------------|------|-----|-----------|
| Weekly review | End of each week | Owners + peer | All week deliverables In review or Done |
| Consistency check | Start of Week 4 | BA + Architect | Glossary terms match workflows; RBAC matches lifecycle |
| Freeze gate | Day 19–20 | PM + BA + Architect + QA | No Critical open issues; DOC-00 shows Done |

**Issue severity for open questions:**

- **Critical** — blocks sign-off (e.g. unclear who approves aggregation)  
- **Major** — must resolve before implementation (e.g. partial sector aggregation)  
- **Minor** — can defer to implementation backlog  

Freeze allowed only with **zero Critical** issues.

---

## 6. Requirement → document traceability

Every item from plan.md maps to a document and a week.

| Req ID | Requirement / workflow step (from plan.md) | Document ID | Week due |
|--------|--------------------------------------------|-------------|----------|
| R-01 | Dual pipelines: sector + administrative aggregation | DOC-03, DOC-04 | Week 1 |
| R-02 | Administrative levels Kebele → Woreda → Zone | DOC-01, DOC-02, DOC-03 | Week 1 |
| R-03 | Sector list & “same workflow for all sectors” | DOC-02, DOC-05 | Week 1–2 |
| R-04 | Sector path: Officer → Head Office at each level | DOC-05, DOC-08 | Week 2 |
| R-05 | Aggregated report definition (multi-sector consolidate) | DOC-06, DOC-07 | Week 2 |
| R-06 | Kebele aggregation from approved sector reports | DOC-06, DOC-10 | Week 2–3 |
| R-07 | Submit Kebele aggregate to Woreda Administrator | DOC-06, DOC-08 | Week 2 |
| R-08 | Woreda aggregation from multiple Kebele reports | DOC-06, DOC-09 | Week 2–3 |
| R-09 | Forward Woreda aggregate to Zone Administrator | DOC-06 | Week 2 |
| R-10 | Zone aggregation → Final Zone Report | DOC-06, DOC-11 | Week 2–3 |
| R-11 | Complete aggregated chain (sectors → Kebele → Woreda → Zone) | DOC-04, DOC-06, DOC-15 | Week 2 / 4 |
| R-12 | Difference: preparer, path, reviewers, final output | DOC-07 | Week 2 |
| R-13 | Parallel pipelines at each level (architecture diagram) | DOC-03, DOC-04 | Week 1 |
| R-14 | Decision-making needs both detail and consolidated views | DOC-01, DOC-14 | Week 1 / 4 |
| R-15 | Roles & permissions for draft/approve/aggregate/submit | DOC-08 | Week 2 |
| R-16 | Data entities supporting reports & aggregation | DOC-09 | Week 3 |
| R-17 | Status lifecycle (draft → … → forwarded) | DOC-10 | Week 3 |
| R-18 | UI coverage for both pipelines | DOC-11 | Week 3 |
| R-19 | API outline for reports, approvals, aggregates | DOC-12 | Week 3 |
| R-20 | Audit, notifications, access control | DOC-13 | Week 3 |
| R-21 | Acceptance criteria & E2E for both pipelines | DOC-14, DOC-15 | Week 4 |
| R-22 | DSA/algorithms for sector + aggregation; parallel join rules | DOC-16 | Week 1 |

**Coverage rule:** Before Week 4 freeze, every R-xx row must have its Document ID status = **Done**.

---

## 7. Sign-off record (template)

Complete at end of Week 4; store in `docs/README.md`.

| Role | Name | Date | Signature / OK |
|------|------|------|----------------|
| Product / PM | | | |
| Business Analyst | | | |
| Architect | | | |
| Dev lead | | | |
| QA lead | | | |
| Stakeholder (Admin) | | | |
| Stakeholder (Sector) | | | |

**Handoff statement:** Documentation pack is frozen and sufficient to start implementation planning. Implementation is **out of scope** for this 3–4 week documentation phase.

---

## 8. Relationship to plan.md

| File | Role |
|------|------|
| [plan.md](plan.md) | Source narrative of business workflows and architecture story |
| **plan2.md** (this file) | Documentation architecture, outlines, timeline, traceability, and sign-off process |

Do not diverge from plan.md business rules without updating both the narrative and the affected DOC-xx files.

---

## 9. Success criteria for this documentation phase

1. `docs/` tree exists with all DOC-00–16 files represented.  
2. Weeks 1–4 exit criteria met (or documented deferrals are Minor only).  
3. Traceability table R-01–R-22 fully mapped and Done.  
4. Sign-off record completed.  
5. No application code required to declare this phase complete.

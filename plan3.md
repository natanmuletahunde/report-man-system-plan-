# Report Management System — 3-Week Documentation Timeline

**Purpose:** Compressed documentation delivery schedule for the Report Management System (RMS).  
**Source narrative:** [plan.md](plan.md)  
**Documentation architecture & outlines:** [plan2.md](plan2.md)  
**Scope:** Specs and documentation only (no application implementation in this phase)  
**Duration:** **3 weeks** (15 working days)  
**Outcome:** Signed-off documentation pack ready for a later implementation phase

This file replaces the 3–4 week schedule in plan2.md with a fixed **3-week** plan. Doc IDs (DOC-00–16), folder tree, algorithms (§3.5A), and content outlines remain as defined in plan2.md.

---

## 1. How the 4-week plan maps to 3 weeks

| Old (plan2) | New (plan3) | Change |
|-------------|-------------|--------|
| Week 1 — Foundations | **Week 1** — Foundations | Unchanged |
| Week 2 — Workflows & roles | **Week 2** — Workflows & roles | Unchanged |
| Week 3 — Data & product specs | **Week 3** (first half) | Merged with freeze |
| Week 4 — Validation & freeze | **Week 3** (second half) | Compressed into Days 13–15 |
| Buffer days 21–22 | Removed | No buffer; Minor issues only may defer to implementation |

```mermaid
flowchart LR
  W1[Week1_Foundations]
  W2[Week2_Workflows_RBAC]
  W3[Week3_Specs_and_Freeze]
  W1 --> W2 --> W3
```

---

## 2. Timeline overview (3 weeks)

| Week | Days | Focus | Primary deliverables | Exit criteria |
|------|------|--------|----------------------|---------------|
| **Week 1** | 1–5 | Foundations | DOC-00, DOC-01, DOC-02, DOC-03, DOC-04, DOC-16 | Architecture + glossary + algorithms approved by Architect + BA |
| **Week 2** | 6–10 | Workflows & roles | DOC-05, DOC-06, DOC-07, DOC-08 | Stakeholder + BA sign-off on workflows & RBAC |
| **Week 3** | 11–15 | Specs + validation + freeze | DOC-09–15, index/changelog, sign-off | All DOC statuses = Done; formal freeze |

---

## 3. Week 1 — Foundations (Days 1–5)

| Day | Activity | Output |
|-----|----------|--------|
| 1 | Kickoff; confirm scope from plan.md; create `docs/` tree | Folder structure; DOC-00 stub |
| 2 | Draft product overview + glossary | DOC-01, DOC-02 drafts |
| 3 | Draft system architecture + start algorithms (DSA) | DOC-03 draft; DOC-16 draft start |
| 4 | Pipeline/sequence diagrams; finish DSA section | DOC-04 draft; DOC-16 draft |
| 5 | Peer review; revise; mark Week 1 docs In review → Done | Week 1 exit checklist |

**Week 1 checkpoint:** BA + Architect approve DOC-01–04 and DOC-16.

---

## 4. Week 2 — Workflows & roles (Days 6–10)

| Day | Activity | Output |
|-----|----------|--------|
| 6 | Sector workflow (all sectors, all levels) | DOC-05 draft |
| 7 | Aggregation workflow (Kebele / Woreda / Zone) | DOC-06 draft |
| 8 | Comparison table + edge cases + parallel join notes | DOC-07 draft |
| 9 | RBAC matrix by role and level | DOC-08 draft |
| 10 | Stakeholder walkthrough; revise | Week 2 sign-off notes |

**Week 2 checkpoint:** Stakeholder + BA approve DOC-05–08.

---

## 5. Week 3 — Specs, validation & freeze (Days 11–15)

Former Week 3 and Week 4 are combined here. Expect denser days and same-day peer review where possible.

| Day | Activity | Output |
|-----|----------|--------|
| 11 | Entities & relationships; status lifecycle & rules | DOC-09, DOC-10 drafts |
| 12 | UI screen inventory; API outline; NFR | DOC-11, DOC-12, DOC-13 drafts |
| 13 | Acceptance criteria + E2E scenarios (sector + aggregation) | DOC-14, DOC-15 drafts |
| 14 | Cross-doc consistency (glossary, statuses, RBAC, algorithms); Dev/Architect/QA review | Updated DOC-00 status board; open Critical = 0 |
| 15 | Formal sign-off meeting; freeze pack; changelog; handoff note | All docs **Done**; sign-off record |

**Week 3 checkpoint (final):** PM + BA + Architect + Dev lead + QA sign off; documentation pack frozen.

### Week 3 daily focus split

```text
Days 11–12  →  product/tech specs (DOC-09–13)
Day 13      →  acceptance & E2E (DOC-14–15)
Days 14–15  →  consistency, review, freeze
```

---

## 6. Quality process (unchanged flow, 3-week gates)

```text
Draft → Peer review → Revise → Mark "In review" → Approver sign-off → Mark "Done" in DOC-00
```

| Checkpoint | When | Who | Pass rule |
|------------|------|-----|-----------|
| Weekly review | End of Weeks 1–2 | Owners + peer | That week’s deliverables In review or Done |
| Consistency check | Day 14 | BA + Architect | Glossary, workflows, RBAC, lifecycle, DOC-16 aligned |
| Freeze gate | Day 15 | PM + BA + Architect + QA | No Critical open issues; DOC-00 shows Done |

**Issue severity:**

- **Critical** — blocks Day 15 freeze  
- **Major** — must resolve before freeze or explicitly accepted with owner  
- **Minor** — may defer to implementation backlog  

Freeze allowed only with **zero Critical** issues. There is **no** post-Week-3 buffer in this plan.

---

## 7. Requirement → document → week (3-week mapping)

| Req ID | Requirement / workflow step | Document ID | Week due |
|--------|-----------------------------|-------------|----------|
| R-01 | Dual pipelines: sector + administrative aggregation | DOC-03, DOC-04 | Week 1 |
| R-02 | Administrative levels Kebele → Woreda → Zone | DOC-01, DOC-02, DOC-03 | Week 1 |
| R-03 | Sector list & same workflow for all sectors | DOC-02, DOC-05 | Week 1–2 |
| R-04 | Sector path: Officer → Head Office at each level | DOC-05, DOC-08 | Week 2 |
| R-05 | Aggregated report definition | DOC-06, DOC-07 | Week 2 |
| R-06 | Kebele aggregation from approved sector reports | DOC-06, DOC-10 | Week 2–3 |
| R-07 | Submit Kebele aggregate to Woreda Administrator | DOC-06, DOC-08 | Week 2 |
| R-08 | Woreda aggregation from multiple Kebele reports | DOC-06, DOC-09 | Week 2–3 |
| R-09 | Forward Woreda aggregate to Zone Administrator | DOC-06 | Week 2 |
| R-10 | Zone aggregation → Final Zone Report | DOC-06, DOC-11 | Week 2–3 |
| R-11 | Complete aggregated chain | DOC-04, DOC-06, DOC-15 | Week 2–3 |
| R-12 | Difference: preparer, path, reviewers, final output | DOC-07 | Week 2 |
| R-13 | Parallel pipelines at each level | DOC-03, DOC-04 | Week 1 |
| R-14 | Detail + consolidated views for decision-making | DOC-01, DOC-14 | Week 1 / 3 |
| R-15 | Roles & permissions | DOC-08 | Week 2 |
| R-16 | Data entities | DOC-09 | Week 3 |
| R-17 | Status lifecycle | DOC-10 | Week 3 |
| R-18 | UI coverage for both pipelines | DOC-11 | Week 3 |
| R-19 | API outline | DOC-12 | Week 3 |
| R-20 | Audit, notifications, access control | DOC-13 | Week 3 |
| R-21 | Acceptance criteria & E2E | DOC-14, DOC-15 | Week 3 |
| R-22 | DSA/algorithms; parallel join rules | DOC-16 | Week 1 |

**Coverage rule:** Before Day 15 freeze, every R-xx row must have its Document ID status = **Done**.

---

## 8. Sign-off record (template)

Complete on **Day 15**; store in `docs/README.md`.

| Role | Name | Date | Signature / OK |
|------|------|------|----------------|
| Product / PM | | | |
| Business Analyst | | | |
| Architect | | | |
| Dev lead | | | |
| QA lead | | | |
| Stakeholder (Admin) | | | |
| Stakeholder (Sector) | | | |

**Handoff statement:** Documentation pack is frozen after a **3-week** documentation phase and is sufficient to start implementation planning. Implementation remains out of scope for this phase.

---

## 9. File roles

| File | Role |
|------|------|
| [plan.md](plan.md) | Source narrative of business workflows |
| [plan2.md](plan2.md) | Documentation architecture, DOC outlines, algorithms (§3.5A), original 3–4 week sketch |
| **plan3.md** (this file) | **Authoritative 3-week timeline**, remapped traceability, freeze on Day 15 |

If schedule text conflicts between plan2.md and plan3.md, **plan3.md wins** for dates and week assignments.

---

## 10. Success criteria (3-week phase)

1. `docs/` tree exists with all DOC-00–16 files represented (structure per plan2.md).  
2. Weeks 1–3 exit criteria met (or only Minor deferrals).  
3. Traceability R-01–R-22 fully mapped and Done.  
4. Sign-off record completed on Day 15.  
5. No application code required to declare this phase complete.

# Report Management System — Timeline Only

**Purpose:** Schedule for delivering the documentation pack.  
**Work calendar:** **5 days per week (Monday–Friday only)** — Saturday and Sunday off  
**Duration:** **3 calendar weeks** = **15 working days**  
**Freeze:** Week 3 Friday (Working Day 15)

**What this file contains:** when work happens, daily activities, checkpoints.  
**What this file does not contain:** requirement text, doc outlines, algorithms, RBAC rules — those live only in [plan2.md](plan2.md) (and business narrative in [plan.md](plan.md)).

---

## 1. Working-time rules

| Rule | Detail |
|------|--------|
| Working days | Monday, Tuesday, Wednesday, Thursday, Friday |
| Non-working days | Saturday, Sunday |
| Total span | 3 consecutive calendar weeks |
| Total effort | 3 × 5 = **15 working days (WD)** |
| Deliverable IDs | DOC-00–16 as listed in plan2.md |

```text
Week 1:  Mon Tue Wed Thu Fri   ← 5 working days
         Sat Sun               ← off
Week 2:  Mon Tue Wed Thu Fri   ← 5 working days
         Sat Sun               ← off
Week 3:  Mon Tue Wed Thu Fri   ← 5 working days (freeze Friday)
```

```mermaid
flowchart LR
  W1[Week1_MonFri]
  Off1[Weekend_off]
  W2[Week2_MonFri]
  Off2[Weekend_off]
  W3[Week3_MonFri_freeze]
  W1 --> Off1 --> W2 --> Off2 --> W3
```

---

## 2. Timeline overview

| Week | Calendar | Working days | Focus | DOC deliverables due that week | Friday exit |
|------|----------|--------------|--------|--------------------------------|-------------|
| **1** | Mon–Fri | WD 1–5 | Foundations | DOC-00, DOC-01, DOC-02, DOC-03, DOC-04, DOC-16 | Architect + BA approve |
| **2** | Mon–Fri | WD 6–10 | Workflows & roles | DOC-05, DOC-06, DOC-07, DOC-08 | Stakeholder + BA approve |
| **3** | Mon–Fri | WD 11–15 | Specs + freeze | DOC-09, DOC-10, DOC-11, DOC-12, DOC-13, DOC-14, DOC-15 | Full pack freeze |

---

## 3. Week 1 — Foundations (Mon–Fri)

| WD | Weekday | Activity | Output (DOC IDs) |
|----|---------|----------|------------------|
| 1 | Monday | Kickoff; create `docs/` tree | DOC-00 stub |
| 2 | Tuesday | Overview + glossary drafts | DOC-01, DOC-02 |
| 3 | Wednesday | Architecture + start algorithms | DOC-03, DOC-16 (start) |
| 4 | Thursday | Diagrams + finish algorithms | DOC-04, DOC-16 |
| 5 | Friday | Peer review; mark Week 1 Done | DOC-01–04, DOC-16 Done |

**Sat–Sun:** off.

**Checkpoint (Friday WD 5):** DOC-00, DOC-01, DOC-02, DOC-03, DOC-04, DOC-16 approved.

---

## 4. Week 2 — Workflows & roles (Mon–Fri)

| WD | Weekday | Activity | Output (DOC IDs) |
|----|---------|----------|------------------|
| 6 | Monday | Sector workflow draft | DOC-05 |
| 7 | Tuesday | Aggregation workflow draft | DOC-06 |
| 8 | Wednesday | Workflow comparison draft | DOC-07 |
| 9 | Thursday | RBAC matrix draft | DOC-08 |
| 10 | Friday | Stakeholder walkthrough; revise | DOC-05–08 Done |

**Sat–Sun:** off.

**Checkpoint (Friday WD 10):** DOC-05, DOC-06, DOC-07, DOC-08 approved.

---

## 5. Week 3 — Specs, validation & freeze (Mon–Fri)

| WD | Weekday | Activity | Output (DOC IDs) |
|----|---------|----------|------------------|
| 11 | Monday | Data model + lifecycle | DOC-09, DOC-10 |
| 12 | Tuesday | UI + API + NFR | DOC-11, DOC-12, DOC-13 |
| 13 | Wednesday | Acceptance + E2E | DOC-14, DOC-15 |
| 14 | Thursday | Cross-doc consistency review | DOC-00 status board; Critical = 0 |
| 15 | Friday | Sign-off meeting; freeze; changelog | All DOC-00–16 **Done** |

**Checkpoint (Friday WD 15):** Pack frozen; sign-off complete.

```text
Mon–Tue  →  DOC-09–13
Wed      →  DOC-14–15
Thu–Fri  →  review + freeze
```

---

## 6. Schedule gates (time only)

| Gate | When | Pass rule |
|------|------|-----------|
| Week 1 review | Friday WD 5 | Week 1 DOC IDs In review or Done |
| Week 2 review | Friday WD 10 | Week 2 DOC IDs In review or Done |
| Consistency | Thursday WD 14 | No Critical open issues |
| Freeze | Friday WD 15 | All DOC-00–16 Done; sign-off recorded |

Weekends are **not** used as catch-up buffer.

---

## 7. DOC ID → due working day (schedule map)

No requirement text here — only **when** each DOC ID is due. Content of each DOC is in plan2.md.

| DOC ID | Due week | Due by |
|--------|----------|--------|
| DOC-00 | Week 1 (stub) / Week 3 (final) | WD 1 stub; WD 15 final |
| DOC-01 | Week 1 | Friday WD 5 |
| DOC-02 | Week 1 | Friday WD 5 |
| DOC-03 | Week 1 | Friday WD 5 |
| DOC-04 | Week 1 | Friday WD 5 |
| DOC-16 | Week 1 | Friday WD 5 |
| DOC-05 | Week 2 | Friday WD 10 |
| DOC-06 | Week 2 | Friday WD 10 |
| DOC-07 | Week 2 | Friday WD 10 |
| DOC-08 | Week 2 | Friday WD 10 |
| DOC-09 | Week 3 | Monday WD 11 |
| DOC-10 | Week 3 | Monday WD 11 |
| DOC-11 | Week 3 | Tuesday WD 12 |
| DOC-12 | Week 3 | Tuesday WD 12 |
| DOC-13 | Week 3 | Tuesday WD 12 |
| DOC-14 | Week 3 | Wednesday WD 13 |
| DOC-15 | Week 3 | Wednesday WD 13 |

---

## 8. Sign-off timing

Complete on **Week 3 Friday (WD 15)**. Use the sign-off template from [plan2.md](plan2.md) §6; store in `docs/README.md`.

---

## 9. File roles (do not mix)

| File | Role |
|------|------|
| [plan.md](plan.md) | Business narrative |
| [plan2.md](plan2.md) | **Documentation & requirements only** |
| **plan3.md** (this file) | **Timeline only** (3 weeks × 5 days Mon–Fri) |

If anything about **dates or week order** conflicts, **plan3.md wins**.  
If anything about **requirements or doc content** conflicts, **plan2.md wins**.

---

## 10. Timeline success criteria

1. 15 working days completed on Mon–Fri schedule (no weekend work required).  
2. Friday checkpoints at WD 5, WD 10, and WD 15 met.  
3. All DOC-00–16 marked Done by freeze.  
4. Sign-off completed on WD 15.

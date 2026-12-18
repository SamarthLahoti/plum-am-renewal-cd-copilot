# Plum — AM Renewal & CD-Health Prep Copilot (`Problem A + C`)

> **© 2026 Samarth Lahoti. All Rights Reserved — Portfolio Evaluation Showcase Only.**  
> *No open-source license is granted. Public artifacts (architecture docs, data schemas, visual proofs, and sample outputs) are shared solely for hiring evaluation. Full importable `n8n` workflow JSON, deterministic calculation source code, and prompt templates are maintained in a private repository and available for live interactive demonstration during interviews.*

Built specifically for **Plum (`AI Builder — Account Management`)**, this operations copilot eliminates repetitive data pulls, ledger reconciliations, renewal prep, and follow-up drafting across Indian B2B Group Health Insurance (GHI) Account Management Pods using **`n8n` + Gemini 3.x Flash Structured JSON + Google Sheets + Looker Studio**.

---

## Live Public Evaluation Links

* **Interactive 1-Page Executive Dashboard (Looker Studio):** [Open Live Looker Studio Dashboard](https://datastudio.google.com/reporting/f7502de1-46d2-428e-80da-a9e8247fcb33/page/eqlFG)
* **7-Tab Relational Output Workbook & AI Draft Approval Queue (Google Sheets):** [Open Live 7-Tab Output Sheet](https://docs.google.com/spreadsheets/d/1JurjGMhejG8066dc5XuF9vgij_1nfQ36UMU217ohHIk/edit?usp=sharing)

---

## Visual Proof: Live Looker Dashboard & `n8n` Execution

### 1. Looker Studio — AM Pod Command View
![Looker Studio AM Renewal & CD-Health Dashboard](assets/looker_dashboard_view.png)

### 2. `n8n` Workflow Canvas — Live Verified Run (`10` Clean Policies Routed, `5` Flagged to Gemini, `5` Green Skipped at `0` Tokens)
![n8n Workflow Canvas Live Run](assets/n8n_workflow_canvas.jpg)

---

## System Architecture (Deterministic Math Isolated From Guardrailed AI)

```mermaid
flowchart LR
  subgraph Inputs["1. Four Relational Input Tables"]
    T1["accounts_policies"]
    T2["cd_endorsements_ledger"]
    T3["claims_loss_run"]
    T4["support_tickets"]
  end

  subgraph Engine["2. n8n Orchestration & Deterministic Core"]
    S1["Step 1: Data Hygiene Gate"]
    Q["breakage_alerts.csv (Quarantine)"]
    S2["Step 2: Section 64VB CD + ICR Math (Zero LLM)"]
    IF{"RED / AMBER Exception?"}
    S3A["Step 3A: Gemini Primary (Structured JSON)"]
    S3B["Step 3B: 503 Auto-Fallback Model"]
    S4["Step 4: Numeric Fidelity & IRDAI Guardrail"]
  end

  subgraph Outputs["3. AM Surfaces"]
    O1["computed_account_health -> Looker Studio"]
    O2["am_action_queue (PENDING_AM_REVIEW)"]
  end

  T1 & T2 & T3 & T4 --> S1
  S1 -- "Stale / Corrupt" --> Q
  S1 -- "Clean" --> S2
  S2 --> O1
  S2 --> IF
  IF -- "GREEN (Skip AI = 0 Tokens)" --> SKIP["Healthy Bypass"]
  IF -- "RED / AMBER Only" --> S3A
  S3A -- "Success" --> S4
  S3A -- "503 Error" --> S3B --> S4
  S4 -- "Verified Drafts" --> O2
```

---

## Domain Mechanics Solved (`A + C`)

### Module A — Section 64VB CD Balance & Blocked Endorsements
* **Per-Policy Ledger Isolation:** Never lets a surplus in Group Term Life (`POL-GTL-103B`, `+₹1,45,000`) mask a deficit in Group Medical Cover (`POL-GMC-103A`, `-₹94,000`).
* **Non-Refundable Claimed Deletion Trap:** Automatically enforces `₹0` pro-rata refund credit when an exiting employee (or dependent) has any non-rejected claim (`₹98,000` in fake deletion refunds blocked across `ACC-01`, `ACC-02`, and `ACC-03`).
* **Blocked Joiners & 18% GST Top-Up:** Flags employees stuck past Date of Joining (`8` blocked joiners caught) and calculates exact NEFT top-up required (`Base + 18% Corporate GHI GST + 10% Safety Buffer` = `₹10,79,700` across flagged policies).
* **Unstructured Ticket Awareness:** Synthesizes free-text escalations (e.g., `TKT-401` noting an in-flight `₹1,50,000` NEFT UTR) so AMs verify pending UTRs instead of sending tone-deaf payment chasers.

### Module C — High-ICR Renewal & QBR Prep (60–90 Days Pre-Expiry)
* **5-Step Fiduciary Decomposition (IRDAI Brokers Regulations 2018):** Separates **Headline ICR** from **Negotiable Core ICR** by stripping non-recurring *"Lightning-Strike"* shock outliers (`₹26.3L` on `NexaLogix GCC`), exited-employee claims (`₹4.4L`), and 50% of stale `>60d` O/S reserve padding (`₹5.2L`)—moving `NexaLogix` from **`146.77%` Headline ICR down to `63.82%` Core ICR** while isolating **`79.45%` Parental cohort bleed**.
* **Dual-Sided Outputs + Pre-QBR Escalation Gate:**
  * **Output C1:** Insurer Underwriter actuarial pushback brief.
  * **Output C2:** CFO/HR 3-Option Renewal Menu (1. Market-RFQ same cover, 2. Surgical bleed-cohort control, 3. Base + Corporate Buffer + Voluntary Super Top-up + Plum Preventive Checkups/Telehealth), alongside open P0/P1 ticket alerts (`4` urgent escalations surfaced).

---

## Evaluation, Guardrails & Verified Run Metrics

| Verification Layer | Result on 10-Account (11-Policy) Dataset |
| :--- | :--- |
| **Step 1 Hygiene Gate** | Quarantined `1` corrupt/stale policy (`ACC-06`: 23-day-old loss run + negative actual debit) into `sample_data/outputs/breakage_alerts.csv` before AI ran. |
| **Exception-Only AI Routing** | `5` healthy `GREEN` policies skipped Gemini (`0` tokens); `5` `RED/AMBER` policies synthesized with ticket grounding. |
| **Step 4 Numeric & IRDAI Guardrail** | `5/5` drafts verified `PASS` against Step 2 math (`5/5` numeric anchors matched, `0` invented ticket IDs, `0` prohibited claim-guarantee or GST-ITC claims). |
| **Deterministic Unit Tests** | `5/5` automated tests passed covering claimed-deletion blocking, per-policy isolation, Headline vs. Core ICR math, and hallucination rejection. |
| **Estimated AM Prep Saved** | `195 minutes` saved across the `5` flagged accounts per sync cycle (`PENDING_AM_REVIEW` human-in-the-loop gate). |

---

## Repository Contents (Public Showcase)
* [architecture/](architecture/) — Plain-English SOPs (`01-hygiene-gate.md`, `02-cd-icr-math.md`, `03-gemini-guardrails.md`, `04-looker-sheets.md`)
* [docs/DATA_SCHEMAS.md](docs/DATA_SCHEMAS.md) — Locked 6-table relational schema + breakage log specification
* [sample_data/](sample_data/) — Synthetic 10-company Indian GHI input CSVs & verified output CSVs
* [assets/](assets/) — Live Looker Studio & `n8n` workflow execution screenshots

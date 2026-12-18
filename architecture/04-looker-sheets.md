# SOP 04 — Google Sheets Workbook & Looker Studio Visual Layer (Phase 4)

## Goal
Deliver an immediately shareable, zero-OAuth-friction 6-tab Google Sheets workbook + 1-page Looker Studio Pod Dashboard connected directly to `Tab 5: computed_account_health`.

## Workbook Tab Layout (`outputs/Plum_AM_Copilot_Live_Workbook.xlsx`)
1. `accounts_policies` (Input 1)
2. `cd_endorsements_ledger` (Input 2)
3. `claims_loss_run` (Input 3)
4. `support_tickets` (Input 4)
5. `computed_account_health` (Output 1 — Primary Looker Studio Data Source)
6. `am_action_queue` (Output 2 — Human-in-the-Loop AI Draft Approval Queue)
7. `breakage_alerts` (Audit Tab — Step 1 Dirty Data Quarantine Log)

## Looker Studio 1-Page Executive Layout
- **Top Filter Controls:** `pod_name`, `am_owner`, `overall_rag_status`, `policy_type`.
- **4 KPI Scorecards:**
  1. Policies Requiring Action (`RED` + `AMBER` count)
  2. Blocked New Joiners (`SUM(blocked_joiners_count)`)
  3. Immediate CD Top-Up Needed incl. 18% GST (`SUM(recommended_topup_incl_18pct_gst)`)
  4. Non-Refundable Claimed Deletions Caught (`SUM(blocked_claimed_deletion_amount)`)
- **Chart 1 (Grouped Bar Chart):** `company_name` on X-axis comparing `headline_icr_pct` vs. `negotiable_core_icr_pct` (visually proving actuarial pushback headroom).
- **Chart 2 (Action Table with Conditional RAG Colors):** `company_name`, `policy_id`, `overall_rag_status`, `effective_cd_balance`, `cd_runway_days`, `days_to_renewal`, `parental_claim_share_pct`, `open_p0_p1_tickets`, `action_trigger_type`.

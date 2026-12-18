# Locked 6-Table Relational Data Schemas (B.L.A.S.T. Data-First Contract)

> **Copyright © 2026 Samarth Lahoti. All Rights Reserved.** Shared strictly for hiring evaluation.

This project enforces strict relational separation across four simulated source tables (mirroring CRM/Policy Master, Insurer CD Ledger & Endorsements, TPA Claims Loss Run, and Support Tickets) and two deterministic/guardrailed output tables (+ a Quarantine Breakage Log).

## Input Tables
1. **`accounts_policies`** (`account_id`, `company_name`, `segment`, `am_owner`, `pod_name`, `policy_id`, `policy_type`, `insurer`, `policy_start`, `policy_end`, `initial_premium_ex_gst`, `opening_cd_balance`, `ibnr_factor_pct`, `current_wellness_addons`, `hr_contact_email`)
2. **`cd_endorsements_ledger`** (`txn_id`, `policy_id`, `account_id`, `employee_id`, `employee_name`, `member_relation`, `txn_type`, `effective_date`, `settlement_status`, `provisional_amount_ex_gst`, `insurer_actual_amount_ex_gst`, `gst_applicable_pct`, `last_synced_at`)
3. **`claims_loss_run`** (`claim_id`, `policy_id`, `account_id`, `employee_id`, `patient_relation`, `employee_employment_status`, `claim_bucket`, `claim_status`, `paid_amount`, `outstanding_reserve_amount`, `reserve_age_days`, `mode`, `discharge_tat_mins`, `diagnosis_tag`, `loss_run_as_of`)
4. **`support_tickets`** (`ticket_id`, `account_id`, `policy_id`, `severity`, `status`, `age_days`, `category`, `ticket_summary_text`)

## Output Tables
5. **`computed_account_health` (Feeds Looker Studio Live):**
   `account_id`, `company_name`, `segment`, `am_owner`, `pod_name`, `policy_id`, `policy_type`, `insurer`, `days_to_renewal`, `settled_cd_balance`, `pending_additions_cost_ex_gst`, `valid_deletion_credits_ex_gst`, `blocked_claimed_deletion_amount`, `effective_cd_balance`, `min_10pct_buffer_target`, `daily_cd_burn_rate`, `cd_runway_days`, `blocked_joiners_count`, `provisional_vs_actual_drift`, `recommended_topup_base`, `recommended_topup_incl_18pct_gst`, `earned_premium_to_date`, `headline_incurred_claims`, `headline_icr_pct`, `negotiable_core_icr_pct`, `shock_outlier_claims_amount`, `exited_employee_claims_amount`, `aged_os_reserves_over_60d`, `parental_claim_share_pct`, `csr_pct`, `median_cashless_tat_mins`, `open_p0_p1_tickets`, `cd_status`, `renewal_status`, `overall_rag_status`, `action_trigger_type`, `computed_at`
6. **`am_action_queue` (Human-in-the-Loop Approval Queue):**
   `draft_id`, `account_id`, `company_name`, `policy_id`, `am_owner`, `trigger_type`, `am_60s_precall_brief`, `hr_cd_topup_email_draft`, `c1_underwriter_pushback_brief`, `c2_cfo_3option_renewal_menu`, `referenced_ticket_ids`, `numeric_guardrail_status`, `guardrail_audit_notes`, `am_approval_status`, `estimated_prep_mins_saved`, `generated_by_model`, `created_at`
7. **`breakage_alerts` (Step 1 Data Hygiene Quarantine Log):**
   `policy_id`, `account_id`, `company_name`, `am_owner`, `error_codes`, `error_details`, `detected_at`

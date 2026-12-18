# SOP 01 — Data Hygiene & Breakage Gate (Step 1)

## Goal
Prevent corrupt, stale, or misaligned multi-source records (CRM policy master, insurer CD statement, TPA claims loss run, support tickets) from reaching financial math or Gemini AI drafting.

## Inputs
- `accounts_policies`
- `cd_endorsements_ledger`
- `claims_loss_run`
- `support_tickets`
- Reference analysis date (`asOfDate`, default `2026-12-17`)

## Deterministic Validation Rules
1. **Required Primary Keys:** Every policy must have non-empty `account_id`, `policy_id`, `policy_type`, `policy_start`, `policy_end`, and `initial_premium_ex_gst > 0`.
2. **Date Sanity:** `policy_end > policy_start`, and `asOfDate >= policy_start`.
3. **Ledger Sync Freshness & Sign Integrity:**
   - Every ledger transaction for `policy_id` must have `provisional_amount_ex_gst >= 0` (and if `insurer_actual_amount_ex_gst` is populated, it must be `>= 0`; direction is controlled strictly by `txn_type`: `TOPUP`, `ADDITION`, `DELETION`).
   - Latest `last_synced_at` on active policies must be `<= 14` days old relative to `asOfDate`.
4. **Loss Run Freshness (for GMC policies within 120 days of renewal or with claims):**
   - Latest `loss_run_as_of` must be `<= 14` days old relative to `asOfDate`.
5. **Orphan Foreign Key Check:** Any ledger or claim row referencing an unknown `policy_id` flags an orphan-record alert.

## Failure / Breakage Handling
- If **any** rule fails for a `policy_id`:
  - Emit a structured record to `breakage_alerts` (`policy_id`, `account_id`, `company_name`, `am_owner`, `error_codes`, `error_details`, `detected_at`).
  - Exclude that broken policy from `am_action_queue` AI drafting so no hallucinated or stale recommendation reaches HR/CFO or underwriters.

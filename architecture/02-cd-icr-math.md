# SOP 02 — Deterministic CD Balance & High-ICR Renewal Math Engine (Step 2)

## Goal
Compute 100% deterministic financial and actuarial metrics per `policy_id` with zero LLM arithmetic.

## Module A: Section 64VB CD Ledger & Blocked Endorsement Rules
1. **Per-Policy Isolation:** Every calculation is strictly isolated by `policy_id` (a surplus in `GTL` never offsets a deficit in `GMC`).
2. **Settled CD Balance:**
   `opening_cd_balance + sum(SETTLED TOPUP actual/provisional) - sum(SETTLED ADDITION actual) + sum(SETTLED valid DELETION actual)`
3. **Non-Refundable Claimed Deletion Rule:**
   - For any `DELETION` row on `(policy_id, employee_id)`: query `claims_loss_run` for matching `(policy_id, employee_id)` where `claim_status != 'Rejected'`.
   - If **any** claim exists (Employee or Dependent), refund credit = `₹0`, and the provisional deletion value is added to `blocked_claimed_deletion_amount`.
   - Otherwise, `valid_deletion_credits_ex_gst` accumulates the deletion amount.
4. **Effective CD Balance:**
   `settled_cd_balance - pending_additions_cost_ex_gst + pending_valid_deletion_credits_ex_gst`
   *(where `pending_additions_cost_ex_gst` sums `PENDING_INSURER` and `BLOCKED_LOW_CD` additions)*.
5. **Runway & 10% Buffer Target:**
   - `min_10pct_buffer_target = 0.10 * initial_premium_ex_gst`
   - `daily_cd_burn_rate = trailing_60d_additions_ex_gst / 60` (floored at ₹1/day when positive additions exist)
   - `cd_runway_days = effective_cd_balance <= 0 ? 0 : Math.floor(effective_cd_balance / daily_cd_burn_rate)`
6. **Recommended Top-Up (Including 18% Corporate GHI GST):**
   - If `effective_cd_balance < min_10pct_buffer_target`:
     - `recommended_topup_base = Math.ceil((min_10pct_buffer_target - effective_cd_balance) / 1000) * 1000`
     - `recommended_topup_incl_18pct_gst = Math.round(recommended_topup_base * 1.18)`
   - Else `0`.

## Module C: Renewal & QBR Actuarial Rules (60–90 Day Window)
1. **Time-Weighted Earned Premium:**
   - `elapsed_days = clamp(daysBetween(policy_start, asOfDate), 1, total_policy_days)`
   - `net_annualized_base = initial_premium_ex_gst + settled_additions_ex_gst - settled_valid_deletions_ex_gst`
   - `earned_premium_to_date = net_annualized_base * (elapsed_days / total_policy_days)`
2. **Headline Incurred Claims & Headline ICR:**
   - Active claims exclude `Rejected`.
   - `paid_total = sum(paid_amount)`
   - `os_total = sum(outstanding_reserve_amount)`
   - `ibnr_amount = (paid_total + os_total) * (ibnr_factor_pct / 100)`
   - `headline_incurred_claims = paid_total + os_total + ibnr_amount`
   - `headline_icr_pct = (headline_incurred_claims / earned_premium_to_date) * 100`
3. **5-Step Fiduciary Decomposition -> Negotiable Core ICR:**
   - `shock_outlier_claims_amount`: claims tagged `Lightning_Strike`.
   - `exited_employee_claims_amount`: non-shock claims where `employee_employment_status == 'Exited'`.
   - `aged_os_reserves_over_60d`: sum of `outstanding_reserve_amount` where `reserve_age_days > 60` (50% flagged as negotiable reserve padding).
   - `negotiable_core_incurred = Math.max(0, (paid_total + os_total) - shock_outlier_claims_amount - exited_employee_claims_amount - 0.5 * aged_os_reserves_over_60d) * (1 + ibnr_factor_pct / 100)`
   - `negotiable_core_icr_pct = (negotiable_core_incurred / earned_premium_to_date) * 100`
4. **Cohort Bleed & Service Quality:**
   - `parental_claim_share_pct = (parent_paid_plus_os / (paid_total + os_total)) * 100`
   - `csr_pct = (settled_or_approved_claims_count / total_claims_count) * 100`
   - `median_cashless_tat_mins`: median `discharge_tat_mins` on `Cashless` claims.

## Exception Trigger Routing
- **`CD_CRITICAL` (`RED`):** `effective_cd_balance < 0` or `blocked_joiners_count > 0`
- **`CD_WATCH` (`AMBER`):** `effective_cd_balance < min_10pct_buffer_target` or `cd_runway_days < 21`
- **`RENEWAL_HIGH_RISK` (`RED`):** `days_to_renewal <= 90` and (`headline_icr_pct > 90` or `open_p0_p1_tickets > 0`)
- **`RENEWAL_PREP` (`AMBER`):** `days_to_renewal <= 90` and `headline_icr_pct <= 90`
- **`HEALTHY` (`GREEN`):** All other clean policies -> **Skip Step 3 Gemini completely (`0` tokens).**

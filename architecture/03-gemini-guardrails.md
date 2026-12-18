# SOP 03 — Guardrailed Gemini Copilot & Numeric Fidelity Verifier (Steps 3 & 4)

## Goal
Synthesize deterministic Step 2 JSON + unstructured `support_tickets` text into ready-to-review AM artifacts, then programmatically verify numeric accuracy and IRDAI compliance before exposing drafts in `am_action_queue`.

## Structured JSON Contract (Gemini 3.x Flash)
Gemini is called with `temperature: 0.2`, `responseMimeType: "application/json"`, and `responseSchema` requiring:
- `am_60s_precall_brief`: Concise tactical brief naming open ticket IDs (including in-flight UTRs!), CD traps, or ICR negotiation angles.
- `hr_cd_topup_email_draft`: Populated when CD is `RED`/`AMBER` (else `"N/A — CD balance healthy"`). Must cite exact `blocked_joiners_count` and `recommended_topup_incl_18pct_gst`.
- `c1_underwriter_pushback_brief`: Populated when `days_to_renewal <= 90` and `headline_icr_pct > 85` (else `"N/A — No high-ICR insurer pushback required"`). Challenges shock loading using `headline_icr_pct`, `negotiable_core_icr_pct`, `shock_outlier_claims_amount`, and `aged_os_reserves_over_60d`.
- `c2_cfo_3option_renewal_menu`: Populated when `days_to_renewal <= 90` (else `"N/A — Outside 90-day renewal window"`). Presents Option 1 (RFQ same cover), Option 2 (surgical bleed-cohort control citing `parental_claim_share_pct`), and Option 3 (Base + Corporate Buffer + Voluntary Super Top-up + Plum Telehealth/Checkups).
- `cited_metrics`: Structured echo object (`effective_cd_balance`, `recommended_topup_incl_18pct_gst`, `blocked_joiners_count`, `headline_icr_pct`, `negotiable_core_icr_pct`) + `referenced_ticket_ids`.

## Step 4 Deterministic Guardrails
1. **Numeric Echo & Prose Verification:**
   - Every value in `cited_metrics` must match Step 2's ground-truth JSON within `±1` rupee / `±0.2` percentage points.
   - Required ground-truth anchor numbers (e.g., `recommended_topup_incl_18pct_gst` on CD alerts; `headline_icr_pct` & `negotiable_core_icr_pct` on high-ICR renewals) must match without contradicted hallucinated figures.
2. **Ticket Grounding Check:**
   - Every ID in `referenced_ticket_ids` must exist in the account's actual `support_tickets` list.
3. **IRDAI & Tax Compliance Blocklist:**
   - Rejects prohibited promises: `"guaranteed claim approval"`, `"100% claim guarantee"`, `"claim will definitely be paid"`, `"claim input tax credit"`, `"eligible for GST ITC refund"`.
4. **Human-in-the-Loop Gate:**
   - Every passing row enters `am_action_queue` with `am_approval_status = "PENDING_AM_REVIEW"`. Nothing auto-sends externally.

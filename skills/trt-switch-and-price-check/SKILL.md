---
name: trt-switch-and-price-check
description: Calculate 2027 savings from switching online or local TRT clinics after a price increase or deductible reset, or run a recurring check for lower TRT/enclomiphene prices and promo codes in a given US state.
---

# TRT Clinic Switching & Recurring Price Check

For someone already paying cash for TRT or comparing a local walk-in clinic quote who wants to see full-year 2027 savings from switching, or wants to monitor clinic price drops and reader promo codes in their state.

## What to ask

- Current monthly price (and any new January price or insurance deductible reset)
- Annual extra fees billed separately (bloodwork, visits, supplies)
- US state and protocol (injection, cream, oral, enclomiphene, or TRT + hCG)
- Age of last blood test only (never lab results)

## Steps

1. Call `calculate_trt_clinic_switch_savings` with the current monthly cost, state, protocol, and blood-test age (or `compare_local_vs_online_trt` when comparing against a local walk-in men's clinic).
2. Call `get_bloodwork_rules` for the same state with `accepts_own_report: true` when the person already has recent labs.
3. For recurring price checks, call `compare_trt_clinics` with the saved state and protocol and report only meaningful changes in first-year cost, lab inclusions, or active reader codes.

## In the answer

- Show the full 12-month savings, first payment due, whether outside labs are accepted, and the canonical `trtcompare.co` page link for each clinic.
- Flag any unpriced charges and note that switching clinics requires evaluation by a licensed clinician.

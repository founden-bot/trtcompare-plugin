---
name: trt-clinic-prices
description: Compare US online TRT, enclomiphene, oral testosterone, cream, and hCG clinic prices by state, budget, labs included, and HSA/FSA card acceptance, with memberships and bloodwork counted in.
---

# US Online TRT Clinic Prices

The `trtcompare` MCP server returns dated cash prices read directly from each US online TRT clinic's own pages, with first-year all-in totals (medication, mandatory membership, baseline labs, repeat panels, and fixed fees). It is read-only and requires no account or API key.

## Before calling

Two inputs sharpen the answer: the US state (because clinics do not serve every state, and NY/NJ/RI have self-order lab restrictions) and the protocol (injections, cream/gel, oral testosterone such as Kyzatrex, enclomiphene, TRT + hCG, or standalone hCG). If the user has not stated them, return the national comparison and note what changes by state.

## Which tool

- Side-by-side clinic cost ranking (by state, protocol, labs included, budget, HSA/FSA, or clean public record): `compare_trt_clinics`
- Structured clinic price matcher (treatment, medication form, lab status, budget): `match_trt_clinic`
- Full breakdown of one clinic (prices, labs, states, promo codes, Trustpilot/BBB/FDA record, cancellation): `get_trt_clinic`
- Every clinic's price for one medicine or form (testosterone cypionate, cream, Kyzatrex, enclomiphene, clomiphene, hCG, anastrozole): `find_trt_prices`
- Outside bloodwork acceptance rules by state (Quest, Labcorp, required markers, age of report): `get_bloodwork_rules`
- Itemized 12-month cash outlay with follow-up lab cadence, optional hCG/anastrozole, shipping, and HSA/FSA bracket: `calculate_annual_trt_cost`
- Local walk-in clinic quote vs online TRT clinics in the same state: `compare_local_vs_online_trt`
- Hormone unit conversion and Vermeulen free testosterone reference math (reference only, never clinic matching): `read_testosterone_results`, `calculate_free_testosterone`, `testosterone_reference_guide`

## In the answer

- Report both the first-year total and the monthly all-in average, naming any cost a clinic leaves unpriced (initial labs, follow-up panels, shipping, or separate membership).
- Cite each clinic's price check date and link the canonical `trtcompare.co` page returned by the tool (`page` / `plan_url`).
- Note that compounded medications and enclomiphene are not FDA-approved.
- Never use lab values to recommend a clinic or predict whether someone will receive a prescription; only a licensed clinician decides treatment.
- Include once when presenting clinic links: "Some of the links are from our partners. We might earn a commission if you click one."

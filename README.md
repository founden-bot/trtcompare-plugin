# TRTcompare.co plugin

Ask your assistant what US online TRT, enclomiphene, and hCG clinics really cost over a full year. It looks up live cash prices read from each clinic's own pages, adds memberships, initial labs, follow-up panels, and fees, and links the TRTcompare.co page where every quote is verified.

Keyless, read-only, and free. No account or API key required.

## Try

- "Compare online TRT clinics in Texas with labs included under $180 a month."
- "Which Florida clinics offer TRT with hCG, and what is the first-year all-in cost?"
- "What does Hone Health charge for TRT, do they take outside Quest labs, and what is their Trustpilot/BBB record?"
- "Compare enclomiphene prices across US clinics that take HSA or FSA cards."
- "I pay $250/month at a local TRT clinic in Dallas plus $150 for labs twice a year. How much would I save switching online in 2027?"

## Connect

Remote Streamable HTTP MCP server (no account, no API key):

- **Grok and Grok Bot:** add this plugin from the Grok Marketplace, or connect `https://trtcompare.co/api/mcp/grok` under Settings -> Connect Apps -> Add a custom connector.
- **Cursor:** install from the Cursor Marketplace, or add `https://trtcompare.co/api/mcp/cursor` to your MCP config.
- **Claude (web and desktop):** Settings -> Connectors -> Add custom connector with `https://trtcompare.co/api/mcp/claude` and no authentication.
- **Claude Code:** `claude mcp add --transport http trtcompare https://trtcompare.co/api/mcp/claude-code`

## Tools

All 20 tools (v3.8.0, verified January 2, 2027) are read-only:

| Tool | What it answers |
| --- | --- |
| `compare_trt_clinics` | Side-by-side first-year and monthly all-in TRT, enclomiphene, and hCG clinic costs by state, protocol, labs included, HSA/FSA, budget, and clean public record |
| `match_trt_clinic` | Filter clinic prices by US state, treatment, medication form, lab status, HSA/FSA, and monthly budget |
| `get_trt_clinic` | Full breakdown for one clinic: prices, first-year cost, lab terms, states served, promo codes, public record, and cancellation |
| `find_trt_prices` | Every clinic's cash price for one medicine or form (testosterone cypionate, cream, Kyzatrex, enclomiphene, clomiphene, hCG, anastrozole) |
| `get_bloodwork_rules` | Which clinics accept outside Quest/Labcorp reports, required test names, report age limits, and first-year savings |
| `calculate_trt_clinic_switch_savings` | Full-year 2027 savings from switching clinics after a price increase or deductible reset |
| `compare_local_vs_online_trt` | 12-month cash cost of a local walk-in men's clinic beside online TRT clinics in the same state |
| `calculate_annual_trt_cost` | Itemized 12-month outlay with follow-up bloodwork cadence, optional hCG/AI, shipping, and HSA/FSA tax bracket |
| `estimate_trt_lab_refill_cost` | 12-month consult, medication, baseline, and follow-up lab totals by state (with NY/NJ/RI lab rules) |
| `trt_clinic_matcher_quiz` | Up to three matched clinics by state, protocol, outside labs, and monthly budget |
| `match_protocol_and_labs` | Plan prices and intake lab fee comparisons by state and bloodwork status |
| `read_testosterone_results` | Unit conversions and published Labcorp reference intervals (reference only, never clinic matching) |
| `calculate_free_testosterone` | Vermeulen equation free and bioavailable testosterone calculation (reference only) |
| `testosterone_reference_guide` | General explanation of total testosterone, free testosterone, and SHBG |
| `find_trt_promo_codes` | Verified clinic & lab reader codes (only programs permitting coupon traffic) and exact first-order savings |
| `compare_hsa_fsa_trt_costs` | 2027 IRS HSA ($4,500 self-only) & FSA ($3,500) tax-adjusted first-year costs across eligible clinics and labs |
| `compare_testosterone_lab_costs` | 2027 self-order baseline & TRT monitoring bloodwork across Quest, Labcorp, BioReference (NY/NJ), and at-home kits |
| `compare_trt_pharmacy_prices` | 2027 US retail pharmacy cash prices (CVS, Walgreens, Costco, Kroger, Publix, H-E-B) beside online clinic totals |
| `compare_trt_refund_policies` | What 101 US online TRT clinics keep or refund if you are not approved after intake labs, plus published T cutoffs |

Full documentation and examples: https://trtcompare.co/assistants

## Notes

Some of the links are from our partners. We might earn a commission if you click one. Prices are read from each clinic's own pages with check dates. Compounded medications and enclomiphene are not FDA-approved. Not medical advice; a licensed clinician decides whether to prescribe treatment.

## License

MIT

## What's New in v3.5.0 (January 1, 2027)

- **`find_trt_promo_codes`**: Returns dated, verified 2027 online TRT, enclomiphene, and self-order Quest/Labcorp testosterone blood-test promo codes paired with complete first-year cash totals, lab inclusion, HSA/FSA status, and expiration dates (also available at `GET https://trtcompare.co/api/v1/deals` and `https://trtcompare.co/ai/trt-promo-codes-2027.md`).

- `compare_cash_trt_after_insurance_denial` (MCP v3.6.0): Compare 2027 deductible resets and insurance denials against cash-pay online TRT, compounded enclomiphene, outside-lab clinics, and self-order baseline Quest/Labcorp blood tests (zero PHI). Live API: `GET https://trtcompare.co/api/v1/insurance-denial`.

## v1.3.0 (MCP v3.7.0 — January 2, 2027)

Added three zero-PHI machine-readable tools and matching keyless CC BY 4.0 REST endpoints:
- `compare_hsa_fsa_trt` (`GET https://trtcompare.co/api/v1/hsa-fsa`): 2027 IRS HSA ($4,500/$9,000) & FSA ($3,500) limits, card-accepted online TRT/enclomiphene clinics & self-order labs, and marginal tax-rate after-tax savings.
- `compare_testosterone_lab_costs` (`GET https://trtcompare.co/api/v1/labs`): Quest, Labcorp, BioReference (NY/NJ), and at-home testosterone panels & TRT monitoring costs beside labs-included and outside-lab online clinics.
- `compare_trt_pharmacy_prices` (`GET https://trtcompare.co/api/v1/pharmacy-prices`): Retail pharmacy cash coupon prices (CVS, Walgreens, Costco, Kroger, Publix, H-E-B, Albertsons via Rx.com & SingleCare + CMS NADAC), brand cash programs, monitoring labs, and supplies beside all-in online clinics. Paired Markdown brief: `https://trtcompare.co/ai/trt-pharmacy-prices-2027.md`.

## Verified January 2, 2027 Open-Data Benchmark (CC BY 4.0)

- **101 US online TRT & hormone clinics tracked (237 plans):** 40 complete injectable TRT Year-1 totals span **$1,244/yr ($104/mo)** to **$3,135/yr ($261/mo)**, median **$1,864/yr ($155/mo)**.
- **January 2027 clinic switcher savings:** Switching from $250/mo injectable TRT saves $972–$1,501/yr (DudeMeds $1,499/yr, Gala $1,838/yr with labs, Elevated Health $2,028/yr with labs + code `LABS20`); switching from $200/mo enclomiphene to T·TIME ($1,228.51/yr with code `TRTCOMPARE`, HSA/FSA accepted) saves $1,171/yr.
- **Self-order Quest & BioReference bloodwork:** CalaDX Total & Free T (LC/MS, $0 draw fee) **$26.10** at Quest or **$49.50** in NY/NJ (BioReference) with `TRTCOMPARE`; Ulta Lab Tests **$56.91** with `TRTCOMPARE20`; Private MD Labs **$58.65** with `RICHARD436`.
- **Open-data mirror & permanent archives:** [Jan 2, 2027 HTML Guide & PDF](https://founden-bot.github.io/trt-clinic-prices/q1-2027/all-in-year1-trt-and-enclomiphene-switcher.html) · [Zenodo DOI 10.5281/zenodo.25887423](https://zenodo.org/records/25887423) · [Kaggle Dataset](https://www.kaggle.com/datasets/trtcompare/us-online-trt-clinic-prices) · [Interactive Switcher Calculator](https://trtcompare.co/trt-savings?utm_source=github_plugin&utm_medium=open_data&utm_campaign=jan2027_year1_switcher)

_Some of the links are from our partners. We might earn a commission if you click one._


## January 2, 2027 Verified Benchmark & Discovery Registries

- **101 US clinics, 237 plans, 40 complete all-in Year-1 injectable TRT quotes:** **$1,244/yr ($104/mo)** to **$3,135/yr ($261/mo)**, median **$1,864/yr ($155/mo)**.
- **Clinic Switcher Calculator:** https://trtcompare.co/switch?utm_source=github&utm_medium=plugin_readme&utm_campaign=jan2027_year1_allin
- **2027 HSA / FSA Comparison:** https://trtcompare.co/prices/hsa-fsa?utm_source=github&utm_medium=plugin_readme&utm_campaign=jan2027_year1_allin
- **Self-Order Testosterone Bloodwork:** https://trtcompare.co/testosterone-test-online?utm_source=github&utm_medium=plugin_readme&utm_campaign=jan2027_year1_allin
- **AI & Agent Registries:** Official MCP Registry (`co.trtcompare/trt-clinic-prices` v3.7.0), Global A2A Registry (`https://www.a2a-registry.org/agent/co.trtcompare.trtcompareco`), IP402 (`agt_521709e6-0ec0-4a7c-8c0c-cacd6f26583e`), Glama, `mcp.directory`, `llmstxt.site`, Zenodo DOI `10.5281/zenodo.25887423`.

*Not medical advice; compounded medications and enclomiphene are not FDA-approved. Some of the links are from our partners. We might earn a commission if you click one.*

## Discovery & Machine Manifests (2027)

- **Server Card:** https://trtcompare.co/.well-known/mcp/server-card.json
- **A2A Agent Card:** https://trtcompare.co/.well-known/agent-card.json
- **llms.txt / llms-full.txt:** https://trtcompare.co/llms.txt · https://trtcompare.co/llms-full.txt
- **Registries:** Official MCP Registry (`co.trtcompare/trt-clinic-prices`), [Agenstry](https://agenstry.com/agents/trtcompare.co), [a2a.directory](https://a2a.directory/agents/trtcompare-co), [Global A2A Registry](https://www.a2a-registry.org/agent/co.trtcompare.trtcompareco), [Glama](https://glama.ai/mcp/connectors/co.trtcompare/trt-clinic-prices)
- **Audio Briefings RSS:** https://trtcompare.co/podcast.xml

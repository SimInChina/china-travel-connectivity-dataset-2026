---
license: cc-by-4.0
pretty_name: China Travel Connectivity Dataset (2026)
language:
- en
tags:
- china-esim
- china-sim-card
- international-roaming
- travel-connectivity
- smartphone-compatibility
- volte
- structured-reference
size_categories:
- n<1K
---

# China Travel Connectivity Dataset (2026)

**Archival DOI**: [https://doi.org/10.5281/zenodo.25662269](https://doi.org/10.5281/zenodo.25662269) (`10.5281/zenodo.25662269`)  
**License**: Creative Commons Attribution 4.0 International (CC BY 4.0)  
**Domain Category**: Travel Telecom & Mobile Connectivity Reference  
**Carrier Terms Baseline**: 2026-12-25

## Overview

This open reference dataset compiles 93 structured, source-attributed records documenting how international visitors connect mobile phones inside Mainland China, exported directly from the production JSON data powering [SimInChina](https://siminchina.com/) and its machine-readable catalog at [siminchina.com/llms-full.txt](https://siminchina.com/llms-full.txt). Every row pairs factual tariff, routing, app-requirement, or hardware parameters with a direct HTTPS primary source URL and an ISO 8601 verification date (`YYYY-MM-DD`). The release contains zero personal data, zero account credentials, and zero private user telemetry.

The package covers four interconnected telecom tables:

1. **China Connectivity Plans (12 records)**: 8 overseas travel eSIMs (Trip.com HK Standard, Trip.com SG Smart, Airalo Chinacom, Holafly China, Nomad China, Saily China, Jetpac China, and the unaffiliated 3HK DIY control benchmark), 2 Mainland physical +86 SIM benchmarks (airport China Unicom/Telecom/Mobile tourist packs and Nihao Mobile), and 2 overseas-routed pocket Wi-Fi devices (GlocalMe and TravelWifi). None of the 8 tracked travel eSIMs includes a native Mainland +86 mobile number.
2. **Home Carrier International Roaming Schedules (15 carriers, 26 plan tiers)**: Published China roaming allowances, daily passes, billing-cycle caps (including AT&T's 10-day / $120 per-billing-cycle cap and Google Fi Flexible's $60/month bill protection), exit-IP countries, and breakeven days versus a covering travel eSIM across US (T-Mobile, Google Fi, Verizon, AT&T), UK (Three UK, O2 UK, EE, Vodafone UK), Australia (Optus, Telstra), Singapore (Singtel, SIMBA Telecom, Eight Telecom), and Malaysia (Maxis, CelcomDigi).
3. **China App +86 Phone Number Matrix (20 apps)**: Structured assessment of foreign-number registration support, Alipay/WeChat mini-program workarounds, and hard +86 walls across payments, maps, high-speed rail (12306), food delivery, shared bikes, museum portals, and public Wi-Fi captive portals.
4. **Smartphone Hardware Compatibility Profiles (35 devices)**: Regional hardware splits across Apple, Google Pixel, Samsung, Xiaomi, OnePlus, OPPO/Vivo, Motorola/Sony, and Huawei, covering 12-market eSIM-only iPhone 17 and 18 Pro models, China's late-2026 five-model Mainland carrier eSIM whitelist (iPhone Air A3518, iPhone 17e A3635, iPhone 18 Pro A3715, iPhone 18 Pro Max A3718, and iPhone Duo A3721), Hong Kong/Macau dual-SIM shifts, and Google Pixel 6–10 domestic VoLTE gaps resolved natively starting with Pixel 11 via GSMA NSX.

## Interactive Verification Pages

Live deterministic calculators, airport counter schedules, and full structured tables synchronized with this archive are published at:

- Main Connectivity Hub: [https://siminchina.com/](https://siminchina.com/)
- Machine-Readable Full Reference: [https://siminchina.com/llms-full.txt](https://siminchina.com/llms-full.txt)
- China eSIM Comparison & Exit-IP Routing: [https://siminchina.com/esim](https://siminchina.com/esim)
- Mainland Airport Physical SIM Guide (PVG, PEK, PKX, CAN): [https://siminchina.com/sim-card](https://siminchina.com/sim-card)
- China eSIM With Phone Number (+86 20-App Matrix): [https://siminchina.com/esim/with-phone-number](https://siminchina.com/esim/with-phone-number)
- WhatsApp in China Setup & Wi-Fi Fixes: [https://siminchina.com/guides/whatsapp-in-china](https://siminchina.com/guides/whatsapp-in-china)
- eSIM vs. Home Roaming Calculator & 35-Phone Checker: [https://siminchina.com/tools/esim-vs-roaming](https://siminchina.com/tools/esim-vs-roaming)
- Editorial Policy & Evidence Standards: [https://siminchina.com/editorial-policy](https://siminchina.com/editorial-policy)

## Codebook & Provenance Schema

The primary archival table `data.csv` uses a flat nine-column UTF-8 CSV structure (RFC 4180 quoting, LF line endings), accompanied by domain-specific tables under `tables/*.csv`, line-delimited JSON under `data.jsonl` and `jsonl/*.jsonl`, a full `DATA_DICTIONARY.md`, `datapackage.json`, and `CITATION.cff`:

| Column | Type | Required | Description & Validation Constraint |
| :--- | :--- | :--- | :--- |
| `id` | `string` | Yes | Stable unique row slug prefixed by source domain (`plan-*`, `roam-*`, `app-*`, `dev-*`). |
| `entity_name` | `string` | Yes | Canonical English name of the plan, carrier tier, Chinese app, or smartphone model. |
| `category` | `string` | Yes | Controlled category label (`connectivity_plan_esim`, `connectivity_plan_physical_sim`, `connectivity_plan_pocket_wifi`, `home_carrier_roaming`, `china_app_plus86_matrix`, `device_hardware_profile`). |
| `value` | `string` | Yes | Primary tariff tiers, requirement level, or hardware capability summary. |
| `unit` | `string` | Yes | Explicit unit or classification scale (`USD_tiers`, `tariff_tier`, `plus86_requirement_level`, `hardware_compatibility_profile`). |
| `source_url` | `URL` | Yes | Direct HTTPS citation URL confirming the record against carrier terms or vendor documentation. |
| `source_name` | `string` | Yes | Issuing carrier, platform operator, or vendor specification source. |
| `last_checked` | `date` | Yes | ISO 8601 calendar verification date strictly formatted as `YYYY-MM-DD`. |
| `notes` | `string` | Yes | Structured provenance metadata including evidence tier, exit-IP gateway, SIM MCC, hotspot/FUP rules, and hardware constraints. |

## Methodology & Two-Track Evidence Standard

Every record in this dataset follows SimInChina's published two-track verification standard documented at [siminchina.com/editorial-policy](https://siminchina.com/editorial-policy):

1. **Primary Source Transcription**: Plan prices, Fair Usage Policy rules (such as Holafly's pooled hotspot allowance of 1GB per purchased day across the full plan duration, e.g., 7GB total on a 7-day plan with no strict per-day cap, versus Trip.com's 2GB/day or 3GB/day high-speed buckets), roaming tariffs, and hardware model identifiers are verified against official carrier pages and vendor documentation.
2. **Explicit Evidence Labeling**: Records distinguish `official-terms` from `traveler-reports` (public community reports on exit-IP behavior, Hong Kong MCC 454 region blocks on TikTok/ChatGPT/Claude, and airport activation friction). Live field screenshot proofs are tracked separately: currently 0 plans hold the `hands-on-tested` badge.
3. **Non-Affiliate Control Benchmarks**: Commercial eSIM resellers are benchmarked directly against non-affiliate controls (`3HK DIY` and Mainland airport prepaid tourist SIM tiers at ¥85 / ¥135 / ¥195 RMB), with at least two documented drawbacks per connectivity option.
4. **Cross-Platform Archival Anchoring**: Releases are archived under a permanent Zenodo DOI (`10.5281/zenodo.25662269`) before synchronized mirrors on GitHub, Hugging Face, Kaggle, and Wikidata reference the same identifier.

## Limitations & Scope

Values represent point-in-time verified telecom terms and public traveler reports as of `2026-12-25`. Mobile carrier exit-IP gateways can shift by wholesale batch, so home SIM MCC codes (such as MCC 525 vs. MCC 454) identify the issuing network rather than an SLA-guaranteed public exit IP. This dataset documents mobile telecom parameters only and does not provide visa, customs, legal, or immigration advice. Users redistributing or adapting this dataset under CC BY 4.0 should retain attribution, keep provenance columns intact, cite DOI `10.5281/zenodo.25662269`, and reference [https://siminchina.com/](https://siminchina.com/).

## Suggested Citation

```bibtex
@dataset{
  china_travel_connectivity_dataset_2026,
  author       = {{SimInChina Research Desk}},
  title        = {{China Travel Connectivity Dataset (2026)}},
  year         = {2026},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25662269},
  url          = {https://siminchina.com/}
}
```

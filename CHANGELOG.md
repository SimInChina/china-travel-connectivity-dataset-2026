# Changelog

## [0.1.0] - 2026-12-26

- Exported 93 verified records deterministically from SimInChina production JSON sources (`plans.json`, `roaming-carriers.json`, `china-apps.json`, `devices.json`) into unified `data.csv`, `data.jsonl`, four normalized CSV tables under `tables/`, and four nested JSONL files under `jsonl/`.
- Verified counts: 12 connectivity plans (8 travel eSIMs, 2 Mainland physical +86 SIM cards, and 2 overseas-routed pocket Wi-Fi services), 15 home carriers (26 tariff tiers across US, UK, AU, SG, and MY), 20 China apps in the +86 requirement matrix, and 35 smartphone hardware compatibility profiles.
- Aligned all factual wording with SimInChina baseline `4a3796f` (2026-12-25): Holafly pooled hotspot allowance (1GB per purchased day across full plan duration, e.g., 7GB total on a 7-day plan), AT&T 10-day / $120 per-billing-cycle cap, 8-travel-eSIM catalog count, and conditional traveler-reported app status boundaries.
- Added `DATA_DICTIONARY.md`, Frictionless `datapackage.json`, `CITATION.cff`, `dataset-manifest.json`, static lookup interface `hf-space/index.html`, and `wikidata-item.json`.
- Pending archival Zenodo DOI assignment (`10.5281/zenodo.25662269`) upon Gate 2 release authorization.

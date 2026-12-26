# Data Dictionary — China Travel Connectivity Dataset (2026)

> **Canonical Reference**: [https://siminchina.com/](https://siminchina.com/)  
> **Machine-Readable Mirror**: [https://siminchina.com/llms-full.txt](https://siminchina.com/llms-full.txt)  
> **License**: CC BY 4.0  
> **Carrier Terms Baseline**: 2026-12-25

## 1. File Inventory

| File | Format | Records | Description |
| :--- | :--- | ---: | :--- |
| `data.csv` | CSV (RFC 4180) | 93 | Unified nine-column provenance ledger joining all four tables (`source_url`, `source_name`, `last_checked`). |
| `data.jsonl` | JSON Lines | 93 | Line-delimited JSON mirror of `data.csv`. |
| `tables/plans.csv` | CSV (RFC 4180) | 12 | 12 connectivity plans: 8 travel eSIMs, 2 mainland physical +86 SIMs, and 2 overseas-routed pocket Wi-Fi services. |
| `tables/roaming-carriers.csv` | CSV (RFC 4180) | 26 | 26 roaming tariff tiers across 15 home carriers in US, UK, AU, SG, and MY. |
| `tables/china-apps.csv` | CSV (RFC 4180) | 20 | 20 China travel apps graded by +86 phone number necessity and mini-program bypass availability. |
| `tables/devices.csv` | CSV (RFC 4180) | 35 | 35 smartphone hardware compatibility records covering eSIM hardware, SIM trays, Mainland carrier eSIM whitelists, and VoLTE. |
| `jsonl/*.jsonl` | JSON Lines | 82 | Structured nested source records for `plans`, `roaming-carriers`, `china-apps`, and `devices`. |

## 2. Master Provenance Schema (`data.csv`)

| Column | Type | Required | Constraints & Semantics |
| :--- | :--- | :--- | :--- |
| `id` | string | Yes | Unique lowercase slug prefixed by table (`plan-*`, `roam-*`, `app-*`, `dev-*`). |
| `entity_name` | string | Yes | Canonical English name of the plan, carrier tariff tier, Chinese app, or phone model. |
| `category` | enum | Yes | One of `connectivity_plan_esim`, `connectivity_plan_physical_sim`, `connectivity_plan_pocket_wifi`, `home_carrier_roaming`, `china_app_plus86_matrix`, `device_hardware_profile`. |
| `value` | string | Yes | Primary quantitative tier summary, requirement level, or hardware capability summary. |
| `unit` | string | Yes | Measurement class (`USD_tiers`, `tariff_tier`, `plus86_requirement_level`, `hardware_compatibility_profile`). |
| `source_url` | URL | Yes | Direct HTTPS URL to the carrier product page, app portal, or hardware specification. |
| `source_name` | string | Yes | Publisher or authority backing the record. |
| `last_checked` | date | Yes | ISO 8601 verification date (`YYYY-MM-DD`). |
| `notes` | string | Yes | Structured pipe-delimited provenance fields, evidence tier label, routing caveats, and hotspot/FUP policies. |

## 3. Domain Table Key Enumerations

### 3.1 Connectivity Plans (`tables/plans.csv`, 12 records)

- `category`: `esim` (8 travel eSIMs: Trip.com HK Standard, Trip.com SG Smart, Airalo Chinacom, Holafly China, Nomad China, Saily China, Jetpac China, 3HK DIY control), `physical-sim` (2 mainland +86 benchmarks: Airport Unicom/Telecom/Mobile control and Nihao Mobile), `pocket-wifi` (2 hardware options: GlocalMe and TravelWifi).
- `exit_ip_country`: `HK` (pure Hong Kong exit), `SG` (Singapore exit), `SG+HK-Smart` (dynamic smart or toggleable overseas exit), `CN` (Mainland domestic routing, MCC 460).
- `access_tiktok`, `access_chatgpt`, `access_claude`, `access_whatsapp`: boolean (`true` / `false`) or `partial` for conditional traveler-reported availability.
- `hotspot_fup_spec`: exact published Fair Usage Policy and tethering rules. Notably, Holafly allocates a pooled hotspot allowance of 1GB per purchased day across the full plan duration (for example, 7GB total on a 7-day plan, with no strict per-day cap), whereas Trip.com daily tiers throttle after 2GB/day or 3GB/day high-speed buckets.
- `evidence_tier`: `official-terms` (carrier specifications) or `traveler-reports` (community-reported exit-IP and FUP behavior with explicit forum citations). Zero plans hold the `hands-on-tested` tier in this release.

### 3.2 Home Carrier Roaming Tariffs (`tables/roaming-carriers.csv`, 15 carriers / 26 tiers)

- `country`: `US` (4 carriers), `UK` (4 carriers), `AU` (2 carriers), `SG` (3 carriers), `MY` (2 carriers).
- `breakeven_days_vs_esim`: integer day count, `free-within-cap`, or `never-use-roaming`.
- `cycle_cap_usd`: billing-cycle cap in USD where published (for example, AT&T International Day Pass caps at $120 per billing cycle for 10 billed days; Google Fi Flexible caps single-line data at $60/month).
- Reference FX baseline (2026-12): 1 GBP = 1.31 USD, 1 AUD = 0.65 USD, 1 SGD = 0.775 USD, 1 MYR = 0.242 USD, 1 USD = 6.66 CNY.

### 3.3 China App +86 Matrix (`tables/china-apps.csv`, 20 apps)

- `plus86_need_level`: `not-needed` (4 apps), `optional-workaround` (11 apps), `strongly-recommended` (2 apps: Meituan, Dianping), `hard-required` (3 categories: Public Wi-Fi portals, Mainland Douyin, Public Hospital Registration & Xianyu).
- `standalone_app_foreign_number`: `works`, `unstable`, or `blocked`.
- `mini_program_host_app`: `Alipay`, `WeChat`, `Both`, `Web`, or empty when no bypass exists.

### 3.4 Smartphone Hardware Profiles (`tables/devices.csv`, 35 devices)

- `supports_mainland_carrier_esim`: `true` strictly for China's late-2026 five-model domestic carrier eSIM whitelist (Mainland-sold iPhone Air A3518, iPhone 17e A3635, iPhone 18 Pro A3715, iPhone 18 Pro Max A3718, and iPhone Duo A3721); `false` for all overseas eSIM-only phones.
- `china_volte_status`: `native`, `requires-config`, or `limited-no-ims` (flagging Google Pixel 6–10 domestic VoLTE gaps, resolved natively starting with Pixel 11 via GSMA NSX).
- `risk_level`: `green`, `yellow`, `orange`, or `red`.

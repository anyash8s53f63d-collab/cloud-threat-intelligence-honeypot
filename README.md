# Azure Cloud Honeypot + Microsoft Sentinel — Real-Time Brute-Force Attack Map

> A cloud-native SOC lab that intentionally exposes a Windows VM as a honeypot,
> captures real-world RDP brute-force attempts (Event ID 4625) via Microsoft Sentinel,
> enriches attacker IPs with GeoIP data, and visualizes global attack origins on a live map.

## 🎯 What This Project Does

- Deploys an intentionally vulnerable Windows VM in Azure
- Forwards Windows Security Events (Event ID 4625) to Log Analytics via AMA + DCR
- Uses Microsoft Sentinel + KQL to detect and aggregate brute-force activity
- Enriches IPs with a GeoIP Watchlist and renders an interactive attack map in a Workbook

## 🏗 Architecture

![Architecture](architecture/architecture-diagram.png)

## 📊 What I Captured

> Replace with your own numbers after running the lab.

- **Total failed logins captured:** `[fill in]`
- **Unique attacking IPs:** `[fill in]`
- **Top attacker locations:** `[fill in]`
- **Observation window:** `[fill in]`

![Attack Map](screenshots/03-attack-map-24h.png)

## 🧰 Tech Stack

| Component | Role |
|---|---|
| Azure VM (Windows 10/11) | Honeypot target |
| Azure NSG (Allow Any/Any) | Deliberately exposed attack surface |
| Azure Monitor Agent (AMA) | Log shipping from VM |
| Data Collection Rule (DCR) | Routes SecurityEvent to Log Analytics |
| Log Analytics Workspace | Central log repository |
| Microsoft Sentinel | SIEM — detection, watchlists, workbooks |
| KQL | Query, aggregation, GeoIP correlation |
| GeoIP Watchlist (CSV) | IP → city/country/lat/lon enrichment |
| Sentinel Workbook | Attack map visualization |

## 🚀 Reproduce It

1. Create a Log Analytics Workspace and enable Microsoft Sentinel.
2. Deploy a Windows VM with NSG `Allow Any / Any / Any`.
3. RDP into the VM and disable all Windows Firewall profiles (`wf.msc`).
4. Install AMA and create a DCR for **Windows Security Events**.
5. Verify `SecurityEvent | where EventID == 4625` returns data.
6. Upload a GeoIP CSV as a Sentinel Watchlist named `geoip`.
7. Run the KQL queries in `/kql/` and build a Workbook with a Map visual.

Full step-by-step: [docs/setup-guide.md](docs/setup-guide.md)

## 📁 KQL Queries

All queries are in `/kql/`. Key ones:

- `03-bruteforce-detection-5min.kql` — detects >20 failures/IP in 5 min
- `04-geoip-enriched-attack-map.kql` — joins 4625 events with GeoIP watchlist for map rendering

## ⚠️ Cost & Safety Notes

- Azure free trial includes $200 credit; Sentinel free trial covers first **10 GB/day for 31 days**.
- This lab intentionally exposes a VM to the internet. **Do not** use real credentials on the honeypot.
- Delete the resource group when done to stop billing.

## 📝 Lessons Learned

- An exposed RDP endpoint attracts brute-force traffic **within minutes**, not days.
- Event ID 4625 is low-noise and sufficient for high-confidence brute-force detection.
- GeoIP Watchlist + `evaluate ipv4_lookup` is a clean, native way to enrich logs without external pipelines.
- A Workbook Map turns raw logs into a compelling SOC artifact that is easy to communicate.

  Final Checklist Before Publishing
□ Replace all [fill in] placeholders in the README with your real data  done__26-dec-2026
□ Upload the architecture diagram and attack map screenshots
□ Run KQL queries in Sentinel and save them as .kql files
□ Include clear cost warnings and resource cleanup steps
□ Do not leak real credentials, subscription IDs, tenant IDs, or public IPs unless intended
□ Add a LICENSE, MIT is fine

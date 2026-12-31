<p align="center"><img src="assets/banner.svg" width="100%" alt="Malaysia: 2,133 API endpoints for AI agents. agentpopulation.com."></p>

# Malaysia API endpoints

**2,133 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 30 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Malaysia_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 2,133.

Selection rule: rows where `country` is `MY` (the country code of the host, or the region the ArcGIS Online organisation gives for itself).

## What "passed" means

Between 2026-12-17 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Malaysia_API_Endpoints_AgentPopulation_part01.csv.gz` | 2,133 |
| `data/Malaysia_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Malaysia_API_Services_AgentPopulation.csv` | 30 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| Universiti Kebangsaan Malaysia (ArcGIS Online) | services3.arcgis.com | 546 |
| Perbadanan Pengangkutan Awam Johor (ArcGIS Online) | services3.arcgis.com | 502 |
| OneMAP MBIP (ArcGIS Online) | services6.arcgis.com | 300 |
| Esri Malaysia Technology & Solution Enablement (ArcGIS Online) | services7.arcgis.com | 94 |
| Esri Malaysia for Local Government (ArcGIS Online) | services6.arcgis.com | 74 |
| Esri Malaysia Delivery Team (ArcGIS Online) | services7.arcgis.com | 74 |
| Borneo Map Works (ArcGIS Online) | services3.arcgis.com | 71 |
| Cartinuum (ArcGIS Online) | services9.arcgis.com | 71 |
| GIS MySpatial (ArcGIS Online) | services8.arcgis.com | 53 |
| Sarawak Information Systems Sdn Bhd (ArcGIS Online) | services9.arcgis.com | 51 |

## Examples

- [Hot Spots LAMP](https://services3.arcgis.com/Pm8D5pANQ4gpdLsD/arcgis/rest/services/Hot%20Spots%20LAMP/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Universiti Kebangsaan Malaysia (ArcGIS Online) · 2026-12-17
- [Perpustakaan](https://services3.arcgis.com/Pm8D5pANQ4gpdLsD/arcgis/rest/services/Peta_Kampus_30112018/FeatureServer/23/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Universiti Kebangsaan Malaysia (ArcGIS Online) · 2026-12-17
- [PL excel Geocoded](https://services1.arcgis.com/nVWwjvpMI42bNRMF/arcgis/rest/services/CDP_III/FeatureServer/1/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Iskandar Regional Development Authority (ArcGIS Online) · 2026-12-19
- [MasalahParking1](https://services6.arcgis.com/8GJqUgU0VtLv244p/arcgis/rest/services/mapanalisis_WFL1/FeatureServer/3/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · OneMAP MBIP (ArcGIS Online) · 2026-12-20
- [Hentian Bas JB](https://services3.arcgis.com/p0R4G7LGOO116HSt/arcgis/rest/services/Pelan_Penyuraian_Trafik_Pusat_Bandar_Johor_Bahru__Update_3__WFL1/FeatureServer/75/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Perbadanan Pengangkutan Awam Johor (ArcGIS Online) · 2026-12-20

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 2,133.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).

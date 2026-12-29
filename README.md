<p align="center"><img src="assets/banner.svg" width="100%" alt="Iraq: 8 API endpoints for AI agents. agentpopulation.com."></p>

# Iraq API endpoints

**8 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 3 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Iraq_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 8 rows; the `part` files hold all 8.

Selection rule: rows where `country` is `IQ` (the country code of the host, or the region the ArcGIS Online organisation gives for itself).

## What "passed" means

Between 2026-12-17 and 2026-12-19 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Iraq_API_Endpoints_AgentPopulation_part01.csv.gz` | 8 |
| `data/Iraq_API_Endpoints_AgentPopulation_Sample.csv` | 8 |
| `data/Iraq_API_Services_AgentPopulation.csv` | 3 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| Atlas IT (ArcGIS Online) | services-ap1.arcgis.com | 4 |
| Dutch Light (ArcGIS Online) | services-ap1.arcgis.com | 3 |
| Waterkeepers Iraq Organization (ArcGIS Online) | services6.arcgis.com | 1 |

## Examples

- [الاقضية](https://services-ap1.arcgis.com/lzJXarb8Bt5WNxEA/arcgis/rest/services/%D8%A7%D9%84%D8%A7%D9%82%D8%B6%D9%8A%D8%A9/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Atlas IT (ArcGIS Online) · 2026-12-17
- [مساركيبل ضوئي كلي](https://services-ap1.arcgis.com/lzJXarb8Bt5WNxEA/arcgis/rest/services/Najaf_project_WFL1/FeatureServer/2/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Atlas IT (ArcGIS Online) · 2026-12-17
- [هاندهول كلي](https://services-ap1.arcgis.com/lzJXarb8Bt5WNxEA/arcgis/rest/services/Najaf_project_WFL1/FeatureServer/1/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Atlas IT (ArcGIS Online) · 2026-12-17
- [مرحلة اولى](https://services-ap1.arcgis.com/lzJXarb8Bt5WNxEA/arcgis/rest/services/Najaf_project_WFL1/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Atlas IT (ArcGIS Online) · 2026-12-17
- [Tanjero River Threat Assessment 2022](https://services6.arcgis.com/4qa5kqM2us2YcMeE/arcgis/rest/services/Tanjero_River_Threat_Assessment_2022/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Waterkeepers Iraq Organization (ArcGIS Online) · 2026-12-17

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 8.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).

# Venezuela Administrative Divisions / Venezuela



## Overview

| Item | Details |
|------|---------|
| State | 24 |
| Municipality | 335 |
| Parish | 1,134 |
| Coordinates | ✅ Included (all levels) |
| Formats | JSON, NDJSON, CSV |
| License | CC-BY-4.0 |
| Last Updated | 2026-06-28 |
| Website | [openadmindata.org/ve](https://openadmindata.org/ve/) |
| API | [openadmindata.org/api/ve](https://openadmindata.org/api/ve/) |

## Browse by State

| # | State | Municipalitys | Parishs | Link |
|---|----|----|----|------|
| 1 | Amazonas | 7 | 22 | [Browse](divisions/amazonas-ve02/) |
| 2 | Anzoátegui (Anzoategui) | 21 | 56 | [Browse](divisions/anzoategui-ve03/) |
| 3 | Apure | 7 | 26 | [Browse](divisions/apure-ve04/) |
| 4 | Aragua | 18 | 50 | [Browse](divisions/aragua-ve05/) |
| 5 | Barinas | 12 | 54 | [Browse](divisions/barinas-ve06/) |
| 6 | Bolívar (Bolivar) | 11 | 47 | [Browse](divisions/bolivar-ve07/) |
| 7 | Carabobo | 14 | 38 | [Browse](divisions/carabobo-ve08/) |
| 8 | Cojedes | 9 | 15 | [Browse](divisions/cojedes-ve09/) |
| 9 | Delta Amacuro | 4 | 21 | [Browse](divisions/delta-amacuro-ve10/) |
| 10 | Distrito Capital | 1 | 22 | [Browse](divisions/distrito-capital-ve01/) |
| 11 | Falcón (Falcon) | 25 | 83 | [Browse](divisions/falcon-ve11/) |
| 12 | Guárico (Guarico) | 15 | 39 | [Browse](divisions/guarico-ve12/) |
| 13 | La Guaira | 1 | 11 | [Browse](divisions/la-guaira-ve24/) |
| 14 | Lara | 9 | 57 | [Browse](divisions/lara-ve13/) |
| 15 | Mérida (Merida) | 23 | 85 | [Browse](divisions/merida-ve14/) |
| 16 | Miranda | 21 | 55 | [Browse](divisions/miranda-ve15/) |
| 17 | Monagas | 13 | 44 | [Browse](divisions/monagas-ve16/) |
| 18 | Nueva Esparta | 11 | 22 | [Browse](divisions/nueva-esparta-ve17/) |
| 19 | Portuguesa | 14 | 41 | [Browse](divisions/portuguesa-ve18/) |
| 20 | Sucre | 15 | 57 | [Browse](divisions/sucre-ve19/) |
| 21 | Táchira (Tachira) | 29 | 66 | [Browse](divisions/tachira-ve20/) |
| 22 | Trujillo | 20 | 93 | [Browse](divisions/trujillo-ve21/) |
| 23 | Yaracuy | 14 | 21 | [Browse](divisions/yaracuy-ve22/) |
| 24 | Zulia | 21 | 109 | [Browse](divisions/zulia-ve23/) |

## Data Files

| File | Format | Description |
|------|--------|-------------|
| [all-state.json](data/all-state.json) | JSON | All 24 state records |
| [all-municipality.json](data/all-municipality.json) | JSON | All 335 municipality records |
| [all-parish.json](data/all-parish.json) | JSON | All 1,134 parish records |
| [all-flat.json](data/all-flat.json) | JSON | Levels 1-2 flat array |
| [all-flat.ndjson](data/all-flat.ndjson) | NDJSON | Streaming format |
| [all-flat.csv](data/all-flat.csv) | CSV | Spreadsheet format |
| [hierarchy.json](data/hierarchy.json) | JSON | Nested tree |
| [schema.json](data/schema.json) | JSON Schema | Data schema |

## Quick Start

### Python

```python
import json

with open("data/all-state.json", "r", encoding="utf-8") as f:
    data = json.load(f)

for r in data:
    print(f"{r['name']['local']} ({r['name']['en']}) — {r['children_count']['municipality']} municipalitys")
```

### JavaScript

```javascript
import { readFileSync } from "fs";

const data = JSON.parse(readFileSync("data/all-state.json", "utf-8"));
console.log(`Total: ${data.length} states`);
```

## Schema

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `level` | integer | 1=state, 2=municipality, 3=parish |
| `level_name` | object | Level label (local + English) |
| `name.local` | string | Name in local script |
| `name.en` | string | English name |
| `name.slug` | string | URL-safe slug |
| `parent` | object/null | Parent division reference |
| `ancestors` | array | Full ancestor chain |
| `children_count` | object | Count of children per level |
| `zip_codes` | array | Postal codes (where available) |
| `geo.lat` | string | Latitude (WGS84) |
| `geo.lon` | string | Longitude (WGS84) |

Full schema: [data/schema.json](data/schema.json)

## Hierarchy Browse

```
divisions/{state-slug}/
divisions/{state-slug}/{municipality-slug}/
```

Parishs are listed inline in each municipality's README.

## AI Integration

- [llms.txt](docs/llms.txt) — Quick reference for AI agents
- [llms-full.txt](docs/llms-full.txt) — Summary with per-state links
- [Per-state data](docs/llms-full/) — Full data by state

## Citation

```
Venezuela Administrative Divisions Dataset (CC-BY-4.0)
URL: https://github.com/open-admin-data/venezuela-administrative-divisions
```

See [CITATION.cff](CITATION.cff) for machine-readable citation.

## License

- **Data**: [CC-BY-4.0](LICENSE)

## Related

- [Open Admin Data](https://openadmindata.org) — Browse, search and explore administrative divisions for every country
- [open-admin-data](https://github.com/open-admin-data) — GitHub organization with all country repos
- [ListBase](https://www.listbase.org) — Structured reference data for every country

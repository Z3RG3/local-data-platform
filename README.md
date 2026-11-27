# Local Data Platform (`local-data-platform`)

A lean, self-hosted analytics engineering stack built on the philosophy that you don't need big data or expensive cloud warehouses to make data-driven decisions.   [?](https://northgraindata.com/blog/you-dont-need-big-data-to-make-data-driven-decisions)

## Stack
* **Orchestration:** [Dagster](https://dagster.io/)
* **Ingestion:** [dltHub](https://dlthub.com/)
* **Storage:** Self-hosted [ClickHouse](https://clickhouse.com/)
* **Transformation:** [dbt](https://www.getdbt.com/) (`dbt-clickhouse`)

---

## Core Business Questions
This pipeline joins siloed personal/operational data sources to answer two concrete decisions:
1. **Distribution-to-Depth ROI:** Do short-form social posts drive measurable spikes in long-form article reads within 24–72 hours, and which formats yield the best return per hour invested?
2. **True Project Profitability:** When joining contract revenue, direct expenses, and logged hours, what is the true net hourly rate per project?

---

## Repository Structure

```text
local-data-platform/
├── docker-compose.yml              # ClickHouse + Dagster webserver/daemon
├── pyproject.toml                  # dlt, dagster, dagster-dbt, dbt-clickhouse
├── data/                           # Local seed CSV/JSON files
│   ├── social_posts.json
│   ├── article_stats.csv
│   └── project_logs.csv
├── ingestion/                      # dltHub pipelines
│   ├── pipeline_content.py
│   └── pipeline_projects.py
├── dbt_project/                    # dbt-clickhouse transformations
│   ├── profiles.yml
│   ├── dbt_project.yml
│   └── models/
│       ├── staging/
│       └── marts/
└── orchestration/                  # Dagster software-defined assets
    ├── __init__.py
    └── assets.py
```

---

## Implementation Roadmap

### Phase 1: Self-Hosted ClickHouse Foundation
- [ ] Spin up ClickHouse locally using `docker-compose.yml` and verify HTTP (`8123`) and native (`9000`) connectivity.
- [ ] Explore columnar storage concepts: table engines (`MergeTree`, `ReplacingMergeTree`) and choosing composite `ORDER BY` sort keys based on query filter patterns.
- [ ] *(Optional)* Replicate the Docker setup on a low-cost VPS (2 vCPU / 4 GB RAM) to practice remote deployment.

### Phase 2: Ingestion with `dltHub`
- [ ] Build Python-native `dlt.source` and `dlt.resource` pipelines reading local seed files (`data/`).
- [ ] Configure `dlt` secrets/credentials to load directly into the ClickHouse `raw_ops` database.
- [ ] Implement incremental loading cursors and test `replace` vs. `merge` write dispositions.
- [ ] Swap local seed files for real APIs or exports (e.g., RSS feeds, newsletter stats, or time-tracking CSVs).

### Phase 3: Transformations with `dbt-clickhouse`
- [ ] Initialize `dbt_project` with `dbt-clickhouse` and configure `profiles.yml`.
- [ ] Build **Staging models (`stg_*`)** to cast timestamps, standardize currencies/metrics, and deduplicate raw `dlt` loads.
- [ ] Build **Mart models (`fct_*` / `dim_*`)**:
  - `mart_content_attribution`: Join social post timestamps with downstream article reads inside a 48-hour window.
  - `mart_project_profitability`: Aggregate revenue, direct expenses, and logged hours into net hourly rates.
- [ ] Add `dbt test` quality gates (`unique`, `not_null`, and custom SQL tests for negative hours or future dates).

### Phase 4: Orchestration with `Dagster`
- [ ] Wrap `dltHub` ingestion functions as Dagster `@asset` definitions.
- [ ] Integrate `dbt` models into the same asset graph using `dagster-dbt` (`@dbt_assets`).
- [ ] Verify end-to-end lineage in the Dagster UI (`raw` $\rightarrow$ `staging` $\rightarrow$ `marts`).
- [ ] Configure a daily `ScheduleDefinition` and asset freshness/quality checks.

### Phase 5: Decision Review & Iteration
- [ ] Query the `marts` tables in ClickHouse to answer the two core questions.
- [ ] Document one real workflow, pricing, or publishing change made from the findings.
- [ ] Add a third data source (e.g., newsletter signups or tool spend) only when a new decision requires it.

---

## Quickstart

```bash
# 1. Start ClickHouse and Dagster
docker compose up -d --build

# 2. Run initial dltHub ingestion manually (optional)
python ingestion/pipeline_projects.py

# 3. Open Dagster UI to materialize assets
open http://localhost:3000
```

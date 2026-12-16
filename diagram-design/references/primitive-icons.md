# Icons (primitive)

A monochrome icon library for IT/cloud diagrams: 87 icons, each displayed at 24×24 and using `currentColor` so it inherits ink from its parent SVG and adapts to the editorial skin or any user-onboarded brand palette. This file is the index; the copyable `<svg>` snippets live in the detail files listed at the end, grouped so a session opens only the set it needs.

## Usage

Find the icon by name in the index below, open the detail file named for its group with `muse.read`, and copy the fenced `<svg>` snippet under its `### name` heading into your diagram. Default size is 24×24; wrap in `<g transform="translate(x,y) scale(s)">` to position and resize. Set `color`, `fill`, or `stroke` on the parent group/SVG to control color.

Generic icons are stroked (1.5px, hairline, like the rest of the skill) and most brand marks are filled silhouettes; don't mix the two styles in the same diagram unnecessarily. Stroked exceptions among the brand/language/file icons: `docker`, `terraform`, `aws`, `azure`, `github`, `active-directory`, `sql`, `excel`, `csv`, `txt`.

Two rendering exceptions to the monochrome 24×24 rule: `dagster` contains a white (`#fff`) detail path, and `hop` carries editor metadata with a white page color. Ten icons have non-24 viewBoxes at 24×24 display size — square ones (`redis`, `mysql`, `starrocks` at 100×100; `dagster` at 483×483; `spss`, `stata`, `rstudio` at 128×128) scale normally, but `hop` (tall), `pentaho`, and `sas` (both wide wordmarks) letterbox inside the square, so don't assume a square footprint for those three.

## Compute

Snippets: `primitive-icons-generic-core.md`.

- `laptop` — User laptop or workstation.
- `phone` — Mobile phone or tablet client.
- `desktop` — Desktop computer.
- `server` — Physical server or VM host.
- `container` — Container image or running instance.
- `vm` — Virtual machine.

## People

Snippets: `primitive-icons-generic-core.md`.

- `user` — End user or single actor.
- `users` — Group / cohort / team.
- `admin` — Privileged user / admin.
- `robot` — Bot, agent, or automated process.

## Network

Snippets: `primitive-icons-generic-core.md`.

- `cloud` — Cloud provider or boundary.
- `internet` — Public internet.
- `cdn` — CDN or edge cache.
- `firewall` — Firewall or perimeter control.
- `vpn` — VPN or encrypted tunnel.
- `load-balancer` — Load balancer / traffic split.
- `gateway` — API gateway or ingress door.
- `dns` — DNS / name resolution.

## Data

Snippets: `primitive-icons-generic-core.md`.

- `database` — Relational or document database.
- `file` — Generic file.
- `log` — Log file / event stream.
- `queue` — Message queue / FIFO.
- `cache` — Cache layer.
- `bucket` — Object storage / S3 bucket.
- `backup` — Backup or snapshot.
- `search` — Search index / query.

## Kubernetes

Generic glyphs, not the filled Kubernetes brand mark. Snippets: `primitive-icons-generic-ops.md`.

- `pod` — Pod (smallest deployable unit).
- `node` — Cluster node.
- `service` — K8s service / virtual endpoint.
- `deployment` — Deployment rollout.
- `ingress` — Ingress controller / route in.
- `volume` — Persistent volume.

## Action

Snippets: `primitive-icons-generic-ops.md`.

- `api` — API surface / endpoint.
- `request` — Outbound request.
- `response` — Inbound response.
- `sync` — Sync / reconcile loop.
- `lock` — Locked / authenticated.
- `key` — Key / secret.
- `alert` — Warning / paged alert.

## DevOps

Snippets: `primitive-icons-generic-ops.md`.

- `git-branch` — Branch / fork point.
- `terminal` — Shell / CLI.
- `pipeline` — CI/CD pipeline.
- `bug` — Bug / defect.
- `monitoring` — Metrics / observability.
- `test` — Test / experiment.

## Brand — platforms and infrastructure

Snippets: `primitive-icons-brand-platforms.md`.

- `docker` — Docker engine / image.
- `terraform` — Terraform IaC.
- `aws` — Amazon Web Services.
- `azure` — Microsoft Azure.
- `github` — GitHub.
- `kubernetes` — Kubernetes.
- `gcp` — Google Cloud.
- `postgres` — PostgreSQL.
- `redis` — Redis.
- `nginx` — Nginx.
- `gitea` — Gitea self-hosted git.
- `keycloak` — Keycloak identity / SSO.
- `active-directory` — Active Directory / LDAP identity directory.
- `minio` — MinIO S3-compatible object storage.

## Brand — data stores

Snippets: `primitive-icons-brand-databases.md` (`mysql`, `oracle`, `sqlserver`, `sqlite`) and `primitive-icons-brand-warehouses.md` (`hive`, `starrocks`).

- `mysql` — MySQL.
- `oracle` — Oracle Database.
- `sqlserver` — Microsoft SQL Server.
- `sqlite` — SQLite embedded database.
- `hive` — Apache Hive data warehouse.
- `starrocks` — StarRocks MPP analytical DB.

## Data stack — orchestration and ETL

Snippets: `primitive-icons-data-stack-orchestration.md`.

- `nifi` — Apache NiFi data flow.
- `airflow` — Apache Airflow scheduler / DAG runner.
- `hop` — Apache Hop data orchestration / ETL.
- `pentaho` — Pentaho PDI (Kettle) ETL & data integration.
- `dagster` — Dagster data orchestration platform.

## Data stack — query, BI, and notebooks

Snippets: `primitive-icons-data-stack-analytics.md`.

- `trino` — Trino distributed SQL query engine.
- `superset` — Apache Superset BI / dashboards.
- `redash` — Redash open-source BI & dashboards.
- `tableau` — Tableau data visualization.
- `powerbi` — Microsoft Power BI.
- `jupyter` — Jupyter / JupyterLab notebooks.

## Language

Snippets: `primitive-icons-language-stats-files.md`.

- `python` — Python.
- `r` — R statistical language.
- `sql` — SQL / generic relational query.

## Statistical tools

Snippets: `primitive-icons-language-stats-files.md`.

- `spss` — IBM SPSS Statistics.
- `sas` — SAS analytics platform.
- `stata` — Stata statistical software.
- `rstudio` — RStudio / Posit IDE for R and Python.
- `qgis` — QGIS open-source GIS platform.

## File formats

Snippets: `primitive-icons-language-stats-files.md`.

- `excel` — Microsoft Excel spreadsheet.
- `csv` — Comma-separated values file.
- `txt` — Plain text file.

## License attribution

Each snippet's detail-file entry carries its own source line (library, upstream icon id, license). The libraries are:

- **Tabler Icons** — MIT — https://github.com/tabler/tabler-icons
- **Simple Icons** — CC0 — https://github.com/simple-icons/simple-icons
- **Devicon** — MIT — https://github.com/devicons/devicon
- **log-z/logos** — MIT — https://github.com/log-z/logos

Those four libraries' licenses permit redistribution, including in this repository's MIT-licensed source. Five icons are direct fetches with no verified license — `hop`, `pentaho`, `dagster`, `sas`, and `stata` — so verify the license before using any of them; their source lines name the fetch origin. Brand logos retain their respective trademarks; this set is for documentation and illustrative use only.

## Detail Files

All in `~/workspace/custom-skills/diagram-design/references/`, beside this file. Open the one holding the icon you need with `muse.read`; each entry keeps the icon's description, verbatim `<svg>` snippet, and source line.

- `~/workspace/custom-skills/diagram-design/references/primitive-icons-generic-core.md` — Compute, People, Network, and Data snippets (26 stroked Tabler icons). Open for laptops/servers/containers, actors, cloud/network, and generic data glyphs.
- `~/workspace/custom-skills/diagram-design/references/primitive-icons-generic-ops.md` — Kubernetes, Action, and DevOps snippets (19 stroked Tabler icons). Open for pods/nodes/ingress, API/request/lock/alert, and git/terminal/pipeline glyphs.
- `~/workspace/custom-skills/diagram-design/references/primitive-icons-brand-platforms.md` — Brand snippets for Docker through MinIO (14 icons). Open for cloud, container, identity, and infrastructure brand marks.
- `~/workspace/custom-skills/diagram-design/references/primitive-icons-brand-databases.md` — Brand snippets for MySQL, Oracle, SQL Server, and SQLite (4 icons). Open for database brand marks.
- `~/workspace/custom-skills/diagram-design/references/primitive-icons-brand-warehouses.md` — Brand snippets for Hive and StarRocks (2 icons). Open for data-warehouse brand marks.
- `~/workspace/custom-skills/diagram-design/references/primitive-icons-data-stack-orchestration.md` — NiFi, Airflow, Hop, Pentaho, and Dagster snippets (5 icons). Open for ETL/orchestration marks; note the unverified licenses for Hop, Pentaho, and Dagster.
- `~/workspace/custom-skills/diagram-design/references/primitive-icons-data-stack-analytics.md` — Trino, Superset, Redash, Tableau, Power BI, and Jupyter snippets (6 icons). Open for query, BI, and notebook marks.
- `~/workspace/custom-skills/diagram-design/references/primitive-icons-language-stats-files.md` — Language, Statistical tools, and File formats snippets (11 icons). Open for Python/R/SQL, SPSS/SAS/Stata/RStudio/QGIS, and Excel/CSV/TXT marks; note the unverified licenses for SAS and Stata.

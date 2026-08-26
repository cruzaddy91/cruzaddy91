<!-- readme-normalize: workspace-template public-v1 -->
<!--
  PUBLIC PROFILE README. This file renders at github.com/cruzaddy91 for anyone,
  logged out, with no access to ~/Workspace.

  Three rules follow from that, and the v1 workspace shell broke all three:

  1. NO relative links. `../../automation/...` resolves on this machine and 404s
     on GitHub. Every link here is absolute.
  2. NO collapsed <details>. The previous version hid the entire professional
     summary behind a disclosure triangle labelled "Prior README content".
  3. NO internal scaffolding. Audience/Goal/Owner tables, lint checklists, and
     workspace-canon reference tables are for repos inside the umbrella, not for
     the first thing a recruiter reads.

  Do not run normalize_readmes.py against this file.
-->

# Addy Cruz

**Software Engineer | Platform Engineer | SRE-minded**

Sole platform engineer and primary on-call contact for a production Azure Synapse environment:
38 pipelines, 23 datasets, 8 triggers, 130+ SQL serving objects, 100+ operational scripts.
Daily work spans observability across partial-ownership SaaS systems (Business Central, vendor
connectors, partner reporting), incident response, change controls, and AI-assisted operational
tooling with Claude Code and agentic workflows.

Before engineering: six years in USAF Security Forces at Minot AFB, ending as a Tactical
Response Force flight chief; then professional aviation, including flight instruction; then a
Clean Room IV pharmacy technician role in a regulated healthcare environment. Operations rigor
plus software is the thread that runs through everything I build.

**Currently** open to Software Engineering, Cloud Engineering, Platform Engineering, Site
Reliability Engineering and DevOps, and Data Engineering roles. What they have in common is the
part I actually want, which is owning a system end to end rather than a slice of one.
Relocating to Boise, Idaho. Open to remote nationally.

**Education.** B.S. Computer Science with a Data Science minor, Westminster University, 2026.
B.S. Professional Flight and B.S. Aviation Management, Purdue University, 2020.

## What I build

- **[operational-health-dashboards](https://github.com/cruzaddy91/operational-health-dashboards)**
  Runnable Prometheus and Grafana reference for health visibility over partial-ownership SaaS
  portfolios. Python emitter with fault injection, version-controlled alert rules and dashboard
  JSON, one-command Docker Compose demo. *Python, Prometheus, Grafana, Docker.*
- **[azure-bc-pbi-cli-patterns](https://github.com/cruzaddy91/azure-bc-pbi-cli-patterns)**
  Bash, Azure CLI, and raw REST patterns for driving Azure, Business Central, and Power BI from
  the terminal. Service-principal auth, recorded mocks for clone-and-try, smoke tests.
  *Bash, Azure CLI, REST.*
- **[release-validation-toolkit](https://github.com/cruzaddy91/release-validation-toolkit)**
  Python package for release readiness: artifact diff, environment comparison, row-count and
  schema parity checks. Tested and CI-gated. *Python, pytest, GitHub Actions.*
- **[career-pipeline-api](https://github.com/cruzaddy91/career-pipeline-api)**
  FastAPI service over Postgres that tracks a job-application pipeline and ingests USAJOBS
  postings. Alembic migrations, `src/` layout, and every local choice documented against its
  AWS analog. *Python, FastAPI, PostgreSQL, Alembic.*
- **[cloud-data-integration-patterns](https://github.com/cruzaddy91/cloud-data-integration-patterns)**
  Runnable reference for source-to-target integration with third-party SaaS and ERP systems:
  staging, reporting contracts, validation SQL, reconciliation. *Python, SQL, Docker.*
- **[EnableCV-public](https://github.com/cruzaddy91/EnableCV-public)**
  Public-safe portfolio derived from production data platform work: reporting validation,
  release-readiness checks, runbook automation, SQL serving contracts.
- **[sql-mpp-performance-patterns](https://github.com/cruzaddy91/sql-mpp-performance-patterns)**
  Performance patterns for distributed SQL: distribution strategy, indexing, columnstore,
  execution-plan walkthroughs. *SQL, PostgreSQL, Docker.*
- **[backorder-prediction-capstone](https://github.com/cruzaddy91/backorder-prediction-capstone)**
  End-to-end ETL and classification pipeline on a public SAP dataset. Leakage-safe order-time
  features, temporal holdout validation, logistic regression against LightGBM, ROC-AUC 0.85.
  *Python, scikit-learn, LightGBM.*

## Stack I work in daily

**Cloud and SRE.** Azure Synapse, Data Factory, ADLS, Dedicated SQL Pool (MPP), Azure Monitor,
Log Analytics, Bicep, Prometheus, Grafana.

**SaaS and integrations.** Business Central, Power BI, REST APIs, OAuth 2.0 service-principal
auth.

**Languages and tooling.** Python, SQL (T-SQL and MPP-aware), Bash, Git, GitHub Actions, Docker,
pytest, ruff, Claude Code, agentic AI workflows.

## Open to

Software Engineering, Cloud Engineering, Platform Engineering, Site Reliability Engineering and
DevOps, and Data Engineering, including roles posted as Software Development Engineer.
Backend-weighted rather than frontend-only, but the discipline label matters less to me than
whether I own the thing end to end.

Relocating to Boise, Idaho. Open to remote nationally, and to on-site in Idaho, Washington, or
Utah.

## Contact

- Portfolio: [addycportfolio.netlify.app](https://addycportfolio.netlify.app)
- LinkedIn: [linkedin.com/in/cruzadam91](https://www.linkedin.com/in/cruzadam91)
- Email: <adam.cruz.cloud@gmail.com>

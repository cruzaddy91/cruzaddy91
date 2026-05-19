# Addy Cruz

<p align="center">
  <a href="../../automation/workspace-standards/README.md"><img src="https://img.shields.io/badge/docs-workspace--standards-0369a1?style=flat-square" alt="Workspace standards" /></a>
  <a href="../../automation/templates/github-markdown/DOCUMENT_TEMPLATE.md"><img src="https://img.shields.io/badge/format-DOCUMENT__TEMPLATE-555555?style=flat-square" alt="Document template" /></a>
</p>

<p align="center"><strong>README</strong> · <code>portfolio/cruzaddy91/README.md</code></p>

---

## Contents

| Section | Purpose |
| :-- | :-- |
| [Overview](#overview) | Audience, goal, and scope |
| [Workflow](#workflow) | Procedures and checklists |
| [Deep dive](#deep-dive) | Prior README text preserved below |
| [Architecture](#architecture) | Context diagram |
| [References](#references) | Links to workspace canon |

---

## Overview

| Field | Value |
| :-- | :-- |
| **Audience** | Readers navigating this repository area |
| **Goal** | Document layout, behavior, or pointers for this folder |
| **Owner** | Repository maintainer |

> [!NOTE]
> This file follows the workspace README shell. Edit **Overview** and **Workflow** above the preserved block, or revise content inside **Deep dive**.

---

## Workflow

- [ ] After substantive edits, confirm the **Deep dive** preserved section still matches reality.
- [ ] Run `~/Workspace/automation/ssvc/validate.sh` when changing Markdown under umbrella default lint paths.

---

## Deep dive

<details>
<summary><strong>Prior README content (preserved)</strong></summary>

### Professional Software Engineer | Platform Engineer | SRE-minded

Sole platform engineer and primary on-call contact for a production Azure Synapse environment: 38 pipelines, 23 datasets, 8 triggers, 130+ SQL serving objects, 100+ operational scripts. Daily work spans observability across partial-ownership SaaS systems (Business Central, vendor connectors, partner reporting), incident response, change controls, and AI-assisted operational tooling (Claude Code, agentic workflows).

Prior to engineering: four years in USAF Security Forces at Minot AFB as a Tactical Response Force flight chief, then a Clean Room IV pharmacy technician role in a regulated healthcare environment. Operations rigor plus software is the thread that runs through everything I build.

**Currently:** building toward a Site Reliability Engineering / Platform Engineering role. Actively interviewing in Salt Lake City, hybrid, and remote.

**Education:** B.S. Computer Science with Data Science minor, Westminster University (Expected May 2026). B.S. Aviation Management, Purdue University, 2020.

### What I build

- **[operational-health-dashboards](https://github.com/cruzaddy91/operational-health-dashboards)** — Runnable Prometheus + Grafana reference for health visibility over partial-ownership SaaS portfolios. Python emitter with fault injection, version-controlled alert rules and dashboard JSON, one-command Docker Compose demo. _Python, Prometheus, Grafana, Docker._
- **[azure-bc-pbi-cli-patterns](https://github.com/cruzaddy91/azure-bc-pbi-cli-patterns)** — Bash, Azure CLI, and raw REST patterns for driving Azure, Business Central, and Power BI from the terminal. Service-principal auth, recorded mocks for clone-and-try, smoke tests. _Bash, Azure CLI, REST._
- **[release-validation-toolkit](https://github.com/cruzaddy91/release-validation-toolkit)** — Python package for release readiness: artifact diff, environment comparison, row-count and schema parity checks. Tested, CI-gated. _Python, pytest, GitHub Actions._
- **[cloud-data-integration-patterns](https://github.com/cruzaddy91/cloud-data-integration-patterns)** — Runnable reference for source-to-target integration with third-party SaaS / ERP systems: staging, reporting contracts, validation SQL, reconciliation. _Python, SQL, Docker._
- **[EnableCV-public](https://github.com/cruzaddy91/EnableCV-public)** — Public-safe portfolio derived from production data platform work: reporting validation, release-readiness checks, runbook automation, SQL serving contracts.
- **[sql-mpp-performance-patterns](https://github.com/cruzaddy91/sql-mpp-performance-patterns)** — Performance patterns for distributed SQL: distribution strategy, indexing, columnstore, execution-plan walkthroughs. _SQL, PostgreSQL, Docker._
- **[backorder-prediction-capstone](https://github.com/cruzaddy91/backorder-prediction-capstone)** — End-to-end ETL and classification pipeline on a public SAP dataset. Leakage-safe order-time features, temporal holdout validation, logistic regression vs LightGBM, ROC-AUC 0.85. _Python, scikit-learn, LightGBM._

### Stack I work in daily

**Cloud & SRE:** Azure Synapse, Data Factory, ADLS, Dedicated SQL Pool (MPP), Azure Monitor, Log Analytics, Bicep, Prometheus, Grafana
**SaaS & Integrations:** Business Central, Power BI, REST APIs, OAuth 2.0 service-principal auth
**Languages & Tooling:** Python, SQL (T-SQL, MPP-aware), Bash, Git, GitHub Actions, Docker, pytest, ruff, Claude Code, agentic AI workflows

### Open to

Site Reliability Engineering, Platform Engineering, Cloud Engineering. Based in Salt Lake City; open to on-site within the SLC metro, hybrid, and remote.

### Contact

- Portfolio: [https://addycportfolio.netlify.app](https://addycportfolio.netlify.app)
- LinkedIn: [https://www.linkedin.com/in/cruzadam91](https://www.linkedin.com/in/cruzadam91)
- Email: adam.cruz.cloud@gmail.com

</details>

---

## Architecture

```mermaid
%%{init: {'theme':'neutral', 'flowchart': {'curve': 'basis'}, 'themeVariables': {'fontFamily': 'ui-sans-serif, system-ui, sans-serif'}}}%%
flowchart LR
  D[This folder] --> P[Parent project or workspace tree]
```

---

## Markdown lint checklist (workspace)

These align with the workspace [`.markdownlint.json`](../../.markdownlint.json) when that file is reachable from this path (nested repos often pick up config via guardrail hooks walking up to the workspace root).

- **Fenced code blocks:** declare a language (`bash`, `text`, `mermaid`, …).
- **Headings and lists:** keep one blank line after a heading before lists or body text.
- **Tables:** align pipes with the header row.

---

## References

| Resource | Notes |
| :-- | :-- |
| [DOCUMENT_TEMPLATE.md](../../automation/templates/github-markdown/DOCUMENT_TEMPLATE.md) | Canonical GitHub Markdown shell |
| [Workspace standards README.md](../../automation/workspace-standards/README.md) | Bronze / Silver / Gold rubric |
| [CLAUDE.md](../../CLAUDE.md) | Workspace index |

---

<!-- readme-normalize: workspace-template v1 -->

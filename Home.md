# OsWL Documentation

[What's new in 1.0.5.1](Whats-New-v1.0.5.1)

Welcome to the **OsWL** (Open-source Software Watchlist) documentation hub.

OsWL is an in-house **SCA (Software Composition Analysis)** platform that gives your team a single place to track CVE vulnerabilities and license compliance across all OSS dependencies — from a single microservice to an entire portfolio of products.

---

**English** | [한국어](https://github.com/SalkCoding/Oswl/blob/main/docs/ko/Home.md) | [日本語](https://github.com/SalkCoding/Oswl/blob/main/docs/ja/Home.md)

## Navigation


| Page | What you'll find |
|---|---|
| [What's New in v1.0.4](Whats-New-v1.0.4) | SBOM / VEX / SARIF export, CI gate, continuous monitoring, org dashboard, air-gapped mode |
| [Getting Started](Getting-Started) | System requirements, installation, setup wizard, first login |
| [User Guide](User-Guide) | Projects dashboard, scan cards, trash, filters |
| [Quick Import](Quick-Import) | Connecting GitHub / GitLab / Bitbucket, branch import |
| [CLI Integration](CLI-Integration) | API keys, scan payload format, pipeline integration |
| [Scan History](Scan-History) | Per-project scan list — status, component count, submitter |
| [Embedded AI](Embedded-AI) | Local Qwen3 LLM sidecar (llama.cpp) — no cloud account needed |
| [Security Center](Security-Center) | CVE list, severity ranking, status updates, bulk actions |
| [License Analysis](License-Analysis) | SPDX detection, policy entries, risk badges |
| [Risk Trend](Risk-Trend) | Historical charts, AI insights, scan limit |
| [Version Diff](Version-Diff) | Comparing two versions side-by-side |
| [Administration](Administration) | User management, roles, audit logs, security & SMTP settings |
| [Authorization layers](Authorization-Layers) | Role templates vs project membership (who can access what) |
| [Project access control](Project-Access-Control) | Technical ACL reference for developers |
| [Production deployment](Production-Deployment-Checklist) | Pre-launch checklist for `prod` profile |
| [Backup and restore](Backup-And-Restore) | Backup scope, restore procedure, verification |
| [Database schema](Database-Schema) | `ddl-auto` strategy and `src/main/resources/db/` migrations |
| [Scan API security](Scan-Api-Security) | How CLI scan submission is protected |
| [API Reference](API-Reference) | Full REST endpoint catalogue |
| [Glossary](Glossary) | Definitions of all OsWL terms |

> Korean documentation lives in [`docs/ko/`](https://github.com/SalkCoding/Oswl/blob/main/docs/ko/Home.md); Japanese documentation lives in [`docs/ja/`](https://github.com/SalkCoding/Oswl/blob/main/docs/ja/Home.md).

---

## Core Concepts at a Glance

```
┌──────────────────────────────────────────────────────────────┐
│  Project                                                     │
│   ├─ ProjectVersion  (branch snapshot)                       │
│   └─ ScanResult      (one CLI / Quick Import run)            │
│        └─ ScanComponent → Library → CVE / License            │
└──────────────────────────────────────────────────────────────┘
```

* A **Project** is the top-level unit — usually one repository.
* A **Scan** captures the full dependency tree at a point in time.
* A **Library** is a globally-shared record (name + version + ecosystem) so CVE data is enriched once and reused across all projects.
* **CVEs** are pulled from deps.dev and OSV (including CWE IDs when OSV provides them); license data from deps.dev. In air-gapped mode the same data comes from an imported vulnerability snapshot instead.

---

## Key Workflows

1. **Register a project** → Quick Import (VCS) or CLI push
2. **Run a scan** → automatic on import, or via `POST /api/scan`
3. **Review** → Security Center for CVEs, License tab for policy violations
4. **Track over time** → Risk Trend chart with AI summaries
5. **Manage** → Update CVE status, adjust license policy, export reports

---

## Getting Help

* **Swagger UI** (local profile only): `http://localhost:8080/swagger-ui.html`
* **H2 Console** (local profile only): `http://localhost:8080/h2-console`
* **Issues**: [GitHub Issues](https://github.com/SalkCoding/Oswl/issues)

For production, API docs and the H2 console are disabled; use this documentation and [API Reference](API-Reference).

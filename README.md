# Enterprise Product Delivery Pod (`enterprise-product-pod`)

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](./orchestrator.json)
[![Version](https://img.shields.io/badge/version-v1.0.0-green.svg)](./CHANGELOG.md)
[![Type](https://img.shields.io/badge/type-orchestrations-purple.svg)](https://marketplace.ostrojs.com/orchestrations/enterprise-product-pod)
[![Category](https://img.shields.io/badge/category-enterprise--sdlc-orange.svg)](https://marketplace.ostrojs.com/orchestrations/enterprise-product-pod)
[![Marketplace](https://img.shields.io/badge/Marketplace-orchestrations%2Fenterprise--product--pod-0ea5e9.svg)](https://marketplace.ostrojs.com/orchestrations/enterprise-product-pod)
[![Team](https://img.shields.io/badge/team-%40OstroCowork%2Forchestrations-181717.svg)](https://github.com/OstroCowork)

> Real-world top-tech delivery pod: **BA Requirements (`ba-agent`) → Team Lead (`team-lead-agent`) → 10 Parallel Developers (`api-agent`, `ui-ux-agent`, `database-agent`, `nodejs-agent`, `javascript-agent`, `senior-fullstack-engineer`) → 3 Parallel QA Manual Tracks (`qa-agent`) → BA Sign-Off (`ba-agent`) → DevOps Deployment (`devops-agent`)** with dynamic on-demand skill loading.

- **Marketplace**: [https://marketplace.ostrojs.com/orchestrations/enterprise-product-pod](https://marketplace.ostrojs.com/orchestrations/enterprise-product-pod)
- **Maintainer Team**: `@OstroCowork/orchestrations`

## Real-World Pod Topology

| Stage | Stage ID | Agents (`dynamic_only` skills) | Concurrency | Governance & Fail-Back |
| :--- | :--- | :--- | :---: | :--- |
| **1. BA Requirements** | `ba_requirements` | `ba-agent` (**BA Agent**) | `1` (`sequential`) | `read_only` · Working-Backwards `REQ-01..N` BDD acceptance criteria + explicit Non-Goals |
| **2. Team Lead Architecture & Plan** | `team_lead_architecture` | `team-lead-agent` (**Team Lead Agent**) | `1` (`sequential`) | `read_only` · Locks SQL, API, JS & UI/UX contracts + 10-way disjoint `ownedPaths[]` |
| **3. Developers (Node.js, JS, React.js & SQL)** | `parallel_developers` | `api-agent`, `ui-ux-agent`, `database-agent`, `nodejs-agent`, `javascript-agent`, `senior-fullstack-engineer` | **`10`** (`parallel`) | Disjoint file ownership waves + `FileOwnershipGuard` + clean build gate |
| **4. QA Manual Verification** | `qa_manual_verification` | `qa-agent` (**QA Agent**) | **`3`** (`gate`, `parallel`) | Track 1 E2E · Track 2 Negative/SQL/Regression · Track 3 UI/UX & Console. Blocked from app source; `failBackToLastDeveloper: true` routes defects back to Stage 3 |
| **5. BA Acceptance Sign-Off** | `ba_uat_signoff` | `ba-agent` (**BA Agent**) | `1` (`on_pass`) | `read_only` · Requirement traceability vs QA evidence (`APPROVED` / `GAPS_FOUND`) |
| **6. DevOps Deployment & Release** | `devops_deployment` | `devops-agent` (**DevOps Agent**) | `1` (`on_pass`) | DevOps-only scope (`Dockerfile*`, `k8s/**`, `*formation*.yaml`, `.github/**`); rollout, health probes & rollback plan |

## Install

```text
ostro-cowork://install?type=orchestrations&slug=enterprise-product-pod&repo=https://github.com/OstroCowork/enterprise-product-pod
```

---

© 2026 Amar Kumar Singh (OstroJS / Ostro Cowork) — Apache-2.0

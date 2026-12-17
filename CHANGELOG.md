# Changelog

All notable changes to `enterprise-product-pod` (**Enterprise Product Delivery Pod**) are documented in this file.

## 1.0.0

- Initial release of `enterprise-product-pod` modeled after real-world top-tech engineering pods:
  - Stage 1: `ba-agent` (`ba_requirements`, `read_only`, `maxAgents: 1`).
  - Stage 2: `team-lead-agent` (`team_lead_architecture`, `read_only`, `maxAgents: 1`).
  - Stage 3: `parallel_developers` across `api-agent`, `ui-ux-agent`, `database-agent`, `nodejs-agent`, `javascript-agent`, `senior-fullstack-engineer` (`maxAgents: 10`).
  - Stage 4: `qa-agent` (`qa_manual_verification`, `kind: gate`, `maxAgents: 3`, `failBackToLastDeveloper: true`).
  - Stage 5: `ba-agent` (`ba_uat_signoff`, `condition: on_pass`, `read_only`, `maxAgents: 1`).
  - Stage 6: `devops-agent` (`devops_deployment`, `condition: on_pass`, DevOps-only scope, `maxAgents: 1`).

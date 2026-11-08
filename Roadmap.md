# Roadmap

The source of truth is `ROADMAP.md` at the repository root. This page summarizes it. Each item has a GitHub issue and a milestone.

## Shipped

AI system inventory and discovery, applicability, packs and workflows, agent step drafting, 61 runnable evaluations, fairness runs with the release gate, policies, the evidence hub, inspection packs with offline verification, the report studio, pushed monitoring snapshots, the remediation tracker, the CLI, GitHub Action, SDK and MCP server, and accounts. The Assurance V2 signed-evidence control plane is built and off by default.

Removed from Shipped because the code does not support them: multimodal bias, AI BOM, explainability studio, remediation wizard, real-time WebSocket monitoring, a model marketplace, Comet, DeepEval, Arize Phoenix and AWS Clarify integrations, and GDPR and DPDP as catalogue frameworks.

## Now: Q4 2026 (milestone "Q4 2026 - Close gaps")

- p0: the Bias Detection page, `/tests` run preparation, the `/monitoring` placeholder, the invitation flow, the org settings API, and the Settings password change
- p1: remove fabricated compliance results and placeholder bias scores; decide the monitoring API; fix org admin; fix the SSO and email links; correct the website, docs and OpenAPI text; finish the Scorecard findings
- p2: remove orphan pages, dead endpoint keys, dead backend modules and unused routes; frontend code quality

## Next: Q1 2027 (milestone "Q1 2027")

Environmental assessment UI, LLM judge with the org's own key, India compliance with DPDP and GDPR in the catalogue, Passport upload and pack export, editing and archiving systems, audit-report export, compliance automation wiring, approval workflows, access requests and API keys, the Assurance V2 UIs, the policy gate on the system page, workflow version history, Partial catalogue engines, the risk taxonomy API, accessibility, bundle budgets and end-to-end test hardening.

## Later (milestone "Later")

Sandboxed evaluation workers, automatic workflow triggers, the dashboard assistant, the `apps/ml` scope, internationalization and an optional ShieldGemma evaluator.

Unscoped research ideas (causal DAG builder, bias across agent chains, regulatory change ingestion, Pareto explorer and others) have no issue until someone proposes a scope in Discussions.

See [[Feature-Status]] for the current state of each area.

# Feature Status

This page mirrors the feature truth table, checked against `main` on 2026-11-08. When code changes, update this page and the [[Roadmap]] in the same pull request.

Status values: **Working**, **Partial**, **BE only** (backend works, no reachable frontend), **FE only** (frontend calls a route that does not exist or does not match), **Planned**.

The live navigation is the AppShell LIBRARY plus the system-file stage spine (`apps/frontend/src/components/layout/AppShell.tsx`). Pages listed only in `lib/constants/navigation.ts` cannot be reached.

## Inventory and lifecycle

| Feature | Status |
|---|---|
| Register a system, applicability | Working |
| Discovery from MLflow, GitHub, Hugging Face | Working |
| System file `/systems/[id]` | Working |
| Live target connection | Working |
| Findings `/risks` | Working |
| Edit or archive a system | Planned |
| Risk taxonomy | Partial (data model only) |
| AI BOM, provenance | Planned |

## Bias and fairness

| Feature | Status |
|---|---|
| Fairness runs, release gate, seals, clause map, attestations | Working |
| Bias Detection page `/bias` | FE only (endpoint missing) |
| bias-detection `/test/fairness`, `/test/weat` | BE only |
| bias-detection `/test/image`, `/test/text` | Partial (placeholder scores) |
| LLM-as-Judge batch `/llm-judge` | Partial (not in nav, server keys) |
| Advanced bias (causal, counterfactual, intersectional) | BE only |
| Multimodal, explainability, modern LLM bias | Planned (unmounted) |
| Remediation tasks | Working |
| Environmental snapshot (read) | Working |
| Environmental assessment and approval | BE only |

## Compliance

| Feature | Status |
|---|---|
| Frameworks, packs, journeys, workflows, runs, decisions | Working |
| Catalogue evaluations (61 of 109) | Partial |
| Policies | Working |
| Policy gate on the system page | BE only |
| Compliance automation | Partial |
| India compliance API | BE only |
| DPDP and GDPR in the catalogue | Planned |
| Org audit-report export | BE only |

## Assurance and evidence

| Feature | Status |
|---|---|
| Inspection packs, share link, public verify | Working |
| Evidence hub, mapping review | Working |
| Report studio `/reports` | Working |
| Evidence Passport ingest | BE only |
| Legacy evaluation runs `/tests` | Partial (run preparation disabled) |
| Assurance V2 workbench, imported evidence, trust admin | BE only (off by default) |
| Evaluator catalog | Partial (list only) |

## Monitoring

| Feature | Status |
|---|---|
| Pushed monitoring snapshots | Working |
| `/monitoring` page | Partial (placeholder data) |
| Per-model monitoring API, alerts, WebSocket | BE only (in memory) |
| Realtime assurance | Planned |

## Platform

| Feature | Status |
|---|---|
| Login, signup, password reset | Working |
| Members, roles list, org switcher | Working |
| Member invite | Partial (no email sent) |
| Invitation accept | FE only (wrong path) |
| Org settings, org audit log, role delete | FE only |
| Member role change, custom roles | BE only |
| Change password while signed in | Planned |
| User preferences | Partial (in memory) |
| SSO | Partial (redirect path) |
| API keys, access requests, approval workflows | BE only |

## Surfaces

| Feature | Status |
|---|---|
| CLI, SDK, MCP server, GitHub Action | Working |
| Passport ingest and pack export from CLI or SDK | Planned |
| Website and docs-site claims | Partial (out of date) |

The full table, with a file path for every row, is in the feature-status section of the Q4 2026 gap review. Each gap has a GitHub issue; see [[Roadmap]].

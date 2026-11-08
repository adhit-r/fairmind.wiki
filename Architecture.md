# Architecture

This page comes from the floorplan map of the codebase (`node floorplan/query.mjs overview`). The map can lag behind recent edits, so confirm in the code before you change anything.

## Systems

| System | Kind | Location | What it does |
|---|---|---|---|
| Governance API | service | `apps/backend` | FastAPI service behind every screen: bias and fairness runs, compliance scoring against the framework catalogue, evaluations, evidence and audit packs |
| Staff dashboard | ui | `apps/frontend` | Next.js App Router app where compliance teams and ML engineers run workflows and evaluations and export evidence |
| Marketing site | ui | `apps/website` | Astro site at fairmind.xyz: product, comparison and roadmap pages, the blog, access requests |
| Docs site | ui | `apps/docs` | Fumadocs site with MDX docs, search and an llms.txt feed |
| SDK, CLI and MCP | library | `apps/sdk`, `apps/cli`, `apps/mcp` | Python client, the `fairmind` command and an MCP server for AI assistants |
| ML pipelines | worker | `apps/ml` | Data processing and distribution plots; mostly a skeleton today |
| FairMind-E research | script | `research/fairmind-e` | Measurement harness for the FairMind-E paper |
| Tests | test | `apps/backend/tests`, `apps/frontend/tests` | pytest suites and Playwright runs |
| Scripts and ops | script | `scripts`, `apps/backend/scripts` | Deployment, backup, security scanning and boundary checks |

External services: PostgreSQL (all state), Authentik (optional SSO; local sign-up is the default), LLM providers chosen per organization (keys encrypted at rest), MLflow and Weights and Biases, GitHub and the Hugging Face Hub (discovery), NVD and OSV (vulnerability lookups), and Formspree (website forms).

## Backend layout

- Entry point: `apps/backend/api/main.py`. Routers are mounted explicitly there. A router file that is not included in `main.py` is unreachable.
- Routers: `apps/backend/api/routes` and `apps/backend/src/api/routers`.
- Services and domain: `apps/backend/src/application/services`, `apps/backend/src/domain`.
- Storage: PostgreSQL only. `apps/backend/scripts/setup_db.py` creates and verifies the schema.
- Assurance V2 routers (evaluation workbench, imported evidence, evaluator catalog, trust administration) mount only when their default-off flags are set in `apps/backend/config/settings.py`.
- Quarantined and unmounted on purpose: `real_ai_bom`, `modern_bias_detection`, `multimodal_bias_detection`, `approvals`.

## Frontend layout

- Pages: `apps/frontend/src/app/(dashboard)/**/page.tsx` and `apps/frontend/src/app/(auth)`.
- Navigation: `apps/frontend/src/components/layout/AppShell.tsx` (LIBRARY list and stage spine). `lib/constants/navigation.ts` is not used by the shell.
- API client: `apps/frontend/src/lib/api/api-client.ts`, `endpoints.ts` and `hooks/`. Calls go through the Next.js proxy to `BACKEND_INTERNAL_URL`.
- Design: the lifecycle-shell tokens in `apps/frontend/src/app/globals.css` and the primitives in `components/ui/`.

## Main flows

1. **Onboard a system**: `/onboard` creates a workspace and a system, then applicability suggests frameworks.
2. **Assess**: fairness runs and catalogue evaluations write measured evidence to the system file.
3. **Govern**: workflow runs collect, check and suggest steps, and a person decides at each gate. The ledger is hash-chained.
4. **Gate**: `GET /api/v1/ai-governance/systems/{id}/gate` returns `go`, `conditional_go` or `no_go`. The CLI and GitHub Action read the same endpoint.
5. **Evidence for auditors**: inspection packs are exported, shared through a read-only link, and verified offline with `fairmind verify`.
6. **Operate**: monitoring snapshots are pushed with `fairmind monitor`, and FairMind tracks cadence and drift.

See [[Feature-Status]] for which parts of each flow work today.

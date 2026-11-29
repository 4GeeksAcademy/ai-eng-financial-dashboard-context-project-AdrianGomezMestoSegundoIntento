---
name: financial-dashboard-project
description: Project-specific guidance for implementing, reviewing, testing, or documenting changes in this React/Vite financial dashboard and its FastAPI API.
---

# Financial Dashboard Project

## Objective

Help agents make small, verifiable changes that fit this repository's actual dashboard, API, and development workflow. Preserve existing behavior and distinguish implemented features from plans in the specification documents.

## When to activate

Use this skill when a task changes or reviews:

- The dashboard UI, React components, styling, or financial calculations.
- Frontend-to-backend requests, API types, or FastAPI routes.
- The project rules, tests, Docker Compose workflow, or project documentation.

## When not to activate

- For unrelated generic React or Python work, use the relevant general skill instead.
- Do not treat this skill as authorization to deploy, change external services, add dependencies, or make security-sensitive changes.
- Do not assume a security audit or production-readiness review has been performed.

## Verified repository context

- The repository separates `frontend/` (React, TypeScript, Vite, Tailwind CSS, Recharts) and `backend/` (FastAPI, Pydantic, Python).
- The dashboard is a client-rendered Vite application, not Next.js. Do not add Next.js conventions or dependencies.
- Main frontend entry points are `frontend/src/main.tsx` and `frontend/src/App.tsx`. Domain components belong in `frontend/src/components/dashboard/`; reusable primitives belong in `frontend/src/components/ui/`; financial types and calculations are in `frontend/src/lib/`.
- The current dashboard fetches `GET /api/metrics`, computes KPI and monthly chart data, and displays a header, KPI cards, and two charts. Currency and formatting use USD and `en-US`.
- The backend currently generates synthetic in-memory movements; no persistent database or authentication flow was found. `FinancialMovement` uses `create_date`, `amount`, `operation_type`, `category`, and `business_type`.
- Backend routes in `backend/app/routes.py` are the source of truth for the API: `/health`, `/api/metrics`, `/api/metrics/facets`, `/api/metrics/summary`, `/api/metrics/categories/top`, `/api/metrics/comparison`, `/api/metrics/alerts`, `/api/metrics/b2b`, and `/api/metrics/b2c`.
- The mock generator creates 12 groups of 30 movements using seed `42` at API call sites. Its dates depend on `date.today()`; do not assume a fixed year.
- `frontend/src/specs/` describes planned UI/API behavior. Verify each feature against `App.tsx`, component code, and `backend/app/routes.py` before presenting it as implemented. Older memory-bank documents may not match the current code.

## Repository rules and conventions

### Mandatory

- Read `AGENTS.md`, `.agents/rules/README.md`, and the applicable rules before editing. The project requires frontend/backend separation, modular components, explicit types, Pydantic models for API data, and verification records for significant work.
- Keep domain components in `components/dashboard/` and generic UI primitives in `components/ui/`. Current filenames use kebab-case; exported React component functions use PascalCase.
- Keep financial domain types in `frontend/src/lib/financial-types.ts` and pure calculations/formatters in `frontend/src/lib/financial-utils.ts`. Existing utility tests are colocated in `financial-utils.test.ts`.
- Preserve the existing CSS variable theme in `frontend/src/index.css` and use the established Tailwind utility-class styling unless a design change is explicitly requested.
- Use typed React props and avoid `any`. `@/` is the frontend source alias.
- For new API calls, follow `.agents/rules/08-api-client.md` and centralize HTTP behavior rather than adding duplicated raw `fetch()` calls. The current `App.tsx` still contains a direct fetch; treat it as existing code, not as the preferred pattern for new requests.
- Use Pydantic response models and explicit Python parameter/return types for backend changes.
- Record significant work in `EJERCICIOS/verificacion.md` using the existing numbered-task format. Preserve prior entries.

### Verified gaps; do not mistake these for approved patterns

- `.agents/rules/07-typescript-strict.md` requires strict TypeScript, but `frontend/tsconfig.app.json` does not explicitly set `"strict": true`. The build currently performs `tsc -b`; verify effective compiler settings instead of claiming strict mode is configured.
- `.agents/rules/05-avoid-duplicated-endpoints.md` discourages separate B2B/B2C endpoints, while both endpoints currently exist. Check callers and tests before changing or removing either route.
- `frontend/src/App.tsx` currently displays a hard-coded `"2024 - Full Year"` period, while backend mock dates are generated relative to the current date. Avoid treating the header label as a reliable data range.
- `frontend/src/App.tsx` currently reads optional `VITE_API_BASE_URL` with an empty-string fallback. The Vite proxy is configured for `/api` to `http://backend:8000` in the Compose network. Do not make local setup require an API URL without a justified change.
- `backend/app/main.py` currently permits wildcard CORS origins/methods/headers; `backend/Dockerfile` starts `debugpy` on `0.0.0.0:5678`, and Compose publishes port `5678`. These are observed development configuration risks, not production guidance. Do not expand their exposure; handle security changes in a scoped task.
- No production deployment procedure was found. The documented workflow is development with `docker compose up --build`; do not claim a production build/deployment path is configured.
- Recent commit subjects are mixed Spanish/English and no enforced commit format was found. Use the format explicitly requested for the task; otherwise choose a short, descriptive message without claiming a repository-wide convention.

## Implementation procedure

1. Inspect the target code and `git status`; preserve unrelated or pre-existing changes.
2. Verify API contracts against backend route models and behavior, not only the frontend specs.
3. Make the smallest change that preserves the dashboard's visual identity and existing data flow.
4. Do not add libraries for a one-off need when existing React, browser, or test APIs suffice.
5. If a change affects displayed values, date ranges, or currency, verify it against the financial domain types and utility functions.
6. Keep accessibility semantic-first: native headings, buttons, links, visible focus, and status announcements; use ARIA only when native HTML does not express the needed state.
7. For performance, measure the production build and avoid lazy-loading content that is required immediately unless the user-facing trade-off is justified.
8. Treat specification-only features as unimplemented until their UI, API calls, and backend support are verified.

## Verification procedure

Run the smallest relevant checks from the correct working directory:

```bash
(cd frontend && npm run lint)
(cd frontend && npm run test)
(cd frontend && npm run build)
(cd backend && pytest)
```

The frontend scripts are defined in `frontend/package.json`; backend tests live in `backend/tests/`. Run backend tests when backend behavior changes. For frontend UI changes, inspect the rendered page and keyboard behavior when browser tooling is available; automated accessibility checks cover only part of WCAG, so do not claim full WCAG conformance without a sufficient evaluation.

The 2026-11-29 frontend build baseline emitted a Vite `__dirname` config-loader warning and a warning for a minified chunk above 500 kB. Compare future builds with their baseline; do not suppress warnings merely to make the output clean.

## Acceptance criteria

- The change matches the current implementation and does not silently implement or remove a spec-only feature.
- Existing dashboard behavior, API contracts, and financial calculations remain intact.
- Types, lint, focused tests, and the relevant build/check pass; any pre-existing warning or failure is identified separately.
- Significant changes are recorded in `EJERCICIOS/verificacion.md`; commits contain only files relevant to that change.
- Security, accessibility, SEO, or performance claims match the checks actually performed.

## Examples

### Correct: verify route contract and keep types explicit

```python
@router.get("/api/metrics", response_model=list[FinancialMovement])
def get_metrics() -> list[FinancialMovement]:
    movements = generate_mock_movements(seed=42)
    return ensure_chronological_order(movements)
```

Before adding another metric request, check `backend/app/routes.py` and the existing frontend call sites; use the shared API-client pattern required by Rule 08.

### Incorrect: treat a specification as proof of implementation

```tsx
// Do not claim a date-range filter exists just because it is described in src/specs/.
```

### Incorrect for new code: duplicate raw HTTP handling in a component

```tsx
// Avoid adding another fetch() with its own URL and error handling to a component.
const response = await fetch("/api/metrics/summary");
```

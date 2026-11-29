# TPM Dashboard (TPM OS)

Dashboard app for Technical Program Managers: sprint tracking, DORA engineering metrics, portfolio roadmap,
and AI-generated status reports. Also a portfolio piece, so code and docs are public on GitHub
(`harshul88/tpm-dashboard`). Live demo: https://harshul88.github.io/tpm-dashboard

Read `README.md`, `ARCHITECTURE.md`, `PRODUCT.md`, and `docs/api/API_CONTRACT.md` before larger changes.

## Layout

| Path | What it is |
|---|---|
| `src/` | React 18 + Vite 5 + Tailwind 3 + Recharts frontend. Views in `src/views/`, mock data in `src/data/*.json` |
| `backend/` | TypeScript AWS Lambda handlers (programs, sprint, metrics, roadmap, report, system) + `shared/` utilities. Bundled with esbuild |
| `infrastructure/` | AWS CDK v2 (TypeScript) stack: S3 + CloudFront per environment, GitHub OIDC deploy role. See `infrastructure/README.md` |
| `.github/workflows/` | Deploy to GitHub Pages, AWS deploy, security scan, two opt-in Claude QA review agents |

## Commands

Node version is pinned in `.nvmrc` (24), and CI reads the same file. Keep tooling cross-platform:
npm scripts, not PowerShell/batch files, and no OS-specific paths in config.

```bash
npm install && npm run dev      # frontend at http://localhost:5173 (mock data, no keys needed)
npm run build                   # frontend production build -> dist/

cd backend && npm run build     # typecheck + esbuild bundle
cd backend && npm run typecheck

cd infrastructure && npm run synth   # cdk synth with --profile tpm-dashboard
cd infrastructure && npm run diff
```

AWS access is SSO only: `aws sso login --profile tpm-dashboard`. Never add static AWS keys.
Ask before running `npm run deploy` or `destroy` in `infrastructure/`. Both change real AWS resources.

## Conventions

- Conventional commit messages (`feat:`, `fix:`, `docs:`, `security:`, `build(deps):`).
- Work on feature branches and open PRs to `main`. A push to `main` deploys to GitHub Pages.
- API responses use the `{ data, meta, error }` envelope. All endpoints sit under `/api/v1/` and are scoped to `/programs/:id`.
  If a live source fails, fall back to mock data and set `meta.fallback = true`.
- Data sources are chosen per dashboard in `tpm.config.json` (`"mock"`, `"jira"`, ...).
  That file is gitignored and holds local config, so never commit it. Template: `tpm.config.example.json`.
- The repo is public. Keep AWS account IDs, resource ARNs, and secrets out of committed docs and code.
  Earlier commits already redacted these from `ARCHITECTURE.md`.
- Charts need titles and axis labels. Views need loading and empty states and must work at a 768px width.
  The QA Agent 2 workflow checks these.

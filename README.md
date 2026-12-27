# ContractGuard

AI contract risk review for Vietnamese small and medium businesses. Upload a PDF or DOCX contract: ContractGuard splits it into clauses, flags risks in seven areas (legal, financial, operational, compliance, cybersecurity, privacy, third-party) with a reason and a suggested fix, scores the contract 0–100, and answers questions about it with citations to its clauses.

Internship team project (AWS First Cloud AI Journey, demo December 2026): 1 software engineer, 3 AI engineers, 1 security member. It runs on staging only; there is no production release.

**[▶ Demo video (6 min, Vietnamese subtitles)](https://drive.google.com/file/d/1lg5atzxpuwyemHnPLXWfl-BEFVZmqUXI/view)** · [Architecture diagram](docs/architecture/ContractGuard-final-proposal.drawio.png)

## Features

- **Accounts and workspaces:** email sign-up with verification, Google sign-in, profile, personal workspace and organizations (Owner/Member), invitations, contract sharing, audit log.
- **Contracts:** PDF/DOCX up to 20 MB and 100 pages (no scans), context form, library with search and filters, approval status, versions (compare, delete, restore), 30-day trash.
- **Analysis:** background run with step-by-step progress, stop and re-run, risk score, findings by severity, checklist, clauses highlighted on the original PDF or DOCX.
- **Assistant:** chat per contract with clause citations, suggested questions, history.
- **Reports:** export to PDF or DOCX.

## Architecture

![ContractGuard architecture](docs/architecture/ContractGuard-final-proposal.drawio.png)

- **Frontend** (`frontend/`): React 19 + React Router 8 (framework mode, `ssr: false`), TypeScript, Vite, Tailwind CSS. Built to static files.
- **Backend** (`backend/`): .NET 10 modular monolith (Domain, Application, Infrastructure, API), EF Core, ASP.NET Core Identity. The only service that writes business data (schema `app` in PostgreSQL).
- **AI worker**: Python, owned by the AI team in a separate repository; runs in Docker on EC2. It never touches the database: it talks to the backend only through S3 and SQS, using the JSON Schemas in `contracts/`.
- **Infrastructure** (`infra/cdk/`): AWS CDK in C#. CloudFront → S3 (SPA) and internal ALB → ECS Fargate (API); SQS, SES, Secrets Manager. Database: Supabase PostgreSQL + pgvector.

Data path: upload → S3 → analysis request on SQS → worker (untrusted output) → result on S3 → backend validates against the schema and the evidence → database → frontend.

## Run locally

Needs Docker, .NET 10 SDK and Node.js.

```powershell
Copy-Item .env.example .env          # set LOCALSTACK_AUTH_TOKEN (free LocalStack token)
docker compose --profile app up -d   # Postgres, LocalStack (S3/SQS), Mailpit, migrations, API, web
```

Open http://localhost:5173 (emails land in Mailpit at http://localhost:8025). Without the AI worker, set `ANALYSIS_WORKER_ENABLED=true` and let `scripts/dev/send-analysis-result.ps1` post a sample result.

To run the API and frontend outside Docker (migrations, `dotnet run`, `npm run dev`), see `backend/README.md` and `frontend/`.

Checks: `dotnet test` in `backend/`, `npm test` / `npm run e2e` in `frontend/`, `python scripts/check_schemas.py`.

## Environments

| Environment | Where | Deploy |
|---|---|---|
| Local | Docker Compose | `docker compose --profile app up` |
| Staging | Railway, with the dev S3/SQS on AWS | `deploy-staging-railway.yml` (manual) |
| Staging AWS (demo) | CDK stack `ContractGuard-StagingAws`, on only around demos | `deploy-staging-aws.yml` (manual, GitHub OIDC); see `infra/cdk/README.md` |

## Repository

| Directory | Owner |
|---|---|
| `backend/`, `frontend/`, `infra/` | Software engineer |
| `worker/` | AI team |
| `security/` | Security member |
| `contracts/` | Shared: schema changes need AI + backend + security approval |
| `docs/` | Spec (`docs/spec/`), system design, design system; start with `AGENTS.md` |

Work through branches and pull requests (`CONTRIBUTING.md`). **Do not commit** real contracts, credentials, `.env` files or generated results.

# DataLens v3

A production-grade, full-stack data analytics platform built on AWS within a $100 budget. DataLens allows users to upload datasets, run automated machine learning pipelines, generate AI-powered insights via the Claude API, and explore results through an interactive chart dashboard — all deployed serverlessly on AWS Free Tier infrastructure.

---

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Repository Structure](#repository-structure)
- [AWS Budget Breakdown](#aws-budget-breakdown)
- [Phase-by-Phase Implementation](#phase-by-phase-implementation)
- [API Reference](#api-reference)
- [ML Pipeline](#ml-pipeline)
- [Security](#security)
- [Database Schema](#database-schema)
- [Frontend](#frontend)
- [CI/CD Pipeline](#cicd-pipeline)
- [Environment Variables](#environment-variables)
- [Getting Started](#getting-started)
- [Validation Checklist](#validation-checklist)

---

## Overview

DataLens v3 is a final-year project implementing a modern data stack with ML and AI. Every component is justified by cost, performance, and real-world industry usage. The system runs at approximately $2–5 per month on AWS.

**Key capabilities**

- Upload CSV, XLSX, JSON, or Parquet datasets via direct S3 pre-signed URLs
- Automatic format detection using MIME-type inspection (no file extension reliance)
- Data quality validation with Great Expectations before any ML runs
- dbt transformations from raw staged data to clean analytics-ready feature tables
- Anomaly detection using Isolation Forest
- Time-series forecasting using Prophet (30/60/90-day horizons with confidence intervals)
- Automatic chart recommendation based on data types and cardinality
- Plain-English AI insights streamed from the Claude API via SSE
- JWT authentication through AWS Cognito with login lockout and MFA support
- Full CI/CD pipeline via GitHub Actions with SAST scanning and dependency auditing

---

## Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                        USER / CLIENT LAYER                        │
└──────────────────────────────┬───────────────────────────────────┘
                               │  HTTPS
┌──────────────────────────────▼───────────────────────────────────┐
│               AWS CLOUDFRONT  (CDN + WAF)                         │
│   Static assets · Gzip/Brotli · Edge caching · DDoS protection   │
└──────────┬───────────────────────────────────┬───────────────────┘
           │  /static/*                        │  /api/*
┌──────────▼──────────┐             ┌──────────▼────────────────────┐
│   S3 Bucket         │             │   AWS API Gateway (HTTP v2)    │
│   datalens-frontend │             │   JWT Authorizer · Throttling  │
│   React/Vite build  │             │   CORS · Request validation    │
└─────────────────────┘             └──────┬──────────┬─────────────┘
                                           │          │          │
                            ┌──────────────┘          │          └──────────────┐
                            │                         │                         │
                 ┌──────────▼──────────┐  ┌──────────▼──────────┐  ┌──────────▼──────────┐
                 │  Lambda: Auth       │  │  Lambda: Dataset     │  │  Lambda: Analytics  │
                 │  /auth/signup       │  │  POST /upload        │  │  GET /insights      │
                 │  /auth/login        │  │  GET /datasets       │  │  GET /charts        │
                 │  /auth/refresh      │  │  DELETE /dataset     │  │  GET /forecast      │
                 │  128 MB · Python    │  │  512 MB · Python     │  │  512 MB · Python    │
                 └────────┬────────────┘  └─────────┬───────────┘  └─────────┬───────────┘
                          │                         │                         │
                 ┌────────▼────────────┐  ┌─────────▼───────────┐  ┌─────────▼───────────┐
                 │  AWS Cognito        │  │  S3: datalens-data   │  │  Lambda: ML Engine  │
                 │  User Pools · JWT   │  │  /raw/ → CSV, XLSX   │  │  IsolationForest    │
                 │  MFA optional       │  │  /processed/ → pq    │  │  Prophet forecast   │
                 │  FREE: 50K MAU      │  │  /charts/ → JSON     │  │  dbt transform      │
                 └─────────────────────┘  └─────────┬───────────┘  │  GE validation      │
                                                     │              │  1024 MB · Layer    │
                                          ┌──────────▼───────────┐  └─────────────────────┘
                                          │  SQS Queue           │
                                          │  Async ML jobs       │──────▶  Claude API
                                          └──────────────────────┘         AI Insights (SSE)

┌─────────────────────────────────────────────────────────────────┐
│                          DATA LAYER                              │
│  RDS PostgreSQL (t3.micro)  ·  Upstash Redis  ·  S3 Data Lake   │
│  users, datasets, ml_jobs,    Session cache,    Parquet files    │
│  reports, ai_insights         Rate limiter,     dbt models       │
│  Connection pool: 5           API cache         GE checks        │
└─────────────────────────────────────────────────────────────────┘
┌─────────────────────────────────────────────────────────────────┐
│                    MONITORING + OBSERVABILITY                    │
│  CloudWatch Logs · CloudWatch Alarms · Sentry · X-Ray           │
└─────────────────────────────────────────────────────────────────┘
```

---

## Tech Stack

### Frontend

| Technology | Version | Purpose |
|---|---|---|
| React + Vite + TypeScript | React 18, Vite 5, TS 5.3 | UI framework with fast builds and code-splitting |
| Tailwind CSS | 3.4 | Zero-runtime utility CSS, purged to near-zero in production |
| Zustand + React Query | 4.x + 5.x | Client state and server cache management |
| Recharts + Chart.js | 2.x + 4.x | Chart rendering via `DynamicChartRenderer` component |

### Backend

| Technology | Version | Purpose |
|---|---|---|
| Python on AWS Lambda | 3.11 | Serverless compute, free at student scale |
| FastAPI | 0.109 | Auto OpenAPI docs, Pydantic request validation |
| AWS SAM | 1.x | Infrastructure as code, reproducible deployments |

### Data and ML

| Technology | Version | Purpose |
|---|---|---|
| Scikit-learn | 1.4 | IsolationForest anomaly detection |
| Prophet | 1.1 | Time-series forecasting with confidence intervals |
| dbt Core | 1.7 | Raw-to-mart data transformations in S3 |
| Great Expectations | 0.18 | Dataset quality validation before ML runs |
| pandas + pyarrow | Latest | Data parsing and Parquet conversion |

### Infrastructure

| Service | Free Tier | Purpose |
|---|---|---|
| AWS S3 | 5 GB storage | Frontend hosting, raw uploads, processed Parquet, chart configs |
| AWS Lambda | 1M req/mo | All backend compute |
| AWS API Gateway | 1M calls/mo | HTTP API routing and JWT authorization |
| AWS CloudFront | 1 TB/mo transfer | CDN, edge caching, WAF, Brotli compression |
| RDS PostgreSQL | 750 hrs/mo (12 mo) | Primary relational database (t3.micro) |
| AWS Cognito | 50K MAU | User authentication, JWT tokens, MFA |
| SQS | 1M messages/mo | Async ML job queueing |
| Upstash Redis | 10K cmd/day | Session cache, API response cache, rate limiting |
| Claude API | Pay-per-token | AI insight generation (~$0.001 per insight) |
| CloudWatch | Free tier | Logs and budget alarms |

---

## Repository Structure

Two separate repositories maintain a clean separation between frontend and backend, with shared TypeScript types auto-generated from the backend OpenAPI spec.

```
datalens-frontend/
├── src/
│   ├── features/
│   │   ├── auth/
│   │   ├── upload/
│   │   ├── dashboard/
│   │   └── ml-insights/
│   ├── components/
│   │   ├── charts/
│   │   │   └── DynamicChartRenderer.tsx
│   │   └── ui/
│   ├── hooks/
│   ├── services/              # API call wrappers
│   ├── store/                 # Zustand state
│   ├── types/
│   │   └── api.types.ts       # Auto-generated from backend OpenAPI spec
│   └── workers/               # Service workers (PWA)
├── vite.config.ts
├── .env.example
└── package.json

datalens-backend/
├── lambdas/
│   ├── auth/                  # signup / login / refresh
│   ├── datasets/              # upload / list / delete
│   ├── ml_engine/
│   │   ├── detector.py
│   │   ├── forecaster.py
│   │   └── anomaly.py
│   ├── chart_recommender/
│   └── ai_insights/           # Claude API integration
├── layers/
│   ├── ml-deps/               # sklearn, prophet — separate layer
│   └── pandas-layer/
├── dbt/
│   └── models/
│       ├── stg_dataset.sql
│       ├── mart_analytics.sql
│       └── mart_ml_features.sql
├── great_expectations/
├── template.yaml              # SAM deployment template
└── .env.example
```

Shared types are kept in sync without a monorepo by running:

```bash
npx openapi-typescript http://api-url/openapi.json -o src/types/api.types.ts
```

---

## AWS Budget Breakdown

| Service | Cost |
|---|---|
| S3 Storage (5 GB) | FREE |
| Lambda (1M req/mo) | FREE |
| API Gateway (1M calls) | FREE |
| CloudFront (1 TB/mo) | FREE |
| RDS PostgreSQL (t3.micro) | FREE for 12 months |
| Cognito (50K MAU) | FREE |
| SQS (1M messages/mo) | FREE |
| Upstash Redis | FREE |
| CloudWatch Logs | ~$2/mo |
| Domain (Route 53) | ~$12/yr |
| **Estimated monthly total** | **~$2–5/mo** |

---

## Phase-by-Phase Implementation

### Phase 1 — Project Setup and Repository Structure

Two Git repositories initialized with the directory structures shown above. Shared types are generated from the backend OpenAPI spec on each backend deploy. Environment variable templates (`.env.example`) committed to each repo; actual secrets stored only in GitHub Actions secrets and AWS SSM Parameter Store.

### Phase 2 — Tech Stack Specification

All technologies version-pinned as listed in the Tech Stack section. Every choice is justified by the AWS Free Tier budget constraint and the `ap-south-1` (Mumbai) region for lowest latency to Indian users.

### Phase 3 — AWS Infrastructure Setup

CloudFront distribution points `/static/*` at the S3 frontend bucket and `/api/*` at API Gateway. WAF rules at the CloudFront layer block common OWASP threats at the edge before requests reach Lambda. Budget alarms are set at $5, $8, and $10 per month with SNS email notifications.

### Phase 4 — Authentication and Security

AWS Cognito User Pool issues JWT access tokens (15 min expiry) and refresh tokens (30 day expiry). Login lockout is enforced via a Redis counter: 5 failed attempts trigger a 15-minute block. All security headers are applied via CloudFront response header policies:

- `Strict-Transport-Security: max-age=31536000; includeSubDomains`
- `Content-Security-Policy` with per-request nonces
- `X-Frame-Options: DENY`
- `X-Powered-By` and `Server` headers removed

All database records use `uuid_generate_v4()` primary keys to prevent IDOR enumeration attacks.

### Phase 5 — Dataset Upload Pipeline

Upload flow:

```
Client requests presigned URL → Lambda issues 5-minute S3 presigned URL
→ Client uploads directly to S3 (no Lambda proxy) → S3 triggers Lambda
→ MIME detection (python-magic) → Great Expectations validation suite
→ dbt staging + mart transformations → Save as Parquet (snappy compressed)
→ SQS message triggers ML Lambda asynchronously
```

Accepted formats: CSV, XLSX, JSON, Parquet. All converted to Parquet for columnar ML reads. Files are streamed in 10,000-row chunks inside Lambda; the full file is never buffered in memory.

Data quality gates: if the Great Expectations suite scores below 80%, the ML pipeline is blocked and the user is notified of specific failing expectations.

### Phase 6 — ML Insights Generation

The ML Lambda runs as a 1024 MB function with scikit-learn and Prophet packaged as a separate Lambda Layer (keeps the main function under 512 MB).

**Anomaly Detection (IsolationForest)**

- Operates on all numeric columns after median imputation
- Contamination rate set automatically as `min(0.1, 50 / dataset_length)`
- Returns anomaly count, rate, indices (capped at 100), and scores (capped at 1000)

**Time-Series Forecasting (Prophet)**

- Supports 30, 60, and 90-day forecast horizons
- Yearly and weekly seasonality enabled
- Returns `yhat`, `yhat_lower`, `yhat_upper` per day
- Falls back to linear regression when the dataset has fewer than 10 rows

**AI Insights (Claude API)**

- ML results are serialized and sent to Claude with a structured prompt
- Response is streamed back to the frontend via Server-Sent Events (SSE)
- Output is plain-English business commentary on the ML findings

ML results are cached in Redis for 30 minutes per dataset.

### Phase 7 — Chart Recommendation Engine

Five heuristic rules determine the best chart type for each column pair based on data types and cardinality:

| Condition | Chart Type |
|---|---|
| Date column + numeric column | Line / time-series chart |
| Categorical column (≤20 unique values) + numeric | Bar chart |
| Two numeric columns | Scatter plot |
| Categorical column (≤6 unique values) | Pie chart |
| Single numeric column | Histogram |

A maximum of 8 charts are generated per dataset. Chart configurations are saved as JSON to `s3://datalens-datasets/charts/` and cached in Redis for 5 minutes. The frontend `DynamicChartRenderer` component lazy-loads the appropriate chart library per type.

### Phase 8 — Frontend Build and Performance

All performance checklist targets:

| Metric | Target | Implementation |
|---|---|---|
| Initial bundle | < 400 KB | Vite code-splitting + tree-shaking |
| Page weight | < 1500 KB | Brotli compression via `vite-plugin-compression` |
| TTFB | < 1.3 s | CloudFront edge cache at `ap-south-1` |
| Images | WebP/AVIF | `vite-imagemin` converts at build time |
| Fonts | < 300 KB WOFF2 | Outfit variable font, single file, preloaded |
| Offline support | Service Worker | `vite-plugin-pwa` with Workbox shell caching |
| Critical CSS | Inlined | Vite inlines critical CSS in `<head>` |

### Phase 9 — Database Design and Query Patterns

PostgreSQL on RDS t3.micro with RDS Proxy for Lambda connection pooling (SQLAlchemy `QueuePool`, `pool_size=2`).

All queries follow these rules:
- No `SELECT *` — columns are always explicitly listed
- Keyset pagination: `WHERE created_at < cursor ORDER BY created_at DESC LIMIT 20` (no `OFFSET`)
- All inputs go through SQLAlchemy ORM parameterized queries — no raw SQL string construction
- Slow query logging at `log_min_duration_statement = 200ms`

Redis cache TTLs: analytics results 5 minutes, ML results 30 minutes, user sessions 15 minutes.

### Phase 10 — Monitoring, Logging, and CI/CD

Structured JSON logging via `structlog` with a sanitization processor that redacts any key matching `password`, `token`, `secret`, or `authorization` before writing to CloudWatch. Debug mode is gated by `ENV=prod` check; error details are never included in HTTP response bodies.

CloudWatch budget alarms fire at $5, $8, and $10 per month.

---

## API Reference

All endpoints require a Cognito JWT `Authorization: Bearer <token>` header except `/auth/signup` and `/auth/login`.

| Method | Path | Lambda | Description |
|---|---|---|---|
| POST | `/auth/signup` | auth | Register a new user |
| POST | `/auth/login` | auth | Authenticate and receive JWT tokens |
| POST | `/auth/refresh` | auth | Exchange refresh token for new access token |
| GET | `/datasets` | datasets | List all datasets for the authenticated user |
| POST | `/upload` | datasets | Request a pre-signed S3 upload URL |
| DELETE | `/dataset/{id}` | datasets | Delete a dataset and its associated ML results |
| GET | `/insights/{dataset_id}` | analytics | Retrieve ML insight results |
| GET | `/charts/{dataset_id}` | analytics | Retrieve recommended chart configurations |
| GET | `/forecast/{dataset_id}` | analytics | Retrieve Prophet forecast for a dataset |

---

## ML Pipeline

```
POST /upload
    │
    ▼
Lambda issues presigned S3 URL (5 min TTL)
    │
    ▼
Client uploads file directly to S3
    │
    ▼
S3 Event triggers Dataset Lambda
    │
    ├── python-magic MIME detection
    ├── pandas streaming parse (10,000-row chunks)
    ├── Great Expectations validation suite
    │       └── if score < 80% → block + notify user
    ├── dbt: stg_dataset.sql + mart_analytics.sql + mart_ml_features.sql
    └── Save as Parquet to s3://datalens-datasets/processed/
    │
    ▼
SQS message → ML Lambda (async)
    │
    ├── IsolationForest anomaly detection
    ├── Prophet time-series forecast
    └── Results serialized → Claude API → AI insights (SSE stream)
```

---

## Security

| Control | Implementation |
|---|---|
| Authentication | AWS Cognito JWT. Basic Auth rejected at middleware level |
| Login lockout | Redis counter: 5 attempts → 15-minute lockout |
| Transport security | HSTS `max-age=31536000; includeSubDomains` via CloudFront |
| XSS prevention | CSP with per-request nonces via CloudFront response headers |
| Clickjacking | `X-Frame-Options: DENY` |
| Fingerprinting | `X-Powered-By` and `Server` headers removed |
| IDOR prevention | All primary keys are UUIDs (`uuid_generate_v4()`) |
| Rate limiting | API Gateway 1000 req/s throttle + per-user Redis counter |
| SQL injection | SQLAlchemy ORM parameterized queries only |
| XXE | XML parsing disabled; Pydantic validates all inputs |
| File upload | MIME magic-byte detection ignores file extensions |
| Secrets | Never logged; sensitive keys redacted by structlog processor |
| SAST | CodeQL analysis on every push to `main` |
| Dependency scanning | `pip-audit` (Python CVEs) + `npm audit` in CI |

---

## Database Schema

Core tables in PostgreSQL (all primary keys are UUID):

```sql
-- Users managed by Cognito; local table for metadata
CREATE TABLE users (
    id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    cognito_sub TEXT UNIQUE NOT NULL,
    email       TEXT NOT NULL,
    created_at  TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE datasets (
    id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id     UUID REFERENCES users(id) ON DELETE CASCADE,
    filename    TEXT NOT NULL,
    row_count   INTEGER,
    status      TEXT CHECK (status IN ('processing','ready','failed')),
    s3_key      TEXT NOT NULL,
    created_at  TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE ml_jobs (
    id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    dataset_id  UUID REFERENCES datasets(id) ON DELETE CASCADE,
    model_type  TEXT CHECK (model_type IN ('forecast','anomaly','cluster')),
    status      TEXT CHECK (status IN ('queued','running','done','failed')),
    results     JSONB,
    created_at  TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE ai_insights (
    id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    ml_job_id   UUID REFERENCES ml_jobs(id) ON DELETE CASCADE,
    insight     TEXT NOT NULL,
    created_at  TIMESTAMPTZ DEFAULT NOW()
);
```

All queries paginate via keyset: `WHERE created_at < :cursor ORDER BY created_at DESC LIMIT 20`.

---

## Frontend

### DynamicChartRenderer

The `DynamicChartRenderer` component lazy-loads the appropriate chart library based on the JSON config returned by `/charts/{dataset_id}`:

```typescript
// src/components/charts/DynamicChartRenderer.tsx
const chartComponents = {
  line      : lazy(() => import('./LineChart')),
  bar       : lazy(() => import('./BarChart')),
  scatter   : lazy(() => import('./ScatterChart')),
  pie       : lazy(() => import('./PieChart')),
  histogram : lazy(() => import('./Histogram')),
};
```

### State Management

- Zustand stores: `authStore`, `datasetStore`, `mlStore`
- React Query handles all server state: caching, background refetch, stale-while-revalidate

### PWA

`vite-plugin-pwa` with Workbox precaches the app shell for offline access. The service worker is registered automatically in production builds.

---

## CI/CD Pipeline

GitHub Actions workflow triggers on every push to `main`:

```
Push to main
    │
    ├── CodeQL SAST scan
    ├── pip-audit (Python CVE scan)
    ├── npm audit (Node CVE scan)
    ├── pytest (lambdas/ — minimum 70% coverage)
    ├── npm run lint + npm run test:ci
    ├── npm run build + bundlesize check
    │
    ├── sam build + sam deploy
    │   └── Stack: datalens-prod, Region: ap-south-1
    │
    └── aws s3 sync dist/ s3://datalens-frontend
        └── aws cloudfront create-invalidation --paths "/*"
```

AWS credentials are stored as GitHub Actions secrets (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`). The CloudFront distribution ID is stored as `CF_ID`.

---

## Environment Variables

### Frontend (`.env.example`)

```
VITE_API_BASE_URL=https://api.datalens.app
VITE_AWS_REGION=ap-south-1
VITE_COGNITO_USER_POOL_ID=ap-south-1_XXXXXXX
VITE_COGNITO_CLIENT_ID=XXXXXXXXXXXXXXXXXX
VITE_SENTRY_DSN=https://xxx@sentry.io/xxx
VITE_CLAUDE_INSIGHTS=true
```

### Backend (`.env.example`)

```
ENV=prod
AWS_REGION=ap-south-1
COGNITO_USER_POOL_ID=ap-south-1_XXXXXXX
S3_DATASETS_BUCKET=datalens-datasets
S3_FRONTEND_BUCKET=datalens-frontend
RDS_HOST=datalens.xxxx.ap-south-1.rds.amazonaws.com
RDS_PORT=5432
RDS_DB=datalens
RDS_USER=datalens_app
RDS_PASSWORD=<stored in SSM Parameter Store>
REDIS_URL=rediss://xxxx.upstash.io:6379
REDIS_TOKEN=<stored in SSM Parameter Store>
ANTHROPIC_API_KEY=<stored in SSM Parameter Store>
SQS_ML_QUEUE_URL=https://sqs.ap-south-1.amazonaws.com/xxxx/datalens-ml
```

Never commit actual values. Secrets are injected at Lambda runtime from AWS SSM Parameter Store.

---

## Getting Started

### Prerequisites

- AWS CLI configured with a profile for `ap-south-1`
- AWS SAM CLI installed
- Node.js 20 and Python 3.11
- An Anthropic API key

### Backend setup

```bash
git clone https://github.com/your-org/datalens-backend
cd datalens-backend
cp .env.example .env          # fill in values
pip install -r requirements.txt
sam build
sam deploy --guided           # creates all AWS resources on first run
```

### Frontend setup

```bash
git clone https://github.com/your-org/datalens-frontend
cd datalens-frontend
cp .env.example .env.local    # fill in values
npm install
npm run dev                   # local dev server

# Regenerate shared types after any backend API change
npx openapi-typescript https://api.datalens.app/openapi.json -o src/types/api.types.ts

npm run build                 # production build
aws s3 sync dist/ s3://datalens-frontend --delete
```

### Local Lambda testing

```bash
sam local start-api --port 3001
# Frontend VITE_API_BASE_URL=http://localhost:3001
```

---

## Validation Checklist

All 40 checklist items are implemented and mapped to a specific phase.

| Item | Phase | Status |
|---|---|---|
| Page weight < 1500 KB | Phase 8 | Done |
| TTFB < 1.3 s | Phase 3 + 8 | Done |
| Brotli/Gzip compression | Phase 8 | Done |
| HTTP cache headers | Phase 3 + 8 | Done |
| Lazy load images | Phase 8 | Done |
| WebP/AVIF images | Phase 8 | Done |
| WOFF2 fonts < 300 KB | Phase 8 | Done |
| Service Workers | Phase 8 | Done |
| Inline critical CSS | Phase 8 | Done |
| CDN for static assets | Phase 3 | Done |
| JWT (no Basic Auth) | Phase 4 | Done |
| Login lockout | Phase 4 | Done |
| HSTS header | Phase 4 | Done |
| CSP header | Phase 4 | Done |
| X-Frame-Options DENY | Phase 4 | Done |
| Remove fingerprinting headers | Phase 4 | Done |
| UUIDs in URLs (not ints) | Phase 4 + 9 | Done |
| Rate limiting | Phase 3 + 4 | Done |
| Pre-signed S3 URLs | Phase 5 | Done |
| SQL injection prevention | Phase 9 | Done |
| XXE prevention | Phase 4 + 5 | Done |
| Format detection (CSV/XLSX/JSON/Parquet) | Phase 5 | Done |
| Lambda size limit < 512 MB | Phase 6 | Done |
| IsolationForest anomaly detection | Phase 6 | Done |
| Prophet forecasting | Phase 6 | Done |
| Chart heuristics (5 types) | Phase 7 | Done |
| Cardinality limits (bar ≤20, pie ≤6) | Phase 7 | Done |
| DynamicChartRenderer component | Phase 7 + 8 | Done |
| Connection pooling | Phase 9 | Done |
| Keyset pagination (no OFFSET) | Phase 9 | Done |
| No SELECT * | Phase 9 | Done |
| Redis caching | Phase 9 | Done |
| Slow query logging | Phase 9 | Done |
| Structured logging (sanitised) | Phase 10 | Done |
| Debug mode OFF in production | Phase 10 | Done |
| CI/CD: SAST + dependency scan | Phase 10 | Done |
| CloudWatch budget alarms | Phase 10 | Done |
| dbt transformation | Phase 5 + 6 | Done |
| Great Expectations validation | Phase 5 | Done |
| AI insights (Claude API) | Phase 6 | Done |

---

## License

This project is submitted as a final-year academic project. All AWS service usage falls within free-tier limits at student scale. The Claude API is used under Anthropic's standard API terms.

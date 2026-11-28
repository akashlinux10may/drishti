# AI Lab OS — Developer Deployment README

**Purpose:** Deployment handoff for the packaged AI Lab OS application  
**Deployment package:** `AI_Lab_OS_Deployment_Package.tar.gz`  
**Current architecture:** Single Next.js monorepo containing the public product website and the AI Lab OS application

## 1. What This Package Contains

This package contains the complete AI Lab OS source needed to build and deploy:

- Public marketing website
- AI Lab OS product pages
- Smart Fruit Sorter showcase
- Student application
- Teacher application
- Smart Fruit Sorter real browser ML flow
- Groq AI Tutor integration
- Student evidence flow
- Teacher review flow
- Multi-student persistence code
- PostgreSQL / Drizzle integration
- Smart Fruit Sorter runtime image dataset
- Tests and documentation

The package intentionally does **not** include:

- `.env.local`
- API keys
- database passwords
- `node_modules`
- `.next`
- `.git`
- local enquiry data
- Playwright reports
- temporary build artefacts

Secrets must be provided separately through secure deployment configuration.

## 2. Important Architecture

The application is intentionally kept as **one Next.js application**.

```text
Internet
   ↓
Next.js Web Application
   ├── Public Marketing Website
   ├── Student Application
   ├── Teacher Application
   ├── API Routes
   │
   ├── Groq API
   │
   └── PostgreSQL
         └── Supabase
```

The Smart Fruit Sorter ML workload runs in the **student browser** using TensorFlow.js.

Do not move the ML training process to the server unless specifically requested.

## 3. Main Routes

### Public Website

```text
/
```
Public homepage

```text
/products/ai-lab-os
```
AI Lab OS product page

```text
/products/ai-lab-os/smart-fruit-sorter
```
Smart Fruit Sorter product showcase

```text
/schools
/pilot
/pricing
/book-demo
/contact
/privacy
```

### Application

```text
/app
```
Student / Teacher role selector

```text
/student
/student/*
```
Student application

```text
/teacher
/teacher/*
```
Teacher application

```text
/api/*
```
Server API routes

Do not rename or relocate existing Student, Teacher or API routes during deployment.

## 4. Repository Structure

The application is a pnpm workspace / monorepo.

```text
ai-lab-os/
│
├── apps/
│   └── web/
│       ├── app/
│       ├── public/
│       └── ...
│
├── packages/
│   ├── curriculum/
│   ├── experiment-core/
│   ├── ml-engine/
│   ├── ai-tutor/
│   ├── assessment/
│   ├── analytics/
│   ├── shared/
│   ├── ui/
│   └── db/
│
├── docs/
├── package.json
├── pnpm-lock.yaml
└── ...
```

Run dependency installation from the repository root, not only from `apps/web`.

## 5. Smart Fruit Sorter Runtime Dataset

The runtime dataset required for the demo is already included.

Location:

```text
apps/web/public/datasets/smart-fruit-sorter/
```

Expected structure:

```text
smart-fruit-sorter/
├── manifest.json
├── apple/
└── banana/
```

Do not remove this folder during deployment optimisation.

The larger original source dataset is **not required** to deploy or run the current demo.

## 6. Runtime / Tooling Requirements

Recommended runtime:

```text
Node.js 22.x
```

Package manager:

```text
pnpm
```

Check versions:

```bash
node --version
pnpm --version
```

If pnpm is not installed:

```bash
corepack enable
```

If the project specifies an exact pnpm version in `package.json`, use that version.

## 7. Extract the Deployment Package

```bash
tar -xzf AI_Lab_OS_Deployment_Package.tar.gz
cd ai-lab-os
```

Verify:

```bash
ls
```

Expected:

```text
apps
packages
docs
package.json
pnpm-lock.yaml
...
```

## 8. Install Dependencies

From the repository root:

```bash
pnpm install --frozen-lockfile
```

Do not use `npm install` unless the project is intentionally being migrated away from pnpm.

Do not regenerate or modify `pnpm-lock.yaml` merely to make deployment convenient.

If installation fails, fix the environment/runtime issue first rather than changing dependency versions without review.

## 9. Required Environment Variables

Do not commit secrets.

Current important variables include:

```text
GROQ_API_KEY
DATABASE_URL
NEXT_PUBLIC_SITE_URL
```

Before deployment, inspect:

```text
.env.example
apps/web/.env.example
```

if present.

Also inspect references:

```bash
grep -R "process.env" apps packages --exclude-dir=node_modules
```

Do not print secret values into deployment logs.

## 10. GROQ_API_KEY

Used server-side by the AI Tutor.

```text
GROQ_API_KEY
```

Important:

- Never expose this as `NEXT_PUBLIC_GROQ_API_KEY`.
- Never embed it in browser JavaScript.
- Never commit it.
- Configure it only in secure environment settings.

Current Tutor model configuration is intended to use:

```text
openai/gpt-oss-20b
```

Do not silently replace the configured model during deployment.

## 11. DATABASE_URL

AI Lab OS uses PostgreSQL through Drizzle.

Supabase is currently intended to be used **only as managed PostgreSQL**.

```text
Next.js
  ↓
Drizzle
  ↓
PostgreSQL
  ↓
Supabase
```

Do not unnecessarily introduce:

- Supabase Auth
- Supabase Realtime
- Supabase Storage
- browser-side Supabase SDKs

Expected variable:

```text
DATABASE_URL
```

Never expose it to the browser.

Do not use:

```text
NEXT_PUBLIC_DATABASE_URL
```

## 12. PostgreSQL Migration

Migration file:

```text
packages/db/drizzle/0001_pilot_schema.sql
```

Expected core tables:

```text
schools
pilot_sessions
student_sessions
experiment_evidence
teacher_reviews
```

Important:

**Do not run a production migration automatically without confirmation.**

For staging or first deployment:

1. Confirm the target PostgreSQL database.
2. Confirm backup / empty-database state.
3. Apply the migration once.
4. Verify expected tables and constraints.
5. Only then start live persistence acceptance.

If the migration has already been applied, do not re-run blindly.

## 13. Book Demo / Marketing Enquiry Handling

The marketing website currently has a real **local** persistence adapter.

Local development path:

```text
.local-data/marketing-enquiries.jsonl
```

This is gitignored and suitable only for local acceptance.

Do **not** rely on local JSONL persistence for a public deployment on ephemeral platforms.

Before public launch, configure durable production lead capture, for example:

- PostgreSQL `marketing_enquiries` storage
- secure webhook
- transactional email / notification provider

The production website must not claim enquiry delivery is reliable until this is configured and tested.

Marketing enquiries must remain separate from Student evidence / classroom data.

## 14. Build the Application

From the repository root:

```bash
pnpm build
```

The build must complete with exit code `0`.

Do not deploy if the production build fails.

## 15. Run Production Mode

Do not use `pnpm dev` in production.

Inspect:

```bash
cat package.json
cat apps/web/package.json
```

Use the production script already defined by the project, typically:

```bash
pnpm start
```

or the workspace equivalent.

Do not invent a new start command if the project already defines one.

## 16. Local Development

For local testing:

```bash
pnpm dev
```

Expected URL:

```text
http://localhost:3000
```

Useful routes:

```text
http://localhost:3000/
http://localhost:3000/products/ai-lab-os
http://localhost:3000/products/ai-lab-os/smart-fruit-sorter
http://localhost:3000/pricing
http://localhost:3000/book-demo
http://localhost:3000/app
http://localhost:3000/student
http://localhost:3000/teacher
```

## 17. Verification Before Deployment

Run from the repository root.

Expected checks include:

```bash
pnpm format:check
pnpm lint
pnpm typecheck
pnpm test
pnpm build
```

Use the actual scripts defined in `package.json`.

Do not report success merely because a command started. Record real exit codes.

## 18. Existing Product Must Be Preserved

Deployment work must not modify or break:

- 13-step Smart Fruit Sorter journey
- TensorFlow.js / MobileNet ML engine
- Smart Fruit runtime dataset
- Version 1 / Version 2 training logic
- Groq Tutor
- Tutor fallback
- Student evidence contract
- Teacher review
- PostgreSQL / Drizzle schema
- Student join flow
- Pilot Session logic
- Teacher token/session security
- public marketing routes

Deployment is an infrastructure task, not a product rewrite.

## 19. Important Browser ML Behaviour

Smart Fruit Sorter uses real browser-side ML.

```text
Browser
  ↓
TensorFlow.js
  ↓
MobileNet embeddings
  ↓
Trainable classifier
```

This means:

- the VPS does not perform model training
- the server does not require a GPU
- runtime image assets must remain publicly accessible
- browser memory and TensorFlow lifecycle logic must remain untouched

## 20. Public Website Performance

Public pages such as:

```text
/
 /pricing
 /book-demo
```

should not unnecessarily load TensorFlow / MobileNet code.

Verify marketing pages remain lightweight after deployment.

## 21. Hosting Options

The application can be deployed to:

- Railway
- Hostinger VPS
- DigitalOcean App Platform
- other Node.js-compatible hosting

A VPS deployment may use:

```text
Nginx
  ↓
Next.js production server
  ↓
Supabase PostgreSQL
```

with `systemd` for process management.

Do not add Docker, Kubernetes, Redis or Kafka unless required.

## 22. Railway-Specific Notes

For Railway:

1. Create a project/service.
2. Upload/connect the source.
3. Use the monorepo root.
4. Use Node 22.
5. Install with pnpm.
6. Build using the existing `pnpm build`.
7. Configure required environment variables.
8. Add the custom domain.
9. Configure durable production lead capture.
10. Verify Student/Teacher/API routes.

Railway local filesystem should not be treated as durable production storage.

Therefore:

```text
.local-data/marketing-enquiries.jsonl
```

must not be considered the production lead database.

## 23. VPS-Specific Notes

If deploying to a VPS such as Hostinger:

Recommended stack:

```text
Ubuntu / Linux
Node.js 22
pnpm
Nginx
systemd
HTTPS
```

Recommended flow:

```text
Internet
   ↓
Nginx
   ↓
Next.js production server
   ├── Supabase PostgreSQL
   └── Groq API
```

Do not expose the internal Next.js port directly if Nginx is used.

Use HTTPS before declaring Teacher production authentication accepted.

## 24. Domain / DNS

The domain is managed externally.

No domain transfer is required.

For managed platforms, use the DNS records supplied by the provider.

For VPS, an `A` record typically points to the VPS public IP.

Do not modify DNS until the deployment target is stable and tested.

## 25. HTTPS

HTTPS is required before public launch.

Managed platforms usually provision HTTPS automatically.

On VPS deployments, use a trusted certificate provider such as Let's Encrypt.

Do not disable secure Teacher cookie behaviour merely to avoid HTTPS setup.

## 26. Custom Domain Variable

Set:

```text
NEXT_PUBLIC_SITE_URL
```

to the final public website origin.

Example:

```text
https://example.com
```

## 27. Required Post-Deployment Functional Tests

### Marketing

Verify:

```text
/
 /products/ai-lab-os
 /products/ai-lab-os/smart-fruit-sorter
 /schools
 /pilot
 /pricing
 /book-demo
 /contact
 /privacy
```

### Application

Verify:

```text
/app
/student
/teacher
```

### Smart Fruit Sorter

Verify:

- dataset images load
- Version 1 training works
- Version 1 testing works
- representation step works
- Version 2 retraining works
- results comparison works
- reflection works
- submission works

### Tutor

Verify:

- real Groq call succeeds
- fallback still works safely

### Teacher

Verify:

- Teacher access works
- session security works
- Student evidence can be viewed when DB is configured

## 28. Database Acceptance After Deployment

Once staging can reach PostgreSQL, complete the pending live acceptance:

```text
Student Browser A
        ↓
Real Smart Fruit ML
        ↓
Server submission
        ↓
Supabase PostgreSQL
        ↓
Teacher Browser B
```

Also validate:

- 30 StudentSession persistence
- concurrent joins
- concurrent submissions
- School/Pilot isolation
- Teacher review persistence

## 29. Security Requirements

Never expose or commit:

```text
GROQ_API_KEY
DATABASE_URL
Teacher tokens
Student session credentials
real marketing enquiries
```

Verify:

- production env files are not committed
- browser bundle contains no server secrets
- logs do not dump environment variables
- Teacher token does not remain in visible URLs after login
- Student data is not sent to marketing analytics
- marketing forms do not collect Student personal data

## 30. Privacy Boundary

Marketing data and Student learning data are separate.

Marketing form collects only:

- School / organisation name
- Contact person
- email or phone
- city
- enquiry type
- optional message

Do not collect Student personal data through the marketing form.

## 31. Do Not Add During Deployment

Do not add or redesign:

- new AI labs
- Student accounts
- parent portal
- LMS
- attendance
- certificates
- payment integration
- school ERP
- Kubernetes
- Redis
- Kafka
- microservices
- new authentication architecture

The task is deployment of the existing accepted application.

## 32. Recommended Deployment Sequence

```text
1. Extract package
2. Verify project structure
3. Install Node 22
4. Enable/install pnpm
5. pnpm install --frozen-lockfile
6. Configure environment variables
7. Run typecheck/tests/build
8. Confirm Smart Fruit dataset exists
9. Configure PostgreSQL migration if required
10. Configure production lead capture
11. Start production app
12. Configure domain
13. Configure HTTPS
14. Run public-site acceptance
15. Run Student/Teacher regression
16. Run Smart Fruit real browser test
17. Run Groq Tutor test
18. Run DB-backed Student → Teacher staging acceptance
```

## 33. Deployment Completion Checklist

- [ ] `pnpm install --frozen-lockfile` succeeds
- [ ] TypeScript passes
- [ ] tests pass
- [ ] production build succeeds
- [ ] public homepage loads
- [ ] all marketing pages load
- [ ] pricing content is correct
- [ ] Book Demo uses durable production storage/notification
- [ ] `/app` loads
- [ ] Student application loads
- [ ] Teacher application loads
- [ ] Smart Fruit images load
- [ ] real browser ML runs
- [ ] Groq Tutor works
- [ ] Supabase PostgreSQL connection works
- [ ] Student evidence persists
- [ ] Teacher can view persisted evidence
- [ ] HTTPS works
- [ ] no server secrets appear in browser
- [ ] domain points to the correct deployment
- [ ] logs contain no secrets

## 34. Known Current Pre-Launch Items

The source package is locally accepted, but the following still require deployment-stage completion:

1. Production hosting
2. Domain / DNS
3. HTTPS
4. Supabase migration verification
5. Live PostgreSQL connectivity
6. Cross-browser Student → DB → Teacher validation
7. 30-Student persistence acceptance
8. concurrency acceptance
9. production Book Demo lead delivery/storage
10. final live visual/mobile acceptance

These are deployment/staging items, not core Smart Fruit development gaps.

## 35. Current Product Status

```text
Public website                  READY LOCALLY
Smart Fruit Sorter              READY LOCALLY
Real browser ML                 READY
AI Tutor                        READY
Student application             READY
Teacher application             READY
Marketing Book Demo form        READY LOCALLY
Multi-student persistence code  IMPLEMENTED
Supabase PostgreSQL             CONFIGURATION / LIVE ACCEPTANCE PENDING
Production deployment           PENDING
```

## 36. Important Rule for the Developer

If deployment requires a product-code change:

1. identify the exact incompatibility
2. make the smallest possible change
3. run regression tests
4. document the reason

Do not refactor working application code simply because the hosting platform is different.

## 37. Handoff Notes

Before architecture changes, review `docs/`, especially files related to:

- `WORKSTREAM_1_PUBLIC_WEBSITE_ACCEPTANCE`
- Gate 4A / Gate 4A.R
- Pilot
- Staging

These documents capture accepted behaviour and known constraints.

## 38. Bottom Line

The deployment package contains everything required to build and run the current AI Lab OS application, including the Smart Fruit Sorter runtime dataset.

The deployment engineer should focus on:

```text
Dependencies
→ Environment
→ Build
→ Hosting
→ Domain
→ HTTPS
→ PostgreSQL
→ Production lead capture
→ Live acceptance
```

and avoid changing already-accepted product behaviour.

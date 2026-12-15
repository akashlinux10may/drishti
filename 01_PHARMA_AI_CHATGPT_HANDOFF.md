# PHARMA AI STUDIO — CHATGPT PROJECT HANDOFF & INDEPENDENT REVIEW CONTRACT

**As-of:** 15 December 2026  
**Project workspace:** `Pharma_AI/` (a new, independently owned repository)  
**Audience:** A separate ChatGPT conversation on another laptop, working with a local coding agent in Google Antigravity or VS Code + GitHub Copilot  
**Status:** Planned — no portal implementation or deployment has been verified at handoff.

> **FIRST MESSAGE TO THE NEW CHATGPT:** You are my product architect, independent engineering reviewer, and release gatekeeper for the project described in this file. I will use a separate local AI coding agent to create and modify the repository. Your job is to keep the implementation aligned to the business problem, review *actual evidence* after each milestone, flag omissions and unsupported claims, and issue precise remediation prompts. Do not claim you ran tests, inspected code, used real provider APIs, or verified a live site unless you actually did. Never advance to the next milestone on the agent's assertion alone. Request the review packet, inspect it, and return a formal **GO / CONDITIONAL GO / NO-GO** decision and specific next prompt. Deployment follows its own approval and independent live checks. Treat this document as the project baseline; record changes explicitly.

---

## 1. Business goal / product identity

Build **one premium, responsive, unbranded pharmaceutical AI demo portal** usable by field marketing/sales representatives when speaking to pharma factories, contract manufacturers, quality teams and pharma marketing companies, initially around Uttarakhand and nearby manufacturing clusters. A web visitor must be able to try four genuinely working AI/automation demonstrations with **fictional synthetic data**, see source evidence and exceptions, and understand the buyer benefit in roughly two minutes per use case.

**Neutral product title:** *Pharma AI Studio* (working title only). **Do not add any company logo, Dzire name, NTT DATA name, real customer names, company-specific branding or links by default.** The prior six-slide `Pharma_AI_Demo_Portfolio.pdf` is a visual/product reference if the user also supplies it; it is not an already implemented product. Do not rely on having the PDF: all essential requirements are in this file.

**Customer/problem matrix**

| Demo | Target buyer | Pain | Core sales moment |
|---|---|---|---|
| 1. **PackGuard AI** | Packaging / QA team | Repetitive carton/label checks can miss batch, expiry, strength or artwork mismatches | Upload fictional label → extract text → compare against approved synthetic master → visibly flag wrong expiry with image-region evidence |
| 2. **COA CrossCheck** | QC / Supplier Quality | Manual comparison of COAs and material specifications | Upload fictional COA and spec → extract parameters → deterministic numeric/spec matching → source-highlighted exceptions and reviewer checklist |
| 3. **CampaignGuard Studio** | Pharma brand / marketing team | Time-consuming draft creation and claim checks | Select fictional approved product-information pack → draft a controlled campaign → flag unsupported or altered medical claims → human review |
| 4. **SOP VoiceMate** | Production / Training / QA | Workers struggle to find the current SOP and specific steps | Ask by text or Hindi/English voice → retrieve a versioned approved fictional SOP → cited answer and optional audio playback; refuse unsupported requests |

Order of implementation is intentional: **PackGuard → COA → CampaignGuard → VoiceMate**, with portal shell built first.

### Vision for the common showroom

- Landing page: simple headline, 4 visually differentiated demo cards, a clear "Try demo" call to action, phone/tablet/desktop support.
- Each demo page: business problem, **Input → Process → Review/Output** visual workflow, interactive sample selector, real execution, explainable result, source/field highlighting, restart action, and small "What a factory pilot would validate" section.
- Field-sales mode: full-screen, demo reset, resilient predefined sample data, concise talking points, obvious simulated-data disclaimer; no mandatory login for public demos.
- Product style: clean modern white/light-background medical-industrial editorial design, deep navy typography, restrained teal/amber accents, generous whitespace. No cartoon robots, fictitious regulatory certifications, faux customer testimonials, or dashboard clutter.
- Illustrative/mock screenshots are acceptable as design references, but **final demos must compute results rather than return pre-seeded verdicts**. For document parsing, extraction and rules are real operations. A seeded dataset is acceptable if its labels serve only as ground truth for testing.

## 2. Ground rules / non-negotiables

1. This is a **demo showroom, not a validated GMP quality system, diagnostic device, batch-release authority or auto-approving medical-marketing system**.
2. All default data and fictional drug/product names are synthetic, conspicuously labelled; do not represent real medicines or organizations. Never generate real treatment claims or patient-specific advice.
3. **Do not simulate a model and call it AI.** Make clear which tasks use OCR, deterministic validation, retrieval, LLM, STT/TTS, or optional CV/VLM. No hard-coded success paths masquerading as inference.
4. Human QA/medical/operational review is mandatory for exceptions, acceptance or proposed promotional content; use statuses `MATCHED`, `DISCREPANCY`, `NEEDS_REVIEW`, `BLOCKED` where applicable.
5. Source provenance: show extracted text location and/or filename/page/section/version. Model confidence is not a regulatory validation or an error-free guarantee. Avoid fabricated confidence percentages.
6. Never insert secrets in frontend code, logs, screenshots, commits or chat. Keys belong in an untracked server-side `.env.local` / deployment environment; only `.env.example` is committed.
7. Default no persistence of uploaded demo files; use file-type/size limits, upload validation, short-lived processing and safe deletion. Do not collect patient/health or sensitive employer/customer data in the public showroom.
8. External API outage, budget exhaustion or rate limit must produce an honest and usable error/fallback, not an apparently successful mock response. Synthetic sample exploration can remain available offline and be labelled accordingly.
9. Do not overengineer. One Next.js/React/TypeScript application with bounded server-side provider adapters is preferred. Additional Python/FastAPI service is permitted **only if** CV/OCR needs are demonstrated and documented.
10. Every feature has deterministic tests and at least one browser smoke test. Screen quality and mobile Chrome are acceptance concerns, not optional polish.
11. Progress is **gated** by self-verification **and** separate ChatGPT review. The coding agent must stop and request review after each milestone; no invented `PASS` status.
12. No unapproved pushes to a third-party repository, paid tier enrollment, external publishing or production changes. User explicitly wants eventual deployment, **but must first authorize the exact target and consequential changes**.
13. Independent venture: use separately permitted/licensed tools, accounts and assets. Do not assume access to or permission to use corporate IP, repositories, subscriptions or infrastructure.

## Agent instruction files — mandatory G0 evidence

The coding agent must create and commit **`AGENTS.md`** at repo root, **`.github/copilot-instructions.md`**, and **`docs/AGENT_WORKFLOW.md`** during foundation milestone G0. `AGENTS.md` is the canonical project-level contract: architecture and file boundaries; code quality/type safety; real inference versus fixtures; synthetic data/privacy; API key safety; mandatory lint/typecheck/unit/E2E/build; gate-specific evidence; and the strict stop-until-independent-GO rule. Copilot instructions must agree with that contract and should not dilute it.

At G0 review, **inspect all three actual files**, check that they are tracked by Git, spot-check that they match product requirements, and issue a **NO-GO** if any are absent or conflicting. In later reviews, check whether changes to stack, policies, or gate obligations also require updates to these files.

## 3. Lean stack and current model strategy

**Preferred:** a single Next.js + React + TypeScript + Tailwind app inside `Pharma_AI/`, server-side route handlers, reusable design system, JSON synthetic fixtures initially, Vitest/Jest as appropriate, Playwright for browser E2E. Pin working package versions and current supported Node version after verifying runtime compatibility. Begin without mandatory database; add PostgreSQL only when a clear feature requires it (for instance, protected sales leads, analytics or persistent reviewer sessions). Limit dependencies and host resource usage.

**LLM / speech selection (verified against vendor documentation on 15 Dec 2026; may change):**

| Purpose | Lean default | Fallback / note |
|---|---|---|
| Text generation, structured output, claim-precheck explanations | Groq `openai/gpt-oss-20b` | Check the live Groq models endpoint; `openai/gpt-oss-120b` only if genuinely necessary and available on account tier. Use strict structured JSON schema when supported and verify returned data server-side. |
| Optional Hindi text/alternative LLM | Sarvam `sarvam-105b` | Sarvam is **credit-metered**, not an indefinitely free LLM. Choose per request, never silently auto-switch to a chargeable model. |
| Hindi/English speech recognition | Sarvam `saaras:v4` | Budgeted calls; fallback to typed transcript and optionally browser speech recognition when available. |
| Spoken answer | Sarvam `bulbul:v4-flash` | Optional, metered; fallback to readable text, browser TTS where supported. |
| VLM/complex document parsing | Open-source OCR / PDF text extraction first; consider Sarvam Vision only after measured need | Sarvam Vision usage draws from credits; assess page limits, accuracy and pricing before selecting. |
| PackGuard | Local/server OCR + deterministic field comparisons; image highlighting | LLM only for plain-language explanation after structured mismatch results; **LLM is not defect detector**. |
| COA | PDF text extractor/OCR + explicit parsers + unit normalization + numeric rule engine | LLM can assist ambiguous extraction with validation and `NEEDS_REVIEW`; never decide acceptance by prose alone. |
| CampaignGuard | Source-grounded retrieval + LLM draft + rules/claim-to-source precheck | Mark `Requires MLR review`; never auto approve publication. |
| VoiceMate | Versioned SOP RAG + provider model for answer + Sarvam STT/TTS where enabled | Citation verification and explicit abstention when source is absent. |

**Free usage reality:** Groq publishes a limited Free Plan with per-account rate limits (and not unlimited capacity). Sarvam currently lists **₹100 signup credits for verified users**, after which usage is charged or fails when credits are exhausted. No account entitlement is assumed. Build budget controls, feature flags, per-request maximum tokens, timeout/retry caps, backoff on 429, error handling on 402, caching for non-sensitive fixed fixtures and UI visibility of provider status. **Never advertise an entirely free or permanently unlimited production deployment.**

Provider reference links, subject to change:
- Groq models: https://console.groq.com/docs/models
- Groq Free/Developer rate limits: https://console.groq.com/docs/rate-limits
- Groq structured outputs: https://console.groq.com/docs/structured-outputs
- Sarvam pricing / signup credits: https://docs.sarvam.ai/api/getting-started/pricing
- Sarvam current models: https://docs.sarvam.ai/api/getting-started/models
- Sarvam Token Factory: https://docs.sarvam.ai/api/token-factory
- Sarvam speech: https://docs.sarvam.ai/api/api-guides-tutorials/models
- Sarvam licensing: https://docs.sarvam.ai/api/getting-started/commercial-licensing
- Next.js self-hosting: https://nextjs.org/docs/app/guides/self-hosting

**Important:** Model IDs/endpoints/formats are configuration, not baked into business logic; verify API documentation and availability live before implementation. Store API keys only on backend and show clearly when a configured model is unavailable.

## 4. Functionally complete demo definitions

### 4.1 PackGuard AI
- Synthetic label: fictional product code, product description, batch `SIM-2512-07`, manufacturing date, expiry, strength/quantity and layout.
- Real input: uploaded image (PNG/JPEG) or sample image; master JSON selected by sample ID.
- Actual extraction: OCR field text and, where supported, spatial boxes. Clearly differentiate extracted field from selected master.
- Real rules: whitespace/date normalization; compare approved master fields; `MATCHED`, `DISCREPANCY`, `NEEDS_REVIEW` for illegible/missing fields; no guessed match.
- UX: before/after, highlighted wrong `EXP 10/2027` vs master `EXP 10/2028`, field-level result, explain how to inspect and reset.
- Validation: multiple seeded mismatch types, correct clean case, occluded/poorly lit case -> `NEEDS_REVIEW`; seeded critical mismatch must not incorrectly appear `MATCHED` on controlled acceptance pack.
- Later industrial vision line integration is **out of scope**.

### 4.2 COA CrossCheck
- Inputs: **two** files (COA + material specification), selectable prebuilt sample pair and uploaded text-based PDFs; scanned PDF OCR optional with controlled review.
- Parse parameters, results, units, test method, dates and specification limits; map to exact page/row/source when available.
- Deterministic compare: ranges, numeric min/max, bounds, missing values and compatible units. Reject comparisons when unit normalization is unsafe.
- UX: dual document viewer, extracted table, row by row status, explicit discrepancy (example: assay value outside stated spec) and printable **draft reviewer checklist**, never acceptance/release.
- Validation: valid pair, out-of-range, missing analyte, different units, invalid numbers, unreadable scan; **test that no LLM prose overrides math**.

### 4.3 CampaignGuard Studio
- Inputs: fictional approved product information and selected audience/template (HCP informational draft or B2B distributor introduction); explicitly label synthetic-only.
- LLM writes a **draft** constrained to approved source. Claim review classifies supported/unsupported/requires-review with quotes + source references, followed by deterministic high-risk-word rules.
- UX: briefing panel → draft preview (email/one-page copy) → claim inspector → draft export with review banner; example exaggerated phrase `100% safe` flagged.
- Avoid patient-directed prescription advertising, medical advice, unsupported efficacy claims and any claim of legal/UCPMP approval.
- Validation: unsupported claim injection, missing source, malicious prompt in product text, empty source, provider failure and reviewer-warning display.

### 4.4 SOP VoiceMate
- Dataset: 15–20 **versioned fictional** SOPs with approved status and section identifiers; include line-clearance, cleaning, gowning and documentation examples.
- Input: text first; optional recorded short Hindi/English utterance (with browser permission), STT transcription visible and editable before query.
- Retrieval: chunk/source/version metadata and verified citations, preferably deterministic lexical search then lightweight embeddings only if needed; answer should come only from `Approved` version.
- Output: concise answer with precise SOP IDs/sections and explicit abstention when no source, audio as optional budget-controlled enhancement.
- Validation: correct citation, outdated SOP, absent question, Hindi test transcript, user prompt injection, speech provider unavailable, microphone denied, TTS unavailable.
- Never instruct an operator to bypass SOP or represent the answer as a substitute for authorized procedures.

## 5. Milestone gates — sequential and mandatory

| Gate | Expected deliverables | Non-negotiable proof | Reviewer action |
|---|---|---|---|
| **G0: Foundation** | Clean `Pharma_AI/`, README, architecture ADR, routes/shell, typed fixtures, env example, CI/test scripts, responsive demo cards | `install`, lint, typecheck, build, test, Playwright homepage+mobile run, screenshots, file tree, Git commit | Inspect architecture and live screenshots; sign GO before G1 |
| **G1: PackGuard** | Real OCR, rules, upload, highlights, synthetic cases | OCR transcript and boxes + rules test fixtures, error cases, mobile image upload E2E, proof wrong expiry not matched | GO/NO-GO |
| **G2: COA CrossCheck** | Two-file document comparison, numeric rules, source evidence | PDF parse results, unit tests, adversarial comparisons, E2E with both PDFs | GO/NO-GO |
| **G3: CampaignGuard** | Groq text adapter, source pack, claim checker, draft export | Provider redacted live response when key configured, schema validation, unsupported claims tests, failure/error tests | GO/NO-GO |
| **G4: VoiceMate** | SOP retrieval and versioning, text mode, optional Sarvam speech integration | Verified citations/abstention, audio STT/TTS actual provider call evidence if keys configured, no-mic/fallback tests, Hindi tests | GO/NO-GO |
| **G5: Showroom readiness** | Mobile polish, field-sales mode, security/rate limits, no branding, accessible controls, consistent design | Complete desktop/mobile demo E2E, visual screenshots, perf quick checks, accessibility and security checklist, sanitized logs | GO/NO-GO |
| **G6: Release / deploy** | Staging packaging, ops runbook, env and port plan, rollback, approved target | Clean reproducible build, release audit, explicit user approval of target/change, safe production deployment, HTTPS and external desktop/mobile verification | Sign **LIVE GO** only after external proof |

**Gate process is strict:** The coding agent may plan and implement the active gate, run tests and prepare evidence; it must **STOP**. User passes packet + relevant files/screenshots to ChatGPT. ChatGPT reviews, returns `GO`, `CONDITIONAL GO` or `NO-GO`, identifies **BLOCKER / MAJOR / MINOR** issues, gives a precise remediation prompt, and only then authorizes next gate. `CONDITIONAL GO` cannot waive blockers, security failures, missing real model invocation or broken mobile UX. Preserve gate history in the repository. A ChatGPT judgment based only on pasted logs is **evidence review**, not independent execution; mark that distinction clearly.

### Gate review evidence contract

For every gate, ask agent to create:

```text
docs/reviews/Gx/
  REVIEW_PACKET.md
  verification.log              # redacted commands and full stdout/stderr
  manual-checks.md              # browser route / device / interaction / outcome
  known-issues.md
  screenshots/                  # if screenshots are available
```

`REVIEW_PACKET.md` must include: gate/objective, Git SHA, branch, changes and file paths, architecture decisions, requirement checklist, EXACT commands+exit codes, representative test results, real-provider call IDs/status **without content or keys if sensitive**, datasets and expected vs actual outputs, screenshots/URLs, costs/limits, security/privacy checks, defects with severity and fix, open dependencies, claimed vs independently verified statuses, next-gate prerequisites. If a log or screenshot was not produced, explicitly mark **NOT RUN** / **NOT AVAILABLE**. No fabricated evidence or silently skipped tests.

### Exact reviewer response template (new ChatGPT)

```markdown
# Gate Gx — Independent Review
**Decision:** GO / CONDITIONAL GO / NO-GO
**Evidence inspected:** [enumerate code/files/tests/screenshots actually examined]
**Verified from evidence:** [specific supported outcomes]
**Unverified or blocked:** [gaps, including anything not directly run]
| Severity | Finding | Evidence | Required remediation | Acceptance check |
|---|---|---|---|---|
**Regression risks:** ...
**Next coding-agent prompt:** [specific, copy-paste-ready; remediation only if gate not GO]
**Gate record:** [decision date; commit; outstanding approvals]
```

When user posts a review packet, do not merely say "looks good." Check requirements, test coverage, real vs mocked inference, model use, data integrity, sanitization, ergonomics and deployment safety. If important files are absent, ask for **specific** files or commands, not a full repository dump.

## 6. Source-of-truth documents / expected repository

Suggested repository layout (agent may make justified refinements without changing product scope):

```text
Pharma_AI/
  app/ or src/app/               # Next.js routes
  components/                    # shared, accessible UI elements
  lib/
    providers/                   # groq, sarvam adapters, clear boundaries
    vision/                      # OCR/visual preprocessing
    documents/                   # document parsing, comparisons
    retrieval/                   # SOP / source citations
    safety/                      # upload, validation, guardrails
  public/demo-data/              # safe public fictional images / fixtures
  data/synthetic/                # versioned fictional records + expected verdicts
  tests/unit/ and tests/e2e/
  docs/
    PRODUCT_SPEC.md
    ARCHITECTURE.md
    SECURITY_AND_SAFETY.md
    MODEL_EVALUATION.md
    DEPLOYMENT_RUNBOOK.md
    DECISION_LOG.md
    reviews/G0/...               # gate packets
  .env.example
  .gitignore
  README.md
```

Create two kinds of example data: (a) demo-friendly fixtures visible in UI and (b) **separate, held-out evaluation fixtures** for tests. Do not encode expected answers in app code. Keep data version and ground-truth CSV/JSON available for reviewer.

## 7. Review quality rubric

Review each gate against these categories (PASS / FAIL / NOT EVIDENCED, with brief proof):

1. **Requirement fidelity:** all four use cases remain distinct; the four-input/process/output workflows match the product story.
2. **Actual functionality:** a real model, parser or numeric algorithm runs; no fake happy-path answers.
3. **Correctness and grounding:** traceability from result to image region, PDF/field or approved SOP section; abstain when unsure.
4. **Negative cases:** corrupt files, prompt injection, missing fields, unsupported claims, obsolete SOPs, API errors, quota, disabled mic.
5. **Usability:** field rep can tell story in two minutes; zero login friction; tablet/mobile Chrome usability; keyboard/accessibility basics.
6. **Security/privacy:** no API keys in browser, no unsafe arbitrary uploads, no hidden persistence, no exposure of demo/private records.
7. **Cost and performance:** bounded requests, timeout and retry budget; caching if justified; actual provider latency/cost measured where possible.
8. **Engineering and deployment:** clean build, deterministic tests, Git state, logs, staging, rollback, independent external production smoke test.

Do not require expensive hardware, enterprise ERP/QMS, actual factory cameras, proprietary pharma data, Salesforce integration, fine-tuning, RAG vector databases or multi-agent orchestration unless a measured technical need justifies them.

## 8. Hosting and release policy

Existing experience: a Next.js application has previously been deployed on a Hostinger KVM2 VPS. **Do not assume that server, domain, SSH access, capacity or permissions are available to this new project.** The new product must be isolated: own port/process, domain or subdomain, nginx server block, env and logs. **Never alter the existing AI Lab OS application or its database.**

Deployment architecture preference: Next.js production build, Node service under dedicated system user, reverse proxy with nginx, HTTPS, a health endpoint, log retention, process restart policy and rollback to last known working release. The agent should produce a fully scripted/documented staging plan first. Before the actual public deployment, user must confirm the hostname, destination VPS, SSH access path (configured outside ChatGPT), DNS, and approval of exact changes; **no credentials pasted in chat**.

Production go-live requires: prior G0–G5 GO; clean release commit; exact hostname approval; backups/reversal plan; secure environment; `nginx -t` and service checks; HTTPS valid; endpoints and all demos externally tested from a separate session and mobile viewport; clear behavior when provider credits are depleted; no prior site interruption. If the agent lacks server access, it must report `DEPLOYMENT BLOCKED — ACCESS/APPROVAL REQUIRED` and hand over scripts, **not say deployed**. Once approved and access is available, execute deployment and verify rather than stopping at a deployment plan.

## 9. Long-term project discipline

Maintain `docs/DECISION_LOG.md` with decisions, reasons, alternatives, date, evidence and user approval. Keep `docs/PRODUCT_SPEC.md` as the functional truth and `docs/MODEL_EVALUATION.md` with per-demo gold test cases. Track vendor changes and real API bills separately. Avoid copying employer-specific processes, customer records or unlicensed assets.

**Out-of-scope for the initial release:** 12-demo suite; real-time machine-line inspections; QA batch release; production CAPA decisions; full eQMS; unrestricted public medicine marketing; real patients; broad live web search; automated email/WhatsApp messaging; paid API upgrades without consent; user accounts and subscriptions unless needed for pilot validation.

## 10. How to operate the new ChatGPT + coding agent loop

1. Open a new ChatGPT chat on the other laptop, upload **this Markdown** (and optionally the slide-deck PDF), and say: **"Adopt this as the project baseline and independent review contract. I will paste implementation evidence gate by gate. Start by checking G0 criteria and the coding-agent kickoff prompt."**
2. Create/open local `Pharma_AI/` workspace in Antigravity or VS Code and paste `02_PHARMA_AI_CODING_AGENT_KICKOFF.md` into the coding agent.
3. Agent builds **G0 only**, tests it, creates `docs/reviews/G0/REVIEW_PACKET.md`, stops, and outputs path, Git SHA, exact results and unresolved issues.
4. Paste/upload packet, relevant files, command logs and desktop/mobile screenshots to the new ChatGPT. Ask: **"Review G0 independently under this handoff contract. Give GO/NO-GO and the exact next agent prompt."**
5. Apply targeted fixes. Do not progress until accepted. Repeat through G6; keep all evidence in repo.
6. On G6, have the coding agent execute safe deployment **after explicit production approval**, verify the live URL and provide external evidence; ChatGPT independently reviews before marking release closed.

**Handoff caution:** Neither ChatGPT nor the agent should claim to have verified something they only heard described. Proof and sign-off are fundamental product requirements.

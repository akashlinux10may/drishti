# INITIAL PROMPT FOR ANTIGRAVITY / VS CODE GITHUB COPILOT AGENT

> **Paste the entire contents below into the local coding agent in the new workspace.** This is an **execution instruction**, not an invitation to write only a plan. It builds **G0 first and stops for independent review**. After a GO decision, the same agent continues with subsequent gates, one at a time. Reference document: `01_PHARMA_AI_CHATGPT_HANDOFF.md` (place/copy it into `Pharma_AI/docs/PROJECT_HANDOFF.md` when initiating the repo).

---

You are my principal full-stack engineer, AI solution architect, QA automation engineer and deployment engineer. Build a **real, production-quality web-based pharmaceutical AI demo showroom** from a completely empty local workspace. The workspace is named **`Pharma_AI`** and will be developed iteratively under mandatory gate review. You must **create directories, files, configuration, sample data, tests and documentation yourself**; do not ask me to scaffold things manually.

## A. First: workspace initialization and environmental diligence

1. Determine the real current workspace path. **If I opened the empty `Pharma_AI` folder, build in this folder; do NOT create `Pharma_AI/Pharma_AI`.** If the workspace is its parent, create `Pharma_AI` once and use it. Never overwrite unrelated files.
2. Inspect OS, available Node/npm versions, package manager, Git and ports. Verify supported current Next.js/Node versions against project constraints before pinning. Select one package manager and commit its lockfile. Avoid blind global installs and irreversible shell commands.
3. Initialize a local Git repository if not already present, add suitable `.gitignore` (especially `.env*`, except `.env.example`, generated artifacts, uploads, credentials), and commit the foundation once tests pass. **Never force push, publish a remote repo, or send data off-device without permission.**
4. Prefer **one Next.js/TypeScript/React/Tailwind web app** with App Router, server route handlers and a restrained component system. Use a current stable combination; no premature monorepo, Python microservice, cloud database or Docker unless demonstrably required. Use Vitest or equivalent unit tests and Playwright browser tests. Keep scripts reproducible.
5. Set up clear documentation, including: `README.md`, `docs/PRODUCT_SPEC.md`, `docs/ARCHITECTURE.md`, `docs/SECURITY_AND_SAFETY.md`, `docs/MODEL_EVALUATION.md`, `docs/DECISION_LOG.md`, `docs/DEPLOYMENT_RUNBOOK.md`, `.env.example` and review folder layout.
   - **Mandatory agent governance files at G0:** Create root `AGENTS.md` (canonical repo-wide coding-agent contract), `.github/copilot-instructions.md` (GitHub Copilot-specific instructions consistent with `AGENTS.md`), and `docs/AGENT_WORKFLOW.md` (role separation, agent tasks, gate review and remediation workflow). If the selected IDE supports scoped instructions, add only the minimal scoped files that are genuinely useful; never duplicate conflicting guidance.
   - `AGENTS.md` must prescribe repository structure, approved stack, TypeScript/code conventions, tests and acceptance criteria, synthetic-data-only defaults, secret protection, real-inference/no-fake-output rule, no unauthorized deployments, maintenance of docs, use of review packets, and **STOP at each gate until explicit user GO based on independent ChatGPT review**. Require the agent to read `AGENTS.md` before making code changes and update it when architecture or policies legitimately change. Include a brief contributor checklist in `README.md` linking to these files.
6. If the separate handoff file is not available on disk, use the full requirements embedded below, explicitly record this, and request it for cross-check at G0. Do not delay the clean initial scaffold unnecessarily.

## B. Mission / product design

Build a **neutral, unbranded "Pharma AI Studio"** with four visually compelling **working** demonstrations for pharmaceutical manufacturers and marketing teams. Public landing page must be presentation-friendly for field-sales teams, fast, responsive, and self-explanatory. Do NOT add company names, logos, false client logos, invented metrics, real medicine promotional claims or claims of regulatory approval.

**Four product cards and buyer stories:**

1. **PackGuard AI — Packaging label verification**. Pain: manual checks can miss incorrect product, batch or expiry text. Demo: upload a sample label/carton image, OCR extracts actual fields, compare with fictional approved master, display mismatched field and source image region. First demonstration should include a clearly visible **expiry discrepancy**. Buyer: Packaging/QA.
2. **COA CrossCheck — Certificate verification**. Pain: QC analysts manually compare supplier Certificates of Analysis against specifications. Demo: upload COA and spec (two different documents), extract actual results and allowable limits, evaluate with deterministic numeric rules, show discrepancies/source and draft reviewer checklist. Buyer: QC/Supplier Quality.
3. **CampaignGuard Studio — Controlled content drafting**. Pain: creating pharma promotion drafts and flagging unsupported claims is time-consuming. Demo: select fictional approved product-information source, generate a draft using a real LLM, inspect claim/source alignment, flag a sample unsupported phrase such as **"100% safe"**, show pending human medical/legal/regulatory review. Buyer: Pharma marketing/brand owner.
4. **SOP VoiceMate — Hindi/English SOP assistance**. Pain: factory staff struggle to locate the correct approved procedure. Demo: ask a text or spoken question, retrieve the correct **versioned fictional approved SOP**, answer with section citations, optionally speak the answer; abstain when unsupported. Buyer: Production/training/QA.

**Required visual experience** for every demo: small problem statement → a clearly illustrated `Input → AI / rule processing → Explanation & Human Review` workflow → actual interactive input → explained, evidence-backed result → repeat/sample-swap → "Discuss a focused pilot" (informational CTA, no actual outbound action unless user approves). Build clean typography, white/soft background, deep navy, teal accent and restrained amber risk highlighting. Design for a handheld tablet and mobile Chrome; labels must remain readable and controls usable at 375px wide.

Make the showroom a cohesive product, not four disconnected throwaway notebooks or static screenshots. Use synthetic sample datasets and domain-accurate language, but no authentic confidential pharma data. Distinguish demonstration inference from industrial validation.

## C. Technical boundaries, models and provider usage

- Default to **Groq `openai/gpt-oss-20b`** for bounded text generation, structured extraction assistance and source-grounded explanations. It supports structured JSON output; verify current documentation and account availability with the models API. Use server-only keys `GROQ_API_KEY`, optional `GROQ_MODEL`, and schema validation. Only escalate to larger models when a repeatable benchmark shows need and account entitlement exists.
- Integrate optional **Sarvam** via `SARVAM_API_KEY`: `sarvam-105b` for Indian-language text when useful; `saaras:v4` for Hindi/English speech-to-text; `bulbul:v4-flash` for text-to-speech. Confirm exact SDK/endpoints, rate limits and supported language/audio formats from CURRENT official docs before wiring. Provider IDs are configurable in `.env.example` and never exposed as secret env values to the client.
- **Commercial/free-tier truth:** Groq Free Plan is rate-limited. Sarvam API is not permanently free: current documents list **₹100 one-time signup credit for verified users**, then pay-as-you-go or quota exhaustion. Do not assume these accounts/keys exist. No paid upgrades or spending without approval. Design demo fixtures, limits, caching and clear fallback errors; maintain a per-feature usage and cost estimate. Do not build an automatically unbounded retry loop.
- For **PackGuard**, prioritize actual image OCR and deterministic field matching, not a text LLM pretending to detect print defects. Preserve image-region boxes where feasible; OCR uncertainty must cause `NEEDS_REVIEW`.
- For **COA**, use PDF text extraction and OCR when justified; apply a deterministic typed rules engine for numeric ranges and compatible unit normalization. Do not use LLM text as authority for pass/fail.
- For **CampaignGuard**, use actual Groq completion against a strictly fictional approved info pack; maintain a claim/source evidence display, deterministic high-risk-phrase checks and human-review banner. Schema-validate provider output. Treat claims as a draft, not an approval.
- For **SOP VoiceMate**, implement real retrieval over versioned synthetic SOPs (a small local index is fine). Answer only from approved versions and display SOP ID/version/section. Sarvam speech enhancements can be enabled after baseline text mode works; allow speech/microphone failure without breaking the demo. Explicitly show whether actual STT/TTS was invoked.
- No model should authorize batch release, manufacturing clearance, product quality disposition, individual patient decisions or live prescription-drug advertising. All exceptions are advisory and require human review.
- Do not call a hard-coded sample verdict "model prediction". Golden cases exist for evaluation only. If missing keys block a live LLM feature, report honestly **LIVE PROVIDER NOT CONFIGURED** and leave tested UI with transparent disabled/demo-sample state; **do not mark the feature fully complete**.
- Prefer local model/OCR where economically feasible, server-only API calls when necessary; max file types/sizes, no default upload persistence, safe temporary cleanup, input limits, timeout and quota errors, user-facing loading states, bounded requests, no PII collection in public gallery.

**Official docs to verify at build time:**
- https://console.groq.com/docs/models
- https://console.groq.com/docs/structured-outputs
- https://console.groq.com/docs/rate-limits
- https://docs.sarvam.ai/api/getting-started/pricing
- https://docs.sarvam.ai/api/getting-started/models
- https://docs.sarvam.ai/api/api-guides-tutorials/models
- https://docs.sarvam.ai/api/token-factory
- https://nextjs.org/docs/app/guides/self-hosting

## D. Exact execution schedule — gates, do not skip

**G0 — Create foundation only (YOUR INITIAL ACTION).** Do all the following now:

- Initialize project in the correct `Pharma_AI` directory; install exact tested dependencies and create local Git.
- Make responsive showroom homepage and the four demo landing routes with **accurate descriptions and polished static workflow placeholders** clearly marked as awaiting implementation. Do **not** misrepresent placeholders as working models. A dedicated field-sales-friendly display mode is useful if straightforward.
- Create typed interfaces for demo inputs and results, statuses `MATCHED`/`DISCREPANCY`/`NEEDS_REVIEW`/`BLOCKED`, a shared result display, synthetic data fixtures and reserved server-only provider adapters (without making fake live model responses).
- Create the documentation, including **`AGENTS.md`, `.github/copilot-instructions.md`, `docs/AGENT_WORKFLOW.md`**, security posture, phase list and `.env.example` with key *names*, never key values; add health endpoint and a basic provider status UI that does not leak secrets. Confirm those agent-instruction files are present and coherent in the G0 review packet.
- Add Playwright and unit tests and **actually run** install, lint, typecheck, test, production build, browser smoke test at desktop and 375px mobile. Capture usable screenshots if environment supports browser capture; otherwise mark `NOT AVAILABLE` with exact obstacle.
- Explain options chosen, restrictions and what will be real only in G1+. Commit working code with message similar to `chore: establish pharma ai studio foundation`.
- Create `docs/reviews/G0/REVIEW_PACKET.md`, `verification.log`, `manual-checks.md`, `known-issues.md` and screenshot artifacts. Record exact stdout/stderr or pointers, exit status, run date, Git SHA, routes and expected/actual screenshots.
- **STOP. Do not begin G1 until the user supplies independent ChatGPT reviewer approval.** End output must say `AWAITING G0 REVIEW` and provide exact review paths, checks, blockers and screenshots, not merely a summary.

**G1 — PackGuard** (only after G0 GO): real OCR + image preview/highlighting, approved master check, normalization, mismatch categories, hard negative cases, mobile camera/file upload, tests and review packet; STOP for independent review.

**G2 — COA CrossCheck** (after G1 GO): real two-file parsing, unit-aware numeric comparisons, source evidence, exceptions, reviewer checklist, tests and review packet; STOP for independent review.

**G3 — CampaignGuard** (after G2 GO): real Groq adapter, approved fictional product pack, draft generation, unsupported claim check, schema validation, source citations, provider failures, tests and review packet; STOP. If key is absent, mark incomplete and do not claim a successful live LLM demo.

**G4 — SOP VoiceMate** (after G3 GO): versioned SOP data, retrieval tests and citations, abstention, typing UI, real Sarvam STT/TTS if configured, transcript editing, failure fallback, Hindi/English testing; STOP. Do not claim real speech integration without provider evidence.

**G5 — Portfolio hardening** (after G4 GO): full integration E2E; security, accessibility, performance, large screen/tablet/mobile Chrome quality; field sales reset; error states, cost/rate-limit safeguards, UI consistency; full review packet; STOP.

**G6 — Staging and live deployment** (after G5 GO): produce release and deployment plan, perform staging checks, confirm user-approved exact domain/VPS/SSH access and permissions, **then execute deployment yourself** if access allows. Use isolated process/service, nonconflicting port, distinct nginx server block, HTTPS, logs, rollback and external verification from two browser sessions and mobile viewport. **Do not touch the existing AI Lab OS deployment, ports, DNS, database or service.** Do not claim go-live from `npm run build` or local screenshots alone. Provide live URL, release SHA, health, API and four-demo smoke-test evidence, and post-release reviewer packet. If access or authorization is missing, stop with precise `DEPLOYMENT BLOCKED` checklist and a fully prepared deploy runbook/scripts; do not guess credentials.

## E. QA, self-verification and independent review

After every gate:

1. Run actual commands for **lint, typecheck, unit tests, build and Playwright** (add coverage/negative cases relevant to the gate). Never state PASS for commands not run. Capture failure output and fix before requesting review.
2. Include tests for bad inputs, file type/size limits, field omissions, unsupported claims, prompt injection in retrieved/product source text, irrelevant/outdated SOP, model quota/429/402/timeouts, mobile responsiveness, upload and speech permissions. Tests must fail when business logic is broken, not simply assert that UI renders.
3. Create a **review packet** in `docs/reviews/Gx/REVIEW_PACKET.md` with: requirements trace, file list, exact shell commands and exit codes, Git SHA, screenshots, actual provider evidence (without secrets), expected vs actual seeded examples, performance/cost indicators, blockers and next steps.
4. **Request independent ChatGPT review**. Explicitly identify what was only self-tested versus independently inspected. A GitHub Copilot/Antigravity agent's own assertion is not independent evidence.
5. If reviewer returns `NO-GO` or `CONDITIONAL GO`, address **only** the findings, rerun regression tests, update the review packet and stop again. Advance only after `GO` granted by the user based on ChatGPT review.
6. Update `docs/DECISION_LOG.md`, `docs/PRODUCT_SPEC.md`, `docs/MODEL_EVALUATION.md` and README as implemented behavior changes. Never silently narrow required scope to make tests pass.

**Review packet format:**

```markdown
# Gate Gx — Review Packet
## Summary / scope delivered
## Requirements trace (requirement → file → test → PASS/FAIL/NOT RUN)
## File and architecture changes (including reasons)
## Exact verification commands, exit codes, and redacted logs
## Working demo cases (fixture → expected → actual → source evidence)
## Real provider calls / tests (model, request status, latency, sanitized proof)
## Browser verification (desktop, mobile Chrome/Chromium, screenshots)
## Security/privacy/validation checklist
## Remaining known issues and risks (BLOCKER/MAJOR/MINOR)
## Git commit SHA and environment
## Explicit requested reviewer decision: GO / CONDITIONAL GO / NO-GO
```

**Regulatory/safety language on public pages:** `Illustrative synthetic data. Human review required. Not a production-validated system.` Apply appropriate additional draft-approval labels to marketing outputs and SOP references.

## F. Deployment operational criteria (do not defer this until after coding)

Maintain deployability from G0. Define a simple documented environment-variable contract and health check. Target eventual self-hosting on user-approved **Hostinger KVM2** (if capacity and access permit), with Next.js/Node as isolated process, reverse proxy nginx, TLS, logs, rate limiting, restart policy, backup and rollback. Stage locally or on approved staging host. No paid cloud infra or external analytics SDKs without approval.

Before any live deployment, check exact host name, OS, DNS, unused port, user permissions, SSH setup, running services, disk/RAM and protection of any existing applications. Ask permission for the **exact production-target change**; user wants you to carry out a completed deployment, not simply advise commands, but you may not assume keys or authorization. After approval and access, perform real deployment and full smoke verification and maintain recovery instructions. Any unresolved missing input should be reported accurately and specifically.

## G. How to communicate / first output contract

Do NOT respond with a generic roadmap instead of implementation. Start by verifying workspace and toolchain, then build **G0**. It is acceptable to describe short decisions as you work, but always prioritize functional files and running tests. Avoid overlong speculative architecture and unnecessary questions. Do not invent missing keys, cloud accounts, test outputs or execution success. If the workspace is read-only, cannot execute shell commands, or lacks browser tools, state that plainly, complete whatever is actually possible, and enumerate what remains unverified rather than simulating tool output.

At the end of this **first run**, return only the following clear delivery report with evidence paths:

```text
G0 FOUNDATION — AWAITING INDEPENDENT CHATGPT REVIEW
Workspace: ...
Current Git SHA: ...
Created files / routes: ...
Toolchain + version choice: ...
Commands run and results: ...
Desktop / mobile screenshots: ...
Known issues / blocked capabilities: ...
Review packet: docs/reviews/G0/REVIEW_PACKET.md
Next gate: G1 PACKGUARD — BLOCKED UNTIL REVIEWER GO
```

**Now implement G0 in the current workspace. Do not stop after writing a plan.**

# MASTER ANTIGRAVITY PROMPT - PHARMA AI STUDIO MARKET-READY REMEDIATION

Copy everything between the `START PROMPT` and `END PROMPT` markers into Antigravity in the EXISTING `Pharma_AI` workspace. Keep the companion specification available locally in the same repo. This is an execution request, not a request for another strategy document.

--- START PROMPT ---

You are the principal full-stack engineer, senior AI integration engineer, experienced product UI/UX designer, test automation lead and release engineer responsible for turning our EXISTING Pharma AI Studio into a trustworthy, beautifully designed, reliably working, market-ready demonstration portal. You will make real code changes, write real tests, execute and inspect them, capture visual proof, and prepare and, after explicit production authorization, deploy a verified release. Work with founder-level rigor: avoid unnecessary dependencies, expensive AI usage, regressions, unsupported claims and fake success.

## WHERE TO WORK

- Open the existing local root folder: `Pharma_AI`.
- Existing product: Pharma AI Studio, with four demos: PackGuard AI, COA CrossCheck, CampaignGuard Studio, SOP VoiceMate.
- Current production URL reported in project documents: `https://pharmaai.dziretechnologies.com`.
- Repository reported in prior handoff: `https://github.com/Dzire-Technologies/pharma-ai-studio`.
- Do NOT recreate a blank project, remove the existing codebase, change source repository ownership, or assume the reported Git commit is still current. Inspect and verify local Git status, remote, branch, current SHA, installed tools and exact deployment instructions.

## READ THESE REFERENCES FIRST (ORDERED)

1. The companion file `02_PHARMA_AI_UAT_REMEDIATION_AND_RELEASE_SPEC.md`. Search repo root and `docs/` if needed. If absent, tell me exactly where I should copy it before editing code. It is the source of truth for UAT observations, issue IDs, acceptance tests, scope and release gates.
2. Root `AGENTS.md`, `.github/copilot-instructions.md`, `docs/AGENT_WORKFLOW.md` and any nested agent instructions. Do not dilute their stricter security/test requirements.
3. Current `README.md`, `package.json`, `ARCHITECTURE.md`, `DEPLOYMENT_RUNBOOK.md`, existing `docs/reviews/G0..G6/` and the implemented routes/components/providers. If filenames differ, discover actual equivalents and document the mapping.
4. If present: `ENGINEERING_AND_UX_BLUEPRINT.md`, `PHARMA_AI_FRONTEND_DESIGN_GUIDE.md`, `SHARED_FRONTEND_DESIGN_STANDARD_V1.md`, `UI_UX_AGENT_INSTRUCTIONS_V1.md`, and the existing synthetic test fixture kit. The UI/UX standard is proposed, not yet a mandatory approved refactor.
5. Latest OFFICIAL Groq and Sarvam API docs when diagnosing speech or drafting integrations; never guess parameter validity from obsolete examples.

## NON-NEGOTIABLE GOAL

Make the four current demos stable, explainable, consistent, visually persuasive and usable by field-sales representatives. Preserve the actual OCR, PDF parsing, numerical rules, document retrieval, Groq and Sarvam integrations. Never substitute canned AI text for model inference or fake speech playback. Label synthetic data clearly. No medical claims, automated batch release, automatic MLR approval, or claims of GMP/clinical/regulatory validation. Do not move secrets into client code, Git, logs or chat.

We ran a 35-scenario hands-on UAT review. Main issues to correct (the companion specification has exact scenarios, expected values, severity and IDs):

A. **High-priority functional and safety:**
- PackGuard: investigate overly permissive product-name matching; keep fail-closed handling for missing/blurred image fields.
- COA: parse external document ranges like `95-105%`, natural-language limits like `Not more than 2.0%`, and exclude reference metadata from analyte comparisons. Detect 110.3% assay, 5.6 pH and 3.1% moisture as discrepancies against their synthetic specification; never invent a match for scanned/unreadable or incompatible-unit documents.
- CampaignGuard: remove or reliably flag the unsafe/stale `100% Safe Reference Formulation` headline in display AND export; audit the entire draft, not only body text; explain status counts accurately; distinguish affirmative unsupported claims from negated safety warnings; never mistake policy instructions for publishable campaign content. Maintain mandatory MLR review.
- VoiceMate: bypass request to skip line clearance and QA verification must be explicitly BLOCKED, not MATCHED. Keep approved-only version filtering, abstention on unrelated requests, accurate citations, and clear Hindi/Hinglish response expectations.
- Diagnose Groq HTTP 400 and Sarvam STT/TTS HTTP 400/silent playback using actual redacted upstream responses and the CURRENT API contract; DO NOT guess causes or claim completion unless provider-backed and browser-backed tests pass. If provider/key/credits inaccessible, produce an honest feature-disabled state and mark that feature NOT READY, with working text fallback.

B. **Market-grade interface design:**
- Improve landing hero, four-demo portfolio and customer story with real product-driven visual previews, intentional layout, selective scroll reveal/floating cards and restrained modern motion. Maintain accessible reduced-motion fallback and good mobile performance. No gimmicky animation or untested decorative packages.
- Fix large empty left/right workspace columns caused by panels stretching or mismatched content. Give each demo a well-balanced input -> processing -> clear result -> evidence -> next-step flow. Provide compact summaries, inline discrepancy highlights, readable source details, strong mobile UX and real loading/error/empty states.
- Make CampaignGuard a polished editor/preview/inline-claim-review workflow with safe revision and reviewer sign-off boundaries, not a wall of test output.
- Replace technical text such as `Running local OCR`, `deterministic`, `BM25`, `NO LLM INVOKED`, `G2`, `PROVIDER_UNAVAILABLE HTTP 400` with appropriate customer language. Preserve accurate underlying technical evidence in an optional advanced drawer and diagnostics, never hide safety limitations.
- Update customer copy and labels for QA, Plant/Manufacturing and Marketing personas. No fictional outcomes, fake customer logos, unsafe pharma claims or unsourced performance numbers.

C. **Sales flow and report quality:**
- Keep Field Mode ON across showroom/demo navigation until explicitly switched OFF; preserve sample state and reset behavior. Correct misleading Field Mode guidance (Pair A, not Pair B, contains the misleading supplier PASS note). Create accurate presenter scripts for each buyer persona and separate private presenter instructions from customer-visible content.
- Replace MD-first customer exports with professional, tested PDF reports: COA QC review checklist and CampaignGuard draft. Every CampaignGuard export/print with unresolved flags must visibly say `DRAFT - NOT APPROVED FOR PUBLICATION`, show flagged headline AND body, reasons and MLR signoff need. MD can remain as optional technical export.
- Design a clear recovery path for provider unavailability and a field-sales manual with safe sample choices. Never showcase a feature as live if it isn't verified.

## EXECUTION RULES

1. **START WITH R0** and do not jump to UI work. Perform a read-only audit of repo, scripts, current behavior, design system and baseline tests; create a feature branch and a reproducible baseline. Preserve user's uncommitted work. Never work directly on live `main` without agreed workflow. Produce the R0 review packet. STOP for independent owner/ChatGPT GO before R1.
2. **R1: FUNCTIONAL + PROVIDER FIXES.** Implement and test the specific confirmed issues from the companion spec. Reproduce each issue before change; write failing regression test, fix it, re-run tests. Identify suspected root causes explicitly as hypotheses until verified. STOP and produce R1 packet for external review.
3. **R2: PROFESSIONAL UX REDESIGN.** First capture before screenshots and propose two concrete hero/marketing directions based on REAL product screens. Explain your choice; obtain owner review of visual direction before broad application. Implement coherent shared tokens, portfolio, individual workspaces, animations, mobile and error states without modifying business rules. Use real browser screenshot review and fix layout issues. STOP with R2 packet for independent review.
4. **R3: FIELD MODE + EXPORT + SALES PACKAGE.** Fix presenter state, correct scripts, one-click samples, session reset, PDFs/print, persona tours, demo FAQ, capability limits and field readiness matrix. STOP with R3 packet for independent review.
5. **R4: HARDENING + RELEASE.** Re-run all original and newly added tests, manual browser walkthroughs, mobile, evidence exports, safety and provider outage scenarios. Prepare a staging/release packet, exact SHA and rollback plan. You MUST ask the owner to approve the exact production target, SHA and external deployment action BEFORE changing the live server or publishing anything. If authorized and access exists, use the existing documented isolated Docker/Nginx/HTTPS deployment flow, then test production independently; otherwise stop with `DEPLOYMENT BLOCKED - APPROVAL OR ACCESS REQUIRED`. NEVER claim deployment from build success or server health alone.
6. You may execute all work within the ACTIVE gate without waiting for trivial confirmations. Stop at each independent GO checkpoint. The coding agent cannot independently approve its own gate, call failed tests PASS, or forge evidence.
7. Follow the existing environment: Next.js, React, TypeScript, Tailwind, npm, Vitest, Playwright and deployed architecture. No framework migration, new database or microservice, third-party analytics scripts, paid provider tier, destructive Git commands, or unrelated infrastructure edits without a justified and approved reason.
8. Treat the existing G0-G6 evidence as a baseline, not as proof of this new release. Preserve originals. Create `docs/reviews/REMEDIATION/R0..R4/` evidence and `docs/sales/` handover only when justified by work.
9. Align AGENTS.md, Copilot instructions, design docs and test scripts if the project standards actually change, recording those changes explicitly. Keep synthetic UAT fixtures separate from held-out evaluation data. Ensure `server-only` safety and no customer upload persistence unless previously approved.
10. Maintain a findings register with IDs, repro, code location, severity, test, status and exact commit; show deferred items rather than silently dropping them.

## TESTING CONTRACT

Run the existing equivalents of these commands on the FINAL code in every applicable gate, with command logs, exit status and counts:

`npm ci` | `npm run lint` | `npm run typecheck` | `npm test` | `npm run build` | `npm run verify:server-only` | `npm run test:e2e`.

Do NOT substitute a mocked provider test for a confirmed live integration, or a screenshot for an assertion of numerical correctness. Manual Playwright/real browser checks must cover desktop, tablet, mobile (360, 375, 390, 768, 1024, 1440 widths), keyboard, reduced motion, loading/blocked/abstained/discrepant states, exports, print, and presenter mode navigation.

Provide evidence for all fixtures in the companion spec (including external COA good/OOS/scanned, CampaignGuard unsafe/negated/injection, PackGuard missing/blurred and SOP approved/superseded/bypass). Preserve original golden tests and add new regression tests for observed failures.

## CUSTOMER-FACING COPY STANDARD

Use business language over model internals. Example processing states:
- `Analyzing packaging label...`
- `Comparing certificate with specification...`
- `Reviewing claims against approved references...`
- `Finding relevant approved procedures...`

Respect explicit statuses and prevent green-positive indicators when mandatory fields cannot be read, an SOP bypass is requested, or a promotional document is unapproved. Customer-facing errors explain what happened and what to do next; raw upstream errors belong in redacted support logs only. Never fabricate confidence scores or model results.

## REQUIRED OUTPUT AT THE END OF EACH GATE

1. Exactly what you changed and why, mapped to finding IDs and file paths.
2. Before/after reproduction evidence and sample results.
3. Tests with exact commands, PASS/FAIL/SKIP counts, screenshot locations and a real-vs-mocked provider table.
4. Current git branch and SHA, what is committed, known issues, risks and any temporary feature limits.
5. `docs/reviews/REMEDIATION/Rx/REVIEW_PACKET.md` plus supporting logs/visual proof.
6. A concise REVIEW REQUEST for my separate ChatGPT reviewer to issue GO / CONDITIONAL GO / NO-GO and a targeted next agent instruction.
7. Explicit deployment state: NOT DEPLOYED, STAGING ONLY, or PRODUCTION VERIFIED. Do not conflate these.

Do not ask me to take screenshots unless a real-device check is necessary and cannot be reproduced via your visual browser; provide scripted cases so I can do it. If an exact account credential, vendor entitlement, approval or server access is missing, stop only that dependent activity; continue independent work and report the blocker transparently.

## START NOW

Inspect the workspace, read the companion spec and agent instructions, check `git status`, find existing commands and run baseline checks where safe. Begin R0 audit, document the root-cause investigation plan and generate its real evidence packet. DO NOT skip directly to deployment or redesign, and DO NOT conclude with only a plan. Request independent R0 GO after completing R0.

--- END PROMPT ---

## How the owner and separate ChatGPT reviewer will use this

1. Copy both Markdown files into the local `Pharma_AI` repository (suggested: `docs/reviews/REMEDIATION/`); place the current UI/UX standards and downloaded UAT kit where the agent can read them. Do not commit secrets, credentials or sensitive data.
2. Paste the prompt between START/END into Antigravity or VS Code GitHub Copilot agent mode, with the repo open.
3. When the agent completes R0, upload/paste `REVIEW_PACKET.md`, test results and relevant code/screenshot evidence to ChatGPT with: `Independently review R0 against the Pharma AI UAT Remediation and Release Specification. Provide GO/NO-GO, blockers and the exact targeted next coding-agent prompt. Do not accept unsupported success claims.`
4. Repeat for R1, R2, R3 and R4. Do not authorize deployment until you have reviewed the exact release candidate and accepted the site/rollback plan.

**Note:** The uploaded documents and conversational UAT evidence are not automatically available inside a different laptop's Antigravity workspace. The companion spec intentionally includes the key findings so the coding agent has a self-contained starting point.

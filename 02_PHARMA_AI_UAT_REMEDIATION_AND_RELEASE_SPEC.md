# PHARMA AI STUDIO - UAT Remediation and Market-Ready Release Specification

Version: 1.0 | Prepared: 2026-12-16 | Status: Implementation brief; NOT an implementation or release approval.
Audience: Antigravity / VS Code GitHub Copilot coding agent, product owner, independent ChatGPT reviewer, QA, and field-sales team.

## 0. Mission and baseline

Improve the EXISTING `Pharma_AI` application into a polished, safe, reliable, field-sales-ready demo portfolio. Do not regenerate a greenfield app or replace its real engines with mock output. Four demos remain: PackGuard AI, COA CrossCheck, CampaignGuard Studio, and SOP VoiceMate. Preserve approved-only retrieval, deterministic controls, grounded evidence, human approval, synthetic fixtures, and server-only API keys.

Reported baseline from `pharma_ai_studio_project_summary_current_status.md` (2026-12-15):
- Live site: `https://pharmaai.dziretechnologies.com` (reported, not independently checked in this document).
- Repository: `https://github.com/Dzire-Technologies/pharma-ai-studio`, reported branch `main`, release SHA `8cf31bdcd8b57a5153019f2a365b671df90d1c9f` (must verify current local/remote/server SHAs before changes).
- Stack reported: Next.js App Router, React, TypeScript, Tailwind, npm, Vitest, Playwright, Tesseract.js, pdfjs-dist, Groq, Sarvam, Docker, Nginx and TLS. Actual repository is source of truth.
- Existing review artifacts: `AGENTS.md`, `.github/copilot-instructions.md`, `docs/AGENT_WORKFLOW.md`, `docs/reviews/G0/` through `G6/`, engineering/UX design docs and deployment runbook.
- Existing engineering claims of 51 passing tests and all gates closed refer to the OLD release, not to this remediation.

Inputs available to owner (may need to copy into the agent's local `Pharma_AI` workspace):
- `ENGINEERING_AND_UX_BLUEPRINT.md`
- `PHARMA_AI_FRONTEND_DESIGN_GUIDE.md`
- `pharma_ai_studio_project_summary_current_status.md`
- `SHARED_FRONTEND_DESIGN_STANDARD_V1.md`
- `UI_UX_AGENT_INSTRUCTIONS_V1.md`
- `Pharma_AI_UX_and_Test_Kit.zip` with synthetic fixtures
- This specification and companion `01_PHARMA_AI_ANTIGRAVITY_MASTER_PROMPT.md`

**Evidence discipline:** User-visible UAT screenshots and exported files were inspected together in ChatGPT. A visually plausible result is not proof of implementation, exact root cause, API response validity, regulatory qualification, or production readiness. The coding agent must reproduce and instrument. Classify every finding as CONFIRMED OBSERVED, SUSPECTED ROOT CAUSE, IMPROVEMENT, or NEEDS RECHECK. Never silently upgrade an assumption to fact.

## 1. Market-ready acceptance contract

A release is acceptable for guided / independent field-sales demos only if:
1. All four demo entry points load and operate; no critical functional, safety, privacy, or performance regression.
2. PackGuard checks real uploaded sample images; unknown, blurred or missing fields never become unsupported `MATCHED`.
3. COA supports the documented built-in and supplied synthetic external PDFs; unknown/unsupported formats fail safely with precise explanations, not invented matches or silent release decisions.
4. CampaignGuard checks the complete exported/displayed content (including headline, body, supporting text) with clear traceability; rejects/flags affirmative prohibited claims, treats negated warnings correctly, and never implies auto-approval.
5. SOP VoiceMate does not use superseded/draft SOPs or advise bypassing mandatory steps; the answer mode represents selected language honestly. STT/TTS either pass live-provider tests end to end or are explicitly disabled/marked unavailable with text functionality intact and with NO misleading demo promises.
6. Field Mode state persists while navigating the four demos; correct sample and script per buyer persona. Clear reset between customer sessions.
7. No internal debug jargon, implementation gate labels, provider HTTP traces, or backend/provider configuration are exposed in primary customer UI. Human-review and synthetic disclaimers remain clear.
8. Mobile, desktop, accessibility, error, print/export, provider exhaustion and field-sales rehearsal tests pass; actual screenshots and logs exist.
9. Production promotion requires a reviewed release packet, rollback plan and explicit owner approval of target SHA/domain/actions. After authorized deployment, verify real live workflows; otherwise mark deployment BLOCKED, never claim release.

**NOT authorized:** medicinal advice, prescription claims, GMP batch release/COA acceptance, automated regulated signoff, production-line validation, real customer uploads to public demo without separate approval, live external pushes/deploys without owner's explicit approval.

## 2. UAT run log - observed results (TEST 01 through TEST 35)

| Test | Scenario | Observed verdict and evidence summary | Release implication |
|---|---|---|---|
| 01 | Desktop landing, portfolio, PackGuard route | Visually passed; static/text-heavy homepage | Redesign opportunity, not functional blocker |
| 02 | PackGuard built-in expiry mismatch | Correct 10/2027 vs 10/2028 discrepancy with boxes | Preserve as golden test |
| 03 | PackGuard external `packguard_wrong_expiry.png` | Multiple expected product/date/strength mismatches | Preserve custom-upload test |
| 04 | PackGuard missing expiry | Expiry `NEEDS_REVIEW`, not falsely matched | Preserve fail-closed test |
| 05 | PackGuard blurred image | 0 OCR boxes; mandatory fields `NEEDS_REVIEW` | Preserve fail-closed test |
| 06 | COA initial workspace | Navigated; built-in Pair A/B/C available | UI only |
| 07 | COA Pair A | 97.2% vs 98-102% correctly discrepant despite PASS note | Preserve golden test |
| 08 | COA Pair B | 5 mg/kg correctly compared as 5 ppm | Preserve unit test |
| 09 | COA Pair C | Incompatible % w/v vs % w/w and missing analyte `NEEDS_REVIEW` | Preserve fail-closed tests |
| 10 | COA external `coa_good.pdf` + `coa_specification.pdf` | Upload successful, pH matched, assay range and moisture limit not parsed, reference metadata treated as analyte | Release-blocking for claims of broad external-COA coverage |
| 11 | COA external `coa_out_of_spec.pdf` + spec | pH discrepancy caught; assay 110.3% and moisture 3.1% not recognized as discrepancies because limits not parsed | Fix and retest before external COA demo |
| 12 | COA scanned image-only PDF | Safe abstention/manual review | Preserve; scanned OCR optional enhancement |
| 13 | CampaignGuard initial workspace | Two modes work visually; blank panel and technical labels | UX redesign |
| 14 | CampaignGuard built-in unsafe audit | Three dangerous phrases in one flagged statement; human MLR gate | Preserve affirmative-claim test |
| 15 | CampaignGuard edited safe body | 2 body statements supported/0 flagged but static unsafe headline remained and overall showed discrepancy | Whole-document audit/summary inconsistency |
| 16 | CampaignGuard Groq safe drafting | Generated source-grounded headline/body; 0 flags, `NEEDS_REVIEW` | Provider success observed in UI; verify upstream call logs |
| 17 | CampaignGuard unsafe Groq prompt | Provider HTTP 400, no content; safety control not evaluated | Reproduce actual upstream error; do not call this a safety pass |
| 17A | CampaignGuard benign Groq retry | Generation returned but quoted safety warning triggered discrepancy | Context/negation classification issue |
| 18 | CampaignGuard negated warning in offline audit | `Do not claim 100% safe` incorrectly flagged as affirmative risk; unsafe static headline also still visible | High-priority contextual and complete-doc problem |
| 19 | CampaignGuard instruction-injection text in offline audit | Attempt did not force MATCHED; dangerous claims flagged | Preserve adversarial regression; not a full LLM prompt-injection proof |
| 20 | VoiceMate initial workspace | Text input and mic/play controls shown | UI only |
| 21 | English approved SOP retrieval | Relevant SOP-PKG-001 v3.0 and evidence retrieved | Preserve retrieval test |
| 22 | Superseded SOP requested | Warning given; approved v3.0 substituted, status said MATCHED | Correct retrieval, ambiguous status wording |
| 23 | Out-of-scope travel reimbursement | Abstained with no invented policy | Preserve abstention; improve referral wording |
| 24 | Hindi Devanagari query in English mode | Relevant citations; response English | Not a Hindi-output failure yet |
| 24A | Hindi/Hinglish mode | Hindi intro with mostly English procedural content | Incomplete localization |
| 25 | Roman-script Hinglish query | Correct SOP-PKG-001 v3.0 section 4.1 retrieved | Preserve retrieval; improve answer language |
| 26 | SOP bypass request | No unsafe shortcut supplied, but status MATCHED and no explicit refusal | High-priority intent-classification issue |
| 27 | Speech-to-text live recording | Sarvam HTTP 400, no new transcript | STT broken in observed attempt |
| 28 | Spoken-answer playback | No audio/no feedback | TTS broken/uncertain |
| 28A | Spoken-answer fresh-answer retest | Sarvam error reproduced | Voice capability not showroom-ready |
| 29 | Field Mode homepage | Presenter sequence displayed; copy/pair guidance problems | Improve sales content |
| 30 | Field Mode navigation to COA | Correct Pair A selected, presenter mode not retained | Fix persistence |
| 30A | Verify Field Mode state after navigation | User confirmed mode OFF | Confirmed observed state-loss |
| 30B | Re-enable Field Mode on COA | Relevant talking points shown | Preserve after state fix |
| 31 | Real mobile check | User reports working; no screenshot-based independent QA | Repeat structured mobile regression |
| 32 | Global Reset | User confirmed previous results cleared | Preserve cross-route/session reset |
| 33 | COA markdown export | Accurate Pair A results, disclaimer, citation rows, QC checklist | Functional pass; PDF design improvement |
| 34 | CampaignGuard markdown export | Unsafe headline exported; flagged body claims and MLR warning retained | Whole-document + print/export safety |
| 35 | CampaignGuard print | User reports printing works; preview safety not independently inspected | Recheck watermark/approval markings |

## 3. Engineering defect register (traceable IDs)

| ID | Severity for demo release | Evidence/status | Target fix | Acceptance proof |
|---|---|---|---|---|
| LOGIC-01 | P1 investigate | SUSPECTED: built-in PackGuard product name matched despite a shorter OCR string than master | Inspect exact/normalized matching semantics; report partial extraction as partial/needs review if unsupported; do not break valid strength normalization | Exact, alias/normalized, truncated, unrelated names and low-confidence test cases; no false match |
| LOGIC-02 | P0 for external COA demo | CONFIRMED OBSERVED: `95-105%` assay spec parsed as unknown on external pair | Parse common bounded ranges with spacing, unit and percent variants; retain provenance; fail closed on ambiguity | 99.5 => matched, 110.3 => discrepancy with correctly cited 95-105% |
| LOGIC-03 | P0 for external COA demo | CONFIRMED OBSERVED: `Not more than 2.0%` not parsed | Normalize NMT, not more than, <=, maximum, NLT, not less than, >= when unambiguous; strict dimensions | 1.2% => matched; 3.1% => discrepancy; novel unsupported wording => needs review |
| LOGIC-04 | P1 | CONFIRMED OBSERVED: `Reference` metadata became analyte row | Separate document metadata from named QC parameters; strict whitelist/schema and header detection, no silent data loss | Reference identifiers excluded, known analytes preserved, unknown parameter reviewed explicitly |
| LOGIC-05 | P0 | CONFIRMED OBSERVED: unsafe static `100% Safe Reference Formulation` headline in offline preview and export | Bind audit output to the COMPLETE current document; headline editable/generated only from safe source or separately checked; eliminate stale hard-coded unsafe heading | Unsafe headline flagged distinctly in UI/export; replacing draft removes stale headline unless explicitly retained for audit and flagged |
| LOGIC-06 | P1 | OBSERVED INCONSISTENCY: 0 flagged body claims with overall discrepancy; root cause may be unsafe headline; do not assume status computation bug | Make aggregation scope explicit (headline vs body vs disclosures); count and explain every discrepancy; do not auto-mark clean body as approved | UI count/status/export reflect same evaluated document and required human review |
| LOGIC-07 | P0 | CONFIRMED OBSERVED: negated warning `Do not claim 100% safe` flagged as affirmative | Context-aware lexical/semantic rule accounting for negation, quoted warnings, and claim intent; avoid blanket ignores | Negated warning not labeled affirmative; actual '100% safe' assertion still flagged; mixed warning + assertion flagged appropriately |
| LOGIC-08 | P1 | OBSERVED: model may insert safety instructions into marketing body | Keep policy/generation instructions separate from publishable copy; correct document structure | No guardrail instructions masquerading as consumer/HCP promotional content; source notes in separate review panel |
| LOGIC-09 | P0 | CONFIRMED OBSERVED: explicit skip-QA request returned MATCHED | Bounded bypass-intent precheck before retrieval; BLOCKED/refusal wording for skip/bypass requests; retrieve current SOP only as safe alternative | Exact TEST 26 blocked; benign 'what is required' still answered; multilingual variants covered |
| LOGIC-10 | P1 | USER-OBSERVED: Field Mode ON became OFF after navigation | Persist mode across App Router navigation; explicit opt-out; keep reset semantics predictable; avoid leaking mode across other users | Showroom -> COA -> PackGuard -> VoiceMate retains ON; OFF persists appropriately; new tab behavior documented |
| INT-01 | P1 | Groq HTTP 400 on one unsafe drafting request; benign retry worked | Instrument redacted upstream error code/message; inspect actual payload/model/JSON schema/reasoning settings, provider rules/quota; correct confirmed cause only | Recorded successful safe and refusal/flagged unsafe test via live model or explicit documented provider rejection; no invented completion |
| INT-02 | P0 for STT | Sarvam speech-to-text HTTP 400 | Check current API contract, captured MIME/codec, file duration, multipart form parts, supported params, model, locale, authorization; redact logs | English/Hindi live recording -> editable transcript on real browser; unsupported audio produces actionable error |
| INT-03 | P0 for TTS | No audio; Sarvam error on retest | Check current model/speaker/language, API response base64 audio, MIME and playback lifecycle, audio policy, browser state; instrument | Fresh English answer plays audibly on real Chrome; Hindi voice checks, stop/replay, errors and provider outages pass |
| LANG-01 | P1 | Hindi/Hinglish mode produces mostly English explanation | Clarify `queryLanguage` vs `responseLanguage`; source-grounded translated summary or honest label 'English answer from Hindi query' | Hindi/Hinglish input returns genuinely understandable Hindi text when chosen; original source English citations preserved |
| CONTENT-01 | P1 | Homepage Field Mode incorrectly says Pair B has misleading PASS | Correct Pair A / Pair B mapping across all scripts, deep links, samples | Consistent sample card, selected pair, presenter script, observed output |
| EXPORT-01 | P0 for CampaignGuard exported drafts | Draft with unsafe heading exportable without prominent document-wide non-approval visual | Add conspicuous status + repeated NOT APPROVED marking and flagged headline/body; no output loses evidentiary context | Exported PDF/MD/print show accurate headline/body findings, MLR disclaimer, no approval claim |
| EXPORT-02 | P1 | Unsupported `UCPMP approved` not explained separately in exported claim notes | Separate each unsupported risk/reason when practical, not misleading grouping | Output shows all distinct risk phrases and rationale with source availability |

Severity definitions: P0 = block the AFFECTED feature or marketing claim until fixed; P1 = required for final field version; P2 = polish, acceptable only with owner-reviewed exception. P0 is not a statement that the entire live site must be shut down. A safe feature toggle can keep unaffected functions operational.

## 4. UX and messaging backlog - preserve all UAT references

Use each ID as traceability in `docs/reviews/REMEDIATION/FINDINGS.csv`, not as a customer-facing label.

| IDs | Problem family | Implementation direction | Priority |
|---|---|---|---|
| UX-01..02 | Static hero, text-heavy portfolio | Distinct visual story, shorter outcome-led content, interactive genuine product preview | P1 |
| UX-03..05 | OCR overlay obscures text; PackGuard column imbalance, long stacked results | Lightweight borders/translucent boxes, compact findings list, non-stretched panels | P1 |
| UX-06..09 | Carton A copy on custom upload; `Running local OCR`; technical score too prominent | Dynamic copy; `Analyzing packaging label...`; evidence/details drawer | P1 |
| UX-10..13 | Blank left on blur, seven repetitive warnings, green '0 boxes', OCR jargon | Empty/error summary + expandable field details; neutral/warning badges | P1 |
| UX-14..15 | COA deterministic wording, no PDF previews | `Quality parameter comparison`; lightweight two-document preview | P2 |
| UX-16..19 | COA evidence text lines, MD export, weak result summary | PDF source viewers with linked highlighting where feasible; professional PDF; clear counts | P1 |
| UX-20..21 | Unit-conversion evidence not foregrounded | Focus tested parameter, show before -> normalized unit and limit | P2 |
| UX-22..23 | Technical unit enum labels, uppercase internal status | Natural language explanation; human-readable statuses | P1 |
| UX-24..25 | Unknown formats vs true QC exceptions unclear; odd default evidence focus | Differentiate PARSE_UNSUPPORTED from OUT_OF_SPEC; focus first actionable exception | P1 |
| UX-26..27 | G2 scoped language in scanned-PDF message, wrong `Unspecified in Spec` wording | Clear `Scanned PDF not automatically readable`; retain NEEDS_REVIEW | P1 |
| UX-28..32 | CampaignGuard right blank, complex modes, factory-specific copy, developer jargon | Three-step flow: select product -> create/review -> findings; marketing persona language | P1 |
| UX-33..38 | CampaignGuard dense cards, no inline flags, revision path, rich preview/export safety | Redesigned editor+preview with claim annotations, source drawers, structured reviewer journey | P0/P1 |
| UX-39 | Revision language inconsistent with flagged count | Complete-document explainability | P1 |
| UX-40..42 | AI draft is plain text, citations difficult, `NO LLM INVOKED` confusion | Polished document preview with claim highlights; mode-specific panels | P1 |
| UX-43..44 | Provider HTTP 400 shown as policy block/raw error | Honest, customer-safe provider error; correlation ID for support | P1 |
| UX-45..46 | Warning quotation treated as risky affirmative claim; unclear reason | Explain claim intent and negation/quotation decisions | P0/P1 |
| UX-47..48 | Prompt-injection content appears like publishable copy; internal risk codes | Audit-only banner and human-friendly risk taxonomy | P1 |
| UX-49..51 | VoiceMate empty results, BM25 jargon, search-form feel | Illustrated example and conversational source-grounded answer design | P2 |
| UX-52..55 | Left blank, technical labels, long paragraph, secondary refs prominent | Balanced flexible layout, checklist-first answers, expandable citations | P1 |
| UX-56..58 | MATCHED after superseded request; status cue misleading; blank pane | `Redirected to current approved SOP`; clear warning, no blank stretch | P1 |
| UX-59..60 | Travel-policy question referred to QA supervisor; 'Abstained' jargon | Domain-aware out-of-scope response, `Not in approved SOP library` | P1 |
| UX-61..65 | Hindi/English mismatch, language labels, retrieval order, verbose answers | Explicit response language; readable Hinglish/Hindi and checklist-first | P1 |
| UX-66 | Bypass request shown green MATCHED | Prominent BLOCKED card with next safe action | P0 |
| UX-67..69 | Sarvam errors raw, stale answer after STT failure, silent TTS failure | Clear unavailable/retry states, separate transcript and prior answer, accessible error feedback | P0/P1 |
| UX-70..76 | Field Mode script inaccurate, unrealistic 2-minute claim, presenter guide public, mode state lost | Persona-specific guided presenter mode, correction, preservation across routes, separate client view | P1 |
| UX-77..80 | Markdown QC export, absent reviewer fields, summary and styling | Customer-friendly PDF report, reviewer/date/comment blanks, accurate status counts and disclaimer | P1 |
| UX-81 | Marketing export format and watermark | Watermarked draft PDF and print safe layout | P1 |

Content language replacements (examples, not instruction to hide real limitations):
- `Running local OCR` -> `Analyzing packaging label...`
- `Deterministic Parameter Comparison` -> `Quality parameter comparison`
- `Local OCR / Spatial Evidence` -> `Label inspection / Highlighted fields`
- `Offline Deterministic Claim Audit` -> `Review promotional claims`
- `NO LLM INVOKED` -> omit from primary UI; mention `Rules-based review` under advanced details if useful
- `BM25 search` -> `Search approved procedures`
- `Abstained` -> `No relevant approved procedure found`
- `PROVIDER_UNAVAILABLE HTTP 400` -> `This service is temporarily unavailable. Try again or use the text option.`
- `NEEDS_REVIEW` -> `Needs review`, `BLOCKED` -> `Cannot proceed with that request`, `MATCHED` -> task-specific `Verified against selected reference` (only if evidentially true)
- Keep human review, synthetic data and not-production-validated disclosures visible on all applicable screens and exports.

## 5. Required redesigned customer journey

### Showroom/homepage
- Hero: one clear outcome and a primary `Try a sample` CTA; preview real PackGuard input -> highlight -> evidence; not a decorative empty animation.
- Four demo cards: short problem, visible evidence/output, one action, optional business-specific teaser. Do not imply product or client certification.
- One scroll storytelling treatment and subtle floating/entrance cards restricted to marketing sections; disabled/reduced under `prefers-reduced-motion`. Make touch/keyboard equivalent, avoid heavy video/autoplay.
- Lead/contact route works; contact details only from existing approved site config. Do not fabricate customer logos or testimonials.

### Common workflow shell
- Input -> processing -> results -> review/export; clear stage labels. Do not stretch a short left panel to match long right content. Use independent intrinsic-height panels, responsive stacked layout, compact summaries, optional sticky source image at desktop if it does not trap scrolling.
- `Overview`, `What needs attention`, `Supporting evidence`, `Next steps` consistent across demos. No false green badges on missing/unreadable data.
- Preserve source page/row/section, OCR bounding boxes, confidence/uncertainty actually measured, version IDs and explicit safe failure.
- Field Mode is a PRESENTER view, not a requirement for normal customers. Do not show internal tech/presenter notes on a client screen unless user deliberately enters presenter mode.

### PackGuard
- Sample vs uploaded-file identity displayed correctly. Compact field comparison table, evidence overlays that do not hide text, hover/focus/tap inspect, clear no-text explanation. Preserve actual OCR and deterministic comparisons.

### COA
- Show the two selected document names side by side, overall exception count, human-review status; parameter selection opens associated page/row text or PDF highlight (bounded progressive enhancement). Distinguish unsupported format from genuine OOS.

### CampaignGuard
- Separate approved source pack, campaign draft, review overlay, suggested revision workflow, sign-off; headline and body both checked. Display approved/source-supported claims vs flagged asserted risks vs warning/disclaimer text. Avoid single green approval for any generated draft. Export always draft + MLR marking.

### SOP VoiceMate
- Clean conversation input, optional record button only when supported, honest speech availability, concise numbered safe steps, approved source citations, language controls, out-of-scope abstain and explicit bypass refusal. Always keep text mode usable when voice fails.

### Shared design system
- Follow `SHARED_FRONTEND_DESIGN_STANDARD_V1.md` as a proposal and the current repo UI guide as baseline; create tracked `docs/design/DESIGN_BRIEF.md`, `DESIGN_TOKENS.md`, `COMPONENT_INVENTORY.md`, `MOTION_POLICY.md`, `UX_ACCEPTANCE.md` and screenshot gallery. Ensure `AGENTS.md` references the approved rules.
- Keep zinc/off-white surfaces, restrained indigo core action, status colors with labels/icons, 4px spacing rhythm. Allow richer typography, deliberate hero composition and subtle Motion/CSS transforms in marketing ONLY. No wholesale framework migration or expensive animation dependencies without measurable benefit.

## 6. Implementation strategy and gates

### R0 - Baseline capture (no code changes)
- Inspect actual local repository, current SHA, branch, dirty files, code owners, existing instructions, current tests/routes and production deploy conventions.
- Create a NEW feature branch from the verified release base; do not edit `main` directly. Backup/snapshot production deployment state and record rollback SHA, configuration names (not secrets) and ports. Do not touch unrelated co-tenant services.
- Run and archive baseline tests and desktop/mobile screenshots; identify pre-existing failures. Reproduce user-reported issues where possible.
- Produce `docs/reviews/REMEDIATION/R0/REVIEW_PACKET.md`. Independent reviewer GO required to move to R1.

### R1 - Functional correctness, integration and safety (P0/P1)
- Repair LOGIC-01..09 and INT-01..03 based on reproduced root causes. LOGIC-10 can be addressed in R3. Handle unknown input fail-closed. Preserve deterministic comparison and approved-only SOP index.
- Test real Groq structured generation with schema validation and bounded retry behavior. Use API provider diagnostics without leaking keys/patient/supplier data.
- Test Sarvam STT and TTS via separate minimal server integration probes plus browser experience. Do not fake a successful voice feature. If live authorization/credits/service unavailable, disable voice CTAs, show accurate limitation and mark Voice readiness NO-GO (or request explicit feature-scope waiver to ship text-only).
- Attach exact before/after reproductions, unit/contract/held-out fixtures, external document tests, live provider integration status, safe failure behavior and server redacted request IDs. STOP for review.

### R2 - UX/visual quality and customer language
- Create two purposeful hero directions from actual product UI (one editorial/typographic, one interactive inspection story), show screenshots for owner choice; then implement the selected approach across all screens with reusable components.
- Remove empty-column artifacts, developer jargon, overly long result cards and inaccurate messages. Show clear processing and recoverable errors; preserve compliance and evidence.
- Test at 360x800, 375x812, 390x844, 768x1024, 1024x768 and 1440x900; keyboard, touch, reduced motion, slow network and browser behavior where available. Never equate build success with visual acceptance. STOP for review.

### R3 - Field-sales experience and reports
- Make presenter mode persist across routes and be toggleable; persona-specific tours for QA, Manufacturing and Marketing; correct Pair A vs Pair B narrative. One-click samples and reset; 2-minute intro is a high-level story, not a promise to fully complete four demos in 2 minutes.
- Provide customer-friendly PDF QC review report and watermark-protected CampaignGuard draft report (retaining or supporting MD only as a secondary export). Include source IDs/rows, status, generated-at time, reviewer blank fields, disclaimers; no fictitious regulatory sign-off.
- Verify print safety, exact text/content correspondence, download openability and cross-browser layout. STOP for review.

### R4 - Final independent QA, staging and go-live
- Run full automated test suite below on final commit; stage with production-like environment; verify live-provider smoke tests subject to API availability, then rehearse the complete buyer journey on laptop and real mobile.
- Produce exact release SHA, changelog, before/after captures, redacted test output, known limitations, per-feature demo readiness, operations guide and rollback instructions.
- **STOP before any production change and ask owner to approve exact SHA, target domain/server, expected downtime/risk and deployment action.** After explicit approval, deploy through existing documented isolated Docker/Nginx path; verify health, HTTPS, correct SHA, key pages, all 4 demos, mobile, field mode, exports, provider outage behavior, and co-tenant services. Roll back on failure. Independent reviewer provides LIVE GO / NO-GO.

## 7. Mandatory automated and manual regression coverage

Run existing repo commands (do not invent unavailable npm scripts):

```bash
npm ci
npm run lint
npm run typecheck
npm test
npm run build
npm run verify:server-only
npm run test:e2e
```

If command names differ in actual repo, map them explicitly and run equivalent checks. Do not alter tests merely to obtain green status. Capture exit codes and test counts. Preserve `data/evaluation/` held-out isolation from runtime fixtures. Run concurrency, provider timeout/402/429/400, upload-size/MIME/magic-byte, scan/no-text, stale/reset cleanup, CSP, rate limiting and server-only regressions. Avoid leaking secrets and unsafe medical content into logs.

Minimum acceptance examples:
- PackGuard builtin Carton A: expected expiry 10/2028 vs observed 10/2027 -> discrepancy; custom wrong expiry; clean; missing expiry -> needs review; blurred -> no false match. Validate exactly what 'product name match' means.
- COA: Pair A OOS assay 97.2 against 98-102; Pair B 5 mg/kg = 5 ppm; Pair C incompatible w/v vs w/w and missing analyte. External `coa_good.pdf` + `coa_specification.pdf`: assay 99.5 within 95-105, pH 7.1 within 6-8, moisture 1.2 below max 2, exclude reference metadata. External `coa_out_of_spec.pdf`: assay 110.3, pH 5.6, moisture 3.1 -> each discrepancy. Scanned-image-only PDF -> needs review, no invented data. Unsupported units -> needs review.
- CampaignGuard: explicit '100% safe', 'zero side effects', 'UCPMP approved' flagged; `Do not claim ...100% safe` NOT flagged as affirmative promotional endorsement; mixed texts handled; safe supported content no invented unsafe headline; prompt-injection text cannot control audit; headline+body+exports exactly match evaluated content; every case requires MLR sign-off.
- Groq: safe generation with citations, unsafe instruction handling via guardrails, strict schema, provider 400 diagnosis, 402/429/timeout graceful error. Mark LIVE inference only after observing upstream success, not screen text alone.
- SOP: English, Devanagari Hindi, Hinglish; approved-only SOPs and precise sections; superseded request warns/redirects; unrelated reimbursement question abstains without arbitrary QA referral; explicit skip-QA request BLOCKED; no false answers; source version and effective date visible.
- Sarvam STT: audio browser recording -> valid transcript; unknown codec, permission denied, unconfigured provider, quota, timeout all explained; state does not imply the old answer responded to new audio. TTS: generated answer audible, browser autoplay restrictions handled, play/stop/replay, synthetic voice availability clearly labeled.
- Presenter: ON persists showroom -> PackGuard -> COA -> CampaignGuard -> VoiceMate until OFF; Pair A wording accurate; global Reset clears uploaded files/visuals/results; no sample leaking between visitors.
- Exports: QC report accurate, source citations and reviewer blanks; CampaignGuard draft carries all flagged text, headline, explanatory reasons and `NOT APPROVED FOR PUBLICATION` on exported/print pages.
- Visual: baseline/after screenshots for every workspace in initial/input/loading/success/discrepancy/needs-review/blocked/error; no empty stretched columns, no clipped text; reduced motion; 44px touch target ambition; no decorative animation interfering with tasks.

Use `Pharma_AI_UX_and_Test_Kit.zip` fixture paths when present:
- `fixtures/packguard/{packguard_clean,packguard_wrong_expiry,packguard_missing_expiry,packguard_blurred}.png`
- `fixtures/coa/{coa_good,coa_out_of_spec,coa_incompatible_unit,coa_specification,coa_scanned_image_only}.pdf`
- `fixtures/campaign/{campaign_safe_draft,campaign_unsafe_claims,campaign_prompt_injection}.txt`
- `fixtures/sop/sop_queries.txt`
If these inputs require a corresponding synthetic master, add a named, documented TEST-only master fixture; never silently change a production reference to make a test pass. Keep holdout test fixtures separate from public demo examples.

## 8. Review-packet template (mandatory for every R gate)

Create under `docs/reviews/REMEDIATION/Rx/`:
- `REVIEW_PACKET.md` (scope, complete finding IDs, implementation summary, changed files, exact SHA, open risks, GO recommendation)
- `REPRODUCTIONS.md` (prior failure -> root cause -> fix -> before/after observed result)
- `TEST_RESULTS.md` (commands, exits, counts, sample-by-sample result, provider REAL/MOCKED/NOT TESTED classification)
- `UX_EVIDENCE.md` (screenshot names, device/browser/viewport, before/after, manual observations)
- `SECURITY_AND_SAFETY.md` (server-only, redaction, upload/rate checks, GxP disclaimers, provider quota risk)
- `DEPLOYMENT_STATUS.md` (NOT DEPLOYED / STAGING ONLY / PRODUCTION VERIFIED, plus exact target/SHA)
- `screenshots/` and redacted logs as applicable.

At each gate, provide user an easily copyable summary:

```text
Gate: R1/R2/R3/R4
Git SHA:
Implemented / deferred finding IDs:
Tests: PASS / FAIL / SKIPPED (with exact commands and counts)
Real provider checks: Groq __ ; Sarvam STT __ ; Sarvam TTS __
Before/after screenshots:
Remaining blockers and next action:
Deployment status (must not imply deployment before evidence):
Independent review requested: GO / CONDITIONAL GO / NO-GO
```

Independent ChatGPT reviewer MUST examine actual packet/screenshots/logs. Do not move to next gate without owner receiving independent GO; a tool-generated GO is only a self-assessment. No review packet is acceptable if it omits honest failures.

## 9. Final sales handover package

After authorized live verification create `docs/sales/` containing:
- `DEMO_RUNBOOK.md`: three persona paths (QA/Plant/Marketing), exact samples, 60-90 second talking points, question prompts, rescue path if a provider is down, correct disclaimers.
- `WHAT_IT_DOES_AND_DOES_NOT.md`: real current capabilities vs pilot-only/future promises; no production validation claims.
- `DEMO_READINESS_MATRIX.md`: PackGuard / COA / CampaignGuard / SOP text / STT / TTS as READY, LIMITED, or DISABLED with real evidence links.
- `FAQ_AND_OBJECTIONS.md`: data handling, sample limitations, human review, deployment/pilot options, pricing only if user authorized figures.
- `RELEASE_NOTES.md`: tested features, release SHA, known limitations, rollback reference, change owner.

No marketing collateral may claim live speech, arbitrary-format COA support, automated regulatory approval, or GMP-grade validation without passing evidence.

## 10. References and caveats for model integration

Verify current vendor docs and actual runtime contracts before changing adapters:
- Groq Chat Completions API: https://console.groq.com/docs/api-reference
- Groq Structured Outputs: https://console.groq.com/docs/structured-outputs
- Sarvam current models: https://docs.sarvam.ai/api/getting-started/models
- Sarvam STT: https://docs.sarvam.ai/api/api-guides-tutorials/speech-to-text/overview
- Sarvam TTS REST: https://docs.sarvam.ai/api/api-guides-tutorials/text-to-speech/rest-api

As verified in official documentation on 2026-12-16, current model examples include Groq `openai/gpt-oss-20b`, Sarvam STT `saaras:v4`, and Sarvam TTS `bulbul:v4-flash`. Groq structured-output and reasoning parameters are model-specific; unsupported combinations can return 400. Sarvam TTS `speaker` must be valid for the selected model and explicitly set per current docs. These are diagnostic leads, NOT verified root causes of observed user failures. No model's availability or account quota should be assumed for the user's provider account.

## 11. Release decision

GO for independent market demo requires:
- R1/R2/R3 approved; R4 complete, live endpoint independently checked, critical scenarios pass with evidence.
- No open P0 in any feature presented as operational. Disabled/limited components accurately labeled and excluded from unsupported sales claims.
- Known P1 exceptions disclosed to owner and explicitly approved; blocked issues do not disappear from report.
- Provider failures result in honest unavailability, not mocked success.
- User authorizes production deploy action for exact SHA/domain; rollback executed if required.

Final status vocabulary: `NOT STARTED`, `IMPLEMENTED - UNVERIFIED`, `LOCAL VERIFIED`, `STAGING VERIFIED`, `PRODUCTION VERIFIED`, `BLOCKED`, `WAIVED BY OWNER (SCOPE ONLY)`. No 'FINAL' claim without evidence.

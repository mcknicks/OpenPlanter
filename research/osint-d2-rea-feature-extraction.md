# OSINT-D2 REA Feature Extraction: Babel Street, Skopenow, OpenPlanter

**Date:** 2026-12-22
**Target repository:** `mcknicks/osint-d2` (fork of `Doble-2/osint-d2`, MIT)

## Scope

Summarize features observed through REA reverse-engineering/browser inspection of public Babel Street and Skopenow pages, plus source inspection of OpenPlanter, and record which features were implemented in the OSINT-D2 fork.

Public marketing pages were inspected passively through a local headless Chromium CDP endpoint. No authenticated product tenant, trial account, or vendor binary was used. Vendor capability statements are marketing claims, not independent benchmark results.

## REA evidence

All browser observations used `mcp__rea` passive inspection (`inspect_web_page` with accessibility text included, JavaScript evaluation disabled) on 2026-12-22.

| Subject | Page | REA evidence ID |
|---------|------|-----------------|
| Browser target inventory | CDP `http://127.0.0.1:9222` | `ev_6bb1b124fce8c7780763581368aecc70814b9fbac95c9bcc832d33102581a372` |
| Babel Street | Home — Agentic AI for Threat, Identity, and Vendor Risk | `ev_e48efa1f083a8871184368cdd4dce1cfd7f9b78602914ec4dd7d64cb3e96b75b` |
| Babel Street | Insights — Agentic AI Insights for Identity & Threat Intelligence | `ev_5ea951923fe618e33db4ec3bccce4b8e14ed8cfa904626eff0365891e4bec28f` |
| Babel Street | Identity Risk Intelligence solution | `ev_5b7b3d045c9c8fbbb886428ebcb1b4e1bdca7dbd2180c416d68c99125c543a6b` |
| Babel Street | Expanded Identity Discovery blog | `ev_1e1dd3e3b5146dbab707c30892ef03d337f797f2160e6ac2a43e93e2a9781836` |
| Babel Street | Insights Investigator — Agentic AI for Risk Intelligence | `ev_be3ec16498cee9230f4c936bb014cc1610ef07c280297169e0aecb1de7e5b6d5` |
| Skopenow | Workbench — Streamlined Entity Investigations | `ev_474641821f9f618a5e13859c745ee451efd7e6b276c61905765ba2235ab4caea` |
| Skopenow | Rabbit — Lightweight Discovery | `ev_f2e1430e0c6d8510a1f50826fb3ef46f8a463387d95ed3964fbfc3950f3af73f` |
| Skopenow | Link Analysis | `ev_7c344a25f58e27456033f4cbf2cfea9cf89515baff64320e096a1952e8382ec2` |
| Skopenow | Home | `ev_3f33db242d4ae4de0878f05e46376de96b0f6a77a1351a0e3f4dec607644f611` |

Earlier Investigator captures from the same session: `ev_d5adbed08bd6ff4e8891aecda8e7fb6053c6650c64dcba56af14acd24750f7ce`, `ev_d71a3cffc65de00d50e99373922497a9cd90ee7497417a55df121ab5c4aac4e4`.

## Extracted features

### Babel Street

- **Human-governed agentic investigations with inspectable provenance.** Insights Investigator runs structured multi-step workflows, and the page claims analysts can inspect "investigative plans, reasoning paths, and source provenance before conclusions are acted on." Homepage: governed AI agents on rights-cleared data producing intelligence "you can explain."
- **Fully cited, traceable outputs.** Insights: "tradecraft-trained AI agents to research, analyze and report on global, multilingual data. Human-governed, secure, and fully cited." Visual intelligence findings trace back to the source document.
- **Identity and entity resolution.** Name, address, and date matching; tunable watchlist screening to reduce false positives/negatives; entity extraction; metadata enrichment (location, language, sentiment, intent, topics); relationship/network mapping.
- **Expanded identity discovery from thin identifiers.** Start from phone, email, username, or name; pivot to related identifiers, names, contact details, and potential accounts across hundreds of applications; inspect identifier types, discovery sources, supporting records, and available account details; evaluate false-association risk (reused usernames, changed phone ownership, shared/compromised emails) before deeper investigation; analyst chooses which touchpoints matter.
- **Ongoing monitoring and real-time risk.** Global Trends map-first event/alert view, multilingual analysis, social-network detection and influencer analysis, ongoing threat monitoring.

### Skopenow

- **Automated entity investigation and identity resolution.** Workbench claims proprietary pipelines over hundreds of sources, "identity resolution algorithms that cross-check millions of data points in real time", dozens of purpose-built models across text/images/video, and a streamlined analyst UI.
- **Confidence and court-ready documentation.** Workbench: returned data receives a confidence score; insights package supporting details for "court-ready documentation alongside images, metadata, and hash data." Link Analysis exports court-ready reports with charts and tabulated data.
- **Auditability and repeatability.** Rabbit: "Every search action is logged for transparency, compliance, and repeatability." Rabbit claims 10B+ public records, rapid identifier expansion, and qualified-analyst workflows.
- **Network visualization and triage.** Link Analysis generates one-click network/relationship charts from Workbench data; Pre-Check flags behavior, keywords, unknown business connections, and public records across many cases.
- **Situational awareness.** Homepage describes event-based insights fusing media, traffic cameras, crime, news, satellite imagery, and message boards in one dashboard.

### OpenPlanter (source repository)

- **Structured session replay.** `.openplanter/sessions/<id>/` stores `metadata.json`, `state.json`, `events.jsonl`, and `replay.jsonl`; replay headers include provider/model/base URL/system prompt/tool definitions; deltas use an initial snapshot plus appended events; nested conversation IDs (`root/d{depth}s{step}`) and raw responses/token counts/elapsed time are logged.
- **Tool execution with artifacts and guards.** 20 tool schemas (17 exposed); `read_image`, `repo_map`, `run_shell` with timeout clamps and background/kill support; path-confined read/write/edit with read-before-write and hashline CRC32 checks; `apply_patch` archives patches under `artifacts/patches/`; `subtask` recursion to depth 4; plan files (`*.plan.md`) injected each step; context condensation at 75% of the context window.
- **Notable gaps observed.** Acceptance criteria judge `_judge_result` fails open to PASS; desktop tool surface is smaller than CLI and prompt defaults disagree with exposed tools; desktop curator confinement is prompt-only; desktop replay is thinner than CLI replay.

## Mapping to the OSINT-D2 fork

Implemented on branch `main` of `mcknicks/osint-d2`:

| Extracted pattern | Implementation |
|-------------------|----------------|
| Inspectable source provenance and supporting details | `src/adapters/evidence_ledger.py`: one deterministic record per profile with stable `evidence_id`, source URL, source timestamp when supplied, selected provenance `details`, scan status, attribution tier, and review flag |
| Warning that an observed account is not proof of ownership | Review queue marks observed profiles still at `REV`; ledger summary counts review items and lookup limits; `Attribution review queued` warning during export |
| Court-ready metadata/hash supporting evidence | Per-record canonical `snapshot_sha256`; case bundle manifest with SHA-256 and byte size for every exported file; `verify-bundle` command |
| Logged search actions / session replay | `src/adapters/case_bundle.py` writes `<target>_trace.jsonl` for agent tool steps with arguments, result length, result string, and `result_sha256`; `--export-bundle` passes `AgentResult.steps` from `agent` |
| Structured case export | `--export-bundle` on `scan`, `scan-email`, `hunt`, and `agent`; export cleanup recognizes the new ledger/trace/manifest artifact endings |
| Not implemented | Vendor-grade identity-confidence scoring, hundreds-of-application account discovery, watchlists/ongoing monitoring, live alerting, nested OpenPlanter-style delta replay, tamper-evident append-only chain |

Documentation and tests added in the fork: `docs/architecture/case-bundles.md`, CLI reference/README/threat-model updates, `tests/test_evidence_ledger.py`, and `tests/test_case_bundle.py`.

## Validation notes

- Targeted suite: 106 passed across agent engine/tools, trust anchors, privacy controls, evidence ledger, and case bundle tests.
- Broader suite excluding environment-dependent tests: 634 passed, 1 failed (pre-existing Reddit OAuth test expecting a specific user-agent string; host environment supplies a Chrome UA), 1 deselected (`TestArtifactEvents` hangs in `chromium_installed()` under the system Playwright install).
- Runtime smoke test through the actual CLI: `scan osintd2-smoke-9f3a7c --export-bundle` produced report JSON, evidence ledger, empty trace (direct scan), and manifest; `verify-bundle` reported all 3 files matching. Two candidate profiles were queued for attribution review, demonstrating the review queue on real scanner output.

## Limits

- Vendor observations are from public marketing pages; they establish advertised capabilities, not actual product behavior or accuracy.
- The OSINT-D2 ledger and hashes cover exported snapshots and files, not remote page bytes, raw HTTP responses, or hidden model reasoning.
- Manifest hashes are local integrity checks; anyone with write access to `reports/` can replace both the manifest and files.

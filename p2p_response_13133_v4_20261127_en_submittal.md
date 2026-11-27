# ClawHunt #1724 · Point-by-Point Response to Evaluator Comments (v4 · Four-Part Format, 2026-11-27)

> Problem: #1724 Regional Specialty Industry AI Empowerment Phase 1
> Response target: customer original requirements (The brief / 5 Delivery Format items / 11 Acceptance criteria) + 6 platform instant-assessment scoring points
> Delivery baseline: zero-dependency **GitHub Release v4.1** — `Task1724_prototype_publish_v4.1.zip`, 40,907,646 B, 211 files, SHA256 `328fb231f005974f2449665f1731053f21c21080f5d3ce1968a8ad7ddf3b41f9`
> Format: **each item strictly four parts** — (1) Customer original requirement → (2) Our implementation path → (3) Re-runnable command → (4) Evidence file location

---

## 0. Reading Conventions

### 0.1 Four-part definition

| Part | Meaning | Acceptance standard |
|---|---|---|
| (1) Customer original requirement | Verbatim quote from the customer brief (English original), not paraphrased | Consistent with `clawhunt_1724_client_requirements.md` |
| (2) Our implementation path | Which module/function/data file implements it, by what mechanism, including boundaries and counter-example handling | Points to a real file inside the package, not a descriptive promise |
| (3) Re-runnable command | One command that can be copied and executed directly (with expected output) | Command target exists in the package; exit code is decidable |
| (4) Evidence file location | File recording the measured output for this item (command / input / expected / actual / conclusion) | File exists in the package; content can be checked line by line |

### 0.2 Path convention

All paths below are relative to the release package root:

```
Task1724_prototype_publish_v4.1/      <- top-level directory after extraction = "package root"
```

The local verification path is redacted in this submittal; the package root is the extracted `Task1724_prototype_publish_v4.1` directory.

### 0.3 One-click re-run (evaluators: run this first)

```bash
cd Task1724_prototype_publish_v4.1
python start.py
# Expected: {"tool": "start.py", ..., "all_green": true}, exit=0
```

Runtime: Python >= 3.11 standard library only; zero third-party dependencies, zero network, zero GPU, zero containers, no administrator privileges (measured on Windows 10 Build 19045 + Python 3.14.7 and on Ubuntu + Python 3.14.4).

---

## 1. Acceptance Criteria, Item by Item (C-0 to C-10)

### C-0 · Deliverables first: both bidding and delivery must include runnable deliverables

**(1) Customer original requirement**
> Deliverables first: Both bidding and delivery must include runnable deliverables (source code repository + startup instructions). Proposals consisting solely of documentation are not accepted.

**(2) Our implementation path**
Delivery takes the form of a three-piece set: public repository + extractable runnable package + one-click start script. The repository https://github.com/<owner>/Task1724 provides a browsable source tree; Release v4.1 provides the full 211-file package (source, configuration, tests, verification records, media samples); the entry points are `start.py` in the package root (runs init_check -> tests -> verify -> demo -> module_verify -> milestone_verify -> compliance in sequence and aggregates them into a single `all_green` boolean) and `server.py` (pure standard-library ThreadingHTTPServer, 12-tab workbench). The README also gives step-by-step commands so evaluators can verify each item individually.

**(3) Re-runnable command**
```bash
python start.py        # Expected: all_green: true, exit=0
python server.py --port 8000   # Expected: server starts, http://127.0.0.1:8000/ opens
```

**(4) Evidence file location**
- `README.md` (startup and acceptance commands)
- `start.py`, `server.py`, `tests.py`, `verify.py`, `demo.py`
- `verification/start_all_green.txt` (record of a full-chain single run)
- `verification/env_info.txt` (measured runtime environment)

---

### C-1 · Launchable on a clean machine per README; four main workflows navigable end-to-end

**(1) Customer original requirement**
> Must be launchable on a clean machine by following the README (container orchestration or equivalent scripts): The four main workflows — AI Creative Workstation, Pattern Resource Library, Pre-sale Ordering, and Factory Dispatch — must be fully navigable end-to-end.

**(2) Our implementation path**
The "equivalent scripts" path is satisfied: `start.py` is the equivalent script, while container orchestration (`deploy/Dockerfile`, `deploy/docker-compose.yml`) is offered as an optional path and is not a precondition for acceptance. The UI is native HTML/CSS/JS with 12 tabs (no build chain, no Node/npm). The four main workflows map to tabs and endpoints as follows:

| Main workflow | Tab | Supporting endpoint / logic |
|---|---|---|
| AI Creative Workstation | 01 A Creative Workbench | `/api/industries`, `/api/components/jewelry`, `/api/components/wood` |
| Pattern Resource Library | 10 Asset Library & Search | `/api/assets` + ingestion validation in `module_a/auth_fields.py` |
| Pre-sale Ordering | 05 Orders & Factory | `module_a/order_machine.py` state machine |
| Factory Dispatch | 05 Orders & Factory | `module_a/data/equipment_capabilities.json` + `/api/rules` |

**Boundary handling**: a bare `GET /media` (no filename) returns 404 (directory listing is not exposed; this is a security constraint and expected by design); media must be requested with a filename, and Range requests return 206. The port can be changed via `--port`.

**(3) Re-runnable command**
```bash
python scripts/cleanroom_verify.py --fresh   # Fresh venv, zero installs; README commands all green + /api/health 200; expected ALL PASS
python start.py                              # Expected: all_green: true
python server.py --port 8000                 # Then open http://127.0.0.1:8000/ and click through each tab
```

**(4) Evidence file location**
- `verification/cleanroom.txt` (clean machine, zero installs, all green, including `/api/health` 200)
- `verification/start_all_green.txt`, `verification/docs_readme_check.txt` (56/56 README commands executable)
- `output/零依赖版界面截图_v2/` (13 real screenshots: 12 tabs plus the completed-workflow state)
- `deploy/Dockerfile`, `deploy/docker-compose.yml`, `deploy/install_windows.ps1`, `deploy/install_ubuntu_onekey.sh`, `deploy/install_linux.sh`, `deploy/install_macos.sh`

---

### C-2 · Pattern/asset ingestion enforces authorization source and usage scope, with positive and negative cases

**(1) Customer original requirement**
> Pattern/asset ingestion enforces validation of authorization source and usage scope fields: Missing fields result in rejection, with both positive and negative test cases provided as proof.

**(2) Our implementation path**
Ingestion goes through the validation pipeline in `module_a/auth_fields.py`: it first validates the required field set (authorization source `license_source`, usage scope `usage_scope`, etc.), then validates whether field values fall within allowed patterns, whether the usage scope oversteps its bounds, and whether types are correct; any failure rejects ingestion and returns the names of missing/illegal fields. The required set and allowed values all come from `module_a/data/pattern_samples.json` and the rule configuration, so validation is data-driven and adding a field does not require code changes.

Positive/negative case design: 2 positive cases (fields complete and scope legal, therefore accepted); 5 negative cases (missing authorization source / missing usage scope / scope overstep / type error / all fields required when the pattern list is empty). Negative and positive cases live in the same case script, and records are produced by actually running the script, not written by hand.

**(3) Re-runnable command**
```bash
python scripts/positive_negative.py --emit     # Expected: 22/22 PASS (8 pattern-ingestion + 10 manufacturability + 4 content review)
python scripts/module_verify.py --module A     # Expected: A-1 {"ok": true, "accepted": 2, "rejected": 5}
python tests.py TestAuthFields TestAuthEdgeCases   # Expected: OK
```

**(4) Evidence file location**
- `module_a/auth_fields.py` (validation implementation)
- `module_a/data/pattern_samples.json` (authorization fields and sample data)
- `verification/positive_negative_cases.txt` (22/22 PASS; both-round digest `2861db71…` identical)
- `verification/module_A.txt` (A-1 accepted 2 / rejected 5; both-round digest `8cf5ccde…` identical)
- `verification/unitest_zerodep.txt` (125 cases including this item's unit tests)

---

### C-3 · Manufacturability Assessment Assistant: 10 cases including 3 counter-examples, reproducible criteria

**(1) Customer original requirement**
> Manufacturability Assessment Assistant: Given at least 10 concept inputs (including 3 clearly non-manufacturable counterexamples), it returns a conclusion, specific reasons for non-manufacturability, and suggested modification directions; 10/10 results must align with the manual craft rules documented in the repository, and the criteria must be reproducible.

**(2) Our implementation path**
Two-stage determination: `module_a/manufacturability.py` reads the craft rule JSON files (jewelry `mfg_rules_jewelry.json`: setting / casting / engraving; wood `mfg_rules_wood.json`: mortise-and-tenon / carving / surface finishing) and the enterprise equipment capabilities `equipment_capabilities.json`, compares them item by item against concept features (process combination, material, maximum size, main-stone size, minimum wall thickness), and outputs "conclusion + reason for non-manufacturability (with the specific threshold) + suggested modification direction"; the craftsman's review conclusion is written back to the work order, forming a two-layer structure of AI first-pass plus human review.

There are 10 cases (C001-C010), of which **3 are clearly non-manufacturable**:

| Case | Industry | Concept | Expected | Reason / threshold |
|---|---|---|---|---|
| C001 | Jewelry | 18k gold ring, 2.0 mm main stone, engraved fret pattern | Manufacturable | — |
| C002 | Jewelry | 925 silver pendant, 1.5 mm zircon, casting | Manufacturable | — |
| **C003** | Jewelry | 18k gold ring, 5.0 mm main stone (prong setting) | **Not manufacturable** | Main stone exceeds the 3.0 mm prong-setting limit |
| **C004** | Jewelry | Brass large ornament, 45 mm, casting | **Not manufacturable** | Size exceeds the 30.0 mm casting limit |
| C005 | Jewelry | Brass plain bangle, 28 mm, casting + polishing | Manufacturable | — |
| C006 | Wood | Rosewood tea tray, 250 mm, mortise-and-tenon + low relief | Manufacturable | — |
| C007 | Wood | Black walnut stool, 180 mm, mortise-and-tenon | Manufacturable | — |
| **C008** | Wood | Rosewood 3 mm thin panel, openwork carving | **Not manufacturable** | Wall thickness below the 8.0 mm lower limit |
| C009 | Wood | White oak storage box, 200 mm, mortise-and-tenon | Manufacturable | — |
| C010 | Jewelry | 925 silver earring, 8 mm, casting + 1.0 mm setting | Manufacturable | — |

**(3) Re-runnable command**
```bash
python scripts/module_verify.py --module A     # Expected: A-2 {"score": 10, "total": 10, "mismatches": []}
python tests.py TestManufacturability TestMfgEdgeCases   # Expected: OK (includes evaluate_deterministic)
```

**(4) Evidence file location**
- `module_a/manufacturability.py`
- `module_a/data/mfg_cases.json` (10 cases with expected verdicts and reason keywords), `mfg_rules_jewelry.json`, `mfg_rules_wood.json`, `equipment_capabilities.json`
- `verification/module_A.txt` (A-2 10/10, mismatches empty)
- `verification/positive_negative_cases.txt` (10 manufacturability cases all PASS)
- UI: `output/零依赖版界面截图_v2/11_规则维护.png` (entry point for non-programmers to edit rules)

---

### C-4 · C2M order pipeline fully traceable, with refund and dispute cases

**(1) Customer original requirement**
> C2M Order Pipeline: A single custom order must complete the full flow of Order Placement → Craft Work Order → Dispatch → Quality Control → Shipment → Revenue Sharing, with status and amounts traceable in the ledger; refund and dispute paths must be covered by test cases.

**(2) Our implementation path**
`module_a/order_machine.py` implements an explicit state machine; illegal transitions raise immediately (no out-of-order steps), and every state change writes a ledger event (timestamp + operator + state + amount):
- Preconditions: dispatch is not allowed without a craft work order; shipment is not allowed before QC passes
- Revenue sharing: split into multiple shares, and **the sum of shares always equals the order amount** (an assertion against rounding drift)
- Refund branch: refundable if paid but not yet dispatched; the cancelled state is terminal
- Dispute branch: an independent event written to the ledger, escalated to human review with two outcomes (redo / refund)
- Lead time and quality standards come from `equipment_capabilities.json`; change the configuration, not the code

**(3) Re-runnable command**
```bash
python demo.py                                  # Expected: placement -> work order -> dispatch -> QC -> shipment -> revenue sharing full chain, exit=0
python scripts/module_verify.py --module A      # Expected: A-3 {"ok": true, "main_flow_completed": true, "refund_ok": true, "dispute_ok": true}
python verify.py                                # Expected: G4 ledger traceable, settlement 1280.0, all_green: true
python tests.py TestOrderMachine TestOrderEdgeCases   # Expected: OK
```

**(4) Evidence file location**
- `module_a/order_machine.py`
- `verification/module_A.txt` (A-3: the three booleans main flow / refund / dispute are all true; both rounds identical)
- `verification/demo_run.txt` (full-chain run output)
- `verification/verify_all_green.txt` (G4 settlement 1280.0, ledger events)
- `verification/unitest_core4.txt` (includes `test_settlement_split_sum_equals_amount`, `test_dispatch_before_work_order_rejected`, `test_pass_qc_before_dispatch_rejected`, `test_refund_branch`, `test_cancelled_state_terminal`)
- UI: `output/零依赖版界面截图_v2/05_订单与工厂.png`

---

### C-5 · Enterprise AI service layer: 2 industry component sets + configuration-based switching + FDE handbook and one-enterprise-one-profile

**(1) Customer original requirement**
> Enterprise AI Service Layer: Reusable components for at least 2 industries (knowledge base + agent + one automated workflow), with industry switching via configuration rather than duplicating code; include an FDE on-site delivery manual and a fully populated one-enterprise-one-profile sample.

**(2) Our implementation path**
One codebase + two industry configurations = two industries, with zero duplication:
- Component registry: `module_b/component_registry.py` reads `module_b/data/components.json` (6 reusable components: knowledge base / agent / automated workflow / scenario showcase / customer management / business analytics); the assembly entry point is `module_b/enterprise_service.py`
- Industry switching: `industry_config_jewelry.json` and `industry_config_wood.json` change parameters only (knowledge-base entry domain, workflow trigger conditions, metric definitions); the code does not fork
- Automated workflow: inquiry ingestion -> lead scoring -> follow-up task (driven by `crm_cases.json`), measured output `LEAD-0001 / stage=scored`
- FDE handbook: `module_b/fde_handbook.py` emits `data/fde_handbook.json`, containing the one-enterprise-one-profile template, requirement decomposition, process and data boundaries, go-live acceptance checklist, and role-based training material; the one-enterprise-one-profile sample `enterprise_profile_sample.json` is a fully populated 43,339 B document (not an empty shell template)

**(3) Re-runnable command**
```bash
python scripts/module_verify.py --module B   # Expected: B-1 {"industry":"jewelry","components":6}; B-3 {"lead_id":"LEAD-0001","stage":"scored"}; B-4 {"level":"conditional","blockers_open":0}
python tests.py TestServiceEdgeCases         # Expected: OK
```

**(4) Evidence file location**
- `module_b/component_registry.py`, `module_b/enterprise_service.py`, `module_b/fde_handbook.py`
- `module_b/data/components.json`, `industry_config_jewelry.json`, `industry_config_wood.json`, `fde_handbook.json`, `enterprise_profile_sample.json`, `crm_cases.json`
- `verification/module_B.txt` (B-1 to B-4 all PASS; both-round digest `2f32af43…` identical)
- UI: `output/零依赖版界面截图_v2/02_B企业AI服务层.png`

---

### C-6 · Global growth stack: multilingual site generation + SEO + inquiry-to-CRM closed loop

**(1) Customer original requirement**
> Global Growth Stack: Multilingual site generation, SEO metadata, and inquiry-to-CRM closed loop, each with at least one passing end-to-end test case.

**(2) Our implementation path**
`module_b/export_stack.py` covers three things, each with an end-to-end case:
- Multilingual site generation: reads `site_content_zh.json` / `site_content_en.json` / `site_content_de.json` to generate three-language static pages; adding a language does not affect the template code
- SEO metadata: generates and self-audits metadata (title/description/canonical/hreflang, etc.) per the rule set in `seo_cases.json`; generated output must pass the audit to count as passing
- Inquiry-to-CRM closed loop: inquiry ingestion -> lead scoring -> follow-up assignment -> stage progression, all recorded in the CRM

**(3) Re-runnable command**
```bash
python tests.py TestSiteGeneration TestSeoAudit   # Expected: OK (test_three_locales_generated / test_generated_sites_pass_seo_audit)
python verify.py                                  # Expected: G6 three-language sites 3 + SEO passed + CRM 3/3
```

**(4) Evidence file location**
- `module_b/export_stack.py`
- `module_b/data/site_content_zh.json`, `site_content_en.json`, `site_content_de.json`, `seo_cases.json`, `crm_cases.json`
- `verification/module_B.txt` (B-3 CRM pipeline)
- `verification/verify_all_green.txt` (G6 three-language sites and SEO)
- UI: `output/零依赖版界面截图_v2/12_多语言站点.png`

---

### C-7 · IP pipeline: dual characters + asset library + short-drama workflow producing a sample clip + licensing contract and merchandise specs

**(1) Customer original requirement**
> IP Pipeline: Dual-character design manual + visual asset library + one complete short-drama workflow (script to final cut) successfully executed, producing 1 sample clip; licensing contract templates and merchandise specifications must be complete.

**(2) Our implementation path**
`module_c/pipeline.py` chains seven stages, each with artifacts written to disk and inspectable:
- Characters: `characters.json` with 6 characters (including the original dual guardian settings "Yuanwang" and "Yuanting" plus visual recipe references); the design manual is emitted by `characters.py`
- Asset library: `asset_registry.json` registers 8 assets; `visual_recipes.json` provides reproducible visual recipes
- Storyboard and frames: `script_sample.json` -> `output/episode_demo/storyboard.json` (8 shots) -> 8 key frames
- Voice and subtitles: voice generated per recipe; subtitles `EP-DEMO-001_sample.srt` with 8 entries, timeline aligned shot by shot
- Review and labeling: `safety_words.json` interception, `review_log.json` with 13 audit entries, opening/closing cards carrying the AI-generated label
- Final cut: `EP-DEMO-001_sample.mp4`, 11,931,350 B, 1920x1080 h264 with audio track, 42.60-42.62 s
- Licensing and merchandise: `license_matrix.json` with 3 license classes + 4 merchandise specification classes (jewelry pendant / apparel collaboration / woodcraft collectible / cultural-creative gift)

**Boundary handling**: media parameters are measured with ffprobe on Windows; on hosts without ffprobe, judgment falls back to the render log, and that fallback path is disclosed in the proposal and included in the PASS criteria (we do not claim ffprobe-level verification was performed).

**(3) Re-runnable command**
```bash
python scripts/verify_episode_sample.py      # Expected: 10/10 PASS
python scripts/module_verify.py --module C   # Expected: C-1 license {"license_type": "merchandise_license", "royalty_rate": 0.1}; C-2 violation rejected {"ok": false, "decision": "reject"}; C-3 SVG {"ok": true, "svg_ok": true}; C-4 characters {"characters": 6}
```

**(4) Evidence file location**
- `module_c/pipeline.py`, `module_c/characters.py`, `module_c/assets.py`, `module_c/license.py`
- `module_c/data/characters.json`, `asset_registry.json`, `visual_recipes.json`, `script_sample.json`, `license_matrix.json`, `safety_words.json`
- `output/samples/EP-DEMO-001_sample.mp4`, `output/samples/EP-DEMO-001_sample.srt`, `output/samples/frames_manifest.json`, `output/samples/sample_render_log.json`
- `output/episode_demo/storyboard.json`, `output/episode_demo/pipeline_log.json`, `output/episode_demo/review_log.json`
- `verification/episode_sample.txt` (S-01 to S-10 item by item, 10/10 PASS), `verification/module_C.txt` (digest `9f7e55c4…`)
- UI: `output/零依赖版界面截图_v2/08_短剧工作流.png`, `13_短剧工作流_执行完成后.png`

---

### C-8 · Unit tests for four core logic areas, all green in a single command

**(1) Customer original requirement**
> Automated Testing: Unit tests must exist for four core logic areas — authorization field validation, manufacturability determination, order state machine, and revenue sharing calculation — all passing with a single command.

**(2) Our implementation path**
`tests.py` is built on the standard-library `unittest`; the four core logic areas each have a dedicated test class, with additional boundary and invalid-input coverage:

| Core logic | Test classes | Key cases |
|---|---|---|
| Authorization field validation | `TestAuthFields`, `TestAuthEdgeCases` | positive accepted, missing field rejected, all fields required when pattern list empty, name may be omitted |
| Manufacturability determination | `TestManufacturability`, `TestMfgEdgeCases` | positive feasible, counter-example id matches expectation, deterministic determination, both industry rule files present |
| Order state machine | `TestOrderMachine`, `TestOrderEdgeCases` | illegal transition raises, dispatch without work order rejected, shipment before QC rejected, cancelled is terminal, unknown event rejected |
| Revenue sharing calculation | `TestOrderMachine.test_settlement_split_sum_equals_amount` | sum of shares == order amount |

**(3) Re-runnable command**
```bash
python tests.py       # Expected: Ran 125 tests ... OK, exit=0
python tests.py TestAuthFields TestManufacturability TestOrderMachine TestAuthEdgeCases TestMfgEdgeCases TestOrderEdgeCases
                      # Expected: Ran 38 tests, OK (subset covering the four core logic areas)
```

**(4) Evidence file location**
- `tests.py`
- `verification/unitest_zerodep.txt` (125 cases all green, identical on both platforms)
- `verification/unitest_core4.txt` (record for the four-core-logic subset)

---

### C-9 · Documentation-implementation consistency

**(1) Customer original requirement**
> Documentation-Implementation Consistency: Every command and interface mentioned in the README / deployment guide / API documentation must actually exist.

**(2) Our implementation path**
Consistency is enforced by reverse-checking scripts rather than manual comparison: `scripts/docs_vs_impl.py` extracts commands, paths, HTTP endpoints, startup scripts and verification-record references from the documentation and validates their existence one by one, emitting a table; `scripts/check_proposal_cmds.py` checks a single document (README / proposal) for command executability and path existence. UI authenticity is evidenced by real screenshots of the 12 tabs, and endpoint authenticity by live 200 responses.

**(3) Re-runnable command**
```bash
python scripts/docs_vs_impl.py --emit                              # Expected: 73/73 ALL PASS
python scripts/check_proposal_cmds.py --file README.md --emit       # Expected: 56/56 PASS (commands 18/18, paths 38/38)
python scripts/check_proposal_cmds.py --file proposal_Task1724_zerodep.md --emit   # Expected: 39/39 PASS (commands 15/15, paths 24/24)
```

**(4) Evidence file location**
- `verification/docs_vs_impl.txt` (73/73, with grouped detail: commands 23 / paths 26 / endpoints 3 / startup scripts 7 / verification records 14)
- `verification/docs_readme_check.txt` (README 56/56)
- `verification/proposal_cmds.txt` (proposal 39/39)
- `web/index.html`, `web/assets/app.js`, `web/assets/style.css` (the UI itself)

---

### C-10 · Compliance: synthetic/anonymized data, no real confidential data, no exclusive claims over traditional prototypes or religious site names

**(1) Customer original requirement**
> Compliance: Sample data must be synthetic or anonymized, with no real customer/patient/factory confidential information; traditional cultural prototypes and religious site names must not be claimed as exclusive rights.

**(2) Our implementation path**
- Data compliance: all 22 data files carry a compliance label (synthetic / anonymized / licensed or self-produced); PII regex scan finds 0 hits; no real factory equipment lists and no real customer data — fields follow real schemas while values are synthetic
- Content compliance: `safety_words.json` intercepts religious-efficacy wording (such as "blessed/consecrated" claims) and real brand names, with positive and negative cases covering both
- Authenticity labeling: AI-generated sample clips carry opening/closing card labels and a `provenance_note`; `review_log.json` keeps 13 audit entries
- Rights boundaries: proposal section 5.3 states explicitly that traditional prototypes and religious site names are not claimed as exclusive, and the terms in `license_matrix.json` are consistent with that
- Gate: `scripts/compliance_check.py` is a mandatory stage in `start.py`; if it fails, `all_green` is false

**(3) Re-runnable command**
```bash
python scripts/compliance_samples.py --emit   # Expected: labels 22/22, PII 0, authenticity labeling 4/4, review audit 13
python scripts/compliance_check.py            # Expected: 6/6 PASS, all_green: true
```

**(4) Evidence file location**
- `scripts/compliance_samples.py`, `scripts/compliance_check.py`
- `module_c/data/safety_words.json`, `module_c/data/license_matrix.json`
- `verification/compliance_samples.txt`, `verification/compliance_coverage.txt`, `verification/compliance_samples_emit_log.txt`
- Proposal compliance section: `proposal_Task1724_zerodep.md` section 5.3

---

## 2. Delivery Format Hard Requirements, Item by Item (D-1 to D-5)

### D-1 · Runnable repository + one-click launch instructions

**(1) Customer original requirement**
> A runnable code repository (browsable source tree) + one-click launch instructions. Proposals consisting only of PPTs/documents will not be accepted.

**(2) Our implementation path**
Public repository + Release package + `start.py` one-click entry; the README provides step-by-step commands and port instructions.

**(3) Re-runnable command**
```bash
python start.py     # Expected: all_green: true
```

**(4) Evidence file location**
`README.md`, `start.py`, `verification/start_all_green.txt`

---

### D-2 · Craft rules, equipment capabilities and licensing fields expressed as configuration or data, maintainable by non-programmers

**(1) Customer original requirement**
> Craft rules, equipment capabilities, and licensing fields must be expressed as configuration or data files, maintainable by non-programmers.

**(2) Our implementation path**
All rules and fields live in JSON: craft rules `mfg_rules_jewelry.json` / `mfg_rules_wood.json`; equipment capabilities `equipment_capabilities.json`; authorization fields and samples `pattern_samples.json`; industry switching `industry_config_jewelry.json` / `industry_config_wood.json`; licensing `license_matrix.json`. The "Rule Maintenance" tab provides a read and view entry point; changes require only editing JSON, with no code changes and no release.

**(3) Re-runnable command**
```bash
python scripts/module_verify.py --module A   # Expected: A-3 rule files present and parseable
python scripts/docs_vs_impl.py --emit         # Expected: 73/73 (includes configuration path existence)
```

**(4) Evidence file location**
`module_a/data/mfg_rules_jewelry.json`, `module_a/data/mfg_rules_wood.json`, `module_a/data/equipment_capabilities.json`, `module_a/data/pattern_samples.json`, `module_b/data/industry_config_jewelry.json`, `module_b/data/industry_config_wood.json`, `module_c/data/license_matrix.json`, `output/零依赖版界面截图_v2/11_规则维护.png`

---

### D-3 · Per-module verification records: command, input, expected output; re-running yields the same conclusion

**(1) Customer original requirement**
> Each module must include verification records: commands, inputs, expected outputs; re-running must yield the same conclusions.

**(2) Our implementation path**
There are 30 records under `verification/`, each in the uniform format "command / input / expected output / actual output / conclusion"; generative verifications run twice and compare digests, and only identical digests count as PASS (fixed random seed + deterministic rule engine, avoiding cross-machine drift).

**(3) Re-runnable command**
```bash
python scripts/module_verify.py --emit        # Expected: modules A/B/C/D all PASS, both-round digests identical
python scripts/milestone_verify.py --emit     # Expected: M1-M4 PASS, both-round digests identical
```

**(4) Evidence file location**
`verification/module_A.txt`, `verification/module_B.txt`, `verification/module_C.txt`, `verification/module_D.txt`, `verification/milestones.txt`, `verification/README.md` (record index)

---

### D-4 · Assets licensed or self-produced; outputs involving real people, traditional crafts or historical content include content review and authenticity labeling

**(1) Customer original requirement**
> All assets must be licensed or self-produced; outputs involving real people, traditional crafts, or historical content must include content review and authenticity labeling steps.

**(2) Our implementation path**
Authorization fields are validated at ingestion (see C-2); outputs pass a review stage (`safety_words.json` plus a human review trail); labeling is embedded in the final product (opening/closing card AI label + `provenance_note=true`); no real-person footage is used, and characters are original designs.

**(3) Re-runnable command**
```bash
python scripts/compliance_samples.py --emit    # Expected: authenticity labeling 4/4, review audit 13
python scripts/verify_episode_sample.py        # Expected: 10/10 PASS (includes S-08 labeling check)
```

**(4) Evidence file location**
`verification/compliance_samples.txt`, `verification/episode_sample.txt`, `output/episode_demo/review_log.json`, `module_c/data/safety_words.json`

---

### D-5 · No real factory equipment lists or customer data; interfaces defined against real field schemas

**(1) Customer original requirement**
> No real factory equipment lists or customer data: use synthetic/anonymized samples for demos, with interfaces defined against real field schemas.

**(2) Our implementation path**
All demo data is synthetic: `equipment_capabilities.json` holds synthetic capability values, the one-enterprise-one-profile sample is a synthetic but fully populated document (43,339 B, structurally complete), and CRM leads are synthetic; interfaces and data schemas retain real business fields (process, material, size thresholds, authorization source, usage scope, lead time, revenue split ratios, etc.), so after award only the data is swapped, not the code.

**(3) Re-runnable command**
```bash
python scripts/compliance_samples.py --emit   # Expected: PII suspected hits 0, 22/22 compliance labels
python scripts/init_check.py                  # Expected: 40 py files, 0 third-party, 0 network imports
```

**(4) Evidence file location**
`module_a/data/equipment_capabilities.json`, `module_b/data/enterprise_profile_sample.json`, `verification/compliance_samples.txt`, `verification/init_check.txt`

---

## 3. Platform's 6 Scoring Points → Mapping to Sections Above (Appendix)

The platform's 6 instant-assessment items are **semantic dimensions**, not customer clauses, so they are mapped to the sections above instead of being expanded separately:

| Scoring point | Platform guidance (original) | Corresponding item |
|---|---|---|
| relevance | Explain how the proposed work addresses the customer's specific objective. | C-0, C-1, C-3, C-5, C-7 (each item's customer original + implementation landing point is the objective alignment) |
| substance | Replace generic promises with concrete steps and deliverables. | Part (2) of every item names concrete modules, functions and data files; D-1 gives deliverable counts |
| feasibility | Specify dependencies, access requirements and a feasible implementation path. | C-1 (0 dependencies / 0 network / 0 GPU / no admin rights), 0.3 one-click re-run, D-3 dual-platform records |
| acceptance | Address every customer acceptance criterion, including constraints and edge cases. | Section 1 C-0 to C-10 + Section 2 D-1 to D-5, each with boundaries and counter-examples |
| evidence | Provide reproducible verification steps and the evidence required by the task. | Parts (3) and (4) of every item: command + record file; D-3 identical dual-round digests |
| scope | Clarify priced scope, delivery time, exclusions, and revision boundaries. | C-0 delivery form + "Scope and Boundaries" below |

**Scope and boundaries (responding to scope)**

| Dimension | Content |
|---|---|
| Total price and split | 5,000 USD; by module A 2,000 / B 1,400 / C 1,100 / D 500; by milestone M1 900 / M2 1,600 / M3 1,400 / M4 1,100; payment 20% / 35% / 25% / 20% |
| Delivery time | 14 days after award, with runnable artifacts and verification records left at each stage |
| Cost basis | Models and compute are borne by us; the zero-dependency edition has zero third-party dependencies, zero build and zero containers, adding no operational cost to the customer |
| Explicitly excluded | Policy application materials, fiscal funding calculations, real medical diagnostic functionality, offline space construction, and licensed activities requiring a locally licensed entity; real factory equipment lists and real customer data (replaced by anonymized material provided by the customer) |
| Revision boundary | 3 rounds of defect fixes (bug fixes, excluding new requirements) within 30 days of delivery; adjustments coverable by configuration are not charged extra |

---

## 4. Evidence Index (Command → Record File)

| Command | Criterion | Record file |
|---|---|---|
| `python start.py` | `all_green: true` | `verification/start_all_green.txt` |
| `python tests.py` | 125 OK | `verification/unitest_zerodep.txt` |
| `python verify.py` | `VERIFY PASS` | `verification/verify_all_green.txt` |
| `python demo.py` | exit=0, full chain | `verification/demo_run.txt` |
| `python scripts/init_check.py` | 40 py / 0 third-party / 0 network | `verification/init_check.txt` |
| `python scripts/module_verify.py --emit` | A/B/C/D all PASS | `verification/module_A.txt`, `module_B.txt`, `module_C.txt`, `module_D.txt` |
| `python scripts/milestone_verify.py --emit` | M1-M4 PASS | `verification/milestones.txt` |
| `python scripts/positive_negative.py --emit` | 22/22 PASS | `verification/positive_negative_cases.txt` |
| `python scripts/docs_vs_impl.py --emit` | 73/73 PASS | `verification/docs_vs_impl.txt` |
| `python scripts/check_proposal_cmds.py --file README.md --emit` | 56/56 PASS | `verification/docs_readme_check.txt` |
| `python scripts/check_proposal_cmds.py --file proposal_Task1724_zerodep.md --emit` | 39/39 PASS | `verification/proposal_cmds.txt` |
| `python scripts/compliance_samples.py --emit` | 22/22, PII 0, labeling 4/4, audit 13 | `verification/compliance_samples.txt` |
| `python scripts/compliance_check.py` | 6/6 PASS | `verification/compliance_coverage.txt` |
| `python scripts/cleanroom_verify.py --fresh` | ALL PASS | `verification/cleanroom.txt` |
| `python scripts/verify_episode_sample.py` | 10/10 PASS | `verification/episode_sample.txt` |

---

## 5. Boundary Statements (no over-promising)

1. Every conclusion in this document is re-runnable and self-verifiable on the spot; we claim no third-party or platform approval, and no internal review metadata is disclosed here.
2. The zero-dependency edition **does not call external generative models** (no GPU, no network); text-to-image and voice are produced through deterministic recipes plus render logs for acceptance and intranet demos. Connecting real generative models is post-award evolution.
3. **All data is synthetic/anonymized**, with no real factory equipment lists and no real customer or patient data; after award it is replaced with the client's anonymized material, changing JSON only.
4. **S-10 media parameters** fall back to the render log on hosts without ffprobe; that path is counted in the PASS criteria, but we do not claim ffprobe-level verification was performed.
5. Explicitly not delivered: policy application materials, fiscal funding calculations, real medical diagnostic functionality, offline space construction, and licensed activities requiring a locally licensed entity.
6. Revision boundary: 3 rounds of defect fixes within 30 days of delivery, excluding new requirements.

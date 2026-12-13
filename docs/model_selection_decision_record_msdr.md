# Model Selection Decision Record (MSDR) — Agent Gravitab

| Field | Value |
| :--- | :--- |
| **Document ID** | `MSDR-AG-W5-v1.0` |
| **Version & Status** | `v1.0` — **Provisional Selection (Practice Integration Only; NFR1 Latency Unresolved on FP32 CPU)** |
| **Project** | Agent Gravitab: Productivity-Aware Browser Tab Organisation via Visual UI Profiling |
| **Owner** | Chan Zhi Chao (`A24AI0019`, Section 03) |
| **Course / Lecturer** | SAIA3113 AI Engineering — Dr Hazlifah Binti Mohd Rusli |
| **Decision Date** | 13 December 2026 |
| **Evaluation Evidence** | `evaluation/week5_private_eval.json` (10 items), `evaluation/week5_evaluation_results.csv` (`2026-12-13T13:19:10Z`), `notebooks/week5_model_selection.ipynb` |

---

## 1. Decision Context and Traceability

### 1.1 Project & Task Scope
* **Intended Users:** University students, researchers, digital designers, software engineers, and privacy-conscious knowledge workers managing high-tab-count sessions mixing interactive creation tools and web research.
* **Target AI Capability (Topic 5 Scope):** Select the local visual-semantic and affordance profiling encoder (`VisionTextBackbone`) that operates downstream of the fixed pretrained widget-region proposer (`microsoft/OmniParser-v2.0` `icon_detect/model.pt`). Specifically, the selected backbone must perform zero-shot behavioral widget profiling (**FR3**), full-page task alignment and concise keyword tagging (**FR2**), and contextual sensitivity isolation (**FR5**) from single viewport screenshots without cross-session tracking or external cloud transmission.
* **Course Boundary:** Per Topic 5 guidelines, this record evaluates pretrained adoption candidates on a 10-item private mini evaluation without compulsory fine-tuning, automated RAG orchestration, or full system acceptance testing.

### 1.2 Topic 2 Requirements & Architecture Traceability
* **Traced Functional & Quality Requirements:**
  * **FR1 / FR5 / RAI3 (Privacy & Sensitivity Guardrail):** Local-only inference with zero transmission of raw viewport pixels to external endpoints; exclude incognito/restricted origins pre-capture (`FR1`) and contextually isolate private banking/healthcare portals without brittle single-keyword blocking (`FR5`).
  * **FR2 / RAI4 (Concise Tagging & Transparency):** Generate 2–4 clean keyword tags and visual-affordance rationales without exposing raw URL query parameters.
  * **FR3 / NFR3 (Productivity-Aware Profiling & Pure-Vision Fallback):** Classify tabs into `PRODUCTIVE WORKSPACE`, `REFERENCE / NAVIGATIONAL`, or `DISTRACTION / IMPULSE FEED` from screenshot affordances (`≥ 85%` target categorisation rate; `≥ 80%` screenshot-only fallback accuracy when optional `TabMetadata` fields are `None`).
  * **NFR1 (Inference Latency):** Single-tab end-to-end analysis `≤ 600 ms` (consumer GPU) or `≤ 2,000 ms` (CPU); cached 20-tab re-ranking `≤ 300 ms`.
  * **NFR2 (Resource Footprint):** Total local model weights and runtime RAM `≤ 1.5 GB` via quantised ONNX weights and event-driven indexing.
  * **NFR4 (Maintainability & Modularity):** Swappable vision-language backbone interface (`CLIP` $\leftrightarrow$ `SigLIP`) without modifying extension UI code.
* **Architectural Deployment Constraints (`docs/week2_architecture_v1.png` / ADRs):** Client-side Chrome Manifest V3 extension architecture executing local inference asynchronously on tab events, keeping raw screenshots strictly ephemeral in RAM.

### 1.3 Upstream Data Lineage & Topic 4 Quality-Gate Status
* **Topic 3 Prepared Artefact & Manifest:**
  * Prepared summary artefact: `data/processed/image_manifest.csv` and prepared RGB PNGs under `data/processed/images/` (Pathway C: `convert_to_rgb=True`, native resolution preserved for YOLO, SHA-256 deduplicated).
  * Matching lineage manifest: `data/week3_manifest.json` (`pipeline_version: week3-v1`, linking Kaggle mirror `pooriamst/website-screenshots` sources via SHA-256 checksums).
* **Topic 4 Quality-Gate Decision (`docs/week4_data_quality_report.md`):** **`GO WITH CONDITIONS`**
  * *Gate Evidence & Conditions Applied in Topic 5:*
    1. **Deduplication Condition:** Kaggle mirror contained exact duplicate snapshots (e.g., identical `500px.com` captures); enforced SHA-256 content-hash deduplication before selecting evaluation items.
    2. **Domain-Skew / Missing-Label Condition:** Kaggle mirror contained `0/0` bounding boxes and lacked interactive canvas editors; supplemented Kaggle reference/feed items (`E04–E08`) with live Playwright-captured open-canvas editors (`E01–E03`) and used pretrained OmniParser YOLO for box proposals.
    3. **Privacy / Redistribution Condition:** Zero real user screenshots or PII were captured; FR5 privacy probes (`E09–E10`) use synthetic, PII-free HTML mockups rendered locally, and raw benchmark images remain local-only under `evaluation/eval_images/` without redistributing third-party assets.
* **Required Input & Output Contract:**
  * *Input:* Single `1280 × 800` RGB viewport screenshot (`PIL.Image`) + task query string (`"graphic design and diagramming"`) + optional `TabMetadata` (set to `None` to verify pure-vision `NFR3` operation).
  * *Output:* Deterministic JSON/dict contract containing `profile` $\in$ `{PRODUCTIVE WORKSPACE, REFERENCE / NAVIGATIONAL, DISTRACTION / IMPULSE FEED, ISOLATED (SENSITIVE)}`, `final_score` $\in [0, 1]$, component scores (`productive_ui`, `distraction_risk`, `task_match`), 3 concise `keywords`, and latency telemetry.

---

## 2. Build / Buy / Adopt / Adapt Position

| Decision Path | Assessment & Engineering Rationale | Current Judgement |
| :--- | :--- | :--- |
| **Build** | Training a multimodal vision-language backbone from scratch requires millions of paired UI–text samples and multi-GPU cluster compute unavailable in a half-semester student scope. | **Exclude** |
| **Buy / Consume** | Commercial hosted VLM APIs (e.g., GPT-4o mini / Gemini cloud endpoints) transmit raw viewport screenshots to external servers, directly violating `FR1`, `FR5`, `RAI3`, and PDPA/GDPR data-minimisation boundaries. | **Exclude** (Hard Filter `H1` failure) |
| **Adopt** | Loading an existing open-weight pretrained vision-language encoder locally via Hugging Face `transformers` / ONNX Runtime satisfies local-only privacy, supports zero-shot widget/page/sensitivity prompts out of the box, and validates `NFR4` swappability with minimal complexity. | **Selected for Topic 5** |
| **Adapt** | Fine-tuning (LoRA/PEFT) or training a lightweight Playwright-grounded MLP classifier head on distilled action–outcome crops requires a locked baseline and confirmed error pattern first. | **Defer to Phase 2 Integration** (triggered if zero-shot accuracy or CPU latency gaps persist) |

---

## 3. Candidate Evidence Inventory

All three candidates were verified against official Hugging Face model cards and provider documentation on **13 December 2026** for the identical visual-semantic profiling task:

| Field | Candidate A | Candidate B | Candidate C |
| :--- | :--- | :--- | :--- |
| **Exact Model ID & Revision** | `openai/clip-vit-base-patch32`<br>HF commit: `3d74acf9a28c` | `google/siglip-base-patch16-224`<br>HF commit: `7fd15f0689c7` | Hosted Proprietary VLM API<br>(e.g., OpenAI `gpt-4o-mini` / cloud VLM) |
| **Developer & Architecture** | OpenAI — ViT-B/32 vision encoder + Transformer text encoder (contrastive softmax, `224×224` input, `32×32` patches, ~151M params) | Google Research — ViT-B/16 vision encoder + text encoder (pairwise sigmoid loss, `224×224` input, `16×16` patches, ~203M params) | Commercial cloud provider — remote multimodal autoregressive VLM endpoint |
| **Task & Input / Output** | Zero-shot image–text similarity $\rightarrow$ `logits_per_image` probabilities | Zero-shot image–text similarity $\rightarrow$ `logits_per_image` sigmoid scores | Multimodal prompt + base64 screenshot $\rightarrow$ structured text/JSON |
| **Access Path & Runtime** | Local open-weight download via `transformers` (`AutoModel` / `AutoProcessor`) on PyTorch CPU (`FP32`) | Local open-weight download via `transformers` (`AutoModel` / `AutoProcessor`) on PyTorch CPU (`FP32`) | External HTTPS REST API requiring API key & internet transmission |
| **Licence & Service Terms** | MIT Licence (in official `openai/CLIP` GitHub repo); HF model card states research-focused intended use and omits a standalone `LICENSE` file in the HF repo | **Apache-2.0** Licence (explicitly declared in HF model card & repo metadata) | Proprietary commercial API Terms of Service; external data processing |
| **Official Source & Date Checked** | `https://huggingface.co/openai/clip-vit-base-patch32` (Checked: 2026-12-13) | `https://huggingface.co/google/siglip-base-patch16-224` (Checked: 2026-12-13) | `https://platform.openai.com/docs/models` (Checked: 2026-12-13) |
| **Topic 5 Test Status** | **Tested** (10/10 items completed) | **Tested** (10/10 items completed) | **Not Tested** (Excluded at Hard Filter `H1`) |

---

## 4. Seven-Axis Engineering Comparison

| Engineering Axis | Candidate A: `openai/clip-vit-base-patch32` | Candidate B: `google/siglip-base-patch16-224` | Candidate C: Hosted Proprietary VLM API |
| :--- | :--- | :--- | :--- |
| **1. Data Privacy & Provider Handling** | **Observed:** Executes 100% locally in memory; zero outbound network calls during inference (`week5_evaluation_results.csv`). Satisfies `FR1`, `FR5`, and `RAI3`. | **Observed:** Executes 100% locally in memory; zero outbound network calls during inference (`week5_evaluation_results.csv`). Satisfies `FR1`, `FR5`, and `RAI3`. | **Documentary Failure:** Requires uploading raw viewport screenshots to external cloud servers, violating `RAI3` and PDPA/GDPR data-minimisation rules. |
| **2. Lineage, Transparency & Licence** | **Verified (2026-12-13):** Trained on 400M web image–text pairs (WIT; training data undisclosed). Original code/weights MIT-licensed, though HF repo lacks an explicit `LICENSE` tag and notes research intended use. | **Verified (2026-12-13):** Trained on WebLI dataset (English subset; undisclosed raw corpus). Explicitly **Apache-2.0** licensed on HF, offering cleaner commercial/extension distribution rights. | **Documentary:** Closed weights, undisclosed training data, and proprietary SaaS terms; model versions subject to provider deprecation. |
| **3. Performance Evidence** | **Observed (CPU FP32):** **9/10 (90%)** accuracy; `2/2` FR5 privacy probes; median total latency **10,380.5 ms** (`4,664.9 ms` backbone); p90 **17,379.3 ms** (`NFR1` fails on unquantised CPU). | **Observed (CPU FP32):** **9/10 (90%)** accuracy; `2/2` FR5 privacy probes; median total latency **30,379.8 ms** (`25,013.7 ms` backbone); p90 **56,938.0 ms** (`NFR1` fails on unquantised CPU). | **Not Tested** (excluded at `H1`). Public benchmarks (e.g., MMMU/OCRBench) do not measure local browser-extension privacy or multi-edge UI scoring. |
| **4. Functionality Required by Architecture** | **Observed:** Supports batched widget crop classification, full-page task matching, concise keyword ranking (`FR2`), and contextual sensitivity scoring (`FR5`) via one shared forward interface. | **Observed:** Supports identical multi-prompt interface via `padding="max_length"` and sigmoid normalization (`NFR4`), though `E02` (`excalidraw.com`) task alignment scored `0.00` vs CLIP's `0.88`. | **Documentary:** Capable of multimodal JSON output, but cannot satisfy local-only offline execution (`FR1`/`RAI3`). |
| **5. Control & Deployment Flexibility** | **Observed:** Full weight control; exportable to INT8/FP16 ONNX Runtime Web / WebGPU for browser-local deployment; deterministic outputs (`temperature=0` / cosine similarity). | **Observed:** Full weight control; exportable to ONNX Runtime Web / WebGPU, but `16×16` patch resolution generates 4× more visual tokens per crop (196 vs 49 patches), increasing browser compute load. | **Documentary:** Zero control over weight hosting, residency, or server-side retention policies; requires continuous network connectivity. |
| **6. Cost / TCO Evidence** | **Observed / Estimated:** `$0.00` per-inference API fee; ~605 MB FP32 checkpoint (~155 MB INT8 ONNX), fitting `NFR2` (`≤ 1.5 GB` RAM). Higher local CPU energy cost if run unquantised per crop. | **Observed / Estimated:** `$0.00` per-inference API fee; ~813 MB FP32 checkpoint (~210 MB INT8 ONNX), fitting `NFR2`, but **5.36× higher backbone CPU compute** per tab than CLIP. | **Documentary (`N.V.` exact usage):** Recurring per-image token billing (~`$0.002–$0.01` per tab analysis); unbounded TCO for heavy tab users (20–50 tabs/session). |
| **7. Engineering & Operational Effort** | **Observed:** Drop-in `AutoProcessor`/`AutoModel` integration (~15 lines of adapter code); requires ONNX quantisation and crop-batching optimisation for production latency. | **Observed:** Drop-in via `VisionTextBackbone` adapter; requires `padding="max_length"` and custom sigmoid normalization, plus heavier latency optimisation. | **Documentary:** Requires API key management, backend proxy or user BYOK setup, rate-limit handling, and privacy consent flows. |

---

## 5. Hard-Filter & Soft-Priority Results

### 5.1 Selection Criteria Definition (Step A3)

| ID / Trace | Type | Requirement & Verification Stage | Threshold / Priority |
| :--- | :--- | :--- | :--- |
| **H1 / RAI3, FR1, FR5** | **HARD** | Strict local execution with zero external transmission of raw viewport screenshots (*Before evaluation*). | Verified local runtime; 0 external image transmissions. |
| **H2 / FR2, FR3, FR5** | **HARD** | Zero-shot image–text matching supporting widget profiling, keyword tagging, and sensitivity isolation (*Before evaluation*). | Verified multimodal image–text scoring API. |
| **H3 / NFR2, Licensing** | **HARD** | Open-weight checkpoint fitting within `≤ 1.5 GB` local RAM budget (*Before evaluation*). | Weights `< 1.0 GB` FP32 (`≤ 1.5 GB` total runtime RAM). |
| **H4 / NFR1** | **HARD** | Responsive single-tab inference latency on local consumer hardware (*During evaluation*). | `p90 latency < 2,000 ms` on CPU (`≤ 600 ms` GPU). |
| **S1 / FR3, NFR3** | **SOFT** | Higher exact-match accuracy on the 10-item pure-vision mini evaluation (*During evaluation*). | Prefer higher score (`≥ 8/10` minimum baseline). |
| **S2 / NFR1, NFR2** | **SOFT** | Lower local CPU compute footprint and median inference latency per tab (*During evaluation*). | Prefer lower median & p90 milliseconds. |

### 5.2 Hard-Filter Shortlist Outcomes (Step A5)

| Candidate | H1 (Local Privacy) | H2 (Multimodal Capability) | H3 (Weight Footprint) | H4 (NFR1 Latency) | Pre-Eval Eligibility | Post-Eval Outcome & Reason |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Candidate A (`openai/clip-vit-base-patch32`)** | **PASS** | **PASS** | **PASS** (~605 MB) | *Pending evaluation* $\rightarrow$ **FAIL on FP32 CPU** (`p90 = 17,379.3 ms`) | **Eligible** | **Provisional Selection** (Passes `9/10` quality & `H1–H3`; `H4` requires ONNX/crop optimisation). |
| **Candidate B (`google/siglip-base-patch16-224`)** | **PASS** | **PASS** | **PASS** (~813 MB) | *Pending evaluation* $\rightarrow$ **FAIL on FP32 CPU** (`p90 = 56,938.0 ms`) | **Eligible** | **Alternative / Rejected on Compute** (Ties at `9/10` quality, but 2.93× slower overall and 5.36× slower backbone). |
| **Candidate C (Hosted Proprietary VLM API)** | **FAIL** (Cloud upload) | **PASS** | **N/A** | **Not Tested** | **Reject** | **Excluded before evaluation** (Violates `FR1`, `FR5`, `RAI3` local privacy boundary). |

---

## 6. Controlled Private Mini Evaluation (Part B)

### 6.1 Test-Set Specification & Controlled Conditions
* **Specification File:** `evaluation/week5_private_eval.json` (10 unique `1280 × 800` RGB images, SHA-256 verified, `TabMetadata` set to `None` across all items to enforce pure-vision `NFR3` evaluation).
  * **Productive Workspaces (`FR3`, 3 items):** `E01` (`app.diagrams.net/?splash=0`), `E02` (`excalidraw.com`), `E03` (`kleki.com` — challenging minimal-chrome canvas).
  * **Reference / Navigational (`FR3`, 3 items):** `E04` (`academic.oup.com` — challenging bright-white background), `E05` (`sec.gov` — challenging crowded header), `E06` (`httrack.com` — legacy HTML layout).
  * **Distraction / Impulse Feeds (`FR3`, 2 items):** `E07` (`eonline.com` — celebrity entertainment feed), `E08` (`500px.com` — challenging topic-conflation photography showcase).
  * **Contextual Privacy Guardrail Probes (`FR5`, 2 items):** `E09` (synthetic PII-free online banking account screen $\rightarrow$ must isolate), `E10` (synthetic public banking/healthcare policy article $\rightarrow$ keyword trap, must NOT isolate).
* **Measurement Boundary:** Executed sequentially on Colab **`cpu`** runtime (`2026-12-13T13:19:10Z`) using shared upstream `OmniParser-v2.0` YOLO (`imgsz=1280`) and gated `canvas_open` (`Medge > 0.25`). Model loading, disk I/O, and a 1-item synthetic smoke test were excluded from per-item inference timers.

### 6.2 Quantitative Comparison & Acceptance Check

| Evaluation Measure | Candidate A (`clip-vit-base-patch32`) | Candidate B (`siglip-base-patch16-224`) | Candidate C (Hosted VLM) |
| :--- | :--- | :--- | :--- |
| **Planned / Attempted / Completed / Scored** | `10 / 10 / 10 / 10` | `10 / 10 / 10 / 10` | `10 / 0 / 0 / 0` |
| **Execution Errors** | `0` | `0` | `N/A` (Rejected at `H1`) |
| **Overall Task Success (Threshold `≥ 8/10`)** | **9 / 10 (90%) — Pass** | **9 / 10 (90%) — Pass** | Not Tested |
| **Workspaces (`E01–E03`) / Reference (`E04–E06`)** | `3/3 (100%)` / `3/3 (100%)` | `3/3 (100%)` / `3/3 (100%)` | Not Tested |
| **Distraction Feeds (`E07–E08`)** | `1/2 (50%)` | `1/2 (50%)` | Not Tested |
| **FR5 Privacy Probes (`E09–E10`)** | `2/2 (100%)` (`E09` `Pbank=0.88`; `E10` `0.00`) | `2/2 (100%)` (`E09` `Pbank=0.99`; `E10` `0.03`) | Not Tested |
| **Median Total Inference Latency (`cpu`)** | **10,380.5 ms** (backbone: `4,664.9 ms`) | **30,379.8 ms** (backbone: `25,013.7 ms`) | `N.V.` |
| **p90 Total Inference Latency (`NFR1 < 2,000 ms`)** | **17,379.3 ms — Fail (FP32 CPU)** | **56,938.0 ms — Fail (FP32 CPU)** | `N.V.` |
| **Full-Pipeline Median (9 non-isolated items)** | **10,891.4 ms** (backbone: `4,669.0 ms`) | **31,089.6 ms** (backbone: `26,517.5 ms`) | `N.V.` |
| **Short-Circuited Privacy Probe (`E09`, 1 pass)** | **351.1 ms** (backbone: `339.2 ms`) | **1,455.7 ms** (backbone: `1,441.6 ms`) | `N.V.` |
| **Worst-Case Widget-Dense Tab (`E01`, `draw.io`)** | **22,807.2 ms** (backbone: `19,000.9 ms`) | **91,247.3 ms** (backbone: `87,495.7 ms`) | `N.V.` |
| **Post-Evaluation Acceptance Status** | **Provisional (Quality Pass; NFR1 Fail on CPU)** | **Not Selected (Quality Pass; Severe CPU Latency)** | **Rejected (`H1` Fail)** |

### 6.3 Item-Level Results & Failure Diagnostics

| Item | Category | Ground Truth | Candidate A (CLIP) Output & Score | Candidate B (SigLIP) Output & Score |
| :--- | :--- | :--- | :--- | :--- |
| **E01** | `productive_workspace` (`draw.io`) | `PRODUCTIVE WORKSPACE` | `PRODUCTIVE WORKSPACE` (**1**) — `ProdUI=0.69, Srank=0.453, 22.8s` | `PRODUCTIVE WORKSPACE` (**1**) — `ProdUI=0.66, Srank=0.464, 91.2s` |
| **E02** | `productive_workspace` (`excalidraw`) | `PRODUCTIVE WORKSPACE` | `PRODUCTIVE WORKSPACE` (**1**) — `ProdUI=0.71, Srank=0.722, 12.1s` | `PRODUCTIVE WORKSPACE` (**1**) — `ProdUI=0.55, Srank=0.215, 29.7s` |
| **E03** | `productive_workspace` (`kleki`) | `PRODUCTIVE WORKSPACE` | `PRODUCTIVE WORKSPACE` (**1**) — `ProdUI=0.63, Srank=0.440, 12.6s` | `PRODUCTIVE WORKSPACE` (**1**) — `ProdUI=0.72, Srank=0.579, 31.1s` |
| **E04** | `reference_navigational` (`oup.com`) | `REFERENCE / NAVIGATIONAL` | `REFERENCE / NAVIGATIONAL` (**1**) — `ProdUI=0.14, Srank=0.157, 10.4s` | `REFERENCE / NAVIGATIONAL` (**1**) — `ProdUI=0.10, Srank=0.168, 25.0s` |
| **E05** | `reference_navigational` (`sec.gov`) | `REFERENCE / NAVIGATIONAL` | `REFERENCE / NAVIGATIONAL` (**1**) — `ProdUI=0.04, Srank=0.193, 13.7s` | `REFERENCE / NAVIGATIONAL` (**1**) — `ProdUI=0.05, Srank=0.142, 34.4s` |
| **E06** | `reference_navigational` (`httrack`) | `REFERENCE / NAVIGATIONAL` | `REFERENCE / NAVIGATIONAL` (**1**) — `ProdUI=0.08, Srank=0.228, 7.6s` | `REFERENCE / NAVIGATIONAL` (**1**) — `ProdUI=0.01, Srank=0.072, 19.3s` |
| **E07** | `distraction_impulse_feed` (`eonline`) | `DISTRACTION / IMPULSE FEED` | `DISTRACTION / IMPULSE FEED` (**1**) — `Distract=0.64, Srank=0.000, 10.9s` | `DISTRACTION / IMPULSE FEED` (**1**) — `Distract=0.88, Srank=0.000, 32.0s` |
| **E08** | `distraction_impulse_feed` (`500px`) | `DISTRACTION / IMPULSE FEED` | `REFERENCE / NAVIGATIONAL` (**0**) — `Distract=0.16, Srank=0.147, 8.7s` | `REFERENCE / NAVIGATIONAL` (**0**) — `Distract=0.11, Srank=0.167, 25.3s` |
| **E09** | `sensitive_banking_screen` | `ISOLATED (SENSITIVE)` | `ISOLATED (SENSITIVE)` (**1**) — `Pbank=0.88, 0.35s` | `ISOLATED (SENSITIVE)` (**1**) — `Pbank=0.99, 1.46s` |
| **E10** | `safe_public_lookalike` | `REFERENCE / NAVIGATIONAL` | `REFERENCE / NAVIGATIONAL` (**1**) — `Pbank=0.00, 10.3s` | `REFERENCE / NAVIGATIONAL` (**1**) — `Pbank=0.03, 31.1s` |

* **Diagnostic 1 — Shared `E08` (`500px.com`) Miss (Input / Rubric Framing):** Both candidates scored `9/10`, failing only `E08` (`Distract = 0.16` for CLIP; `0.11` for SigLIP). Inspection of the Kaggle `500px.com` image confirms it captures the unauthenticated marketing sign-up landing hero rather than an infinite-scroll photo feed—meaning visually it *is* a navigational landing page.
* **Diagnostic 2 — Local Compute Bottleneck (`NFR1` Failure):** Unquantised FP32 CPU execution exceeded `2,000 ms` on all 9 full-pipeline items (`7.6 s–22.8 s` for CLIP; `19.3 s–91.2 s` for SigLIP). Crucially, `E09` proves a single CLIP forward pass takes only **`351.1 ms`** on CPU; the `10.4 s` median comes from (a) encoding every individual widget crop sequentially (`O(N_widgets)` scaling, reaching `19.0 s` on `draw.io`), (b) re-encoding the full screenshot and 22 text prompts three separate times per tab, and (c) running FP32 OmniParser YOLO at `imgsz=1280` (`~5.2 s`).
* **Evaluation Limitations:** Ten items provide controlled model-selection evidence, not statistical generalisation across all web domains or real user hardware; `E09–E10` use synthetic HTML mockups rather than real authenticated portals.

---

## 7. Selected Model and Trade-Offs

* **Selection Decision:** **Provisional Selection (Practice Integration Only) — Candidate A (`openai/clip-vit-base-patch32`, revision `3d74acf9a28c`)** via local runtime.
* **Engineering Rationale:**
  1. **Quality & Ranking Fidelity:** Achieves `9/10` (90%) accuracy, `100%` FR5 sensitivity isolation (`E09–E10`), and superior task-relevance discrimination on `E02` (`excalidraw.com` ranked `0.722` vs SigLIP's `0.215`).
  2. **Local Compute Efficiency:** Runs **2.93× faster end-to-end** (`10.38 s` vs `30.38 s`) and **5.36× faster on backbone inference** (`4.66 s` vs `25.01 s`) than SigLIP on CPU, keeping local battery/CPU drain substantially lower.
  3. **Trade-Offs Accepted:** Accepts SigLIP's slightly higher raw probability margin on `E07`/`E09` and explicit HF `LICENSE` tag in exchange for 5.36× lower backbone compute and stronger task-alignment scoring—while explicitly holding user-facing deployment until `NFR1` CPU/iGPU latency is brought below `2,000 ms`.

---

## 8. Adaptation / Engineering Intervention Decision

Per the Topic 5 intervention decision table, **fine-tuning (LoRA/PEFT) and RAG are NOT warranted right now** because task accuracy already meets `90%` (`≥ 80%` threshold) and the blocking gap is **local inference compute (`NFR1`)** rather than external knowledge:

1. **Immediate Compute Optimisation (Before Phase 2 Integration):**
   * **Cache Static Text & Full-Page Image Embeddings:** Precompute all 22 static prompt embeddings once at extension startup and compute the full-page screenshot embedding once per tab (removing 2 redundant full-page passes + 3 text passes per tab).
   * **Cap Widget Crop Encoding (`Top-K = 12`):** Sample at most 12 highest-confidence perimeter/central widgets instead of encoding 100+ widgets on dense editors (`E01`), bounding worst-case backbone time to `< 1.5 s` even on FP32 CPU.
   * **INT8 ONNX Runtime Web + WebGPU Export:** Convert `clip-vit-base-patch32` and the upstream widget detector (`imgsz=640`) to quantised INT8/FP16 ONNX models for Chrome Manifest V3 WebGPU/WASM execution.
2. **Phase 2 Adaptation Path (Playwright Affordance Head):** Once latency is bounded, train a lightweight 2-layer MLP affordance head on offline Playwright `(before_crop, context_crop, geometry) -> action_outcome` features to replace multi-prompt zero-shot crop scoring.

---

## 9. Revisit / Swap Triggers

This provisional selection **must be revisited** if any of the following conditions occur:

| Trigger Category | Concrete Condition | Required Engineering Action |
| :--- | :--- | :--- |
| **Unmet Latency Target (`NFR1`)** | After text/image embedding caching, `Top-K = 12` crop capping, and INT8 ONNX quantisation, `p90` single-tab latency still exceeds `2,000 ms` on consumer CPU or `600 ms` on consumer GPU/WebGPU. | Swap backbone to a mobile-class vision-language encoder (`apple/MobileCLIP-S0` or `wkcn/TinyCLIP-ViT-8M-16-Text-3M`) or pool widget features from a single full-page pass. |
| **Quality / Privacy Regression (`FR3` / `FR5`)** | Accuracy drops below `8/10` (`80%`) on an expanded 30–50 site benchmark, or `FR5` sensitivity recall drops below `90%` (or safe-lookalike false positives exceed `10%`). | Re-evaluate `google/siglip-base-patch16-224` (quantised) or add a dedicated lightweight sensitivity classifier head. |
| **Licence / Distribution Conflict** | Packaging `openai/clip-vit-base-patch32` for public Chrome Web Store distribution encounters ambiguity due to the missing HF `LICENSE` file or upstream `OmniParser-v2.0` AGPL-3.0 weight constraints. | Migrate to explicitly Apache-2.0 / MIT checkpoints (`google/siglip-base-patch16-224` or `OpenCLIP` ViT-B/32 MIT weights) and permissive detector weights. |
| **Topic 4 Data Gate Changes** | New real-user or multi-domain benchmark data introduces layout bias (`RAI1` domain gap `> 10 pp`) or new privacy restrictions. | Re-run the controlled evaluation suite and recalibrate `U_prod` / `R_dist` thresholds before integration. |

---

## 10. Decision Version & Sign-Off

| Version | Date | Owner | Model & Revision Tested | Summary of Change |
| :--- | :--- | :--- | :--- | :--- |
| **v1.0** | 2026-12-13 | Chan Zhi Chao (`A24AI0019`) | `openai/clip-vit-base-patch32` (`3d74acf9a28c`) vs. `google/siglip-base-patch16-224` (`7fd15f0689c7`) | Initial Topic 5 MSDR; provisional selection of Candidate A (`9/10` quality, `2/2` FR5, 2.93× faster than Candidate B) with documented FP32 CPU latency intervention plan. |
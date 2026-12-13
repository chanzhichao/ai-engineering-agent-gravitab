# Agent Gravitab - Browser Tab Sorter by Understanding Impulsive Tendencies from Website Screenshots

Agent Gravitab is an AI-powered browser tab finder and workspace sorter that helps knowledge workers, researchers, and students autonomously organize, categorize, and manage overwhelming browser tab clutter. It sorts tabs by giving scores on whether the website is interactive, or easily distracts users, ideally based on screenshots alone.

## Problem Statement

Knowledge workers, researchers, and students frequently suffer from "tab overload," accumulating dozens or hundreds of open browser tabs that lead to severe cognitive overhead, fragmented attention, and lost productivity. AI engineering makes it possible to build a multi-dimensional system that analyzes page semantics, urgency, and project context to autonomously structure digital workspaces under strict user preferences.

## Evidence of the Problem

1.	“Knowledge workers experience frequent fragmentation of attention and severe cognitive overhead due to digital clutter and unmanaged information streams, leading to measurable losses in task efficiency and focus.”

  *Citation*: Mark, G., Gudith, D., & Klocke, U. (2008). The Cost of Interrupted Work: More Speed and Stress. Proceedings of the SIGCHI Conference on Human Factors in Computing Systems, 107–110.

  *URL*: https://doi.org/10.1145/1357054.1357072

2.	Led by researchers at CMU’s Human-Computer Interaction Institute, it discovered that 25% of users experienced a complete system crash due to hoarding tabs. The authors detailed the "blackhole effect"—the intense psychological fear that as soon as a tab goes out of sight, the thought or task is lost forever.

  *Citation*: Aupperlee, A. (2021, May 10). Overcoming tab overload. Carnegie Mellon University.

  *URL*: https://www.cmu.edu/news/stories/archives/2021/may/overcoming-tab-overload.html



## Initial Related Work / Existing Approaches

* **Traditional Manual Folder Hierarchies:** Relies on manual user sorting and static bookmarks
>  *Limitation:* Fails to adapt to dynamic, fast-paced workflows and leads to digital hoarding behaviors where tabs are left open indefinitely out of fear of losing them.
* **Basic Session Managers:** Saves raw lists of URLs into grouped lists
>  *Limitation:* Lacks semantic intelligence, multi-dimensional ranking, or automated context awareness to help users make sense of their information streams.
* **Skeema (CMU Research Extension):** A browser extension utilizing machine learning to help users group open tabs into tasks
>  *Limitation:* Focused primarily on task-centric groupings without a multi-agent negotiation framework or customizable agentic utility weighting across privacy, urgency, and semantic clusters.

## Engineering Gap / Limitation

Existing browser organization tools either rely on rigid, manual folder hierarchies that fail to adapt to dynamic workflows, or unconstrained LLMs that lack structured multi-dimensional classification (balancing project context, semantic similarity, recency, and active priority concurrently) and fail to respect local data privacy boundaries.

## Initial Project Objectives

* O1: To design a multi-agent tab organization architecture featuring specialized domain agents (Semantic Topic, Urgency/Recency, Project Context, and Privacy) and a central Aggregator/Planner.
* O2: To develop the system using local vector embeddings and ranking algorithms combined with agentic workflows to generate clean, categorized workspace sessions and automated tab management actions.
* O3: To evaluate the solution in terms of categorization accuracy, retrieval precision for natural language queries, system latency, and reduction in user context-switching overhead.

## Target Users

Students, software engineers, researchers, and heavy web users who juggle multiple projects simultaneously and suffer from productivity loss due to manual tab management.

## Data Sources

* Source 1: Browser Extension Telemetry APIs (`chrome.tabs`, `chrome.history`, `chrome.bookmarks`) — URL: [https://developer.chrome.com/docs/extensions/reference/api/tabs](https://developer.chrome.com/docs/extensions/reference/api/tabs)
* Source 2: Local Vector Embeddings / Semantic Knowledge Base (Generated locally via lightweight embedding models) — URL: [https://huggingface.co/docs/transformers.js/index](https://huggingface.co/docs/transformers.js/index)

## Topic 5 Model Selection Status

* **Decision Record:** [`docs/week5_model_selection_decision_record.md`](docs/week5_model_selection_decision_record.md) (`MSDR-AG-W5-v1.0`)
* **Selected Model:** **`openai/clip-vit-base-patch32`** (HF revision `3d74acf9a28c`, local runtime) — **Provisional Selection (Practice Integration Only)**
* **Controlled 10-Item Mini Evaluation (`cpu` FP32 runtime, `2026-12-13T13:19:10Z`):**
  * **Candidate A (`openai/clip-vit-base-patch32`):** **9/10 (90%)** task accuracy (`3/3` workspaces, `3/3` reference, `1/2` distraction feeds, `2/2` FR5 privacy/lookalike probes), `0` execution errors, median latency **`10,380.5 ms`** (`p90 = 17,379.3 ms`; `351.1 ms` on short-circuited `E09` privacy probe).
  * **Candidate B (`google/siglip-base-patch16-224`, rev. `7fd15f0689c7`):** **9/10 (90%)** task accuracy, `0` execution errors, median latency **`30,379.8 ms`** (`p90 = 56,938.0 ms`) — **2.93× slower** overall (`5.36×` slower backbone) than CLIP.
  * **Candidate C (Hosted Proprietary VLM API):** **Rejected at Hard Filter `H1`** (external screenshot upload violates `FR1`, `FR5`, and `RAI3` local-only privacy).
* **Unresolved Action Before Deployment (`NFR1` Latency):** Unquantised FP32 PyTorch CPU execution exceeds the `< 2,000 ms` latency threshold due to $O(N_{\text{widgets}})$ per-crop encoding and redundant prompt passes. Next engineering steps: cache static text/page embeddings, cap crop encoding at `Top-K = 12`, and export quantised INT8 ONNX models for Chrome WebGPU/WASM execution.

---

## Repository Structure & Traceable Artefacts

```text
├── docs/
│   ├── week1_project_scope.md                       # Topic 1: Problem evidence, gaps, O1–O3 & scope
│   ├── week2_requirements.md                        # Topic 2: FR1–FR6, NFR1–NFR4, RAI1–RAI4
│   ├── week2_evaluation_criteria.md                 # Topic 2: Lean 5-row evaluation criteria & thresholds
│   ├── week2_architecture_v1.png                    # Topic 2: Vision-first hybrid architecture diagram
│   ├── week2_architecture_decisions.md              # Topic 2: Architectural Decision Records (ADRs)
│   ├── week3_data_inventory.md                      # Topic 3: Source inventory, rights & inspection evidence
│   ├── week3_pipeline_diagram.png                   # Topic 3: Pathway C CV data pipeline workflow
│   ├── week3_pipeline_decisions.md                  # Topic 3: Stage contracts, ETL & batch/event rationale
│   ├── week4_data_quality_report.md                 # Topic 4: Data quality & bias audit (GO WITH CONDITIONS)
│   └── week5_model_selection_decision_record.md     # Topic 5: Versioned MSDR (v1.0)
├── data/
│   ├── week3_manifest.json                          # Topic 3: SHA-256 source-to-output lineage manifest
│   ├── processed/                                   # Topic 3: RGB-standardised screenshots & image_manifest.csv
│   └── pipeline_v1/images/                          # Topic 3: Repeatable V1 CV pipeline outputs & manifest
├── evaluation/
│   ├── week5_private_eval.json                      # Topic 5: 10-item task-specific mini evaluation spec
│   ├── week5_evaluation_results.csv                 # Topic 5: Controlled run logs, scores & latency telemetry
│   └── week5_summary_tables.md                      # Topic 5: Step B3 comparison & failure diagnostic tables
├── notebooks/
│   ├── week3_pipeline.ipynb                         # Topic 3: Executable Pathway C V1 data pipeline
│   └── week5_model_selection.ipynb                  # Topic 5: Executable model evaluation runner
└── README.md
```

---

## Privacy & Data Governance Notice

* No real user browsing screenshots, personal account data, or API credentials are stored in this repository.
* `FR5` sensitivity probes (`E09–E10`) use synthetic, PII-free HTML mockups rendered locally during evaluation.
## Weekly Progress

| Week | Focus | Deliverable | Status |
| --- | --- | --- | --- |
| W1 | System map + project scope | README + docs | ✅ |

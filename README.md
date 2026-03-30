# LongBench Forgetting-Curve Pipeline

This repository contains a phase-based notebook pipeline for a long-context LLM project built around **LongBench v1/v2**, **Qwen2.5-7B-Instruct**, and a strict, audit-heavy data flow.

The current recommended main path is:

`Phase 0 -> Phase 1 -> Phase 2 (strict main branch) -> Phase 3A -> Phase 4A`

The design goal is simple: keep the data pipeline explicit and auditable first, then freeze model-facing I/O, and only then move into real runtime inference.

## Project Layout

Top-level notebooks:

- `Phase 0 — Raw Ingestion, Version Lock, and First-Stage Audit for LongBench v1/v2.ipynb`
- `Phase 1 — Standardization and Strict Audit for LongBench v1/v2 Internal Schema.ipynb`
- `Phase 2 — Controlled Variants Builder for LongBench v1/v2 Query-Conditioned Records.ipynb`
- `Phase 3 — Model-Facing I/O Validation and Prompt Contract Freeze.ipynb`
- `Phase 3A — Strict-Main-Only Model-Facing I/O Validation and Prompt Contract Freeze.ipynb`
- `Phase 4A — Small-Model Long-Context Baseline Smoke Inference (Colab, Strict-Main).ipynb`

Phase folders:

- `phase0/`
- `phase1/`
- `phase2/`
- `phase3/`
- `phase3a/`
- `phase4a/` is expected after the Colab Phase 4A run

## Phase-by-Phase Overview

### Phase 0 — Raw Ingestion, Version Lock, and First-Stage Audit

**Function**

Phase 0 is the raw-ingestion layer. It loads official LongBench v1 and LongBench v2 data, locks dataset revisions, locks the tokenizer anchor, exports raw JSONL snapshots, and performs a first-stage audit before any standardization happens.

**What it does**

- Loads LongBench v1 and LongBench v2 from fixed revisions
- Exports minimally normalized raw JSONL files
- Preserves original payloads and provenance fields
- Creates a raw manifest
- Runs a first-stage audit over file existence, readback, null/empty fields, duplicate IDs, token-length estimates, and payload-key distributions
- Produces preview files for manual inspection

**What it does not do**

- No schema harmonization beyond minimal raw export support
- No chunking
- No retrieval
- No prompt construction
- No model inference

**Structure**

- `phase0/raw/`: raw exported JSONL snapshots
- `phase0/manifests/`: manifest files
- `phase0/audit/`: first-stage audit summaries
- `phase0/previews/`: human-readable inspection samples
- `phase0/_cache/`: local fallback cache for dataset loading

### Phase 1 — Standardization and Strict Audit

**Function**

Phase 1 converts Phase 0 raw records into a unified internal schema suitable for downstream processing. It is strict by design and never silently drops bad rows.

**What it does**

- Reads Phase 0 via the Phase 0 manifest
- Standardizes LongBench v1 and v2 into one internal schema
- Preserves provenance and Phase 0 fingerprints
- Computes token estimates with the same tokenizer anchor
- Applies strict validation rules
- Sends anomalous rows into quarantine instead of silently discarding them
- Produces a clean processed JSONL for downstream phases

**What it does not do**

- No chunking
- No controlled evidence-position variants
- No prompt construction
- No model inference

**Structure**

- `phase1/processed/`: clean standardized JSONL
- `phase1/audit/`: audit summaries and anomaly sidecar
- `phase1/manifests/`: manifest files
- `phase1/previews/`: preview samples

### Phase 2 — Controlled Variants Builder

**Function**

Phase 2 turns standardized query-conditioned records into controlled long-context variants for later model experiments. This is where chunking, evidence localization, and begin/middle/end variant construction happen.

**What it does**

- Selects records eligible for controlled variants
- Chunks contexts using natural segmentation first, with tokenizer-aware fallback
- Attempts conservative evidence localization
- Builds begin / middle / end variants
- Expands context length via distractor-count control
- Records non-variant outcomes explicitly instead of dropping them

**Important branch design**

Phase 2 keeps a **strict main branch** and also supports a **relaxed LongBench v2 salvage branch**.

- Strict main branch:
  - High-confidence evidence localization only
  - Main controlled branch for the forgetting-curve study
- Relaxed v2 branch:
  - V2-only fallback salvage logic
  - Separate output, not mixed into the strict main output

**Structure**

- `phase2/processed/`: strict variants and relaxed-v2 supplemental variants
- `phase2/audit/`: audit summaries and non-variant records
- `phase2/manifests/`: manifest files
- `phase2/previews/`: preview samples

### Phase 3 — Mixed-Input Model-Facing I/O Validation

**Function**

Phase 3 is the first model-facing interface-freeze notebook. It validates that Phase 2 outputs can be packaged into consistent prompts and parsed back into a unified prediction schema.

**What it does**

- Supports input switching between:
  - `strict_main`
  - `strict_plus_relaxed_v2`
  - `relaxed_v2_only`
- Builds a representative smoke input set
- Freezes prompt templates for:
  - `long_context`
  - `rag`
  - `hybrid`
- Freezes output requirements
- Defines the unified prediction schema
- Runs mock prediction parsing
- Produces `io_contract.md`

**Why it exists**

Phase 3 validates the **mixed-input** interface. It is useful for checking whether strict and relaxed branches can coexist in one model-facing contract.

**Structure**

- `phase3/processed/`: smoke input set
- `phase3/docs/`: I/O contract markdown
- `phase3/audit/`: prompt audit summaries
- `phase3/manifests/`: manifest files
- `phase3/previews/`: preview samples

### Phase 3A — Strict-Main-Only I/O Validation

**Function**

Phase 3A is the strict-main-only companion to Phase 3. It exists because the mixed Phase 3 smoke sample can become biased toward the relaxed v2 branch, especially for multiple-choice data.

**What it does**

- Loads only the strict main Phase 2 output
- Builds a strict-only smoke set
- Reuses the same prompt-template philosophy as Phase 3
- Reuses the same unified prediction schema and parsing rules
- Produces a strict-only I/O contract handoff for the main branch

**Why it matters**

Phase 3A answers a different question from Phase 3:

- Phase 3 asks: can the mixed strict + relaxed ecosystem be connected cleanly?
- Phase 3A asks: is the strict main branch stable enough to serve as the default handoff into real model smoke inference?

**Structure**

- `phase3a/processed/`: strict-only smoke input
- `phase3a/docs/`: strict-only I/O contract
- `phase3a/audit/`: prompt audit summaries
- `phase3a/manifests/`: manifest files
- `phase3a/previews/`: preview samples

### Phase 4A — Small-Model Long-Context Baseline Smoke Inference

**Function**

Phase 4A is the first real model-execution notebook. It runs real inference for the strict-main small-model long-context baseline.

**What it does**

- Runs in **Google Colab**
- Reads from `/content/resources/`
- Uses strict-main inputs by default
- Adds guardrail augmentation if MCQ or v2 coverage is too low
- Uses `long_context` only
- Tries `vllm` first and falls back to `transformers` if needed
- Runs a tiny real smoke before any wider run
- Parses outputs into the frozen unified prediction schema
- Produces runtime audit and minimal smoke evaluation artifacts

**What it does not do**

- No training
- No LoRA/SFT
- No optimizer setup
- No RAG or hybrid runtime in this notebook

**Why it matters**

Phase 4A is the first place where the stack becomes real. If something breaks here, it is no longer only a data-engineering issue. It may be prompt design, backend behavior, decoding configuration, or model output control.

## Important Notes

### LongBench v1 and v2 are both used on purpose

The data layer mixes **LongBench v1** and **LongBench v2** because they contribute different properties:

- LongBench v1 provides a strong base for free-form and strict controlled long-context variants
- LongBench v2 provides harder multiple-choice and long-context cases that expose different failure modes

This project would lose useful coverage if only one family were used.

### Why Qwen2.5-7B-Instruct is the baseline model

The current baseline model is:

- `Qwen/Qwen2.5-7B-Instruct`

This is a deliberate middle-ground choice.

- It is small enough to be practical for smoke inference and early iteration
- It still has enough capacity to behave like a meaningful baseline
- It leaves room for later comparison in both directions:
  - smaller Qwen models, such as 2B–3.5B
  - larger Qwen models above 7B

At the moment, **Qwen2.5-7B-Instruct is the most sensible baseline anchor** for this repository.

### Which layers are mainly data layers

In practice:

- **Phase 0**
- **Phase 1**
- **Phase 2**

are mainly data and preprocessing layers.

If there is no evidence of a data issue, these layers usually do not need to be touched during model iteration.

### Where the model-facing work begins

Model-facing work effectively begins at:

- **Phase 3**
- **Phase 3A**

These are the I/O-freeze layers. They define prompt contracts, output contracts, and parsing rules.

If you want to adjust model-facing behavior, prompt style, or runtime interface assumptions, the safest place to start is **Phase 3A**, not Phase 0–2.

### Local vs Colab execution

Current practical split:

- **Phase 0–3 / 3A** can be developed and run locally
- **Phase 4A and beyond** should be treated as Colab or cloud-runtime phases

The reason is simple: once runtime inference and backend-specific behavior matter, local execution becomes less representative and less convenient, especially when vLLM or larger GPU memory budgets are involved.

### Phase 3 vs Phase 3A

This distinction is important.

- **Phase 3** is the mixed-input interface freeze and can include the relaxed v2 supplement
- **Phase 3A** is the strict-main-only companion

The practical consequence is that Phase 3 may become biased toward relaxed-v2 / MCQ-heavy examples, while Phase 3A is more stable as the main handoff for strict-main smoke inference.

In short:

- Use **Phase 3** to validate the broader mixed ecosystem
- Use **Phase 3A** as the default main-branch contract freeze

### Why strict-main is currently preferred

The less strict mixed route is useful, but it introduces preference and composition issues in the smoke sample. This can already be seen in the Phase 3 output logs.

To keep the data flow into real model smoke runs as stable as possible, the current default is the **strict-main** branch, even though that means more LongBench v2 MCQ cases are excluded.

This may need to be revisited later, but right now **stability is more important than broader but noisier coverage**.

### Current recommended flow

The current recommended working flow is:

`Phase 0 -> Phase 1 -> Phase 2 (strict main branch) -> Phase 3A -> Phase 4A`

This is the cleanest path for early stable experimentation.

### Evaluation is still under active design

Evaluation is not fully settled yet.

That is intentional. The final evaluation design depends heavily on actual model behavior, not just on the data pipeline. It is reasonable to defer the final evaluation setup until model outputs become more informative.

### Strong audits do not eliminate every data risk

Every preprocessing phase in this repository applies aggressive auditing and validation, but no data pipeline can guarantee that every data issue is already caught.

If you discover a data problem during training or inference, please report it and trace it back. The earlier phases can be revised if necessary.

### Recommended way to understand the pipeline quickly

If you are new to the project, the fastest way to understand the stack is:

1. Run **Phase 0**
2. Run **Phase 1**
3. Run **Phase 2**
4. Run **Phase 3**
5. Run **Phase 3A**
6. Then try **Phase 4A** in the cloud

This makes it much easier to understand what each phase contributes before real model execution begins.

### Current implementation status

Right now, the only real model-execution baseline that exists in this repository is the most basic one:

- **Qwen2.5-7B small-model long-context baseline smoke test** in **Phase 4A**

Future branches such as:

- real small-model baseline extensions
- small-model + RAG
- small-model + hybrid

should all be built on top of the current Phase 4A smoke baseline rather than starting from scratch.

### Hardware note

Use a decent Colab GPU if possible.

If the GPU is too weak, model loading can fail due to memory pressure before the smoke test becomes informative.

## Current Phase 4A Status and Known Limitations

Phase 4A is already useful, but it is not yet the final polished runtime stack.

### What is already true

- The strict-main smoke path is operational
- The upstream data pipeline is healthy enough for real smoke inference
- Prediction JSONL export is stable
- Runtime audit and minimal smoke evaluation work
- The notebook is good enough as a team starting point

### What is still not fully solved

#### vLLM has not been truly validated yet

The latest smoke run still used the `transformers` fallback because:

- `vllm_installed = False`

So the situation is:

- the model-interface smoke path is working
- the **actual vLLM path is not yet confirmed**

This matters because backend behavior may change once vLLM is really used.

#### Raw truncation is still common

In the current smoke logic:

- `truncation_count = 12/12`
- `harmful_truncation_count = 1`

This is better than before because the notebook now distinguishes raw truncation from truncation that actually breaks the output contract. Still, it also means the current output flow relies heavily on parser cleanup and stop handling.

#### MCQ quality is still weak

In the recent tiny smoke:

- `mcq_completed_rows = 3`
- `mcq_label_match_rate = 0.0`

This does **not** look like a data-pipeline failure. It looks more like a generation-control or model-output-quality issue under the current smoke setup.

#### Free-form is usable, but not strong yet

Free-form currently looks more usable than MCQ, but it is still not strong enough to treat as a meaningful benchmark result. It is a smoke-level signal, not a finished evaluation result.

## Handoff Guidance

If you are taking over this repository:

- Treat **Phase 0–2** as the audited data foundation
- Treat **Phase 3A** as the default strict-main interface freeze
- Treat **Phase 4A** as the current baseline runtime smoke layer
- Do not over-interpret Phase 4A accuracy yet
- Do use Phase 4A to verify whether runtime behavior is stable enough for broader experiments

If you find a failure, try to determine which category it belongs to first:

- data issue
- prompt contract issue
- parser issue
- backend issue
- decoding / generation-control issue

Right now, the strongest evidence suggests that the remaining visible problems are mostly in the **generation/output-control** category, not in the earlier data pipeline.


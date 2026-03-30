# Phase 3A Strict-Main-Only I/O Contract

## Scope

Phase 3A freezes the strict-main-only model-facing interface for downstream Phase 4 strict experiments.

## Input Mode

This notebook uses only:

- `strict_main`: `phase2/processed/processed_phase2_variants.jsonl`

Selected input mode for this run: `strict_main`

## Input Record Expectations

Every Phase 3A smoke row must include at least:

- `id`
- `variant_group_id`
- `global_record_id`
- `variant_branch`
- `source_family`
- `source_dataset`
- `source_config`
- `task_type`
- `answer_format`
- `question`
- `context`
- `gold`
- `choices`
- `meta`

Branch tag used in this notebook:

- `strict_main`

## Prompt Package Schema

Every downstream prompt builder must return a package with:

- `setting`
- `question`
- `context`
- `retrieved_contexts`
- `answer_format`
- `output_instruction`
- `prompt_text`

Supported settings:

- `long_context`
- `rag`
- `hybrid`

## Shared Output Requirement

All settings must end with a final line in the form:

`Final Answer: <answer>`

Output requirement by answer format:

- Multiple-choice: `<answer>` must be exactly one of `A`, `B`, `C`, or `D`
- Free-form: `<answer>` must be a short answer string rather than a long essay

## Unified Prediction Schema

Every downstream prediction record must include:

- `id`
- `variant_group_id`
- `global_record_id`
- `variant_branch`
- `setting`
- `backend`
- `model_name`
- `answer_format`
- `raw_output`
- `prediction`
- `parse_status`
- `runtime_meta`

`runtime_meta` should include:

- `prompt_token_estimate`
- `generation_config_placeholder`
- `truncation_flag`
- `backend_notes`

Backend placeholders expected later:

- `transformers`
- `vllm`
- `sglang`

## Parse Status Meanings

- `parsed_success`: The raw output followed the contract and was parsed cleanly.
- `parsed_with_label_recovery`: A multiple-choice label was recovered from a lightly formatted variant such as 'Option A' or 'A.'.
- `missing_final_answer_line`: The required Final Answer line was not present.
- `invalid_choice_label`: The Final Answer line existed but did not contain a valid A/B/C/D label.
- `blank_output`: The model output was empty or whitespace only.
- `empty_free_form_answer`: The Final Answer line existed but the free-form answer was empty.
- `parsed_but_verbose`: A free-form answer was parsed but exceeded the short-answer soft limit.

## Phase 4 Strict Handoff Expectations

Later strict-main model branches should:

1. Read `smoke_input_50_strict.jsonl`
2. Preserve `variant_branch = strict_main`
3. Build prompts only through the frozen prompt-package schema
4. Emit predictions only through the unified prediction schema
5. Preserve `raw_output` exactly as returned by the backend
6. Keep backend-specific runtime details inside `runtime_meta`

This contract is intended as the default strict-main handoff for Phase 4 strict experiments.

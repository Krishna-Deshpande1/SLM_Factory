# Full eval set, llama.cpp, CPU only (OnePlus 15, llama-server, greedy)

| Task | Rows | Metric | On-device CPU | 1,000-row reference | Model | llama.cpp | n_ctx | Started | Finished |
|---|---|---|---|---|---|---|---|---|---|
| ner_bc5cdr | 1000 | span_f1 | 0.8528 | 0.8532 | ft-ner-bc5cdr-model-q4_k_m.gguf | head | head build (quiet log) | 10:40:51 | 11:03:37 |
| goemotions | 1000 | ekman_macro_f1 | 0.5917 | 0.5979 | ft-goemotions-model-q8_0.gguf | pinned | 1024 | 11:04:26 | 11:31:41 |
| sms_spam | 1000 | minority_f1 | 0.9449 | 0.9609 | ft-sms-spam-model-q4_k_m.gguf | pinned | 1024 | 11:31:41 | 11:47:51 |
| calendar_json | 535 | ast_arg_match | 0.8748 | 0.8748 | ft-calendar-json-model-q4_k_m.gguf | head | head build (quiet log) | 11:58:47 | 12:42:05 |
| dialogsum | 500 | rouge_l | 0.4803 | 0.4817 | ft-dialogsum-model-q8_0.gguf | pinned | 2048 | 13:42:03 | 14:12:35 |
| multiconer | 871 | micro_f1 | 0.6393 | 0.6388 | ft-multiconer-model-q8_0.gguf | pinned | 2048 | 22:12:01 | 23:22:09 |
| gec_bea19 | 1000 | errant_f05 | 0.5640 | 0.5647 | ft-gec-bea19-model-q8_0.gguf | pinned | 1024 | 23:22:59 | 00:19:42 |
| xlam_bfcl | 1000 | ast_arg_match | 0.8750 | 0.8740 | ft-xlam-bfcl-model-q8_0.gguf | pinned | 4096 | 00:21:42 | 03:57:35 |
| clinc150 | 1000 | macro_f1 | 0.9368 | 0.9372 | ft-clinc150-model-q8_0.gguf | pinned | 2048 | 03:58:23 | 08:23:43 |
| topv2 | 1000 | exact_match | 0.5990 | 0.5990 | ft-topv2-model-q8_0.gguf | pinned | 2048 | 09:28:05 | 14:07:57 |

Notes: clinc150 n_ctx 2048 (spec 1024); xlam_bfcl n_ctx 4096 (spec 2048; 13 prompts > 2048 tokens); ner_bc5cdr and calendar_json on llama.cpp head build (Qwen3.5); calendar_json timings are attempt 2; dialogsum ran in two segments (cache-ram fix after row 202); topv2 re-run from scratch (aborted 29-row attempt kept in out_cpu_partial_29rows_aborted); runs after dialogsum used --cache-ram 0.

## Side by side: head build `e09a78a` vs `9c2e0e4` (CPU)

**Two llama.cpp head builds.** The head-build tasks (Qwen3.5 ner_bc5cdr and calendar_json, plus sms_spam on GPU) were first run on llama.cpp `e09a78a` (the original head build, `third_party/out/head`). They were re-run on `9c2e0e4`, the Phase 1 head pin (`third_party/out_9c2e0e4/head`, built by `build_llama_9c2e.py`, re-run by `run_9c2e_rerun.sh`, results in `ondevice_full_9c2e0e4/`). Both are the same fine-tuned GGUFs, prompts and greedy decoding; only the llama.cpp commit differs. The re-run covered ner_bc5cdr (CPU, GPU), calendar_json (CPU, GPU) and sms_spam (GPU only; sms_spam CPU was not re-run, and the original sms_spam CPU run used the pinned `eadc418` build, so it has no head counterpart). The tables above are the `e09a78a` results and are unchanged. The server logs do not record the commit; both hashes come from the `build_info.json` written next to each build (`third_party/out/head/llama_cpu_server/` is `e09a78a25dec3f42175ad59ecc540a54bed0b9b2`, `third_party/out_9c2e0e4/head/llama_cpu_server/` is `9c2e0e491a822adae1f0b1c831adb4160057d24f`), which are untracked build outputs, and the commit string is also embedded in each `llama-server` binary. Differences between the two commits are at most 0.0037 (calendar_json CPU), in both directions, which is consistent with small numerical differences between builds.

| Task | Metric | `e09a78a` | `9c2e0e4` | Δ (9c2e0e4 − e09a78a) | 1,000-row reference | `e09a78a` run (start–end) | `9c2e0e4` run (start–end) |
|---|---|---|---|---|---|---|---|
| ner_bc5cdr | span_f1 | 0.8528 | 0.8494 | -0.0033 | 0.8532 | 10:40:51–11:03:37 | 22:11:26–22:33:38 |
| calendar_json | ast_arg_match | 0.8748 | 0.8785 | +0.0037 | 0.8748 | 11:58:47–12:42:05 | 22:33:53–23:18:53 |
| sms_spam | minority_f1 | 0.9449 (pinned build) | not re-run | — | 0.9609 | 11:31:41–11:47:51 | — |

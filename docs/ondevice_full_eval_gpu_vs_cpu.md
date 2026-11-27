# Full eval set, llama.cpp GPU (OpenCL, Adreno 840) vs CPU (OnePlus 15, llama-server, greedy)

GPU run: 2026-11-04 18:14 to 2026-11-07 06:35 (goemotions re-run 05:36 to 06:35 on 11-07). CPU run: 2026-11-02/03 (see ondevice_full_eval_results.md).
`-ngl 99` for GPU. Build: pinned = llama.cpp eadc418 (paper Table 3); head = upstream master (needed for Qwen3.5, and for sms_spam Q4_K_M, which only partly offloads on pinned).

| Task | Metric | CPU | GPU | GPU - CPU | 1,000-row ref | GPU build | GPU started | GPU finished | GPU s | CPU s |
|---|---|---|---|---|---|---|---|---|---|---|
| ner_bc5cdr | span_f1 | 0.8528 | 0.8515 | -0.0013 | 0.8532 | head | 18:14:06 | 00:40:29 | 23181* | 1360 |
| goemotions | ekman_macro_f1 | 0.5917 | 0.5900 | -0.0017 | 0.5979 | pinned | 05:36:24 | 06:35:40 | 3541 | 1617 |
| sms_spam | minority_f1 | 0.9449 | 0.9490 | +0.0041 | 0.9609 | head | 00:40:45 | 00:45:35 | 288 | 963 |
| calendar_json | ast_arg_match | 0.8748 | 0.8729 | -0.0019 | 0.8748 | head | 00:45:36 | 01:19:21 | 2023 | 2596 |
| dialogsum | rouge_l | 0.4803 | 0.4795 | -0.0008 | 0.4817 | pinned | 01:20:09 | 02:27:12 | 4007 | 1830 |
| multiconer | micro_f1 | 0.6393 | 0.6383 | -0.0010 | 0.6388 | pinned | 02:28:00 | 03:51:20 | 4984 | 4193 |
| gec_bea19 | errant_f05 | 0.5640 | 0.5662 | +0.0022 | 0.5647 | pinned | 03:52:32 | 05:02:23 | 4176 | 3387 |
| xlam_bfcl | ast_arg_match | 0.8750 | 0.8750 | 0.0000 | 0.8740 | pinned | 05:03:26 | 09:41:25 | 16663 | 12951 |
| clinc150 | macro_f1 | 0.9368 | 0.9368 | 0.0000 | 0.9372 | pinned | 09:42:15 | 17:20:19 | 27468 | 15904 |
| topv2 | exact_match | 0.5990 | 0.6020 | +0.0030 | 0.5990 | pinned | 17:21:08 | 00:30:23 | 25739 | 16776 |

Accuracy: GPU and CPU agree within 0.005 on every task.

Offload evidence: pinned-build GPU server logs show "offloaded 37/37 layers", 2 graph splits, Adreno 840 OpenCL device. Head-build logs are quiet; an earlier verbose probe showed ner/calendar 26/26 and sms_spam 29/29 layers on GPUOpenCL (0 CPU layers); its "OpenCL model buffer = 0.00 MiB" line is unexplained.

Caveats:
- *ner_bc5cdr GPU time is invalid: the Mac slept mid-run (driver froze). Later runs used caffeinate and AC power.
- Timings are not performance numbers (uncontrolled phone state, clock capping, long runs, no energy/thermal control). GPU was slower than CPU on most Q8_0 tasks.
- xlam_bfcl n_ctx 4096, clinc150/topv2/multiconer/dialogsum n_ctx 2048 (spec values differ for clinc150 and xlam_bfcl); `--cache-ram 0` on all servers.
- dialogsum GPU score was rescored from saved outputs with the ROUGE venv (driver Python lacked rouge_score).
- goemotions GPU was first skipped (Hyak ssh master expired) and re-run separately.

## Side by side: head build `e09a78a` vs `9c2e0e4` (GPU)

**Two llama.cpp head builds.** The head-build tasks (Qwen3.5 ner_bc5cdr and calendar_json, plus sms_spam on GPU) were first run on llama.cpp `e09a78a` (the original head build, `third_party/out/head`). They were re-run on `9c2e0e4`, the Phase 1 head pin (`third_party/out_9c2e0e4/head`, built by `build_llama_9c2e.py`, re-run by `run_9c2e_rerun.sh`, results in `ondevice_full_9c2e0e4/`). Both are the same fine-tuned GGUFs, prompts and greedy decoding; only the llama.cpp commit differs. The re-run covered ner_bc5cdr (CPU, GPU), calendar_json (CPU, GPU) and sms_spam (GPU only; sms_spam CPU was not re-run, and the original sms_spam CPU run used the pinned `eadc418` build, so it has no head counterpart). The tables above are the `e09a78a` results and are unchanged. The server logs do not record the commit; both hashes come from the `build_info.json` written next to each build (`third_party/out/head/llama_cpu_server/` is `e09a78a25dec3f42175ad59ecc540a54bed0b9b2`, `third_party/out_9c2e0e4/head/llama_cpu_server/` is `9c2e0e491a822adae1f0b1c831adb4160057d24f`), which are untracked build outputs, and the commit string is also embedded in each `llama-server` binary. Differences between the two commits are at most 0.0037 (calendar_json CPU), in both directions, which is consistent with small numerical differences between builds.

| Task | Metric | `e09a78a` | `9c2e0e4` | Δ (9c2e0e4 − e09a78a) | 1,000-row reference | `e09a78a` run (start–end) | `9c2e0e4` run (start–end) |
|---|---|---|---|---|---|---|---|
| ner_bc5cdr | span_f1 | 0.8515 | 0.8498 | -0.0017 | 0.8532 | 18:14:06–00:40:29 | 23:19:10–23:50:23 |
| calendar_json | ast_arg_match | 0.8729 | 0.8748 | +0.0019 | 0.8748 | 00:45:36–01:19:21 | 23:56:09–00:46:07 |
| sms_spam | minority_f1 | 0.9490 | 0.9490 | +0.0000 | 0.9609 | 00:40:45–00:45:35 | 23:50:39–23:55:54 |

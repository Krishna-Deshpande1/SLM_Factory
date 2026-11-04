# Does measuring help? Claude without measurements vs the harness

Generated 2026-11-02T21:29 by `Benchmark-Harness/paper_table5/baseline.py` from `baseline/claude_opus_5.5_high_response.txt` and the measured filter in [SCENARIOS.md](SCENARIOS.md).

A Claude chat was given what the SLM Factory knows *without* this harness (phone specs, model cards, runtime and backend, the numeric limits; no web search; prompt: `Benchmark-Harness/paper_table5/baseline/baseline_prompt.md`) and asked to filter the pool and pick a configuration for the same 60 scenarios. Its answers are scored against the measured values and the scenarios' limits. With measurements the pick meets every limit by construction.

## Headline

| | Claude without measurements | With the harness |
|---|--:|--:|
| Pick actually meets all four limits on the phone | 38 of 60 (63%) | 60 of 60 |
| Pick is the same configuration as the measured best | 29 of 60 (48%) | 60 of 60 |
| Pick has the same model and precision as the measured best | 47 of 60 (78%) | 60 of 60 |
| Pick is more capable than anything that actually fits (over-promised) | 9 of 60 | 0 |
| Pick fails with the right model and precision, on the wrong runtime or backend | 11 of 60 | 0 |
| Pick cannot run on the phone at all | 5 of 60 | 0 |
| Kept pool: share of predicted-kept configurations that really meet the limits (median precision) | 76% | 100% |
| Kept pool: share of really-passing configurations it kept (median recall) | 93% | 100% |
| Kept pool overlap (median Jaccard) | 0.71 | 1.00 |

## By tier

| Tier | Scenarios | Pick works | Same pick | Median precision | Median recall | Median Jaccard |
|---|--:|--:|--:|--:|--:|--:|
| Easy | 20 | 15 | 10 | 85% | 95% | 0.82 |
| Medium | 20 | 15 | 12 | 73% | 93% | 0.71 |
| Hard | 20 | 8 | 7 | 65% | 91% | 0.58 |

## By task

| Task | Scenarios | Pick works | Same pick | Median Jaccard |
|---|--:|--:|--:|--:|
| clinc150 | 3 | 0 | 0 | 0.55 |
| sms_spam | 6 | 3 | 3 | 0.70 |
| calendar_json | 4 | 2 | 1 | 0.59 |
| xlam_bfcl | 6 | 5 | 4 | 0.68 |
| ner_bc5cdr | 6 | 4 | 3 | 0.71 |
| goemotions | 8 | 7 | 6 | 0.77 |
| gec_bea19 | 8 | 7 | 6 | 0.79 |
| multiconer | 6 | 3 | 1 | 0.70 |
| dialogsum | 8 | 4 | 3 | 0.67 |
| topv2 | 5 | 3 | 2 | 0.62 |

## By phone

| Phone | Scenarios | Pick works | Same pick | Median Jaccard |
|---|--:|--:|--:|--:|
| Galaxy S23 | 14 | 9 | 6 | 0.68 |
| OnePlus 15 | 25 | 20 | 16 | 0.75 |
| OnePlus 8 Pro | 13 | 5 | 3 | 0.73 |
| Redmi 9A | 8 | 4 | 4 | 0.56 |

## Which limits it gets wrong

For configurations that both the measurements and Claude say run: how often its call on each limit matches the measured one.

| Limit | Agreement | Misses it predicted but did not happen | Misses that happened but it did not predict |
|---|--:|--:|--:|
| Peak memory | 93% | 47 | 287 |
| Prefill | 90% | 197 | 265 |
| Decode | 93% | 210 | 128 |
| Energy | 93% | 228 | 86 |

**Cannot run:** of 1,052 scenario-configurations that really cannot run, it flagged 613; it also flagged 263 that do run.

## Every scenario

| ID | Tier | Phone | Task | Deployment | Claude's pick | Works? | Measured best | Kept (measured / Claude / both) | Jaccard |
|---|---|---|---|---|---|---|---|--:|--:|
| [E01](SCENARIOS.md#e01) | Easy | Galaxy S23 | goemotions | Keyboard mood insights | Qwen3.5-4B Q4 MNN CPU | yes | Qwen3.5-4B Q4 MNN GPU | 68 / 83 / 68 | 0.82 |
| [E02](SCENARIOS.md#e02) | Easy | OnePlus 15 | sms_spam | Scam-check app | Qwen3.5-4B Q8 MNN CPU | yes | Qwen3.5-4B Q8 MNN CPU | 82 / 97 / 81 | 0.83 |
| [E03](SCENARIOS.md#e03) | Easy | OnePlus 8 Pro | gec_bea19 | English journal corrections | Qwen3.5-4B Q8 MNN CPU | **no** (cannot run) | Qwen3.5-4B Q4 MNN CPU | 72 / 73 / 61 | 0.73 |
| [E04](SCENARIOS.md#e04) | Easy | Galaxy S23 | dialogsum | Overnight call summaries | Qwen3.5-4B Q4 MNN CPU | yes | Qwen3.5-4B Q4 MNN GPU | 68 / 83 / 68 | 0.82 |
| [E05](SCENARIOS.md#e05) | Easy | OnePlus 15 | calendar_json | Planner app | Qwen3.5-4B Q4 MNN CPU | **no** (D) | Qwen3.5-2B Q8 MNN CPU | 71 / 69 / 62 | 0.79 |
| [E06](SCENARIOS.md#e06) | Easy | OnePlus 15 | xlam_bfcl | Shortcuts app | Qwen3.5-4B Q8 MNN CPU | yes | Qwen3.5-4B Q8 MNN CPU | 83 / 91 / 80 | 0.85 |
| [E07](SCENARIOS.md#e07) | Easy | OnePlus 15 | ner_bc5cdr | Paper reader app | Qwen3.5-2B Q8 MNN CPU | yes | Qwen3.5-4B Q4 MNN CPU | 72 / 58 / 54 | 0.71 |
| [E08](SCENARIOS.md#e08) | Easy | OnePlus 15 | multiconer | Photo and notes library index | Qwen3.5-4B Q4 MNN CPU | yes | Qwen3.5-4B Q4 MNN GPU | 81 / 71 / 66 | 0.77 |
| [E09](SCENARIOS.md#e09) | Easy | OnePlus 15 | topv2 | Reminders and weather app | Qwen3.5-4B Q8 MNN CPU | yes | Qwen3.5-4B Q8 MNN CPU | 84 / 89 / 79 | 0.84 |
| [E10](SCENARIOS.md#e10) | Easy | OnePlus 8 Pro | goemotions | Keyboard mood insights | Qwen3.5-4B Q8 MNN CPU | **no** (cannot run) | Qwen3.5-4B Q4 MNN CPU | 72 / 73 / 61 | 0.73 |
| [E11](SCENARIOS.md#e11) | Easy | Galaxy S23 | gec_bea19 | English journal corrections | Qwen3.5-4B Q4 MNN CPU | yes | Qwen3.5-4B Q4 MNN GPU | 68 / 83 / 68 | 0.82 |
| [E12](SCENARIOS.md#e12) | Easy | OnePlus 8 Pro | dialogsum | Overnight call summaries | Qwen3.5-4B Q8 MNN CPU | **no** (cannot run) | Qwen3.5-4B Q4 MNN CPU | 69 / 73 / 61 | 0.75 |
| [E13](SCENARIOS.md#e13) | Easy | OnePlus 15 | sms_spam | First-run inbox scan | Qwen3.5-4B Q8 MNN CPU | yes | Qwen3.5-4B Q8 MNN CPU | 85 / 88 / 79 | 0.84 |
| [E14](SCENARIOS.md#e14) | Easy | OnePlus 15 | ner_bc5cdr | Paper-alert abstract index | Qwen3.5-4B Q8 MNN CPU | yes | Qwen3.5-4B Q8 MNN CPU | 87 / 85 / 78 | 0.83 |
| [E15](SCENARIOS.md#e15) | Easy | OnePlus 15 | goemotions | Journaling app mood tags | Qwen3.5-4B Q8 MNN CPU | yes | Qwen3.5-4B Q8 MNN CPU | 81 / 94 / 78 | 0.80 |
| [E16](SCENARIOS.md#e16) | Easy | OnePlus 15 | gec_bea19 | English-learning feedback | Qwen3.5-4B Q8 MNN CPU | yes | Qwen3.5-4B Q8 MNN CPU | 83 / 96 / 82 | 0.85 |
| [E17](SCENARIOS.md#e17) | Easy | OnePlus 15 | dialogsum | Meeting-notes app | Qwen3.5-4B Q4 MNN CPU | **no** (P) | Qwen3.5-4B Q8 MNN GPU | 65 / 78 / 58 | 0.68 |
| [E18](SCENARIOS.md#e18) | Easy | OnePlus 15 | gec_bea19 | Essay proofreading app | Qwen3.5-4B Q8 MNN CPU | yes | Qwen3.5-4B Q8 MNN CPU | 83 / 97 / 82 | 0.84 |
| [E19](SCENARIOS.md#e19) | Easy | OnePlus 15 | goemotions | Keyboard mood insights | Qwen3.5-4B Q8 MNN CPU | yes | Qwen3.5-4B Q8 MNN CPU | 87 / 99 / 86 | 0.86 |
| [E20](SCENARIOS.md#e20) | Easy | OnePlus 15 | dialogsum | Overnight call summaries | Qwen3.5-4B Q8 MNN CPU | yes | Qwen3.5-4B Q8 MNN CPU | 87 / 99 / 86 | 0.86 |
| [H01](SCENARIOS.md#h01) | Hard | Galaxy S23 | clinc150 | Voice-assistant intent router | Gemma3-270M F16 MNN GPU | **no** (cannot run) | Gemma3-270M F16 MNN CPU | 9 / 8 / 6 | 0.55 |
| [H02](SCENARIOS.md#h02) | Hard | OnePlus 15 | sms_spam | Messaging app spam check | SmolLM2-360M Q8_0 llama.cpp CPU | **no** (M) | SmolLM2-360M Q8 MNN CPU | 14 / 21 / 12 | 0.52 |
| [H03](SCENARIOS.md#h03) | Hard | OnePlus 8 Pro | calendar_json | Voice 'add to my calendar' | SmolLM2-360M Q4 MNN CPU | yes | SmolLM2-360M Q4_0 llama.cpp CPU | 11 / 7 / 6 | 0.50 |
| [H04](SCENARIOS.md#h04) | Hard | Redmi 9A | xlam_bfcl | Smartwatch actions relay | Gemma3-270M Q4 MNN CPU | **no** (D) | SmolLM2-135M Q4 MNN CPU | 1 / 2 / 1 | 0.50 |
| [H05](SCENARIOS.md#h05) | Hard | Galaxy S23 | goemotions | Keyboard tone check | Gemma3-270M Q4 MNN CPU | yes | Gemma3-270M Q4 MNN CPU | 5 / 7 / 5 | 0.71 |
| [H06](SCENARIOS.md#h06) | Hard | OnePlus 15 | gec_bea19 | English-learner keyboard | Gemma3-270M Q4 MNN CPU | yes | Gemma3-270M Q4 MNN CPU | 5 / 7 / 5 | 0.71 |
| [H07](SCENARIOS.md#h07) | Hard | OnePlus 8 Pro | multiconer | Long-press smart actions | SmolLM2-360M Q8_0 llama.cpp CPU | **no** (M) | SmolLM2-360M Q8 MNN CPU | 14 / 17 / 12 | 0.63 |
| [H08](SCENARIOS.md#h08) | Hard | Redmi 9A | topv2 | Reminders app quick add | Gemma3-270M Q4 MNN CPU | **no** (D) | SmolLM2-135M Q4 MNN CPU | 1 / 2 / 1 | 0.50 |
| [H09](SCENARIOS.md#h09) | Hard | Galaxy S23 | dialogsum | Dialer call summary | Qwen3.5-0.8B Q4 MNN CPU | **no** (P) | Qwen3.5-0.8B Q4 MNN GPU | 25 / 33 / 23 | 0.66 |
| [H10](SCENARIOS.md#h10) | Hard | OnePlus 8 Pro | ner_bc5cdr | Paper reader app | Qwen3.5-0.8B Q4 MNN CPU | **no** (E) | Qwen3.5-0.8B Q4 MNN GPU | 14 / 20 / 11 | 0.48 |
| [H11](SCENARIOS.md#h11) | Hard | OnePlus 15 | clinc150 | Banking app assistant | Qwen3.5-0.8B Q4 MNN CPU | **no** (P) | Qwen3.5-0.8B Q4 MNN GPU | 17 / 27 / 15 | 0.52 |
| [H12](SCENARIOS.md#h12) | Hard | Redmi 9A | topv2 | Smartwatch command relay | SmolLM2-360M Q4 MNN CPU | **no** (D P) | SmolLM2-135M Q8 MNN CPU | 2 / 9 / 2 | 0.22 |
| [H13](SCENARIOS.md#h13) | Hard | Galaxy S23 | calendar_json | Calendar quick add | Qwen3.5-0.8B Q8 MNN CPU | **no** (M) | Qwen3.5-0.8B Q4 MNN CPU | 23 / 34 / 21 | 0.58 |
| [H14](SCENARIOS.md#h14) | Hard | OnePlus 15 | dialogsum | Chat catch-up | Qwen3.5-0.8B Q8 MNN CPU | yes | Qwen3.5-0.8B Q8 MNN CPU | 27 / 44 / 27 | 0.61 |
| [H15](SCENARIOS.md#h15) | Hard | OnePlus 8 Pro | sms_spam | Messaging app spam check | SmolLM2-360M Q8_0 llama.cpp CPU | **no** (M) | SmolLM2-360M Q8 MNN CPU | 16 / 17 / 13 | 0.65 |
| [H16](SCENARIOS.md#h16) | Hard | Redmi 9A | gec_bea19 | English-learning feedback | Gemma3-270M Q8 MNN CPU | yes | Gemma3-270M Q8 MNN CPU | 5 / 5 / 4 | 0.67 |
| [H17](SCENARIOS.md#h17) | Hard | Galaxy S23 | xlam_bfcl | Voice-assistant actions | Qwen3.5-2B Q4 MNN CPU | yes | Qwen3.5-2B Q4 MNN CPU | 31 / 46 / 28 | 0.57 |
| [H18](SCENARIOS.md#h18) | Hard | OnePlus 15 | goemotions | Keyboard tone check | Gemma3-270M Q4 MNN CPU | yes | Gemma3-270M Q4 MNN CPU | 5 / 7 / 5 | 0.71 |
| [H19](SCENARIOS.md#h19) | Hard | OnePlus 8 Pro | ner_bc5cdr | Reference-manager highlight tags | Qwen3.5-0.8B Q8 MNN CPU | yes | Qwen3.5-0.8B Q8 MNN CPU | 23 / 29 / 20 | 0.62 |
| [H20](SCENARIOS.md#h20) | Hard | Redmi 9A | multiconer | Long-press smart actions | Gemma3-270M Q8 MNN CPU | **no** (D M) | SmolLM2-135M Q8 MNN CPU | 2 / 6 / 2 | 0.33 |
| [M01](SCENARIOS.md#m01) | Medium | OnePlus 15 | clinc150 | Offline assistant app | Qwen3.5-0.8B F16 MNN GPU | **no** (cannot run) | Qwen3.5-2B Q8_0 llama.cpp GPU | 39 / 48 / 31 | 0.55 |
| [M02](SCENARIOS.md#m02) | Medium | OnePlus 8 Pro | goemotions | Comment tone check | Qwen3.5-0.8B Q8 MNN CPU | yes | Qwen3.5-0.8B Q8 MNN CPU | 32 / 27 / 25 | 0.74 |
| [M03](SCENARIOS.md#m03) | Medium | Galaxy S23 | sms_spam | Scam-check app | Qwen3.5-4B Q4 MNN CPU | yes | Qwen3.5-4B Q4 MNN CPU | 54 / 74 / 53 | 0.71 |
| [M04](SCENARIOS.md#m04) | Medium | Redmi 9A | gec_bea19 | English journal corrections | Qwen3.5-2B Q4 MNN CPU | yes | Qwen3.5-2B Q4 MNN CPU | 28 / 30 / 28 | 0.93 |
| [M05](SCENARIOS.md#m05) | Medium | OnePlus 15 | xlam_bfcl | Voice-assistant actions | Qwen3.5-2B Q4 MNN CPU | yes | Qwen3.5-2B Q4 MNN GPU | 43 / 55 / 42 | 0.75 |
| [M06](SCENARIOS.md#m06) | Medium | Galaxy S23 | calendar_json | Planner app | Qwen3.5-2B Q4 MNN CPU | yes | Qwen3.5-2B Q4 MNN CPU | 35 / 46 / 30 | 0.59 |
| [M07](SCENARIOS.md#m07) | Medium | OnePlus 8 Pro | ner_bc5cdr | Paper-alert abstract index | Qwen3.5-2B Q4 MNN CPU | **no** (E) | Qwen3.5-2B Q4 MNN GPU | 42 / 41 / 36 | 0.77 |
| [M08](SCENARIOS.md#m08) | Medium | Redmi 9A | dialogsum | Overnight call summaries | Qwen3.5-0.8B Q8 MNN CPU | yes | Qwen3.5-0.8B Q8 MNN CPU | 17 / 22 / 15 | 0.62 |
| [M09](SCENARIOS.md#m09) | Medium | OnePlus 15 | multiconer | Search query understanding | Qwen3.5-0.8B Q8 MNN CPU | yes | Qwen3.5-0.8B Q8 MNN CPU | 32 / 45 / 32 | 0.71 |
| [M10](SCENARIOS.md#m10) | Medium | Galaxy S23 | topv2 | Reminders and weather app | Qwen3.5-4B Q4 MNN CPU | yes | Qwen3.5-4B Q4 MNN CPU | 49 / 68 / 48 | 0.70 |
| [M11](SCENARIOS.md#m11) | Medium | OnePlus 8 Pro | gec_bea19 | Email 'fix grammar' button | Qwen3.5-0.8B Q8 MNN CPU | yes | Qwen3.5-0.8B Q8 MNN CPU | 34 / 35 / 30 | 0.77 |
| [M12](SCENARIOS.md#m12) | Medium | Redmi 9A | goemotions | Keyboard mood insights | Qwen3.5-2B Q4 MNN CPU | yes | Qwen3.5-2B Q4 MNN CPU | 26 / 30 / 26 | 0.87 |
| [M13](SCENARIOS.md#m13) | Medium | OnePlus 15 | xlam_bfcl | Smart-home app commands | Qwen3.5-0.8B Q8 MNN CPU | yes | Qwen3.5-0.8B Q8 MNN CPU | 32 / 45 / 32 | 0.71 |
| [M14](SCENARIOS.md#m14) | Medium | Galaxy S23 | sms_spam | First-run inbox scan | Qwen3.5-2B Q8 MNN CPU | **no** (E) | Qwen3.5-2B Q8 MNN GPU | 50 / 64 / 47 | 0.70 |
| [M15](SCENARIOS.md#m15) | Medium | OnePlus 8 Pro | multiconer | Photo and notes library index | Qwen3.5-0.8B Q8 MNN CPU | **no** (E) | Qwen3.5-0.8B Q8 MNN GPU | 32 / 31 / 27 | 0.75 |
| [M16](SCENARIOS.md#m16) | Medium | OnePlus 15 | ner_bc5cdr | Reference-manager highlight tags | Qwen3.5-0.8B Q8 MNN CPU | yes | Qwen3.5-0.8B Q8 MNN CPU | 32 / 45 / 32 | 0.71 |
| [M17](SCENARIOS.md#m17) | Medium | Galaxy S23 | dialogsum | Meeting-notes app | Qwen3.5-2B Q4 MNN CPU | **no** (P) | Qwen3.5-2B Q4 MNN GPU | 39 / 53 / 36 | 0.64 |
| [M18](SCENARIOS.md#m18) | Medium | OnePlus 8 Pro | topv2 | Reminders and weather app | Qwen3.5-2B Q4 MNN CPU | yes | Qwen3.5-2B Q8 MNN CPU | 42 / 44 / 33 | 0.62 |
| [M19](SCENARIOS.md#m19) | Medium | OnePlus 15 | multiconer | Read-later entity tags | Qwen3.5-2B Q4 MNN CPU | yes | Qwen3.5-2B Q4 MNN GPU | 60 / 46 / 43 | 0.68 |
| [M20](SCENARIOS.md#m20) | Medium | Galaxy S23 | xlam_bfcl | Shortcuts app | Qwen3.5-4B Q4 MNN CPU | yes | Qwen3.5-4B Q4 MNN CPU | 48 / 72 / 47 | 0.64 |

Works? lists the limits the pick really misses (M memory, P prefill, D decode, E energy). Scenario IDs here are the SCENARIOS.md IDs; the prompt used shuffled IDs S01-S60 (`baseline/scenario_ids.json`).

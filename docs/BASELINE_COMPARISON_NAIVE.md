# Does measuring help? Claude asked like a user vs the harness

Generated 2026-11-02T21:29 by `Benchmark-Harness/paper_table5/baseline.py` from `baseline/claude_opus_5.5_high_naive_response.txt` and the measured filter in [SCENARIOS.md](SCENARIOS.md).

A Claude chat was given only what a user would say (the phone's name, the model families and choices, and a plain-language wish with no limits, specs or sizes; prompt: `Benchmark-Harness/paper_table5/baseline/baseline_prompt_naive.md`) and asked to filter the pool and pick a configuration for the same 60 scenarios. Its answers are scored against the measured values and the scenarios' limits. With measurements the pick meets every limit by construction.

## Headline

| | Claude asked like a user | With the harness |
|---|--:|--:|
| Pick actually meets all four limits on the phone | 36 of 60 (60%) | 60 of 60 |
| Pick is the same configuration as the measured best | 14 of 60 (23%) | 60 of 60 |
| Pick has the same model and precision as the measured best | 19 of 60 (32%) | 60 of 60 |
| Pick is more capable than anything that actually fits (over-promised) | 21 of 60 | 0 |
| Pick fails with the right model and precision, on the wrong runtime or backend | 2 of 60 | 0 |
| Pick cannot run on the phone at all | 2 of 60 | 0 |
| Kept pool: share of predicted-kept configurations that really meet the limits (median precision) | 71% | 100% |
| Kept pool: share of really-passing configurations it kept (median recall) | 92% | 100% |
| Kept pool overlap (median Jaccard) | 0.59 | 1.00 |

## By tier

| Tier | Scenarios | Pick works | Same pick | Median precision | Median recall | Median Jaccard |
|---|--:|--:|--:|--:|--:|--:|
| Easy | 20 | 19 | 9 | 91% | 87% | 0.80 |
| Medium | 20 | 13 | 3 | 71% | 88% | 0.59 |
| Hard | 20 | 4 | 2 | 41% | 100% | 0.39 |

## By task

| Task | Scenarios | Pick works | Same pick | Median Jaccard |
|---|--:|--:|--:|--:|
| clinc150 | 3 | 0 | 0 | 0.22 |
| sms_spam | 6 | 3 | 1 | 0.52 |
| calendar_json | 4 | 2 | 2 | 0.56 |
| xlam_bfcl | 6 | 4 | 1 | 0.56 |
| ner_bc5cdr | 6 | 2 | 0 | 0.59 |
| goemotions | 8 | 6 | 3 | 0.74 |
| gec_bea19 | 8 | 6 | 2 | 0.73 |
| multiconer | 6 | 4 | 2 | 0.65 |
| dialogsum | 8 | 5 | 2 | 0.65 |
| topv2 | 5 | 4 | 1 | 0.50 |

## By phone

| Phone | Scenarios | Pick works | Same pick | Median Jaccard |
|---|--:|--:|--:|--:|
| Galaxy S23 | 14 | 8 | 4 | 0.59 |
| OnePlus 15 | 25 | 15 | 4 | 0.69 |
| OnePlus 8 Pro | 13 | 8 | 4 | 0.59 |
| Redmi 9A | 8 | 5 | 2 | 0.50 |

## Which limits it gets wrong

For configurations that both the measurements and Claude say run: how often its call on each limit matches the measured one.

| Limit | Agreement | Misses it predicted but did not happen | Misses that happened but it did not predict |
|---|--:|--:|--:|
| Peak memory | 80% | 110 | 682 |
| Prefill | 88% | 114 | 379 |
| Decode | 85% | 475 | 123 |
| Energy | 92% | 79 | 263 |

**Cannot run:** of 1,052 scenario-configurations that really cannot run, it flagged 586; it also flagged 730 that do run.

## Every scenario

| ID | Tier | Phone | Task | Deployment | Claude's pick | Works? | Measured best | Kept (measured / Claude / both) | Jaccard |
|---|---|---|---|---|---|---|---|--:|--:|
| [E01](SCENARIOS.md#e01) | Easy | Galaxy S23 | goemotions | Keyboard mood insights | Qwen3.5-4B Q4 MNN GPU | yes | Qwen3.5-4B Q4 MNN GPU | 68 / 78 / 65 | 0.80 |
| [E02](SCENARIOS.md#e02) | Easy | OnePlus 15 | sms_spam | Scam-check app | Qwen3.5-4B Q8 MNN CPU | yes | Qwen3.5-4B Q8 MNN CPU | 82 / 89 / 74 | 0.76 |
| [E03](SCENARIOS.md#e03) | Easy | OnePlus 8 Pro | gec_bea19 | English journal corrections | Qwen3.5-4B Q4 MNN CPU | yes | Qwen3.5-4B Q4 MNN CPU | 72 / 60 / 55 | 0.71 |
| [E04](SCENARIOS.md#e04) | Easy | Galaxy S23 | dialogsum | Overnight call summaries | Qwen3.5-4B Q4 MNN GPU | yes | Qwen3.5-4B Q4 MNN GPU | 68 / 78 / 65 | 0.80 |
| [E05](SCENARIOS.md#e05) | Easy | OnePlus 15 | calendar_json | Planner app | Qwen3.5-2B Q8 MNN CPU | yes | Qwen3.5-2B Q8 MNN CPU | 71 / 67 / 62 | 0.82 |
| [E06](SCENARIOS.md#e06) | Easy | OnePlus 15 | xlam_bfcl | Shortcuts app | Qwen3.5-4B Q4 MNN CPU | yes | Qwen3.5-4B Q8 MNN CPU | 83 / 75 / 70 | 0.80 |
| [E07](SCENARIOS.md#e07) | Easy | OnePlus 15 | ner_bc5cdr | Paper reader app | Qwen3.5-4B Q8 MNN CPU | **no** (E) | Qwen3.5-4B Q4 MNN CPU | 72 / 89 / 67 | 0.71 |
| [E08](SCENARIOS.md#e08) | Easy | OnePlus 15 | multiconer | Photo and notes library index | Qwen3.5-4B Q4 MNN GPU | yes | Qwen3.5-4B Q4 MNN GPU | 81 / 75 / 70 | 0.81 |
| [E09](SCENARIOS.md#e09) | Easy | OnePlus 15 | topv2 | Reminders and weather app | Qwen3.5-2B Q4 MNN CPU | yes | Qwen3.5-4B Q8 MNN CPU | 84 / 65 / 60 | 0.67 |
| [E10](SCENARIOS.md#e10) | Easy | OnePlus 8 Pro | goemotions | Keyboard mood insights | Qwen3.5-4B Q4 MNN CPU | yes | Qwen3.5-4B Q4 MNN CPU | 72 / 58 / 53 | 0.69 |
| [E11](SCENARIOS.md#e11) | Easy | Galaxy S23 | gec_bea19 | English journal corrections | Qwen3.5-4B Q4 MNN GPU | yes | Qwen3.5-4B Q4 MNN GPU | 68 / 78 / 65 | 0.80 |
| [E12](SCENARIOS.md#e12) | Easy | OnePlus 8 Pro | dialogsum | Overnight call summaries | Qwen3.5-4B Q4 MNN CPU | yes | Qwen3.5-4B Q4 MNN CPU | 69 / 58 / 53 | 0.72 |
| [E13](SCENARIOS.md#e13) | Easy | OnePlus 15 | sms_spam | First-run inbox scan | Qwen3.5-2B Q4 MNN GPU | yes | Qwen3.5-4B Q8 MNN CPU | 85 / 58 / 53 | 0.59 |
| [E14](SCENARIOS.md#e14) | Easy | OnePlus 15 | ner_bc5cdr | Paper-alert abstract index | Qwen3.5-4B Q8 MNN GPU | yes | Qwen3.5-4B Q8 MNN CPU | 87 / 92 / 80 | 0.81 |
| [E15](SCENARIOS.md#e15) | Easy | OnePlus 15 | goemotions | Journaling app mood tags | Qwen3.5-4B Q4 MNN GPU | yes | Qwen3.5-4B Q8 MNN CPU | 81 / 73 / 68 | 0.79 |
| [E16](SCENARIOS.md#e16) | Easy | OnePlus 15 | gec_bea19 | English-learning feedback | Qwen3.5-4B Q4 MNN CPU | yes | Qwen3.5-4B Q8 MNN CPU | 83 / 75 / 70 | 0.80 |
| [E17](SCENARIOS.md#e17) | Easy | OnePlus 15 | dialogsum | Meeting-notes app | Qwen3.5-4B Q4 MNN GPU | yes | Qwen3.5-4B Q8 MNN GPU | 65 / 79 / 57 | 0.66 |
| [E18](SCENARIOS.md#e18) | Easy | OnePlus 15 | gec_bea19 | Essay proofreading app | Qwen3.5-4B Q4 MNN CPU | yes | Qwen3.5-4B Q8 MNN CPU | 83 / 77 / 72 | 0.82 |
| [E19](SCENARIOS.md#e19) | Easy | OnePlus 15 | goemotions | Keyboard mood insights | Qwen3.5-4B Q8 MNN GPU | yes | Qwen3.5-4B Q8 MNN CPU | 87 / 92 / 80 | 0.81 |
| [E20](SCENARIOS.md#e20) | Easy | OnePlus 15 | dialogsum | Overnight call summaries | Qwen3.5-4B Q8 MNN GPU | yes | Qwen3.5-4B Q8 MNN CPU | 87 / 92 / 80 | 0.81 |
| [H01](SCENARIOS.md#h01) | Hard | Galaxy S23 | clinc150 | Voice-assistant intent router | Qwen3.5-0.8B Q8 MNN GPU | **no** (P) | Gemma3-270M F16 MNN CPU | 9 / 46 / 9 | 0.20 |
| [H02](SCENARIOS.md#h02) | Hard | OnePlus 15 | sms_spam | Messaging app spam check | Qwen3.5-2B Q4 MNN GPU | **no** (M) | SmolLM2-360M Q8 MNN CPU | 14 / 64 / 14 | 0.22 |
| [H03](SCENARIOS.md#h03) | Hard | OnePlus 8 Pro | calendar_json | Voice 'add to my calendar' | SmolLM2-360M Q4 MNN GPU | **no** (D) | SmolLM2-360M Q4_0 llama.cpp CPU | 11 / 12 / 8 | 0.53 |
| [H04](SCENARIOS.md#h04) | Hard | Redmi 9A | xlam_bfcl | Smartwatch actions relay | SmolLM2-135M Q8 MNN CPU | **no** (P) | SmolLM2-135M Q4 MNN CPU | 1 / 2 / 1 | 0.50 |
| [H05](SCENARIOS.md#h05) | Hard | Galaxy S23 | goemotions | Keyboard tone check | SmolLM2-360M Q4 MNN CPU | **no** (M) | Gemma3-270M Q4 MNN CPU | 5 / 16 / 5 | 0.31 |
| [H06](SCENARIOS.md#h06) | Hard | OnePlus 15 | gec_bea19 | English-learner keyboard | Qwen3-0.6B Q4 MNN GPU | **no** (M) | Gemma3-270M Q4 MNN CPU | 5 / 32 / 5 | 0.16 |
| [H07](SCENARIOS.md#h07) | Hard | OnePlus 8 Pro | multiconer | Long-press smart actions | Qwen3.5-0.8B Q4 MNN GPU | **no** (M) | SmolLM2-360M Q8 MNN CPU | 14 / 36 / 14 | 0.39 |
| [H08](SCENARIOS.md#h08) | Hard | Redmi 9A | topv2 | Reminders app quick add | Gemma3-270M Q4 MNN CPU | **no** (D) | SmolLM2-135M Q4 MNN CPU | 1 / 6 / 1 | 0.17 |
| [H09](SCENARIOS.md#h09) | Hard | Galaxy S23 | dialogsum | Dialer call summary | Qwen3.5-0.8B F16 MNN GPU | **no** (cannot run) | Qwen3.5-0.8B Q4 MNN GPU | 25 / 45 / 24 | 0.52 |
| [H10](SCENARIOS.md#h10) | Hard | OnePlus 8 Pro | ner_bc5cdr | Paper reader app | Qwen3.5-2B Q4 MNN CPU | **no** (E) | Qwen3.5-0.8B Q4 MNN GPU | 14 / 49 / 13 | 0.26 |
| [H11](SCENARIOS.md#h11) | Hard | OnePlus 15 | clinc150 | Banking app assistant | Qwen3.5-4B Q4 MNN GPU | **no** (M P) | Qwen3.5-0.8B Q4 MNN GPU | 17 / 79 / 17 | 0.22 |
| [H12](SCENARIOS.md#h12) | Hard | Redmi 9A | topv2 | Smartwatch command relay | SmolLM2-135M Q8 MNN CPU | yes | SmolLM2-135M Q8 MNN CPU | 2 / 4 / 2 | 0.50 |
| [H13](SCENARIOS.md#h13) | Hard | Galaxy S23 | calendar_json | Calendar quick add | Qwen3.5-0.8B Q8 MNN CPU | **no** (M) | Qwen3.5-0.8B Q4 MNN CPU | 23 / 47 / 23 | 0.49 |
| [H14](SCENARIOS.md#h14) | Hard | OnePlus 15 | dialogsum | Chat catch-up | Qwen3.5-2B F16 MNN GPU | **no** (cannot run) | Qwen3.5-0.8B Q8 MNN CPU | 27 / 69 / 27 | 0.39 |
| [H15](SCENARIOS.md#h15) | Hard | OnePlus 8 Pro | sms_spam | Messaging app spam check | Qwen3.5-0.8B Q4 MNN GPU | **no** (M) | SmolLM2-360M Q8 MNN CPU | 16 / 36 / 16 | 0.44 |
| [H16](SCENARIOS.md#h16) | Hard | Redmi 9A | gec_bea19 | English-learning feedback | SmolLM2-360M Q4 MNN CPU | **no** (P) | Gemma3-270M Q8 MNN CPU | 5 / 7 / 3 | 0.33 |
| [H17](SCENARIOS.md#h17) | Hard | Galaxy S23 | xlam_bfcl | Voice-assistant actions | Qwen3.5-0.8B Q4 MNN GPU | yes | Qwen3.5-2B Q4 MNN CPU | 31 / 39 / 22 | 0.46 |
| [H18](SCENARIOS.md#h18) | Hard | OnePlus 15 | goemotions | Keyboard tone check | Qwen3-0.6B Q4 MNN CPU | **no** (M) | Gemma3-270M Q4 MNN CPU | 5 / 32 / 5 | 0.16 |
| [H19](SCENARIOS.md#h19) | Hard | OnePlus 8 Pro | ner_bc5cdr | Reference-manager highlight tags | Qwen3.5-0.8B Q4 MNN CPU | yes | Qwen3.5-0.8B Q8 MNN CPU | 23 / 34 / 21 | 0.58 |
| [H20](SCENARIOS.md#h20) | Hard | Redmi 9A | multiconer | Long-press smart actions | SmolLM2-135M Q8 MNN CPU | yes | SmolLM2-135M Q8 MNN CPU | 2 / 4 / 2 | 0.50 |
| [M01](SCENARIOS.md#m01) | Medium | OnePlus 15 | clinc150 | Offline assistant app | Qwen3.5-2B Q4 MNN CPU | **no** (P) | Qwen3.5-2B Q8_0 llama.cpp GPU | 39 / 63 / 34 | 0.50 |
| [M02](SCENARIOS.md#m02) | Medium | OnePlus 8 Pro | goemotions | Comment tone check | Qwen3.5-0.8B Q8 MNN CPU | yes | Qwen3.5-0.8B Q8 MNN CPU | 32 / 37 / 31 | 0.82 |
| [M03](SCENARIOS.md#m03) | Medium | Galaxy S23 | sms_spam | Scam-check app | Qwen3.5-4B Q4 MNN GPU | **no** (M) | Qwen3.5-4B Q4 MNN CPU | 54 / 78 / 51 | 0.63 |
| [M04](SCENARIOS.md#m04) | Medium | Redmi 9A | gec_bea19 | English journal corrections | SmolLM2-360M Q8 MNN CPU | yes | Qwen3.5-2B Q4 MNN CPU | 28 / 14 / 14 | 0.50 |
| [M05](SCENARIOS.md#m05) | Medium | OnePlus 15 | xlam_bfcl | Voice-assistant actions | Qwen3.5-2B Q4 MNN GPU | yes | Qwen3.5-2B Q4 MNN GPU | 43 / 53 / 42 | 0.78 |
| [M06](SCENARIOS.md#m06) | Medium | Galaxy S23 | calendar_json | Planner app | Qwen3.5-2B Q4 MNN CPU | yes | Qwen3.5-2B Q4 MNN CPU | 35 / 54 / 33 | 0.59 |
| [M07](SCENARIOS.md#m07) | Medium | OnePlus 8 Pro | ner_bc5cdr | Paper-alert abstract index | Qwen3.5-4B Q4 MNN CPU | **no** (E) | Qwen3.5-2B Q4 MNN GPU | 42 / 58 / 37 | 0.59 |
| [M08](SCENARIOS.md#m08) | Medium | Redmi 9A | dialogsum | Overnight call summaries | SmolLM2-360M Q4 MNN CPU | yes | Qwen3.5-0.8B Q8 MNN CPU | 17 / 12 / 10 | 0.53 |
| [M09](SCENARIOS.md#m09) | Medium | OnePlus 15 | multiconer | Search query understanding | Qwen3.5-0.8B Q4 MNN CPU | yes | Qwen3.5-0.8B Q8 MNN CPU | 32 / 39 / 29 | 0.69 |
| [M10](SCENARIOS.md#m10) | Medium | Galaxy S23 | topv2 | Reminders and weather app | Qwen3.5-2B Q4 MNN CPU | yes | Qwen3.5-4B Q4 MNN CPU | 49 / 54 / 38 | 0.58 |
| [M11](SCENARIOS.md#m11) | Medium | OnePlus 8 Pro | gec_bea19 | Email 'fix grammar' button | Qwen3.5-0.8B Q4 MNN CPU | yes | Qwen3.5-0.8B Q8 MNN CPU | 34 / 34 / 29 | 0.74 |
| [M12](SCENARIOS.md#m12) | Medium | Redmi 9A | goemotions | Keyboard mood insights | SmolLM2-360M Q4 MNN CPU | yes | Qwen3.5-2B Q4 MNN CPU | 26 / 12 / 11 | 0.41 |
| [M13](SCENARIOS.md#m13) | Medium | OnePlus 15 | xlam_bfcl | Smart-home app commands | Qwen3.5-4B Q4 MNN CPU | **no** (M P) | Qwen3.5-0.8B Q8 MNN CPU | 32 / 79 / 32 | 0.41 |
| [M14](SCENARIOS.md#m14) | Medium | Galaxy S23 | sms_spam | First-run inbox scan | Qwen3.5-0.8B Q4 MNN GPU | yes | Qwen3.5-2B Q8 MNN GPU | 50 / 30 / 24 | 0.43 |
| [M15](SCENARIOS.md#m15) | Medium | OnePlus 8 Pro | multiconer | Photo and notes library index | Qwen3.5-0.8B Q4 MNN GPU | yes | Qwen3.5-0.8B Q8 MNN GPU | 32 / 31 / 28 | 0.80 |
| [M16](SCENARIOS.md#m16) | Medium | OnePlus 15 | ner_bc5cdr | Reference-manager highlight tags | Qwen3.5-4B Q4 MNN CPU | **no** (D M P) | Qwen3.5-0.8B Q8 MNN CPU | 32 / 75 / 32 | 0.43 |
| [M17](SCENARIOS.md#m17) | Medium | Galaxy S23 | dialogsum | Meeting-notes app | Qwen3.5-2B Q8 MNN GPU | **no** (M) | Qwen3.5-2B Q4 MNN GPU | 39 / 61 / 39 | 0.64 |
| [M18](SCENARIOS.md#m18) | Medium | OnePlus 8 Pro | topv2 | Reminders and weather app | Qwen3.5-0.8B Q4 MNN CPU | yes | Qwen3.5-2B Q8 MNN CPU | 42 / 29 / 21 | 0.42 |
| [M19](SCENARIOS.md#m19) | Medium | OnePlus 15 | multiconer | Read-later entity tags | Qwen3.5-4B Q8 MNN CPU | **no** (E) | Qwen3.5-2B Q4 MNN GPU | 60 / 89 / 56 | 0.60 |
| [M20](SCENARIOS.md#m20) | Medium | Galaxy S23 | xlam_bfcl | Shortcuts app | Qwen3.5-2B Q4 MNN GPU | yes | Qwen3.5-4B Q4 MNN CPU | 48 / 60 / 41 | 0.61 |

Works? lists the limits the pick really misses (M memory, P prefill, D decode, E energy). Scenario IDs here are the SCENARIOS.md IDs; the prompt used shuffled IDs S01-S60 (`baseline/scenario_ids.json`).

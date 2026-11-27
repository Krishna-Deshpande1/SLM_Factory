# Requirement-filter test: 60 scenarios from the ten SLM Factory tasks

Generated 2026-11-02T21:26 by `Benchmark-Harness/paper_table5/scenarios_md.py` from the measured values in [RESULTS.md](RESULTS.md). Every configuration's verdict, with values, is in `Benchmark-Harness/paper_table5/results/scenarios.csv`.

## The test

A scenario is a use case on a target phone. The use case sets a limit on each of the four measured fields; the algorithm then works through the phone's pool (9 models × Q4/Q8/F16 × llama.cpp/MNN × CPU/GPU):

1. **Drop configurations that cannot run on the phone** (too big for its RAM, fails to load, crashes, no GPU build).
2. **Drop every configuration whose measured value misses any limit:** peak memory above the budget, prefill or decode below the minimum, energy per request above the budget. A configuration with no energy reading cannot be shown to meet an energy limit, so it is dropped too (only on the OnePlus 8 Pro, 5 llama.cpp GPU rows).
3. **Pick the most capable survivor:** the largest model (parameters), then the highest precision (F16 > 8-bit > 4-bit); between runtimes and backends for that model and precision, the fastest decode, then the lowest energy.

**Difficulty** uses the REQUIREMENTS.md cut-offs on the share of the phone's *whole* pool that survives, counting the configurations that cannot run on it as filtered out: easy ≥ 60%, medium 30-60%, hard < 30%. The pool is 104 configurations on the flagships and 52 on the CPU-only Redmi 9A. Because configurations that cannot run count against the share, a phone that runs few of them cannot have easy scenarios: the Galaxy S23 runs 82 of 104 and the OnePlus 8 Pro 79, so an easy scenario there would have to keep 77-80% of what runs.

## The ten tasks

Every scenario deploys one of the ten tasks the SLM Factory trains students for (SLM Factory RESULTS.md, Part I), with the task's own request: its real prompt (SLM Factory `eval/scorers`) and chat template around an input of the task's median length (RESULTS.md IV.3), counted with the Qwen3 and Qwen3.5 tokenizers (they agree within 1-3%), and a typical answer.

**The fixed part of the prompt is cached.** Every task's prompt starts with fixed text (instructions, label lists, tool schemas) and puts the input after it. A deployed app computes that prefix once and keeps its KV cache, so a request only prefills the input, any fixed text after it and the chat-template tail. Intent routing is the exception that matters: its prompt repeats all 151 intent names after the request, so about 500 tokens are new on every request.

**Inputs stay the size the model was trained on.** Text longer than that (an abstract, an essay, an article, a journal entry) is sent sentence by sentence, as several requests.

| Task | Benchmark | What the deployed model does | Cached prefix (tokens) | Prefilled per request | Answer | Request | Factory's most accurate student (RESULTS.md I.1) |
|---|---|---|--:|--:|--:|---|---|
| clinc150 | CLINC150 | classify a user's request to an assistant into one of a large fixed set of intents (banking, travel, home, small talk, ...) or out-of-scope | 540 | 515 | 4 | the prompt lists every intent name before the request and again after it, so about 500 tokens follow the request and cannot be cached; the answer is one intent name | 0.9372 macro-F1, Qwen3-4B-Instruct-2507 Q8_0 |
| sms_spam | SMS Spam | label a text message as spam or not | 67 | 42 | 2 | one text message; the answer is one label | 0.9609 minority-class F1, Qwen3-1.7B Q4_K_M |
| calendar_json | Calendar NL→JSON | turn a user's scheduling request ("lunch with Sam Friday at 1") into one create-event API call in JSON, with dates resolved against the current date | 370 | 40 | 85 | the API schema and rules are fixed; the request is the current date plus one sentence; the answer is one JSON call | 0.8112 argument match, Qwen3.5-0.8B Q4_K_M |
| xlam_bfcl | Function calling (xLAM/BFCL) | turn a user's request into JSON calls to the app's declared functions (name and arguments) | 310 | 35 | 35 | the app's function schemas are fixed (about 300 tokens for three functions); the request is one sentence; the answer is usually one call | 0.8520 argument match, Qwen3.5-4B Q4_K_M |
| ner_bc5cdr | Biomedical NER (BC5CDR) | find the chemical/drug and disease mentions in one sentence of biomedical text | 40 | 32 | 45 | one sentence; longer text is sent sentence by sentence; the answer is a JSON span list | 0.8301 span F1, Qwen3.5-0.8B Q4_K_M |
| goemotions | GoEmotions | tag the emotions a short message expresses, from a fixed list of emotions (one or more) | 85 | 57 | 5 | one short message plus a fixed reply rule after it; longer text is sent sentence by sentence; the answer is one to three labels | 0.5979 Ekman macro-F1, Qwen3-4B-Instruct-2507 Q8_0 |
| gec_bea19 | Grammar correction (BEA-2019) | rewrite one English sentence with its grammatical errors fixed | 58 | 24 | 20 | one sentence; longer text is sent sentence by sentence; the answer is the corrected sentence | 0.5647 ERRANT F0.5, Qwen3-4B-Instruct-2507 Q8_0 |
| multiconer | Fine-grained NER (MultiCoNER II) | tag the named entities in a short query or sentence with about 30 fine-grained types (artist, software, food, medication, ...) | 153 | 22 | 35 | one query or short sentence; longer text is sent sentence by sentence; the answer is a JSON span list | 0.6532 micro-F1, Qwen3-4B-Instruct-2507 Q8_0 |
| dialogsum | DialogSum | summarize a short conversation between two or more people in one to three sentences | 30 | 175 | 40 | one conversation of about 10 turns; the answer is a short summary, shown as it streams | 0.4817 ROUGE-L, Qwen3-4B-Instruct-2507 Q8_0 |
| topv2 | TOPv2 (reminder, weather) | parse a reminder or weather command into a nested intent and slot tree | 876 | 17 | 40 | the intent and slot lists and the grammar are fixed (about 880 tokens); the command is a few words; the answer is a bracketed parse | 0.5990 exact match, Qwen3-4B-Instruct-2507 Q8_0 |

## How the limits are set

Each task gets three to five deployments that a phone user would actually use. Every deployment of the same kind gets the same memory budget and latency, so the limits are not tuned per scenario; only the request count and the battery share differ. The limits come from the deployment, not from the measurements; the tier is whatever the measurements then give.

| Kind | Peak memory ≤ | First token within | Whole answer within | Why |
|---|--:|--:|--:|---|
| keyboard (input method) | 300 MB | 0.3 s | 1 s | stays resident all day next to every app; a suggestion must appear within ~1 s |
| system voice assistant | 1,536 MB | 0.5 s | 2 s | a privileged system app at foreground priority while invoked; the reply should come within ~2 s of the user finishing |
| feature inside an app | 1,024 MB | 0.5 s | 3 s | shares the app's memory; the user tapped or typed and waits up to ~3 s |
| background service | 512 MB | 1 s | 5 s | runs while other apps are in the foreground; nobody is watching, a few seconds is fine |
| dedicated app | 40% of RAM | 1 s | 5 s | the foreground app the user opened for this; a wait of up to ~5 s is accepted |
| overnight job | 50% of RAM | half the window | 6 h ÷ requests, ≤ 60 s | on the charger with nothing else running; all requests must finish within a 6-hour night |

- **Peak memory**: a fixed MB budget is capped at 25% of the phone's RAM, which matters only on the 4 GB Redmi 9A. A configuration's peak is its measured peak (at a 512-token context) plus the KV cache of the tokens a request holds beyond 512: cached prefix + prefilled + answer, which exceeds 512 only for intent routing (~1,060) and reminder parsing (~930). The KV cache per token comes from each model's architecture (F16 keys and values; Qwen3.5 caches only its full-attention layers, 1 in 4), so it adds at most ~80 MB (Qwen3-4B).
- **Prefill** ≥ tokens prefilled per request ÷ the first-token time.
- **Decode**: an answer that is only usable complete (a label, JSON, a parse, a corrected sentence) must be done in time, so decode ≥ answer tokens ÷ (whole-answer time − first-token time). A summary the user reads as it streams needs decode ≥ 5 tokens/s (silent reading, ~4 words/s).
- **Overnight**: all of a night's requests must finish in 6 hours, so each gets 6 h ÷ requests per night (at most a minute), half of it for the first token. 5,000 messages get 4.3 s each.
- **Energy per request** = the deployment's battery budget ÷ its requests per day, using each phone's battery (Galaxy S23 3,900 mAh ≈ 15.0 Wh, OnePlus 15 7,300 mAh ≈ 28.1 Wh, OnePlus 8 Pro 4,510 mAh ≈ 17.4 Wh, Redmi 9A 5,000 mAh ≈ 19.3 Wh). A configuration's request energy is prefilled tokens × its prefill mJ/token + answer tokens × its decode mJ/token. An overnight job may use up to 25% of a full charge, so the phone still finishes charging by morning and does not heat up while it charges.

| Task | Deployment | Kind | What it does | Requests | Energy budget | Prefill ≥ | Decode ≥ | Why |
|---|---|---|---|--:|---|--:|--:|---|
| clinc150 | Voice-assistant intent router | system voice assistant | route each spoken request to the skill that handles it | 20 a day | ≤ 1% of a charge | 1,030 tokens/s | 3 tokens/s | every voice request goes through it |
| clinc150 | Banking app assistant | feature inside an app | route a typed question in a bank's assistant chat to the right flow; non-banking intents are answered as out-of-scope | 1 a day | ≤ 0.5% of a charge | 1,030 tokens/s | 2 tokens/s | an occasional question |
| clinc150 | Offline assistant app | dedicated app | a private assistant app that routes typed requests on the device | 30 a day | ≤ 1% of a charge | 515 tokens/s | 1 tokens/s | the user's main assistant |
| sms_spam | Messaging app spam check | background service | the default messaging app checks each incoming text before notifying | 50 a day | ≤ 0.5% of a charge | 42 tokens/s | 1 tokens/s | dozens of texts a day; a filter must be nearly free |
| sms_spam | Scam-check app | dedicated app | paste a suspicious message into a scam-checker app | 5 a day | ≤ 0.5% of a charge | 42 tokens/s | 1 tokens/s | used only when a message looks suspicious |
| sms_spam | First-run inbox scan | overnight job | after install, check the whole SMS history (5,000 messages) overnight | 5,000 a night | ≤ 25% of a charge | 19.4 tokens/s | 1 tokens/s | a one-time backlog |
| calendar_json | Voice 'add to my calendar' | system voice assistant | create an event from a spoken request | 3 a day | ≤ 0.5% of a charge | 80 tokens/s | 57 tokens/s | a few events a day |
| calendar_json | Calendar quick add | feature inside an app | type an event in plain language in the calendar app | 5 a day | ≤ 0.5% of a charge | 80 tokens/s | 34 tokens/s | a few events a day |
| calendar_json | Smartwatch event dictation | background service | events dictated on a paired watch, parsed on the phone | 5 a day | ≤ 0.5% of a charge | 40 tokens/s | 22 tokens/s | the watch shows a spinner while the phone works |
| calendar_json | Planner app | dedicated app | a planning assistant app that turns typed requests into events | 10 a day | ≤ 1% of a charge | 40 tokens/s | 22 tokens/s | the user plans the week in one sitting |
| xlam_bfcl | Voice-assistant actions | system voice assistant | turn a spoken request into a call to one of the assistant's phone actions (send a message, set an alarm, get the weather) | 20 a day | ≤ 1% of a charge | 70 tokens/s | 24 tokens/s | a couple of dozen commands a day |
| xlam_bfcl | Smart-home app commands | feature inside an app | "turn off the kitchen lights" typed in a smart-home app, turned into a device call | 20 a day | ≤ 0.5% of a charge | 70 tokens/s | 14 tokens/s | a few commands each morning and evening |
| xlam_bfcl | Smartwatch actions relay | background service | requests spoken to a paired watch, turned into calls on the phone | 20 a day | ≤ 0.5% of a charge | 35 tokens/s | 9 tokens/s | the watch shows a spinner while the phone works |
| xlam_bfcl | Shortcuts app | dedicated app | an on-device shortcuts app that turns a typed request into an action call | 20 a day | ≤ 1% of a charge | 35 tokens/s | 9 tokens/s | used for quick actions through the day |
| ner_bc5cdr | Paper reader app | dedicated app | highlight drug and disease names in abstracts, sentence by sentence, as the user reads | 200 a day | ≤ 2% of a charge | 32 tokens/s | 12 tokens/s | 20 abstracts of ~10 sentences a day |
| ner_bc5cdr | Reference-manager highlight tags | feature inside an app | tag the drugs and diseases in a sentence the user highlights in a reference-manager app | 20 a day | ≤ 0.5% of a charge | 64 tokens/s | 18 tokens/s | a couple of dozen highlights a day |
| ner_bc5cdr | Paper-alert abstract index | overnight job | index the abstracts of the day's saved and alerted papers for search, sentence by sentence | 1,000 a night | ≤ 25% of a charge | 2.96 tokens/s | 5 tokens/s | ~100 abstracts of ~10 sentences |
| goemotions | Keyboard tone check | keyboard (input method) | show the tone of a message before it is sent | 100 a day | ≤ 1% of a charge | 190 tokens/s | 8 tokens/s | checks every message the user writes |
| goemotions | Comment tone check | feature inside an app | warn before posting a comment that reads as angry, in a social app | 10 a day | ≤ 0.5% of a charge | 114 tokens/s | 2 tokens/s | a check on the post button |
| goemotions | Journaling app mood tags | dedicated app | tag the emotions in each sentence of a journal entry after it is saved | 20 a day | ≤ 0.5% of a charge | 57 tokens/s | 2 tokens/s | one entry of ~20 sentences a day |
| goemotions | Keyboard mood insights | overnight job | an opt-in keyboard feature: tag the messages the user typed that day, for a mood summary in the morning | 100 a night | ≤ 25% of a charge | 1.9 tokens/s | 1 tokens/s | the day's typed messages |
| gec_bea19 | English-learner keyboard | keyboard (input method) | a keyboard for English learners that suggests a correction when a sentence is finished | 200 a day | ≤ 1% of a charge | 80 tokens/s | 29 tokens/s | checks every sentence the user types |
| gec_bea19 | Email 'fix grammar' button | feature inside an app | correct a sentence in an email being written | 10 a day | ≤ 0.5% of a charge | 48 tokens/s | 8 tokens/s | used on the emails that matter |
| gec_bea19 | English-learning feedback | dedicated app | correct a learner's English practice sentence in a language-learning app | 50 a day | ≤ 1% of a charge | 24 tokens/s | 5 tokens/s | a practice session of ~50 sentences a day |
| gec_bea19 | Essay proofreading app | dedicated app | proofread an English essay in a writing app, sentence by sentence, corrections filling a review list | 30 a day | ≤ 1% of a charge | 24 tokens/s | 5 tokens/s | one essay of ~30 sentences a day |
| gec_bea19 | English journal corrections | overnight job | correct the day's English journal entries of a learner, ready in the morning | 60 a night | ≤ 25% of a charge | 0.8 tokens/s | 1 tokens/s | a few entries of ~20 sentences |
| multiconer | Search query understanding | feature inside an app | find the people, titles and products in a query typed into a search app | 50 a day | ≤ 0.5% of a charge | 44 tokens/s | 14 tokens/s | dozens of searches a day |
| multiconer | Long-press smart actions | background service | a system feature: find the entities in text the user long-presses on screen, to offer actions | 20 a day | ≤ 0.5% of a charge | 22 tokens/s | 9 tokens/s | a few dozen selections a day |
| multiconer | Read-later entity tags | dedicated app | tag people, places and products in a saved article, sentence by sentence | 200 a day | ≤ 1% of a charge | 22 tokens/s | 9 tokens/s | five articles of ~40 sentences a day |
| multiconer | Photo and notes library index | overnight job | after install, tag the entities in the existing photo captions and notes (2,000 items) | 2,000 a night | ≤ 25% of a charge | 4.07 tokens/s | 7 tokens/s | a one-time backlog |
| dialogsum | Dialer call summary | feature inside an app | the phone's built-in dialer summarizes a short recorded call (from its transcript) | 3 a day | ≤ 0.5% of a charge | 350 tokens/s | 5 tokens/s | the user opens the summary after the call and reads it as it streams |
| dialogsum | Chat catch-up | feature inside an app | summarize the last ~10 unread messages of a one-to-one conversation when it is opened | 10 a day | ≤ 0.5% of a charge | 350 tokens/s | 5 tokens/s | the user reads the summary as it streams |
| dialogsum | Meeting-notes app | dedicated app | summarize a short recorded conversation (from its transcript) in a notes app | 5 a day | ≤ 0.5% of a charge | 175 tokens/s | 5 tokens/s | the user taps summarize and reads as it streams |
| dialogsum | Overnight call summaries | overnight job | the built-in dialer summarizes the day's recorded calls overnight | 10 a night | ≤ 25% of a charge | 5.83 tokens/s | 2 tokens/s | read in the morning |
| topv2 | Voice reminders and weather | system voice assistant | parse a spoken reminder or weather command | 10 a day | ≤ 0.5% of a charge | 34 tokens/s | 27 tokens/s | about ten commands a day |
| topv2 | Reminders app quick add | feature inside an app | parse a typed reminder in the reminders app | 10 a day | ≤ 0.5% of a charge | 34 tokens/s | 16 tokens/s | a few reminders a day |
| topv2 | Smartwatch command relay | background service | parse reminder and weather commands relayed from a paired watch | 30 a day | ≤ 1% of a charge | 17 tokens/s | 10 tokens/s | the watch shows a spinner while the phone works |
| topv2 | Reminders and weather app | dedicated app | an assistant app for reminders and weather that parses requests on the device | 20 a day | ≤ 1% of a charge | 17 tokens/s | 10 tokens/s | the user's main way of setting reminders |

**Assumptions and caveats.**

- **Request size versus the measurement.** Values come from a 256-token prompt and a 256-token answer, run from an empty context. Here a request prefills 17-515 tokens and answers 2-85, on top of a cached prefix of up to ~880 tokens. Attention over the longer context makes prefill and decode somewhat slower. Very short prefills run below the measured tokens/s, most of all on the GPU, where a 256-token batch fills the hardware and a 20-token one does not, and each call has a fixed overhead the throughput numbers do not include. So interactive scenarios with short requests are optimistic, GPU ones most. Re-measuring at the task sizes (e.g. `llama-bench -p 32 -n 40 -d 880`) would remove this.
- **Cached prefix.** llama.cpp can keep a prefix's KV cache and drop everything after it, or save and restore the state. For Qwen3.5, whose linear-attention layers cannot be cut back, the state has to be saved after the prefix and restored. We assume MNN can do the same with the pinned builds; if it cannot, its rows would have to prefill prefix + request. The prefix's one-time prefill is not counted.
- **Resident model.** Every deployment assumes the model stays loaded. Loading it (seconds, and energy) is not counted, which matters most for keyboards and background services.
- **Transcription.** The conversation summaries start from a transcript; speech recognition is not counted.
- **Energy** is whole-phone energy net of idle, so it excludes the screen.

## Which scenarios

All 38 use cases were run on all four phones (152 combinations). Tiers that came out:

| Phone | Easy | Medium | Hard | Hard with no survivor |
|---|--:|--:|--:|--:|
| Galaxy S23 | 3 | 11 | 24 | 0 |
| OnePlus 15 | 15 | 8 | 15 | 0 |
| OnePlus 8 Pro | 3 | 12 | 23 | 2 |
| Redmi 9A | 0 | 3 | 35 | 21 |

From these, 20 per tier were chosen, spreading them across tasks, phones and deployments, and only combinations where at least one configuration survives (a scenario with no survivor has no answer to check). All ten tasks are used, but none appears as clinc150 in easy: none of its deployments lands in that tier on any phone. Easy scenarios by phone: OnePlus 15 14, Galaxy S23 3, OnePlus 8 Pro 3. Easy is rare away from the OnePlus 15, which runs 93 of 104 configurations and has 16 GB of RAM: elsewhere only overnight jobs keep 60% of the pool. The most any deployment keeps on each of the other phones: Galaxy S23 68 of 104, OnePlus 8 Pro 72 of 104, Redmi 9A 28 of 52.

## Results

| ID | Task | Phone | Deployment | Limits (memory / prefill / decode / energy) | Kept | Pick (model, precision, runtime, backend) | Pick's values (memory, prefill / decode, energy) | Most accurate student fits? |
|---|---|---|---|---|--:|---|---|---|
| [E01](#e01) | goemotions | Galaxy S23 | Keyboard mood insights | ≤ 3,500 MB / ≥ 1.9 / ≥ 1 tokens/s / ≤ 135 J | 68 of 104 (65%) | **Qwen3.5-4B Q4** MNN GPU | 3,033 MB, 115 / 15.3 tokens/s, 5.09 J | **no** |
| [E02](#e02) | sms_spam | OnePlus 15 | Scam-check app | ≤ 6,000 MB / ≥ 42 / ≥ 1 tokens/s / ≤ 101 J | 82 of 104 (79%) | **Qwen3.5-4B Q8** MNN CPU | 5,355 MB, 67.6 / 14.2 tokens/s, 3.54 J | yes |
| [E03](#e03) | gec_bea19 | OnePlus 8 Pro | English journal corrections | ≤ 5,800 MB / ≥ 0.8 / ≥ 1 tokens/s / ≤ 261 J | 72 of 104 (69%) | **Qwen3.5-4B Q4** MNN CPU | 2,875 MB, 29.6 / 9.25 tokens/s, 17.9 J | yes |
| [E04](#e04) | dialogsum | Galaxy S23 | Overnight call summaries | ≤ 3,500 MB / ≥ 5.83 / ≥ 2 tokens/s / ≤ 1,350 J | 68 of 104 (65%) | **Qwen3.5-4B Q4** MNN GPU | 3,033 MB, 115 / 15.3 tokens/s, 29.5 J | **no** |
| [E05](#e05) | calendar_json | OnePlus 15 | Planner app | ≤ 6,000 MB / ≥ 40 / ≥ 22 tokens/s / ≤ 101 J | 71 of 104 (68%) | **Qwen3.5-2B Q8** MNN CPU | 2,206 MB, 169 / 31.4 tokens/s, 12.8 J | yes |
| [E06](#e06) | xlam_bfcl | OnePlus 15 | Shortcuts app | ≤ 6,000 MB / ≥ 35 / ≥ 9 tokens/s / ≤ 50.6 J | 83 of 104 (80%) | **Qwen3.5-4B Q8** MNN CPU | 5,355 MB, 67.6 / 14.2 tokens/s, 13.9 J | yes |
| [E07](#e07) | ner_bc5cdr | OnePlus 15 | Paper reader app | ≤ 6,000 MB / ≥ 32 / ≥ 12 tokens/s / ≤ 10.1 J | 72 of 104 (69%) | **Qwen3.5-4B Q4** MNN CPU | 2,609 MB, 62.5 / 16.9 tokens/s, 9.68 J | yes |
| [E08](#e08) | multiconer | OnePlus 15 | Photo and notes library index | ≤ 7,600 MB / ≥ 4.07 / ≥ 7 tokens/s / ≤ 12.6 J | 81 of 104 (78%) | **Qwen3.5-4B Q4** MNN GPU | 3,040 MB, 275 / 21.7 tokens/s, 8.42 J | **no** |
| [E09](#e09) | topv2 | OnePlus 15 | Reminders and weather app | ≤ 6,000 MB / ≥ 17 / ≥ 10 tokens/s / ≤ 50.6 J | 84 of 104 (81%) | **Qwen3.5-4B Q8** MNN CPU | 5,368 MB, 67.6 / 14.2 tokens/s, 14.3 J | yes |
| [E10](#e10) | goemotions | OnePlus 8 Pro | Keyboard mood insights | ≤ 5,800 MB / ≥ 1.9 / ≥ 1 tokens/s / ≤ 157 J | 72 of 104 (69%) | **Qwen3.5-4B Q4** MNN CPU | 2,875 MB, 29.6 / 9.25 tokens/s, 12.1 J | yes |
| [E11](#e11) | gec_bea19 | Galaxy S23 | English journal corrections | ≤ 3,500 MB / ≥ 0.8 / ≥ 1 tokens/s / ≤ 225 J | 68 of 104 (65%) | **Qwen3.5-4B Q4** MNN GPU | 3,033 MB, 115 / 15.3 tokens/s, 12.2 J | **no** |
| [E12](#e12) | dialogsum | OnePlus 8 Pro | Overnight call summaries | ≤ 5,800 MB / ≥ 5.83 / ≥ 2 tokens/s / ≤ 1,566 J | 69 of 104 (66%) | **Qwen3.5-4B Q4** MNN CPU | 2,875 MB, 29.6 / 9.25 tokens/s, 54.8 J | yes |
| [E13](#e13) | sms_spam | OnePlus 15 | First-run inbox scan | ≤ 7,600 MB / ≥ 19.4 / ≥ 1 tokens/s / ≤ 5.06 J | 85 of 104 (82%) | **Qwen3.5-4B Q8** MNN CPU | 5,355 MB, 67.6 / 14.2 tokens/s, 3.54 J | yes |
| [E14](#e14) | ner_bc5cdr | OnePlus 15 | Paper-alert abstract index | ≤ 7,600 MB / ≥ 2.96 / ≥ 5 tokens/s / ≤ 25.3 J | 87 of 104 (84%) | **Qwen3.5-4B Q8** MNN CPU | 5,355 MB, 67.6 / 14.2 tokens/s, 17 J | yes |
| [E15](#e15) | goemotions | OnePlus 15 | Journaling app mood tags | ≤ 6,000 MB / ≥ 57 / ≥ 2 tokens/s / ≤ 25.3 J | 81 of 104 (78%) | **Qwen3.5-4B Q8** MNN CPU | 5,355 MB, 67.6 / 14.2 tokens/s, 5.55 J | yes |
| [E16](#e16) | gec_bea19 | OnePlus 15 | English-learning feedback | ≤ 6,000 MB / ≥ 24 / ≥ 5 tokens/s / ≤ 20.2 J | 83 of 104 (80%) | **Qwen3.5-4B Q8** MNN CPU | 5,355 MB, 67.6 / 14.2 tokens/s, 8.21 J | yes |
| [E17](#e17) | dialogsum | OnePlus 15 | Meeting-notes app | ≤ 6,000 MB / ≥ 175 / ≥ 5 tokens/s / ≤ 101 J | 65 of 104 (62%) | **Qwen3.5-4B Q8** MNN GPU | 5,586 MB, 204 / 13.4 tokens/s, 21 J | yes |
| [E18](#e18) | gec_bea19 | OnePlus 15 | Essay proofreading app | ≤ 6,000 MB / ≥ 24 / ≥ 5 tokens/s / ≤ 33.7 J | 83 of 104 (80%) | **Qwen3.5-4B Q8** MNN CPU | 5,355 MB, 67.6 / 14.2 tokens/s, 8.21 J | yes |
| [E19](#e19) | goemotions | OnePlus 15 | Keyboard mood insights | ≤ 7,600 MB / ≥ 1.9 / ≥ 1 tokens/s / ≤ 253 J | 87 of 104 (84%) | **Qwen3.5-4B Q8** MNN CPU | 5,355 MB, 67.6 / 14.2 tokens/s, 5.55 J | yes |
| [E20](#e20) | dialogsum | OnePlus 15 | Overnight call summaries | ≤ 7,600 MB / ≥ 5.83 / ≥ 2 tokens/s / ≤ 2,529 J | 87 of 104 (84%) | **Qwen3.5-4B Q8** MNN CPU | 5,355 MB, 67.6 / 14.2 tokens/s, 25.1 J | yes |
| [M01](#m01) | clinc150 | OnePlus 15 | Offline assistant app | ≤ 6,000 MB / ≥ 515 / ≥ 1 tokens/s / ≤ 33.7 J | 39 of 104 (38%) | **Qwen3.5-2B Q8_0** llama.cpp GPU | 4,163 MB, 551 / 27.6 tokens/s, 5.11 J | **no** |
| [M02](#m02) | goemotions | OnePlus 8 Pro | Comment tone check | ≤ 1,024 MB / ≥ 114 / ≥ 2 tokens/s / ≤ 31.3 J | 32 of 104 (31%) | **Qwen3.5-0.8B Q8** MNN CPU | 926 MB, 182 / 26 tokens/s, 2.87 J | **no** |
| [M03](#m03) | sms_spam | Galaxy S23 | Scam-check app | ≤ 2,800 MB / ≥ 42 / ≥ 1 tokens/s / ≤ 54 J | 54 of 104 (52%) | **Qwen3.5-4B Q4** MNN CPU | 2,609 MB, 49.9 / 14.6 tokens/s, 5.97 J | yes |
| [M04](#m04) | gec_bea19 | Redmi 9A | English journal corrections | ≤ 1,900 MB / ≥ 0.8 / ≥ 1 tokens/s / ≤ 290 J | 28 of 52 (54%) | **Qwen3.5-2B Q4** MNN CPU | 1,663 MB, 4.58 / 3.25 tokens/s, 15.4 J | **no** |
| [M05](#m05) | xlam_bfcl | OnePlus 15 | Voice-assistant actions | ≤ 1,536 MB / ≥ 70 / ≥ 24 tokens/s / ≤ 50.6 J | 43 of 104 (41%) | **Qwen3.5-2B Q4** MNN GPU | 1,470 MB, 669 / 43.2 tokens/s, 3.71 J | **no** |
| [M06](#m06) | calendar_json | Galaxy S23 | Planner app | ≤ 2,800 MB / ≥ 40 / ≥ 22 tokens/s / ≤ 54 J | 35 of 104 (34%) | **Qwen3.5-2B Q4** MNN CPU | 1,236 MB, 134 / 34.1 tokens/s, 27 J | yes |
| [M07](#m07) | ner_bc5cdr | OnePlus 8 Pro | Paper-alert abstract index | ≤ 5,800 MB / ≥ 2.96 / ≥ 5 tokens/s / ≤ 15.7 J | 42 of 104 (40%) | **Qwen3.5-2B Q4** MNN GPU | 1,259 MB, 102 / 14.2 tokens/s, 12.9 J | yes |
| [M08](#m08) | dialogsum | Redmi 9A | Overnight call summaries | ≤ 1,900 MB / ≥ 5.83 / ≥ 2 tokens/s / ≤ 1,737 J | 17 of 52 (33%) | **Qwen3.5-0.8B Q8** MNN CPU | 1,241 MB, 7.75 / 4.65 tokens/s, 37.4 J | **no** |
| [M09](#m09) | multiconer | OnePlus 15 | Search query understanding | ≤ 1,024 MB / ≥ 44 / ≥ 14 tokens/s / ≤ 10.1 J | 32 of 104 (31%) | **Qwen3.5-0.8B Q8** MNN CPU | 940 MB, 356 / 69.2 tokens/s, 1.93 J | **no** |
| [M10](#m10) | topv2 | Galaxy S23 | Reminders and weather app | ≤ 2,800 MB / ≥ 17 / ≥ 10 tokens/s / ≤ 27 J | 49 of 104 (47%) | **Qwen3.5-4B Q4** MNN CPU | 2,622 MB, 49.9 / 14.6 tokens/s, 25.1 J | **no** |
| [M11](#m11) | gec_bea19 | OnePlus 8 Pro | Email 'fix grammar' button | ≤ 1,024 MB / ≥ 48 / ≥ 8 tokens/s / ≤ 31.3 J | 34 of 104 (33%) | **Qwen3.5-0.8B Q8** MNN CPU | 926 MB, 182 / 26 tokens/s, 5.42 J | **no** |
| [M12](#m12) | goemotions | Redmi 9A | Keyboard mood insights | ≤ 1,900 MB / ≥ 1.9 / ≥ 1 tokens/s / ≤ 174 J | 26 of 52 (50%) | **Qwen3.5-2B Q4** MNN CPU | 1,663 MB, 4.58 / 3.25 tokens/s, 16.8 J | **no** |
| [M13](#m13) | xlam_bfcl | OnePlus 15 | Smart-home app commands | ≤ 1,024 MB / ≥ 70 / ≥ 14 tokens/s / ≤ 25.3 J | 32 of 104 (31%) | **Qwen3.5-0.8B Q8** MNN CPU | 940 MB, 356 / 69.2 tokens/s, 2 J | **no** |
| [M14](#m14) | sms_spam | Galaxy S23 | First-run inbox scan | ≤ 3,500 MB / ≥ 19.4 / ≥ 1 tokens/s / ≤ 2.7 J | 50 of 104 (48%) | **Qwen3.5-2B Q8** MNN GPU | 3,315 MB, 203 / 19 tokens/s, 1.73 J | yes |
| [M15](#m15) | multiconer | OnePlus 8 Pro | Photo and notes library index | ≤ 5,800 MB / ≥ 4.07 / ≥ 7 tokens/s / ≤ 7.83 J | 32 of 104 (31%) | **Qwen3.5-0.8B Q8** MNN GPU | 959 MB, 182 / 17.9 tokens/s, 7.26 J | **no** |
| [M16](#m16) | ner_bc5cdr | OnePlus 15 | Reference-manager highlight tags | ≤ 1,024 MB / ≥ 64 / ≥ 18 tokens/s / ≤ 25.3 J | 32 of 104 (31%) | **Qwen3.5-0.8B Q8** MNN CPU | 940 MB, 356 / 69.2 tokens/s, 2.5 J | yes |
| [M17](#m17) | dialogsum | Galaxy S23 | Meeting-notes app | ≤ 2,800 MB / ≥ 175 / ≥ 5 tokens/s / ≤ 54 J | 39 of 104 (38%) | **Qwen3.5-2B Q4** MNN GPU | 1,458 MB, 252 / 28 tokens/s, 11.8 J | **no** |
| [M18](#m18) | topv2 | OnePlus 8 Pro | Reminders and weather app | ≤ 4,600 MB / ≥ 17 / ≥ 10 tokens/s / ≤ 31.3 J | 42 of 104 (40%) | **Qwen3.5-2B Q8** MNN CPU | 2,979 MB, 81.6 / 11.2 tokens/s, 23.8 J | **no** |
| [M19](#m19) | multiconer | OnePlus 15 | Read-later entity tags | ≤ 6,000 MB / ≥ 22 / ≥ 9 tokens/s / ≤ 5.06 J | 60 of 104 (58%) | **Qwen3.5-2B Q4** MNN GPU | 1,470 MB, 669 / 43.2 tokens/s, 3.64 J | **no** |
| [M20](#m20) | xlam_bfcl | Galaxy S23 | Shortcuts app | ≤ 2,800 MB / ≥ 35 / ≥ 9 tokens/s / ≤ 27 J | 48 of 104 (46%) | **Qwen3.5-4B Q4** MNN CPU | 2,609 MB, 49.9 / 14.6 tokens/s, 24.3 J | yes |
| [H01](#h01) | clinc150 | Galaxy S23 | Voice-assistant intent router | ≤ 1,536 MB / ≥ 1,030 / ≥ 3 tokens/s / ≤ 27 J | 9 of 104 (9%) | **Gemma3-270M F16** MNN CPU | 1,489 MB, 1,082 / 56.2 tokens/s, 3.69 J | **no** |
| [H02](#h02) | sms_spam | OnePlus 15 | Messaging app spam check | ≤ 512 MB / ≥ 42 / ≥ 1 tokens/s / ≤ 10.1 J | 14 of 104 (13%) | **SmolLM2-360M Q8** MNN CPU | 509 MB, 524 / 99.6 tokens/s, 0.226 J | **no** |
| [H03](#h03) | calendar_json | OnePlus 8 Pro | Voice 'add to my calendar' | ≤ 1,536 MB / ≥ 80 / ≥ 57 tokens/s / ≤ 104 J | 11 of 104 (11%) | **SmolLM2-360M Q4_0** llama.cpp CPU | 509 MB, 379 / 71.7 tokens/s, 8.65 J | **no** |
| [H04](#h04) | xlam_bfcl | Redmi 9A | Smartwatch actions relay | ≤ 512 MB / ≥ 35 / ≥ 9 tokens/s / ≤ 17.4 J | 1 of 52 (2%) | **SmolLM2-135M Q4** MNN CPU | 158 MB, 36.5 / 16.3 tokens/s, 3.11 J | **no** |
| [H05](#h05) | goemotions | Galaxy S23 | Keyboard tone check | ≤ 300 MB / ≥ 190 / ≥ 8 tokens/s / ≤ 5.4 J | 5 of 104 (5%) | **Gemma3-270M Q4** MNN CPU | 273 MB, 1,511 / 108 tokens/s, 0.666 J | **no** |
| [H06](#h06) | gec_bea19 | OnePlus 15 | English-learner keyboard | ≤ 300 MB / ≥ 80 / ≥ 29 tokens/s / ≤ 5.06 J | 5 of 104 (5%) | **Gemma3-270M Q4** MNN CPU | 285 MB, 1,278 / 116 tokens/s, 0.424 J | **no** |
| [H07](#h07) | multiconer | OnePlus 8 Pro | Long-press smart actions | ≤ 512 MB / ≥ 22 / ≥ 9 tokens/s / ≤ 15.7 J | 14 of 104 (13%) | **SmolLM2-360M Q8** MNN CPU | 492 MB, 342 / 44.6 tokens/s, 5.35 J | **no** |
| [H08](#h08) | topv2 | Redmi 9A | Reminders app quick add | ≤ 950 MB / ≥ 34 / ≥ 16 tokens/s / ≤ 34.7 J | 1 of 52 (2%) | **SmolLM2-135M Q4** MNN CPU | 167 MB, 36.5 / 16.3 tokens/s, 3.01 J | **no** |
| [H09](#h09) | dialogsum | Galaxy S23 | Dialer call summary | ≤ 1,024 MB / ≥ 350 / ≥ 5 tokens/s / ≤ 90 J | 25 of 104 (24%) | **Qwen3.5-0.8B Q4** MNN GPU | 712 MB, 454 / 46.1 tokens/s, 5.67 J | **no** |
| [H10](#h10) | ner_bc5cdr | OnePlus 8 Pro | Paper reader app | ≤ 4,600 MB / ≥ 32 / ≥ 12 tokens/s / ≤ 6.26 J | 14 of 104 (13%) | **Qwen3.5-0.8B Q4** MNN GPU | 583 MB, 207 / 24.1 tokens/s, 5.66 J | yes |
| [H11](#h11) | clinc150 | OnePlus 15 | Banking app assistant | ≤ 1,024 MB / ≥ 1,030 / ≥ 2 tokens/s / ≤ 506 J | 17 of 104 (16%) | **Qwen3.5-0.8B Q4** MNN GPU | 739 MB, 1,292 / 75.9 tokens/s, 1.7 J | **no** |
| [H12](#h12) | topv2 | Redmi 9A | Smartwatch command relay | ≤ 512 MB / ≥ 17 / ≥ 10 tokens/s / ≤ 23.2 J | 2 of 52 (4%) | **SmolLM2-135M Q8** MNN CPU | 234 MB, 32.5 / 13.2 tokens/s, 3.64 J | **no** |
| [H13](#h13) | calendar_json | Galaxy S23 | Calendar quick add | ≤ 1,024 MB / ≥ 80 / ≥ 34 tokens/s / ≤ 54 J | 23 of 104 (22%) | **Qwen3.5-0.8B Q4** MNN CPU | 691 MB, 273 / 73.6 tokens/s, 11.4 J | yes |
| [H14](#h14) | dialogsum | OnePlus 15 | Chat catch-up | ≤ 1,024 MB / ≥ 350 / ≥ 5 tokens/s / ≤ 50.6 J | 27 of 104 (26%) | **Qwen3.5-0.8B Q8** MNN CPU | 940 MB, 356 / 69.2 tokens/s, 3.05 J | **no** |
| [H15](#h15) | sms_spam | OnePlus 8 Pro | Messaging app spam check | ≤ 512 MB / ≥ 42 / ≥ 1 tokens/s / ≤ 6.26 J | 16 of 104 (15%) | **SmolLM2-360M Q8** MNN CPU | 492 MB, 342 / 44.6 tokens/s, 0.962 J | **no** |
| [H16](#h16) | gec_bea19 | Redmi 9A | English-learning feedback | ≤ 1,500 MB / ≥ 24 / ≥ 5 tokens/s / ≤ 13.9 J | 5 of 52 (10%) | **Gemma3-270M Q8** MNN CPU | 745 MB, 35.2 / 6.71 tokens/s, 3.84 J | **no** |
| [H17](#h17) | xlam_bfcl | Galaxy S23 | Voice-assistant actions | ≤ 1,536 MB / ≥ 70 / ≥ 24 tokens/s / ≤ 27 J | 31 of 104 (30%) | **Qwen3.5-2B Q4** MNN CPU | 1,236 MB, 134 / 34.1 tokens/s, 12 J | **no** |
| [H18](#h18) | goemotions | OnePlus 15 | Keyboard tone check | ≤ 300 MB / ≥ 190 / ≥ 8 tokens/s / ≤ 10.1 J | 5 of 104 (5%) | **Gemma3-270M Q4** MNN CPU | 285 MB, 1,278 / 116 tokens/s, 0.175 J | **no** |
| [H19](#h19) | ner_bc5cdr | OnePlus 8 Pro | Reference-manager highlight tags | ≤ 1,024 MB / ≥ 64 / ≥ 18 tokens/s / ≤ 15.7 J | 23 of 104 (22%) | **Qwen3.5-0.8B Q8** MNN CPU | 926 MB, 182 / 26 tokens/s, 11.5 J | yes |
| [H20](#h20) | multiconer | Redmi 9A | Long-press smart actions | ≤ 512 MB / ≥ 22 / ≥ 9 tokens/s / ≤ 17.4 J | 2 of 52 (4%) | **SmolLM2-135M Q8** MNN CPU | 225 MB, 32.5 / 13.2 tokens/s, 3.39 J | **no** |

### What the picks show

- **The Factory's most accurate student for the task fits in 25 of 60 scenarios** (its model at its bit width survives the filter, on any runtime and backend). In the rest, the most accurate model the Factory trained cannot meet the deployment's limits on that phone, and the pick is the most capable model that can.
- **Runtime and backend of the pick:** MNN CPU 44, MNN GPU 14, llama.cpp GPU 1, llama.cpp CPU 1 of 60.
- **Easy picks:** Qwen3.5-4B ×19, Qwen3.5-2B ×1
- **Medium picks:** Qwen3.5-2B ×10, Qwen3.5-0.8B ×7, Qwen3.5-4B ×3
- **Hard picks:** Qwen3.5-0.8B ×6, Gemma3-270M ×5, SmolLM2-360M ×4, SmolLM2-135M ×4, Qwen3.5-2B ×1
- **Why configurations were dropped** (a configuration can miss several limits): memory 1,514, prefill 986, decode 721, energy 538, no energy reading 79.

- **Same use case, different phone:** 18 use cases appear on more than one phone; the pick differs between phones for 15 of them (Keyboard mood insights: Galaxy S23 Qwen3.5-4B Q4 MNN GPU, OnePlus 8 Pro Qwen3.5-4B Q4 MNN CPU, OnePlus 15 Qwen3.5-4B Q8 MNN CPU, Redmi 9A Qwen3.5-2B Q4 MNN CPU; Scam-check app: OnePlus 15 Qwen3.5-4B Q8 MNN CPU, Galaxy S23 Qwen3.5-4B Q4 MNN CPU; English journal corrections: OnePlus 8 Pro Qwen3.5-4B Q4 MNN CPU, Galaxy S23 Qwen3.5-4B Q4 MNN GPU, Redmi 9A Qwen3.5-2B Q4 MNN CPU; Overnight call summaries: Galaxy S23 Qwen3.5-4B Q4 MNN GPU, OnePlus 8 Pro Qwen3.5-4B Q4 MNN CPU, OnePlus 15 Qwen3.5-4B Q8 MNN CPU, Redmi 9A Qwen3.5-0.8B Q8 MNN CPU).

## Scenarios

### E01

**Easy · Galaxy S23 · goemotions · Keyboard mood insights** (overnight job): an opt-in keyboard feature: tag the messages the user typed that day, for a mood summary in the morning. 57 prefilled + 5 answer tokens per request (85-token prefix cached); first token ≤ 30 s, answer done ≤ 60 s; 100 requests ≤ 25% of a charge a night.

Limits: peak memory ≤ 3,500 MB · prefill ≥ 1.9 tokens/s · decode ≥ 1 tokens/s · energy ≤ 135 J per request.

**Pick: Qwen3.5-4B Q4, MNN, GPU** (3,033 MB, 115 / 15.3 tokens/s, 5.09 J). Kept 68 of 104 configurations (65%); 14 filtered out; 22 cannot run on this phone. The Factory's most accurate goemotions student (0.5979 Ekman macro-F1, Qwen3-4B-Instruct-2507 Q8_0) **does not fit** under these limits.

![E01](figures/scenarios/E01.png)

<details><summary>Kept pool (68), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-4B Q4 MNN GPU **(pick)** | 3,033 | 115 | 15.3 | 5.09 |
| Qwen3.5-4B Q4 MNN CPU | 2,609 | 49.9 | 14.6 | 9.43 |
| Qwen3-4B Q4 MNN CPU | 2,782 | 53.5 | 14.1 | 9.38 |
| Qwen3-4B Q4 MNN GPU | 2,966 | 88.4 | 6.71 | 7.05 |
| Qwen3.5-2B Q8 MNN CPU | 2,685 | 128 | 20.9 | 4.91 |
| Qwen3.5-2B Q8 MNN GPU | 3,315 | 203 | 19 | 3.24 |
| Qwen3.5-2B Q4 MNN CPU | 1,236 | 134 | 34.1 | 4.16 |
| Qwen3.5-2B Q4 MNN GPU | 1,458 | 252 | 28 | 2.01 |
| Qwen3.5-2B Q4_0 llama.cpp CPU | 2,522 | 132 | 21.2 | 4.65 |
| Qwen3.5-2B Q4_0 llama.cpp GPU | 2,247 | 109 | 11.3 | 3.41 |
| Qwen3-1.7B Q8 MNN CPU | 2,397 | 132 | 20.4 | 4.65 |
| Qwen3-1.7B Q8 MNN GPU | 2,309 | 211 | 7.99 | 3.75 |
| Qwen3-1.7B Q4 MNN CPU | 1,290 | 138 | 31.3 | 3.97 |
| Qwen3-1.7B Q4_0 llama.cpp CPU | 2,140 | 119 | 24.4 | 4.63 |
| Qwen3-1.7B Q4_0 llama.cpp GPU | 3,069 | 107 | 12.2 | 3.96 |
| Qwen3-1.7B Q4 MNN GPU | 1,443 | 219 | 8.52 | 2.91 |
| Qwen3.5-0.8B F16 MNN CPU | 3,135 | 217 | 20.9 | 3.49 |
| Qwen3.5-0.8B F16 llama.cpp CPU | 1,641 | 26.4 | 13.7 | 13.2 |
| Qwen3.5-0.8B Q8 MNN CPU | 1,345 | 274 | 47 | 2.29 |
| Qwen3.5-0.8B Q8_0 llama.cpp CPU | 1,734 | 260 | 41.2 | 2.62 |
| Qwen3.5-0.8B Q8 MNN GPU | 1,083 | 379 | 35.1 | 1.49 |
| Qwen3.5-0.8B Q8_0 llama.cpp GPU | 2,164 | 163 | 15.2 | 2.65 |
| Qwen3.5-0.8B Q4 MNN CPU | 691 | 273 | 73.6 | 1.89 |
| Qwen3.5-0.8B Q4 MNN GPU | 712 | 454 | 46.1 | 0.972 |
| Qwen3.5-0.8B Q4_0 llama.cpp GPU | 1,310 | 157 | 13.4 | 2.51 |
| Qwen3-0.6B F16 MNN CPU | 1,721 | 240 | 26.5 | 3.04 |
| Qwen3-0.6B F16 llama.cpp CPU | 1,626 | 29.6 | 16.4 | 12.2 |
| Qwen3-0.6B Q8 MNN CPU | 856 | 368 | 49.8 | 1.92 |
| Qwen3-0.6B Q8_0 llama.cpp CPU | 1,390 | 216 | 47.1 | 2.59 |
| Qwen3-0.6B Q8_0 llama.cpp GPU | 1,970 | 6.29 | 26.5 | 31.8 |
| Qwen3-0.6B Q8 MNN GPU | 1,005 | 540 | 8.45 | 1.49 |
| Qwen3-0.6B Q4 MNN CPU | 548 | 371 | 72.7 | 1.58 |
| Qwen3-0.6B Q4_0 llama.cpp CPU | 832 | 232 | 49.8 | 2.38 |
| Qwen3-0.6B Q4_0 llama.cpp GPU | 1,506 | 133 | 14.9 | 2.49 |
| Qwen3-0.6B Q4 MNN GPU | 696 | 559 | 9.74 | 1.29 |
| SmolLM2-360M F16 MNN CPU | 826 | 405 | 40.8 | 1.89 |
| SmolLM2-360M F16 llama.cpp GPU | 2,179 | 7.69 | 26 | 26.1 |
| SmolLM2-360M F16 llama.cpp CPU | 779 | 42.1 | 25.9 | 8.87 |
| SmolLM2-360M Q8 MNN CPU | 499 | 553 | 79.9 | 1.25 |
| SmolLM2-360M Q8_0 llama.cpp CPU | 824 | 348 | 75.2 | 1.7 |
| SmolLM2-360M Q8_0 llama.cpp GPU | 1,324 | 8.9 | 31.6 | 22.2 |
| SmolLM2-360M Q8 MNN GPU | 614 | 735 | 8.56 | 1.15 |
| SmolLM2-360M Q4 MNN CPU | 323 | 554 | 115 | 1.06 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 508 | 366 | 95.2 | 1.45 |
| SmolLM2-360M Q4_0 llama.cpp GPU | 961 | 219 | 49.5 | 1.52 |
| SmolLM2-360M Q4 MNN GPU | 433 | 763 | 9.09 | 1.02 |
| Gemma3-270M F16 MNN CPU | 1,487 | 1,082 | 56.2 | 1.12 |
| Gemma3-270M F16 llama.cpp CPU | 601 | 127 | 38.4 | 3.54 |
| Gemma3-270M F16 llama.cpp GPU | 2,486 | 24.4 | 29.3 | 8.65 |
| Gemma3-270M Q8_0 llama.cpp CPU | 634 | 790 | 118 | 0.92 |
| Gemma3-270M Q8 MNN CPU | 567 | 1,465 | 82.2 | 0.809 |
| Gemma3-270M Q8_0 llama.cpp GPU | 1,546 | 26.8 | 35.6 | 7.35 |
| Gemma3-270M Q8 MNN GPU | 515 | 1,589 | 8.89 | 0.827 |
| Gemma3-270M Q4_0 llama.cpp CPU | 534 | 799 | 133 | 0.821 |
| Gemma3-270M Q4 MNN CPU | 273 | 1,511 | 108 | 0.666 |
| Gemma3-270M Q4_0 llama.cpp GPU | 1,498 | 361 | 33.3 | 1.04 |
| Gemma3-270M Q4 MNN GPU | 379 | 1,622 | 8.98 | 0.699 |
| SmolLM2-135M F16 MNN CPU | 340 | 976 | 112 | 0.738 |
| SmolLM2-135M F16 llama.cpp CPU | 309 | 120 | 68.5 | 3.28 |
| SmolLM2-135M F16 llama.cpp GPU | 1,221 | 23.3 | 64.7 | 9.16 |
| SmolLM2-135M Q8 MNN CPU | 230 | 1,509 | 175 | 0.538 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 326 | 786 | 169 | 0.727 |
| SmolLM2-135M Q8_0 llama.cpp GPU | 821 | 25.8 | 67.3 | 7.73 |
| SmolLM2-135M Q8 MNN GPU | 329 | 1,753 | 9.09 | 0.695 |
| SmolLM2-135M Q4 MNN CPU | 162 | 1,518 | 224 | 0.469 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 220 | 793 | 204 | 0.663 |
| SmolLM2-135M Q4_0 llama.cpp GPU | 747 | 410 | 39.6 | 0.835 |
| SmolLM2-135M Q4 MNN GPU | 259 | 1,725 | 9.13 | 0.619 |

</details>

<details><summary>Filtered out (14) and cannot run (22)</summary>

- **Peak memory over 3,500 MB (13):** Qwen3-0.6B F16 llama.cpp GPU (3,602 MB), Qwen3.5-0.8B F16 llama.cpp GPU (5,376 MB), Qwen3-1.7B Q8_0 llama.cpp CPU (3,787 MB), Qwen3-1.7B Q8_0 llama.cpp GPU (4,429 MB), Qwen3-1.7B F16 llama.cpp CPU (4,196 MB), Qwen3-1.7B F16 llama.cpp GPU (7,795 MB), Qwen3.5-2B Q8_0 llama.cpp CPU (4,141 MB), Qwen3.5-2B Q8_0 llama.cpp GPU (3,650 MB), Qwen3.5-2B F16 llama.cpp CPU (3,907 MB), Qwen3-4B Q4_0 llama.cpp CPU (4,513 MB), Qwen3-4B Q4_0 llama.cpp GPU (5,400 MB), Qwen3.5-4B Q4_0 llama.cpp CPU (4,893 MB), Qwen3.5-4B Q4_0 llama.cpp GPU (3,775 MB)
- **Prefill under 1.9 tokens/s (1):** Qwen3-1.7B F16 llama.cpp GPU (1.69)
- **No energy reading (1):** Qwen3.5-0.8B Q4_0 llama.cpp CPU
- **Cannot run on this phone (22):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN CPU (does not fit in RAM), Qwen3-1.7B F16 MNN GPU (does not fit in RAM), Qwen3.5-2B F16 MNN CPU (does not fit in RAM), Qwen3.5-2B F16 llama.cpp GPU (crash/error (exit 1)), Qwen3.5-2B F16 MNN GPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp GPU (does not fit in RAM), Qwen3-4B Q8 MNN GPU (does not fit in RAM), Qwen3-4B F16 llama.cpp CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 llama.cpp GPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3.5-4B Q8 MNN CPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp GPU (does not fit in RAM), Qwen3.5-4B Q8 MNN GPU (does not fit in RAM)

</details>

### E02

**Easy · OnePlus 15 · sms_spam · Scam-check app** (dedicated app): paste a suspicious message into a scam-checker app. 42 prefilled + 2 answer tokens per request (67-token prefix cached); first token ≤ 1 s, answer done ≤ 5 s; 5 requests ≤ 0.5% of a charge a day.

Limits: peak memory ≤ 6,000 MB · prefill ≥ 42 tokens/s · decode ≥ 1 tokens/s · energy ≤ 101 J per request.

**Pick: Qwen3.5-4B Q8, MNN, CPU** (5,355 MB, 67.6 / 14.2 tokens/s, 3.54 J). Kept 82 of 104 configurations (79%); 11 filtered out; 11 cannot run on this phone. The Factory's most accurate sms_spam student (0.9609 minority-class F1, Qwen3-1.7B Q4_K_M) fits under these limits.

![E02](figures/scenarios/E02.png)

<details><summary>Kept pool (82), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-4B Q8 MNN CPU **(pick)** | 5,355 | 67.6 | 14.2 | 3.54 |
| Qwen3.5-4B Q8 MNN GPU | 5,586 | 204 | 13.4 | 1.82 |
| Qwen3.5-4B Q4 MNN GPU | 3,040 | 275 | 21.7 | 1.09 |
| Qwen3.5-4B Q4 MNN CPU | 2,609 | 62.5 | 16.9 | 2.16 |
| Qwen3.5-4B Q4_0 llama.cpp CPU | 5,263 | 59.8 | 15.9 | 2.23 |
| Qwen3.5-4B Q4_0 llama.cpp GPU | 4,633 | 281 | 14.5 | 1.46 |
| Qwen3-4B Q8 MNN GPU | 4,975 | 180 | 12.6 | 2.31 |
| Qwen3-4B Q4 MNN GPU | 2,964 | 191 | 19.7 | 1.88 |
| Qwen3-4B Q4_0 llama.cpp GPU | 5,647 | 315 | 16.7 | 1.4 |
| Qwen3-4B Q4_0 llama.cpp CPU | 4,561 | 56.4 | 16.3 | 2.27 |
| Qwen3.5-2B Q8 MNN CPU | 2,206 | 169 | 31.4 | 1.03 |
| Qwen3.5-2B Q8_0 llama.cpp CPU | 4,142 | 159 | 29.3 | 0.944 |
| Qwen3.5-2B Q8_0 llama.cpp GPU | 4,157 | 551 | 27.6 | 0.734 |
| Qwen3.5-2B Q8 MNN GPU | 2,810 | 458 | 26 | 0.73 |
| Qwen3.5-2B Q4 MNN GPU | 1,470 | 669 | 43.2 | 0.423 |
| Qwen3.5-2B Q4_0 llama.cpp GPU | 2,980 | 641 | 38.1 | 0.636 |
| Qwen3.5-2B Q4 MNN CPU | 1,512 | 158 | 37.2 | 0.809 |
| Qwen3.5-2B Q4_0 llama.cpp CPU | 2,523 | 150 | 32.7 | 0.839 |
| Qwen3-1.7B F16 MNN CPU | 5,220 | 79.4 | 13.6 | 2.04 |
| Qwen3-1.7B Q8_0 llama.cpp CPU | 3,520 | 150 | 30.8 | 0.984 |
| Qwen3-1.7B Q8 MNN CPU | 2,716 | 136 | 29.6 | 1.22 |
| Qwen3-1.7B Q8_0 llama.cpp GPU | 5,169 | 164 | 28.1 | 1.08 |
| Qwen3-1.7B Q8 MNN GPU | 2,479 | 443 | 22.8 | 0.847 |
| Qwen3-1.7B Q4 MNN CPU | 1,286 | 103 | 36.8 | 0.987 |
| Qwen3-1.7B Q4_0 llama.cpp CPU | 2,140 | 144 | 34.9 | 0.804 |
| Qwen3-1.7B Q4_0 llama.cpp GPU | 3,113 | 729 | 31.4 | 0.64 |
| Qwen3-1.7B Q4 MNN GPU | 1,443 | 486 | 25.6 | 0.658 |
| Qwen3.5-0.8B F16 llama.cpp GPU | 4,685 | 847 | 35 | 0.42 |
| Qwen3.5-0.8B F16 MNN CPU | 3,068 | 250 | 34.5 | 0.623 |
| Qwen3.5-0.8B F16 llama.cpp CPU | 1,641 | 61 | 32.2 | 2.02 |
| Qwen3.5-0.8B Q8 MNN CPU | 940 | 356 | 69.2 | 0.342 |
| Qwen3.5-0.8B Q8_0 llama.cpp CPU | 1,735 | 316 | 59.6 | 0.436 |
| Qwen3.5-0.8B Q8_0 llama.cpp GPU | 2,273 | 1,041 | 53 | 0.304 |
| Qwen3.5-0.8B Q8 MNN GPU | 1,108 | 982 | 52.6 | 0.338 |
| Qwen3.5-0.8B Q4 MNN CPU | 568 | 337 | 80 | 0.278 |
| Qwen3.5-0.8B Q4 MNN GPU | 733 | 1,292 | 75.9 | 0.206 |
| Qwen3.5-0.8B Q4_0 llama.cpp GPU | 1,883 | 1,120 | 61.4 | 0.265 |
| Qwen3.5-0.8B Q4_0 llama.cpp CPU | 1,115 | 307 | 60.1 | 0.405 |
| Qwen3-0.6B F16 llama.cpp GPU | 4,464 | 627 | 41.2 | 0.407 |
| Qwen3-0.6B F16 llama.cpp CPU | 1,626 | 67.2 | 38.4 | 1.87 |
| Qwen3-0.6B F16 MNN CPU | 2,081 | 184 | 37.3 | 0.615 |
| Qwen3-0.6B Q8_0 llama.cpp CPU | 1,291 | 315 | 67.8 | 0.406 |
| Qwen3-0.6B Q8 MNN CPU | 1,029 | 424 | 66.4 | 0.365 |
| Qwen3-0.6B Q8_0 llama.cpp GPU | 2,017 | 472 | 57.6 | 0.343 |
| Qwen3-0.6B Q8 MNN GPU | 1,002 | 1,178 | 25.6 | 0.327 |
| Qwen3-0.6B Q4 MNN CPU | 589 | 398 | 79 | 0.312 |
| Qwen3-0.6B Q4_0 llama.cpp CPU | 833 | 309 | 72 | 0.358 |
| Qwen3-0.6B Q4_0 llama.cpp GPU | 1,552 | 1,680 | 61.7 | 0.235 |
| Qwen3-0.6B Q4 MNN GPU | 707 | 1,252 | 32 | 0.257 |
| SmolLM2-360M F16 llama.cpp GPU | 2,225 | 901 | 59 | 0.269 |
| SmolLM2-360M F16 MNN CPU | 1,035 | 326 | 58.4 | 0.418 |
| SmolLM2-360M F16 llama.cpp CPU | 779 | 95.5 | 50.3 | 1.19 |
| SmolLM2-360M Q8 MNN CPU | 509 | 524 | 99.6 | 0.226 |
| SmolLM2-360M Q8_0 llama.cpp CPU | 824 | 472 | 98.4 | 0.246 |
| SmolLM2-360M Q8_0 llama.cpp GPU | 1,326 | 679 | 79.6 | 0.237 |
| SmolLM2-360M Q8 MNN GPU | 624 | 1,562 | 37 | 0.229 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 509 | 456 | 125 | 0.215 |
| SmolLM2-360M Q4 MNN CPU | 340 | 488 | 115 | 0.189 |
| SmolLM2-360M Q4_0 llama.cpp GPU | 1,009 | 1,830 | 85.6 | 0.192 |
| SmolLM2-360M Q4 MNN GPU | 444 | 1,653 | 39.3 | 0.215 |
| Gemma3-270M F16 llama.cpp CPU | 602 | 282 | 81.8 | 0.432 |
| Gemma3-270M F16 MNN CPU | 1,528 | 861 | 67.9 | 0.185 |
| Gemma3-270M F16 llama.cpp GPU | 2,534 | 1,888 | 55.8 | 0.17 |
| Gemma3-270M Q8_0 llama.cpp CPU | 634 | 1,105 | 169 | 0.123 |
| Gemma3-270M Q8 MNN CPU | 694 | 1,329 | 101 | 0.126 |
| Gemma3-270M Q8_0 llama.cpp GPU | 1,591 | 1,551 | 84.6 | 0.142 |
| Gemma3-270M Q8 MNN GPU | 524 | 3,614 | 23.8 | 0.139 |
| Gemma3-270M Q4_0 llama.cpp CPU | 535 | 1,090 | 186 | 0.106 |
| Gemma3-270M Q4 MNN CPU | 285 | 1,278 | 116 | 0.0963 |
| Gemma3-270M Q4_0 llama.cpp GPU | 1,538 | 2,875 | 73.2 | 0.126 |
| Gemma3-270M Q4 MNN GPU | 391 | 3,889 | 27.4 | 0.125 |
| SmolLM2-135M F16 MNN CPU | 352 | 845 | 127 | 0.118 |
| SmolLM2-135M F16 llama.cpp CPU | 309 | 260 | 119 | 0.421 |
| SmolLM2-135M F16 llama.cpp GPU | 1,265 | 2,430 | 97.5 | 0.106 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 326 | 1,045 | 226 | 0.0834 |
| SmolLM2-135M Q8 MNN CPU | 238 | 1,087 | 185 | 0.0996 |
| SmolLM2-135M Q8_0 llama.cpp GPU | 846 | 1,896 | 99.3 | 0.127 |
| SmolLM2-135M Q8 MNN GPU | 342 | 3,626 | 40 | 0.113 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 220 | 1,032 | 261 | 0.0797 |
| SmolLM2-135M Q4 MNN CPU | 170 | 1,027 | 206 | 0.0711 |
| SmolLM2-135M Q4_0 llama.cpp GPU | 791 | 3,634 | 93.2 | 0.108 |
| SmolLM2-135M Q4 MNN GPU | 274 | 3,666 | 42.2 | 0.107 |

</details>

<details><summary>Filtered out (11) and cannot run (11)</summary>

- **Peak memory over 6,000 MB (8):** Qwen3-1.7B F16 llama.cpp GPU (11,362 MB), Qwen3.5-2B F16 MNN CPU (6,475 MB), Qwen3.5-2B F16 llama.cpp GPU (10,039 MB), Qwen3-4B Q8_0 llama.cpp CPU (8,715 MB), Qwen3-4B Q8_0 llama.cpp GPU (9,544 MB), Qwen3-4B F16 llama.cpp CPU (8,212 MB), Qwen3-4B F16 llama.cpp GPU (18,196 MB), Qwen3.5-4B Q8_0 llama.cpp GPU (6,406 MB)
- **Prefill under 42 tokens/s (4):** Qwen3-1.7B F16 llama.cpp CPU (15.9), Qwen3.5-2B F16 llama.cpp CPU (23.5), Qwen3-4B Q4 MNN CPU (41), Qwen3-4B F16 llama.cpp CPU (8.93)
- **Cannot run on this phone (11):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-2B F16 MNN GPU (crash/error (exit 139)), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM)

</details>

### E03

**Easy · OnePlus 8 Pro · gec_bea19 · English journal corrections** (overnight job): correct the day's English journal entries of a learner, ready in the morning. 24 prefilled + 20 answer tokens per request (58-token prefix cached); first token ≤ 30 s, answer done ≤ 60 s; 60 requests ≤ 25% of a charge a night.

Limits: peak memory ≤ 5,800 MB · prefill ≥ 0.8 tokens/s · decode ≥ 1 tokens/s · energy ≤ 261 J per request.

**Pick: Qwen3.5-4B Q4, MNN, CPU** (2,875 MB, 29.6 / 9.25 tokens/s, 17.9 J). Kept 72 of 104 configurations (69%); 7 filtered out; 25 cannot run on this phone. The Factory's most accurate gec_bea19 student (0.5647 ERRANT F0.5, Qwen3-4B-Instruct-2507 Q8_0) fits under these limits.

![E03](figures/scenarios/E03.png)

<details><summary>Kept pool (72), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-4B Q4 MNN CPU **(pick)** | 2,875 | 29.6 | 9.25 | 17.9 |
| Qwen3.5-4B Q4_0 llama.cpp CPU | 5,264 | 39.8 | 8.01 | 20.5 |
| Qwen3.5-4B Q4 MNN GPU | 2,655 | 39.5 | 7.07 | 14.1 |
| Qwen3-4B Q8 MNN CPU | 5,065 | 31 | 4.85 | 31.5 |
| Qwen3-4B Q4_0 llama.cpp CPU | 4,560 | 41.1 | 8.93 | 18.5 |
| Qwen3-4B Q4 MNN CPU | 2,755 | 32.1 | 8.66 | 20 |
| Qwen3-4B Q4 MNN GPU | 2,580 | 31.1 | 6.33 | 16.2 |
| Qwen3-4B Q4_0 llama.cpp GPU | 5,216 | 10.9 | 1.66 | 28.3 |
| Qwen3.5-2B F16 llama.cpp CPU | 3,908 | 28.2 | 6.07 | 27.5 |
| Qwen3.5-2B Q8 MNN CPU | 2,974 | 81.6 | 11.2 | 12.9 |
| Qwen3.5-2B Q8_0 llama.cpp CPU | 4,141 | 94 | 10.6 | 14.4 |
| Qwen3.5-2B Q8 MNN GPU | 2,221 | 83.7 | 9.33 | 10 |
| Qwen3.5-2B Q4 MNN CPU | 1,218 | 77.9 | 20.7 | 7.96 |
| Qwen3.5-2B Q4_0 llama.cpp CPU | 2,523 | 98.8 | 17.4 | 9.55 |
| Qwen3.5-2B Q4 MNN GPU | 1,259 | 102 | 14.2 | 5.93 |
| Qwen3-1.7B F16 llama.cpp CPU | 4,196 | 27.4 | 6.88 | 25.3 |
| Qwen3-1.7B Q8_0 llama.cpp CPU | 3,678 | 96.8 | 12 | 13.1 |
| Qwen3-1.7B Q8 MNN CPU | 2,416 | 83.2 | 10.9 | 13.6 |
| Qwen3-1.7B Q8 MNN GPU | 2,072 | 73.8 | 8.38 | 11 |
| Qwen3-1.7B Q4_0 llama.cpp CPU | 2,140 | 99.3 | 21.1 | 8.43 |
| Qwen3-1.7B Q4 MNN CPU | 1,270 | 81.8 | 19.1 | 8.73 |
| Qwen3-1.7B Q4 MNN GPU | 1,211 | 77.3 | 9.06 | 7.37 |
| Qwen3-1.7B Q4_0 llama.cpp GPU | 2,753 | 28.9 | 2.58 | 13.3 |
| Qwen3.5-0.8B F16 MNN CPU | 2,906 | 153 | 14.4 | 9.8 |
| Qwen3.5-0.8B F16 llama.cpp CPU | 1,642 | 80.2 | 14.2 | 11.8 |
| Qwen3.5-0.8B Q8 MNN CPU | 926 | 182 | 26 | 5.42 |
| Qwen3.5-0.8B Q8_0 llama.cpp CPU | 1,735 | 204 | 23.1 | 6.63 |
| Qwen3.5-0.8B Q8 MNN GPU | 959 | 182 | 17.9 | 4.3 |
| Qwen3.5-0.8B Q4 MNN CPU | 550 | 167 | 45.9 | 3.4 |
| Qwen3.5-0.8B Q4_0 llama.cpp CPU | 1,114 | 207 | 34.8 | 4.8 |
| Qwen3.5-0.8B Q4 MNN GPU | 583 | 207 | 24.1 | 2.61 |
| Qwen3-0.6B F16 llama.cpp CPU | 1,626 | 99.5 | 18.3 | 9.36 |
| Qwen3-0.6B F16 MNN CPU | 1,811 | 168 | 16.5 | 8.45 |
| Qwen3-0.6B Q8_0 llama.cpp CPU | 1,440 | 259 | 30.3 | 4.84 |
| Qwen3-0.6B Q8 MNN CPU | 962 | 239 | 27.8 | 5.2 |
| Qwen3-0.6B Q8 MNN GPU | 844 | 213 | 8.89 | 4.81 |
| Qwen3-0.6B Q4_0 llama.cpp CPU | 833 | 261 | 48.2 | 3.66 |
| Qwen3-0.6B Q4 MNN CPU | 537 | 227 | 42.8 | 3.43 |
| Qwen3-0.6B Q4 MNN GPU | 546 | 214 | 9.15 | 3.54 |
| Qwen3-0.6B Q4_0 llama.cpp GPU | 1,315 | 35.1 | 3.49 | 8.28 |
| SmolLM2-360M F16 llama.cpp CPU | 779 | 161 | 30.3 | 5.74 |
| SmolLM2-360M F16 MNN CPU | 803 | 280 | 25.9 | 5.31 |
| SmolLM2-360M Q8_0 llama.cpp CPU | 825 | 377 | 51.2 | 3.07 |
| SmolLM2-360M Q8 MNN CPU | 492 | 342 | 44.6 | 3.24 |
| SmolLM2-360M Q8 MNN GPU | 514 | 298 | 9.25 | 3.5 |
| SmolLM2-360M Q8_0 llama.cpp GPU | 1,216 | 3.76 | 6.17 | 16.5 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 509 | 379 | 71.7 | 2.25 |
| SmolLM2-360M Q4 MNN CPU | 312 | 326 | 67.6 | 2.24 |
| SmolLM2-360M Q4 MNN GPU | 333 | 299 | 9.3 | 2.88 |
| SmolLM2-360M Q4_0 llama.cpp GPU | 901 | 58 | 9.02 | 4.04 |
| Gemma3-270M F16 llama.cpp CPU | 602 | 484 | 42.8 | 3.68 |
| Gemma3-270M F16 MNN CPU | 1,435 | 755 | 31.1 | 4.16 |
| Gemma3-270M F16 llama.cpp GPU | 1,886 | 6.2 | 6.35 | 12.3 |
| Gemma3-270M Q8_0 llama.cpp CPU | 634 | 1,013 | 70.4 | 2.18 |
| Gemma3-270M Q8 MNN CPU | 395 | 926 | 46.2 | 2.74 |
| Gemma3-270M Q8 MNN GPU | 430 | 736 | 8.35 | 2.86 |
| Gemma3-270M Q8_0 llama.cpp GPU | 1,478 | 11 | 6.11 | 8.25 |
| Gemma3-270M Q4_0 llama.cpp CPU | 534 | 1,015 | 84.3 | 1.76 |
| Gemma3-270M Q4 MNN CPU | 261 | 898 | 65.3 | 1.96 |
| Gemma3-270M Q4 MNN GPU | 295 | 746 | 8.27 | 2.49 |
| Gemma3-270M Q4_0 llama.cpp GPU | 1,429 | 77.8 | 7.09 | 4.17 |
| SmolLM2-135M F16 llama.cpp CPU | 310 | 448 | 75.5 | 2.32 |
| SmolLM2-135M F16 MNN CPU | 458 | 722 | 66 | 2.17 |
| SmolLM2-135M F16 llama.cpp GPU | 886 | 5.44 | 9.81 | 11.2 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 326 | 917 | 116 | 1.36 |
| SmolLM2-135M Q8 MNN CPU | 217 | 867 | 95 | 1.4 |
| SmolLM2-135M Q8 MNN GPU | 253 | 743 | 9.84 | 2.08 |
| SmolLM2-135M Q8_0 llama.cpp GPU | 734 | 11.4 | 9.26 | 6.76 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 220 | 919 | 150 | 1.03 |
| SmolLM2-135M Q4 MNN CPU | 152 | 836 | 138 | 0.983 |
| SmolLM2-135M Q4_0 llama.cpp GPU | 681 | 105 | 13.3 | 2.72 |
| SmolLM2-135M Q4 MNN GPU | 186 | 743 | 9.88 | 1.91 |

</details>

<details><summary>Filtered out (7) and cannot run (25)</summary>

- **Peak memory over 5,800 MB (1):** Qwen3.5-4B Q8 MNN GPU (5,968 MB)
- **Prefill under 0.8 tokens/s (1):** Qwen3-1.7B F16 llama.cpp GPU (0.46)
- **Decode under 1 tokens/s (1):** Qwen3-4B Q8 MNN GPU (0.71)
- **No energy reading (5):** SmolLM2-360M F16 llama.cpp GPU, Qwen3-0.6B Q8_0 llama.cpp GPU, Qwen3-0.6B F16 llama.cpp GPU, Qwen3-1.7B Q8_0 llama.cpp GPU, Qwen3-1.7B F16 llama.cpp GPU
- **Cannot run on this phone (25):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B Q4_0 llama.cpp GPU (not run), Qwen3.5-0.8B Q8_0 llama.cpp GPU (not run), Qwen3.5-0.8B F16 llama.cpp GPU (not run), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN CPU (does not fit in RAM), Qwen3-1.7B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-2B Q4_0 llama.cpp GPU (not run), Qwen3.5-2B Q8_0 llama.cpp GPU (not run), Qwen3.5-2B F16 MNN CPU (does not fit in RAM), Qwen3.5-2B F16 llama.cpp GPU (not run), Qwen3.5-2B F16 MNN GPU (crash/error (exit 139)), Qwen3-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp GPU (crash/error (exit 1)), Qwen3-4B F16 llama.cpp CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 llama.cpp GPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (does not fit in RAM), Qwen3.5-4B Q4_0 llama.cpp GPU (not run), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3.5-4B Q8 MNN CPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp GPU (not run)

</details>

### E04

**Easy · Galaxy S23 · dialogsum · Overnight call summaries** (overnight job): the built-in dialer summarizes the day's recorded calls overnight. 175 prefilled + 40 answer tokens per request (30-token prefix cached); first token ≤ 30 s, answer done ≤ 60 s; 10 requests ≤ 25% of a charge a night.

Limits: peak memory ≤ 3,500 MB · prefill ≥ 5.83 tokens/s · decode ≥ 2 tokens/s · energy ≤ 1,350 J per request.

**Pick: Qwen3.5-4B Q4, MNN, GPU** (3,033 MB, 115 / 15.3 tokens/s, 29.5 J). Kept 68 of 104 configurations (65%); 14 filtered out; 22 cannot run on this phone. The Factory's most accurate dialogsum student (0.4817 ROUGE-L, Qwen3-4B-Instruct-2507 Q8_0) **does not fit** under these limits.

![E04](figures/scenarios/E04.png)

<details><summary>Kept pool (68), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-4B Q4 MNN GPU **(pick)** | 3,033 | 115 | 15.3 | 29.5 |
| Qwen3.5-4B Q4 MNN CPU | 2,609 | 49.9 | 14.6 | 43.2 |
| Qwen3-4B Q4 MNN CPU | 2,782 | 53.5 | 14.1 | 43.6 |
| Qwen3-4B Q4 MNN GPU | 2,966 | 88.4 | 6.71 | 37 |
| Qwen3.5-2B Q8 MNN CPU | 2,685 | 128 | 20.9 | 25.3 |
| Qwen3.5-2B Q8 MNN GPU | 3,315 | 203 | 19 | 19.5 |
| Qwen3.5-2B Q4 MNN CPU | 1,236 | 134 | 34.1 | 20.1 |
| Qwen3.5-2B Q4 MNN GPU | 1,458 | 252 | 28 | 11.8 |
| Qwen3.5-2B Q4_0 llama.cpp CPU | 2,522 | 132 | 21.2 | 23.4 |
| Qwen3.5-2B Q4_0 llama.cpp GPU | 2,247 | 109 | 11.3 | 19.2 |
| Qwen3-1.7B Q8 MNN CPU | 2,397 | 132 | 20.4 | 24.1 |
| Qwen3-1.7B Q8 MNN GPU | 2,309 | 211 | 7.99 | 22.2 |
| Qwen3-1.7B Q4 MNN CPU | 1,290 | 138 | 31.3 | 19.5 |
| Qwen3-1.7B Q4_0 llama.cpp CPU | 2,140 | 119 | 24.4 | 22.2 |
| Qwen3-1.7B Q4_0 llama.cpp GPU | 3,069 | 107 | 12.2 | 20.7 |
| Qwen3-1.7B Q4 MNN GPU | 1,443 | 219 | 8.52 | 16.4 |
| Qwen3.5-0.8B F16 MNN CPU | 3,135 | 217 | 20.9 | 20.2 |
| Qwen3.5-0.8B F16 llama.cpp CPU | 1,641 | 26.4 | 13.7 | 53.4 |
| Qwen3.5-0.8B Q8 MNN CPU | 1,345 | 274 | 47 | 11.9 |
| Qwen3.5-0.8B Q8_0 llama.cpp CPU | 1,734 | 260 | 41.2 | 13.5 |
| Qwen3.5-0.8B Q8 MNN GPU | 1,083 | 379 | 35.1 | 9.06 |
| Qwen3.5-0.8B Q8_0 llama.cpp GPU | 2,164 | 163 | 15.2 | 15.1 |
| Qwen3.5-0.8B Q4 MNN CPU | 691 | 273 | 73.6 | 8.84 |
| Qwen3.5-0.8B Q4 MNN GPU | 712 | 454 | 46.1 | 5.67 |
| Qwen3.5-0.8B Q4_0 llama.cpp GPU | 1,310 | 157 | 13.4 | 13.9 |
| Qwen3-0.6B F16 MNN CPU | 1,721 | 240 | 26.5 | 17.6 |
| Qwen3-0.6B F16 llama.cpp CPU | 1,626 | 29.6 | 16.4 | 47.8 |
| Qwen3-0.6B Q8 MNN CPU | 856 | 368 | 49.8 | 10.4 |
| Qwen3-0.6B Q8_0 llama.cpp CPU | 1,390 | 216 | 47.1 | 12.6 |
| Qwen3-0.6B Q8_0 llama.cpp GPU | 1,970 | 6.29 | 26.5 | 102 |
| Qwen3-0.6B Q8 MNN GPU | 1,005 | 540 | 8.45 | 9.57 |
| Qwen3-0.6B Q4 MNN CPU | 548 | 371 | 72.7 | 7.96 |
| Qwen3-0.6B Q4_0 llama.cpp CPU | 832 | 232 | 49.8 | 11.3 |
| Qwen3-0.6B Q4_0 llama.cpp GPU | 1,506 | 133 | 14.9 | 12.3 |
| Qwen3-0.6B Q4 MNN GPU | 696 | 559 | 9.74 | 8.09 |
| SmolLM2-360M F16 MNN CPU | 826 | 405 | 40.8 | 10.8 |
| SmolLM2-360M F16 llama.cpp GPU | 2,179 | 7.69 | 26 | 84.7 |
| SmolLM2-360M F16 llama.cpp CPU | 779 | 42.1 | 25.9 | 34.3 |
| SmolLM2-360M Q8 MNN CPU | 499 | 553 | 79.9 | 6.6 |
| SmolLM2-360M Q8_0 llama.cpp CPU | 824 | 348 | 75.2 | 8.17 |
| SmolLM2-360M Q8_0 llama.cpp GPU | 1,324 | 8.9 | 31.6 | 71.7 |
| SmolLM2-360M Q8 MNN GPU | 614 | 735 | 8.56 | 7.71 |
| SmolLM2-360M Q4 MNN CPU | 323 | 554 | 115 | 5.2 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 508 | 366 | 95.2 | 6.62 |
| SmolLM2-360M Q4_0 llama.cpp GPU | 961 | 219 | 49.5 | 7.36 |
| SmolLM2-360M Q4 MNN GPU | 433 | 763 | 9.09 | 6.67 |
| Gemma3-270M F16 MNN CPU | 1,487 | 1,082 | 56.2 | 7.25 |
| Gemma3-270M F16 llama.cpp CPU | 601 | 127 | 38.4 | 15.7 |
| Gemma3-270M F16 llama.cpp GPU | 2,486 | 24.4 | 29.3 | 29.9 |
| Gemma3-270M Q8_0 llama.cpp CPU | 634 | 790 | 118 | 4.82 |
| Gemma3-270M Q8 MNN CPU | 567 | 1,465 | 82.2 | 5.14 |
| Gemma3-270M Q8_0 llama.cpp GPU | 1,546 | 26.8 | 35.6 | 25.2 |
| Gemma3-270M Q8 MNN GPU | 515 | 1,589 | 8.89 | 6.06 |
| Gemma3-270M Q4_0 llama.cpp CPU | 534 | 799 | 133 | 4.24 |
| Gemma3-270M Q4 MNN CPU | 273 | 1,511 | 108 | 4.05 |
| Gemma3-270M Q4_0 llama.cpp GPU | 1,498 | 361 | 33.3 | 5.47 |
| Gemma3-270M Q4 MNN GPU | 379 | 1,622 | 8.98 | 5.05 |
| SmolLM2-135M F16 MNN CPU | 340 | 976 | 112 | 4.15 |
| SmolLM2-135M F16 llama.cpp CPU | 309 | 120 | 68.5 | 12.9 |
| SmolLM2-135M F16 llama.cpp GPU | 1,221 | 23.3 | 64.7 | 30.7 |
| SmolLM2-135M Q8 MNN CPU | 230 | 1,509 | 175 | 2.91 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 326 | 786 | 169 | 3.52 |
| SmolLM2-135M Q8_0 llama.cpp GPU | 821 | 25.8 | 67.3 | 25.9 |
| SmolLM2-135M Q8 MNN GPU | 329 | 1,753 | 9.09 | 5.04 |
| SmolLM2-135M Q4 MNN CPU | 162 | 1,518 | 224 | 2.42 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 220 | 793 | 204 | 3.08 |
| SmolLM2-135M Q4_0 llama.cpp GPU | 747 | 410 | 39.6 | 4.32 |
| SmolLM2-135M Q4 MNN GPU | 259 | 1,725 | 9.13 | 4.45 |

</details>

<details><summary>Filtered out (14) and cannot run (22)</summary>

- **Peak memory over 3,500 MB (13):** Qwen3-0.6B F16 llama.cpp GPU (3,602 MB), Qwen3.5-0.8B F16 llama.cpp GPU (5,376 MB), Qwen3-1.7B Q8_0 llama.cpp CPU (3,787 MB), Qwen3-1.7B Q8_0 llama.cpp GPU (4,429 MB), Qwen3-1.7B F16 llama.cpp CPU (4,196 MB), Qwen3-1.7B F16 llama.cpp GPU (7,795 MB), Qwen3.5-2B Q8_0 llama.cpp CPU (4,141 MB), Qwen3.5-2B Q8_0 llama.cpp GPU (3,650 MB), Qwen3.5-2B F16 llama.cpp CPU (3,907 MB), Qwen3-4B Q4_0 llama.cpp CPU (4,513 MB), Qwen3-4B Q4_0 llama.cpp GPU (5,400 MB), Qwen3.5-4B Q4_0 llama.cpp CPU (4,893 MB), Qwen3.5-4B Q4_0 llama.cpp GPU (3,775 MB)
- **Prefill under 5.83 tokens/s (3):** Qwen3-0.6B F16 llama.cpp GPU (5.35), Qwen3-1.7B Q8_0 llama.cpp GPU (2.05), Qwen3-1.7B F16 llama.cpp GPU (1.69)
- **No energy reading (1):** Qwen3.5-0.8B Q4_0 llama.cpp CPU
- **Cannot run on this phone (22):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN CPU (does not fit in RAM), Qwen3-1.7B F16 MNN GPU (does not fit in RAM), Qwen3.5-2B F16 MNN CPU (does not fit in RAM), Qwen3.5-2B F16 llama.cpp GPU (crash/error (exit 1)), Qwen3.5-2B F16 MNN GPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp GPU (does not fit in RAM), Qwen3-4B Q8 MNN GPU (does not fit in RAM), Qwen3-4B F16 llama.cpp CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 llama.cpp GPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3.5-4B Q8 MNN CPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp GPU (does not fit in RAM), Qwen3.5-4B Q8 MNN GPU (does not fit in RAM)

</details>

### E05

**Easy · OnePlus 15 · calendar_json · Planner app** (dedicated app): a planning assistant app that turns typed requests into events. 40 prefilled + 85 answer tokens per request (370-token prefix cached); first token ≤ 1 s, answer done ≤ 5 s; 10 requests ≤ 1% of a charge a day.

Limits: peak memory ≤ 6,000 MB · prefill ≥ 40 tokens/s · decode ≥ 22 tokens/s · energy ≤ 101 J per request.

**Pick: Qwen3.5-2B Q8, MNN, CPU** (2,206 MB, 169 / 31.4 tokens/s, 12.8 J). Kept 71 of 104 configurations (68%); 22 filtered out; 11 cannot run on this phone. The Factory's most accurate calendar_json student (0.8112 argument match, Qwen3.5-0.8B Q4_K_M) fits under these limits.

![E05](figures/scenarios/E05.png)

<details><summary>Kept pool (71), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-2B Q8 MNN CPU **(pick)** | 2,206 | 169 | 31.4 | 12.8 |
| Qwen3.5-2B Q8_0 llama.cpp CPU | 4,142 | 159 | 29.3 | 13.8 |
| Qwen3.5-2B Q8_0 llama.cpp GPU | 4,157 | 551 | 27.6 | 16.4 |
| Qwen3.5-2B Q8 MNN GPU | 2,810 | 458 | 26 | 15.9 |
| Qwen3.5-2B Q4 MNN GPU | 1,470 | 669 | 43.2 | 8.77 |
| Qwen3.5-2B Q4_0 llama.cpp GPU | 2,980 | 641 | 38.1 | 11.6 |
| Qwen3.5-2B Q4 MNN CPU | 1,512 | 158 | 37.2 | 8.75 |
| Qwen3.5-2B Q4_0 llama.cpp CPU | 2,523 | 150 | 32.7 | 12.1 |
| Qwen3-1.7B Q8_0 llama.cpp CPU | 3,520 | 150 | 30.8 | 12.7 |
| Qwen3-1.7B Q8 MNN CPU | 2,716 | 136 | 29.6 | 13.4 |
| Qwen3-1.7B Q8_0 llama.cpp GPU | 5,169 | 164 | 28.1 | 16.8 |
| Qwen3-1.7B Q8 MNN GPU | 2,479 | 443 | 22.8 | 16.6 |
| Qwen3-1.7B Q4 MNN CPU | 1,286 | 103 | 36.8 | 8.05 |
| Qwen3-1.7B Q4_0 llama.cpp CPU | 2,140 | 144 | 34.9 | 10.8 |
| Qwen3-1.7B Q4_0 llama.cpp GPU | 3,113 | 729 | 31.4 | 12.9 |
| Qwen3-1.7B Q4 MNN GPU | 1,443 | 486 | 25.6 | 11.1 |
| Qwen3.5-0.8B F16 llama.cpp GPU | 4,685 | 847 | 35 | 11.5 |
| Qwen3.5-0.8B F16 MNN CPU | 3,068 | 250 | 34.5 | 9.3 |
| Qwen3.5-0.8B F16 llama.cpp CPU | 1,641 | 61 | 32.2 | 14.2 |
| Qwen3.5-0.8B Q8 MNN CPU | 940 | 356 | 69.2 | 4.6 |
| Qwen3.5-0.8B Q8_0 llama.cpp CPU | 1,735 | 316 | 59.6 | 6.08 |
| Qwen3.5-0.8B Q8_0 llama.cpp GPU | 2,273 | 1,041 | 53 | 7.71 |
| Qwen3.5-0.8B Q8 MNN GPU | 1,108 | 982 | 52.6 | 6.5 |
| Qwen3.5-0.8B Q4 MNN CPU | 568 | 337 | 80 | 3.24 |
| Qwen3.5-0.8B Q4 MNN GPU | 733 | 1,292 | 75.9 | 3.57 |
| Qwen3.5-0.8B Q4_0 llama.cpp GPU | 1,883 | 1,120 | 61.4 | 5.21 |
| Qwen3.5-0.8B Q4_0 llama.cpp CPU | 1,115 | 307 | 60.1 | 5.4 |
| Qwen3-0.6B F16 llama.cpp GPU | 4,464 | 627 | 41.2 | 9.39 |
| Qwen3-0.6B F16 llama.cpp CPU | 1,626 | 67.2 | 38.4 | 12 |
| Qwen3-0.6B F16 MNN CPU | 2,081 | 184 | 37.3 | 8.5 |
| Qwen3-0.6B Q8_0 llama.cpp CPU | 1,291 | 315 | 67.8 | 5.03 |
| Qwen3-0.6B Q8 MNN CPU | 1,029 | 424 | 66.4 | 4.64 |
| Qwen3-0.6B Q8_0 llama.cpp GPU | 2,017 | 472 | 57.6 | 6.39 |
| Qwen3-0.6B Q8 MNN GPU | 1,002 | 1,178 | 25.6 | 7.8 |
| Qwen3-0.6B Q4 MNN CPU | 589 | 398 | 79 | 3.34 |
| Qwen3-0.6B Q4_0 llama.cpp CPU | 833 | 309 | 72 | 4.26 |
| Qwen3-0.6B Q4_0 llama.cpp GPU | 1,552 | 1,680 | 61.7 | 6.03 |
| Qwen3-0.6B Q4 MNN GPU | 707 | 1,252 | 32 | 5.47 |
| SmolLM2-360M F16 llama.cpp GPU | 2,225 | 901 | 59 | 6.27 |
| SmolLM2-360M F16 MNN CPU | 1,035 | 326 | 58.4 | 5.25 |
| SmolLM2-360M F16 llama.cpp CPU | 779 | 95.5 | 50.3 | 7.08 |
| SmolLM2-360M Q8 MNN CPU | 509 | 524 | 99.6 | 2.72 |
| SmolLM2-360M Q8_0 llama.cpp CPU | 824 | 472 | 98.4 | 3 |
| SmolLM2-360M Q8_0 llama.cpp GPU | 1,326 | 679 | 79.6 | 4.62 |
| SmolLM2-360M Q8 MNN GPU | 624 | 1,562 | 37 | 5.51 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 509 | 456 | 125 | 2.21 |
| SmolLM2-360M Q4 MNN CPU | 340 | 488 | 115 | 2.06 |
| SmolLM2-360M Q4_0 llama.cpp GPU | 1,009 | 1,830 | 85.6 | 3.81 |
| SmolLM2-360M Q4 MNN GPU | 444 | 1,653 | 39.3 | 4.68 |
| Gemma3-270M F16 llama.cpp CPU | 602 | 282 | 81.8 | 4.14 |
| Gemma3-270M F16 MNN CPU | 1,528 | 861 | 67.9 | 3.72 |
| Gemma3-270M F16 llama.cpp GPU | 2,534 | 1,888 | 55.8 | 4.6 |
| Gemma3-270M Q8_0 llama.cpp CPU | 634 | 1,105 | 169 | 1.83 |
| Gemma3-270M Q8 MNN CPU | 694 | 1,329 | 101 | 2.37 |
| Gemma3-270M Q8_0 llama.cpp GPU | 1,591 | 1,551 | 84.6 | 3.3 |
| Gemma3-270M Q8 MNN GPU | 524 | 3,614 | 23.8 | 4.42 |
| Gemma3-270M Q4_0 llama.cpp CPU | 535 | 1,090 | 186 | 1.41 |
| Gemma3-270M Q4 MNN CPU | 285 | 1,278 | 116 | 1.72 |
| Gemma3-270M Q4_0 llama.cpp GPU | 1,538 | 2,875 | 73.2 | 3.07 |
| Gemma3-270M Q4 MNN GPU | 391 | 3,889 | 27.4 | 3.81 |
| SmolLM2-135M F16 MNN CPU | 352 | 845 | 127 | 1.57 |
| SmolLM2-135M F16 llama.cpp CPU | 309 | 260 | 119 | 2.62 |
| SmolLM2-135M F16 llama.cpp GPU | 1,265 | 2,430 | 97.5 | 2.73 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 326 | 1,045 | 226 | 1.15 |
| SmolLM2-135M Q8 MNN CPU | 238 | 1,087 | 185 | 1.44 |
| SmolLM2-135M Q8_0 llama.cpp GPU | 846 | 1,896 | 99.3 | 2.97 |
| SmolLM2-135M Q8 MNN GPU | 342 | 3,626 | 40 | 3.23 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 220 | 1,032 | 261 | 1.07 |
| SmolLM2-135M Q4 MNN CPU | 170 | 1,027 | 206 | 0.889 |
| SmolLM2-135M Q4_0 llama.cpp GPU | 791 | 3,634 | 93.2 | 2.77 |
| SmolLM2-135M Q4 MNN GPU | 274 | 3,666 | 42.2 | 3.05 |

</details>

<details><summary>Filtered out (22) and cannot run (11)</summary>

- **Peak memory over 6,000 MB (8):** Qwen3-1.7B F16 llama.cpp GPU (11,362 MB), Qwen3.5-2B F16 MNN CPU (6,475 MB), Qwen3.5-2B F16 llama.cpp GPU (10,039 MB), Qwen3-4B Q8_0 llama.cpp CPU (8,715 MB), Qwen3-4B Q8_0 llama.cpp GPU (9,544 MB), Qwen3-4B F16 llama.cpp CPU (8,212 MB), Qwen3-4B F16 llama.cpp GPU (18,196 MB), Qwen3.5-4B Q8_0 llama.cpp GPU (6,406 MB)
- **Prefill under 40 tokens/s (3):** Qwen3-1.7B F16 llama.cpp CPU (15.9), Qwen3.5-2B F16 llama.cpp CPU (23.5), Qwen3-4B F16 llama.cpp CPU (8.93)
- **Decode under 22 tokens/s (22):** Qwen3-1.7B F16 llama.cpp CPU (15.9), Qwen3-1.7B F16 MNN CPU (13.6), Qwen3-1.7B F16 llama.cpp GPU (17.1), Qwen3.5-2B F16 llama.cpp CPU (14.7), Qwen3.5-2B F16 MNN CPU (14.1), Qwen3.5-2B F16 llama.cpp GPU (16.4), Qwen3-4B Q4_0 llama.cpp CPU (16.3), Qwen3-4B Q4 MNN CPU (16.8), Qwen3-4B Q4_0 llama.cpp GPU (16.7), Qwen3-4B Q4 MNN GPU (19.7), Qwen3-4B Q8_0 llama.cpp CPU (13.8), Qwen3-4B Q8_0 llama.cpp GPU (12.7), Qwen3-4B Q8 MNN GPU (12.6), Qwen3-4B F16 llama.cpp CPU (6.87), Qwen3-4B F16 llama.cpp GPU (7.42), Qwen3.5-4B Q4_0 llama.cpp CPU (15.9), Qwen3.5-4B Q4 MNN CPU (16.9), Qwen3.5-4B Q4_0 llama.cpp GPU (14.5), Qwen3.5-4B Q4 MNN GPU (21.7), Qwen3.5-4B Q8 MNN CPU (14.2), Qwen3.5-4B Q8_0 llama.cpp GPU (12.6), Qwen3.5-4B Q8 MNN GPU (13.4)
- **Cannot run on this phone (11):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-2B F16 MNN GPU (crash/error (exit 139)), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM)

</details>

### E06

**Easy · OnePlus 15 · xlam_bfcl · Shortcuts app** (dedicated app): an on-device shortcuts app that turns a typed request into an action call. 35 prefilled + 35 answer tokens per request (310-token prefix cached); first token ≤ 1 s, answer done ≤ 5 s; 20 requests ≤ 1% of a charge a day.

Limits: peak memory ≤ 6,000 MB · prefill ≥ 35 tokens/s · decode ≥ 9 tokens/s · energy ≤ 50.6 J per request.

**Pick: Qwen3.5-4B Q8, MNN, CPU** (5,355 MB, 67.6 / 14.2 tokens/s, 13.9 J). Kept 83 of 104 configurations (80%); 10 filtered out; 11 cannot run on this phone. The Factory's most accurate xlam_bfcl student (0.8520 argument match, Qwen3.5-4B Q4_K_M) fits under these limits.

![E06](figures/scenarios/E06.png)

<details><summary>Kept pool (83), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-4B Q8 MNN CPU **(pick)** | 5,355 | 67.6 | 14.2 | 13.9 |
| Qwen3.5-4B Q8 MNN GPU | 5,586 | 204 | 13.4 | 15.6 |
| Qwen3.5-4B Q4 MNN GPU | 3,040 | 275 | 21.7 | 8.61 |
| Qwen3.5-4B Q4 MNN CPU | 2,609 | 62.5 | 16.9 | 7.96 |
| Qwen3.5-4B Q4_0 llama.cpp CPU | 5,263 | 59.8 | 15.9 | 11.7 |
| Qwen3.5-4B Q4_0 llama.cpp GPU | 4,633 | 281 | 14.5 | 10.7 |
| Qwen3-4B Q8 MNN GPU | 4,975 | 180 | 12.6 | 16.9 |
| Qwen3-4B Q4 MNN GPU | 2,964 | 191 | 19.7 | 10.9 |
| Qwen3-4B Q4 MNN CPU | 2,772 | 41 | 16.8 | 9.19 |
| Qwen3-4B Q4_0 llama.cpp GPU | 5,647 | 315 | 16.7 | 11.5 |
| Qwen3-4B Q4_0 llama.cpp CPU | 4,561 | 56.4 | 16.3 | 10.9 |
| Qwen3.5-2B Q8 MNN CPU | 2,206 | 169 | 31.4 | 5.6 |
| Qwen3.5-2B Q8_0 llama.cpp CPU | 4,142 | 159 | 29.3 | 5.94 |
| Qwen3.5-2B Q8_0 llama.cpp GPU | 4,157 | 551 | 27.6 | 6.92 |
| Qwen3.5-2B Q8 MNN GPU | 2,810 | 458 | 26 | 6.72 |
| Qwen3.5-2B Q4 MNN GPU | 1,470 | 669 | 43.2 | 3.71 |
| Qwen3.5-2B Q4_0 llama.cpp GPU | 2,980 | 641 | 38.1 | 4.95 |
| Qwen3.5-2B Q4 MNN CPU | 1,512 | 158 | 37.2 | 3.88 |
| Qwen3.5-2B Q4_0 llama.cpp CPU | 2,523 | 150 | 32.7 | 5.22 |
| Qwen3-1.7B F16 MNN CPU | 5,220 | 79.4 | 13.6 | 10 |
| Qwen3-1.7B Q8_0 llama.cpp CPU | 3,520 | 150 | 30.8 | 5.52 |
| Qwen3-1.7B Q8 MNN CPU | 2,716 | 136 | 29.6 | 5.93 |
| Qwen3-1.7B Q8_0 llama.cpp GPU | 5,169 | 164 | 28.1 | 7.21 |
| Qwen3-1.7B Q8 MNN GPU | 2,479 | 443 | 22.8 | 7.04 |
| Qwen3-1.7B Q4 MNN CPU | 1,286 | 103 | 36.8 | 3.68 |
| Qwen3-1.7B Q4_0 llama.cpp CPU | 2,140 | 144 | 34.9 | 4.71 |
| Qwen3-1.7B Q4_0 llama.cpp GPU | 3,113 | 729 | 31.4 | 5.48 |
| Qwen3-1.7B Q4 MNN GPU | 1,443 | 486 | 25.6 | 4.77 |
| Qwen3.5-0.8B F16 llama.cpp GPU | 4,685 | 847 | 35 | 4.8 |
| Qwen3.5-0.8B F16 MNN CPU | 3,068 | 250 | 34.5 | 4.01 |
| Qwen3.5-0.8B F16 llama.cpp CPU | 1,641 | 61 | 32.2 | 6.62 |
| Qwen3.5-0.8B Q8 MNN CPU | 940 | 356 | 69.2 | 2 |
| Qwen3.5-0.8B Q8_0 llama.cpp CPU | 1,735 | 316 | 59.6 | 2.63 |
| Qwen3.5-0.8B Q8_0 llama.cpp GPU | 2,273 | 1,041 | 53 | 3.23 |
| Qwen3.5-0.8B Q8 MNN GPU | 1,108 | 982 | 52.6 | 2.76 |
| Qwen3.5-0.8B Q4 MNN CPU | 568 | 337 | 80 | 1.42 |
| Qwen3.5-0.8B Q4 MNN GPU | 733 | 1,292 | 75.9 | 1.53 |
| Qwen3.5-0.8B Q4_0 llama.cpp GPU | 1,883 | 1,120 | 61.4 | 2.21 |
| Qwen3.5-0.8B Q4_0 llama.cpp CPU | 1,115 | 307 | 60.1 | 2.35 |
| Qwen3-0.6B F16 llama.cpp GPU | 4,464 | 627 | 41.2 | 3.95 |
| Qwen3-0.6B F16 llama.cpp CPU | 1,626 | 67.2 | 38.4 | 5.66 |
| Qwen3-0.6B F16 MNN CPU | 2,081 | 184 | 37.3 | 3.69 |
| Qwen3-0.6B Q8_0 llama.cpp CPU | 1,291 | 315 | 67.8 | 2.2 |
| Qwen3-0.6B Q8 MNN CPU | 1,029 | 424 | 66.4 | 2.03 |
| Qwen3-0.6B Q8_0 llama.cpp GPU | 2,017 | 472 | 57.6 | 2.72 |
| Qwen3-0.6B Q8 MNN GPU | 1,002 | 1,178 | 25.6 | 3.28 |
| Qwen3-0.6B Q4 MNN CPU | 589 | 398 | 79 | 1.48 |
| Qwen3-0.6B Q4_0 llama.cpp CPU | 833 | 309 | 72 | 1.87 |
| Qwen3-0.6B Q4_0 llama.cpp GPU | 1,552 | 1,680 | 61.7 | 2.52 |
| Qwen3-0.6B Q4 MNN GPU | 707 | 1,252 | 32 | 2.31 |
| SmolLM2-360M F16 llama.cpp GPU | 2,225 | 901 | 59 | 2.64 |
| SmolLM2-360M F16 MNN CPU | 1,035 | 326 | 58.4 | 2.29 |
| SmolLM2-360M F16 llama.cpp CPU | 779 | 95.5 | 50.3 | 3.38 |
| SmolLM2-360M Q8 MNN CPU | 509 | 524 | 99.6 | 1.19 |
| SmolLM2-360M Q8_0 llama.cpp CPU | 824 | 472 | 98.4 | 1.31 |
| SmolLM2-360M Q8_0 llama.cpp GPU | 1,326 | 679 | 79.6 | 1.96 |
| SmolLM2-360M Q8 MNN GPU | 624 | 1,562 | 37 | 2.31 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 509 | 456 | 125 | 0.984 |
| SmolLM2-360M Q4 MNN CPU | 340 | 488 | 115 | 0.913 |
| SmolLM2-360M Q4_0 llama.cpp GPU | 1,009 | 1,830 | 85.6 | 1.62 |
| SmolLM2-360M Q4 MNN GPU | 444 | 1,653 | 39.3 | 1.98 |
| Gemma3-270M F16 llama.cpp CPU | 602 | 282 | 81.8 | 1.86 |
| Gemma3-270M F16 MNN CPU | 1,528 | 861 | 67.9 | 1.58 |
| Gemma3-270M F16 llama.cpp GPU | 2,534 | 1,888 | 55.8 | 1.92 |
| Gemma3-270M Q8_0 llama.cpp CPU | 634 | 1,105 | 169 | 0.79 |
| Gemma3-270M Q8 MNN CPU | 694 | 1,329 | 101 | 1.01 |
| Gemma3-270M Q8_0 llama.cpp GPU | 1,591 | 1,551 | 84.6 | 1.39 |
| Gemma3-270M Q8 MNN GPU | 524 | 3,614 | 23.8 | 1.83 |
| Gemma3-270M Q4_0 llama.cpp CPU | 535 | 1,090 | 186 | 0.613 |
| Gemma3-270M Q4 MNN CPU | 285 | 1,278 | 116 | 0.733 |
| Gemma3-270M Q4_0 llama.cpp GPU | 1,538 | 2,875 | 73.2 | 1.29 |
| Gemma3-270M Q4 MNN GPU | 391 | 3,889 | 27.4 | 1.58 |
| SmolLM2-135M F16 MNN CPU | 352 | 845 | 127 | 0.684 |
| SmolLM2-135M F16 llama.cpp CPU | 309 | 260 | 119 | 1.24 |
| SmolLM2-135M F16 llama.cpp GPU | 1,265 | 2,430 | 97.5 | 1.14 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 326 | 1,045 | 226 | 0.499 |
| SmolLM2-135M Q8 MNN CPU | 238 | 1,087 | 185 | 0.623 |
| SmolLM2-135M Q8_0 llama.cpp GPU | 846 | 1,896 | 99.3 | 1.25 |
| SmolLM2-135M Q8 MNN GPU | 342 | 3,626 | 40 | 1.35 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 220 | 1,032 | 261 | 0.465 |
| SmolLM2-135M Q4 MNN CPU | 170 | 1,027 | 206 | 0.389 |
| SmolLM2-135M Q4_0 llama.cpp GPU | 791 | 3,634 | 93.2 | 1.16 |
| SmolLM2-135M Q4 MNN GPU | 274 | 3,666 | 42.2 | 1.27 |

</details>

<details><summary>Filtered out (10) and cannot run (11)</summary>

- **Peak memory over 6,000 MB (8):** Qwen3-1.7B F16 llama.cpp GPU (11,362 MB), Qwen3.5-2B F16 MNN CPU (6,475 MB), Qwen3.5-2B F16 llama.cpp GPU (10,039 MB), Qwen3-4B Q8_0 llama.cpp CPU (8,715 MB), Qwen3-4B Q8_0 llama.cpp GPU (9,544 MB), Qwen3-4B F16 llama.cpp CPU (8,212 MB), Qwen3-4B F16 llama.cpp GPU (18,196 MB), Qwen3.5-4B Q8_0 llama.cpp GPU (6,406 MB)
- **Prefill under 35 tokens/s (3):** Qwen3-1.7B F16 llama.cpp CPU (15.9), Qwen3.5-2B F16 llama.cpp CPU (23.5), Qwen3-4B F16 llama.cpp CPU (8.93)
- **Decode under 9 tokens/s (2):** Qwen3-4B F16 llama.cpp CPU (6.87), Qwen3-4B F16 llama.cpp GPU (7.42)
- **Cannot run on this phone (11):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-2B F16 MNN GPU (crash/error (exit 139)), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM)

</details>

### E07

**Easy · OnePlus 15 · ner_bc5cdr · Paper reader app** (dedicated app): highlight drug and disease names in abstracts, sentence by sentence, as the user reads. 32 prefilled + 45 answer tokens per request (40-token prefix cached); first token ≤ 1 s, answer done ≤ 5 s; 200 requests ≤ 2% of a charge a day.

Limits: peak memory ≤ 6,000 MB · prefill ≥ 32 tokens/s · decode ≥ 12 tokens/s · energy ≤ 10.1 J per request.

**Pick: Qwen3.5-4B Q4, MNN, CPU** (2,609 MB, 62.5 / 16.9 tokens/s, 9.68 J). Kept 72 of 104 configurations (69%); 21 filtered out; 11 cannot run on this phone. The Factory's most accurate ner_bc5cdr student (0.8301 span F1, Qwen3.5-0.8B Q4_K_M) fits under these limits.

![E07](figures/scenarios/E07.png)

<details><summary>Kept pool (72), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-4B Q4 MNN CPU **(pick)** | 2,609 | 62.5 | 16.9 | 9.68 |
| Qwen3.5-2B Q8 MNN CPU | 2,206 | 169 | 31.4 | 6.98 |
| Qwen3.5-2B Q8_0 llama.cpp CPU | 4,142 | 159 | 29.3 | 7.45 |
| Qwen3.5-2B Q8_0 llama.cpp GPU | 4,157 | 551 | 27.6 | 8.78 |
| Qwen3.5-2B Q8 MNN GPU | 2,810 | 458 | 26 | 8.53 |
| Qwen3.5-2B Q4 MNN GPU | 1,470 | 669 | 43.2 | 4.7 |
| Qwen3.5-2B Q4_0 llama.cpp GPU | 2,980 | 641 | 38.1 | 6.25 |
| Qwen3.5-2B Q4 MNN CPU | 1,512 | 158 | 37.2 | 4.79 |
| Qwen3.5-2B Q4_0 llama.cpp CPU | 2,523 | 150 | 32.7 | 6.54 |
| Qwen3-1.7B Q8_0 llama.cpp CPU | 3,520 | 150 | 30.8 | 6.88 |
| Qwen3-1.7B Q8 MNN CPU | 2,716 | 136 | 29.6 | 7.34 |
| Qwen3-1.7B Q8_0 llama.cpp GPU | 5,169 | 164 | 28.1 | 9.05 |
| Qwen3-1.7B Q8 MNN GPU | 2,479 | 443 | 22.8 | 8.9 |
| Qwen3-1.7B Q4 MNN CPU | 1,286 | 103 | 36.8 | 4.47 |
| Qwen3-1.7B Q4_0 llama.cpp CPU | 2,140 | 144 | 34.9 | 5.89 |
| Qwen3-1.7B Q4_0 llama.cpp GPU | 3,113 | 729 | 31.4 | 6.94 |
| Qwen3-1.7B Q4 MNN GPU | 1,443 | 486 | 25.6 | 6.01 |
| Qwen3.5-0.8B F16 llama.cpp GPU | 4,685 | 847 | 35 | 6.13 |
| Qwen3.5-0.8B F16 MNN CPU | 3,068 | 250 | 34.5 | 5.03 |
| Qwen3.5-0.8B F16 llama.cpp CPU | 1,641 | 61 | 32.2 | 7.98 |
| Qwen3.5-0.8B Q8 MNN CPU | 940 | 356 | 69.2 | 2.5 |
| Qwen3.5-0.8B Q8_0 llama.cpp CPU | 1,735 | 316 | 59.6 | 3.29 |
| Qwen3.5-0.8B Q8_0 llama.cpp GPU | 2,273 | 1,041 | 53 | 4.11 |
| Qwen3.5-0.8B Q8 MNN GPU | 1,108 | 982 | 52.6 | 3.49 |
| Qwen3.5-0.8B Q4 MNN CPU | 568 | 337 | 80 | 1.77 |
| Qwen3.5-0.8B Q4 MNN GPU | 733 | 1,292 | 75.9 | 1.92 |
| Qwen3.5-0.8B Q4_0 llama.cpp GPU | 1,883 | 1,120 | 61.4 | 2.8 |
| Qwen3.5-0.8B Q4_0 llama.cpp CPU | 1,115 | 307 | 60.1 | 2.93 |
| Qwen3-0.6B F16 llama.cpp GPU | 4,464 | 627 | 41.2 | 5.02 |
| Qwen3-0.6B F16 llama.cpp CPU | 1,626 | 67.2 | 38.4 | 6.77 |
| Qwen3-0.6B F16 MNN CPU | 2,081 | 184 | 37.3 | 4.61 |
| Qwen3-0.6B Q8_0 llama.cpp CPU | 1,291 | 315 | 67.8 | 2.74 |
| Qwen3-0.6B Q8 MNN CPU | 1,029 | 424 | 66.4 | 2.52 |
| Qwen3-0.6B Q8_0 llama.cpp GPU | 2,017 | 472 | 57.6 | 3.43 |
| Qwen3-0.6B Q8 MNN GPU | 1,002 | 1,178 | 25.6 | 4.17 |
| Qwen3-0.6B Q4 MNN CPU | 589 | 398 | 79 | 1.83 |
| Qwen3-0.6B Q4_0 llama.cpp CPU | 833 | 309 | 72 | 2.32 |
| Qwen3-0.6B Q4_0 llama.cpp GPU | 1,552 | 1,680 | 61.7 | 3.21 |
| Qwen3-0.6B Q4 MNN GPU | 707 | 1,252 | 32 | 2.93 |
| SmolLM2-360M F16 llama.cpp GPU | 2,225 | 901 | 59 | 3.35 |
| SmolLM2-360M F16 MNN CPU | 1,035 | 326 | 58.4 | 2.86 |
| SmolLM2-360M F16 llama.cpp CPU | 779 | 95.5 | 50.3 | 4.02 |
| SmolLM2-360M Q8 MNN CPU | 509 | 524 | 99.6 | 1.48 |
| SmolLM2-360M Q8_0 llama.cpp CPU | 824 | 472 | 98.4 | 1.64 |
| SmolLM2-360M Q8_0 llama.cpp GPU | 1,326 | 679 | 79.6 | 2.48 |
| SmolLM2-360M Q8 MNN GPU | 624 | 1,562 | 37 | 2.94 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 509 | 456 | 125 | 1.21 |
| SmolLM2-360M Q4 MNN CPU | 340 | 488 | 115 | 1.13 |
| SmolLM2-360M Q4_0 llama.cpp GPU | 1,009 | 1,830 | 85.6 | 2.04 |
| SmolLM2-360M Q4 MNN GPU | 444 | 1,653 | 39.3 | 2.51 |
| Gemma3-270M F16 llama.cpp CPU | 602 | 282 | 81.8 | 2.28 |
| Gemma3-270M F16 MNN CPU | 1,528 | 861 | 67.9 | 2 |
| Gemma3-270M F16 llama.cpp GPU | 2,534 | 1,888 | 55.8 | 2.45 |
| Gemma3-270M Q8_0 llama.cpp CPU | 634 | 1,105 | 169 | 0.991 |
| Gemma3-270M Q8 MNN CPU | 694 | 1,329 | 101 | 1.27 |
| Gemma3-270M Q8_0 llama.cpp GPU | 1,591 | 1,551 | 84.6 | 1.76 |
| Gemma3-270M Q8 MNN GPU | 524 | 3,614 | 23.8 | 2.35 |
| Gemma3-270M Q4_0 llama.cpp CPU | 535 | 1,090 | 186 | 0.765 |
| Gemma3-270M Q4 MNN CPU | 285 | 1,278 | 116 | 0.924 |
| Gemma3-270M Q4_0 llama.cpp GPU | 1,538 | 2,875 | 73.2 | 1.64 |
| Gemma3-270M Q4 MNN GPU | 391 | 3,889 | 27.4 | 2.03 |
| SmolLM2-135M F16 MNN CPU | 352 | 845 | 127 | 0.853 |
| SmolLM2-135M F16 llama.cpp CPU | 309 | 260 | 119 | 1.48 |
| SmolLM2-135M F16 llama.cpp GPU | 1,265 | 2,430 | 97.5 | 1.46 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 326 | 1,045 | 226 | 0.624 |
| SmolLM2-135M Q8 MNN CPU | 238 | 1,087 | 185 | 0.781 |
| SmolLM2-135M Q8_0 llama.cpp GPU | 846 | 1,896 | 99.3 | 1.59 |
| SmolLM2-135M Q8 MNN GPU | 342 | 3,626 | 40 | 1.72 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 220 | 1,032 | 261 | 0.58 |
| SmolLM2-135M Q4 MNN CPU | 170 | 1,027 | 206 | 0.484 |
| SmolLM2-135M Q4_0 llama.cpp GPU | 791 | 3,634 | 93.2 | 1.48 |
| SmolLM2-135M Q4 MNN GPU | 274 | 3,666 | 42.2 | 1.62 |

</details>

<details><summary>Filtered out (21) and cannot run (11)</summary>

- **Peak memory over 6,000 MB (8):** Qwen3-1.7B F16 llama.cpp GPU (11,362 MB), Qwen3.5-2B F16 MNN CPU (6,475 MB), Qwen3.5-2B F16 llama.cpp GPU (10,039 MB), Qwen3-4B Q8_0 llama.cpp CPU (8,715 MB), Qwen3-4B Q8_0 llama.cpp GPU (9,544 MB), Qwen3-4B F16 llama.cpp CPU (8,212 MB), Qwen3-4B F16 llama.cpp GPU (18,196 MB), Qwen3.5-4B Q8_0 llama.cpp GPU (6,406 MB)
- **Prefill under 32 tokens/s (3):** Qwen3-1.7B F16 llama.cpp CPU (15.9), Qwen3.5-2B F16 llama.cpp CPU (23.5), Qwen3-4B F16 llama.cpp CPU (8.93)
- **Decode under 12 tokens/s (2):** Qwen3-4B F16 llama.cpp CPU (6.87), Qwen3-4B F16 llama.cpp GPU (7.42)
- **Energy over 10.1 J per request (21):** Qwen3-1.7B F16 llama.cpp CPU (19.2 J), Qwen3-1.7B F16 MNN CPU (12.4 J), Qwen3-1.7B F16 llama.cpp GPU (13.3 J), Qwen3.5-2B F16 llama.cpp CPU (19.2 J), Qwen3.5-2B F16 MNN CPU (13.3 J), Qwen3.5-2B F16 llama.cpp GPU (13.9 J), Qwen3-4B Q4_0 llama.cpp CPU (13.5 J), Qwen3-4B Q4 MNN CPU (11 J), Qwen3-4B Q4_0 llama.cpp GPU (14.5 J), Qwen3-4B Q4 MNN GPU (13.6 J), Qwen3-4B Q8_0 llama.cpp CPU (16.5 J), Qwen3-4B Q8_0 llama.cpp GPU (20.7 J), Qwen3-4B Q8 MNN GPU (21.3 J), Qwen3-4B F16 llama.cpp CPU (45.2 J), Qwen3-4B F16 llama.cpp GPU (31.3 J), Qwen3.5-4B Q4_0 llama.cpp CPU (14.5 J), Qwen3.5-4B Q4_0 llama.cpp GPU (13.5 J), Qwen3.5-4B Q4 MNN GPU (10.9 J), Qwen3.5-4B Q8 MNN CPU (17 J), Qwen3.5-4B Q8_0 llama.cpp GPU (19.2 J), Qwen3.5-4B Q8 MNN GPU (19.8 J)
- **Cannot run on this phone (11):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-2B F16 MNN GPU (crash/error (exit 139)), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM)

</details>

### E08

**Easy · OnePlus 15 · multiconer · Photo and notes library index** (overnight job): after install, tag the entities in the existing photo captions and notes (2,000 items). 22 prefilled + 35 answer tokens per request (153-token prefix cached); first token ≤ 5.4 s, answer done ≤ 10.8 s; 2,000 requests ≤ 25% of a charge a night.

Limits: peak memory ≤ 7,600 MB · prefill ≥ 4.07 tokens/s · decode ≥ 7 tokens/s · energy ≤ 12.6 J per request.

**Pick: Qwen3.5-4B Q4, MNN, GPU** (3,040 MB, 275 / 21.7 tokens/s, 8.42 J). Kept 81 of 104 configurations (78%); 12 filtered out; 11 cannot run on this phone. The Factory's most accurate multiconer student (0.6532 micro-F1, Qwen3-4B-Instruct-2507 Q8_0) **does not fit** under these limits.

![E08](figures/scenarios/E08.png)

<details><summary>Kept pool (81), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-4B Q4 MNN GPU **(pick)** | 3,040 | 275 | 21.7 | 8.42 |
| Qwen3.5-4B Q4 MNN CPU | 2,609 | 62.5 | 16.9 | 7.4 |
| Qwen3.5-4B Q4_0 llama.cpp CPU | 5,263 | 59.8 | 15.9 | 11.2 |
| Qwen3.5-4B Q4_0 llama.cpp GPU | 4,633 | 281 | 14.5 | 10.4 |
| Qwen3-4B Q4 MNN GPU | 2,964 | 191 | 19.7 | 10.5 |
| Qwen3-4B Q4 MNN CPU | 2,772 | 41 | 16.8 | 8.42 |
| Qwen3-4B Q4_0 llama.cpp GPU | 5,647 | 315 | 16.7 | 11.2 |
| Qwen3-4B Q4_0 llama.cpp CPU | 4,561 | 56.4 | 16.3 | 10.4 |
| Qwen3.5-2B F16 MNN CPU | 6,475 | 113 | 14.1 | 10.3 |
| Qwen3.5-2B Q8 MNN CPU | 2,206 | 169 | 31.4 | 5.37 |
| Qwen3.5-2B Q8_0 llama.cpp CPU | 4,142 | 159 | 29.3 | 5.75 |
| Qwen3.5-2B Q8_0 llama.cpp GPU | 4,157 | 551 | 27.6 | 6.81 |
| Qwen3.5-2B Q8 MNN GPU | 2,810 | 458 | 26 | 6.61 |
| Qwen3.5-2B Q4 MNN GPU | 1,470 | 669 | 43.2 | 3.64 |
| Qwen3.5-2B Q4_0 llama.cpp GPU | 2,980 | 641 | 38.1 | 4.83 |
| Qwen3.5-2B Q4 MNN CPU | 1,512 | 158 | 37.2 | 3.69 |
| Qwen3.5-2B Q4_0 llama.cpp CPU | 2,523 | 150 | 32.7 | 5.05 |
| Qwen3-1.7B F16 MNN CPU | 5,220 | 79.4 | 13.6 | 9.52 |
| Qwen3-1.7B Q8_0 llama.cpp CPU | 3,520 | 150 | 30.8 | 5.3 |
| Qwen3-1.7B Q8 MNN CPU | 2,716 | 136 | 29.6 | 5.64 |
| Qwen3-1.7B Q8_0 llama.cpp GPU | 5,169 | 164 | 28.1 | 6.99 |
| Qwen3-1.7B Q8 MNN GPU | 2,479 | 443 | 22.8 | 6.89 |
| Qwen3-1.7B Q4 MNN CPU | 1,286 | 103 | 36.8 | 3.42 |
| Qwen3-1.7B Q4_0 llama.cpp CPU | 2,140 | 144 | 34.9 | 4.54 |
| Qwen3-1.7B Q4_0 llama.cpp GPU | 3,113 | 729 | 31.4 | 5.37 |
| Qwen3-1.7B Q4 MNN GPU | 1,443 | 486 | 25.6 | 4.64 |
| Qwen3.5-0.8B F16 llama.cpp GPU | 4,685 | 847 | 35 | 4.76 |
| Qwen3.5-0.8B F16 MNN CPU | 3,068 | 250 | 34.5 | 3.89 |
| Qwen3.5-0.8B F16 llama.cpp CPU | 1,641 | 61 | 32.2 | 6.09 |
| Qwen3.5-0.8B Q8 MNN CPU | 940 | 356 | 69.2 | 1.93 |
| Qwen3.5-0.8B Q8_0 llama.cpp CPU | 1,735 | 316 | 59.6 | 2.54 |
| Qwen3.5-0.8B Q8_0 llama.cpp GPU | 2,273 | 1,041 | 53 | 3.19 |
| Qwen3.5-0.8B Q8 MNN GPU | 1,108 | 982 | 52.6 | 2.7 |
| Qwen3.5-0.8B Q4 MNN CPU | 568 | 337 | 80 | 1.36 |
| Qwen3.5-0.8B Q4 MNN GPU | 733 | 1,292 | 75.9 | 1.49 |
| Qwen3.5-0.8B Q4_0 llama.cpp GPU | 1,883 | 1,120 | 61.4 | 2.17 |
| Qwen3.5-0.8B Q4_0 llama.cpp CPU | 1,115 | 307 | 60.1 | 2.26 |
| Qwen3-0.6B F16 llama.cpp GPU | 4,464 | 627 | 41.2 | 3.89 |
| Qwen3-0.6B F16 llama.cpp CPU | 1,626 | 67.2 | 38.4 | 5.15 |
| Qwen3-0.6B F16 MNN CPU | 2,081 | 184 | 37.3 | 3.56 |
| Qwen3-0.6B Q8_0 llama.cpp CPU | 1,291 | 315 | 67.8 | 2.11 |
| Qwen3-0.6B Q8 MNN CPU | 1,029 | 424 | 66.4 | 1.94 |
| Qwen3-0.6B Q8_0 llama.cpp GPU | 2,017 | 472 | 57.6 | 2.66 |
| Qwen3-0.6B Q8 MNN GPU | 1,002 | 1,178 | 25.6 | 3.23 |
| Qwen3-0.6B Q4 MNN CPU | 589 | 398 | 79 | 1.41 |
| Qwen3-0.6B Q4_0 llama.cpp CPU | 833 | 309 | 72 | 1.79 |
| Qwen3-0.6B Q4_0 llama.cpp GPU | 1,552 | 1,680 | 61.7 | 2.49 |
| Qwen3-0.6B Q4 MNN GPU | 707 | 1,252 | 32 | 2.27 |
| SmolLM2-360M F16 llama.cpp GPU | 2,225 | 901 | 59 | 2.6 |
| SmolLM2-360M F16 MNN CPU | 1,035 | 326 | 58.4 | 2.2 |
| SmolLM2-360M F16 llama.cpp CPU | 779 | 95.5 | 50.3 | 3.05 |
| SmolLM2-360M Q8 MNN CPU | 509 | 524 | 99.6 | 1.14 |
| SmolLM2-360M Q8_0 llama.cpp CPU | 824 | 472 | 98.4 | 1.26 |
| SmolLM2-360M Q8_0 llama.cpp GPU | 1,326 | 679 | 79.6 | 1.92 |
| SmolLM2-360M Q8 MNN GPU | 624 | 1,562 | 37 | 2.28 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 509 | 456 | 125 | 0.933 |
| SmolLM2-360M Q4 MNN CPU | 340 | 488 | 115 | 0.869 |
| SmolLM2-360M Q4_0 llama.cpp GPU | 1,009 | 1,830 | 85.6 | 1.58 |
| SmolLM2-360M Q4 MNN GPU | 444 | 1,653 | 39.3 | 1.94 |
| Gemma3-270M F16 llama.cpp CPU | 602 | 282 | 81.8 | 1.75 |
| Gemma3-270M F16 MNN CPU | 1,528 | 861 | 67.9 | 1.55 |
| Gemma3-270M F16 llama.cpp GPU | 2,534 | 1,888 | 55.8 | 1.9 |
| Gemma3-270M Q8_0 llama.cpp CPU | 634 | 1,105 | 169 | 0.765 |
| Gemma3-270M Q8 MNN CPU | 694 | 1,329 | 101 | 0.986 |
| Gemma3-270M Q8_0 llama.cpp GPU | 1,591 | 1,551 | 84.6 | 1.37 |
| Gemma3-270M Q8 MNN GPU | 524 | 3,614 | 23.8 | 1.82 |
| Gemma3-270M Q4_0 llama.cpp CPU | 535 | 1,090 | 186 | 0.59 |
| Gemma3-270M Q4 MNN CPU | 285 | 1,278 | 116 | 0.715 |
| Gemma3-270M Q4_0 llama.cpp GPU | 1,538 | 2,875 | 73.2 | 1.27 |
| Gemma3-270M Q4 MNN GPU | 391 | 3,889 | 27.4 | 1.57 |
| SmolLM2-135M F16 MNN CPU | 352 | 845 | 127 | 0.658 |
| SmolLM2-135M F16 llama.cpp CPU | 309 | 260 | 119 | 1.13 |
| SmolLM2-135M F16 llama.cpp GPU | 1,265 | 2,430 | 97.5 | 1.13 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 326 | 1,045 | 226 | 0.482 |
| SmolLM2-135M Q8 MNN CPU | 238 | 1,087 | 185 | 0.603 |
| SmolLM2-135M Q8_0 llama.cpp GPU | 846 | 1,896 | 99.3 | 1.23 |
| SmolLM2-135M Q8 MNN GPU | 342 | 3,626 | 40 | 1.33 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 220 | 1,032 | 261 | 0.448 |
| SmolLM2-135M Q4 MNN CPU | 170 | 1,027 | 206 | 0.373 |
| SmolLM2-135M Q4_0 llama.cpp GPU | 791 | 3,634 | 93.2 | 1.14 |
| SmolLM2-135M Q4 MNN GPU | 274 | 3,666 | 42.2 | 1.26 |

</details>

<details><summary>Filtered out (12) and cannot run (11)</summary>

- **Peak memory over 7,600 MB (6):** Qwen3-1.7B F16 llama.cpp GPU (11,362 MB), Qwen3.5-2B F16 llama.cpp GPU (10,039 MB), Qwen3-4B Q8_0 llama.cpp CPU (8,715 MB), Qwen3-4B Q8_0 llama.cpp GPU (9,544 MB), Qwen3-4B F16 llama.cpp CPU (8,212 MB), Qwen3-4B F16 llama.cpp GPU (18,196 MB)
- **Decode under 7 tokens/s (1):** Qwen3-4B F16 llama.cpp CPU (6.87)
- **Energy over 12.6 J per request (10):** Qwen3-1.7B F16 llama.cpp CPU (14.5 J), Qwen3.5-2B F16 llama.cpp CPU (14.7 J), Qwen3-4B Q8_0 llama.cpp CPU (12.7 J), Qwen3-4B Q8_0 llama.cpp GPU (16 J), Qwen3-4B Q8 MNN GPU (16.5 J), Qwen3-4B F16 llama.cpp CPU (34.3 J), Qwen3-4B F16 llama.cpp GPU (24.2 J), Qwen3.5-4B Q8 MNN CPU (13 J), Qwen3.5-4B Q8_0 llama.cpp GPU (14.8 J), Qwen3.5-4B Q8 MNN GPU (15.3 J)
- **Cannot run on this phone (11):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-2B F16 MNN GPU (crash/error (exit 139)), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM)

</details>

### E09

**Easy · OnePlus 15 · topv2 · Reminders and weather app** (dedicated app): an assistant app for reminders and weather that parses requests on the device. 17 prefilled + 40 answer tokens per request (876-token prefix cached); first token ≤ 1 s, answer done ≤ 5 s; 20 requests ≤ 1% of a charge a day.

Limits: peak memory ≤ 6,000 MB · prefill ≥ 17 tokens/s · decode ≥ 10 tokens/s · energy ≤ 50.6 J per request.

**Pick: Qwen3.5-4B Q8, MNN, CPU** (5,368 MB, 67.6 / 14.2 tokens/s, 14.3 J). Kept 84 of 104 configurations (81%); 9 filtered out; 11 cannot run on this phone. The Factory's most accurate topv2 student (0.5990 exact match, Qwen3-4B-Instruct-2507 Q8_0) fits under these limits.

![E09](figures/scenarios/E09.png)

<details><summary>Kept pool (84), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-4B Q8 MNN CPU **(pick)** | 5,368 | 67.6 | 14.2 | 14.3 |
| Qwen3.5-4B Q8 MNN GPU | 5,599 | 204 | 13.4 | 17.3 |
| Qwen3.5-4B Q4 MNN GPU | 3,053 | 275 | 21.7 | 9.5 |
| Qwen3.5-4B Q4 MNN CPU | 2,622 | 62.5 | 16.9 | 8.11 |
| Qwen3.5-4B Q4_0 llama.cpp CPU | 5,276 | 59.8 | 15.9 | 12.5 |
| Qwen3.5-4B Q4_0 llama.cpp GPU | 4,646 | 281 | 14.5 | 11.8 |
| Qwen3-4B Q8 MNN GPU | 5,035 | 180 | 12.6 | 18.5 |
| Qwen3-4B Q4 MNN GPU | 3,024 | 191 | 19.7 | 11.7 |
| Qwen3-4B Q4 MNN CPU | 2,832 | 41 | 16.8 | 9.13 |
| Qwen3-4B Q4_0 llama.cpp GPU | 5,706 | 315 | 16.7 | 12.7 |
| Qwen3-4B Q4_0 llama.cpp CPU | 4,621 | 56.4 | 16.3 | 11.6 |
| Qwen3.5-2B F16 llama.cpp CPU | 3,912 | 23.5 | 14.7 | 15.9 |
| Qwen3.5-2B Q8 MNN CPU | 2,211 | 169 | 31.4 | 6 |
| Qwen3.5-2B Q8_0 llama.cpp CPU | 4,147 | 159 | 29.3 | 6.45 |
| Qwen3.5-2B Q8_0 llama.cpp GPU | 4,161 | 551 | 27.6 | 7.71 |
| Qwen3.5-2B Q8 MNN GPU | 2,815 | 458 | 26 | 7.49 |
| Qwen3.5-2B Q4 MNN GPU | 1,475 | 669 | 43.2 | 4.12 |
| Qwen3.5-2B Q4_0 llama.cpp GPU | 2,985 | 641 | 38.1 | 5.45 |
| Qwen3.5-2B Q4 MNN CPU | 1,517 | 158 | 37.2 | 4.09 |
| Qwen3.5-2B Q4_0 llama.cpp CPU | 2,528 | 150 | 32.7 | 5.66 |
| Qwen3-1.7B F16 MNN CPU | 5,266 | 79.4 | 13.6 | 10.6 |
| Qwen3-1.7B Q8_0 llama.cpp CPU | 3,566 | 150 | 30.8 | 5.92 |
| Qwen3-1.7B Q8 MNN CPU | 2,762 | 136 | 29.6 | 6.27 |
| Qwen3-1.7B Q8_0 llama.cpp GPU | 5,216 | 164 | 28.1 | 7.86 |
| Qwen3-1.7B Q8 MNN GPU | 2,525 | 443 | 22.8 | 7.79 |
| Qwen3-1.7B Q4 MNN CPU | 1,332 | 103 | 36.8 | 3.75 |
| Qwen3-1.7B Q4_0 llama.cpp CPU | 2,186 | 144 | 34.9 | 5.08 |
| Qwen3-1.7B Q4_0 llama.cpp GPU | 3,159 | 729 | 31.4 | 6.07 |
| Qwen3-1.7B Q4 MNN GPU | 1,489 | 486 | 25.6 | 5.23 |
| Qwen3.5-0.8B F16 llama.cpp GPU | 4,690 | 847 | 35 | 5.41 |
| Qwen3.5-0.8B F16 MNN CPU | 3,073 | 250 | 34.5 | 4.36 |
| Qwen3.5-0.8B F16 llama.cpp CPU | 1,646 | 61 | 32.2 | 6.62 |
| Qwen3.5-0.8B Q8 MNN CPU | 944 | 356 | 69.2 | 2.16 |
| Qwen3.5-0.8B Q8_0 llama.cpp CPU | 1,740 | 316 | 59.6 | 2.85 |
| Qwen3.5-0.8B Q8_0 llama.cpp GPU | 2,278 | 1,041 | 53 | 3.62 |
| Qwen3.5-0.8B Q8 MNN GPU | 1,113 | 982 | 52.6 | 3.05 |
| Qwen3.5-0.8B Q4 MNN CPU | 573 | 337 | 80 | 1.51 |
| Qwen3.5-0.8B Q4 MNN GPU | 738 | 1,292 | 75.9 | 1.68 |
| Qwen3.5-0.8B Q4_0 llama.cpp GPU | 1,888 | 1,120 | 61.4 | 2.45 |
| Qwen3.5-0.8B Q4_0 llama.cpp CPU | 1,120 | 307 | 60.1 | 2.53 |
| Qwen3-0.6B F16 llama.cpp GPU | 4,510 | 627 | 41.2 | 4.41 |
| Qwen3-0.6B F16 llama.cpp CPU | 1,672 | 67.2 | 38.4 | 5.57 |
| Qwen3-0.6B F16 MNN CPU | 2,127 | 184 | 37.3 | 3.98 |
| Qwen3-0.6B Q8_0 llama.cpp CPU | 1,337 | 315 | 67.8 | 2.35 |
| Qwen3-0.6B Q8 MNN CPU | 1,075 | 424 | 66.4 | 2.17 |
| Qwen3-0.6B Q8_0 llama.cpp GPU | 2,064 | 472 | 57.6 | 3 |
| Qwen3-0.6B Q8 MNN GPU | 1,048 | 1,178 | 25.6 | 3.66 |
| Qwen3-0.6B Q4 MNN CPU | 635 | 398 | 79 | 1.56 |
| Qwen3-0.6B Q4_0 llama.cpp CPU | 879 | 309 | 72 | 1.99 |
| Qwen3-0.6B Q4_0 llama.cpp GPU | 1,598 | 1,680 | 61.7 | 2.83 |
| Qwen3-0.6B Q4 MNN GPU | 753 | 1,252 | 32 | 2.57 |
| SmolLM2-360M F16 llama.cpp GPU | 2,242 | 901 | 59 | 2.94 |
| SmolLM2-360M F16 MNN CPU | 1,051 | 326 | 58.4 | 2.46 |
| SmolLM2-360M F16 llama.cpp CPU | 796 | 95.5 | 50.3 | 3.29 |
| SmolLM2-360M Q8 MNN CPU | 525 | 524 | 99.6 | 1.27 |
| SmolLM2-360M Q8_0 llama.cpp CPU | 841 | 472 | 98.4 | 1.4 |
| SmolLM2-360M Q8_0 llama.cpp GPU | 1,343 | 679 | 79.6 | 2.17 |
| SmolLM2-360M Q8 MNN GPU | 640 | 1,562 | 37 | 2.59 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 525 | 456 | 125 | 1.03 |
| SmolLM2-360M Q4 MNN CPU | 356 | 488 | 115 | 0.965 |
| SmolLM2-360M Q4_0 llama.cpp GPU | 1,025 | 1,830 | 85.6 | 1.79 |
| SmolLM2-360M Q4 MNN GPU | 460 | 1,653 | 39.3 | 2.2 |
| Gemma3-270M F16 llama.cpp CPU | 603 | 282 | 81.8 | 1.93 |
| Gemma3-270M F16 MNN CPU | 1,529 | 861 | 67.9 | 1.75 |
| Gemma3-270M F16 llama.cpp GPU | 2,536 | 1,888 | 55.8 | 2.16 |
| Gemma3-270M Q8_0 llama.cpp CPU | 636 | 1,105 | 169 | 0.859 |
| Gemma3-270M Q8 MNN CPU | 695 | 1,329 | 101 | 1.11 |
| Gemma3-270M Q8_0 llama.cpp GPU | 1,592 | 1,551 | 84.6 | 1.55 |
| Gemma3-270M Q8 MNN GPU | 526 | 3,614 | 23.8 | 2.08 |
| Gemma3-270M Q4_0 llama.cpp CPU | 536 | 1,090 | 186 | 0.66 |
| Gemma3-270M Q4 MNN CPU | 286 | 1,278 | 116 | 0.806 |
| Gemma3-270M Q4_0 llama.cpp GPU | 1,539 | 2,875 | 73.2 | 1.44 |
| Gemma3-270M Q4 MNN GPU | 392 | 3,889 | 27.4 | 1.79 |
| SmolLM2-135M F16 MNN CPU | 362 | 845 | 127 | 0.736 |
| SmolLM2-135M F16 llama.cpp CPU | 319 | 260 | 119 | 1.22 |
| SmolLM2-135M F16 llama.cpp GPU | 1,274 | 2,430 | 97.5 | 1.28 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 335 | 1,045 | 226 | 0.539 |
| SmolLM2-135M Q8 MNN CPU | 247 | 1,087 | 185 | 0.676 |
| SmolLM2-135M Q8_0 llama.cpp GPU | 855 | 1,896 | 99.3 | 1.39 |
| SmolLM2-135M Q8 MNN GPU | 351 | 3,626 | 40 | 1.52 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 229 | 1,032 | 261 | 0.501 |
| SmolLM2-135M Q4 MNN CPU | 179 | 1,027 | 206 | 0.416 |
| SmolLM2-135M Q4_0 llama.cpp GPU | 800 | 3,634 | 93.2 | 1.3 |
| SmolLM2-135M Q4 MNN GPU | 283 | 3,666 | 42.2 | 1.43 |

</details>

<details><summary>Filtered out (9) and cannot run (11)</summary>

- **Peak memory over 6,000 MB (8):** Qwen3-1.7B F16 llama.cpp GPU (11,408 MB), Qwen3.5-2B F16 MNN CPU (6,480 MB), Qwen3.5-2B F16 llama.cpp GPU (10,044 MB), Qwen3-4B Q8_0 llama.cpp CPU (8,774 MB), Qwen3-4B Q8_0 llama.cpp GPU (9,603 MB), Qwen3-4B F16 llama.cpp CPU (8,272 MB), Qwen3-4B F16 llama.cpp GPU (18,255 MB), Qwen3.5-4B Q8_0 llama.cpp GPU (6,419 MB)
- **Prefill under 17 tokens/s (2):** Qwen3-1.7B F16 llama.cpp CPU (15.9), Qwen3-4B F16 llama.cpp CPU (8.93)
- **Decode under 10 tokens/s (2):** Qwen3-4B F16 llama.cpp CPU (6.87), Qwen3-4B F16 llama.cpp GPU (7.42)
- **Cannot run on this phone (11):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-2B F16 MNN GPU (crash/error (exit 139)), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM)

</details>

### E10

**Easy · OnePlus 8 Pro · goemotions · Keyboard mood insights** (overnight job): an opt-in keyboard feature: tag the messages the user typed that day, for a mood summary in the morning. 57 prefilled + 5 answer tokens per request (85-token prefix cached); first token ≤ 30 s, answer done ≤ 60 s; 100 requests ≤ 25% of a charge a night.

Limits: peak memory ≤ 5,800 MB · prefill ≥ 1.9 tokens/s · decode ≥ 1 tokens/s · energy ≤ 157 J per request.

**Pick: Qwen3.5-4B Q4, MNN, CPU** (2,875 MB, 29.6 / 9.25 tokens/s, 12.1 J). Kept 72 of 104 configurations (69%); 7 filtered out; 25 cannot run on this phone. The Factory's most accurate goemotions student (0.5979 Ekman macro-F1, Qwen3-4B-Instruct-2507 Q8_0) fits under these limits.

![E10](figures/scenarios/E10.png)

<details><summary>Kept pool (72), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-4B Q4 MNN CPU **(pick)** | 2,875 | 29.6 | 9.25 | 12.1 |
| Qwen3.5-4B Q4_0 llama.cpp CPU | 5,264 | 39.8 | 8.01 | 12.7 |
| Qwen3.5-4B Q4 MNN GPU | 2,655 | 39.5 | 7.07 | 6.63 |
| Qwen3-4B Q8 MNN CPU | 5,065 | 31 | 4.85 | 17.6 |
| Qwen3-4B Q4_0 llama.cpp CPU | 4,560 | 41.1 | 8.93 | 11.9 |
| Qwen3-4B Q4 MNN CPU | 2,755 | 32.1 | 8.66 | 14.1 |
| Qwen3-4B Q4 MNN GPU | 2,580 | 31.1 | 6.33 | 9.15 |
| Qwen3-4B Q4_0 llama.cpp GPU | 5,216 | 10.9 | 1.66 | 17.4 |
| Qwen3.5-2B F16 llama.cpp CPU | 3,908 | 28.2 | 6.07 | 18.4 |
| Qwen3.5-2B Q8 MNN CPU | 2,974 | 81.6 | 11.2 | 6.6 |
| Qwen3.5-2B Q8_0 llama.cpp CPU | 4,141 | 94 | 10.6 | 7.55 |
| Qwen3.5-2B Q8 MNN GPU | 2,221 | 83.7 | 9.33 | 4.16 |
| Qwen3.5-2B Q4 MNN CPU | 1,218 | 77.9 | 20.7 | 5.12 |
| Qwen3.5-2B Q4_0 llama.cpp CPU | 2,523 | 98.8 | 17.4 | 5.33 |
| Qwen3.5-2B Q4 MNN GPU | 1,259 | 102 | 14.2 | 2.61 |
| Qwen3-1.7B F16 llama.cpp CPU | 4,196 | 27.4 | 6.88 | 18.1 |
| Qwen3-1.7B Q8_0 llama.cpp CPU | 3,678 | 96.8 | 12 | 7.11 |
| Qwen3-1.7B Q8 MNN CPU | 2,416 | 83.2 | 10.9 | 7.23 |
| Qwen3-1.7B Q8 MNN GPU | 2,072 | 73.8 | 8.38 | 5.04 |
| Qwen3-1.7B Q4_0 llama.cpp CPU | 2,140 | 99.3 | 21.1 | 4.92 |
| Qwen3-1.7B Q4 MNN CPU | 1,270 | 81.8 | 19.1 | 5.7 |
| Qwen3-1.7B Q4 MNN GPU | 1,211 | 77.3 | 9.06 | 3.7 |
| Qwen3-1.7B Q4_0 llama.cpp GPU | 2,753 | 28.9 | 2.58 | 6.92 |
| Qwen3.5-0.8B F16 MNN CPU | 2,906 | 153 | 14.4 | 4.37 |
| Qwen3.5-0.8B F16 llama.cpp CPU | 1,642 | 80.2 | 14.2 | 7.29 |
| Qwen3.5-0.8B Q8 MNN CPU | 926 | 182 | 26 | 2.87 |
| Qwen3.5-0.8B Q8_0 llama.cpp CPU | 1,735 | 204 | 23.1 | 3.37 |
| Qwen3.5-0.8B Q8 MNN GPU | 959 | 182 | 17.9 | 1.78 |
| Qwen3.5-0.8B Q4 MNN CPU | 550 | 167 | 45.9 | 2.28 |
| Qwen3.5-0.8B Q4_0 llama.cpp CPU | 1,114 | 207 | 34.8 | 2.66 |
| Qwen3.5-0.8B Q4 MNN GPU | 583 | 207 | 24.1 | 1.15 |
| Qwen3-0.6B F16 llama.cpp CPU | 1,626 | 99.5 | 18.3 | 6.09 |
| Qwen3-0.6B F16 MNN CPU | 1,811 | 168 | 16.5 | 3.8 |
| Qwen3-0.6B Q8_0 llama.cpp CPU | 1,440 | 259 | 30.3 | 2.47 |
| Qwen3-0.6B Q8 MNN CPU | 962 | 239 | 27.8 | 2.51 |
| Qwen3-0.6B Q8 MNN GPU | 844 | 213 | 8.89 | 1.88 |
| Qwen3-0.6B Q4_0 llama.cpp CPU | 833 | 261 | 48.2 | 2.02 |
| Qwen3-0.6B Q4 MNN CPU | 537 | 227 | 42.8 | 2 |
| Qwen3-0.6B Q4 MNN GPU | 546 | 214 | 9.15 | 1.49 |
| Qwen3-0.6B Q4_0 llama.cpp GPU | 1,315 | 35.1 | 3.49 | 4.68 |
| SmolLM2-360M F16 llama.cpp CPU | 779 | 161 | 30.3 | 4.01 |
| SmolLM2-360M F16 MNN CPU | 803 | 280 | 25.9 | 2.46 |
| SmolLM2-360M Q8_0 llama.cpp CPU | 825 | 377 | 51.2 | 1.67 |
| SmolLM2-360M Q8 MNN CPU | 492 | 342 | 44.6 | 1.63 |
| SmolLM2-360M Q8 MNN GPU | 514 | 298 | 9.25 | 1.33 |
| SmolLM2-360M Q8_0 llama.cpp GPU | 1,216 | 3.76 | 6.17 | 29 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 509 | 379 | 71.7 | 1.33 |
| SmolLM2-360M Q4 MNN CPU | 312 | 326 | 67.6 | 1.34 |
| SmolLM2-360M Q4 MNN GPU | 333 | 299 | 9.3 | 1.15 |
| SmolLM2-360M Q4_0 llama.cpp GPU | 901 | 58 | 9.02 | 2.53 |
| Gemma3-270M F16 llama.cpp CPU | 602 | 484 | 42.8 | 1.82 |
| Gemma3-270M F16 MNN CPU | 1,435 | 755 | 31.1 | 1.45 |
| Gemma3-270M F16 llama.cpp GPU | 1,886 | 6.2 | 6.35 | 17.9 |
| Gemma3-270M Q8_0 llama.cpp CPU | 634 | 1,013 | 70.4 | 0.877 |
| Gemma3-270M Q8 MNN CPU | 395 | 926 | 46.2 | 0.997 |
| Gemma3-270M Q8 MNN GPU | 430 | 736 | 8.35 | 0.873 |
| Gemma3-270M Q8_0 llama.cpp GPU | 1,478 | 11 | 6.11 | 10.3 |
| Gemma3-270M Q4_0 llama.cpp CPU | 534 | 1,015 | 84.3 | 0.739 |
| Gemma3-270M Q4 MNN CPU | 261 | 898 | 65.3 | 0.781 |
| Gemma3-270M Q4 MNN GPU | 295 | 746 | 8.27 | 0.783 |
| Gemma3-270M Q4_0 llama.cpp GPU | 1,429 | 77.8 | 7.09 | 2.08 |
| SmolLM2-135M F16 llama.cpp CPU | 310 | 448 | 75.5 | 1.52 |
| SmolLM2-135M F16 MNN CPU | 458 | 722 | 66 | 0.94 |
| SmolLM2-135M F16 llama.cpp GPU | 886 | 5.44 | 9.81 | 19.4 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 326 | 917 | 116 | 0.683 |
| SmolLM2-135M Q8 MNN CPU | 217 | 867 | 95 | 0.655 |
| SmolLM2-135M Q8 MNN GPU | 253 | 743 | 9.84 | 0.678 |
| SmolLM2-135M Q8_0 llama.cpp GPU | 734 | 11.4 | 9.26 | 9.93 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 220 | 919 | 150 | 0.572 |
| SmolLM2-135M Q4 MNN CPU | 152 | 836 | 138 | 0.537 |
| SmolLM2-135M Q4_0 llama.cpp GPU | 681 | 105 | 13.3 | 1.51 |
| SmolLM2-135M Q4 MNN GPU | 186 | 743 | 9.88 | 0.631 |

</details>

<details><summary>Filtered out (7) and cannot run (25)</summary>

- **Peak memory over 5,800 MB (1):** Qwen3.5-4B Q8 MNN GPU (5,968 MB)
- **Prefill under 1.9 tokens/s (3):** Qwen3-0.6B F16 llama.cpp GPU (1.43), Qwen3-1.7B Q8_0 llama.cpp GPU (0.88), Qwen3-1.7B F16 llama.cpp GPU (0.46)
- **Decode under 1 tokens/s (1):** Qwen3-4B Q8 MNN GPU (0.71)
- **No energy reading (5):** SmolLM2-360M F16 llama.cpp GPU, Qwen3-0.6B Q8_0 llama.cpp GPU, Qwen3-0.6B F16 llama.cpp GPU, Qwen3-1.7B Q8_0 llama.cpp GPU, Qwen3-1.7B F16 llama.cpp GPU
- **Cannot run on this phone (25):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B Q4_0 llama.cpp GPU (not run), Qwen3.5-0.8B Q8_0 llama.cpp GPU (not run), Qwen3.5-0.8B F16 llama.cpp GPU (not run), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN CPU (does not fit in RAM), Qwen3-1.7B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-2B Q4_0 llama.cpp GPU (not run), Qwen3.5-2B Q8_0 llama.cpp GPU (not run), Qwen3.5-2B F16 MNN CPU (does not fit in RAM), Qwen3.5-2B F16 llama.cpp GPU (not run), Qwen3.5-2B F16 MNN GPU (crash/error (exit 139)), Qwen3-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp GPU (crash/error (exit 1)), Qwen3-4B F16 llama.cpp CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 llama.cpp GPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (does not fit in RAM), Qwen3.5-4B Q4_0 llama.cpp GPU (not run), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3.5-4B Q8 MNN CPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp GPU (not run)

</details>

### E11

**Easy · Galaxy S23 · gec_bea19 · English journal corrections** (overnight job): correct the day's English journal entries of a learner, ready in the morning. 24 prefilled + 20 answer tokens per request (58-token prefix cached); first token ≤ 30 s, answer done ≤ 60 s; 60 requests ≤ 25% of a charge a night.

Limits: peak memory ≤ 3,500 MB · prefill ≥ 0.8 tokens/s · decode ≥ 1 tokens/s · energy ≤ 225 J per request.

**Pick: Qwen3.5-4B Q4, MNN, GPU** (3,033 MB, 115 / 15.3 tokens/s, 12.2 J). Kept 68 of 104 configurations (65%); 14 filtered out; 22 cannot run on this phone. The Factory's most accurate gec_bea19 student (0.5647 ERRANT F0.5, Qwen3-4B-Instruct-2507 Q8_0) **does not fit** under these limits.

![E11](figures/scenarios/E11.png)

<details><summary>Kept pool (68), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-4B Q4 MNN GPU **(pick)** | 3,033 | 115 | 15.3 | 12.2 |
| Qwen3.5-4B Q4 MNN CPU | 2,609 | 49.9 | 14.6 | 14.3 |
| Qwen3-4B Q4 MNN CPU | 2,782 | 53.5 | 14.1 | 14.7 |
| Qwen3-4B Q4 MNN GPU | 2,966 | 88.4 | 6.71 | 14.1 |
| Qwen3.5-2B Q8 MNN CPU | 2,685 | 128 | 20.9 | 9.52 |
| Qwen3.5-2B Q8 MNN GPU | 3,315 | 203 | 19 | 8.33 |
| Qwen3.5-2B Q4 MNN CPU | 1,236 | 134 | 34.1 | 7.03 |
| Qwen3.5-2B Q4 MNN GPU | 1,458 | 252 | 28 | 4.9 |
| Qwen3.5-2B Q4_0 llama.cpp CPU | 2,522 | 132 | 21.2 | 8.58 |
| Qwen3.5-2B Q4_0 llama.cpp GPU | 2,247 | 109 | 11.3 | 7.77 |
| Qwen3-1.7B Q8 MNN CPU | 2,397 | 132 | 20.4 | 9.05 |
| Qwen3-1.7B Q8 MNN GPU | 2,309 | 211 | 7.99 | 9.37 |
| Qwen3-1.7B Q4 MNN CPU | 1,290 | 138 | 31.3 | 6.97 |
| Qwen3-1.7B Q4_0 llama.cpp CPU | 2,140 | 119 | 24.4 | 7.78 |
| Qwen3-1.7B Q4_0 llama.cpp GPU | 3,069 | 107 | 12.2 | 7.88 |
| Qwen3-1.7B Q4 MNN GPU | 1,443 | 219 | 8.52 | 6.64 |
| Qwen3.5-0.8B F16 MNN CPU | 3,135 | 217 | 20.9 | 8.33 |
| Qwen3.5-0.8B F16 llama.cpp CPU | 1,641 | 26.4 | 13.7 | 15 |
| Qwen3.5-0.8B Q8 MNN CPU | 1,345 | 274 | 47 | 4.48 |
| Qwen3.5-0.8B Q8_0 llama.cpp CPU | 1,734 | 260 | 41.2 | 5.1 |
| Qwen3.5-0.8B Q8 MNN GPU | 1,083 | 379 | 35.1 | 3.88 |
| Qwen3.5-0.8B Q8_0 llama.cpp GPU | 2,164 | 163 | 15.2 | 6.19 |
| Qwen3.5-0.8B Q4 MNN CPU | 691 | 273 | 73.6 | 3 |
| Qwen3.5-0.8B Q4 MNN GPU | 712 | 454 | 46.1 | 2.36 |
| Qwen3.5-0.8B Q4_0 llama.cpp GPU | 1,310 | 157 | 13.4 | 5.52 |
| Qwen3-0.6B F16 MNN CPU | 1,721 | 240 | 26.5 | 7.29 |
| Qwen3-0.6B F16 llama.cpp CPU | 1,626 | 29.6 | 16.4 | 12.7 |
| Qwen3-0.6B Q8 MNN CPU | 856 | 368 | 49.8 | 4.05 |
| Qwen3-0.6B Q8_0 llama.cpp CPU | 1,390 | 216 | 47.1 | 4.46 |
| Qwen3-0.6B Q8_0 llama.cpp GPU | 1,970 | 6.29 | 26.5 | 16.8 |
| Qwen3-0.6B Q8 MNN GPU | 1,005 | 540 | 8.45 | 4.25 |
| Qwen3-0.6B Q4 MNN CPU | 548 | 371 | 72.7 | 2.92 |
| Qwen3-0.6B Q4_0 llama.cpp CPU | 832 | 232 | 49.8 | 3.93 |
| Qwen3-0.6B Q4_0 llama.cpp GPU | 1,506 | 133 | 14.9 | 4.41 |
| Qwen3-0.6B Q4 MNN GPU | 696 | 559 | 9.74 | 3.54 |
| SmolLM2-360M F16 MNN CPU | 826 | 405 | 40.8 | 4.45 |
| SmolLM2-360M F16 llama.cpp GPU | 2,179 | 7.69 | 26 | 14.3 |
| SmolLM2-360M F16 llama.cpp CPU | 779 | 42.1 | 25.9 | 8.85 |
| SmolLM2-360M Q8 MNN CPU | 499 | 553 | 79.9 | 2.54 |
| SmolLM2-360M Q8_0 llama.cpp CPU | 824 | 348 | 75.2 | 2.85 |
| SmolLM2-360M Q8_0 llama.cpp GPU | 1,324 | 8.9 | 31.6 | 11.9 |
| SmolLM2-360M Q8 MNN GPU | 614 | 735 | 8.56 | 3.52 |
| SmolLM2-360M Q4 MNN CPU | 323 | 554 | 115 | 1.86 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 508 | 366 | 95.2 | 2.19 |
| SmolLM2-360M Q4_0 llama.cpp GPU | 961 | 219 | 49.5 | 2.59 |
| SmolLM2-360M Q4 MNN GPU | 433 | 763 | 9.09 | 3 |
| Gemma3-270M F16 MNN CPU | 1,487 | 1,082 | 56.2 | 3.25 |
| Gemma3-270M F16 llama.cpp CPU | 601 | 127 | 38.4 | 5 |
| Gemma3-270M F16 llama.cpp GPU | 2,486 | 24.4 | 29.3 | 6.09 |
| Gemma3-270M Q8_0 llama.cpp CPU | 634 | 790 | 118 | 1.83 |
| Gemma3-270M Q8 MNN CPU | 567 | 1,465 | 82.2 | 2.27 |
| Gemma3-270M Q8_0 llama.cpp GPU | 1,546 | 26.8 | 35.6 | 4.99 |
| Gemma3-270M Q8 MNN GPU | 515 | 1,589 | 8.89 | 2.9 |
| Gemma3-270M Q4_0 llama.cpp CPU | 534 | 799 | 133 | 1.6 |
| Gemma3-270M Q4 MNN CPU | 273 | 1,511 | 108 | 1.73 |
| Gemma3-270M Q4_0 llama.cpp GPU | 1,498 | 361 | 33.3 | 2.1 |
| Gemma3-270M Q4 MNN GPU | 379 | 1,622 | 8.98 | 2.4 |
| SmolLM2-135M F16 MNN CPU | 340 | 976 | 112 | 1.68 |
| SmolLM2-135M F16 llama.cpp CPU | 309 | 120 | 68.5 | 3.43 |
| SmolLM2-135M F16 llama.cpp GPU | 1,221 | 23.3 | 64.7 | 5.76 |
| SmolLM2-135M Q8 MNN CPU | 230 | 1,509 | 175 | 1.14 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 326 | 786 | 169 | 1.24 |
| SmolLM2-135M Q8_0 llama.cpp GPU | 821 | 25.8 | 67.3 | 4.81 |
| SmolLM2-135M Q8 MNN GPU | 329 | 1,753 | 9.09 | 2.4 |
| SmolLM2-135M Q4 MNN CPU | 162 | 1,518 | 224 | 0.91 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 220 | 793 | 204 | 1.04 |
| SmolLM2-135M Q4_0 llama.cpp GPU | 747 | 410 | 39.6 | 1.63 |
| SmolLM2-135M Q4 MNN GPU | 259 | 1,725 | 9.13 | 2.11 |

</details>

<details><summary>Filtered out (14) and cannot run (22)</summary>

- **Peak memory over 3,500 MB (13):** Qwen3-0.6B F16 llama.cpp GPU (3,602 MB), Qwen3.5-0.8B F16 llama.cpp GPU (5,376 MB), Qwen3-1.7B Q8_0 llama.cpp CPU (3,787 MB), Qwen3-1.7B Q8_0 llama.cpp GPU (4,429 MB), Qwen3-1.7B F16 llama.cpp CPU (4,196 MB), Qwen3-1.7B F16 llama.cpp GPU (7,795 MB), Qwen3.5-2B Q8_0 llama.cpp CPU (4,141 MB), Qwen3.5-2B Q8_0 llama.cpp GPU (3,650 MB), Qwen3.5-2B F16 llama.cpp CPU (3,907 MB), Qwen3-4B Q4_0 llama.cpp CPU (4,513 MB), Qwen3-4B Q4_0 llama.cpp GPU (5,400 MB), Qwen3.5-4B Q4_0 llama.cpp CPU (4,893 MB), Qwen3.5-4B Q4_0 llama.cpp GPU (3,775 MB)
- **No energy reading (1):** Qwen3.5-0.8B Q4_0 llama.cpp CPU
- **Cannot run on this phone (22):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN CPU (does not fit in RAM), Qwen3-1.7B F16 MNN GPU (does not fit in RAM), Qwen3.5-2B F16 MNN CPU (does not fit in RAM), Qwen3.5-2B F16 llama.cpp GPU (crash/error (exit 1)), Qwen3.5-2B F16 MNN GPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp GPU (does not fit in RAM), Qwen3-4B Q8 MNN GPU (does not fit in RAM), Qwen3-4B F16 llama.cpp CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 llama.cpp GPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3.5-4B Q8 MNN CPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp GPU (does not fit in RAM), Qwen3.5-4B Q8 MNN GPU (does not fit in RAM)

</details>

### E12

**Easy · OnePlus 8 Pro · dialogsum · Overnight call summaries** (overnight job): the built-in dialer summarizes the day's recorded calls overnight. 175 prefilled + 40 answer tokens per request (30-token prefix cached); first token ≤ 30 s, answer done ≤ 60 s; 10 requests ≤ 25% of a charge a night.

Limits: peak memory ≤ 5,800 MB · prefill ≥ 5.83 tokens/s · decode ≥ 2 tokens/s · energy ≤ 1,566 J per request.

**Pick: Qwen3.5-4B Q4, MNN, CPU** (2,875 MB, 29.6 / 9.25 tokens/s, 54.8 J). Kept 69 of 104 configurations (66%); 10 filtered out; 25 cannot run on this phone. The Factory's most accurate dialogsum student (0.4817 ROUGE-L, Qwen3-4B-Instruct-2507 Q8_0) fits under these limits.

![E12](figures/scenarios/E12.png)

<details><summary>Kept pool (69), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-4B Q4 MNN CPU **(pick)** | 2,875 | 29.6 | 9.25 | 54.8 |
| Qwen3.5-4B Q4_0 llama.cpp CPU | 5,264 | 39.8 | 8.01 | 59.8 |
| Qwen3.5-4B Q4 MNN GPU | 2,655 | 39.5 | 7.07 | 35.9 |
| Qwen3-4B Q8 MNN CPU | 5,065 | 31 | 4.85 | 87.3 |
| Qwen3-4B Q4_0 llama.cpp CPU | 4,560 | 41.1 | 8.93 | 55 |
| Qwen3-4B Q4 MNN CPU | 2,755 | 32.1 | 8.66 | 62.7 |
| Qwen3-4B Q4 MNN GPU | 2,580 | 31.1 | 6.33 | 45.1 |
| Qwen3.5-2B F16 llama.cpp CPU | 3,908 | 28.2 | 6.07 | 83.7 |
| Qwen3.5-2B Q8 MNN CPU | 2,974 | 81.6 | 11.2 | 34.2 |
| Qwen3.5-2B Q8_0 llama.cpp CPU | 4,141 | 94 | 10.6 | 38.7 |
| Qwen3.5-2B Q8 MNN GPU | 2,221 | 83.7 | 9.33 | 24.2 |
| Qwen3.5-2B Q4 MNN CPU | 1,218 | 77.9 | 20.7 | 23.7 |
| Qwen3.5-2B Q4_0 llama.cpp CPU | 2,523 | 98.8 | 17.4 | 26.4 |
| Qwen3.5-2B Q4 MNN GPU | 1,259 | 102 | 14.2 | 14.7 |
| Qwen3-1.7B F16 llama.cpp CPU | 4,196 | 27.4 | 6.88 | 79.8 |
| Qwen3-1.7B Q8_0 llama.cpp CPU | 3,678 | 96.8 | 12 | 35.7 |
| Qwen3-1.7B Q8 MNN CPU | 2,416 | 83.2 | 10.9 | 36.7 |
| Qwen3-1.7B Q8 MNN GPU | 2,072 | 73.8 | 8.38 | 27.7 |
| Qwen3-1.7B Q4_0 llama.cpp CPU | 2,140 | 99.3 | 21.1 | 23.9 |
| Qwen3-1.7B Q4 MNN CPU | 1,270 | 81.8 | 19.1 | 26.2 |
| Qwen3-1.7B Q4 MNN GPU | 1,211 | 77.3 | 9.06 | 19.4 |
| Qwen3-1.7B Q4_0 llama.cpp GPU | 2,753 | 28.9 | 2.58 | 35.5 |
| Qwen3.5-0.8B F16 MNN CPU | 2,906 | 153 | 14.4 | 24.4 |
| Qwen3.5-0.8B F16 llama.cpp CPU | 1,642 | 80.2 | 14.2 | 34.4 |
| Qwen3.5-0.8B Q8 MNN CPU | 926 | 182 | 26 | 14.6 |
| Qwen3.5-0.8B Q8_0 llama.cpp CPU | 1,735 | 204 | 23.1 | 17.5 |
| Qwen3.5-0.8B Q8 MNN GPU | 959 | 182 | 17.9 | 10.4 |
| Qwen3.5-0.8B Q4 MNN CPU | 550 | 167 | 45.9 | 10.3 |
| Qwen3.5-0.8B Q4_0 llama.cpp CPU | 1,114 | 207 | 34.8 | 13.2 |
| Qwen3.5-0.8B Q4 MNN GPU | 583 | 207 | 24.1 | 6.47 |
| Qwen3-0.6B F16 llama.cpp CPU | 1,626 | 99.5 | 18.3 | 28.1 |
| Qwen3-0.6B F16 MNN CPU | 1,811 | 168 | 16.5 | 21.1 |
| Qwen3-0.6B Q8_0 llama.cpp CPU | 1,440 | 259 | 30.3 | 12.8 |
| Qwen3-0.6B Q8 MNN CPU | 962 | 239 | 27.8 | 13.4 |
| Qwen3-0.6B Q8 MNN GPU | 844 | 213 | 8.89 | 11.3 |
| Qwen3-0.6B Q4_0 llama.cpp CPU | 833 | 261 | 48.2 | 10.1 |
| Qwen3-0.6B Q4 MNN CPU | 537 | 227 | 42.8 | 9.69 |
| Qwen3-0.6B Q4 MNN GPU | 546 | 214 | 9.15 | 8.59 |
| Qwen3-0.6B Q4_0 llama.cpp GPU | 1,315 | 35.1 | 3.49 | 23.1 |
| SmolLM2-360M F16 llama.cpp CPU | 779 | 161 | 30.3 | 17.9 |
| SmolLM2-360M F16 MNN CPU | 803 | 280 | 25.9 | 13.4 |
| SmolLM2-360M Q8_0 llama.cpp CPU | 825 | 377 | 51.2 | 8.39 |
| SmolLM2-360M Q8 MNN CPU | 492 | 342 | 44.6 | 8.53 |
| SmolLM2-360M Q8 MNN GPU | 514 | 298 | 9.25 | 8.12 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 509 | 379 | 71.7 | 6.42 |
| SmolLM2-360M Q4 MNN CPU | 312 | 326 | 67.6 | 6.43 |
| SmolLM2-360M Q4 MNN GPU | 333 | 299 | 9.3 | 6.82 |
| SmolLM2-360M Q4_0 llama.cpp GPU | 901 | 58 | 9.02 | 11.9 |
| Gemma3-270M F16 llama.cpp CPU | 602 | 484 | 42.8 | 9.6 |
| Gemma3-270M F16 MNN CPU | 1,435 | 755 | 31.1 | 9.33 |
| Gemma3-270M F16 llama.cpp GPU | 1,886 | 6.2 | 6.35 | 61.6 |
| Gemma3-270M Q8_0 llama.cpp CPU | 634 | 1,013 | 70.4 | 5.19 |
| Gemma3-270M Q8 MNN CPU | 395 | 926 | 46.2 | 6.25 |
| Gemma3-270M Q8 MNN GPU | 430 | 736 | 8.35 | 6.11 |
| Gemma3-270M Q8_0 llama.cpp GPU | 1,478 | 11 | 6.11 | 37 |
| Gemma3-270M Q4_0 llama.cpp CPU | 534 | 1,015 | 84.3 | 4.27 |
| Gemma3-270M Q4 MNN CPU | 261 | 898 | 65.3 | 4.65 |
| Gemma3-270M Q4 MNN GPU | 295 | 746 | 8.27 | 5.38 |
| Gemma3-270M Q4_0 llama.cpp GPU | 1,429 | 77.8 | 7.09 | 10.9 |
| SmolLM2-135M F16 llama.cpp CPU | 310 | 448 | 75.5 | 6.98 |
| SmolLM2-135M F16 MNN CPU | 458 | 722 | 66 | 5.33 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 326 | 917 | 116 | 3.57 |
| SmolLM2-135M Q8 MNN CPU | 217 | 867 | 95 | 3.56 |
| SmolLM2-135M Q8 MNN GPU | 253 | 743 | 9.84 | 4.55 |
| SmolLM2-135M Q8_0 llama.cpp GPU | 734 | 11.4 | 9.26 | 34 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 220 | 919 | 150 | 2.84 |
| SmolLM2-135M Q4 MNN CPU | 152 | 836 | 138 | 2.69 |
| SmolLM2-135M Q4_0 llama.cpp GPU | 681 | 105 | 13.3 | 7.52 |
| SmolLM2-135M Q4 MNN GPU | 186 | 743 | 9.88 | 4.21 |

</details>

<details><summary>Filtered out (10) and cannot run (25)</summary>

- **Peak memory over 5,800 MB (1):** Qwen3.5-4B Q8 MNN GPU (5,968 MB)
- **Prefill under 5.83 tokens/s (7):** SmolLM2-135M F16 llama.cpp GPU (5.44), SmolLM2-360M Q8_0 llama.cpp GPU (3.76), SmolLM2-360M F16 llama.cpp GPU (2.01), Qwen3-0.6B Q8_0 llama.cpp GPU (2.82), Qwen3-0.6B F16 llama.cpp GPU (1.43), Qwen3-1.7B Q8_0 llama.cpp GPU (0.88), Qwen3-1.7B F16 llama.cpp GPU (0.46)
- **Decode under 2 tokens/s (2):** Qwen3-4B Q4_0 llama.cpp GPU (1.66), Qwen3-4B Q8 MNN GPU (0.71)
- **No energy reading (5):** SmolLM2-360M F16 llama.cpp GPU, Qwen3-0.6B Q8_0 llama.cpp GPU, Qwen3-0.6B F16 llama.cpp GPU, Qwen3-1.7B Q8_0 llama.cpp GPU, Qwen3-1.7B F16 llama.cpp GPU
- **Cannot run on this phone (25):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B Q4_0 llama.cpp GPU (not run), Qwen3.5-0.8B Q8_0 llama.cpp GPU (not run), Qwen3.5-0.8B F16 llama.cpp GPU (not run), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN CPU (does not fit in RAM), Qwen3-1.7B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-2B Q4_0 llama.cpp GPU (not run), Qwen3.5-2B Q8_0 llama.cpp GPU (not run), Qwen3.5-2B F16 MNN CPU (does not fit in RAM), Qwen3.5-2B F16 llama.cpp GPU (not run), Qwen3.5-2B F16 MNN GPU (crash/error (exit 139)), Qwen3-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp GPU (crash/error (exit 1)), Qwen3-4B F16 llama.cpp CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 llama.cpp GPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (does not fit in RAM), Qwen3.5-4B Q4_0 llama.cpp GPU (not run), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3.5-4B Q8 MNN CPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp GPU (not run)

</details>

### E13

**Easy · OnePlus 15 · sms_spam · First-run inbox scan** (overnight job): after install, check the whole SMS history (5,000 messages) overnight. 42 prefilled + 2 answer tokens per request (67-token prefix cached); first token ≤ 2.16 s, answer done ≤ 4.32 s; 5,000 requests ≤ 25% of a charge a night.

Limits: peak memory ≤ 7,600 MB · prefill ≥ 19.4 tokens/s · decode ≥ 1 tokens/s · energy ≤ 5.06 J per request.

**Pick: Qwen3.5-4B Q8, MNN, CPU** (5,355 MB, 67.6 / 14.2 tokens/s, 3.54 J). Kept 85 of 104 configurations (82%); 8 filtered out; 11 cannot run on this phone. The Factory's most accurate sms_spam student (0.9609 minority-class F1, Qwen3-1.7B Q4_K_M) fits under these limits.

![E13](figures/scenarios/E13.png)

<details><summary>Kept pool (85), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-4B Q8 MNN CPU **(pick)** | 5,355 | 67.6 | 14.2 | 3.54 |
| Qwen3.5-4B Q8 MNN GPU | 5,586 | 204 | 13.4 | 1.82 |
| Qwen3.5-4B Q8_0 llama.cpp GPU | 6,406 | 240 | 12.6 | 1.81 |
| Qwen3.5-4B Q4 MNN GPU | 3,040 | 275 | 21.7 | 1.09 |
| Qwen3.5-4B Q4 MNN CPU | 2,609 | 62.5 | 16.9 | 2.16 |
| Qwen3.5-4B Q4_0 llama.cpp CPU | 5,263 | 59.8 | 15.9 | 2.23 |
| Qwen3.5-4B Q4_0 llama.cpp GPU | 4,633 | 281 | 14.5 | 1.46 |
| Qwen3-4B Q8 MNN GPU | 4,975 | 180 | 12.6 | 2.31 |
| Qwen3-4B Q4 MNN GPU | 2,964 | 191 | 19.7 | 1.88 |
| Qwen3-4B Q4 MNN CPU | 2,772 | 41 | 16.8 | 2.91 |
| Qwen3-4B Q4_0 llama.cpp GPU | 5,647 | 315 | 16.7 | 1.4 |
| Qwen3-4B Q4_0 llama.cpp CPU | 4,561 | 56.4 | 16.3 | 2.27 |
| Qwen3.5-2B F16 MNN CPU | 6,475 | 113 | 14.1 | 1.47 |
| Qwen3.5-2B Q8 MNN CPU | 2,206 | 169 | 31.4 | 1.03 |
| Qwen3.5-2B Q8_0 llama.cpp CPU | 4,142 | 159 | 29.3 | 0.944 |
| Qwen3.5-2B Q8_0 llama.cpp GPU | 4,157 | 551 | 27.6 | 0.734 |
| Qwen3.5-2B Q8 MNN GPU | 2,810 | 458 | 26 | 0.73 |
| Qwen3.5-2B Q4 MNN GPU | 1,470 | 669 | 43.2 | 0.423 |
| Qwen3.5-2B Q4_0 llama.cpp GPU | 2,980 | 641 | 38.1 | 0.636 |
| Qwen3.5-2B Q4 MNN CPU | 1,512 | 158 | 37.2 | 0.809 |
| Qwen3.5-2B Q4_0 llama.cpp CPU | 2,523 | 150 | 32.7 | 0.839 |
| Qwen3-1.7B F16 MNN CPU | 5,220 | 79.4 | 13.6 | 2.04 |
| Qwen3-1.7B Q8_0 llama.cpp CPU | 3,520 | 150 | 30.8 | 0.984 |
| Qwen3-1.7B Q8 MNN CPU | 2,716 | 136 | 29.6 | 1.22 |
| Qwen3-1.7B Q8_0 llama.cpp GPU | 5,169 | 164 | 28.1 | 1.08 |
| Qwen3-1.7B Q8 MNN GPU | 2,479 | 443 | 22.8 | 0.847 |
| Qwen3-1.7B Q4 MNN CPU | 1,286 | 103 | 36.8 | 0.987 |
| Qwen3-1.7B Q4_0 llama.cpp CPU | 2,140 | 144 | 34.9 | 0.804 |
| Qwen3-1.7B Q4_0 llama.cpp GPU | 3,113 | 729 | 31.4 | 0.64 |
| Qwen3-1.7B Q4 MNN GPU | 1,443 | 486 | 25.6 | 0.658 |
| Qwen3.5-0.8B F16 llama.cpp GPU | 4,685 | 847 | 35 | 0.42 |
| Qwen3.5-0.8B F16 MNN CPU | 3,068 | 250 | 34.5 | 0.623 |
| Qwen3.5-0.8B F16 llama.cpp CPU | 1,641 | 61 | 32.2 | 2.02 |
| Qwen3.5-0.8B Q8 MNN CPU | 940 | 356 | 69.2 | 0.342 |
| Qwen3.5-0.8B Q8_0 llama.cpp CPU | 1,735 | 316 | 59.6 | 0.436 |
| Qwen3.5-0.8B Q8_0 llama.cpp GPU | 2,273 | 1,041 | 53 | 0.304 |
| Qwen3.5-0.8B Q8 MNN GPU | 1,108 | 982 | 52.6 | 0.338 |
| Qwen3.5-0.8B Q4 MNN CPU | 568 | 337 | 80 | 0.278 |
| Qwen3.5-0.8B Q4 MNN GPU | 733 | 1,292 | 75.9 | 0.206 |
| Qwen3.5-0.8B Q4_0 llama.cpp GPU | 1,883 | 1,120 | 61.4 | 0.265 |
| Qwen3.5-0.8B Q4_0 llama.cpp CPU | 1,115 | 307 | 60.1 | 0.405 |
| Qwen3-0.6B F16 llama.cpp GPU | 4,464 | 627 | 41.2 | 0.407 |
| Qwen3-0.6B F16 llama.cpp CPU | 1,626 | 67.2 | 38.4 | 1.87 |
| Qwen3-0.6B F16 MNN CPU | 2,081 | 184 | 37.3 | 0.615 |
| Qwen3-0.6B Q8_0 llama.cpp CPU | 1,291 | 315 | 67.8 | 0.406 |
| Qwen3-0.6B Q8 MNN CPU | 1,029 | 424 | 66.4 | 0.365 |
| Qwen3-0.6B Q8_0 llama.cpp GPU | 2,017 | 472 | 57.6 | 0.343 |
| Qwen3-0.6B Q8 MNN GPU | 1,002 | 1,178 | 25.6 | 0.327 |
| Qwen3-0.6B Q4 MNN CPU | 589 | 398 | 79 | 0.312 |
| Qwen3-0.6B Q4_0 llama.cpp CPU | 833 | 309 | 72 | 0.358 |
| Qwen3-0.6B Q4_0 llama.cpp GPU | 1,552 | 1,680 | 61.7 | 0.235 |
| Qwen3-0.6B Q4 MNN GPU | 707 | 1,252 | 32 | 0.257 |
| SmolLM2-360M F16 llama.cpp GPU | 2,225 | 901 | 59 | 0.269 |
| SmolLM2-360M F16 MNN CPU | 1,035 | 326 | 58.4 | 0.418 |
| SmolLM2-360M F16 llama.cpp CPU | 779 | 95.5 | 50.3 | 1.19 |
| SmolLM2-360M Q8 MNN CPU | 509 | 524 | 99.6 | 0.226 |
| SmolLM2-360M Q8_0 llama.cpp CPU | 824 | 472 | 98.4 | 0.246 |
| SmolLM2-360M Q8_0 llama.cpp GPU | 1,326 | 679 | 79.6 | 0.237 |
| SmolLM2-360M Q8 MNN GPU | 624 | 1,562 | 37 | 0.229 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 509 | 456 | 125 | 0.215 |
| SmolLM2-360M Q4 MNN CPU | 340 | 488 | 115 | 0.189 |
| SmolLM2-360M Q4_0 llama.cpp GPU | 1,009 | 1,830 | 85.6 | 0.192 |
| SmolLM2-360M Q4 MNN GPU | 444 | 1,653 | 39.3 | 0.215 |
| Gemma3-270M F16 llama.cpp CPU | 602 | 282 | 81.8 | 0.432 |
| Gemma3-270M F16 MNN CPU | 1,528 | 861 | 67.9 | 0.185 |
| Gemma3-270M F16 llama.cpp GPU | 2,534 | 1,888 | 55.8 | 0.17 |
| Gemma3-270M Q8_0 llama.cpp CPU | 634 | 1,105 | 169 | 0.123 |
| Gemma3-270M Q8 MNN CPU | 694 | 1,329 | 101 | 0.126 |
| Gemma3-270M Q8_0 llama.cpp GPU | 1,591 | 1,551 | 84.6 | 0.142 |
| Gemma3-270M Q8 MNN GPU | 524 | 3,614 | 23.8 | 0.139 |
| Gemma3-270M Q4_0 llama.cpp CPU | 535 | 1,090 | 186 | 0.106 |
| Gemma3-270M Q4 MNN CPU | 285 | 1,278 | 116 | 0.0963 |
| Gemma3-270M Q4_0 llama.cpp GPU | 1,538 | 2,875 | 73.2 | 0.126 |
| Gemma3-270M Q4 MNN GPU | 391 | 3,889 | 27.4 | 0.125 |
| SmolLM2-135M F16 MNN CPU | 352 | 845 | 127 | 0.118 |
| SmolLM2-135M F16 llama.cpp CPU | 309 | 260 | 119 | 0.421 |
| SmolLM2-135M F16 llama.cpp GPU | 1,265 | 2,430 | 97.5 | 0.106 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 326 | 1,045 | 226 | 0.0834 |
| SmolLM2-135M Q8 MNN CPU | 238 | 1,087 | 185 | 0.0996 |
| SmolLM2-135M Q8_0 llama.cpp GPU | 846 | 1,896 | 99.3 | 0.127 |
| SmolLM2-135M Q8 MNN GPU | 342 | 3,626 | 40 | 0.113 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 220 | 1,032 | 261 | 0.0797 |
| SmolLM2-135M Q4 MNN CPU | 170 | 1,027 | 206 | 0.0711 |
| SmolLM2-135M Q4_0 llama.cpp GPU | 791 | 3,634 | 93.2 | 0.108 |
| SmolLM2-135M Q4 MNN GPU | 274 | 3,666 | 42.2 | 0.107 |

</details>

<details><summary>Filtered out (8) and cannot run (11)</summary>

- **Peak memory over 7,600 MB (6):** Qwen3-1.7B F16 llama.cpp GPU (11,362 MB), Qwen3.5-2B F16 llama.cpp GPU (10,039 MB), Qwen3-4B Q8_0 llama.cpp CPU (8,715 MB), Qwen3-4B Q8_0 llama.cpp GPU (9,544 MB), Qwen3-4B F16 llama.cpp CPU (8,212 MB), Qwen3-4B F16 llama.cpp GPU (18,196 MB)
- **Prefill under 19.4 tokens/s (2):** Qwen3-1.7B F16 llama.cpp CPU (15.9), Qwen3-4B F16 llama.cpp CPU (8.93)
- **Energy over 5.06 J per request (3):** Qwen3-1.7B F16 llama.cpp CPU (6.08 J), Qwen3.5-2B F16 llama.cpp CPU (5.17 J), Qwen3-4B F16 llama.cpp CPU (14.3 J)
- **Cannot run on this phone (11):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-2B F16 MNN GPU (crash/error (exit 139)), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM)

</details>

### E14

**Easy · OnePlus 15 · ner_bc5cdr · Paper-alert abstract index** (overnight job): index the abstracts of the day's saved and alerted papers for search, sentence by sentence. 32 prefilled + 45 answer tokens per request (40-token prefix cached); first token ≤ 10.8 s, answer done ≤ 21.6 s; 1,000 requests ≤ 25% of a charge a night.

Limits: peak memory ≤ 7,600 MB · prefill ≥ 2.96 tokens/s · decode ≥ 5 tokens/s · energy ≤ 25.3 J per request.

**Pick: Qwen3.5-4B Q8, MNN, CPU** (5,355 MB, 67.6 / 14.2 tokens/s, 17 J). Kept 87 of 104 configurations (84%); 6 filtered out; 11 cannot run on this phone. The Factory's most accurate ner_bc5cdr student (0.8301 span F1, Qwen3.5-0.8B Q4_K_M) fits under these limits.

![E14](figures/scenarios/E14.png)

<details><summary>Kept pool (87), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-4B Q8 MNN CPU **(pick)** | 5,355 | 67.6 | 14.2 | 17 |
| Qwen3.5-4B Q8 MNN GPU | 5,586 | 204 | 13.4 | 19.8 |
| Qwen3.5-4B Q8_0 llama.cpp GPU | 6,406 | 240 | 12.6 | 19.2 |
| Qwen3.5-4B Q4 MNN GPU | 3,040 | 275 | 21.7 | 10.9 |
| Qwen3.5-4B Q4 MNN CPU | 2,609 | 62.5 | 16.9 | 9.68 |
| Qwen3.5-4B Q4_0 llama.cpp CPU | 5,263 | 59.8 | 15.9 | 14.5 |
| Qwen3.5-4B Q4_0 llama.cpp GPU | 4,633 | 281 | 14.5 | 13.5 |
| Qwen3-4B Q8 MNN GPU | 4,975 | 180 | 12.6 | 21.3 |
| Qwen3-4B Q4 MNN GPU | 2,964 | 191 | 19.7 | 13.6 |
| Qwen3-4B Q4 MNN CPU | 2,772 | 41 | 16.8 | 11 |
| Qwen3-4B Q4_0 llama.cpp GPU | 5,647 | 315 | 16.7 | 14.5 |
| Qwen3-4B Q4_0 llama.cpp CPU | 4,561 | 56.4 | 16.3 | 13.5 |
| Qwen3.5-2B F16 llama.cpp CPU | 3,907 | 23.5 | 14.7 | 19.2 |
| Qwen3.5-2B F16 MNN CPU | 6,475 | 113 | 14.1 | 13.3 |
| Qwen3.5-2B Q8 MNN CPU | 2,206 | 169 | 31.4 | 6.98 |
| Qwen3.5-2B Q8_0 llama.cpp CPU | 4,142 | 159 | 29.3 | 7.45 |
| Qwen3.5-2B Q8_0 llama.cpp GPU | 4,157 | 551 | 27.6 | 8.78 |
| Qwen3.5-2B Q8 MNN GPU | 2,810 | 458 | 26 | 8.53 |
| Qwen3.5-2B Q4 MNN GPU | 1,470 | 669 | 43.2 | 4.7 |
| Qwen3.5-2B Q4_0 llama.cpp GPU | 2,980 | 641 | 38.1 | 6.25 |
| Qwen3.5-2B Q4 MNN CPU | 1,512 | 158 | 37.2 | 4.79 |
| Qwen3.5-2B Q4_0 llama.cpp CPU | 2,523 | 150 | 32.7 | 6.54 |
| Qwen3-1.7B F16 llama.cpp CPU | 4,115 | 15.9 | 15.9 | 19.2 |
| Qwen3-1.7B F16 MNN CPU | 5,220 | 79.4 | 13.6 | 12.4 |
| Qwen3-1.7B Q8_0 llama.cpp CPU | 3,520 | 150 | 30.8 | 6.88 |
| Qwen3-1.7B Q8 MNN CPU | 2,716 | 136 | 29.6 | 7.34 |
| Qwen3-1.7B Q8_0 llama.cpp GPU | 5,169 | 164 | 28.1 | 9.05 |
| Qwen3-1.7B Q8 MNN GPU | 2,479 | 443 | 22.8 | 8.9 |
| Qwen3-1.7B Q4 MNN CPU | 1,286 | 103 | 36.8 | 4.47 |
| Qwen3-1.7B Q4_0 llama.cpp CPU | 2,140 | 144 | 34.9 | 5.89 |
| Qwen3-1.7B Q4_0 llama.cpp GPU | 3,113 | 729 | 31.4 | 6.94 |
| Qwen3-1.7B Q4 MNN GPU | 1,443 | 486 | 25.6 | 6.01 |
| Qwen3.5-0.8B F16 llama.cpp GPU | 4,685 | 847 | 35 | 6.13 |
| Qwen3.5-0.8B F16 MNN CPU | 3,068 | 250 | 34.5 | 5.03 |
| Qwen3.5-0.8B F16 llama.cpp CPU | 1,641 | 61 | 32.2 | 7.98 |
| Qwen3.5-0.8B Q8 MNN CPU | 940 | 356 | 69.2 | 2.5 |
| Qwen3.5-0.8B Q8_0 llama.cpp CPU | 1,735 | 316 | 59.6 | 3.29 |
| Qwen3.5-0.8B Q8_0 llama.cpp GPU | 2,273 | 1,041 | 53 | 4.11 |
| Qwen3.5-0.8B Q8 MNN GPU | 1,108 | 982 | 52.6 | 3.49 |
| Qwen3.5-0.8B Q4 MNN CPU | 568 | 337 | 80 | 1.77 |
| Qwen3.5-0.8B Q4 MNN GPU | 733 | 1,292 | 75.9 | 1.92 |
| Qwen3.5-0.8B Q4_0 llama.cpp GPU | 1,883 | 1,120 | 61.4 | 2.8 |
| Qwen3.5-0.8B Q4_0 llama.cpp CPU | 1,115 | 307 | 60.1 | 2.93 |
| Qwen3-0.6B F16 llama.cpp GPU | 4,464 | 627 | 41.2 | 5.02 |
| Qwen3-0.6B F16 llama.cpp CPU | 1,626 | 67.2 | 38.4 | 6.77 |
| Qwen3-0.6B F16 MNN CPU | 2,081 | 184 | 37.3 | 4.61 |
| Qwen3-0.6B Q8_0 llama.cpp CPU | 1,291 | 315 | 67.8 | 2.74 |
| Qwen3-0.6B Q8 MNN CPU | 1,029 | 424 | 66.4 | 2.52 |
| Qwen3-0.6B Q8_0 llama.cpp GPU | 2,017 | 472 | 57.6 | 3.43 |
| Qwen3-0.6B Q8 MNN GPU | 1,002 | 1,178 | 25.6 | 4.17 |
| Qwen3-0.6B Q4 MNN CPU | 589 | 398 | 79 | 1.83 |
| Qwen3-0.6B Q4_0 llama.cpp CPU | 833 | 309 | 72 | 2.32 |
| Qwen3-0.6B Q4_0 llama.cpp GPU | 1,552 | 1,680 | 61.7 | 3.21 |
| Qwen3-0.6B Q4 MNN GPU | 707 | 1,252 | 32 | 2.93 |
| SmolLM2-360M F16 llama.cpp GPU | 2,225 | 901 | 59 | 3.35 |
| SmolLM2-360M F16 MNN CPU | 1,035 | 326 | 58.4 | 2.86 |
| SmolLM2-360M F16 llama.cpp CPU | 779 | 95.5 | 50.3 | 4.02 |
| SmolLM2-360M Q8 MNN CPU | 509 | 524 | 99.6 | 1.48 |
| SmolLM2-360M Q8_0 llama.cpp CPU | 824 | 472 | 98.4 | 1.64 |
| SmolLM2-360M Q8_0 llama.cpp GPU | 1,326 | 679 | 79.6 | 2.48 |
| SmolLM2-360M Q8 MNN GPU | 624 | 1,562 | 37 | 2.94 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 509 | 456 | 125 | 1.21 |
| SmolLM2-360M Q4 MNN CPU | 340 | 488 | 115 | 1.13 |
| SmolLM2-360M Q4_0 llama.cpp GPU | 1,009 | 1,830 | 85.6 | 2.04 |
| SmolLM2-360M Q4 MNN GPU | 444 | 1,653 | 39.3 | 2.51 |
| Gemma3-270M F16 llama.cpp CPU | 602 | 282 | 81.8 | 2.28 |
| Gemma3-270M F16 MNN CPU | 1,528 | 861 | 67.9 | 2 |
| Gemma3-270M F16 llama.cpp GPU | 2,534 | 1,888 | 55.8 | 2.45 |
| Gemma3-270M Q8_0 llama.cpp CPU | 634 | 1,105 | 169 | 0.991 |
| Gemma3-270M Q8 MNN CPU | 694 | 1,329 | 101 | 1.27 |
| Gemma3-270M Q8_0 llama.cpp GPU | 1,591 | 1,551 | 84.6 | 1.76 |
| Gemma3-270M Q8 MNN GPU | 524 | 3,614 | 23.8 | 2.35 |
| Gemma3-270M Q4_0 llama.cpp CPU | 535 | 1,090 | 186 | 0.765 |
| Gemma3-270M Q4 MNN CPU | 285 | 1,278 | 116 | 0.924 |
| Gemma3-270M Q4_0 llama.cpp GPU | 1,538 | 2,875 | 73.2 | 1.64 |
| Gemma3-270M Q4 MNN GPU | 391 | 3,889 | 27.4 | 2.03 |
| SmolLM2-135M F16 MNN CPU | 352 | 845 | 127 | 0.853 |
| SmolLM2-135M F16 llama.cpp CPU | 309 | 260 | 119 | 1.48 |
| SmolLM2-135M F16 llama.cpp GPU | 1,265 | 2,430 | 97.5 | 1.46 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 326 | 1,045 | 226 | 0.624 |
| SmolLM2-135M Q8 MNN CPU | 238 | 1,087 | 185 | 0.781 |
| SmolLM2-135M Q8_0 llama.cpp GPU | 846 | 1,896 | 99.3 | 1.59 |
| SmolLM2-135M Q8 MNN GPU | 342 | 3,626 | 40 | 1.72 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 220 | 1,032 | 261 | 0.58 |
| SmolLM2-135M Q4 MNN CPU | 170 | 1,027 | 206 | 0.484 |
| SmolLM2-135M Q4_0 llama.cpp GPU | 791 | 3,634 | 93.2 | 1.48 |
| SmolLM2-135M Q4 MNN GPU | 274 | 3,666 | 42.2 | 1.62 |

</details>

<details><summary>Filtered out (6) and cannot run (11)</summary>

- **Peak memory over 7,600 MB (6):** Qwen3-1.7B F16 llama.cpp GPU (11,362 MB), Qwen3.5-2B F16 llama.cpp GPU (10,039 MB), Qwen3-4B Q8_0 llama.cpp CPU (8,715 MB), Qwen3-4B Q8_0 llama.cpp GPU (9,544 MB), Qwen3-4B F16 llama.cpp CPU (8,212 MB), Qwen3-4B F16 llama.cpp GPU (18,196 MB)
- **Energy over 25.3 J per request (2):** Qwen3-4B F16 llama.cpp CPU (45.2 J), Qwen3-4B F16 llama.cpp GPU (31.3 J)
- **Cannot run on this phone (11):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-2B F16 MNN GPU (crash/error (exit 139)), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM)

</details>

### E15

**Easy · OnePlus 15 · goemotions · Journaling app mood tags** (dedicated app): tag the emotions in each sentence of a journal entry after it is saved. 57 prefilled + 5 answer tokens per request (85-token prefix cached); first token ≤ 1 s, answer done ≤ 5 s; 20 requests ≤ 0.5% of a charge a day.

Limits: peak memory ≤ 6,000 MB · prefill ≥ 57 tokens/s · decode ≥ 2 tokens/s · energy ≤ 25.3 J per request.

**Pick: Qwen3.5-4B Q8, MNN, CPU** (5,355 MB, 67.6 / 14.2 tokens/s, 5.55 J). Kept 81 of 104 configurations (78%); 12 filtered out; 11 cannot run on this phone. The Factory's most accurate goemotions student (0.5979 Ekman macro-F1, Qwen3-4B-Instruct-2507 Q8_0) fits under these limits.

![E15](figures/scenarios/E15.png)

<details><summary>Kept pool (81), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-4B Q8 MNN CPU **(pick)** | 5,355 | 67.6 | 14.2 | 5.55 |
| Qwen3.5-4B Q8 MNN GPU | 5,586 | 204 | 13.4 | 3.44 |
| Qwen3.5-4B Q4 MNN GPU | 3,040 | 275 | 21.7 | 2 |
| Qwen3.5-4B Q4 MNN CPU | 2,609 | 62.5 | 16.9 | 3.36 |
| Qwen3.5-4B Q4_0 llama.cpp CPU | 5,263 | 59.8 | 15.9 | 3.7 |
| Qwen3.5-4B Q4_0 llama.cpp GPU | 4,633 | 281 | 14.5 | 2.64 |
| Qwen3-4B Q8 MNN GPU | 4,975 | 180 | 12.6 | 4.16 |
| Qwen3-4B Q4 MNN GPU | 2,964 | 191 | 19.7 | 3.2 |
| Qwen3-4B Q4_0 llama.cpp GPU | 5,647 | 315 | 16.7 | 2.61 |
| Qwen3.5-2B Q8 MNN CPU | 2,206 | 169 | 31.4 | 1.72 |
| Qwen3.5-2B Q8_0 llama.cpp CPU | 4,142 | 159 | 29.3 | 1.63 |
| Qwen3.5-2B Q8_0 llama.cpp GPU | 4,157 | 551 | 27.6 | 1.43 |
| Qwen3.5-2B Q8 MNN GPU | 2,810 | 458 | 26 | 1.41 |
| Qwen3.5-2B Q4 MNN GPU | 1,470 | 669 | 43.2 | 0.805 |
| Qwen3.5-2B Q4_0 llama.cpp GPU | 2,980 | 641 | 38.1 | 1.17 |
| Qwen3.5-2B Q4 MNN CPU | 1,512 | 158 | 37.2 | 1.32 |
| Qwen3.5-2B Q4_0 llama.cpp CPU | 2,523 | 150 | 32.7 | 1.45 |
| Qwen3-1.7B F16 MNN CPU | 5,220 | 79.4 | 13.6 | 3.34 |
| Qwen3-1.7B Q8_0 llama.cpp CPU | 3,520 | 150 | 30.8 | 1.66 |
| Qwen3-1.7B Q8 MNN CPU | 2,716 | 136 | 29.6 | 2 |
| Qwen3-1.7B Q8_0 llama.cpp GPU | 5,169 | 164 | 28.1 | 1.9 |
| Qwen3-1.7B Q8 MNN GPU | 2,479 | 443 | 22.8 | 1.58 |
| Qwen3-1.7B Q4 MNN CPU | 1,286 | 103 | 36.8 | 1.54 |
| Qwen3-1.7B Q4_0 llama.cpp CPU | 2,140 | 144 | 34.9 | 1.37 |
| Qwen3-1.7B Q4_0 llama.cpp GPU | 3,113 | 729 | 31.4 | 1.21 |
| Qwen3-1.7B Q4 MNN GPU | 1,443 | 486 | 25.6 | 1.18 |
| Qwen3.5-0.8B F16 llama.cpp GPU | 4,685 | 847 | 35 | 0.875 |
| Qwen3.5-0.8B F16 MNN CPU | 3,068 | 250 | 34.5 | 1.09 |
| Qwen3.5-0.8B F16 llama.cpp CPU | 1,641 | 61 | 32.2 | 3.08 |
| Qwen3.5-0.8B Q8 MNN CPU | 940 | 356 | 69.2 | 0.582 |
| Qwen3.5-0.8B Q8_0 llama.cpp CPU | 1,735 | 316 | 59.6 | 0.747 |
| Qwen3.5-0.8B Q8_0 llama.cpp GPU | 2,273 | 1,041 | 53 | 0.617 |
| Qwen3.5-0.8B Q8 MNN GPU | 1,108 | 982 | 52.6 | 0.628 |
| Qwen3.5-0.8B Q4 MNN CPU | 568 | 337 | 80 | 0.459 |
| Qwen3.5-0.8B Q4 MNN GPU | 733 | 1,292 | 75.9 | 0.373 |
| Qwen3.5-0.8B Q4_0 llama.cpp GPU | 1,883 | 1,120 | 61.4 | 0.496 |
| Qwen3.5-0.8B Q4_0 llama.cpp CPU | 1,115 | 307 | 60.1 | 0.688 |
| Qwen3-0.6B F16 llama.cpp GPU | 4,464 | 627 | 41.2 | 0.8 |
| Qwen3-0.6B F16 llama.cpp CPU | 1,626 | 67.2 | 38.4 | 2.82 |
| Qwen3-0.6B F16 MNN CPU | 2,081 | 184 | 37.3 | 1.05 |
| Qwen3-0.6B Q8_0 llama.cpp CPU | 1,291 | 315 | 67.8 | 0.678 |
| Qwen3-0.6B Q8 MNN CPU | 1,029 | 424 | 66.4 | 0.613 |
| Qwen3-0.6B Q8_0 llama.cpp GPU | 2,017 | 472 | 57.6 | 0.632 |
| Qwen3-0.6B Q8 MNN GPU | 1,002 | 1,178 | 25.6 | 0.65 |
| Qwen3-0.6B Q4 MNN CPU | 589 | 398 | 79 | 0.507 |
| Qwen3-0.6B Q4_0 llama.cpp CPU | 833 | 309 | 72 | 0.593 |
| Qwen3-0.6B Q4_0 llama.cpp GPU | 1,552 | 1,680 | 61.7 | 0.479 |
| Qwen3-0.6B Q4 MNN GPU | 707 | 1,252 | 32 | 0.493 |
| SmolLM2-360M F16 llama.cpp GPU | 2,225 | 901 | 59 | 0.53 |
| SmolLM2-360M F16 MNN CPU | 1,035 | 326 | 58.4 | 0.7 |
| SmolLM2-360M F16 llama.cpp CPU | 779 | 95.5 | 50.3 | 1.79 |
| SmolLM2-360M Q8 MNN CPU | 509 | 524 | 99.6 | 0.376 |
| SmolLM2-360M Q8_0 llama.cpp CPU | 824 | 472 | 98.4 | 0.41 |
| SmolLM2-360M Q8_0 llama.cpp GPU | 1,326 | 679 | 79.6 | 0.442 |
| SmolLM2-360M Q8 MNN GPU | 624 | 1,562 | 37 | 0.456 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 509 | 456 | 125 | 0.346 |
| SmolLM2-360M Q4 MNN CPU | 340 | 488 | 115 | 0.308 |
| SmolLM2-360M Q4_0 llama.cpp GPU | 1,009 | 1,830 | 85.6 | 0.36 |
| SmolLM2-360M Q4 MNN GPU | 444 | 1,653 | 39.3 | 0.415 |
| Gemma3-270M F16 llama.cpp CPU | 602 | 282 | 81.8 | 0.689 |
| Gemma3-270M F16 MNN CPU | 1,528 | 861 | 67.9 | 0.349 |
| Gemma3-270M F16 llama.cpp GPU | 2,534 | 1,888 | 55.8 | 0.353 |
| Gemma3-270M Q8_0 llama.cpp CPU | 634 | 1,105 | 169 | 0.214 |
| Gemma3-270M Q8 MNN CPU | 694 | 1,329 | 101 | 0.232 |
| Gemma3-270M Q8_0 llama.cpp GPU | 1,591 | 1,551 | 84.6 | 0.279 |
| Gemma3-270M Q8 MNN GPU | 524 | 3,614 | 23.8 | 0.306 |
| Gemma3-270M Q4_0 llama.cpp CPU | 535 | 1,090 | 186 | 0.18 |
| Gemma3-270M Q4 MNN CPU | 285 | 1,278 | 116 | 0.175 |
| Gemma3-270M Q4_0 llama.cpp GPU | 1,538 | 2,875 | 73.2 | 0.252 |
| Gemma3-270M Q4 MNN GPU | 391 | 3,889 | 27.4 | 0.271 |
| SmolLM2-135M F16 MNN CPU | 352 | 845 | 127 | 0.2 |
| SmolLM2-135M F16 llama.cpp CPU | 309 | 260 | 119 | 0.632 |
| SmolLM2-135M F16 llama.cpp GPU | 1,265 | 2,430 | 97.5 | 0.216 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 326 | 1,045 | 226 | 0.143 |
| SmolLM2-135M Q8 MNN CPU | 238 | 1,087 | 185 | 0.172 |
| SmolLM2-135M Q8_0 llama.cpp GPU | 846 | 1,896 | 99.3 | 0.251 |
| SmolLM2-135M Q8 MNN GPU | 342 | 3,626 | 40 | 0.239 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 220 | 1,032 | 261 | 0.136 |
| SmolLM2-135M Q4 MNN CPU | 170 | 1,027 | 206 | 0.119 |
| SmolLM2-135M Q4_0 llama.cpp GPU | 791 | 3,634 | 93.2 | 0.22 |
| SmolLM2-135M Q4 MNN GPU | 274 | 3,666 | 42.2 | 0.226 |

</details>

<details><summary>Filtered out (12) and cannot run (11)</summary>

- **Peak memory over 6,000 MB (8):** Qwen3-1.7B F16 llama.cpp GPU (11,362 MB), Qwen3.5-2B F16 MNN CPU (6,475 MB), Qwen3.5-2B F16 llama.cpp GPU (10,039 MB), Qwen3-4B Q8_0 llama.cpp CPU (8,715 MB), Qwen3-4B Q8_0 llama.cpp GPU (9,544 MB), Qwen3-4B F16 llama.cpp CPU (8,212 MB), Qwen3-4B F16 llama.cpp GPU (18,196 MB), Qwen3.5-4B Q8_0 llama.cpp GPU (6,406 MB)
- **Prefill under 57 tokens/s (5):** Qwen3-1.7B F16 llama.cpp CPU (15.9), Qwen3.5-2B F16 llama.cpp CPU (23.5), Qwen3-4B Q4_0 llama.cpp CPU (56.4), Qwen3-4B Q4 MNN CPU (41), Qwen3-4B F16 llama.cpp CPU (8.93)
- **Cannot run on this phone (11):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-2B F16 MNN GPU (crash/error (exit 139)), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM)

</details>

### E16

**Easy · OnePlus 15 · gec_bea19 · English-learning feedback** (dedicated app): correct a learner's English practice sentence in a language-learning app. 24 prefilled + 20 answer tokens per request (58-token prefix cached); first token ≤ 1 s, answer done ≤ 5 s; 50 requests ≤ 1% of a charge a day.

Limits: peak memory ≤ 6,000 MB · prefill ≥ 24 tokens/s · decode ≥ 5 tokens/s · energy ≤ 20.2 J per request.

**Pick: Qwen3.5-4B Q8, MNN, CPU** (5,355 MB, 67.6 / 14.2 tokens/s, 8.21 J). Kept 83 of 104 configurations (80%); 10 filtered out; 11 cannot run on this phone. The Factory's most accurate gec_bea19 student (0.5647 ERRANT F0.5, Qwen3-4B-Instruct-2507 Q8_0) fits under these limits.

![E16](figures/scenarios/E16.png)

<details><summary>Kept pool (83), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-4B Q8 MNN CPU **(pick)** | 5,355 | 67.6 | 14.2 | 8.21 |
| Qwen3.5-4B Q8 MNN GPU | 5,586 | 204 | 13.4 | 9.02 |
| Qwen3.5-4B Q4 MNN GPU | 3,040 | 275 | 21.7 | 4.98 |
| Qwen3.5-4B Q4 MNN CPU | 2,609 | 62.5 | 16.9 | 4.72 |
| Qwen3.5-4B Q4_0 llama.cpp CPU | 5,263 | 59.8 | 15.9 | 6.85 |
| Qwen3.5-4B Q4_0 llama.cpp GPU | 4,633 | 281 | 14.5 | 6.21 |
| Qwen3-4B Q8 MNN GPU | 4,975 | 180 | 12.6 | 9.79 |
| Qwen3-4B Q4 MNN GPU | 2,964 | 191 | 19.7 | 6.35 |
| Qwen3-4B Q4 MNN CPU | 2,772 | 41 | 16.8 | 5.49 |
| Qwen3-4B Q4_0 llama.cpp GPU | 5,647 | 315 | 16.7 | 6.64 |
| Qwen3-4B Q4_0 llama.cpp CPU | 4,561 | 56.4 | 16.3 | 6.41 |
| Qwen3.5-2B Q8 MNN CPU | 2,206 | 169 | 31.4 | 3.27 |
| Qwen3.5-2B Q8_0 llama.cpp CPU | 4,142 | 159 | 29.3 | 3.46 |
| Qwen3.5-2B Q8_0 llama.cpp GPU | 4,157 | 551 | 27.6 | 3.99 |
| Qwen3.5-2B Q8 MNN GPU | 2,810 | 458 | 26 | 3.88 |
| Qwen3.5-2B Q4 MNN GPU | 1,470 | 669 | 43.2 | 2.14 |
| Qwen3.5-2B Q4_0 llama.cpp GPU | 2,980 | 641 | 38.1 | 2.86 |
| Qwen3.5-2B Q4 MNN CPU | 1,512 | 158 | 37.2 | 2.27 |
| Qwen3.5-2B Q4_0 llama.cpp CPU | 2,523 | 150 | 32.7 | 3.04 |
| Qwen3-1.7B F16 MNN CPU | 5,220 | 79.4 | 13.6 | 5.86 |
| Qwen3-1.7B Q8_0 llama.cpp CPU | 3,520 | 150 | 30.8 | 3.22 |
| Qwen3-1.7B Q8 MNN CPU | 2,716 | 136 | 29.6 | 3.48 |
| Qwen3-1.7B Q8_0 llama.cpp GPU | 5,169 | 164 | 28.1 | 4.19 |
| Qwen3-1.7B Q8 MNN GPU | 2,479 | 443 | 22.8 | 4.07 |
| Qwen3-1.7B Q4 MNN CPU | 1,286 | 103 | 36.8 | 2.18 |
| Qwen3-1.7B Q4_0 llama.cpp CPU | 2,140 | 144 | 34.9 | 2.75 |
| Qwen3-1.7B Q4_0 llama.cpp GPU | 3,113 | 729 | 31.4 | 3.16 |
| Qwen3-1.7B Q4 MNN GPU | 1,443 | 486 | 25.6 | 2.76 |
| Qwen3.5-0.8B F16 llama.cpp GPU | 4,685 | 847 | 35 | 2.76 |
| Qwen3.5-0.8B F16 MNN CPU | 3,068 | 250 | 34.5 | 2.33 |
| Qwen3.5-0.8B F16 llama.cpp CPU | 1,641 | 61 | 32.2 | 3.95 |
| Qwen3.5-0.8B Q8 MNN CPU | 940 | 356 | 69.2 | 1.17 |
| Qwen3.5-0.8B Q8_0 llama.cpp CPU | 1,735 | 316 | 59.6 | 1.53 |
| Qwen3.5-0.8B Q8_0 llama.cpp GPU | 2,273 | 1,041 | 53 | 1.86 |
| Qwen3.5-0.8B Q8 MNN GPU | 1,108 | 982 | 52.6 | 1.59 |
| Qwen3.5-0.8B Q4 MNN CPU | 568 | 337 | 80 | 0.833 |
| Qwen3.5-0.8B Q4 MNN GPU | 733 | 1,292 | 75.9 | 0.884 |
| Qwen3.5-0.8B Q4_0 llama.cpp GPU | 1,883 | 1,120 | 61.4 | 1.28 |
| Qwen3.5-0.8B Q4_0 llama.cpp CPU | 1,115 | 307 | 60.1 | 1.37 |
| Qwen3-0.6B F16 llama.cpp GPU | 4,464 | 627 | 41.2 | 2.28 |
| Qwen3-0.6B F16 llama.cpp CPU | 1,626 | 67.2 | 38.4 | 3.39 |
| Qwen3-0.6B F16 MNN CPU | 2,081 | 184 | 37.3 | 2.15 |
| Qwen3-0.6B Q8_0 llama.cpp CPU | 1,291 | 315 | 67.8 | 1.29 |
| Qwen3-0.6B Q8 MNN CPU | 1,029 | 424 | 66.4 | 1.18 |
| Qwen3-0.6B Q8_0 llama.cpp GPU | 2,017 | 472 | 57.6 | 1.57 |
| Qwen3-0.6B Q8 MNN GPU | 1,002 | 1,178 | 25.6 | 1.89 |
| Qwen3-0.6B Q4 MNN CPU | 589 | 398 | 79 | 0.868 |
| Qwen3-0.6B Q4_0 llama.cpp CPU | 833 | 309 | 72 | 1.09 |
| Qwen3-0.6B Q4_0 llama.cpp GPU | 1,552 | 1,680 | 61.7 | 1.45 |
| Qwen3-0.6B Q4 MNN GPU | 707 | 1,252 | 32 | 1.33 |
| SmolLM2-360M F16 llama.cpp GPU | 2,225 | 901 | 59 | 1.52 |
| SmolLM2-360M F16 MNN CPU | 1,035 | 326 | 58.4 | 1.34 |
| SmolLM2-360M F16 llama.cpp CPU | 779 | 95.5 | 50.3 | 2.03 |
| SmolLM2-360M Q8 MNN CPU | 509 | 524 | 99.6 | 0.697 |
| SmolLM2-360M Q8_0 llama.cpp CPU | 824 | 472 | 98.4 | 0.768 |
| SmolLM2-360M Q8_0 llama.cpp GPU | 1,326 | 679 | 79.6 | 1.13 |
| SmolLM2-360M Q8 MNN GPU | 624 | 1,562 | 37 | 1.33 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 509 | 456 | 125 | 0.578 |
| SmolLM2-360M Q4 MNN CPU | 340 | 488 | 115 | 0.536 |
| SmolLM2-360M Q4_0 llama.cpp GPU | 1,009 | 1,830 | 85.6 | 0.933 |
| SmolLM2-360M Q4 MNN GPU | 444 | 1,653 | 39.3 | 1.14 |
| Gemma3-270M F16 llama.cpp CPU | 602 | 282 | 81.8 | 1.09 |
| Gemma3-270M F16 MNN CPU | 1,528 | 861 | 67.9 | 0.91 |
| Gemma3-270M F16 llama.cpp GPU | 2,534 | 1,888 | 55.8 | 1.11 |
| Gemma3-270M Q8_0 llama.cpp CPU | 634 | 1,105 | 169 | 0.459 |
| Gemma3-270M Q8 MNN CPU | 694 | 1,329 | 101 | 0.583 |
| Gemma3-270M Q8_0 llama.cpp GPU | 1,591 | 1,551 | 84.6 | 0.799 |
| Gemma3-270M Q8 MNN GPU | 524 | 3,614 | 23.8 | 1.05 |
| Gemma3-270M Q4_0 llama.cpp CPU | 535 | 1,090 | 186 | 0.357 |
| Gemma3-270M Q4 MNN CPU | 285 | 1,278 | 116 | 0.424 |
| Gemma3-270M Q4_0 llama.cpp GPU | 1,538 | 2,875 | 73.2 | 0.742 |
| Gemma3-270M Q4 MNN GPU | 391 | 3,889 | 27.4 | 0.909 |
| SmolLM2-135M F16 MNN CPU | 352 | 845 | 127 | 0.398 |
| SmolLM2-135M F16 llama.cpp CPU | 309 | 260 | 119 | 0.745 |
| SmolLM2-135M F16 llama.cpp GPU | 1,265 | 2,430 | 97.5 | 0.657 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 326 | 1,045 | 226 | 0.291 |
| SmolLM2-135M Q8 MNN CPU | 238 | 1,087 | 185 | 0.363 |
| SmolLM2-135M Q8_0 llama.cpp GPU | 846 | 1,896 | 99.3 | 0.719 |
| SmolLM2-135M Q8 MNN GPU | 342 | 3,626 | 40 | 0.772 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 220 | 1,032 | 261 | 0.271 |
| SmolLM2-135M Q4 MNN CPU | 170 | 1,027 | 206 | 0.227 |
| SmolLM2-135M Q4_0 llama.cpp GPU | 791 | 3,634 | 93.2 | 0.666 |
| SmolLM2-135M Q4 MNN GPU | 274 | 3,666 | 42.2 | 0.73 |

</details>

<details><summary>Filtered out (10) and cannot run (11)</summary>

- **Peak memory over 6,000 MB (8):** Qwen3-1.7B F16 llama.cpp GPU (11,362 MB), Qwen3.5-2B F16 MNN CPU (6,475 MB), Qwen3.5-2B F16 llama.cpp GPU (10,039 MB), Qwen3-4B Q8_0 llama.cpp CPU (8,715 MB), Qwen3-4B Q8_0 llama.cpp GPU (9,544 MB), Qwen3-4B F16 llama.cpp CPU (8,212 MB), Qwen3-4B F16 llama.cpp GPU (18,196 MB), Qwen3.5-4B Q8_0 llama.cpp GPU (6,406 MB)
- **Prefill under 24 tokens/s (3):** Qwen3-1.7B F16 llama.cpp CPU (15.9), Qwen3.5-2B F16 llama.cpp CPU (23.5), Qwen3-4B F16 llama.cpp CPU (8.93)
- **Energy over 20.2 J per request (1):** Qwen3-4B F16 llama.cpp CPU (23.1 J)
- **Cannot run on this phone (11):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-2B F16 MNN GPU (crash/error (exit 139)), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM)

</details>

### E17

**Easy · OnePlus 15 · dialogsum · Meeting-notes app** (dedicated app): summarize a short recorded conversation (from its transcript) in a notes app. 175 prefilled + 40 answer tokens per request (30-token prefix cached); first token ≤ 1 s, then ≥ 5 tokens/s; 5 requests ≤ 0.5% of a charge a day.

Limits: peak memory ≤ 6,000 MB · prefill ≥ 175 tokens/s · decode ≥ 5 tokens/s · energy ≤ 101 J per request.

**Pick: Qwen3.5-4B Q8, MNN, GPU** (5,586 MB, 204 / 13.4 tokens/s, 21 J). Kept 65 of 104 configurations (62%); 28 filtered out; 11 cannot run on this phone. The Factory's most accurate dialogsum student (0.4817 ROUGE-L, Qwen3-4B-Instruct-2507 Q8_0) fits under these limits.

![E17](figures/scenarios/E17.png)

<details><summary>Kept pool (65), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-4B Q8 MNN GPU **(pick)** | 5,586 | 204 | 13.4 | 21 |
| Qwen3.5-4B Q4 MNN GPU | 3,040 | 275 | 21.7 | 11.8 |
| Qwen3.5-4B Q4_0 llama.cpp GPU | 4,633 | 281 | 14.5 | 15.1 |
| Qwen3-4B Q8 MNN GPU | 4,975 | 180 | 12.6 | 23.8 |
| Qwen3-4B Q4 MNN GPU | 2,964 | 191 | 19.7 | 16.7 |
| Qwen3-4B Q4_0 llama.cpp GPU | 5,647 | 315 | 16.7 | 15.6 |
| Qwen3.5-2B Q8_0 llama.cpp GPU | 4,157 | 551 | 27.6 | 9.05 |
| Qwen3.5-2B Q8 MNN GPU | 2,810 | 458 | 26 | 8.85 |
| Qwen3.5-2B Q4 MNN GPU | 1,470 | 669 | 43.2 | 4.95 |
| Qwen3.5-2B Q4_0 llama.cpp GPU | 2,980 | 641 | 38.1 | 6.84 |
| Qwen3-1.7B Q8 MNN GPU | 2,479 | 443 | 22.8 | 9.54 |
| Qwen3-1.7B Q4_0 llama.cpp GPU | 3,113 | 729 | 31.4 | 7.36 |
| Qwen3-1.7B Q4 MNN GPU | 1,443 | 486 | 25.6 | 6.75 |
| Qwen3.5-0.8B F16 llama.cpp GPU | 4,685 | 847 | 35 | 5.98 |
| Qwen3.5-0.8B F16 MNN CPU | 3,068 | 250 | 34.5 | 5.92 |
| Qwen3.5-0.8B Q8 MNN CPU | 940 | 356 | 69.2 | 3.05 |
| Qwen3.5-0.8B Q8_0 llama.cpp CPU | 1,735 | 316 | 59.6 | 3.97 |
| Qwen3.5-0.8B Q8_0 llama.cpp GPU | 2,273 | 1,041 | 53 | 4.09 |
| Qwen3.5-0.8B Q8 MNN GPU | 1,108 | 982 | 52.6 | 3.76 |
| Qwen3.5-0.8B Q4 MNN CPU | 568 | 337 | 80 | 2.29 |
| Qwen3.5-0.8B Q4 MNN GPU | 733 | 1,292 | 75.9 | 2.15 |
| Qwen3.5-0.8B Q4_0 llama.cpp GPU | 1,883 | 1,120 | 61.4 | 3 |
| Qwen3.5-0.8B Q4_0 llama.cpp CPU | 1,115 | 307 | 60.1 | 3.6 |
| Qwen3-0.6B F16 llama.cpp GPU | 4,464 | 627 | 41.2 | 5.13 |
| Qwen3-0.6B F16 MNN CPU | 2,081 | 184 | 37.3 | 5.58 |
| Qwen3-0.6B Q8_0 llama.cpp CPU | 1,291 | 315 | 67.8 | 3.46 |
| Qwen3-0.6B Q8 MNN CPU | 1,029 | 424 | 66.4 | 3.16 |
| Qwen3-0.6B Q8_0 llama.cpp GPU | 2,017 | 472 | 57.6 | 3.74 |
| Qwen3-0.6B Q8 MNN GPU | 1,002 | 1,178 | 25.6 | 4.22 |
| Qwen3-0.6B Q4 MNN CPU | 589 | 398 | 79 | 2.46 |
| Qwen3-0.6B Q4_0 llama.cpp CPU | 833 | 309 | 72 | 2.98 |
| Qwen3-0.6B Q4_0 llama.cpp GPU | 1,552 | 1,680 | 61.7 | 3.19 |
| Qwen3-0.6B Q4 MNN GPU | 707 | 1,252 | 32 | 3.07 |
| SmolLM2-360M F16 llama.cpp GPU | 2,225 | 901 | 59 | 3.41 |
| SmolLM2-360M F16 MNN CPU | 1,035 | 326 | 58.4 | 3.59 |
| SmolLM2-360M Q8 MNN CPU | 509 | 524 | 99.6 | 1.9 |
| SmolLM2-360M Q8_0 llama.cpp CPU | 824 | 472 | 98.4 | 2.08 |
| SmolLM2-360M Q8_0 llama.cpp GPU | 1,326 | 679 | 79.6 | 2.66 |
| SmolLM2-360M Q8 MNN GPU | 624 | 1,562 | 37 | 2.97 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 509 | 456 | 125 | 1.66 |
| SmolLM2-360M Q4 MNN CPU | 340 | 488 | 115 | 1.51 |
| SmolLM2-360M Q4_0 llama.cpp GPU | 1,009 | 1,830 | 85.6 | 2.18 |
| SmolLM2-360M Q4 MNN GPU | 444 | 1,653 | 39.3 | 2.6 |
| Gemma3-270M F16 llama.cpp CPU | 602 | 282 | 81.8 | 3.22 |
| Gemma3-270M F16 MNN CPU | 1,528 | 861 | 67.9 | 2.12 |
| Gemma3-270M F16 llama.cpp GPU | 2,534 | 1,888 | 55.8 | 2.4 |
| Gemma3-270M Q8_0 llama.cpp CPU | 634 | 1,105 | 169 | 1.16 |
| Gemma3-270M Q8 MNN CPU | 694 | 1,329 | 101 | 1.38 |
| Gemma3-270M Q8_0 llama.cpp GPU | 1,591 | 1,551 | 84.6 | 1.8 |
| Gemma3-270M Q8 MNN GPU | 524 | 3,614 | 23.8 | 2.21 |
| Gemma3-270M Q4_0 llama.cpp CPU | 535 | 1,090 | 186 | 0.941 |
| Gemma3-270M Q4 MNN CPU | 285 | 1,278 | 116 | 1.02 |
| Gemma3-270M Q4_0 llama.cpp GPU | 1,538 | 2,875 | 73.2 | 1.65 |
| Gemma3-270M Q4 MNN GPU | 391 | 3,889 | 27.4 | 1.93 |
| SmolLM2-135M F16 MNN CPU | 352 | 845 | 127 | 1.05 |
| SmolLM2-135M F16 llama.cpp CPU | 309 | 260 | 119 | 2.6 |
| SmolLM2-135M F16 llama.cpp GPU | 1,265 | 2,430 | 97.5 | 1.44 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 326 | 1,045 | 226 | 0.756 |
| SmolLM2-135M Q8 MNN CPU | 238 | 1,087 | 185 | 0.928 |
| SmolLM2-135M Q8_0 llama.cpp GPU | 846 | 1,896 | 99.3 | 1.61 |
| SmolLM2-135M Q8 MNN GPU | 342 | 3,626 | 40 | 1.66 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 220 | 1,032 | 261 | 0.711 |
| SmolLM2-135M Q4 MNN CPU | 170 | 1,027 | 206 | 0.609 |
| SmolLM2-135M Q4_0 llama.cpp GPU | 791 | 3,634 | 93.2 | 1.47 |
| SmolLM2-135M Q4 MNN GPU | 274 | 3,666 | 42.2 | 1.57 |

</details>

<details><summary>Filtered out (28) and cannot run (11)</summary>

- **Peak memory over 6,000 MB (8):** Qwen3-1.7B F16 llama.cpp GPU (11,362 MB), Qwen3.5-2B F16 MNN CPU (6,475 MB), Qwen3.5-2B F16 llama.cpp GPU (10,039 MB), Qwen3-4B Q8_0 llama.cpp CPU (8,715 MB), Qwen3-4B Q8_0 llama.cpp GPU (9,544 MB), Qwen3-4B F16 llama.cpp CPU (8,212 MB), Qwen3-4B F16 llama.cpp GPU (18,196 MB), Qwen3.5-4B Q8_0 llama.cpp GPU (6,406 MB)
- **Prefill under 175 tokens/s (25):** SmolLM2-360M F16 llama.cpp CPU (95.5), Qwen3-0.6B F16 llama.cpp CPU (67.2), Qwen3.5-0.8B F16 llama.cpp CPU (61), Qwen3-1.7B Q4_0 llama.cpp CPU (144), Qwen3-1.7B Q4 MNN CPU (103), Qwen3-1.7B Q8_0 llama.cpp CPU (150), Qwen3-1.7B Q8 MNN CPU (136), Qwen3-1.7B Q8_0 llama.cpp GPU (164), Qwen3-1.7B F16 llama.cpp CPU (15.9), Qwen3-1.7B F16 MNN CPU (79.4), Qwen3.5-2B Q4_0 llama.cpp CPU (150), Qwen3.5-2B Q4 MNN CPU (158), Qwen3.5-2B Q8_0 llama.cpp CPU (159), Qwen3.5-2B Q8 MNN CPU (169), Qwen3.5-2B F16 llama.cpp CPU (23.5), Qwen3.5-2B F16 MNN CPU (113), Qwen3-4B Q4_0 llama.cpp CPU (56.4), Qwen3-4B Q4 MNN CPU (41), Qwen3-4B Q8_0 llama.cpp CPU (58.8), Qwen3-4B Q8_0 llama.cpp GPU (63.7), Qwen3-4B F16 llama.cpp CPU (8.93), Qwen3-4B F16 llama.cpp GPU (88.2), Qwen3.5-4B Q4_0 llama.cpp CPU (59.8), Qwen3.5-4B Q4 MNN CPU (62.5), Qwen3.5-4B Q8 MNN CPU (67.6)
- **Cannot run on this phone (11):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-2B F16 MNN GPU (crash/error (exit 139)), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM)

</details>

### E18

**Easy · OnePlus 15 · gec_bea19 · Essay proofreading app** (dedicated app): proofread an English essay in a writing app, sentence by sentence, corrections filling a review list. 24 prefilled + 20 answer tokens per request (58-token prefix cached); first token ≤ 1 s, answer done ≤ 5 s; 30 requests ≤ 1% of a charge a day.

Limits: peak memory ≤ 6,000 MB · prefill ≥ 24 tokens/s · decode ≥ 5 tokens/s · energy ≤ 33.7 J per request.

**Pick: Qwen3.5-4B Q8, MNN, CPU** (5,355 MB, 67.6 / 14.2 tokens/s, 8.21 J). Kept 83 of 104 configurations (80%); 10 filtered out; 11 cannot run on this phone. The Factory's most accurate gec_bea19 student (0.5647 ERRANT F0.5, Qwen3-4B-Instruct-2507 Q8_0) fits under these limits.

![E18](figures/scenarios/E18.png)

<details><summary>Kept pool (83), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-4B Q8 MNN CPU **(pick)** | 5,355 | 67.6 | 14.2 | 8.21 |
| Qwen3.5-4B Q8 MNN GPU | 5,586 | 204 | 13.4 | 9.02 |
| Qwen3.5-4B Q4 MNN GPU | 3,040 | 275 | 21.7 | 4.98 |
| Qwen3.5-4B Q4 MNN CPU | 2,609 | 62.5 | 16.9 | 4.72 |
| Qwen3.5-4B Q4_0 llama.cpp CPU | 5,263 | 59.8 | 15.9 | 6.85 |
| Qwen3.5-4B Q4_0 llama.cpp GPU | 4,633 | 281 | 14.5 | 6.21 |
| Qwen3-4B Q8 MNN GPU | 4,975 | 180 | 12.6 | 9.79 |
| Qwen3-4B Q4 MNN GPU | 2,964 | 191 | 19.7 | 6.35 |
| Qwen3-4B Q4 MNN CPU | 2,772 | 41 | 16.8 | 5.49 |
| Qwen3-4B Q4_0 llama.cpp GPU | 5,647 | 315 | 16.7 | 6.64 |
| Qwen3-4B Q4_0 llama.cpp CPU | 4,561 | 56.4 | 16.3 | 6.41 |
| Qwen3.5-2B Q8 MNN CPU | 2,206 | 169 | 31.4 | 3.27 |
| Qwen3.5-2B Q8_0 llama.cpp CPU | 4,142 | 159 | 29.3 | 3.46 |
| Qwen3.5-2B Q8_0 llama.cpp GPU | 4,157 | 551 | 27.6 | 3.99 |
| Qwen3.5-2B Q8 MNN GPU | 2,810 | 458 | 26 | 3.88 |
| Qwen3.5-2B Q4 MNN GPU | 1,470 | 669 | 43.2 | 2.14 |
| Qwen3.5-2B Q4_0 llama.cpp GPU | 2,980 | 641 | 38.1 | 2.86 |
| Qwen3.5-2B Q4 MNN CPU | 1,512 | 158 | 37.2 | 2.27 |
| Qwen3.5-2B Q4_0 llama.cpp CPU | 2,523 | 150 | 32.7 | 3.04 |
| Qwen3-1.7B F16 MNN CPU | 5,220 | 79.4 | 13.6 | 5.86 |
| Qwen3-1.7B Q8_0 llama.cpp CPU | 3,520 | 150 | 30.8 | 3.22 |
| Qwen3-1.7B Q8 MNN CPU | 2,716 | 136 | 29.6 | 3.48 |
| Qwen3-1.7B Q8_0 llama.cpp GPU | 5,169 | 164 | 28.1 | 4.19 |
| Qwen3-1.7B Q8 MNN GPU | 2,479 | 443 | 22.8 | 4.07 |
| Qwen3-1.7B Q4 MNN CPU | 1,286 | 103 | 36.8 | 2.18 |
| Qwen3-1.7B Q4_0 llama.cpp CPU | 2,140 | 144 | 34.9 | 2.75 |
| Qwen3-1.7B Q4_0 llama.cpp GPU | 3,113 | 729 | 31.4 | 3.16 |
| Qwen3-1.7B Q4 MNN GPU | 1,443 | 486 | 25.6 | 2.76 |
| Qwen3.5-0.8B F16 llama.cpp GPU | 4,685 | 847 | 35 | 2.76 |
| Qwen3.5-0.8B F16 MNN CPU | 3,068 | 250 | 34.5 | 2.33 |
| Qwen3.5-0.8B F16 llama.cpp CPU | 1,641 | 61 | 32.2 | 3.95 |
| Qwen3.5-0.8B Q8 MNN CPU | 940 | 356 | 69.2 | 1.17 |
| Qwen3.5-0.8B Q8_0 llama.cpp CPU | 1,735 | 316 | 59.6 | 1.53 |
| Qwen3.5-0.8B Q8_0 llama.cpp GPU | 2,273 | 1,041 | 53 | 1.86 |
| Qwen3.5-0.8B Q8 MNN GPU | 1,108 | 982 | 52.6 | 1.59 |
| Qwen3.5-0.8B Q4 MNN CPU | 568 | 337 | 80 | 0.833 |
| Qwen3.5-0.8B Q4 MNN GPU | 733 | 1,292 | 75.9 | 0.884 |
| Qwen3.5-0.8B Q4_0 llama.cpp GPU | 1,883 | 1,120 | 61.4 | 1.28 |
| Qwen3.5-0.8B Q4_0 llama.cpp CPU | 1,115 | 307 | 60.1 | 1.37 |
| Qwen3-0.6B F16 llama.cpp GPU | 4,464 | 627 | 41.2 | 2.28 |
| Qwen3-0.6B F16 llama.cpp CPU | 1,626 | 67.2 | 38.4 | 3.39 |
| Qwen3-0.6B F16 MNN CPU | 2,081 | 184 | 37.3 | 2.15 |
| Qwen3-0.6B Q8_0 llama.cpp CPU | 1,291 | 315 | 67.8 | 1.29 |
| Qwen3-0.6B Q8 MNN CPU | 1,029 | 424 | 66.4 | 1.18 |
| Qwen3-0.6B Q8_0 llama.cpp GPU | 2,017 | 472 | 57.6 | 1.57 |
| Qwen3-0.6B Q8 MNN GPU | 1,002 | 1,178 | 25.6 | 1.89 |
| Qwen3-0.6B Q4 MNN CPU | 589 | 398 | 79 | 0.868 |
| Qwen3-0.6B Q4_0 llama.cpp CPU | 833 | 309 | 72 | 1.09 |
| Qwen3-0.6B Q4_0 llama.cpp GPU | 1,552 | 1,680 | 61.7 | 1.45 |
| Qwen3-0.6B Q4 MNN GPU | 707 | 1,252 | 32 | 1.33 |
| SmolLM2-360M F16 llama.cpp GPU | 2,225 | 901 | 59 | 1.52 |
| SmolLM2-360M F16 MNN CPU | 1,035 | 326 | 58.4 | 1.34 |
| SmolLM2-360M F16 llama.cpp CPU | 779 | 95.5 | 50.3 | 2.03 |
| SmolLM2-360M Q8 MNN CPU | 509 | 524 | 99.6 | 0.697 |
| SmolLM2-360M Q8_0 llama.cpp CPU | 824 | 472 | 98.4 | 0.768 |
| SmolLM2-360M Q8_0 llama.cpp GPU | 1,326 | 679 | 79.6 | 1.13 |
| SmolLM2-360M Q8 MNN GPU | 624 | 1,562 | 37 | 1.33 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 509 | 456 | 125 | 0.578 |
| SmolLM2-360M Q4 MNN CPU | 340 | 488 | 115 | 0.536 |
| SmolLM2-360M Q4_0 llama.cpp GPU | 1,009 | 1,830 | 85.6 | 0.933 |
| SmolLM2-360M Q4 MNN GPU | 444 | 1,653 | 39.3 | 1.14 |
| Gemma3-270M F16 llama.cpp CPU | 602 | 282 | 81.8 | 1.09 |
| Gemma3-270M F16 MNN CPU | 1,528 | 861 | 67.9 | 0.91 |
| Gemma3-270M F16 llama.cpp GPU | 2,534 | 1,888 | 55.8 | 1.11 |
| Gemma3-270M Q8_0 llama.cpp CPU | 634 | 1,105 | 169 | 0.459 |
| Gemma3-270M Q8 MNN CPU | 694 | 1,329 | 101 | 0.583 |
| Gemma3-270M Q8_0 llama.cpp GPU | 1,591 | 1,551 | 84.6 | 0.799 |
| Gemma3-270M Q8 MNN GPU | 524 | 3,614 | 23.8 | 1.05 |
| Gemma3-270M Q4_0 llama.cpp CPU | 535 | 1,090 | 186 | 0.357 |
| Gemma3-270M Q4 MNN CPU | 285 | 1,278 | 116 | 0.424 |
| Gemma3-270M Q4_0 llama.cpp GPU | 1,538 | 2,875 | 73.2 | 0.742 |
| Gemma3-270M Q4 MNN GPU | 391 | 3,889 | 27.4 | 0.909 |
| SmolLM2-135M F16 MNN CPU | 352 | 845 | 127 | 0.398 |
| SmolLM2-135M F16 llama.cpp CPU | 309 | 260 | 119 | 0.745 |
| SmolLM2-135M F16 llama.cpp GPU | 1,265 | 2,430 | 97.5 | 0.657 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 326 | 1,045 | 226 | 0.291 |
| SmolLM2-135M Q8 MNN CPU | 238 | 1,087 | 185 | 0.363 |
| SmolLM2-135M Q8_0 llama.cpp GPU | 846 | 1,896 | 99.3 | 0.719 |
| SmolLM2-135M Q8 MNN GPU | 342 | 3,626 | 40 | 0.772 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 220 | 1,032 | 261 | 0.271 |
| SmolLM2-135M Q4 MNN CPU | 170 | 1,027 | 206 | 0.227 |
| SmolLM2-135M Q4_0 llama.cpp GPU | 791 | 3,634 | 93.2 | 0.666 |
| SmolLM2-135M Q4 MNN GPU | 274 | 3,666 | 42.2 | 0.73 |

</details>

<details><summary>Filtered out (10) and cannot run (11)</summary>

- **Peak memory over 6,000 MB (8):** Qwen3-1.7B F16 llama.cpp GPU (11,362 MB), Qwen3.5-2B F16 MNN CPU (6,475 MB), Qwen3.5-2B F16 llama.cpp GPU (10,039 MB), Qwen3-4B Q8_0 llama.cpp CPU (8,715 MB), Qwen3-4B Q8_0 llama.cpp GPU (9,544 MB), Qwen3-4B F16 llama.cpp CPU (8,212 MB), Qwen3-4B F16 llama.cpp GPU (18,196 MB), Qwen3.5-4B Q8_0 llama.cpp GPU (6,406 MB)
- **Prefill under 24 tokens/s (3):** Qwen3-1.7B F16 llama.cpp CPU (15.9), Qwen3.5-2B F16 llama.cpp CPU (23.5), Qwen3-4B F16 llama.cpp CPU (8.93)
- **Cannot run on this phone (11):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-2B F16 MNN GPU (crash/error (exit 139)), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM)

</details>

### E19

**Easy · OnePlus 15 · goemotions · Keyboard mood insights** (overnight job): an opt-in keyboard feature: tag the messages the user typed that day, for a mood summary in the morning. 57 prefilled + 5 answer tokens per request (85-token prefix cached); first token ≤ 30 s, answer done ≤ 60 s; 100 requests ≤ 25% of a charge a night.

Limits: peak memory ≤ 7,600 MB · prefill ≥ 1.9 tokens/s · decode ≥ 1 tokens/s · energy ≤ 253 J per request.

**Pick: Qwen3.5-4B Q8, MNN, CPU** (5,355 MB, 67.6 / 14.2 tokens/s, 5.55 J). Kept 87 of 104 configurations (84%); 6 filtered out; 11 cannot run on this phone. The Factory's most accurate goemotions student (0.5979 Ekman macro-F1, Qwen3-4B-Instruct-2507 Q8_0) fits under these limits.

![E19](figures/scenarios/E19.png)

<details><summary>Kept pool (87), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-4B Q8 MNN CPU **(pick)** | 5,355 | 67.6 | 14.2 | 5.55 |
| Qwen3.5-4B Q8 MNN GPU | 5,586 | 204 | 13.4 | 3.44 |
| Qwen3.5-4B Q8_0 llama.cpp GPU | 6,406 | 240 | 12.6 | 3.39 |
| Qwen3.5-4B Q4 MNN GPU | 3,040 | 275 | 21.7 | 2 |
| Qwen3.5-4B Q4 MNN CPU | 2,609 | 62.5 | 16.9 | 3.36 |
| Qwen3.5-4B Q4_0 llama.cpp CPU | 5,263 | 59.8 | 15.9 | 3.7 |
| Qwen3.5-4B Q4_0 llama.cpp GPU | 4,633 | 281 | 14.5 | 2.64 |
| Qwen3-4B Q8 MNN GPU | 4,975 | 180 | 12.6 | 4.16 |
| Qwen3-4B Q4 MNN GPU | 2,964 | 191 | 19.7 | 3.2 |
| Qwen3-4B Q4 MNN CPU | 2,772 | 41 | 16.8 | 4.41 |
| Qwen3-4B Q4_0 llama.cpp GPU | 5,647 | 315 | 16.7 | 2.61 |
| Qwen3-4B Q4_0 llama.cpp CPU | 4,561 | 56.4 | 16.3 | 3.7 |
| Qwen3.5-2B F16 llama.cpp CPU | 3,907 | 23.5 | 14.7 | 7.83 |
| Qwen3.5-2B F16 MNN CPU | 6,475 | 113 | 14.1 | 2.64 |
| Qwen3.5-2B Q8 MNN CPU | 2,206 | 169 | 31.4 | 1.72 |
| Qwen3.5-2B Q8_0 llama.cpp CPU | 4,142 | 159 | 29.3 | 1.63 |
| Qwen3.5-2B Q8_0 llama.cpp GPU | 4,157 | 551 | 27.6 | 1.43 |
| Qwen3.5-2B Q8 MNN GPU | 2,810 | 458 | 26 | 1.41 |
| Qwen3.5-2B Q4 MNN GPU | 1,470 | 669 | 43.2 | 0.805 |
| Qwen3.5-2B Q4_0 llama.cpp GPU | 2,980 | 641 | 38.1 | 1.17 |
| Qwen3.5-2B Q4 MNN CPU | 1,512 | 158 | 37.2 | 1.32 |
| Qwen3.5-2B Q4_0 llama.cpp CPU | 2,523 | 150 | 32.7 | 1.45 |
| Qwen3-1.7B F16 llama.cpp CPU | 4,115 | 15.9 | 15.9 | 9.02 |
| Qwen3-1.7B F16 MNN CPU | 5,220 | 79.4 | 13.6 | 3.34 |
| Qwen3-1.7B Q8_0 llama.cpp CPU | 3,520 | 150 | 30.8 | 1.66 |
| Qwen3-1.7B Q8 MNN CPU | 2,716 | 136 | 29.6 | 2 |
| Qwen3-1.7B Q8_0 llama.cpp GPU | 5,169 | 164 | 28.1 | 1.9 |
| Qwen3-1.7B Q8 MNN GPU | 2,479 | 443 | 22.8 | 1.58 |
| Qwen3-1.7B Q4 MNN CPU | 1,286 | 103 | 36.8 | 1.54 |
| Qwen3-1.7B Q4_0 llama.cpp CPU | 2,140 | 144 | 34.9 | 1.37 |
| Qwen3-1.7B Q4_0 llama.cpp GPU | 3,113 | 729 | 31.4 | 1.21 |
| Qwen3-1.7B Q4 MNN GPU | 1,443 | 486 | 25.6 | 1.18 |
| Qwen3.5-0.8B F16 llama.cpp GPU | 4,685 | 847 | 35 | 0.875 |
| Qwen3.5-0.8B F16 MNN CPU | 3,068 | 250 | 34.5 | 1.09 |
| Qwen3.5-0.8B F16 llama.cpp CPU | 1,641 | 61 | 32.2 | 3.08 |
| Qwen3.5-0.8B Q8 MNN CPU | 940 | 356 | 69.2 | 0.582 |
| Qwen3.5-0.8B Q8_0 llama.cpp CPU | 1,735 | 316 | 59.6 | 0.747 |
| Qwen3.5-0.8B Q8_0 llama.cpp GPU | 2,273 | 1,041 | 53 | 0.617 |
| Qwen3.5-0.8B Q8 MNN GPU | 1,108 | 982 | 52.6 | 0.628 |
| Qwen3.5-0.8B Q4 MNN CPU | 568 | 337 | 80 | 0.459 |
| Qwen3.5-0.8B Q4 MNN GPU | 733 | 1,292 | 75.9 | 0.373 |
| Qwen3.5-0.8B Q4_0 llama.cpp GPU | 1,883 | 1,120 | 61.4 | 0.496 |
| Qwen3.5-0.8B Q4_0 llama.cpp CPU | 1,115 | 307 | 60.1 | 0.688 |
| Qwen3-0.6B F16 llama.cpp GPU | 4,464 | 627 | 41.2 | 0.8 |
| Qwen3-0.6B F16 llama.cpp CPU | 1,626 | 67.2 | 38.4 | 2.82 |
| Qwen3-0.6B F16 MNN CPU | 2,081 | 184 | 37.3 | 1.05 |
| Qwen3-0.6B Q8_0 llama.cpp CPU | 1,291 | 315 | 67.8 | 0.678 |
| Qwen3-0.6B Q8 MNN CPU | 1,029 | 424 | 66.4 | 0.613 |
| Qwen3-0.6B Q8_0 llama.cpp GPU | 2,017 | 472 | 57.6 | 0.632 |
| Qwen3-0.6B Q8 MNN GPU | 1,002 | 1,178 | 25.6 | 0.65 |
| Qwen3-0.6B Q4 MNN CPU | 589 | 398 | 79 | 0.507 |
| Qwen3-0.6B Q4_0 llama.cpp CPU | 833 | 309 | 72 | 0.593 |
| Qwen3-0.6B Q4_0 llama.cpp GPU | 1,552 | 1,680 | 61.7 | 0.479 |
| Qwen3-0.6B Q4 MNN GPU | 707 | 1,252 | 32 | 0.493 |
| SmolLM2-360M F16 llama.cpp GPU | 2,225 | 901 | 59 | 0.53 |
| SmolLM2-360M F16 MNN CPU | 1,035 | 326 | 58.4 | 0.7 |
| SmolLM2-360M F16 llama.cpp CPU | 779 | 95.5 | 50.3 | 1.79 |
| SmolLM2-360M Q8 MNN CPU | 509 | 524 | 99.6 | 0.376 |
| SmolLM2-360M Q8_0 llama.cpp CPU | 824 | 472 | 98.4 | 0.41 |
| SmolLM2-360M Q8_0 llama.cpp GPU | 1,326 | 679 | 79.6 | 0.442 |
| SmolLM2-360M Q8 MNN GPU | 624 | 1,562 | 37 | 0.456 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 509 | 456 | 125 | 0.346 |
| SmolLM2-360M Q4 MNN CPU | 340 | 488 | 115 | 0.308 |
| SmolLM2-360M Q4_0 llama.cpp GPU | 1,009 | 1,830 | 85.6 | 0.36 |
| SmolLM2-360M Q4 MNN GPU | 444 | 1,653 | 39.3 | 0.415 |
| Gemma3-270M F16 llama.cpp CPU | 602 | 282 | 81.8 | 0.689 |
| Gemma3-270M F16 MNN CPU | 1,528 | 861 | 67.9 | 0.349 |
| Gemma3-270M F16 llama.cpp GPU | 2,534 | 1,888 | 55.8 | 0.353 |
| Gemma3-270M Q8_0 llama.cpp CPU | 634 | 1,105 | 169 | 0.214 |
| Gemma3-270M Q8 MNN CPU | 694 | 1,329 | 101 | 0.232 |
| Gemma3-270M Q8_0 llama.cpp GPU | 1,591 | 1,551 | 84.6 | 0.279 |
| Gemma3-270M Q8 MNN GPU | 524 | 3,614 | 23.8 | 0.306 |
| Gemma3-270M Q4_0 llama.cpp CPU | 535 | 1,090 | 186 | 0.18 |
| Gemma3-270M Q4 MNN CPU | 285 | 1,278 | 116 | 0.175 |
| Gemma3-270M Q4_0 llama.cpp GPU | 1,538 | 2,875 | 73.2 | 0.252 |
| Gemma3-270M Q4 MNN GPU | 391 | 3,889 | 27.4 | 0.271 |
| SmolLM2-135M F16 MNN CPU | 352 | 845 | 127 | 0.2 |
| SmolLM2-135M F16 llama.cpp CPU | 309 | 260 | 119 | 0.632 |
| SmolLM2-135M F16 llama.cpp GPU | 1,265 | 2,430 | 97.5 | 0.216 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 326 | 1,045 | 226 | 0.143 |
| SmolLM2-135M Q8 MNN CPU | 238 | 1,087 | 185 | 0.172 |
| SmolLM2-135M Q8_0 llama.cpp GPU | 846 | 1,896 | 99.3 | 0.251 |
| SmolLM2-135M Q8 MNN GPU | 342 | 3,626 | 40 | 0.239 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 220 | 1,032 | 261 | 0.136 |
| SmolLM2-135M Q4 MNN CPU | 170 | 1,027 | 206 | 0.119 |
| SmolLM2-135M Q4_0 llama.cpp GPU | 791 | 3,634 | 93.2 | 0.22 |
| SmolLM2-135M Q4 MNN GPU | 274 | 3,666 | 42.2 | 0.226 |

</details>

<details><summary>Filtered out (6) and cannot run (11)</summary>

- **Peak memory over 7,600 MB (6):** Qwen3-1.7B F16 llama.cpp GPU (11,362 MB), Qwen3.5-2B F16 llama.cpp GPU (10,039 MB), Qwen3-4B Q8_0 llama.cpp CPU (8,715 MB), Qwen3-4B Q8_0 llama.cpp GPU (9,544 MB), Qwen3-4B F16 llama.cpp CPU (8,212 MB), Qwen3-4B F16 llama.cpp GPU (18,196 MB)
- **Cannot run on this phone (11):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-2B F16 MNN GPU (crash/error (exit 139)), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM)

</details>

### E20

**Easy · OnePlus 15 · dialogsum · Overnight call summaries** (overnight job): the built-in dialer summarizes the day's recorded calls overnight. 175 prefilled + 40 answer tokens per request (30-token prefix cached); first token ≤ 30 s, answer done ≤ 60 s; 10 requests ≤ 25% of a charge a night.

Limits: peak memory ≤ 7,600 MB · prefill ≥ 5.83 tokens/s · decode ≥ 2 tokens/s · energy ≤ 2,529 J per request.

**Pick: Qwen3.5-4B Q8, MNN, CPU** (5,355 MB, 67.6 / 14.2 tokens/s, 25.1 J). Kept 87 of 104 configurations (84%); 6 filtered out; 11 cannot run on this phone. The Factory's most accurate dialogsum student (0.4817 ROUGE-L, Qwen3-4B-Instruct-2507 Q8_0) fits under these limits.

![E20](figures/scenarios/E20.png)

<details><summary>Kept pool (87), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-4B Q8 MNN CPU **(pick)** | 5,355 | 67.6 | 14.2 | 25.1 |
| Qwen3.5-4B Q8 MNN GPU | 5,586 | 204 | 13.4 | 21 |
| Qwen3.5-4B Q8_0 llama.cpp GPU | 6,406 | 240 | 12.6 | 20.5 |
| Qwen3.5-4B Q4 MNN GPU | 3,040 | 275 | 21.7 | 11.8 |
| Qwen3.5-4B Q4 MNN CPU | 2,609 | 62.5 | 16.9 | 14.9 |
| Qwen3.5-4B Q4_0 llama.cpp CPU | 5,263 | 59.8 | 15.9 | 18.6 |
| Qwen3.5-4B Q4_0 llama.cpp GPU | 4,633 | 281 | 14.5 | 15.1 |
| Qwen3-4B Q8 MNN GPU | 4,975 | 180 | 12.6 | 23.8 |
| Qwen3-4B Q4 MNN GPU | 2,964 | 191 | 19.7 | 16.7 |
| Qwen3-4B Q4 MNN CPU | 2,772 | 41 | 16.8 | 18.6 |
| Qwen3-4B Q4_0 llama.cpp GPU | 5,647 | 315 | 16.7 | 15.6 |
| Qwen3-4B Q4_0 llama.cpp CPU | 4,561 | 56.4 | 16.3 | 18.1 |
| Qwen3.5-2B F16 llama.cpp CPU | 3,907 | 23.5 | 14.7 | 32.7 |
| Qwen3.5-2B F16 MNN CPU | 6,475 | 113 | 14.1 | 15 |
| Qwen3.5-2B Q8 MNN CPU | 2,206 | 169 | 31.4 | 8.79 |
| Qwen3.5-2B Q8_0 llama.cpp CPU | 4,142 | 159 | 29.3 | 8.83 |
| Qwen3.5-2B Q8_0 llama.cpp GPU | 4,157 | 551 | 27.6 | 9.05 |
| Qwen3.5-2B Q8 MNN GPU | 2,810 | 458 | 26 | 8.85 |
| Qwen3.5-2B Q4 MNN GPU | 1,470 | 669 | 43.2 | 4.95 |
| Qwen3.5-2B Q4_0 llama.cpp GPU | 2,980 | 641 | 38.1 | 6.84 |
| Qwen3.5-2B Q4 MNN CPU | 1,512 | 158 | 37.2 | 6.41 |
| Qwen3.5-2B Q4_0 llama.cpp CPU | 2,523 | 150 | 32.7 | 7.79 |
| Qwen3-1.7B F16 llama.cpp CPU | 4,115 | 15.9 | 15.9 | 35.9 |
| Qwen3-1.7B F16 MNN CPU | 5,220 | 79.4 | 13.6 | 16.4 |
| Qwen3-1.7B Q8_0 llama.cpp CPU | 3,520 | 150 | 30.8 | 8.57 |
| Qwen3-1.7B Q8 MNN CPU | 2,716 | 136 | 29.6 | 9.77 |
| Qwen3-1.7B Q8_0 llama.cpp GPU | 5,169 | 164 | 28.1 | 10.5 |
| Qwen3-1.7B Q8 MNN GPU | 2,479 | 443 | 22.8 | 9.54 |
| Qwen3-1.7B Q4 MNN CPU | 1,286 | 103 | 36.8 | 6.83 |
| Qwen3-1.7B Q4_0 llama.cpp CPU | 2,140 | 144 | 34.9 | 7.19 |
| Qwen3-1.7B Q4_0 llama.cpp GPU | 3,113 | 729 | 31.4 | 7.36 |
| Qwen3-1.7B Q4 MNN GPU | 1,443 | 486 | 25.6 | 6.75 |
| Qwen3.5-0.8B F16 llama.cpp GPU | 4,685 | 847 | 35 | 5.98 |
| Qwen3.5-0.8B F16 MNN CPU | 3,068 | 250 | 34.5 | 5.92 |
| Qwen3.5-0.8B F16 llama.cpp CPU | 1,641 | 61 | 32.2 | 13.1 |
| Qwen3.5-0.8B Q8 MNN CPU | 940 | 356 | 69.2 | 3.05 |
| Qwen3.5-0.8B Q8_0 llama.cpp CPU | 1,735 | 316 | 59.6 | 3.97 |
| Qwen3.5-0.8B Q8_0 llama.cpp GPU | 2,273 | 1,041 | 53 | 4.09 |
| Qwen3.5-0.8B Q8 MNN GPU | 1,108 | 982 | 52.6 | 3.76 |
| Qwen3.5-0.8B Q4 MNN CPU | 568 | 337 | 80 | 2.29 |
| Qwen3.5-0.8B Q4 MNN GPU | 733 | 1,292 | 75.9 | 2.15 |
| Qwen3.5-0.8B Q4_0 llama.cpp GPU | 1,883 | 1,120 | 61.4 | 3 |
| Qwen3.5-0.8B Q4_0 llama.cpp CPU | 1,115 | 307 | 60.1 | 3.6 |
| Qwen3-0.6B F16 llama.cpp GPU | 4,464 | 627 | 41.2 | 5.13 |
| Qwen3-0.6B F16 llama.cpp CPU | 1,626 | 67.2 | 38.4 | 11.7 |
| Qwen3-0.6B F16 MNN CPU | 2,081 | 184 | 37.3 | 5.58 |
| Qwen3-0.6B Q8_0 llama.cpp CPU | 1,291 | 315 | 67.8 | 3.46 |
| Qwen3-0.6B Q8 MNN CPU | 1,029 | 424 | 66.4 | 3.16 |
| Qwen3-0.6B Q8_0 llama.cpp GPU | 2,017 | 472 | 57.6 | 3.74 |
| Qwen3-0.6B Q8 MNN GPU | 1,002 | 1,178 | 25.6 | 4.22 |
| Qwen3-0.6B Q4 MNN CPU | 589 | 398 | 79 | 2.46 |
| Qwen3-0.6B Q4_0 llama.cpp CPU | 833 | 309 | 72 | 2.98 |
| Qwen3-0.6B Q4_0 llama.cpp GPU | 1,552 | 1,680 | 61.7 | 3.19 |
| Qwen3-0.6B Q4 MNN GPU | 707 | 1,252 | 32 | 3.07 |
| SmolLM2-360M F16 llama.cpp GPU | 2,225 | 901 | 59 | 3.41 |
| SmolLM2-360M F16 MNN CPU | 1,035 | 326 | 58.4 | 3.59 |
| SmolLM2-360M F16 llama.cpp CPU | 779 | 95.5 | 50.3 | 7.24 |
| SmolLM2-360M Q8 MNN CPU | 509 | 524 | 99.6 | 1.9 |
| SmolLM2-360M Q8_0 llama.cpp CPU | 824 | 472 | 98.4 | 2.08 |
| SmolLM2-360M Q8_0 llama.cpp GPU | 1,326 | 679 | 79.6 | 2.66 |
| SmolLM2-360M Q8 MNN GPU | 624 | 1,562 | 37 | 2.97 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 509 | 456 | 125 | 1.66 |
| SmolLM2-360M Q4 MNN CPU | 340 | 488 | 115 | 1.51 |
| SmolLM2-360M Q4_0 llama.cpp GPU | 1,009 | 1,830 | 85.6 | 2.18 |
| SmolLM2-360M Q4 MNN GPU | 444 | 1,653 | 39.3 | 2.6 |
| Gemma3-270M F16 llama.cpp CPU | 602 | 282 | 81.8 | 3.22 |
| Gemma3-270M F16 MNN CPU | 1,528 | 861 | 67.9 | 2.12 |
| Gemma3-270M F16 llama.cpp GPU | 2,534 | 1,888 | 55.8 | 2.4 |
| Gemma3-270M Q8_0 llama.cpp CPU | 634 | 1,105 | 169 | 1.16 |
| Gemma3-270M Q8 MNN CPU | 694 | 1,329 | 101 | 1.38 |
| Gemma3-270M Q8_0 llama.cpp GPU | 1,591 | 1,551 | 84.6 | 1.8 |
| Gemma3-270M Q8 MNN GPU | 524 | 3,614 | 23.8 | 2.21 |
| Gemma3-270M Q4_0 llama.cpp CPU | 535 | 1,090 | 186 | 0.941 |
| Gemma3-270M Q4 MNN CPU | 285 | 1,278 | 116 | 1.02 |
| Gemma3-270M Q4_0 llama.cpp GPU | 1,538 | 2,875 | 73.2 | 1.65 |
| Gemma3-270M Q4 MNN GPU | 391 | 3,889 | 27.4 | 1.93 |
| SmolLM2-135M F16 MNN CPU | 352 | 845 | 127 | 1.05 |
| SmolLM2-135M F16 llama.cpp CPU | 309 | 260 | 119 | 2.6 |
| SmolLM2-135M F16 llama.cpp GPU | 1,265 | 2,430 | 97.5 | 1.44 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 326 | 1,045 | 226 | 0.756 |
| SmolLM2-135M Q8 MNN CPU | 238 | 1,087 | 185 | 0.928 |
| SmolLM2-135M Q8_0 llama.cpp GPU | 846 | 1,896 | 99.3 | 1.61 |
| SmolLM2-135M Q8 MNN GPU | 342 | 3,626 | 40 | 1.66 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 220 | 1,032 | 261 | 0.711 |
| SmolLM2-135M Q4 MNN CPU | 170 | 1,027 | 206 | 0.609 |
| SmolLM2-135M Q4_0 llama.cpp GPU | 791 | 3,634 | 93.2 | 1.47 |
| SmolLM2-135M Q4 MNN GPU | 274 | 3,666 | 42.2 | 1.57 |

</details>

<details><summary>Filtered out (6) and cannot run (11)</summary>

- **Peak memory over 7,600 MB (6):** Qwen3-1.7B F16 llama.cpp GPU (11,362 MB), Qwen3.5-2B F16 llama.cpp GPU (10,039 MB), Qwen3-4B Q8_0 llama.cpp CPU (8,715 MB), Qwen3-4B Q8_0 llama.cpp GPU (9,544 MB), Qwen3-4B F16 llama.cpp CPU (8,212 MB), Qwen3-4B F16 llama.cpp GPU (18,196 MB)
- **Cannot run on this phone (11):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-2B F16 MNN GPU (crash/error (exit 139)), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM)

</details>

### M01

**Medium · OnePlus 15 · clinc150 · Offline assistant app** (dedicated app): a private assistant app that routes typed requests on the device. 515 prefilled + 4 answer tokens per request (540-token prefix cached); first token ≤ 1 s, answer done ≤ 5 s; 30 requests ≤ 1% of a charge a day.

Limits: peak memory ≤ 6,000 MB · prefill ≥ 515 tokens/s · decode ≥ 1 tokens/s · energy ≤ 33.7 J per request.

**Pick: Qwen3.5-2B Q8_0, llama.cpp, GPU** (4,163 MB, 551 / 27.6 tokens/s, 5.11 J). Kept 39 of 104 configurations (38%); 54 filtered out; 11 cannot run on this phone. The Factory's most accurate clinc150 student (0.9372 macro-F1, Qwen3-4B-Instruct-2507 Q8_0) **does not fit** under these limits.

![M01](figures/scenarios/M01.png)

<details><summary>Kept pool (39), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-2B Q8_0 llama.cpp GPU **(pick)** | 4,163 | 551 | 27.6 | 5.11 |
| Qwen3.5-2B Q4 MNN GPU | 1,477 | 669 | 43.2 | 3.13 |
| Qwen3.5-2B Q4_0 llama.cpp GPU | 2,986 | 641 | 38.1 | 5.07 |
| Qwen3-1.7B Q4_0 llama.cpp GPU | 3,173 | 729 | 31.4 | 4.81 |
| Qwen3.5-0.8B F16 llama.cpp GPU | 4,691 | 847 | 35 | 2.4 |
| Qwen3.5-0.8B Q8_0 llama.cpp GPU | 2,280 | 1,041 | 53 | 1.9 |
| Qwen3.5-0.8B Q8 MNN GPU | 1,115 | 982 | 52.6 | 2.62 |
| Qwen3.5-0.8B Q4 MNN GPU | 739 | 1,292 | 75.9 | 1.7 |
| Qwen3.5-0.8B Q4_0 llama.cpp GPU | 1,890 | 1,120 | 61.4 | 2.03 |
| Qwen3-0.6B F16 llama.cpp GPU | 4,524 | 627 | 41.2 | 2.76 |
| Qwen3-0.6B Q8 MNN GPU | 1,062 | 1,178 | 25.6 | 2.16 |
| Qwen3-0.6B Q4_0 llama.cpp GPU | 1,612 | 1,680 | 61.7 | 1.45 |
| Qwen3-0.6B Q4 MNN GPU | 767 | 1,252 | 32 | 1.86 |
| SmolLM2-360M F16 llama.cpp GPU | 2,246 | 901 | 59 | 1.81 |
| SmolLM2-360M Q8 MNN CPU | 530 | 524 | 99.6 | 2.15 |
| SmolLM2-360M Q8_0 llama.cpp GPU | 1,348 | 679 | 79.6 | 1.82 |
| SmolLM2-360M Q8 MNN GPU | 645 | 1,562 | 37 | 1.5 |
| SmolLM2-360M Q4_0 llama.cpp GPU | 1,030 | 1,830 | 85.6 | 1.45 |
| SmolLM2-360M Q4 MNN GPU | 465 | 1,653 | 39.3 | 1.53 |
| Gemma3-270M F16 MNN CPU | 1,529 | 861 | 67.9 | 1.39 |
| Gemma3-270M F16 llama.cpp GPU | 2,536 | 1,888 | 55.8 | 0.986 |
| Gemma3-270M Q8_0 llama.cpp CPU | 636 | 1,105 | 169 | 1.08 |
| Gemma3-270M Q8 MNN CPU | 696 | 1,329 | 101 | 0.985 |
| Gemma3-270M Q8_0 llama.cpp GPU | 1,592 | 1,551 | 84.6 | 0.954 |
| Gemma3-270M Q8 MNN GPU | 526 | 3,614 | 23.8 | 0.64 |
| Gemma3-270M Q4_0 llama.cpp CPU | 536 | 1,090 | 186 | 0.978 |
| Gemma3-270M Q4 MNN CPU | 287 | 1,278 | 116 | 0.779 |
| Gemma3-270M Q4_0 llama.cpp GPU | 1,540 | 2,875 | 73.2 | 0.817 |
| Gemma3-270M Q4 MNN GPU | 393 | 3,889 | 27.4 | 0.619 |
| SmolLM2-135M F16 MNN CPU | 364 | 845 | 127 | 1.09 |
| SmolLM2-135M F16 llama.cpp GPU | 1,277 | 2,430 | 97.5 | 0.647 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 338 | 1,045 | 226 | 0.758 |
| SmolLM2-135M Q8 MNN CPU | 250 | 1,087 | 185 | 0.889 |
| SmolLM2-135M Q8_0 llama.cpp GPU | 858 | 1,896 | 99.3 | 0.856 |
| SmolLM2-135M Q8 MNN GPU | 354 | 3,626 | 40 | 0.615 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 232 | 1,032 | 261 | 0.732 |
| SmolLM2-135M Q4 MNN CPU | 182 | 1,027 | 206 | 0.669 |
| SmolLM2-135M Q4_0 llama.cpp GPU | 803 | 3,634 | 93.2 | 0.671 |
| SmolLM2-135M Q4 MNN GPU | 286 | 3,666 | 42.2 | 0.582 |

</details>

<details><summary>Filtered out (54) and cannot run (11)</summary>

- **Peak memory over 6,000 MB (8):** Qwen3-1.7B F16 llama.cpp GPU (11,422 MB), Qwen3.5-2B F16 MNN CPU (6,481 MB), Qwen3.5-2B F16 llama.cpp GPU (10,045 MB), Qwen3-4B Q8_0 llama.cpp CPU (8,792 MB), Qwen3-4B Q8_0 llama.cpp GPU (9,621 MB), Qwen3-4B F16 llama.cpp CPU (8,289 MB), Qwen3-4B F16 llama.cpp GPU (18,273 MB), Qwen3.5-4B Q8_0 llama.cpp GPU (6,423 MB)
- **Prefill under 515 tokens/s (54):** SmolLM2-135M F16 llama.cpp CPU (260), Gemma3-270M F16 llama.cpp CPU (282), SmolLM2-360M Q4_0 llama.cpp CPU (456), SmolLM2-360M Q4 MNN CPU (488), SmolLM2-360M Q8_0 llama.cpp CPU (472), SmolLM2-360M F16 llama.cpp CPU (95.5), SmolLM2-360M F16 MNN CPU (326), Qwen3-0.6B Q4_0 llama.cpp CPU (309), Qwen3-0.6B Q4 MNN CPU (398), Qwen3-0.6B Q8_0 llama.cpp CPU (315), Qwen3-0.6B Q8 MNN CPU (424), Qwen3-0.6B Q8_0 llama.cpp GPU (472), Qwen3-0.6B F16 llama.cpp CPU (67.2), Qwen3-0.6B F16 MNN CPU (184), Qwen3.5-0.8B Q4_0 llama.cpp CPU (307), Qwen3.5-0.8B Q4 MNN CPU (337), Qwen3.5-0.8B Q8_0 llama.cpp CPU (316), Qwen3.5-0.8B Q8 MNN CPU (356), Qwen3.5-0.8B F16 llama.cpp CPU (61), Qwen3.5-0.8B F16 MNN CPU (250), Qwen3-1.7B Q4_0 llama.cpp CPU (144), Qwen3-1.7B Q4 MNN CPU (103), Qwen3-1.7B Q4 MNN GPU (486), Qwen3-1.7B Q8_0 llama.cpp CPU (150), Qwen3-1.7B Q8 MNN CPU (136), Qwen3-1.7B Q8_0 llama.cpp GPU (164), Qwen3-1.7B Q8 MNN GPU (443), Qwen3-1.7B F16 llama.cpp CPU (15.9), Qwen3-1.7B F16 MNN CPU (79.4), Qwen3-1.7B F16 llama.cpp GPU (225), Qwen3.5-2B Q4_0 llama.cpp CPU (150), Qwen3.5-2B Q4 MNN CPU (158), Qwen3.5-2B Q8_0 llama.cpp CPU (159), Qwen3.5-2B Q8 MNN CPU (169), Qwen3.5-2B Q8 MNN GPU (458), Qwen3.5-2B F16 llama.cpp CPU (23.5), Qwen3.5-2B F16 MNN CPU (113), Qwen3.5-2B F16 llama.cpp GPU (437), Qwen3-4B Q4_0 llama.cpp CPU (56.4), Qwen3-4B Q4 MNN CPU (41), Qwen3-4B Q4_0 llama.cpp GPU (315), Qwen3-4B Q4 MNN GPU (191), Qwen3-4B Q8_0 llama.cpp CPU (58.8), Qwen3-4B Q8_0 llama.cpp GPU (63.7), Qwen3-4B Q8 MNN GPU (180), Qwen3-4B F16 llama.cpp CPU (8.93), Qwen3-4B F16 llama.cpp GPU (88.2), Qwen3.5-4B Q4_0 llama.cpp CPU (59.8), Qwen3.5-4B Q4 MNN CPU (62.5), Qwen3.5-4B Q4_0 llama.cpp GPU (281), Qwen3.5-4B Q4 MNN GPU (275), Qwen3.5-4B Q8 MNN CPU (67.6), Qwen3.5-4B Q8_0 llama.cpp GPU (240), Qwen3.5-4B Q8 MNN GPU (204)
- **Energy over 33.7 J per request (4):** Qwen3-1.7B F16 llama.cpp CPU (67.7 J), Qwen3.5-2B F16 llama.cpp CPU (56.2 J), Qwen3-4B F16 llama.cpp CPU (159 J), Qwen3.5-4B Q8 MNN CPU (36.7 J)
- **Cannot run on this phone (11):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-2B F16 MNN GPU (crash/error (exit 139)), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM)

</details>

### M02

**Medium · OnePlus 8 Pro · goemotions · Comment tone check** (feature inside an app): warn before posting a comment that reads as angry, in a social app. 57 prefilled + 5 answer tokens per request (85-token prefix cached); first token ≤ 0.5 s, answer done ≤ 3 s; 10 requests ≤ 0.5% of a charge a day.

Limits: peak memory ≤ 1,024 MB · prefill ≥ 114 tokens/s · decode ≥ 2 tokens/s · energy ≤ 31.3 J per request.

**Pick: Qwen3.5-0.8B Q8, MNN, CPU** (926 MB, 182 / 26 tokens/s, 2.87 J). Kept 32 of 104 configurations (31%); 47 filtered out; 25 cannot run on this phone. The Factory's most accurate goemotions student (0.5979 Ekman macro-F1, Qwen3-4B-Instruct-2507 Q8_0) **does not fit** under these limits.

![M02](figures/scenarios/M02.png)

<details><summary>Kept pool (32), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-0.8B Q8 MNN CPU **(pick)** | 926 | 182 | 26 | 2.87 |
| Qwen3.5-0.8B Q8 MNN GPU | 959 | 182 | 17.9 | 1.78 |
| Qwen3.5-0.8B Q4 MNN CPU | 550 | 167 | 45.9 | 2.28 |
| Qwen3.5-0.8B Q4 MNN GPU | 583 | 207 | 24.1 | 1.15 |
| Qwen3-0.6B Q8 MNN CPU | 962 | 239 | 27.8 | 2.51 |
| Qwen3-0.6B Q8 MNN GPU | 844 | 213 | 8.89 | 1.88 |
| Qwen3-0.6B Q4_0 llama.cpp CPU | 833 | 261 | 48.2 | 2.02 |
| Qwen3-0.6B Q4 MNN CPU | 537 | 227 | 42.8 | 2 |
| Qwen3-0.6B Q4 MNN GPU | 546 | 214 | 9.15 | 1.49 |
| SmolLM2-360M F16 llama.cpp CPU | 779 | 161 | 30.3 | 4.01 |
| SmolLM2-360M F16 MNN CPU | 803 | 280 | 25.9 | 2.46 |
| SmolLM2-360M Q8_0 llama.cpp CPU | 825 | 377 | 51.2 | 1.67 |
| SmolLM2-360M Q8 MNN CPU | 492 | 342 | 44.6 | 1.63 |
| SmolLM2-360M Q8 MNN GPU | 514 | 298 | 9.25 | 1.33 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 509 | 379 | 71.7 | 1.33 |
| SmolLM2-360M Q4 MNN CPU | 312 | 326 | 67.6 | 1.34 |
| SmolLM2-360M Q4 MNN GPU | 333 | 299 | 9.3 | 1.15 |
| Gemma3-270M F16 llama.cpp CPU | 602 | 484 | 42.8 | 1.82 |
| Gemma3-270M Q8_0 llama.cpp CPU | 634 | 1,013 | 70.4 | 0.877 |
| Gemma3-270M Q8 MNN CPU | 395 | 926 | 46.2 | 0.997 |
| Gemma3-270M Q8 MNN GPU | 430 | 736 | 8.35 | 0.873 |
| Gemma3-270M Q4_0 llama.cpp CPU | 534 | 1,015 | 84.3 | 0.739 |
| Gemma3-270M Q4 MNN CPU | 261 | 898 | 65.3 | 0.781 |
| Gemma3-270M Q4 MNN GPU | 295 | 746 | 8.27 | 0.783 |
| SmolLM2-135M F16 llama.cpp CPU | 310 | 448 | 75.5 | 1.52 |
| SmolLM2-135M F16 MNN CPU | 458 | 722 | 66 | 0.94 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 326 | 917 | 116 | 0.683 |
| SmolLM2-135M Q8 MNN CPU | 217 | 867 | 95 | 0.655 |
| SmolLM2-135M Q8 MNN GPU | 253 | 743 | 9.84 | 0.678 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 220 | 919 | 150 | 0.572 |
| SmolLM2-135M Q4 MNN CPU | 152 | 836 | 138 | 0.537 |
| SmolLM2-135M Q4 MNN GPU | 186 | 743 | 9.88 | 0.631 |

</details>

<details><summary>Filtered out (47) and cannot run (25)</summary>

- **Peak memory over 1,024 MB (43):** Gemma3-270M Q4_0 llama.cpp GPU (1,429 MB), Gemma3-270M Q8_0 llama.cpp GPU (1,478 MB), Gemma3-270M F16 MNN CPU (1,435 MB), Gemma3-270M F16 llama.cpp GPU (1,886 MB), SmolLM2-360M Q8_0 llama.cpp GPU (1,216 MB), SmolLM2-360M F16 llama.cpp GPU (1,389 MB), Qwen3-0.6B Q4_0 llama.cpp GPU (1,315 MB), Qwen3-0.6B Q8_0 llama.cpp CPU (1,440 MB), Qwen3-0.6B Q8_0 llama.cpp GPU (1,908 MB), Qwen3-0.6B F16 llama.cpp CPU (1,626 MB), Qwen3-0.6B F16 MNN CPU (1,811 MB), Qwen3-0.6B F16 llama.cpp GPU (2,344 MB), Qwen3.5-0.8B Q4_0 llama.cpp CPU (1,114 MB), Qwen3.5-0.8B Q8_0 llama.cpp CPU (1,735 MB), Qwen3.5-0.8B F16 llama.cpp CPU (1,642 MB), Qwen3.5-0.8B F16 MNN CPU (2,906 MB), Qwen3-1.7B Q4_0 llama.cpp CPU (2,140 MB), Qwen3-1.7B Q4 MNN CPU (1,270 MB), Qwen3-1.7B Q4_0 llama.cpp GPU (2,753 MB), Qwen3-1.7B Q4 MNN GPU (1,211 MB), Qwen3-1.7B Q8_0 llama.cpp CPU (3,678 MB), Qwen3-1.7B Q8 MNN CPU (2,416 MB), Qwen3-1.7B Q8_0 llama.cpp GPU (4,474 MB), Qwen3-1.7B Q8 MNN GPU (2,072 MB), Qwen3-1.7B F16 llama.cpp CPU (4,196 MB), Qwen3-1.7B F16 llama.cpp GPU (4,908 MB), Qwen3.5-2B Q4_0 llama.cpp CPU (2,523 MB), Qwen3.5-2B Q4 MNN CPU (1,218 MB), Qwen3.5-2B Q4 MNN GPU (1,259 MB), Qwen3.5-2B Q8_0 llama.cpp CPU (4,141 MB), Qwen3.5-2B Q8 MNN CPU (2,974 MB), Qwen3.5-2B Q8 MNN GPU (2,221 MB), Qwen3.5-2B F16 llama.cpp CPU (3,908 MB), Qwen3-4B Q4_0 llama.cpp CPU (4,560 MB), Qwen3-4B Q4 MNN CPU (2,755 MB), Qwen3-4B Q4_0 llama.cpp GPU (5,216 MB), Qwen3-4B Q4 MNN GPU (2,580 MB), Qwen3-4B Q8 MNN CPU (5,065 MB), Qwen3-4B Q8 MNN GPU (4,179 MB), Qwen3.5-4B Q4_0 llama.cpp CPU (5,264 MB), Qwen3.5-4B Q4 MNN CPU (2,875 MB), Qwen3.5-4B Q4 MNN GPU (2,655 MB), Qwen3.5-4B Q8 MNN GPU (5,968 MB)
- **Prefill under 114 tokens/s (41):** SmolLM2-135M Q4_0 llama.cpp GPU (105), SmolLM2-135M Q8_0 llama.cpp GPU (11.4), SmolLM2-135M F16 llama.cpp GPU (5.44), Gemma3-270M Q4_0 llama.cpp GPU (77.8), Gemma3-270M Q8_0 llama.cpp GPU (11), Gemma3-270M F16 llama.cpp GPU (6.2), SmolLM2-360M Q4_0 llama.cpp GPU (58), SmolLM2-360M Q8_0 llama.cpp GPU (3.76), SmolLM2-360M F16 llama.cpp GPU (2.01), Qwen3-0.6B Q4_0 llama.cpp GPU (35.1), Qwen3-0.6B Q8_0 llama.cpp GPU (2.82), Qwen3-0.6B F16 llama.cpp CPU (99.5), Qwen3-0.6B F16 llama.cpp GPU (1.43), Qwen3.5-0.8B F16 llama.cpp CPU (80.2), Qwen3-1.7B Q4_0 llama.cpp CPU (99.3), Qwen3-1.7B Q4 MNN CPU (81.8), Qwen3-1.7B Q4_0 llama.cpp GPU (28.9), Qwen3-1.7B Q4 MNN GPU (77.3), Qwen3-1.7B Q8_0 llama.cpp CPU (96.8), Qwen3-1.7B Q8 MNN CPU (83.2), Qwen3-1.7B Q8_0 llama.cpp GPU (0.88), Qwen3-1.7B Q8 MNN GPU (73.8), Qwen3-1.7B F16 llama.cpp CPU (27.4), Qwen3-1.7B F16 llama.cpp GPU (0.46), Qwen3.5-2B Q4_0 llama.cpp CPU (98.8), Qwen3.5-2B Q4 MNN CPU (77.9), Qwen3.5-2B Q4 MNN GPU (102), Qwen3.5-2B Q8_0 llama.cpp CPU (94), Qwen3.5-2B Q8 MNN CPU (81.6), Qwen3.5-2B Q8 MNN GPU (83.7), Qwen3.5-2B F16 llama.cpp CPU (28.2), Qwen3-4B Q4_0 llama.cpp CPU (41.1), Qwen3-4B Q4 MNN CPU (32.1), Qwen3-4B Q4_0 llama.cpp GPU (10.9), Qwen3-4B Q4 MNN GPU (31.1), Qwen3-4B Q8 MNN CPU (31), Qwen3-4B Q8 MNN GPU (26.4), Qwen3.5-4B Q4_0 llama.cpp CPU (39.8), Qwen3.5-4B Q4 MNN CPU (29.6), Qwen3.5-4B Q4 MNN GPU (39.5), Qwen3.5-4B Q8 MNN GPU (32.7)
- **Decode under 2 tokens/s (2):** Qwen3-4B Q4_0 llama.cpp GPU (1.66), Qwen3-4B Q8 MNN GPU (0.71)
- **No energy reading (5):** SmolLM2-360M F16 llama.cpp GPU, Qwen3-0.6B Q8_0 llama.cpp GPU, Qwen3-0.6B F16 llama.cpp GPU, Qwen3-1.7B Q8_0 llama.cpp GPU, Qwen3-1.7B F16 llama.cpp GPU
- **Cannot run on this phone (25):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B Q4_0 llama.cpp GPU (not run), Qwen3.5-0.8B Q8_0 llama.cpp GPU (not run), Qwen3.5-0.8B F16 llama.cpp GPU (not run), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN CPU (does not fit in RAM), Qwen3-1.7B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-2B Q4_0 llama.cpp GPU (not run), Qwen3.5-2B Q8_0 llama.cpp GPU (not run), Qwen3.5-2B F16 MNN CPU (does not fit in RAM), Qwen3.5-2B F16 llama.cpp GPU (not run), Qwen3.5-2B F16 MNN GPU (crash/error (exit 139)), Qwen3-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp GPU (crash/error (exit 1)), Qwen3-4B F16 llama.cpp CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 llama.cpp GPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (does not fit in RAM), Qwen3.5-4B Q4_0 llama.cpp GPU (not run), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3.5-4B Q8 MNN CPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp GPU (not run)

</details>

### M03

**Medium · Galaxy S23 · sms_spam · Scam-check app** (dedicated app): paste a suspicious message into a scam-checker app. 42 prefilled + 2 answer tokens per request (67-token prefix cached); first token ≤ 1 s, answer done ≤ 5 s; 5 requests ≤ 0.5% of a charge a day.

Limits: peak memory ≤ 2,800 MB · prefill ≥ 42 tokens/s · decode ≥ 1 tokens/s · energy ≤ 54 J per request.

**Pick: Qwen3.5-4B Q4, MNN, CPU** (2,609 MB, 49.9 / 14.6 tokens/s, 5.97 J). Kept 54 of 104 configurations (52%); 28 filtered out; 22 cannot run on this phone. The Factory's most accurate sms_spam student (0.9609 minority-class F1, Qwen3-1.7B Q4_K_M) fits under these limits.

![M03](figures/scenarios/M03.png)

<details><summary>Kept pool (54), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-4B Q4 MNN CPU **(pick)** | 2,609 | 49.9 | 14.6 | 5.97 |
| Qwen3-4B Q4 MNN CPU | 2,782 | 53.5 | 14.1 | 5.9 |
| Qwen3.5-2B Q8 MNN CPU | 2,685 | 128 | 20.9 | 2.92 |
| Qwen3.5-2B Q4 MNN CPU | 1,236 | 134 | 34.1 | 2.57 |
| Qwen3.5-2B Q4 MNN GPU | 1,458 | 252 | 28 | 1.1 |
| Qwen3.5-2B Q4_0 llama.cpp CPU | 2,522 | 132 | 21.2 | 2.8 |
| Qwen3.5-2B Q4_0 llama.cpp GPU | 2,247 | 109 | 11.3 | 1.91 |
| Qwen3-1.7B Q8 MNN CPU | 2,397 | 132 | 20.4 | 2.76 |
| Qwen3-1.7B Q8 MNN GPU | 2,309 | 211 | 7.99 | 2.03 |
| Qwen3-1.7B Q4 MNN CPU | 1,290 | 138 | 31.3 | 2.43 |
| Qwen3-1.7B Q4_0 llama.cpp CPU | 2,140 | 119 | 24.4 | 2.86 |
| Qwen3-1.7B Q4 MNN GPU | 1,443 | 219 | 8.52 | 1.64 |
| Qwen3.5-0.8B Q8 MNN CPU | 1,345 | 274 | 47 | 1.36 |
| Qwen3.5-0.8B Q8_0 llama.cpp CPU | 1,734 | 260 | 41.2 | 1.55 |
| Qwen3.5-0.8B Q8 MNN GPU | 1,083 | 379 | 35.1 | 0.794 |
| Qwen3.5-0.8B Q8_0 llama.cpp GPU | 2,164 | 163 | 15.2 | 1.48 |
| Qwen3.5-0.8B Q4 MNN CPU | 691 | 273 | 73.6 | 1.18 |
| Qwen3.5-0.8B Q4 MNN GPU | 712 | 454 | 46.1 | 0.532 |
| Qwen3.5-0.8B Q4_0 llama.cpp GPU | 1,310 | 157 | 13.4 | 1.43 |
| Qwen3-0.6B F16 MNN CPU | 1,721 | 240 | 26.5 | 1.67 |
| Qwen3-0.6B Q8 MNN CPU | 856 | 368 | 49.8 | 1.11 |
| Qwen3-0.6B Q8_0 llama.cpp CPU | 1,390 | 216 | 47.1 | 1.59 |
| Qwen3-0.6B Q8 MNN GPU | 1,005 | 540 | 8.45 | 0.759 |
| Qwen3-0.6B Q4 MNN CPU | 548 | 371 | 72.7 | 0.951 |
| Qwen3-0.6B Q4_0 llama.cpp CPU | 832 | 232 | 49.8 | 1.48 |
| Qwen3-0.6B Q4_0 llama.cpp GPU | 1,506 | 133 | 14.9 | 1.52 |
| Qwen3-0.6B Q4 MNN GPU | 696 | 559 | 9.74 | 0.671 |
| SmolLM2-360M F16 MNN CPU | 826 | 405 | 40.8 | 1.05 |
| SmolLM2-360M F16 llama.cpp CPU | 779 | 42.1 | 25.9 | 6.05 |
| SmolLM2-360M Q8 MNN CPU | 499 | 553 | 79.9 | 0.729 |
| SmolLM2-360M Q8_0 llama.cpp CPU | 824 | 348 | 75.2 | 1.06 |
| SmolLM2-360M Q8 MNN GPU | 614 | 735 | 8.56 | 0.562 |
| SmolLM2-360M Q4 MNN CPU | 323 | 554 | 115 | 0.649 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 508 | 366 | 95.2 | 0.916 |
| SmolLM2-360M Q4_0 llama.cpp GPU | 961 | 219 | 49.5 | 0.938 |
| SmolLM2-360M Q4 MNN GPU | 433 | 763 | 9.09 | 0.507 |
| Gemma3-270M F16 MNN CPU | 1,487 | 1,082 | 56.2 | 0.561 |
| Gemma3-270M F16 llama.cpp CPU | 601 | 127 | 38.4 | 2.28 |
| Gemma3-270M Q8_0 llama.cpp CPU | 634 | 790 | 118 | 0.542 |
| Gemma3-270M Q8 MNN CPU | 567 | 1,465 | 82.2 | 0.415 |
| Gemma3-270M Q8 MNN GPU | 515 | 1,589 | 8.89 | 0.369 |
| Gemma3-270M Q4_0 llama.cpp CPU | 534 | 799 | 133 | 0.487 |
| Gemma3-270M Q4 MNN CPU | 273 | 1,511 | 108 | 0.354 |
| Gemma3-270M Q4_0 llama.cpp GPU | 1,498 | 361 | 33.3 | 0.606 |
| Gemma3-270M Q4 MNN GPU | 379 | 1,622 | 8.98 | 0.316 |
| SmolLM2-135M F16 MNN CPU | 340 | 976 | 112 | 0.415 |
| SmolLM2-135M F16 llama.cpp CPU | 309 | 120 | 68.5 | 2.22 |
| SmolLM2-135M Q8 MNN CPU | 230 | 1,509 | 175 | 0.311 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 326 | 786 | 169 | 0.448 |
| SmolLM2-135M Q8 MNN GPU | 329 | 1,753 | 9.09 | 0.313 |
| SmolLM2-135M Q4 MNN CPU | 162 | 1,518 | 224 | 0.278 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 220 | 793 | 204 | 0.417 |
| SmolLM2-135M Q4_0 llama.cpp GPU | 747 | 410 | 39.6 | 0.495 |
| SmolLM2-135M Q4 MNN GPU | 259 | 1,725 | 9.13 | 0.282 |

</details>

<details><summary>Filtered out (28) and cannot run (22)</summary>

- **Peak memory over 2,800 MB (18):** Qwen3-0.6B F16 llama.cpp GPU (3,602 MB), Qwen3.5-0.8B F16 MNN CPU (3,135 MB), Qwen3.5-0.8B F16 llama.cpp GPU (5,376 MB), Qwen3-1.7B Q4_0 llama.cpp GPU (3,069 MB), Qwen3-1.7B Q8_0 llama.cpp CPU (3,787 MB), Qwen3-1.7B Q8_0 llama.cpp GPU (4,429 MB), Qwen3-1.7B F16 llama.cpp CPU (4,196 MB), Qwen3-1.7B F16 llama.cpp GPU (7,795 MB), Qwen3.5-2B Q8_0 llama.cpp CPU (4,141 MB), Qwen3.5-2B Q8_0 llama.cpp GPU (3,650 MB), Qwen3.5-2B Q8 MNN GPU (3,315 MB), Qwen3.5-2B F16 llama.cpp CPU (3,907 MB), Qwen3-4B Q4_0 llama.cpp CPU (4,513 MB), Qwen3-4B Q4_0 llama.cpp GPU (5,400 MB), Qwen3-4B Q4 MNN GPU (2,966 MB), Qwen3.5-4B Q4_0 llama.cpp CPU (4,893 MB), Qwen3.5-4B Q4_0 llama.cpp GPU (3,775 MB), Qwen3.5-4B Q4 MNN GPU (3,033 MB)
- **Prefill under 42 tokens/s (15):** SmolLM2-135M Q8_0 llama.cpp GPU (25.8), SmolLM2-135M F16 llama.cpp GPU (23.3), Gemma3-270M Q8_0 llama.cpp GPU (26.8), Gemma3-270M F16 llama.cpp GPU (24.4), SmolLM2-360M Q8_0 llama.cpp GPU (8.9), SmolLM2-360M F16 llama.cpp GPU (7.69), Qwen3-0.6B Q8_0 llama.cpp GPU (6.29), Qwen3-0.6B F16 llama.cpp CPU (29.6), Qwen3-0.6B F16 llama.cpp GPU (5.35), Qwen3.5-0.8B F16 llama.cpp CPU (26.4), Qwen3-1.7B Q8_0 llama.cpp GPU (2.05), Qwen3-1.7B F16 llama.cpp CPU (9.25), Qwen3-1.7B F16 llama.cpp GPU (1.69), Qwen3.5-2B F16 llama.cpp CPU (9.4), Qwen3-4B Q4_0 llama.cpp GPU (40.4)
- **Energy over 54 J per request (2):** Qwen3-1.7B Q8_0 llama.cpp GPU (62.1 J), Qwen3-1.7B F16 llama.cpp GPU (92.8 J)
- **No energy reading (1):** Qwen3.5-0.8B Q4_0 llama.cpp CPU
- **Cannot run on this phone (22):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN CPU (does not fit in RAM), Qwen3-1.7B F16 MNN GPU (does not fit in RAM), Qwen3.5-2B F16 MNN CPU (does not fit in RAM), Qwen3.5-2B F16 llama.cpp GPU (crash/error (exit 1)), Qwen3.5-2B F16 MNN GPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp GPU (does not fit in RAM), Qwen3-4B Q8 MNN GPU (does not fit in RAM), Qwen3-4B F16 llama.cpp CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 llama.cpp GPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3.5-4B Q8 MNN CPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp GPU (does not fit in RAM), Qwen3.5-4B Q8 MNN GPU (does not fit in RAM)

</details>

### M04

**Medium · Redmi 9A · gec_bea19 · English journal corrections** (overnight job): correct the day's English journal entries of a learner, ready in the morning. 24 prefilled + 20 answer tokens per request (58-token prefix cached); first token ≤ 30 s, answer done ≤ 60 s; 60 requests ≤ 25% of a charge a night.

Limits: peak memory ≤ 1,900 MB · prefill ≥ 0.8 tokens/s · decode ≥ 1 tokens/s · energy ≤ 290 J per request.

**Pick: Qwen3.5-2B Q4, MNN, CPU** (1,663 MB, 4.58 / 3.25 tokens/s, 15.4 J). Kept 28 of 52 configurations (54%); 6 filtered out; 18 cannot run on this phone. The Factory's most accurate gec_bea19 student (0.5647 ERRANT F0.5, Qwen3-4B-Instruct-2507 Q8_0) **does not fit** under these limits.

![M04](figures/scenarios/M04.png)

<details><summary>Kept pool (28), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-2B Q4 MNN CPU **(pick)** | 1,663 | 4.58 | 3.25 | 15.4 |
| Qwen3.5-2B Q4_0 llama.cpp CPU | 1,307 | 2.2 | 1.24 | 35.1 |
| Qwen3-1.7B Q4 MNN CPU | 1,543 | 4.75 | 3.35 | 13.3 |
| Qwen3-1.7B Q4_0 llama.cpp CPU | 1,340 | 1.78 | 1.07 | 31.4 |
| Qwen3.5-0.8B Q8 MNN CPU | 1,241 | 7.75 | 4.65 | 9.57 |
| Qwen3.5-0.8B Q8_0 llama.cpp CPU | 910 | 4.31 | 2.2 | 20.7 |
| Qwen3.5-0.8B Q4 MNN CPU | 715 | 9.1 | 5.82 | 7.62 |
| Qwen3.5-0.8B Q4_0 llama.cpp CPU | 599 | 4.59 | 2.17 | 17.5 |
| Qwen3-0.6B Q8 MNN CPU | 1,023 | 9.59 | 5.35 | 7.15 |
| Qwen3-0.6B Q8_0 llama.cpp CPU | 907 | 3.18 | 1.67 | 19 |
| Qwen3-0.6B Q4 MNN CPU | 673 | 11.4 | 5.83 | 5.8 |
| Qwen3-0.6B Q4_0 llama.cpp CPU | 572 | 3.31 | 1.68 | 16.3 |
| SmolLM2-360M F16 MNN CPU | 1,614 | 15.9 | 4.1 | 8.67 |
| SmolLM2-360M Q8 MNN CPU | 509 | 12.7 | 7.55 | 4.84 |
| SmolLM2-360M Q8_0 llama.cpp CPU | 434 | 5.14 | 2.82 | 11.3 |
| SmolLM2-360M Q4 MNN CPU | 355 | 14.8 | 8.58 | 3.96 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 277 | 5.39 | 2.95 | 9.63 |
| Gemma3-270M F16 MNN CPU | 1,681 | 44.9 | 4.2 | 6.6 |
| Gemma3-270M Q8 MNN CPU | 745 | 35.2 | 6.71 | 3.84 |
| Gemma3-270M Q8_0 llama.cpp CPU | 338 | 11.3 | 4.56 | 6.68 |
| Gemma3-270M Q4 MNN CPU | 326 | 39.9 | 7.72 | 3.46 |
| Gemma3-270M Q4_0 llama.cpp CPU | 288 | 11.7 | 4.65 | 6.07 |
| SmolLM2-135M F16 MNN CPU | 637 | 43 | 8.17 | 3.57 |
| SmolLM2-135M F16 llama.cpp CPU | 304 | 1.54 | 1.09 | 26.7 |
| SmolLM2-135M Q8 MNN CPU | 225 | 32.5 | 13.2 | 2.27 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 177 | 11.2 | 5.6 | 5.24 |
| SmolLM2-135M Q4 MNN CPU | 158 | 36.5 | 16.3 | 1.87 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 124 | 11.6 | 5.76 | 4.61 |

</details>

<details><summary>Filtered out (6) and cannot run (18)</summary>

- **Peak memory over 1,900 MB (2):** Qwen3-1.7B Q8 MNN CPU (2,357 MB), Qwen3.5-2B Q8_0 llama.cpp CPU (2,116 MB)
- **Prefill under 0.8 tokens/s (3):** SmolLM2-360M F16 llama.cpp CPU (0.54), Qwen3-0.6B F16 llama.cpp CPU (0.38), Qwen3.5-0.8B F16 llama.cpp CPU (0.33)
- **Decode under 1 tokens/s (4):** Gemma3-270M F16 llama.cpp CPU (0.59), SmolLM2-360M F16 llama.cpp CPU (0.43), Qwen3-0.6B F16 llama.cpp CPU (0.26), Qwen3.5-0.8B F16 llama.cpp CPU (0.21)
- **Cannot run on this phone (18):** Qwen3-0.6B F16 MNN CPU (does not fit in RAM), Qwen3.5-0.8B F16 MNN CPU (does not fit in RAM), Qwen3-1.7B Q8_0 llama.cpp CPU (crash/error (exit 1)), Qwen3-1.7B F16 llama.cpp CPU (does not fit in RAM), Qwen3-1.7B F16 MNN CPU (does not fit in RAM), Qwen3.5-2B Q8 MNN CPU (does not fit in RAM), Qwen3.5-2B F16 llama.cpp CPU (does not fit in RAM), Qwen3.5-2B F16 MNN CPU (does not fit in RAM), Qwen3-4B Q4_0 llama.cpp CPU (does not fit in RAM), Qwen3-4B Q4 MNN CPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B F16 llama.cpp CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3.5-4B Q4_0 llama.cpp CPU (does not fit in RAM), Qwen3.5-4B Q4 MNN CPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3.5-4B Q8 MNN CPU (does not fit in RAM)

</details>

### M05

**Medium · OnePlus 15 · xlam_bfcl · Voice-assistant actions** (system voice assistant): turn a spoken request into a call to one of the assistant's phone actions (send a message, set an alarm, get the weather). 35 prefilled + 35 answer tokens per request (310-token prefix cached); first token ≤ 0.5 s, answer done ≤ 2 s; 20 requests ≤ 1% of a charge a day.

Limits: peak memory ≤ 1,536 MB · prefill ≥ 70 tokens/s · decode ≥ 24 tokens/s · energy ≤ 50.6 J per request.

**Pick: Qwen3.5-2B Q4, MNN, GPU** (1,470 MB, 669 / 43.2 tokens/s, 3.71 J). Kept 43 of 104 configurations (41%); 50 filtered out; 11 cannot run on this phone. The Factory's most accurate xlam_bfcl student (0.8520 argument match, Qwen3.5-4B Q4_K_M) **does not fit** under these limits.

![M05](figures/scenarios/M05.png)

<details><summary>Kept pool (43), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-2B Q4 MNN GPU **(pick)** | 1,470 | 669 | 43.2 | 3.71 |
| Qwen3.5-2B Q4 MNN CPU | 1,512 | 158 | 37.2 | 3.88 |
| Qwen3-1.7B Q4 MNN CPU | 1,286 | 103 | 36.8 | 3.68 |
| Qwen3-1.7B Q4 MNN GPU | 1,443 | 486 | 25.6 | 4.77 |
| Qwen3.5-0.8B Q8 MNN CPU | 940 | 356 | 69.2 | 2 |
| Qwen3.5-0.8B Q8 MNN GPU | 1,108 | 982 | 52.6 | 2.76 |
| Qwen3.5-0.8B Q4 MNN CPU | 568 | 337 | 80 | 1.42 |
| Qwen3.5-0.8B Q4 MNN GPU | 733 | 1,292 | 75.9 | 1.53 |
| Qwen3.5-0.8B Q4_0 llama.cpp CPU | 1,115 | 307 | 60.1 | 2.35 |
| Qwen3-0.6B Q8_0 llama.cpp CPU | 1,291 | 315 | 67.8 | 2.2 |
| Qwen3-0.6B Q8 MNN CPU | 1,029 | 424 | 66.4 | 2.03 |
| Qwen3-0.6B Q8 MNN GPU | 1,002 | 1,178 | 25.6 | 3.28 |
| Qwen3-0.6B Q4 MNN CPU | 589 | 398 | 79 | 1.48 |
| Qwen3-0.6B Q4_0 llama.cpp CPU | 833 | 309 | 72 | 1.87 |
| Qwen3-0.6B Q4 MNN GPU | 707 | 1,252 | 32 | 2.31 |
| SmolLM2-360M F16 MNN CPU | 1,035 | 326 | 58.4 | 2.29 |
| SmolLM2-360M F16 llama.cpp CPU | 779 | 95.5 | 50.3 | 3.38 |
| SmolLM2-360M Q8 MNN CPU | 509 | 524 | 99.6 | 1.19 |
| SmolLM2-360M Q8_0 llama.cpp CPU | 824 | 472 | 98.4 | 1.31 |
| SmolLM2-360M Q8_0 llama.cpp GPU | 1,326 | 679 | 79.6 | 1.96 |
| SmolLM2-360M Q8 MNN GPU | 624 | 1,562 | 37 | 2.31 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 509 | 456 | 125 | 0.984 |
| SmolLM2-360M Q4 MNN CPU | 340 | 488 | 115 | 0.913 |
| SmolLM2-360M Q4_0 llama.cpp GPU | 1,009 | 1,830 | 85.6 | 1.62 |
| SmolLM2-360M Q4 MNN GPU | 444 | 1,653 | 39.3 | 1.98 |
| Gemma3-270M F16 llama.cpp CPU | 602 | 282 | 81.8 | 1.86 |
| Gemma3-270M F16 MNN CPU | 1,528 | 861 | 67.9 | 1.58 |
| Gemma3-270M Q8_0 llama.cpp CPU | 634 | 1,105 | 169 | 0.79 |
| Gemma3-270M Q8 MNN CPU | 694 | 1,329 | 101 | 1.01 |
| Gemma3-270M Q4_0 llama.cpp CPU | 535 | 1,090 | 186 | 0.613 |
| Gemma3-270M Q4 MNN CPU | 285 | 1,278 | 116 | 0.733 |
| Gemma3-270M Q4 MNN GPU | 391 | 3,889 | 27.4 | 1.58 |
| SmolLM2-135M F16 MNN CPU | 352 | 845 | 127 | 0.684 |
| SmolLM2-135M F16 llama.cpp CPU | 309 | 260 | 119 | 1.24 |
| SmolLM2-135M F16 llama.cpp GPU | 1,265 | 2,430 | 97.5 | 1.14 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 326 | 1,045 | 226 | 0.499 |
| SmolLM2-135M Q8 MNN CPU | 238 | 1,087 | 185 | 0.623 |
| SmolLM2-135M Q8_0 llama.cpp GPU | 846 | 1,896 | 99.3 | 1.25 |
| SmolLM2-135M Q8 MNN GPU | 342 | 3,626 | 40 | 1.35 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 220 | 1,032 | 261 | 0.465 |
| SmolLM2-135M Q4 MNN CPU | 170 | 1,027 | 206 | 0.389 |
| SmolLM2-135M Q4_0 llama.cpp GPU | 791 | 3,634 | 93.2 | 1.16 |
| SmolLM2-135M Q4 MNN GPU | 274 | 3,666 | 42.2 | 1.27 |

</details>

<details><summary>Filtered out (50) and cannot run (11)</summary>

- **Peak memory over 1,536 MB (49):** Gemma3-270M Q4_0 llama.cpp GPU (1,538 MB), Gemma3-270M Q8_0 llama.cpp GPU (1,591 MB), Gemma3-270M F16 llama.cpp GPU (2,534 MB), SmolLM2-360M F16 llama.cpp GPU (2,225 MB), Qwen3-0.6B Q4_0 llama.cpp GPU (1,552 MB), Qwen3-0.6B Q8_0 llama.cpp GPU (2,017 MB), Qwen3-0.6B F16 llama.cpp CPU (1,626 MB), Qwen3-0.6B F16 MNN CPU (2,081 MB), Qwen3-0.6B F16 llama.cpp GPU (4,464 MB), Qwen3.5-0.8B Q4_0 llama.cpp GPU (1,883 MB), Qwen3.5-0.8B Q8_0 llama.cpp CPU (1,735 MB), Qwen3.5-0.8B Q8_0 llama.cpp GPU (2,273 MB), Qwen3.5-0.8B F16 llama.cpp CPU (1,641 MB), Qwen3.5-0.8B F16 MNN CPU (3,068 MB), Qwen3.5-0.8B F16 llama.cpp GPU (4,685 MB), Qwen3-1.7B Q4_0 llama.cpp CPU (2,140 MB), Qwen3-1.7B Q4_0 llama.cpp GPU (3,113 MB), Qwen3-1.7B Q8_0 llama.cpp CPU (3,520 MB), Qwen3-1.7B Q8 MNN CPU (2,716 MB), Qwen3-1.7B Q8_0 llama.cpp GPU (5,169 MB), Qwen3-1.7B Q8 MNN GPU (2,479 MB), Qwen3-1.7B F16 llama.cpp CPU (4,115 MB), Qwen3-1.7B F16 MNN CPU (5,220 MB), Qwen3-1.7B F16 llama.cpp GPU (11,362 MB), Qwen3.5-2B Q4_0 llama.cpp CPU (2,523 MB), Qwen3.5-2B Q4_0 llama.cpp GPU (2,980 MB), Qwen3.5-2B Q8_0 llama.cpp CPU (4,142 MB), Qwen3.5-2B Q8 MNN CPU (2,206 MB), Qwen3.5-2B Q8_0 llama.cpp GPU (4,157 MB), Qwen3.5-2B Q8 MNN GPU (2,810 MB), Qwen3.5-2B F16 llama.cpp CPU (3,907 MB), Qwen3.5-2B F16 MNN CPU (6,475 MB), Qwen3.5-2B F16 llama.cpp GPU (10,039 MB), Qwen3-4B Q4_0 llama.cpp CPU (4,561 MB), Qwen3-4B Q4 MNN CPU (2,772 MB), Qwen3-4B Q4_0 llama.cpp GPU (5,647 MB), Qwen3-4B Q4 MNN GPU (2,964 MB), Qwen3-4B Q8_0 llama.cpp CPU (8,715 MB), Qwen3-4B Q8_0 llama.cpp GPU (9,544 MB), Qwen3-4B Q8 MNN GPU (4,975 MB), Qwen3-4B F16 llama.cpp CPU (8,212 MB), Qwen3-4B F16 llama.cpp GPU (18,196 MB), Qwen3.5-4B Q4_0 llama.cpp CPU (5,263 MB), Qwen3.5-4B Q4 MNN CPU (2,609 MB), Qwen3.5-4B Q4_0 llama.cpp GPU (4,633 MB), Qwen3.5-4B Q4 MNN GPU (3,040 MB), Qwen3.5-4B Q8 MNN CPU (5,355 MB), Qwen3.5-4B Q8_0 llama.cpp GPU (6,406 MB), Qwen3.5-4B Q8 MNN GPU (5,586 MB)
- **Prefill under 70 tokens/s (12):** Qwen3-0.6B F16 llama.cpp CPU (67.2), Qwen3.5-0.8B F16 llama.cpp CPU (61), Qwen3-1.7B F16 llama.cpp CPU (15.9), Qwen3.5-2B F16 llama.cpp CPU (23.5), Qwen3-4B Q4_0 llama.cpp CPU (56.4), Qwen3-4B Q4 MNN CPU (41), Qwen3-4B Q8_0 llama.cpp CPU (58.8), Qwen3-4B Q8_0 llama.cpp GPU (63.7), Qwen3-4B F16 llama.cpp CPU (8.93), Qwen3.5-4B Q4_0 llama.cpp CPU (59.8), Qwen3.5-4B Q4 MNN CPU (62.5), Qwen3.5-4B Q8 MNN CPU (67.6)
- **Decode under 24 tokens/s (24):** Gemma3-270M Q8 MNN GPU (23.8), Qwen3-1.7B Q8 MNN GPU (22.8), Qwen3-1.7B F16 llama.cpp CPU (15.9), Qwen3-1.7B F16 MNN CPU (13.6), Qwen3-1.7B F16 llama.cpp GPU (17.1), Qwen3.5-2B F16 llama.cpp CPU (14.7), Qwen3.5-2B F16 MNN CPU (14.1), Qwen3.5-2B F16 llama.cpp GPU (16.4), Qwen3-4B Q4_0 llama.cpp CPU (16.3), Qwen3-4B Q4 MNN CPU (16.8), Qwen3-4B Q4_0 llama.cpp GPU (16.7), Qwen3-4B Q4 MNN GPU (19.7), Qwen3-4B Q8_0 llama.cpp CPU (13.8), Qwen3-4B Q8_0 llama.cpp GPU (12.7), Qwen3-4B Q8 MNN GPU (12.6), Qwen3-4B F16 llama.cpp CPU (6.87), Qwen3-4B F16 llama.cpp GPU (7.42), Qwen3.5-4B Q4_0 llama.cpp CPU (15.9), Qwen3.5-4B Q4 MNN CPU (16.9), Qwen3.5-4B Q4_0 llama.cpp GPU (14.5), Qwen3.5-4B Q4 MNN GPU (21.7), Qwen3.5-4B Q8 MNN CPU (14.2), Qwen3.5-4B Q8_0 llama.cpp GPU (12.6), Qwen3.5-4B Q8 MNN GPU (13.4)
- **Cannot run on this phone (11):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-2B F16 MNN GPU (crash/error (exit 139)), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM)

</details>

### M06

**Medium · Galaxy S23 · calendar_json · Planner app** (dedicated app): a planning assistant app that turns typed requests into events. 40 prefilled + 85 answer tokens per request (370-token prefix cached); first token ≤ 1 s, answer done ≤ 5 s; 10 requests ≤ 1% of a charge a day.

Limits: peak memory ≤ 2,800 MB · prefill ≥ 40 tokens/s · decode ≥ 22 tokens/s · energy ≤ 54 J per request.

**Pick: Qwen3.5-2B Q4, MNN, CPU** (1,236 MB, 134 / 34.1 tokens/s, 27 J). Kept 35 of 104 configurations (34%); 47 filtered out; 22 cannot run on this phone. The Factory's most accurate calendar_json student (0.8112 argument match, Qwen3.5-0.8B Q4_K_M) fits under these limits.

![M06](figures/scenarios/M06.png)

<details><summary>Kept pool (35), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-2B Q4 MNN CPU **(pick)** | 1,236 | 134 | 34.1 | 27 |
| Qwen3.5-2B Q4 MNN GPU | 1,458 | 252 | 28 | 19.9 |
| Qwen3-1.7B Q4 MNN CPU | 1,290 | 138 | 31.3 | 26.9 |
| Qwen3-1.7B Q4_0 llama.cpp CPU | 2,140 | 119 | 24.4 | 29.8 |
| Qwen3.5-0.8B Q8 MNN CPU | 1,345 | 274 | 47 | 17.6 |
| Qwen3.5-0.8B Q8_0 llama.cpp CPU | 1,734 | 260 | 41.2 | 20 |
| Qwen3.5-0.8B Q8 MNN GPU | 1,083 | 379 | 35.1 | 15.8 |
| Qwen3.5-0.8B Q4 MNN CPU | 691 | 273 | 73.6 | 11.4 |
| Qwen3.5-0.8B Q4 MNN GPU | 712 | 454 | 46.1 | 9.58 |
| Qwen3-0.6B F16 MNN CPU | 1,721 | 240 | 26.5 | 29.5 |
| Qwen3-0.6B Q8 MNN CPU | 856 | 368 | 49.8 | 16.1 |
| Qwen3-0.6B Q8_0 llama.cpp CPU | 1,390 | 216 | 47.1 | 17.2 |
| Qwen3-0.6B Q4 MNN CPU | 548 | 371 | 72.7 | 11.4 |
| Qwen3-0.6B Q4_0 llama.cpp CPU | 832 | 232 | 49.8 | 15 |
| SmolLM2-360M F16 MNN CPU | 826 | 405 | 40.8 | 18 |
| SmolLM2-360M F16 llama.cpp CPU | 779 | 42.1 | 25.9 | 29.5 |
| SmolLM2-360M Q8 MNN CPU | 499 | 553 | 79.9 | 10 |
| SmolLM2-360M Q8_0 llama.cpp CPU | 824 | 348 | 75.2 | 10.9 |
| SmolLM2-360M Q4 MNN CPU | 323 | 554 | 115 | 7.17 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 508 | 366 | 95.2 | 8.23 |
| SmolLM2-360M Q4_0 llama.cpp GPU | 961 | 219 | 49.5 | 9.96 |
| Gemma3-270M F16 MNN CPU | 1,487 | 1,082 | 56.2 | 13.4 |
| Gemma3-270M F16 llama.cpp CPU | 601 | 127 | 38.4 | 18.4 |
| Gemma3-270M Q8_0 llama.cpp CPU | 634 | 790 | 118 | 7.23 |
| Gemma3-270M Q8 MNN CPU | 567 | 1,465 | 82.2 | 9.34 |
| Gemma3-270M Q4_0 llama.cpp CPU | 534 | 799 | 133 | 6.28 |
| Gemma3-270M Q4 MNN CPU | 273 | 1,511 | 108 | 7.08 |
| Gemma3-270M Q4_0 llama.cpp GPU | 1,498 | 361 | 33.3 | 8.31 |
| SmolLM2-135M F16 MNN CPU | 340 | 976 | 112 | 6.74 |
| SmolLM2-135M F16 llama.cpp CPU | 309 | 120 | 68.5 | 11.6 |
| SmolLM2-135M Q8 MNN CPU | 230 | 1,509 | 175 | 4.55 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 326 | 786 | 169 | 4.76 |
| SmolLM2-135M Q4 MNN CPU | 162 | 1,518 | 224 | 3.58 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 220 | 793 | 204 | 3.92 |
| SmolLM2-135M Q4_0 llama.cpp GPU | 747 | 410 | 39.6 | 6.4 |

</details>

<details><summary>Filtered out (47) and cannot run (22)</summary>

- **Peak memory over 2,800 MB (18):** Qwen3-0.6B F16 llama.cpp GPU (3,602 MB), Qwen3.5-0.8B F16 MNN CPU (3,135 MB), Qwen3.5-0.8B F16 llama.cpp GPU (5,376 MB), Qwen3-1.7B Q4_0 llama.cpp GPU (3,069 MB), Qwen3-1.7B Q8_0 llama.cpp CPU (3,787 MB), Qwen3-1.7B Q8_0 llama.cpp GPU (4,429 MB), Qwen3-1.7B F16 llama.cpp CPU (4,196 MB), Qwen3-1.7B F16 llama.cpp GPU (7,795 MB), Qwen3.5-2B Q8_0 llama.cpp CPU (4,141 MB), Qwen3.5-2B Q8_0 llama.cpp GPU (3,650 MB), Qwen3.5-2B Q8 MNN GPU (3,315 MB), Qwen3.5-2B F16 llama.cpp CPU (3,907 MB), Qwen3-4B Q4_0 llama.cpp CPU (4,513 MB), Qwen3-4B Q4_0 llama.cpp GPU (5,400 MB), Qwen3-4B Q4 MNN GPU (2,966 MB), Qwen3.5-4B Q4_0 llama.cpp CPU (4,893 MB), Qwen3.5-4B Q4_0 llama.cpp GPU (3,775 MB), Qwen3.5-4B Q4 MNN GPU (3,033 MB)
- **Prefill under 40 tokens/s (14):** SmolLM2-135M Q8_0 llama.cpp GPU (25.8), SmolLM2-135M F16 llama.cpp GPU (23.3), Gemma3-270M Q8_0 llama.cpp GPU (26.8), Gemma3-270M F16 llama.cpp GPU (24.4), SmolLM2-360M Q8_0 llama.cpp GPU (8.9), SmolLM2-360M F16 llama.cpp GPU (7.69), Qwen3-0.6B Q8_0 llama.cpp GPU (6.29), Qwen3-0.6B F16 llama.cpp CPU (29.6), Qwen3-0.6B F16 llama.cpp GPU (5.35), Qwen3.5-0.8B F16 llama.cpp CPU (26.4), Qwen3-1.7B Q8_0 llama.cpp GPU (2.05), Qwen3-1.7B F16 llama.cpp CPU (9.25), Qwen3-1.7B F16 llama.cpp GPU (1.69), Qwen3.5-2B F16 llama.cpp CPU (9.4)
- **Decode under 22 tokens/s (38):** SmolLM2-135M Q4 MNN GPU (9.13), SmolLM2-135M Q8 MNN GPU (9.09), Gemma3-270M Q4 MNN GPU (8.98), Gemma3-270M Q8 MNN GPU (8.89), SmolLM2-360M Q4 MNN GPU (9.09), SmolLM2-360M Q8 MNN GPU (8.56), Qwen3-0.6B Q4_0 llama.cpp GPU (14.9), Qwen3-0.6B Q4 MNN GPU (9.74), Qwen3-0.6B Q8 MNN GPU (8.45), Qwen3-0.6B F16 llama.cpp CPU (16.4), Qwen3.5-0.8B Q4_0 llama.cpp GPU (13.4), Qwen3.5-0.8B Q8_0 llama.cpp GPU (15.2), Qwen3.5-0.8B F16 llama.cpp CPU (13.7), Qwen3.5-0.8B F16 MNN CPU (20.9), Qwen3.5-0.8B F16 llama.cpp GPU (11.2), Qwen3-1.7B Q4_0 llama.cpp GPU (12.2), Qwen3-1.7B Q4 MNN GPU (8.52), Qwen3-1.7B Q8_0 llama.cpp CPU (20.5), Qwen3-1.7B Q8 MNN CPU (20.4), Qwen3-1.7B Q8_0 llama.cpp GPU (16.3), Qwen3-1.7B Q8 MNN GPU (7.99), Qwen3-1.7B F16 llama.cpp CPU (5.73), Qwen3-1.7B F16 llama.cpp GPU (11.2), Qwen3.5-2B Q4_0 llama.cpp CPU (21.2), Qwen3.5-2B Q4_0 llama.cpp GPU (11.3), Qwen3.5-2B Q8_0 llama.cpp CPU (19.4), Qwen3.5-2B Q8 MNN CPU (20.9), Qwen3.5-2B Q8_0 llama.cpp GPU (11.3), Qwen3.5-2B Q8 MNN GPU (19), Qwen3.5-2B F16 llama.cpp CPU (5.25), Qwen3-4B Q4_0 llama.cpp CPU (10.8), Qwen3-4B Q4 MNN CPU (14.1), Qwen3-4B Q4_0 llama.cpp GPU (8.69), Qwen3-4B Q4 MNN GPU (6.71), Qwen3.5-4B Q4_0 llama.cpp CPU (10), Qwen3.5-4B Q4 MNN CPU (14.6), Qwen3.5-4B Q4_0 llama.cpp GPU (6.45), Qwen3.5-4B Q4 MNN GPU (15.3)
- **Energy over 54 J per request (10):** Qwen3-1.7B Q8_0 llama.cpp GPU (89.9 J), Qwen3-1.7B F16 llama.cpp CPU (114 J), Qwen3-1.7B F16 llama.cpp GPU (138 J), Qwen3.5-2B F16 llama.cpp CPU (119 J), Qwen3-4B Q4_0 llama.cpp CPU (62.8 J), Qwen3-4B Q4 MNN CPU (55.6 J), Qwen3-4B Q4_0 llama.cpp GPU (59.8 J), Qwen3-4B Q4 MNN GPU (55.6 J), Qwen3.5-4B Q4_0 llama.cpp CPU (69.4 J), Qwen3.5-4B Q4_0 llama.cpp GPU (66.4 J)
- **No energy reading (1):** Qwen3.5-0.8B Q4_0 llama.cpp CPU
- **Cannot run on this phone (22):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN CPU (does not fit in RAM), Qwen3-1.7B F16 MNN GPU (does not fit in RAM), Qwen3.5-2B F16 MNN CPU (does not fit in RAM), Qwen3.5-2B F16 llama.cpp GPU (crash/error (exit 1)), Qwen3.5-2B F16 MNN GPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp GPU (does not fit in RAM), Qwen3-4B Q8 MNN GPU (does not fit in RAM), Qwen3-4B F16 llama.cpp CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 llama.cpp GPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3.5-4B Q8 MNN CPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp GPU (does not fit in RAM), Qwen3.5-4B Q8 MNN GPU (does not fit in RAM)

</details>

### M07

**Medium · OnePlus 8 Pro · ner_bc5cdr · Paper-alert abstract index** (overnight job): index the abstracts of the day's saved and alerted papers for search, sentence by sentence. 32 prefilled + 45 answer tokens per request (40-token prefix cached); first token ≤ 10.8 s, answer done ≤ 21.6 s; 1,000 requests ≤ 25% of a charge a night.

Limits: peak memory ≤ 5,800 MB · prefill ≥ 2.96 tokens/s · decode ≥ 5 tokens/s · energy ≤ 15.7 J per request.

**Pick: Qwen3.5-2B Q4, MNN, GPU** (1,259 MB, 102 / 14.2 tokens/s, 12.9 J). Kept 42 of 104 configurations (40%); 37 filtered out; 25 cannot run on this phone. The Factory's most accurate ner_bc5cdr student (0.8301 span F1, Qwen3.5-0.8B Q4_K_M) fits under these limits.

<span style="color:red">**Run end to end (2026-11-04).** The factory searched this requirement's filtered pool (`config/filtered_pools/oneplus8pro_m07.json`, 14 of 27 variants) in run `slm-ner-bc5cdr-m07-op8pro-l40s-42809109`: Qwen3.5-0.8B Q4, built and scored as an MNN model, 0.8111 span F1 (goal 0.80, raise declined), 8.2 h, $3.05. On this phone that is the Qwen3.5-0.8B Q4 MNN CPU row below: 550 MB, 167 / 45.9 tokens/s, 7.04 J, all limits met. Paper §6, "End to end, with the phone in the loop".</span>

![M07](figures/scenarios/M07.png)

<details><summary>Kept pool (42), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-2B Q4 MNN GPU **(pick)** | 1,259 | 102 | 14.2 | 12.9 |
| Qwen3.5-0.8B Q8 MNN CPU | 926 | 182 | 26 | 11.5 |
| Qwen3.5-0.8B Q8_0 llama.cpp CPU | 1,735 | 204 | 23.1 | 14.2 |
| Qwen3.5-0.8B Q8 MNN GPU | 959 | 182 | 17.9 | 9.38 |
| Qwen3.5-0.8B Q4 MNN CPU | 550 | 167 | 45.9 | 7.04 |
| Qwen3.5-0.8B Q4_0 llama.cpp CPU | 1,114 | 207 | 34.8 | 10.2 |
| Qwen3.5-0.8B Q4 MNN GPU | 583 | 207 | 24.1 | 5.66 |
| Qwen3-0.6B Q8_0 llama.cpp CPU | 1,440 | 259 | 30.3 | 10.3 |
| Qwen3-0.6B Q8 MNN CPU | 962 | 239 | 27.8 | 11.2 |
| Qwen3-0.6B Q8 MNN GPU | 844 | 213 | 8.89 | 10.5 |
| Qwen3-0.6B Q4_0 llama.cpp CPU | 833 | 261 | 48.2 | 7.75 |
| Qwen3-0.6B Q4 MNN CPU | 537 | 227 | 42.8 | 7.22 |
| Qwen3-0.6B Q4 MNN GPU | 546 | 214 | 9.15 | 7.71 |
| SmolLM2-360M F16 llama.cpp CPU | 779 | 161 | 30.3 | 11.8 |
| SmolLM2-360M F16 MNN CPU | 803 | 280 | 25.9 | 11.5 |
| SmolLM2-360M Q8_0 llama.cpp CPU | 825 | 377 | 51.2 | 6.52 |
| SmolLM2-360M Q8 MNN CPU | 492 | 342 | 44.6 | 6.94 |
| SmolLM2-360M Q8 MNN GPU | 514 | 298 | 9.25 | 7.67 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 509 | 379 | 71.7 | 4.74 |
| SmolLM2-360M Q4 MNN CPU | 312 | 326 | 67.6 | 4.7 |
| SmolLM2-360M Q4 MNN GPU | 333 | 299 | 9.3 | 6.29 |
| SmolLM2-360M Q4_0 llama.cpp GPU | 901 | 58 | 9.02 | 8.43 |
| Gemma3-270M F16 llama.cpp CPU | 602 | 484 | 42.8 | 7.88 |
| Gemma3-270M F16 MNN CPU | 1,435 | 755 | 31.1 | 9.17 |
| Gemma3-270M Q8_0 llama.cpp CPU | 634 | 1,013 | 70.4 | 4.76 |
| Gemma3-270M Q8 MNN CPU | 395 | 926 | 46.2 | 6.03 |
| Gemma3-270M Q8 MNN GPU | 430 | 736 | 8.35 | 6.36 |
| Gemma3-270M Q8_0 llama.cpp GPU | 1,478 | 11 | 6.11 | 15 |
| Gemma3-270M Q4_0 llama.cpp CPU | 534 | 1,015 | 84.3 | 3.84 |
| Gemma3-270M Q4 MNN CPU | 261 | 898 | 65.3 | 4.29 |
| Gemma3-270M Q4 MNN GPU | 295 | 746 | 8.27 | 5.54 |
| Gemma3-270M Q4_0 llama.cpp GPU | 1,429 | 77.8 | 7.09 | 8.94 |
| SmolLM2-135M F16 llama.cpp CPU | 310 | 448 | 75.5 | 4.81 |
| SmolLM2-135M F16 MNN CPU | 458 | 722 | 66 | 4.71 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 326 | 917 | 116 | 2.91 |
| SmolLM2-135M Q8 MNN CPU | 217 | 867 | 95 | 3.02 |
| SmolLM2-135M Q8 MNN GPU | 253 | 743 | 9.84 | 4.61 |
| SmolLM2-135M Q8_0 llama.cpp GPU | 734 | 11.4 | 9.26 | 11.7 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 220 | 919 | 150 | 2.18 |
| SmolLM2-135M Q4 MNN CPU | 152 | 836 | 138 | 2.09 |
| SmolLM2-135M Q4_0 llama.cpp GPU | 681 | 105 | 13.3 | 5.76 |
| SmolLM2-135M Q4 MNN GPU | 186 | 743 | 9.88 | 4.24 |

</details>

<details><summary>Filtered out (37) and cannot run (25)</summary>

- **Peak memory over 5,800 MB (1):** Qwen3.5-4B Q8 MNN GPU (5,968 MB)
- **Prefill under 2.96 tokens/s (5):** SmolLM2-360M F16 llama.cpp GPU (2.01), Qwen3-0.6B Q8_0 llama.cpp GPU (2.82), Qwen3-0.6B F16 llama.cpp GPU (1.43), Qwen3-1.7B Q8_0 llama.cpp GPU (0.88), Qwen3-1.7B F16 llama.cpp GPU (0.46)
- **Decode under 5 tokens/s (10):** Qwen3-0.6B Q4_0 llama.cpp GPU (3.49), Qwen3-0.6B Q8_0 llama.cpp GPU (4.35), Qwen3-0.6B F16 llama.cpp GPU (4.5), Qwen3-1.7B Q4_0 llama.cpp GPU (2.58), Qwen3-1.7B Q8_0 llama.cpp GPU (3.24), Qwen3-1.7B F16 llama.cpp GPU (3.09), Qwen3-4B Q4_0 llama.cpp GPU (1.66), Qwen3-4B Q8 MNN CPU (4.85), Qwen3-4B Q8 MNN GPU (0.71), Qwen3.5-4B Q8 MNN GPU (3.96)
- **Energy over 15.7 J per request (32):** SmolLM2-135M F16 llama.cpp GPU (18 J), Gemma3-270M F16 llama.cpp GPU (21.4 J), SmolLM2-360M Q8_0 llama.cpp GPU (26.4 J), Qwen3-0.6B Q4_0 llama.cpp GPU (17.5 J), Qwen3-0.6B F16 llama.cpp CPU (19.5 J), Qwen3-0.6B F16 MNN CPU (18.3 J), Qwen3.5-0.8B F16 llama.cpp CPU (24.6 J), Qwen3.5-0.8B F16 MNN CPU (21.2 J), Qwen3-1.7B Q4_0 llama.cpp CPU (17.8 J), Qwen3-1.7B Q4 MNN CPU (18.1 J), Qwen3-1.7B Q4_0 llama.cpp GPU (28.3 J), Qwen3-1.7B Q4 MNN GPU (15.8 J), Qwen3-1.7B Q8_0 llama.cpp CPU (27.7 J), Qwen3-1.7B Q8 MNN CPU (28.8 J), Qwen3-1.7B Q8 MNN GPU (23.8 J), Qwen3-1.7B F16 llama.cpp CPU (51.8 J), Qwen3.5-2B Q4_0 llama.cpp CPU (20.2 J), Qwen3.5-2B Q4 MNN CPU (16.6 J), Qwen3.5-2B Q8_0 llama.cpp CPU (30.8 J), Qwen3.5-2B Q8 MNN CPU (27.6 J), Qwen3.5-2B Q8 MNN GPU (21.8 J), Qwen3.5-2B F16 llama.cpp CPU (56.8 J), Qwen3-4B Q4_0 llama.cpp CPU (38.5 J), Qwen3-4B Q4 MNN CPU (41.2 J), Qwen3-4B Q4_0 llama.cpp GPU (59.3 J), Qwen3-4B Q4 MNN GPU (34.3 J), Qwen3-4B Q8 MNN CPU (66.7 J), Qwen3-4B Q8 MNN GPU (98.9 J), Qwen3.5-4B Q4_0 llama.cpp CPU (42.9 J), Qwen3.5-4B Q4 MNN CPU (37.1 J), Qwen3.5-4B Q4 MNN GPU (30.3 J), Qwen3.5-4B Q8 MNN GPU (50.9 J)
- **No energy reading (5):** SmolLM2-360M F16 llama.cpp GPU, Qwen3-0.6B Q8_0 llama.cpp GPU, Qwen3-0.6B F16 llama.cpp GPU, Qwen3-1.7B Q8_0 llama.cpp GPU, Qwen3-1.7B F16 llama.cpp GPU
- **Cannot run on this phone (25):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B Q4_0 llama.cpp GPU (not run), Qwen3.5-0.8B Q8_0 llama.cpp GPU (not run), Qwen3.5-0.8B F16 llama.cpp GPU (not run), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN CPU (does not fit in RAM), Qwen3-1.7B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-2B Q4_0 llama.cpp GPU (not run), Qwen3.5-2B Q8_0 llama.cpp GPU (not run), Qwen3.5-2B F16 MNN CPU (does not fit in RAM), Qwen3.5-2B F16 llama.cpp GPU (not run), Qwen3.5-2B F16 MNN GPU (crash/error (exit 139)), Qwen3-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp GPU (crash/error (exit 1)), Qwen3-4B F16 llama.cpp CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 llama.cpp GPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (does not fit in RAM), Qwen3.5-4B Q4_0 llama.cpp GPU (not run), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3.5-4B Q8 MNN CPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp GPU (not run)

</details>

### M08

**Medium · Redmi 9A · dialogsum · Overnight call summaries** (overnight job): the built-in dialer summarizes the day's recorded calls overnight. 175 prefilled + 40 answer tokens per request (30-token prefix cached); first token ≤ 30 s, answer done ≤ 60 s; 10 requests ≤ 25% of a charge a night.

Limits: peak memory ≤ 1,900 MB · prefill ≥ 5.83 tokens/s · decode ≥ 2 tokens/s · energy ≤ 1,737 J per request.

**Pick: Qwen3.5-0.8B Q8, MNN, CPU** (1,241 MB, 7.75 / 4.65 tokens/s, 37.4 J). Kept 17 of 52 configurations (33%); 17 filtered out; 18 cannot run on this phone. The Factory's most accurate dialogsum student (0.4817 ROUGE-L, Qwen3-4B-Instruct-2507 Q8_0) **does not fit** under these limits.

![M08](figures/scenarios/M08.png)

<details><summary>Kept pool (17), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-0.8B Q8 MNN CPU **(pick)** | 1,241 | 7.75 | 4.65 | 37.4 |
| Qwen3.5-0.8B Q4 MNN CPU | 715 | 9.1 | 5.82 | 30.5 |
| Qwen3-0.6B Q8 MNN CPU | 1,023 | 9.59 | 5.35 | 26.9 |
| Qwen3-0.6B Q4 MNN CPU | 673 | 11.4 | 5.83 | 22 |
| SmolLM2-360M F16 MNN CPU | 1,614 | 15.9 | 4.1 | 25.8 |
| SmolLM2-360M Q8 MNN CPU | 509 | 12.7 | 7.55 | 19.2 |
| SmolLM2-360M Q4 MNN CPU | 355 | 14.8 | 8.58 | 15.7 |
| Gemma3-270M F16 MNN CPU | 1,681 | 44.9 | 4.2 | 16.3 |
| Gemma3-270M Q8 MNN CPU | 745 | 35.2 | 6.71 | 11.2 |
| Gemma3-270M Q8_0 llama.cpp CPU | 338 | 11.3 | 4.56 | 23.1 |
| Gemma3-270M Q4 MNN CPU | 326 | 39.9 | 7.72 | 10.1 |
| Gemma3-270M Q4_0 llama.cpp CPU | 288 | 11.7 | 4.65 | 22 |
| SmolLM2-135M F16 MNN CPU | 637 | 43 | 8.17 | 9.95 |
| SmolLM2-135M Q8 MNN CPU | 225 | 32.5 | 13.2 | 8.21 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 177 | 11.2 | 5.6 | 20.2 |
| SmolLM2-135M Q4 MNN CPU | 158 | 36.5 | 16.3 | 6.76 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 124 | 11.6 | 5.76 | 18.6 |

</details>

<details><summary>Filtered out (17) and cannot run (18)</summary>

- **Peak memory over 1,900 MB (2):** Qwen3-1.7B Q8 MNN CPU (2,357 MB), Qwen3.5-2B Q8_0 llama.cpp CPU (2,116 MB)
- **Prefill under 5.83 tokens/s (17):** SmolLM2-135M F16 llama.cpp CPU (1.54), Gemma3-270M F16 llama.cpp CPU (1.64), SmolLM2-360M Q4_0 llama.cpp CPU (5.39), SmolLM2-360M Q8_0 llama.cpp CPU (5.14), SmolLM2-360M F16 llama.cpp CPU (0.54), Qwen3-0.6B Q4_0 llama.cpp CPU (3.31), Qwen3-0.6B Q8_0 llama.cpp CPU (3.18), Qwen3-0.6B F16 llama.cpp CPU (0.38), Qwen3.5-0.8B Q4_0 llama.cpp CPU (4.59), Qwen3.5-0.8B Q8_0 llama.cpp CPU (4.31), Qwen3.5-0.8B F16 llama.cpp CPU (0.33), Qwen3-1.7B Q4_0 llama.cpp CPU (1.78), Qwen3-1.7B Q4 MNN CPU (4.75), Qwen3-1.7B Q8 MNN CPU (3.76), Qwen3.5-2B Q4_0 llama.cpp CPU (2.2), Qwen3.5-2B Q4 MNN CPU (4.58), Qwen3.5-2B Q8_0 llama.cpp CPU (2.03)
- **Decode under 2 tokens/s (10):** SmolLM2-135M F16 llama.cpp CPU (1.09), Gemma3-270M F16 llama.cpp CPU (0.59), SmolLM2-360M F16 llama.cpp CPU (0.43), Qwen3-0.6B Q4_0 llama.cpp CPU (1.68), Qwen3-0.6B Q8_0 llama.cpp CPU (1.67), Qwen3-0.6B F16 llama.cpp CPU (0.26), Qwen3.5-0.8B F16 llama.cpp CPU (0.21), Qwen3-1.7B Q4_0 llama.cpp CPU (1.07), Qwen3.5-2B Q4_0 llama.cpp CPU (1.24), Qwen3.5-2B Q8_0 llama.cpp CPU (1.2)
- **Cannot run on this phone (18):** Qwen3-0.6B F16 MNN CPU (does not fit in RAM), Qwen3.5-0.8B F16 MNN CPU (does not fit in RAM), Qwen3-1.7B Q8_0 llama.cpp CPU (crash/error (exit 1)), Qwen3-1.7B F16 llama.cpp CPU (does not fit in RAM), Qwen3-1.7B F16 MNN CPU (does not fit in RAM), Qwen3.5-2B Q8 MNN CPU (does not fit in RAM), Qwen3.5-2B F16 llama.cpp CPU (does not fit in RAM), Qwen3.5-2B F16 MNN CPU (does not fit in RAM), Qwen3-4B Q4_0 llama.cpp CPU (does not fit in RAM), Qwen3-4B Q4 MNN CPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B F16 llama.cpp CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3.5-4B Q4_0 llama.cpp CPU (does not fit in RAM), Qwen3.5-4B Q4 MNN CPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3.5-4B Q8 MNN CPU (does not fit in RAM)

</details>

### M09

**Medium · OnePlus 15 · multiconer · Search query understanding** (feature inside an app): find the people, titles and products in a query typed into a search app. 22 prefilled + 35 answer tokens per request (153-token prefix cached); first token ≤ 0.5 s, answer done ≤ 3 s; 50 requests ≤ 0.5% of a charge a day.

Limits: peak memory ≤ 1,024 MB · prefill ≥ 44 tokens/s · decode ≥ 14 tokens/s · energy ≤ 10.1 J per request.

**Pick: Qwen3.5-0.8B Q8, MNN, CPU** (940 MB, 356 / 69.2 tokens/s, 1.93 J). Kept 32 of 104 configurations (31%); 61 filtered out; 11 cannot run on this phone. The Factory's most accurate multiconer student (0.6532 micro-F1, Qwen3-4B-Instruct-2507 Q8_0) **does not fit** under these limits.

![M09](figures/scenarios/M09.png)

<details><summary>Kept pool (32), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-0.8B Q8 MNN CPU **(pick)** | 940 | 356 | 69.2 | 1.93 |
| Qwen3.5-0.8B Q4 MNN CPU | 568 | 337 | 80 | 1.36 |
| Qwen3.5-0.8B Q4 MNN GPU | 733 | 1,292 | 75.9 | 1.49 |
| Qwen3-0.6B Q8 MNN GPU | 1,002 | 1,178 | 25.6 | 3.23 |
| Qwen3-0.6B Q4 MNN CPU | 589 | 398 | 79 | 1.41 |
| Qwen3-0.6B Q4_0 llama.cpp CPU | 833 | 309 | 72 | 1.79 |
| Qwen3-0.6B Q4 MNN GPU | 707 | 1,252 | 32 | 2.27 |
| SmolLM2-360M F16 llama.cpp CPU | 779 | 95.5 | 50.3 | 3.05 |
| SmolLM2-360M Q8 MNN CPU | 509 | 524 | 99.6 | 1.14 |
| SmolLM2-360M Q8_0 llama.cpp CPU | 824 | 472 | 98.4 | 1.26 |
| SmolLM2-360M Q8 MNN GPU | 624 | 1,562 | 37 | 2.28 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 509 | 456 | 125 | 0.933 |
| SmolLM2-360M Q4 MNN CPU | 340 | 488 | 115 | 0.869 |
| SmolLM2-360M Q4_0 llama.cpp GPU | 1,009 | 1,830 | 85.6 | 1.58 |
| SmolLM2-360M Q4 MNN GPU | 444 | 1,653 | 39.3 | 1.94 |
| Gemma3-270M F16 llama.cpp CPU | 602 | 282 | 81.8 | 1.75 |
| Gemma3-270M Q8_0 llama.cpp CPU | 634 | 1,105 | 169 | 0.765 |
| Gemma3-270M Q8 MNN CPU | 694 | 1,329 | 101 | 0.986 |
| Gemma3-270M Q8 MNN GPU | 524 | 3,614 | 23.8 | 1.82 |
| Gemma3-270M Q4_0 llama.cpp CPU | 535 | 1,090 | 186 | 0.59 |
| Gemma3-270M Q4 MNN CPU | 285 | 1,278 | 116 | 0.715 |
| Gemma3-270M Q4 MNN GPU | 391 | 3,889 | 27.4 | 1.57 |
| SmolLM2-135M F16 MNN CPU | 352 | 845 | 127 | 0.658 |
| SmolLM2-135M F16 llama.cpp CPU | 309 | 260 | 119 | 1.13 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 326 | 1,045 | 226 | 0.482 |
| SmolLM2-135M Q8 MNN CPU | 238 | 1,087 | 185 | 0.603 |
| SmolLM2-135M Q8_0 llama.cpp GPU | 846 | 1,896 | 99.3 | 1.23 |
| SmolLM2-135M Q8 MNN GPU | 342 | 3,626 | 40 | 1.33 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 220 | 1,032 | 261 | 0.448 |
| SmolLM2-135M Q4 MNN CPU | 170 | 1,027 | 206 | 0.373 |
| SmolLM2-135M Q4_0 llama.cpp GPU | 791 | 3,634 | 93.2 | 1.14 |
| SmolLM2-135M Q4 MNN GPU | 274 | 3,666 | 42.2 | 1.26 |

</details>

<details><summary>Filtered out (61) and cannot run (11)</summary>

- **Peak memory over 1,024 MB (61):** SmolLM2-135M F16 llama.cpp GPU (1,265 MB), Gemma3-270M Q4_0 llama.cpp GPU (1,538 MB), Gemma3-270M Q8_0 llama.cpp GPU (1,591 MB), Gemma3-270M F16 MNN CPU (1,528 MB), Gemma3-270M F16 llama.cpp GPU (2,534 MB), SmolLM2-360M Q8_0 llama.cpp GPU (1,326 MB), SmolLM2-360M F16 MNN CPU (1,035 MB), SmolLM2-360M F16 llama.cpp GPU (2,225 MB), Qwen3-0.6B Q4_0 llama.cpp GPU (1,552 MB), Qwen3-0.6B Q8_0 llama.cpp CPU (1,291 MB), Qwen3-0.6B Q8 MNN CPU (1,029 MB), Qwen3-0.6B Q8_0 llama.cpp GPU (2,017 MB), Qwen3-0.6B F16 llama.cpp CPU (1,626 MB), Qwen3-0.6B F16 MNN CPU (2,081 MB), Qwen3-0.6B F16 llama.cpp GPU (4,464 MB), Qwen3.5-0.8B Q4_0 llama.cpp CPU (1,115 MB), Qwen3.5-0.8B Q4_0 llama.cpp GPU (1,883 MB), Qwen3.5-0.8B Q8_0 llama.cpp CPU (1,735 MB), Qwen3.5-0.8B Q8_0 llama.cpp GPU (2,273 MB), Qwen3.5-0.8B Q8 MNN GPU (1,108 MB), Qwen3.5-0.8B F16 llama.cpp CPU (1,641 MB), Qwen3.5-0.8B F16 MNN CPU (3,068 MB), Qwen3.5-0.8B F16 llama.cpp GPU (4,685 MB), Qwen3-1.7B Q4_0 llama.cpp CPU (2,140 MB), Qwen3-1.7B Q4 MNN CPU (1,286 MB), Qwen3-1.7B Q4_0 llama.cpp GPU (3,113 MB), Qwen3-1.7B Q4 MNN GPU (1,443 MB), Qwen3-1.7B Q8_0 llama.cpp CPU (3,520 MB), Qwen3-1.7B Q8 MNN CPU (2,716 MB), Qwen3-1.7B Q8_0 llama.cpp GPU (5,169 MB), Qwen3-1.7B Q8 MNN GPU (2,479 MB), Qwen3-1.7B F16 llama.cpp CPU (4,115 MB), Qwen3-1.7B F16 MNN CPU (5,220 MB), Qwen3-1.7B F16 llama.cpp GPU (11,362 MB), Qwen3.5-2B Q4_0 llama.cpp CPU (2,523 MB), Qwen3.5-2B Q4 MNN CPU (1,512 MB), Qwen3.5-2B Q4_0 llama.cpp GPU (2,980 MB), Qwen3.5-2B Q4 MNN GPU (1,470 MB), Qwen3.5-2B Q8_0 llama.cpp CPU (4,142 MB), Qwen3.5-2B Q8 MNN CPU (2,206 MB), Qwen3.5-2B Q8_0 llama.cpp GPU (4,157 MB), Qwen3.5-2B Q8 MNN GPU (2,810 MB), Qwen3.5-2B F16 llama.cpp CPU (3,907 MB), Qwen3.5-2B F16 MNN CPU (6,475 MB), Qwen3.5-2B F16 llama.cpp GPU (10,039 MB), Qwen3-4B Q4_0 llama.cpp CPU (4,561 MB), Qwen3-4B Q4 MNN CPU (2,772 MB), Qwen3-4B Q4_0 llama.cpp GPU (5,647 MB), Qwen3-4B Q4 MNN GPU (2,964 MB), Qwen3-4B Q8_0 llama.cpp CPU (8,715 MB), Qwen3-4B Q8_0 llama.cpp GPU (9,544 MB), Qwen3-4B Q8 MNN GPU (4,975 MB), Qwen3-4B F16 llama.cpp CPU (8,212 MB), Qwen3-4B F16 llama.cpp GPU (18,196 MB), Qwen3.5-4B Q4_0 llama.cpp CPU (5,263 MB), Qwen3.5-4B Q4 MNN CPU (2,609 MB), Qwen3.5-4B Q4_0 llama.cpp GPU (4,633 MB), Qwen3.5-4B Q4 MNN GPU (3,040 MB), Qwen3.5-4B Q8 MNN CPU (5,355 MB), Qwen3.5-4B Q8_0 llama.cpp GPU (6,406 MB), Qwen3.5-4B Q8 MNN GPU (5,586 MB)
- **Prefill under 44 tokens/s (4):** Qwen3-1.7B F16 llama.cpp CPU (15.9), Qwen3.5-2B F16 llama.cpp CPU (23.5), Qwen3-4B Q4 MNN CPU (41), Qwen3-4B F16 llama.cpp CPU (8.93)
- **Decode under 14 tokens/s (8):** Qwen3-1.7B F16 MNN CPU (13.6), Qwen3-4B Q8_0 llama.cpp CPU (13.8), Qwen3-4B Q8_0 llama.cpp GPU (12.7), Qwen3-4B Q8 MNN GPU (12.6), Qwen3-4B F16 llama.cpp CPU (6.87), Qwen3-4B F16 llama.cpp GPU (7.42), Qwen3.5-4B Q8_0 llama.cpp GPU (12.6), Qwen3.5-4B Q8 MNN GPU (13.4)
- **Energy over 10.1 J per request (18):** Qwen3-1.7B F16 llama.cpp CPU (14.5 J), Qwen3-1.7B F16 llama.cpp GPU (10.3 J), Qwen3.5-2B F16 llama.cpp CPU (14.7 J), Qwen3.5-2B F16 MNN CPU (10.3 J), Qwen3.5-2B F16 llama.cpp GPU (10.8 J), Qwen3-4B Q4_0 llama.cpp CPU (10.4 J), Qwen3-4B Q4_0 llama.cpp GPU (11.2 J), Qwen3-4B Q4 MNN GPU (10.5 J), Qwen3-4B Q8_0 llama.cpp CPU (12.7 J), Qwen3-4B Q8_0 llama.cpp GPU (16 J), Qwen3-4B Q8 MNN GPU (16.5 J), Qwen3-4B F16 llama.cpp CPU (34.3 J), Qwen3-4B F16 llama.cpp GPU (24.2 J), Qwen3.5-4B Q4_0 llama.cpp CPU (11.2 J), Qwen3.5-4B Q4_0 llama.cpp GPU (10.4 J), Qwen3.5-4B Q8 MNN CPU (13 J), Qwen3.5-4B Q8_0 llama.cpp GPU (14.8 J), Qwen3.5-4B Q8 MNN GPU (15.3 J)
- **Cannot run on this phone (11):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-2B F16 MNN GPU (crash/error (exit 139)), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM)

</details>

### M10

**Medium · Galaxy S23 · topv2 · Reminders and weather app** (dedicated app): an assistant app for reminders and weather that parses requests on the device. 17 prefilled + 40 answer tokens per request (876-token prefix cached); first token ≤ 1 s, answer done ≤ 5 s; 20 requests ≤ 1% of a charge a day.

Limits: peak memory ≤ 2,800 MB · prefill ≥ 17 tokens/s · decode ≥ 10 tokens/s · energy ≤ 27 J per request.

**Pick: Qwen3.5-4B Q4, MNN, CPU** (2,622 MB, 49.9 / 14.6 tokens/s, 25.1 J). Kept 49 of 104 configurations (47%); 33 filtered out; 22 cannot run on this phone. The Factory's most accurate topv2 student (0.5990 exact match, Qwen3-4B-Instruct-2507 Q8_0) **does not fit** under these limits.

![M10](figures/scenarios/M10.png)

<details><summary>Kept pool (49), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-4B Q4 MNN CPU **(pick)** | 2,622 | 49.9 | 14.6 | 25.1 |
| Qwen3.5-2B Q8 MNN CPU | 2,690 | 128 | 20.9 | 17.5 |
| Qwen3.5-2B Q4 MNN CPU | 1,241 | 134 | 34.1 | 12.6 |
| Qwen3.5-2B Q4 MNN GPU | 1,463 | 252 | 28 | 9.32 |
| Qwen3.5-2B Q4_0 llama.cpp CPU | 2,527 | 132 | 21.2 | 15.6 |
| Qwen3.5-2B Q4_0 llama.cpp GPU | 2,252 | 109 | 11.3 | 14.6 |
| Qwen3-1.7B Q8 MNN CPU | 2,443 | 132 | 20.4 | 16.6 |
| Qwen3-1.7B Q4 MNN CPU | 1,336 | 138 | 31.3 | 12.6 |
| Qwen3-1.7B Q4_0 llama.cpp CPU | 2,186 | 119 | 24.4 | 13.9 |
| Qwen3.5-0.8B F16 llama.cpp CPU | 1,646 | 26.4 | 13.7 | 24.2 |
| Qwen3.5-0.8B Q8 MNN CPU | 1,350 | 274 | 47 | 8.25 |
| Qwen3.5-0.8B Q8_0 llama.cpp CPU | 1,739 | 260 | 41.2 | 9.38 |
| Qwen3.5-0.8B Q8 MNN GPU | 1,088 | 379 | 35.1 | 7.43 |
| Qwen3.5-0.8B Q8_0 llama.cpp GPU | 2,169 | 163 | 15.2 | 11.7 |
| Qwen3.5-0.8B Q4 MNN CPU | 696 | 273 | 73.6 | 5.31 |
| Qwen3.5-0.8B Q4 MNN GPU | 716 | 454 | 46.1 | 4.49 |
| Qwen3.5-0.8B Q4_0 llama.cpp GPU | 1,315 | 157 | 13.4 | 10.4 |
| Qwen3-0.6B F16 MNN CPU | 1,767 | 240 | 26.5 | 13.8 |
| Qwen3-0.6B F16 llama.cpp CPU | 1,672 | 29.6 | 16.4 | 20 |
| Qwen3-0.6B Q8 MNN CPU | 902 | 368 | 49.8 | 7.56 |
| Qwen3-0.6B Q8_0 llama.cpp CPU | 1,436 | 216 | 47.1 | 8.02 |
| Qwen3-0.6B Q4 MNN CPU | 594 | 371 | 72.7 | 5.33 |
| Qwen3-0.6B Q4_0 llama.cpp CPU | 878 | 232 | 49.8 | 7.01 |
| Qwen3-0.6B Q4_0 llama.cpp GPU | 1,552 | 133 | 14.9 | 7.98 |
| SmolLM2-360M F16 MNN CPU | 843 | 405 | 40.8 | 8.43 |
| SmolLM2-360M F16 llama.cpp CPU | 796 | 42.1 | 25.9 | 13.7 |
| SmolLM2-360M Q8 MNN CPU | 515 | 553 | 79.9 | 4.7 |
| SmolLM2-360M Q8_0 llama.cpp CPU | 841 | 348 | 75.2 | 5.1 |
| SmolLM2-360M Q4 MNN CPU | 339 | 554 | 115 | 3.35 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 525 | 366 | 95.2 | 3.84 |
| SmolLM2-360M Q4_0 llama.cpp GPU | 978 | 219 | 49.5 | 4.65 |
| Gemma3-270M F16 MNN CPU | 1,489 | 1,082 | 56.2 | 6.31 |
| Gemma3-270M F16 llama.cpp CPU | 602 | 127 | 38.4 | 8.6 |
| Gemma3-270M F16 llama.cpp GPU | 2,488 | 24.4 | 29.3 | 7.86 |
| Gemma3-270M Q8_0 llama.cpp CPU | 635 | 790 | 118 | 3.39 |
| Gemma3-270M Q8 MNN CPU | 568 | 1,465 | 82.2 | 4.39 |
| Gemma3-270M Q8_0 llama.cpp GPU | 1,547 | 26.8 | 35.6 | 6.27 |
| Gemma3-270M Q4_0 llama.cpp CPU | 535 | 799 | 133 | 2.94 |
| Gemma3-270M Q4 MNN CPU | 274 | 1,511 | 108 | 3.32 |
| Gemma3-270M Q4_0 llama.cpp GPU | 1,499 | 361 | 33.3 | 3.89 |
| SmolLM2-135M F16 MNN CPU | 349 | 976 | 112 | 3.16 |
| SmolLM2-135M F16 llama.cpp CPU | 319 | 120 | 68.5 | 5.38 |
| SmolLM2-135M F16 llama.cpp GPU | 1,230 | 23.3 | 64.7 | 6.83 |
| SmolLM2-135M Q8 MNN CPU | 239 | 1,509 | 175 | 2.13 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 335 | 786 | 169 | 2.22 |
| SmolLM2-135M Q8_0 llama.cpp GPU | 830 | 25.8 | 67.3 | 5.66 |
| SmolLM2-135M Q4 MNN CPU | 171 | 1,518 | 224 | 1.67 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 229 | 793 | 204 | 1.83 |
| SmolLM2-135M Q4_0 llama.cpp GPU | 756 | 410 | 39.6 | 3 |

</details>

<details><summary>Filtered out (33) and cannot run (22)</summary>

- **Peak memory over 2,800 MB (19):** Qwen3-0.6B F16 llama.cpp GPU (3,649 MB), Qwen3.5-0.8B F16 MNN CPU (3,140 MB), Qwen3.5-0.8B F16 llama.cpp GPU (5,381 MB), Qwen3-1.7B Q4_0 llama.cpp GPU (3,115 MB), Qwen3-1.7B Q8_0 llama.cpp CPU (3,833 MB), Qwen3-1.7B Q8_0 llama.cpp GPU (4,475 MB), Qwen3-1.7B F16 llama.cpp CPU (4,242 MB), Qwen3-1.7B F16 llama.cpp GPU (7,841 MB), Qwen3.5-2B Q8_0 llama.cpp CPU (4,146 MB), Qwen3.5-2B Q8_0 llama.cpp GPU (3,655 MB), Qwen3.5-2B Q8 MNN GPU (3,319 MB), Qwen3.5-2B F16 llama.cpp CPU (3,912 MB), Qwen3-4B Q4_0 llama.cpp CPU (4,572 MB), Qwen3-4B Q4 MNN CPU (2,842 MB), Qwen3-4B Q4_0 llama.cpp GPU (5,460 MB), Qwen3-4B Q4 MNN GPU (3,025 MB), Qwen3.5-4B Q4_0 llama.cpp CPU (4,906 MB), Qwen3.5-4B Q4_0 llama.cpp GPU (3,788 MB), Qwen3.5-4B Q4 MNN GPU (3,046 MB)
- **Prefill under 17 tokens/s (8):** SmolLM2-360M Q8_0 llama.cpp GPU (8.9), SmolLM2-360M F16 llama.cpp GPU (7.69), Qwen3-0.6B Q8_0 llama.cpp GPU (6.29), Qwen3-0.6B F16 llama.cpp GPU (5.35), Qwen3-1.7B Q8_0 llama.cpp GPU (2.05), Qwen3-1.7B F16 llama.cpp CPU (9.25), Qwen3-1.7B F16 llama.cpp GPU (1.69), Qwen3.5-2B F16 llama.cpp CPU (9.4)
- **Decode under 10 tokens/s (15):** SmolLM2-135M Q4 MNN GPU (9.13), SmolLM2-135M Q8 MNN GPU (9.09), Gemma3-270M Q4 MNN GPU (8.98), Gemma3-270M Q8 MNN GPU (8.89), SmolLM2-360M Q4 MNN GPU (9.09), SmolLM2-360M Q8 MNN GPU (8.56), Qwen3-0.6B Q4 MNN GPU (9.74), Qwen3-0.6B Q8 MNN GPU (8.45), Qwen3-1.7B Q4 MNN GPU (8.52), Qwen3-1.7B Q8 MNN GPU (7.99), Qwen3-1.7B F16 llama.cpp CPU (5.73), Qwen3.5-2B F16 llama.cpp CPU (5.25), Qwen3-4B Q4_0 llama.cpp GPU (8.69), Qwen3-4B Q4 MNN GPU (6.71), Qwen3.5-4B Q4_0 llama.cpp GPU (6.45)
- **Energy over 27 J per request (8):** Qwen3-1.7B Q8_0 llama.cpp GPU (39.6 J), Qwen3-1.7B F16 llama.cpp CPU (52.6 J), Qwen3-1.7B F16 llama.cpp GPU (60.9 J), Qwen3.5-2B F16 llama.cpp CPU (55.2 J), Qwen3-4B Q4_0 llama.cpp CPU (29.3 J), Qwen3-4B Q4_0 llama.cpp GPU (28 J), Qwen3.5-4B Q4_0 llama.cpp CPU (32.4 J), Qwen3.5-4B Q4_0 llama.cpp GPU (31.1 J)
- **No energy reading (1):** Qwen3.5-0.8B Q4_0 llama.cpp CPU
- **Cannot run on this phone (22):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN CPU (does not fit in RAM), Qwen3-1.7B F16 MNN GPU (does not fit in RAM), Qwen3.5-2B F16 MNN CPU (does not fit in RAM), Qwen3.5-2B F16 llama.cpp GPU (crash/error (exit 1)), Qwen3.5-2B F16 MNN GPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp GPU (does not fit in RAM), Qwen3-4B Q8 MNN GPU (does not fit in RAM), Qwen3-4B F16 llama.cpp CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 llama.cpp GPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3.5-4B Q8 MNN CPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp GPU (does not fit in RAM), Qwen3.5-4B Q8 MNN GPU (does not fit in RAM)

</details>

### M11

**Medium · OnePlus 8 Pro · gec_bea19 · Email 'fix grammar' button** (feature inside an app): correct a sentence in an email being written. 24 prefilled + 20 answer tokens per request (58-token prefix cached); first token ≤ 0.5 s, answer done ≤ 3 s; 10 requests ≤ 0.5% of a charge a day.

Limits: peak memory ≤ 1,024 MB · prefill ≥ 48 tokens/s · decode ≥ 8 tokens/s · energy ≤ 31.3 J per request.

**Pick: Qwen3.5-0.8B Q8, MNN, CPU** (926 MB, 182 / 26 tokens/s, 5.42 J). Kept 34 of 104 configurations (33%); 45 filtered out; 25 cannot run on this phone. The Factory's most accurate gec_bea19 student (0.5647 ERRANT F0.5, Qwen3-4B-Instruct-2507 Q8_0) **does not fit** under these limits.

![M11](figures/scenarios/M11.png)

<details><summary>Kept pool (34), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-0.8B Q8 MNN CPU **(pick)** | 926 | 182 | 26 | 5.42 |
| Qwen3.5-0.8B Q8 MNN GPU | 959 | 182 | 17.9 | 4.3 |
| Qwen3.5-0.8B Q4 MNN CPU | 550 | 167 | 45.9 | 3.4 |
| Qwen3.5-0.8B Q4 MNN GPU | 583 | 207 | 24.1 | 2.61 |
| Qwen3-0.6B Q8 MNN CPU | 962 | 239 | 27.8 | 5.2 |
| Qwen3-0.6B Q8 MNN GPU | 844 | 213 | 8.89 | 4.81 |
| Qwen3-0.6B Q4_0 llama.cpp CPU | 833 | 261 | 48.2 | 3.66 |
| Qwen3-0.6B Q4 MNN CPU | 537 | 227 | 42.8 | 3.43 |
| Qwen3-0.6B Q4 MNN GPU | 546 | 214 | 9.15 | 3.54 |
| SmolLM2-360M F16 llama.cpp CPU | 779 | 161 | 30.3 | 5.74 |
| SmolLM2-360M F16 MNN CPU | 803 | 280 | 25.9 | 5.31 |
| SmolLM2-360M Q8_0 llama.cpp CPU | 825 | 377 | 51.2 | 3.07 |
| SmolLM2-360M Q8 MNN CPU | 492 | 342 | 44.6 | 3.24 |
| SmolLM2-360M Q8 MNN GPU | 514 | 298 | 9.25 | 3.5 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 509 | 379 | 71.7 | 2.25 |
| SmolLM2-360M Q4 MNN CPU | 312 | 326 | 67.6 | 2.24 |
| SmolLM2-360M Q4 MNN GPU | 333 | 299 | 9.3 | 2.88 |
| SmolLM2-360M Q4_0 llama.cpp GPU | 901 | 58 | 9.02 | 4.04 |
| Gemma3-270M F16 llama.cpp CPU | 602 | 484 | 42.8 | 3.68 |
| Gemma3-270M Q8_0 llama.cpp CPU | 634 | 1,013 | 70.4 | 2.18 |
| Gemma3-270M Q8 MNN CPU | 395 | 926 | 46.2 | 2.74 |
| Gemma3-270M Q8 MNN GPU | 430 | 736 | 8.35 | 2.86 |
| Gemma3-270M Q4_0 llama.cpp CPU | 534 | 1,015 | 84.3 | 1.76 |
| Gemma3-270M Q4 MNN CPU | 261 | 898 | 65.3 | 1.96 |
| Gemma3-270M Q4 MNN GPU | 295 | 746 | 8.27 | 2.49 |
| SmolLM2-135M F16 llama.cpp CPU | 310 | 448 | 75.5 | 2.32 |
| SmolLM2-135M F16 MNN CPU | 458 | 722 | 66 | 2.17 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 326 | 917 | 116 | 1.36 |
| SmolLM2-135M Q8 MNN CPU | 217 | 867 | 95 | 1.4 |
| SmolLM2-135M Q8 MNN GPU | 253 | 743 | 9.84 | 2.08 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 220 | 919 | 150 | 1.03 |
| SmolLM2-135M Q4 MNN CPU | 152 | 836 | 138 | 0.983 |
| SmolLM2-135M Q4_0 llama.cpp GPU | 681 | 105 | 13.3 | 2.72 |
| SmolLM2-135M Q4 MNN GPU | 186 | 743 | 9.88 | 1.91 |

</details>

<details><summary>Filtered out (45) and cannot run (25)</summary>

- **Peak memory over 1,024 MB (43):** Gemma3-270M Q4_0 llama.cpp GPU (1,429 MB), Gemma3-270M Q8_0 llama.cpp GPU (1,478 MB), Gemma3-270M F16 MNN CPU (1,435 MB), Gemma3-270M F16 llama.cpp GPU (1,886 MB), SmolLM2-360M Q8_0 llama.cpp GPU (1,216 MB), SmolLM2-360M F16 llama.cpp GPU (1,389 MB), Qwen3-0.6B Q4_0 llama.cpp GPU (1,315 MB), Qwen3-0.6B Q8_0 llama.cpp CPU (1,440 MB), Qwen3-0.6B Q8_0 llama.cpp GPU (1,908 MB), Qwen3-0.6B F16 llama.cpp CPU (1,626 MB), Qwen3-0.6B F16 MNN CPU (1,811 MB), Qwen3-0.6B F16 llama.cpp GPU (2,344 MB), Qwen3.5-0.8B Q4_0 llama.cpp CPU (1,114 MB), Qwen3.5-0.8B Q8_0 llama.cpp CPU (1,735 MB), Qwen3.5-0.8B F16 llama.cpp CPU (1,642 MB), Qwen3.5-0.8B F16 MNN CPU (2,906 MB), Qwen3-1.7B Q4_0 llama.cpp CPU (2,140 MB), Qwen3-1.7B Q4 MNN CPU (1,270 MB), Qwen3-1.7B Q4_0 llama.cpp GPU (2,753 MB), Qwen3-1.7B Q4 MNN GPU (1,211 MB), Qwen3-1.7B Q8_0 llama.cpp CPU (3,678 MB), Qwen3-1.7B Q8 MNN CPU (2,416 MB), Qwen3-1.7B Q8_0 llama.cpp GPU (4,474 MB), Qwen3-1.7B Q8 MNN GPU (2,072 MB), Qwen3-1.7B F16 llama.cpp CPU (4,196 MB), Qwen3-1.7B F16 llama.cpp GPU (4,908 MB), Qwen3.5-2B Q4_0 llama.cpp CPU (2,523 MB), Qwen3.5-2B Q4 MNN CPU (1,218 MB), Qwen3.5-2B Q4 MNN GPU (1,259 MB), Qwen3.5-2B Q8_0 llama.cpp CPU (4,141 MB), Qwen3.5-2B Q8 MNN CPU (2,974 MB), Qwen3.5-2B Q8 MNN GPU (2,221 MB), Qwen3.5-2B F16 llama.cpp CPU (3,908 MB), Qwen3-4B Q4_0 llama.cpp CPU (4,560 MB), Qwen3-4B Q4 MNN CPU (2,755 MB), Qwen3-4B Q4_0 llama.cpp GPU (5,216 MB), Qwen3-4B Q4 MNN GPU (2,580 MB), Qwen3-4B Q8 MNN CPU (5,065 MB), Qwen3-4B Q8 MNN GPU (4,179 MB), Qwen3.5-4B Q4_0 llama.cpp CPU (5,264 MB), Qwen3.5-4B Q4 MNN CPU (2,875 MB), Qwen3.5-4B Q4 MNN GPU (2,655 MB), Qwen3.5-4B Q8 MNN GPU (5,968 MB)
- **Prefill under 48 tokens/s (24):** SmolLM2-135M Q8_0 llama.cpp GPU (11.4), SmolLM2-135M F16 llama.cpp GPU (5.44), Gemma3-270M Q8_0 llama.cpp GPU (11), Gemma3-270M F16 llama.cpp GPU (6.2), SmolLM2-360M Q8_0 llama.cpp GPU (3.76), SmolLM2-360M F16 llama.cpp GPU (2.01), Qwen3-0.6B Q4_0 llama.cpp GPU (35.1), Qwen3-0.6B Q8_0 llama.cpp GPU (2.82), Qwen3-0.6B F16 llama.cpp GPU (1.43), Qwen3-1.7B Q4_0 llama.cpp GPU (28.9), Qwen3-1.7B Q8_0 llama.cpp GPU (0.88), Qwen3-1.7B F16 llama.cpp CPU (27.4), Qwen3-1.7B F16 llama.cpp GPU (0.46), Qwen3.5-2B F16 llama.cpp CPU (28.2), Qwen3-4B Q4_0 llama.cpp CPU (41.1), Qwen3-4B Q4 MNN CPU (32.1), Qwen3-4B Q4_0 llama.cpp GPU (10.9), Qwen3-4B Q4 MNN GPU (31.1), Qwen3-4B Q8 MNN CPU (31), Qwen3-4B Q8 MNN GPU (26.4), Qwen3.5-4B Q4_0 llama.cpp CPU (39.8), Qwen3.5-4B Q4 MNN CPU (29.6), Qwen3.5-4B Q4 MNN GPU (39.5), Qwen3.5-4B Q8 MNN GPU (32.7)
- **Decode under 8 tokens/s (19):** Gemma3-270M Q4_0 llama.cpp GPU (7.09), Gemma3-270M Q8_0 llama.cpp GPU (6.11), Gemma3-270M F16 llama.cpp GPU (6.35), SmolLM2-360M Q8_0 llama.cpp GPU (6.17), SmolLM2-360M F16 llama.cpp GPU (6.34), Qwen3-0.6B Q4_0 llama.cpp GPU (3.49), Qwen3-0.6B Q8_0 llama.cpp GPU (4.35), Qwen3-0.6B F16 llama.cpp GPU (4.5), Qwen3-1.7B Q4_0 llama.cpp GPU (2.58), Qwen3-1.7B Q8_0 llama.cpp GPU (3.24), Qwen3-1.7B F16 llama.cpp CPU (6.88), Qwen3-1.7B F16 llama.cpp GPU (3.09), Qwen3.5-2B F16 llama.cpp CPU (6.07), Qwen3-4B Q4_0 llama.cpp GPU (1.66), Qwen3-4B Q4 MNN GPU (6.33), Qwen3-4B Q8 MNN CPU (4.85), Qwen3-4B Q8 MNN GPU (0.71), Qwen3.5-4B Q4 MNN GPU (7.07), Qwen3.5-4B Q8 MNN GPU (3.96)
- **Energy over 31.3 J per request (2):** Qwen3-4B Q8 MNN CPU (31.5 J), Qwen3-4B Q8 MNN GPU (45 J)
- **No energy reading (5):** SmolLM2-360M F16 llama.cpp GPU, Qwen3-0.6B Q8_0 llama.cpp GPU, Qwen3-0.6B F16 llama.cpp GPU, Qwen3-1.7B Q8_0 llama.cpp GPU, Qwen3-1.7B F16 llama.cpp GPU
- **Cannot run on this phone (25):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B Q4_0 llama.cpp GPU (not run), Qwen3.5-0.8B Q8_0 llama.cpp GPU (not run), Qwen3.5-0.8B F16 llama.cpp GPU (not run), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN CPU (does not fit in RAM), Qwen3-1.7B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-2B Q4_0 llama.cpp GPU (not run), Qwen3.5-2B Q8_0 llama.cpp GPU (not run), Qwen3.5-2B F16 MNN CPU (does not fit in RAM), Qwen3.5-2B F16 llama.cpp GPU (not run), Qwen3.5-2B F16 MNN GPU (crash/error (exit 139)), Qwen3-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp GPU (crash/error (exit 1)), Qwen3-4B F16 llama.cpp CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 llama.cpp GPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (does not fit in RAM), Qwen3.5-4B Q4_0 llama.cpp GPU (not run), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3.5-4B Q8 MNN CPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp GPU (not run)

</details>

### M12

**Medium · Redmi 9A · goemotions · Keyboard mood insights** (overnight job): an opt-in keyboard feature: tag the messages the user typed that day, for a mood summary in the morning. 57 prefilled + 5 answer tokens per request (85-token prefix cached); first token ≤ 30 s, answer done ≤ 60 s; 100 requests ≤ 25% of a charge a night.

Limits: peak memory ≤ 1,900 MB · prefill ≥ 1.9 tokens/s · decode ≥ 1 tokens/s · energy ≤ 174 J per request.

**Pick: Qwen3.5-2B Q4, MNN, CPU** (1,663 MB, 4.58 / 3.25 tokens/s, 16.8 J). Kept 26 of 52 configurations (50%); 8 filtered out; 18 cannot run on this phone. The Factory's most accurate goemotions student (0.5979 Ekman macro-F1, Qwen3-4B-Instruct-2507 Q8_0) **does not fit** under these limits.

![M12](figures/scenarios/M12.png)

<details><summary>Kept pool (26), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-2B Q4 MNN CPU **(pick)** | 1,663 | 4.58 | 3.25 | 16.8 |
| Qwen3.5-2B Q4_0 llama.cpp CPU | 1,307 | 2.2 | 1.24 | 37.2 |
| Qwen3-1.7B Q4 MNN CPU | 1,543 | 4.75 | 3.35 | 14.3 |
| Qwen3.5-0.8B Q8 MNN CPU | 1,241 | 7.75 | 4.65 | 9.73 |
| Qwen3.5-0.8B Q8_0 llama.cpp CPU | 910 | 4.31 | 2.2 | 21.3 |
| Qwen3.5-0.8B Q4 MNN CPU | 715 | 9.1 | 5.82 | 8.04 |
| Qwen3.5-0.8B Q4_0 llama.cpp CPU | 599 | 4.59 | 2.17 | 17.3 |
| Qwen3-0.6B Q8 MNN CPU | 1,023 | 9.59 | 5.35 | 6.83 |
| Qwen3-0.6B Q8_0 llama.cpp CPU | 907 | 3.18 | 1.67 | 19.2 |
| Qwen3-0.6B Q4 MNN CPU | 673 | 11.4 | 5.83 | 5.61 |
| Qwen3-0.6B Q4_0 llama.cpp CPU | 572 | 3.31 | 1.68 | 16.6 |
| SmolLM2-360M F16 MNN CPU | 1,614 | 15.9 | 4.1 | 5.58 |
| SmolLM2-360M Q8 MNN CPU | 509 | 12.7 | 7.55 | 5.02 |
| SmolLM2-360M Q8_0 llama.cpp CPU | 434 | 5.14 | 2.82 | 12 |
| SmolLM2-360M Q4 MNN CPU | 355 | 14.8 | 8.58 | 4.11 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 277 | 5.39 | 2.95 | 10.2 |
| Gemma3-270M F16 MNN CPU | 1,681 | 44.9 | 4.2 | 2.89 |
| Gemma3-270M Q8 MNN CPU | 745 | 35.2 | 6.71 | 2.39 |
| Gemma3-270M Q8_0 llama.cpp CPU | 338 | 11.3 | 4.56 | 5.59 |
| Gemma3-270M Q4 MNN CPU | 326 | 39.9 | 7.72 | 2.13 |
| Gemma3-270M Q4_0 llama.cpp CPU | 288 | 11.7 | 4.65 | 5.46 |
| SmolLM2-135M F16 MNN CPU | 637 | 43 | 8.17 | 2.02 |
| SmolLM2-135M Q8 MNN CPU | 225 | 32.5 | 13.2 | 2.04 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 177 | 11.2 | 5.6 | 5.21 |
| SmolLM2-135M Q4 MNN CPU | 158 | 36.5 | 16.3 | 1.68 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 124 | 11.6 | 5.76 | 4.93 |

</details>

<details><summary>Filtered out (8) and cannot run (18)</summary>

- **Peak memory over 1,900 MB (2):** Qwen3-1.7B Q8 MNN CPU (2,357 MB), Qwen3.5-2B Q8_0 llama.cpp CPU (2,116 MB)
- **Prefill under 1.9 tokens/s (6):** SmolLM2-135M F16 llama.cpp CPU (1.54), Gemma3-270M F16 llama.cpp CPU (1.64), SmolLM2-360M F16 llama.cpp CPU (0.54), Qwen3-0.6B F16 llama.cpp CPU (0.38), Qwen3.5-0.8B F16 llama.cpp CPU (0.33), Qwen3-1.7B Q4_0 llama.cpp CPU (1.78)
- **Decode under 1 tokens/s (4):** Gemma3-270M F16 llama.cpp CPU (0.59), SmolLM2-360M F16 llama.cpp CPU (0.43), Qwen3-0.6B F16 llama.cpp CPU (0.26), Qwen3.5-0.8B F16 llama.cpp CPU (0.21)
- **Energy over 174 J per request (1):** Qwen3.5-0.8B F16 llama.cpp CPU (183 J)
- **Cannot run on this phone (18):** Qwen3-0.6B F16 MNN CPU (does not fit in RAM), Qwen3.5-0.8B F16 MNN CPU (does not fit in RAM), Qwen3-1.7B Q8_0 llama.cpp CPU (crash/error (exit 1)), Qwen3-1.7B F16 llama.cpp CPU (does not fit in RAM), Qwen3-1.7B F16 MNN CPU (does not fit in RAM), Qwen3.5-2B Q8 MNN CPU (does not fit in RAM), Qwen3.5-2B F16 llama.cpp CPU (does not fit in RAM), Qwen3.5-2B F16 MNN CPU (does not fit in RAM), Qwen3-4B Q4_0 llama.cpp CPU (does not fit in RAM), Qwen3-4B Q4 MNN CPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B F16 llama.cpp CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3.5-4B Q4_0 llama.cpp CPU (does not fit in RAM), Qwen3.5-4B Q4 MNN CPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3.5-4B Q8 MNN CPU (does not fit in RAM)

</details>

### M13

**Medium · OnePlus 15 · xlam_bfcl · Smart-home app commands** (feature inside an app): "turn off the kitchen lights" typed in a smart-home app, turned into a device call. 35 prefilled + 35 answer tokens per request (310-token prefix cached); first token ≤ 0.5 s, answer done ≤ 3 s; 20 requests ≤ 0.5% of a charge a day.

Limits: peak memory ≤ 1,024 MB · prefill ≥ 70 tokens/s · decode ≥ 14 tokens/s · energy ≤ 25.3 J per request.

**Pick: Qwen3.5-0.8B Q8, MNN, CPU** (940 MB, 356 / 69.2 tokens/s, 2 J). Kept 32 of 104 configurations (31%); 61 filtered out; 11 cannot run on this phone. The Factory's most accurate xlam_bfcl student (0.8520 argument match, Qwen3.5-4B Q4_K_M) **does not fit** under these limits.

![M13](figures/scenarios/M13.png)

<details><summary>Kept pool (32), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-0.8B Q8 MNN CPU **(pick)** | 940 | 356 | 69.2 | 2 |
| Qwen3.5-0.8B Q4 MNN CPU | 568 | 337 | 80 | 1.42 |
| Qwen3.5-0.8B Q4 MNN GPU | 733 | 1,292 | 75.9 | 1.53 |
| Qwen3-0.6B Q8 MNN GPU | 1,002 | 1,178 | 25.6 | 3.28 |
| Qwen3-0.6B Q4 MNN CPU | 589 | 398 | 79 | 1.48 |
| Qwen3-0.6B Q4_0 llama.cpp CPU | 833 | 309 | 72 | 1.87 |
| Qwen3-0.6B Q4 MNN GPU | 707 | 1,252 | 32 | 2.31 |
| SmolLM2-360M F16 llama.cpp CPU | 779 | 95.5 | 50.3 | 3.38 |
| SmolLM2-360M Q8 MNN CPU | 509 | 524 | 99.6 | 1.19 |
| SmolLM2-360M Q8_0 llama.cpp CPU | 824 | 472 | 98.4 | 1.31 |
| SmolLM2-360M Q8 MNN GPU | 624 | 1,562 | 37 | 2.31 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 509 | 456 | 125 | 0.984 |
| SmolLM2-360M Q4 MNN CPU | 340 | 488 | 115 | 0.913 |
| SmolLM2-360M Q4_0 llama.cpp GPU | 1,009 | 1,830 | 85.6 | 1.62 |
| SmolLM2-360M Q4 MNN GPU | 444 | 1,653 | 39.3 | 1.98 |
| Gemma3-270M F16 llama.cpp CPU | 602 | 282 | 81.8 | 1.86 |
| Gemma3-270M Q8_0 llama.cpp CPU | 634 | 1,105 | 169 | 0.79 |
| Gemma3-270M Q8 MNN CPU | 694 | 1,329 | 101 | 1.01 |
| Gemma3-270M Q8 MNN GPU | 524 | 3,614 | 23.8 | 1.83 |
| Gemma3-270M Q4_0 llama.cpp CPU | 535 | 1,090 | 186 | 0.613 |
| Gemma3-270M Q4 MNN CPU | 285 | 1,278 | 116 | 0.733 |
| Gemma3-270M Q4 MNN GPU | 391 | 3,889 | 27.4 | 1.58 |
| SmolLM2-135M F16 MNN CPU | 352 | 845 | 127 | 0.684 |
| SmolLM2-135M F16 llama.cpp CPU | 309 | 260 | 119 | 1.24 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 326 | 1,045 | 226 | 0.499 |
| SmolLM2-135M Q8 MNN CPU | 238 | 1,087 | 185 | 0.623 |
| SmolLM2-135M Q8_0 llama.cpp GPU | 846 | 1,896 | 99.3 | 1.25 |
| SmolLM2-135M Q8 MNN GPU | 342 | 3,626 | 40 | 1.35 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 220 | 1,032 | 261 | 0.465 |
| SmolLM2-135M Q4 MNN CPU | 170 | 1,027 | 206 | 0.389 |
| SmolLM2-135M Q4_0 llama.cpp GPU | 791 | 3,634 | 93.2 | 1.16 |
| SmolLM2-135M Q4 MNN GPU | 274 | 3,666 | 42.2 | 1.27 |

</details>

<details><summary>Filtered out (61) and cannot run (11)</summary>

- **Peak memory over 1,024 MB (61):** SmolLM2-135M F16 llama.cpp GPU (1,265 MB), Gemma3-270M Q4_0 llama.cpp GPU (1,538 MB), Gemma3-270M Q8_0 llama.cpp GPU (1,591 MB), Gemma3-270M F16 MNN CPU (1,528 MB), Gemma3-270M F16 llama.cpp GPU (2,534 MB), SmolLM2-360M Q8_0 llama.cpp GPU (1,326 MB), SmolLM2-360M F16 MNN CPU (1,035 MB), SmolLM2-360M F16 llama.cpp GPU (2,225 MB), Qwen3-0.6B Q4_0 llama.cpp GPU (1,552 MB), Qwen3-0.6B Q8_0 llama.cpp CPU (1,291 MB), Qwen3-0.6B Q8 MNN CPU (1,029 MB), Qwen3-0.6B Q8_0 llama.cpp GPU (2,017 MB), Qwen3-0.6B F16 llama.cpp CPU (1,626 MB), Qwen3-0.6B F16 MNN CPU (2,081 MB), Qwen3-0.6B F16 llama.cpp GPU (4,464 MB), Qwen3.5-0.8B Q4_0 llama.cpp CPU (1,115 MB), Qwen3.5-0.8B Q4_0 llama.cpp GPU (1,883 MB), Qwen3.5-0.8B Q8_0 llama.cpp CPU (1,735 MB), Qwen3.5-0.8B Q8_0 llama.cpp GPU (2,273 MB), Qwen3.5-0.8B Q8 MNN GPU (1,108 MB), Qwen3.5-0.8B F16 llama.cpp CPU (1,641 MB), Qwen3.5-0.8B F16 MNN CPU (3,068 MB), Qwen3.5-0.8B F16 llama.cpp GPU (4,685 MB), Qwen3-1.7B Q4_0 llama.cpp CPU (2,140 MB), Qwen3-1.7B Q4 MNN CPU (1,286 MB), Qwen3-1.7B Q4_0 llama.cpp GPU (3,113 MB), Qwen3-1.7B Q4 MNN GPU (1,443 MB), Qwen3-1.7B Q8_0 llama.cpp CPU (3,520 MB), Qwen3-1.7B Q8 MNN CPU (2,716 MB), Qwen3-1.7B Q8_0 llama.cpp GPU (5,169 MB), Qwen3-1.7B Q8 MNN GPU (2,479 MB), Qwen3-1.7B F16 llama.cpp CPU (4,115 MB), Qwen3-1.7B F16 MNN CPU (5,220 MB), Qwen3-1.7B F16 llama.cpp GPU (11,362 MB), Qwen3.5-2B Q4_0 llama.cpp CPU (2,523 MB), Qwen3.5-2B Q4 MNN CPU (1,512 MB), Qwen3.5-2B Q4_0 llama.cpp GPU (2,980 MB), Qwen3.5-2B Q4 MNN GPU (1,470 MB), Qwen3.5-2B Q8_0 llama.cpp CPU (4,142 MB), Qwen3.5-2B Q8 MNN CPU (2,206 MB), Qwen3.5-2B Q8_0 llama.cpp GPU (4,157 MB), Qwen3.5-2B Q8 MNN GPU (2,810 MB), Qwen3.5-2B F16 llama.cpp CPU (3,907 MB), Qwen3.5-2B F16 MNN CPU (6,475 MB), Qwen3.5-2B F16 llama.cpp GPU (10,039 MB), Qwen3-4B Q4_0 llama.cpp CPU (4,561 MB), Qwen3-4B Q4 MNN CPU (2,772 MB), Qwen3-4B Q4_0 llama.cpp GPU (5,647 MB), Qwen3-4B Q4 MNN GPU (2,964 MB), Qwen3-4B Q8_0 llama.cpp CPU (8,715 MB), Qwen3-4B Q8_0 llama.cpp GPU (9,544 MB), Qwen3-4B Q8 MNN GPU (4,975 MB), Qwen3-4B F16 llama.cpp CPU (8,212 MB), Qwen3-4B F16 llama.cpp GPU (18,196 MB), Qwen3.5-4B Q4_0 llama.cpp CPU (5,263 MB), Qwen3.5-4B Q4 MNN CPU (2,609 MB), Qwen3.5-4B Q4_0 llama.cpp GPU (4,633 MB), Qwen3.5-4B Q4 MNN GPU (3,040 MB), Qwen3.5-4B Q8 MNN CPU (5,355 MB), Qwen3.5-4B Q8_0 llama.cpp GPU (6,406 MB), Qwen3.5-4B Q8 MNN GPU (5,586 MB)
- **Prefill under 70 tokens/s (12):** Qwen3-0.6B F16 llama.cpp CPU (67.2), Qwen3.5-0.8B F16 llama.cpp CPU (61), Qwen3-1.7B F16 llama.cpp CPU (15.9), Qwen3.5-2B F16 llama.cpp CPU (23.5), Qwen3-4B Q4_0 llama.cpp CPU (56.4), Qwen3-4B Q4 MNN CPU (41), Qwen3-4B Q8_0 llama.cpp CPU (58.8), Qwen3-4B Q8_0 llama.cpp GPU (63.7), Qwen3-4B F16 llama.cpp CPU (8.93), Qwen3.5-4B Q4_0 llama.cpp CPU (59.8), Qwen3.5-4B Q4 MNN CPU (62.5), Qwen3.5-4B Q8 MNN CPU (67.6)
- **Decode under 14 tokens/s (8):** Qwen3-1.7B F16 MNN CPU (13.6), Qwen3-4B Q8_0 llama.cpp CPU (13.8), Qwen3-4B Q8_0 llama.cpp GPU (12.7), Qwen3-4B Q8 MNN GPU (12.6), Qwen3-4B F16 llama.cpp CPU (6.87), Qwen3-4B F16 llama.cpp GPU (7.42), Qwen3.5-4B Q8_0 llama.cpp GPU (12.6), Qwen3.5-4B Q8 MNN GPU (13.4)
- **Energy over 25.3 J per request (1):** Qwen3-4B F16 llama.cpp CPU (38.2 J)
- **Cannot run on this phone (11):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-2B F16 MNN GPU (crash/error (exit 139)), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM)

</details>

### M14

**Medium · Galaxy S23 · sms_spam · First-run inbox scan** (overnight job): after install, check the whole SMS history (5,000 messages) overnight. 42 prefilled + 2 answer tokens per request (67-token prefix cached); first token ≤ 2.16 s, answer done ≤ 4.32 s; 5,000 requests ≤ 25% of a charge a night.

Limits: peak memory ≤ 3,500 MB · prefill ≥ 19.4 tokens/s · decode ≥ 1 tokens/s · energy ≤ 2.7 J per request.

**Pick: Qwen3.5-2B Q8, MNN, GPU** (3,315 MB, 203 / 19 tokens/s, 1.73 J). Kept 50 of 104 configurations (48%); 32 filtered out; 22 cannot run on this phone. The Factory's most accurate sms_spam student (0.9609 minority-class F1, Qwen3-1.7B Q4_K_M) fits under these limits.

![M14](figures/scenarios/M14.png)

<details><summary>Kept pool (50), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-2B Q8 MNN GPU **(pick)** | 3,315 | 203 | 19 | 1.73 |
| Qwen3.5-2B Q4 MNN CPU | 1,236 | 134 | 34.1 | 2.57 |
| Qwen3.5-2B Q4 MNN GPU | 1,458 | 252 | 28 | 1.1 |
| Qwen3.5-2B Q4_0 llama.cpp GPU | 2,247 | 109 | 11.3 | 1.91 |
| Qwen3-1.7B Q8 MNN GPU | 2,309 | 211 | 7.99 | 2.03 |
| Qwen3-1.7B Q4 MNN CPU | 1,290 | 138 | 31.3 | 2.43 |
| Qwen3-1.7B Q4_0 llama.cpp GPU | 3,069 | 107 | 12.2 | 2.33 |
| Qwen3-1.7B Q4 MNN GPU | 1,443 | 219 | 8.52 | 1.64 |
| Qwen3.5-0.8B F16 MNN CPU | 3,135 | 217 | 20.9 | 1.93 |
| Qwen3.5-0.8B Q8 MNN CPU | 1,345 | 274 | 47 | 1.36 |
| Qwen3.5-0.8B Q8_0 llama.cpp CPU | 1,734 | 260 | 41.2 | 1.55 |
| Qwen3.5-0.8B Q8 MNN GPU | 1,083 | 379 | 35.1 | 0.794 |
| Qwen3.5-0.8B Q8_0 llama.cpp GPU | 2,164 | 163 | 15.2 | 1.48 |
| Qwen3.5-0.8B Q4 MNN CPU | 691 | 273 | 73.6 | 1.18 |
| Qwen3.5-0.8B Q4 MNN GPU | 712 | 454 | 46.1 | 0.532 |
| Qwen3.5-0.8B Q4_0 llama.cpp GPU | 1,310 | 157 | 13.4 | 1.43 |
| Qwen3-0.6B F16 MNN CPU | 1,721 | 240 | 26.5 | 1.67 |
| Qwen3-0.6B Q8 MNN CPU | 856 | 368 | 49.8 | 1.11 |
| Qwen3-0.6B Q8_0 llama.cpp CPU | 1,390 | 216 | 47.1 | 1.59 |
| Qwen3-0.6B Q8 MNN GPU | 1,005 | 540 | 8.45 | 0.759 |
| Qwen3-0.6B Q4 MNN CPU | 548 | 371 | 72.7 | 0.951 |
| Qwen3-0.6B Q4_0 llama.cpp CPU | 832 | 232 | 49.8 | 1.48 |
| Qwen3-0.6B Q4_0 llama.cpp GPU | 1,506 | 133 | 14.9 | 1.52 |
| Qwen3-0.6B Q4 MNN GPU | 696 | 559 | 9.74 | 0.671 |
| SmolLM2-360M F16 MNN CPU | 826 | 405 | 40.8 | 1.05 |
| SmolLM2-360M Q8 MNN CPU | 499 | 553 | 79.9 | 0.729 |
| SmolLM2-360M Q8_0 llama.cpp CPU | 824 | 348 | 75.2 | 1.06 |
| SmolLM2-360M Q8 MNN GPU | 614 | 735 | 8.56 | 0.562 |
| SmolLM2-360M Q4 MNN CPU | 323 | 554 | 115 | 0.649 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 508 | 366 | 95.2 | 0.916 |
| SmolLM2-360M Q4_0 llama.cpp GPU | 961 | 219 | 49.5 | 0.938 |
| SmolLM2-360M Q4 MNN GPU | 433 | 763 | 9.09 | 0.507 |
| Gemma3-270M F16 MNN CPU | 1,487 | 1,082 | 56.2 | 0.561 |
| Gemma3-270M F16 llama.cpp CPU | 601 | 127 | 38.4 | 2.28 |
| Gemma3-270M Q8_0 llama.cpp CPU | 634 | 790 | 118 | 0.542 |
| Gemma3-270M Q8 MNN CPU | 567 | 1,465 | 82.2 | 0.415 |
| Gemma3-270M Q8 MNN GPU | 515 | 1,589 | 8.89 | 0.369 |
| Gemma3-270M Q4_0 llama.cpp CPU | 534 | 799 | 133 | 0.487 |
| Gemma3-270M Q4 MNN CPU | 273 | 1,511 | 108 | 0.354 |
| Gemma3-270M Q4_0 llama.cpp GPU | 1,498 | 361 | 33.3 | 0.606 |
| Gemma3-270M Q4 MNN GPU | 379 | 1,622 | 8.98 | 0.316 |
| SmolLM2-135M F16 MNN CPU | 340 | 976 | 112 | 0.415 |
| SmolLM2-135M F16 llama.cpp CPU | 309 | 120 | 68.5 | 2.22 |
| SmolLM2-135M Q8 MNN CPU | 230 | 1,509 | 175 | 0.311 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 326 | 786 | 169 | 0.448 |
| SmolLM2-135M Q8 MNN GPU | 329 | 1,753 | 9.09 | 0.313 |
| SmolLM2-135M Q4 MNN CPU | 162 | 1,518 | 224 | 0.278 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 220 | 793 | 204 | 0.417 |
| SmolLM2-135M Q4_0 llama.cpp GPU | 747 | 410 | 39.6 | 0.495 |
| SmolLM2-135M Q4 MNN GPU | 259 | 1,725 | 9.13 | 0.282 |

</details>

<details><summary>Filtered out (32) and cannot run (22)</summary>

- **Peak memory over 3,500 MB (13):** Qwen3-0.6B F16 llama.cpp GPU (3,602 MB), Qwen3.5-0.8B F16 llama.cpp GPU (5,376 MB), Qwen3-1.7B Q8_0 llama.cpp CPU (3,787 MB), Qwen3-1.7B Q8_0 llama.cpp GPU (4,429 MB), Qwen3-1.7B F16 llama.cpp CPU (4,196 MB), Qwen3-1.7B F16 llama.cpp GPU (7,795 MB), Qwen3.5-2B Q8_0 llama.cpp CPU (4,141 MB), Qwen3.5-2B Q8_0 llama.cpp GPU (3,650 MB), Qwen3.5-2B F16 llama.cpp CPU (3,907 MB), Qwen3-4B Q4_0 llama.cpp CPU (4,513 MB), Qwen3-4B Q4_0 llama.cpp GPU (5,400 MB), Qwen3.5-4B Q4_0 llama.cpp CPU (4,893 MB), Qwen3.5-4B Q4_0 llama.cpp GPU (3,775 MB)
- **Prefill under 19.4 tokens/s (8):** SmolLM2-360M Q8_0 llama.cpp GPU (8.9), SmolLM2-360M F16 llama.cpp GPU (7.69), Qwen3-0.6B Q8_0 llama.cpp GPU (6.29), Qwen3-0.6B F16 llama.cpp GPU (5.35), Qwen3-1.7B Q8_0 llama.cpp GPU (2.05), Qwen3-1.7B F16 llama.cpp CPU (9.25), Qwen3-1.7B F16 llama.cpp GPU (1.69), Qwen3.5-2B F16 llama.cpp CPU (9.4)
- **Energy over 2.7 J per request (29):** SmolLM2-135M Q8_0 llama.cpp GPU (5.55 J), SmolLM2-135M F16 llama.cpp GPU (6.57 J), Gemma3-270M Q8_0 llama.cpp GPU (5.24 J), Gemma3-270M F16 llama.cpp GPU (6.14 J), SmolLM2-360M Q8_0 llama.cpp GPU (16.1 J), SmolLM2-360M F16 llama.cpp CPU (6.05 J), SmolLM2-360M F16 llama.cpp GPU (18.9 J), Qwen3-0.6B Q8_0 llama.cpp GPU (23.1 J), Qwen3-0.6B F16 llama.cpp CPU (8.24 J), Qwen3-0.6B F16 llama.cpp GPU (28.4 J), Qwen3.5-0.8B F16 llama.cpp CPU (8.81 J), Qwen3-1.7B Q4_0 llama.cpp CPU (2.86 J), Qwen3-1.7B Q8_0 llama.cpp CPU (3.47 J), Qwen3-1.7B Q8 MNN CPU (2.76 J), Qwen3-1.7B Q8_0 llama.cpp GPU (62.1 J), Qwen3-1.7B F16 llama.cpp CPU (25.2 J), Qwen3-1.7B F16 llama.cpp GPU (92.8 J), Qwen3.5-2B Q4_0 llama.cpp CPU (2.8 J), Qwen3.5-2B Q8_0 llama.cpp CPU (3.46 J), Qwen3.5-2B Q8 MNN CPU (2.92 J), Qwen3.5-2B F16 llama.cpp CPU (23 J), Qwen3-4B Q4_0 llama.cpp CPU (6.93 J), Qwen3-4B Q4 MNN CPU (5.9 J), Qwen3-4B Q4_0 llama.cpp GPU (5.87 J), Qwen3-4B Q4 MNN GPU (4.15 J), Qwen3.5-4B Q4_0 llama.cpp CPU (6.7 J), Qwen3.5-4B Q4 MNN CPU (5.97 J), Qwen3.5-4B Q4_0 llama.cpp GPU (5.07 J), Qwen3.5-4B Q4 MNN GPU (2.81 J)
- **No energy reading (1):** Qwen3.5-0.8B Q4_0 llama.cpp CPU
- **Cannot run on this phone (22):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN CPU (does not fit in RAM), Qwen3-1.7B F16 MNN GPU (does not fit in RAM), Qwen3.5-2B F16 MNN CPU (does not fit in RAM), Qwen3.5-2B F16 llama.cpp GPU (crash/error (exit 1)), Qwen3.5-2B F16 MNN GPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp GPU (does not fit in RAM), Qwen3-4B Q8 MNN GPU (does not fit in RAM), Qwen3-4B F16 llama.cpp CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 llama.cpp GPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3.5-4B Q8 MNN CPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp GPU (does not fit in RAM), Qwen3.5-4B Q8 MNN GPU (does not fit in RAM)

</details>

### M15

**Medium · OnePlus 8 Pro · multiconer · Photo and notes library index** (overnight job): after install, tag the entities in the existing photo captions and notes (2,000 items). 22 prefilled + 35 answer tokens per request (153-token prefix cached); first token ≤ 5.4 s, answer done ≤ 10.8 s; 2,000 requests ≤ 25% of a charge a night.

Limits: peak memory ≤ 5,800 MB · prefill ≥ 4.07 tokens/s · decode ≥ 7 tokens/s · energy ≤ 7.83 J per request.

**Pick: Qwen3.5-0.8B Q8, MNN, GPU** (959 MB, 182 / 17.9 tokens/s, 7.26 J). Kept 32 of 104 configurations (31%); 47 filtered out; 25 cannot run on this phone. The Factory's most accurate multiconer student (0.6532 micro-F1, Qwen3-4B-Instruct-2507 Q8_0) **does not fit** under these limits.

![M15](figures/scenarios/M15.png)

<details><summary>Kept pool (32), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-0.8B Q8 MNN GPU **(pick)** | 959 | 182 | 17.9 | 7.26 |
| Qwen3.5-0.8B Q4 MNN CPU | 550 | 167 | 45.9 | 5.39 |
| Qwen3.5-0.8B Q4_0 llama.cpp CPU | 1,114 | 207 | 34.8 | 7.82 |
| Qwen3.5-0.8B Q4 MNN GPU | 583 | 207 | 24.1 | 4.37 |
| Qwen3-0.6B Q4_0 llama.cpp CPU | 833 | 261 | 48.2 | 5.96 |
| Qwen3-0.6B Q4 MNN CPU | 537 | 227 | 42.8 | 5.55 |
| Qwen3-0.6B Q4 MNN GPU | 546 | 214 | 9.15 | 5.96 |
| SmolLM2-360M Q8_0 llama.cpp CPU | 825 | 377 | 51.2 | 5.02 |
| SmolLM2-360M Q8 MNN CPU | 492 | 342 | 44.6 | 5.35 |
| SmolLM2-360M Q8 MNN GPU | 514 | 298 | 9.25 | 5.94 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 509 | 379 | 71.7 | 3.64 |
| SmolLM2-360M Q4 MNN CPU | 312 | 326 | 67.6 | 3.61 |
| SmolLM2-360M Q4 MNN GPU | 333 | 299 | 9.3 | 4.87 |
| SmolLM2-360M Q4_0 llama.cpp GPU | 901 | 58 | 9.02 | 6.47 |
| Gemma3-270M F16 llama.cpp CPU | 602 | 484 | 42.8 | 6.08 |
| Gemma3-270M F16 MNN CPU | 1,435 | 755 | 31.1 | 7.11 |
| Gemma3-270M Q8_0 llama.cpp CPU | 634 | 1,013 | 70.4 | 3.68 |
| Gemma3-270M Q8 MNN CPU | 395 | 926 | 46.2 | 4.67 |
| Gemma3-270M Q8 MNN GPU | 430 | 736 | 8.35 | 4.94 |
| Gemma3-270M Q4_0 llama.cpp CPU | 534 | 1,015 | 84.3 | 2.97 |
| Gemma3-270M Q4 MNN CPU | 261 | 898 | 65.3 | 3.32 |
| Gemma3-270M Q4 MNN GPU | 295 | 746 | 8.27 | 4.3 |
| Gemma3-270M Q4_0 llama.cpp GPU | 1,429 | 77.8 | 7.09 | 6.9 |
| SmolLM2-135M F16 llama.cpp CPU | 310 | 448 | 75.5 | 3.69 |
| SmolLM2-135M F16 MNN CPU | 458 | 722 | 66 | 3.64 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 326 | 917 | 116 | 2.24 |
| SmolLM2-135M Q8 MNN CPU | 217 | 867 | 95 | 2.33 |
| SmolLM2-135M Q8 MNN GPU | 253 | 743 | 9.84 | 3.57 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 220 | 919 | 150 | 1.67 |
| SmolLM2-135M Q4 MNN CPU | 152 | 836 | 138 | 1.61 |
| SmolLM2-135M Q4_0 llama.cpp GPU | 681 | 105 | 13.3 | 4.43 |
| SmolLM2-135M Q4 MNN GPU | 186 | 743 | 9.88 | 3.29 |

</details>

<details><summary>Filtered out (47) and cannot run (25)</summary>

- **Peak memory over 5,800 MB (1):** Qwen3.5-4B Q8 MNN GPU (5,968 MB)
- **Prefill under 4.07 tokens/s (6):** SmolLM2-360M Q8_0 llama.cpp GPU (3.76), SmolLM2-360M F16 llama.cpp GPU (2.01), Qwen3-0.6B Q8_0 llama.cpp GPU (2.82), Qwen3-0.6B F16 llama.cpp GPU (1.43), Qwen3-1.7B Q8_0 llama.cpp GPU (0.88), Qwen3-1.7B F16 llama.cpp GPU (0.46)
- **Decode under 7 tokens/s (17):** Gemma3-270M Q8_0 llama.cpp GPU (6.11), Gemma3-270M F16 llama.cpp GPU (6.35), SmolLM2-360M Q8_0 llama.cpp GPU (6.17), SmolLM2-360M F16 llama.cpp GPU (6.34), Qwen3-0.6B Q4_0 llama.cpp GPU (3.49), Qwen3-0.6B Q8_0 llama.cpp GPU (4.35), Qwen3-0.6B F16 llama.cpp GPU (4.5), Qwen3-1.7B Q4_0 llama.cpp GPU (2.58), Qwen3-1.7B Q8_0 llama.cpp GPU (3.24), Qwen3-1.7B F16 llama.cpp CPU (6.88), Qwen3-1.7B F16 llama.cpp GPU (3.09), Qwen3.5-2B F16 llama.cpp CPU (6.07), Qwen3-4B Q4_0 llama.cpp GPU (1.66), Qwen3-4B Q4 MNN GPU (6.33), Qwen3-4B Q8 MNN CPU (4.85), Qwen3-4B Q8 MNN GPU (0.71), Qwen3.5-4B Q8 MNN GPU (3.96)
- **Energy over 7.83 J per request (42):** SmolLM2-135M Q8_0 llama.cpp GPU (8.6 J), SmolLM2-135M F16 llama.cpp GPU (13.1 J), Gemma3-270M Q8_0 llama.cpp GPU (11.2 J), Gemma3-270M F16 llama.cpp GPU (15.8 J), SmolLM2-360M Q8_0 llama.cpp GPU (19.1 J), SmolLM2-360M F16 llama.cpp CPU (9.04 J), SmolLM2-360M F16 MNN CPU (8.85 J), Qwen3-0.6B Q4_0 llama.cpp GPU (13.5 J), Qwen3-0.6B Q8_0 llama.cpp CPU (7.98 J), Qwen3-0.6B Q8 MNN CPU (8.62 J), Qwen3-0.6B Q8 MNN GPU (8.14 J), Qwen3-0.6B F16 llama.cpp CPU (14.9 J), Qwen3-0.6B F16 MNN CPU (14.1 J), Qwen3.5-0.8B Q8_0 llama.cpp CPU (10.9 J), Qwen3.5-0.8B Q8 MNN CPU (8.9 J), Qwen3.5-0.8B F16 llama.cpp CPU (18.9 J), Qwen3.5-0.8B F16 MNN CPU (16.4 J), Qwen3-1.7B Q4_0 llama.cpp CPU (13.6 J), Qwen3-1.7B Q4 MNN CPU (13.9 J), Qwen3-1.7B Q4_0 llama.cpp GPU (21.8 J), Qwen3-1.7B Q4 MNN GPU (12.2 J), Qwen3-1.7B Q8_0 llama.cpp CPU (21.4 J), Qwen3-1.7B Q8 MNN CPU (22.2 J), Qwen3-1.7B Q8 MNN GPU (18.4 J), Qwen3-1.7B F16 llama.cpp CPU (39.6 J), Qwen3.5-2B Q4_0 llama.cpp CPU (15.6 J), Qwen3.5-2B Q4 MNN CPU (12.7 J), Qwen3.5-2B Q4 MNN GPU (9.94 J), Qwen3.5-2B Q8_0 llama.cpp CPU (23.7 J), Qwen3.5-2B Q8 MNN CPU (21.3 J), Qwen3.5-2B Q8 MNN GPU (16.9 J), Qwen3.5-2B F16 llama.cpp CPU (43.5 J), Qwen3-4B Q4_0 llama.cpp CPU (29.5 J), Qwen3-4B Q4 MNN CPU (31.5 J), Qwen3-4B Q4_0 llama.cpp GPU (45.5 J), Qwen3-4B Q4 MNN GPU (26.4 J), Qwen3-4B Q8 MNN CPU (51.3 J), Qwen3-4B Q8 MNN GPU (76.6 J), Qwen3.5-4B Q4_0 llama.cpp CPU (33 J), Qwen3.5-4B Q4 MNN CPU (28.4 J), Qwen3.5-4B Q4 MNN GPU (23.4 J), Qwen3.5-4B Q8 MNN GPU (39.4 J)
- **No energy reading (5):** SmolLM2-360M F16 llama.cpp GPU, Qwen3-0.6B Q8_0 llama.cpp GPU, Qwen3-0.6B F16 llama.cpp GPU, Qwen3-1.7B Q8_0 llama.cpp GPU, Qwen3-1.7B F16 llama.cpp GPU
- **Cannot run on this phone (25):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B Q4_0 llama.cpp GPU (not run), Qwen3.5-0.8B Q8_0 llama.cpp GPU (not run), Qwen3.5-0.8B F16 llama.cpp GPU (not run), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN CPU (does not fit in RAM), Qwen3-1.7B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-2B Q4_0 llama.cpp GPU (not run), Qwen3.5-2B Q8_0 llama.cpp GPU (not run), Qwen3.5-2B F16 MNN CPU (does not fit in RAM), Qwen3.5-2B F16 llama.cpp GPU (not run), Qwen3.5-2B F16 MNN GPU (crash/error (exit 139)), Qwen3-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp GPU (crash/error (exit 1)), Qwen3-4B F16 llama.cpp CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 llama.cpp GPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (does not fit in RAM), Qwen3.5-4B Q4_0 llama.cpp GPU (not run), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3.5-4B Q8 MNN CPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp GPU (not run)

</details>

### M16

**Medium · OnePlus 15 · ner_bc5cdr · Reference-manager highlight tags** (feature inside an app): tag the drugs and diseases in a sentence the user highlights in a reference-manager app. 32 prefilled + 45 answer tokens per request (40-token prefix cached); first token ≤ 0.5 s, answer done ≤ 3 s; 20 requests ≤ 0.5% of a charge a day.

Limits: peak memory ≤ 1,024 MB · prefill ≥ 64 tokens/s · decode ≥ 18 tokens/s · energy ≤ 25.3 J per request.

**Pick: Qwen3.5-0.8B Q8, MNN, CPU** (940 MB, 356 / 69.2 tokens/s, 2.5 J). Kept 32 of 104 configurations (31%); 61 filtered out; 11 cannot run on this phone. The Factory's most accurate ner_bc5cdr student (0.8301 span F1, Qwen3.5-0.8B Q4_K_M) fits under these limits.

![M16](figures/scenarios/M16.png)

<details><summary>Kept pool (32), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-0.8B Q8 MNN CPU **(pick)** | 940 | 356 | 69.2 | 2.5 |
| Qwen3.5-0.8B Q4 MNN CPU | 568 | 337 | 80 | 1.77 |
| Qwen3.5-0.8B Q4 MNN GPU | 733 | 1,292 | 75.9 | 1.92 |
| Qwen3-0.6B Q8 MNN GPU | 1,002 | 1,178 | 25.6 | 4.17 |
| Qwen3-0.6B Q4 MNN CPU | 589 | 398 | 79 | 1.83 |
| Qwen3-0.6B Q4_0 llama.cpp CPU | 833 | 309 | 72 | 2.32 |
| Qwen3-0.6B Q4 MNN GPU | 707 | 1,252 | 32 | 2.93 |
| SmolLM2-360M F16 llama.cpp CPU | 779 | 95.5 | 50.3 | 4.02 |
| SmolLM2-360M Q8 MNN CPU | 509 | 524 | 99.6 | 1.48 |
| SmolLM2-360M Q8_0 llama.cpp CPU | 824 | 472 | 98.4 | 1.64 |
| SmolLM2-360M Q8 MNN GPU | 624 | 1,562 | 37 | 2.94 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 509 | 456 | 125 | 1.21 |
| SmolLM2-360M Q4 MNN CPU | 340 | 488 | 115 | 1.13 |
| SmolLM2-360M Q4_0 llama.cpp GPU | 1,009 | 1,830 | 85.6 | 2.04 |
| SmolLM2-360M Q4 MNN GPU | 444 | 1,653 | 39.3 | 2.51 |
| Gemma3-270M F16 llama.cpp CPU | 602 | 282 | 81.8 | 2.28 |
| Gemma3-270M Q8_0 llama.cpp CPU | 634 | 1,105 | 169 | 0.991 |
| Gemma3-270M Q8 MNN CPU | 694 | 1,329 | 101 | 1.27 |
| Gemma3-270M Q8 MNN GPU | 524 | 3,614 | 23.8 | 2.35 |
| Gemma3-270M Q4_0 llama.cpp CPU | 535 | 1,090 | 186 | 0.765 |
| Gemma3-270M Q4 MNN CPU | 285 | 1,278 | 116 | 0.924 |
| Gemma3-270M Q4 MNN GPU | 391 | 3,889 | 27.4 | 2.03 |
| SmolLM2-135M F16 MNN CPU | 352 | 845 | 127 | 0.853 |
| SmolLM2-135M F16 llama.cpp CPU | 309 | 260 | 119 | 1.48 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 326 | 1,045 | 226 | 0.624 |
| SmolLM2-135M Q8 MNN CPU | 238 | 1,087 | 185 | 0.781 |
| SmolLM2-135M Q8_0 llama.cpp GPU | 846 | 1,896 | 99.3 | 1.59 |
| SmolLM2-135M Q8 MNN GPU | 342 | 3,626 | 40 | 1.72 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 220 | 1,032 | 261 | 0.58 |
| SmolLM2-135M Q4 MNN CPU | 170 | 1,027 | 206 | 0.484 |
| SmolLM2-135M Q4_0 llama.cpp GPU | 791 | 3,634 | 93.2 | 1.48 |
| SmolLM2-135M Q4 MNN GPU | 274 | 3,666 | 42.2 | 1.62 |

</details>

<details><summary>Filtered out (61) and cannot run (11)</summary>

- **Peak memory over 1,024 MB (61):** SmolLM2-135M F16 llama.cpp GPU (1,265 MB), Gemma3-270M Q4_0 llama.cpp GPU (1,538 MB), Gemma3-270M Q8_0 llama.cpp GPU (1,591 MB), Gemma3-270M F16 MNN CPU (1,528 MB), Gemma3-270M F16 llama.cpp GPU (2,534 MB), SmolLM2-360M Q8_0 llama.cpp GPU (1,326 MB), SmolLM2-360M F16 MNN CPU (1,035 MB), SmolLM2-360M F16 llama.cpp GPU (2,225 MB), Qwen3-0.6B Q4_0 llama.cpp GPU (1,552 MB), Qwen3-0.6B Q8_0 llama.cpp CPU (1,291 MB), Qwen3-0.6B Q8 MNN CPU (1,029 MB), Qwen3-0.6B Q8_0 llama.cpp GPU (2,017 MB), Qwen3-0.6B F16 llama.cpp CPU (1,626 MB), Qwen3-0.6B F16 MNN CPU (2,081 MB), Qwen3-0.6B F16 llama.cpp GPU (4,464 MB), Qwen3.5-0.8B Q4_0 llama.cpp CPU (1,115 MB), Qwen3.5-0.8B Q4_0 llama.cpp GPU (1,883 MB), Qwen3.5-0.8B Q8_0 llama.cpp CPU (1,735 MB), Qwen3.5-0.8B Q8_0 llama.cpp GPU (2,273 MB), Qwen3.5-0.8B Q8 MNN GPU (1,108 MB), Qwen3.5-0.8B F16 llama.cpp CPU (1,641 MB), Qwen3.5-0.8B F16 MNN CPU (3,068 MB), Qwen3.5-0.8B F16 llama.cpp GPU (4,685 MB), Qwen3-1.7B Q4_0 llama.cpp CPU (2,140 MB), Qwen3-1.7B Q4 MNN CPU (1,286 MB), Qwen3-1.7B Q4_0 llama.cpp GPU (3,113 MB), Qwen3-1.7B Q4 MNN GPU (1,443 MB), Qwen3-1.7B Q8_0 llama.cpp CPU (3,520 MB), Qwen3-1.7B Q8 MNN CPU (2,716 MB), Qwen3-1.7B Q8_0 llama.cpp GPU (5,169 MB), Qwen3-1.7B Q8 MNN GPU (2,479 MB), Qwen3-1.7B F16 llama.cpp CPU (4,115 MB), Qwen3-1.7B F16 MNN CPU (5,220 MB), Qwen3-1.7B F16 llama.cpp GPU (11,362 MB), Qwen3.5-2B Q4_0 llama.cpp CPU (2,523 MB), Qwen3.5-2B Q4 MNN CPU (1,512 MB), Qwen3.5-2B Q4_0 llama.cpp GPU (2,980 MB), Qwen3.5-2B Q4 MNN GPU (1,470 MB), Qwen3.5-2B Q8_0 llama.cpp CPU (4,142 MB), Qwen3.5-2B Q8 MNN CPU (2,206 MB), Qwen3.5-2B Q8_0 llama.cpp GPU (4,157 MB), Qwen3.5-2B Q8 MNN GPU (2,810 MB), Qwen3.5-2B F16 llama.cpp CPU (3,907 MB), Qwen3.5-2B F16 MNN CPU (6,475 MB), Qwen3.5-2B F16 llama.cpp GPU (10,039 MB), Qwen3-4B Q4_0 llama.cpp CPU (4,561 MB), Qwen3-4B Q4 MNN CPU (2,772 MB), Qwen3-4B Q4_0 llama.cpp GPU (5,647 MB), Qwen3-4B Q4 MNN GPU (2,964 MB), Qwen3-4B Q8_0 llama.cpp CPU (8,715 MB), Qwen3-4B Q8_0 llama.cpp GPU (9,544 MB), Qwen3-4B Q8 MNN GPU (4,975 MB), Qwen3-4B F16 llama.cpp CPU (8,212 MB), Qwen3-4B F16 llama.cpp GPU (18,196 MB), Qwen3.5-4B Q4_0 llama.cpp CPU (5,263 MB), Qwen3.5-4B Q4 MNN CPU (2,609 MB), Qwen3.5-4B Q4_0 llama.cpp GPU (4,633 MB), Qwen3.5-4B Q4 MNN GPU (3,040 MB), Qwen3.5-4B Q8 MNN CPU (5,355 MB), Qwen3.5-4B Q8_0 llama.cpp GPU (6,406 MB), Qwen3.5-4B Q8 MNN GPU (5,586 MB)
- **Prefill under 64 tokens/s (10):** Qwen3.5-0.8B F16 llama.cpp CPU (61), Qwen3-1.7B F16 llama.cpp CPU (15.9), Qwen3.5-2B F16 llama.cpp CPU (23.5), Qwen3-4B Q4_0 llama.cpp CPU (56.4), Qwen3-4B Q4 MNN CPU (41), Qwen3-4B Q8_0 llama.cpp CPU (58.8), Qwen3-4B Q8_0 llama.cpp GPU (63.7), Qwen3-4B F16 llama.cpp CPU (8.93), Qwen3.5-4B Q4_0 llama.cpp CPU (59.8), Qwen3.5-4B Q4 MNN CPU (62.5)
- **Decode under 18 tokens/s (20):** Qwen3-1.7B F16 llama.cpp CPU (15.9), Qwen3-1.7B F16 MNN CPU (13.6), Qwen3-1.7B F16 llama.cpp GPU (17.1), Qwen3.5-2B F16 llama.cpp CPU (14.7), Qwen3.5-2B F16 MNN CPU (14.1), Qwen3.5-2B F16 llama.cpp GPU (16.4), Qwen3-4B Q4_0 llama.cpp CPU (16.3), Qwen3-4B Q4 MNN CPU (16.8), Qwen3-4B Q4_0 llama.cpp GPU (16.7), Qwen3-4B Q8_0 llama.cpp CPU (13.8), Qwen3-4B Q8_0 llama.cpp GPU (12.7), Qwen3-4B Q8 MNN GPU (12.6), Qwen3-4B F16 llama.cpp CPU (6.87), Qwen3-4B F16 llama.cpp GPU (7.42), Qwen3.5-4B Q4_0 llama.cpp CPU (15.9), Qwen3.5-4B Q4 MNN CPU (16.9), Qwen3.5-4B Q4_0 llama.cpp GPU (14.5), Qwen3.5-4B Q8 MNN CPU (14.2), Qwen3.5-4B Q8_0 llama.cpp GPU (12.6), Qwen3.5-4B Q8 MNN GPU (13.4)
- **Energy over 25.3 J per request (2):** Qwen3-4B F16 llama.cpp CPU (45.2 J), Qwen3-4B F16 llama.cpp GPU (31.3 J)
- **Cannot run on this phone (11):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-2B F16 MNN GPU (crash/error (exit 139)), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM)

</details>

### M17

**Medium · Galaxy S23 · dialogsum · Meeting-notes app** (dedicated app): summarize a short recorded conversation (from its transcript) in a notes app. 175 prefilled + 40 answer tokens per request (30-token prefix cached); first token ≤ 1 s, then ≥ 5 tokens/s; 5 requests ≤ 0.5% of a charge a day.

Limits: peak memory ≤ 2,800 MB · prefill ≥ 175 tokens/s · decode ≥ 5 tokens/s · energy ≤ 54 J per request.

**Pick: Qwen3.5-2B Q4, MNN, GPU** (1,458 MB, 252 / 28 tokens/s, 11.8 J). Kept 39 of 104 configurations (38%); 43 filtered out; 22 cannot run on this phone. The Factory's most accurate dialogsum student (0.4817 ROUGE-L, Qwen3-4B-Instruct-2507 Q8_0) **does not fit** under these limits.

![M17](figures/scenarios/M17.png)

<details><summary>Kept pool (39), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-2B Q4 MNN GPU **(pick)** | 1,458 | 252 | 28 | 11.8 |
| Qwen3-1.7B Q8 MNN GPU | 2,309 | 211 | 7.99 | 22.2 |
| Qwen3-1.7B Q4 MNN GPU | 1,443 | 219 | 8.52 | 16.4 |
| Qwen3.5-0.8B Q8 MNN CPU | 1,345 | 274 | 47 | 11.9 |
| Qwen3.5-0.8B Q8_0 llama.cpp CPU | 1,734 | 260 | 41.2 | 13.5 |
| Qwen3.5-0.8B Q8 MNN GPU | 1,083 | 379 | 35.1 | 9.06 |
| Qwen3.5-0.8B Q4 MNN CPU | 691 | 273 | 73.6 | 8.84 |
| Qwen3.5-0.8B Q4 MNN GPU | 712 | 454 | 46.1 | 5.67 |
| Qwen3-0.6B F16 MNN CPU | 1,721 | 240 | 26.5 | 17.6 |
| Qwen3-0.6B Q8 MNN CPU | 856 | 368 | 49.8 | 10.4 |
| Qwen3-0.6B Q8_0 llama.cpp CPU | 1,390 | 216 | 47.1 | 12.6 |
| Qwen3-0.6B Q8 MNN GPU | 1,005 | 540 | 8.45 | 9.57 |
| Qwen3-0.6B Q4 MNN CPU | 548 | 371 | 72.7 | 7.96 |
| Qwen3-0.6B Q4_0 llama.cpp CPU | 832 | 232 | 49.8 | 11.3 |
| Qwen3-0.6B Q4 MNN GPU | 696 | 559 | 9.74 | 8.09 |
| SmolLM2-360M F16 MNN CPU | 826 | 405 | 40.8 | 10.8 |
| SmolLM2-360M Q8 MNN CPU | 499 | 553 | 79.9 | 6.6 |
| SmolLM2-360M Q8_0 llama.cpp CPU | 824 | 348 | 75.2 | 8.17 |
| SmolLM2-360M Q8 MNN GPU | 614 | 735 | 8.56 | 7.71 |
| SmolLM2-360M Q4 MNN CPU | 323 | 554 | 115 | 5.2 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 508 | 366 | 95.2 | 6.62 |
| SmolLM2-360M Q4_0 llama.cpp GPU | 961 | 219 | 49.5 | 7.36 |
| SmolLM2-360M Q4 MNN GPU | 433 | 763 | 9.09 | 6.67 |
| Gemma3-270M F16 MNN CPU | 1,487 | 1,082 | 56.2 | 7.25 |
| Gemma3-270M Q8_0 llama.cpp CPU | 634 | 790 | 118 | 4.82 |
| Gemma3-270M Q8 MNN CPU | 567 | 1,465 | 82.2 | 5.14 |
| Gemma3-270M Q8 MNN GPU | 515 | 1,589 | 8.89 | 6.06 |
| Gemma3-270M Q4_0 llama.cpp CPU | 534 | 799 | 133 | 4.24 |
| Gemma3-270M Q4 MNN CPU | 273 | 1,511 | 108 | 4.05 |
| Gemma3-270M Q4_0 llama.cpp GPU | 1,498 | 361 | 33.3 | 5.47 |
| Gemma3-270M Q4 MNN GPU | 379 | 1,622 | 8.98 | 5.05 |
| SmolLM2-135M F16 MNN CPU | 340 | 976 | 112 | 4.15 |
| SmolLM2-135M Q8 MNN CPU | 230 | 1,509 | 175 | 2.91 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 326 | 786 | 169 | 3.52 |
| SmolLM2-135M Q8 MNN GPU | 329 | 1,753 | 9.09 | 5.04 |
| SmolLM2-135M Q4 MNN CPU | 162 | 1,518 | 224 | 2.42 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 220 | 793 | 204 | 3.08 |
| SmolLM2-135M Q4_0 llama.cpp GPU | 747 | 410 | 39.6 | 4.32 |
| SmolLM2-135M Q4 MNN GPU | 259 | 1,725 | 9.13 | 4.45 |

</details>

<details><summary>Filtered out (43) and cannot run (22)</summary>

- **Peak memory over 2,800 MB (18):** Qwen3-0.6B F16 llama.cpp GPU (3,602 MB), Qwen3.5-0.8B F16 MNN CPU (3,135 MB), Qwen3.5-0.8B F16 llama.cpp GPU (5,376 MB), Qwen3-1.7B Q4_0 llama.cpp GPU (3,069 MB), Qwen3-1.7B Q8_0 llama.cpp CPU (3,787 MB), Qwen3-1.7B Q8_0 llama.cpp GPU (4,429 MB), Qwen3-1.7B F16 llama.cpp CPU (4,196 MB), Qwen3-1.7B F16 llama.cpp GPU (7,795 MB), Qwen3.5-2B Q8_0 llama.cpp CPU (4,141 MB), Qwen3.5-2B Q8_0 llama.cpp GPU (3,650 MB), Qwen3.5-2B Q8 MNN GPU (3,315 MB), Qwen3.5-2B F16 llama.cpp CPU (3,907 MB), Qwen3-4B Q4_0 llama.cpp CPU (4,513 MB), Qwen3-4B Q4_0 llama.cpp GPU (5,400 MB), Qwen3-4B Q4 MNN GPU (2,966 MB), Qwen3.5-4B Q4_0 llama.cpp CPU (4,893 MB), Qwen3.5-4B Q4_0 llama.cpp GPU (3,775 MB), Qwen3.5-4B Q4 MNN GPU (3,033 MB)
- **Prefill under 175 tokens/s (40):** SmolLM2-135M Q8_0 llama.cpp GPU (25.8), SmolLM2-135M F16 llama.cpp CPU (120), SmolLM2-135M F16 llama.cpp GPU (23.3), Gemma3-270M Q8_0 llama.cpp GPU (26.8), Gemma3-270M F16 llama.cpp CPU (127), Gemma3-270M F16 llama.cpp GPU (24.4), SmolLM2-360M Q8_0 llama.cpp GPU (8.9), SmolLM2-360M F16 llama.cpp CPU (42.1), SmolLM2-360M F16 llama.cpp GPU (7.69), Qwen3-0.6B Q4_0 llama.cpp GPU (133), Qwen3-0.6B Q8_0 llama.cpp GPU (6.29), Qwen3-0.6B F16 llama.cpp CPU (29.6), Qwen3-0.6B F16 llama.cpp GPU (5.35), Qwen3.5-0.8B Q4_0 llama.cpp GPU (157), Qwen3.5-0.8B Q8_0 llama.cpp GPU (163), Qwen3.5-0.8B F16 llama.cpp CPU (26.4), Qwen3.5-0.8B F16 llama.cpp GPU (159), Qwen3-1.7B Q4_0 llama.cpp CPU (119), Qwen3-1.7B Q4 MNN CPU (138), Qwen3-1.7B Q4_0 llama.cpp GPU (107), Qwen3-1.7B Q8_0 llama.cpp CPU (106), Qwen3-1.7B Q8 MNN CPU (132), Qwen3-1.7B Q8_0 llama.cpp GPU (2.05), Qwen3-1.7B F16 llama.cpp CPU (9.25), Qwen3-1.7B F16 llama.cpp GPU (1.69), Qwen3.5-2B Q4_0 llama.cpp CPU (132), Qwen3.5-2B Q4 MNN CPU (134), Qwen3.5-2B Q4_0 llama.cpp GPU (109), Qwen3.5-2B Q8_0 llama.cpp CPU (112), Qwen3.5-2B Q8 MNN CPU (128), Qwen3.5-2B Q8_0 llama.cpp GPU (113), Qwen3.5-2B F16 llama.cpp CPU (9.4), Qwen3-4B Q4_0 llama.cpp CPU (44.5), Qwen3-4B Q4 MNN CPU (53.5), Qwen3-4B Q4_0 llama.cpp GPU (40.4), Qwen3-4B Q4 MNN GPU (88.4), Qwen3.5-4B Q4_0 llama.cpp CPU (50.8), Qwen3.5-4B Q4 MNN CPU (49.9), Qwen3.5-4B Q4_0 llama.cpp GPU (47.5), Qwen3.5-4B Q4 MNN GPU (115)
- **Energy over 54 J per request (8):** SmolLM2-360M Q8_0 llama.cpp GPU (71.7 J), SmolLM2-360M F16 llama.cpp GPU (84.7 J), Qwen3-0.6B Q8_0 llama.cpp GPU (102 J), Qwen3-0.6B F16 llama.cpp GPU (127 J), Qwen3-1.7B Q8_0 llama.cpp GPU (270 J), Qwen3-1.7B F16 llama.cpp CPU (139 J), Qwen3-1.7B F16 llama.cpp GPU (405 J), Qwen3.5-2B F16 llama.cpp CPU (133 J)
- **No energy reading (1):** Qwen3.5-0.8B Q4_0 llama.cpp CPU
- **Cannot run on this phone (22):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN CPU (does not fit in RAM), Qwen3-1.7B F16 MNN GPU (does not fit in RAM), Qwen3.5-2B F16 MNN CPU (does not fit in RAM), Qwen3.5-2B F16 llama.cpp GPU (crash/error (exit 1)), Qwen3.5-2B F16 MNN GPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp GPU (does not fit in RAM), Qwen3-4B Q8 MNN GPU (does not fit in RAM), Qwen3-4B F16 llama.cpp CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 llama.cpp GPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3.5-4B Q8 MNN CPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp GPU (does not fit in RAM), Qwen3.5-4B Q8 MNN GPU (does not fit in RAM)

</details>

### M18

**Medium · OnePlus 8 Pro · topv2 · Reminders and weather app** (dedicated app): an assistant app for reminders and weather that parses requests on the device. 17 prefilled + 40 answer tokens per request (876-token prefix cached); first token ≤ 1 s, answer done ≤ 5 s; 20 requests ≤ 1% of a charge a day.

Limits: peak memory ≤ 4,600 MB · prefill ≥ 17 tokens/s · decode ≥ 10 tokens/s · energy ≤ 31.3 J per request.

**Pick: Qwen3.5-2B Q8, MNN, CPU** (2,979 MB, 81.6 / 11.2 tokens/s, 23.8 J). Kept 42 of 104 configurations (40%); 37 filtered out; 25 cannot run on this phone. The Factory's most accurate topv2 student (0.5990 exact match, Qwen3-4B-Instruct-2507 Q8_0) **does not fit** under these limits.

![M18](figures/scenarios/M18.png)

<details><summary>Kept pool (42), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-2B Q8 MNN CPU **(pick)** | 2,979 | 81.6 | 11.2 | 23.8 |
| Qwen3.5-2B Q8_0 llama.cpp CPU | 4,146 | 94 | 10.6 | 26.5 |
| Qwen3.5-2B Q4 MNN CPU | 1,223 | 77.9 | 20.7 | 14 |
| Qwen3.5-2B Q4_0 llama.cpp CPU | 2,528 | 98.8 | 17.4 | 17.3 |
| Qwen3.5-2B Q4 MNN GPU | 1,264 | 102 | 14.2 | 11.2 |
| Qwen3-1.7B Q8_0 llama.cpp CPU | 3,724 | 96.8 | 12 | 23.8 |
| Qwen3-1.7B Q8 MNN CPU | 2,462 | 83.2 | 10.9 | 24.8 |
| Qwen3-1.7B Q4_0 llama.cpp CPU | 2,186 | 99.3 | 21.1 | 15.1 |
| Qwen3-1.7B Q4 MNN CPU | 1,316 | 81.8 | 19.1 | 15.3 |
| Qwen3.5-0.8B F16 MNN CPU | 2,911 | 153 | 14.4 | 18.4 |
| Qwen3.5-0.8B F16 llama.cpp CPU | 1,647 | 80.2 | 14.2 | 20.9 |
| Qwen3.5-0.8B Q8 MNN CPU | 931 | 182 | 26 | 9.93 |
| Qwen3.5-0.8B Q8_0 llama.cpp CPU | 1,740 | 204 | 23.1 | 12.2 |
| Qwen3.5-0.8B Q8 MNN GPU | 963 | 182 | 17.9 | 8.18 |
| Qwen3.5-0.8B Q4 MNN CPU | 555 | 167 | 45.9 | 5.93 |
| Qwen3.5-0.8B Q4_0 llama.cpp CPU | 1,119 | 207 | 34.8 | 8.71 |
| Qwen3.5-0.8B Q4 MNN GPU | 588 | 207 | 24.1 | 4.92 |
| Qwen3-0.6B F16 llama.cpp CPU | 1,672 | 99.5 | 18.3 | 16.5 |
| Qwen3-0.6B F16 MNN CPU | 1,857 | 168 | 16.5 | 15.9 |
| Qwen3-0.6B Q8_0 llama.cpp CPU | 1,486 | 259 | 30.3 | 8.91 |
| Qwen3-0.6B Q8 MNN CPU | 1,008 | 239 | 27.8 | 9.65 |
| Qwen3-0.6B Q4_0 llama.cpp CPU | 879 | 261 | 48.2 | 6.64 |
| Qwen3-0.6B Q4 MNN CPU | 583 | 227 | 42.8 | 6.16 |
| SmolLM2-360M F16 llama.cpp CPU | 796 | 161 | 30.3 | 9.92 |
| SmolLM2-360M F16 MNN CPU | 820 | 280 | 25.9 | 9.93 |
| SmolLM2-360M Q8_0 llama.cpp CPU | 841 | 377 | 51.2 | 5.6 |
| SmolLM2-360M Q8 MNN CPU | 508 | 342 | 44.6 | 5.99 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 525 | 379 | 71.7 | 4.04 |
| SmolLM2-360M Q4 MNN CPU | 329 | 326 | 67.6 | 4 |
| Gemma3-270M F16 llama.cpp CPU | 603 | 484 | 42.8 | 6.8 |
| Gemma3-270M F16 MNN CPU | 1,436 | 755 | 31.1 | 8.06 |
| Gemma3-270M Q8_0 llama.cpp CPU | 636 | 1,013 | 70.4 | 4.16 |
| Gemma3-270M Q8 MNN CPU | 396 | 926 | 46.2 | 5.29 |
| Gemma3-270M Q4_0 llama.cpp CPU | 535 | 1,015 | 84.3 | 3.34 |
| Gemma3-270M Q4 MNN CPU | 262 | 898 | 65.3 | 3.74 |
| SmolLM2-135M F16 llama.cpp CPU | 319 | 448 | 75.5 | 4.07 |
| SmolLM2-135M F16 MNN CPU | 467 | 722 | 66 | 4.1 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 336 | 917 | 116 | 2.51 |
| SmolLM2-135M Q8 MNN CPU | 226 | 867 | 95 | 2.61 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 229 | 919 | 150 | 1.86 |
| SmolLM2-135M Q4 MNN CPU | 162 | 836 | 138 | 1.79 |
| SmolLM2-135M Q4_0 llama.cpp GPU | 690 | 105 | 13.3 | 4.93 |

</details>

<details><summary>Filtered out (37) and cannot run (25)</summary>

- **Peak memory over 4,600 MB (6):** Qwen3-1.7B F16 llama.cpp GPU (4,954 MB), Qwen3-4B Q4_0 llama.cpp CPU (4,619 MB), Qwen3-4B Q4_0 llama.cpp GPU (5,276 MB), Qwen3-4B Q8 MNN CPU (5,125 MB), Qwen3.5-4B Q4_0 llama.cpp CPU (5,277 MB), Qwen3.5-4B Q8 MNN GPU (5,981 MB)
- **Prefill under 17 tokens/s (11):** SmolLM2-135M Q8_0 llama.cpp GPU (11.4), SmolLM2-135M F16 llama.cpp GPU (5.44), Gemma3-270M Q8_0 llama.cpp GPU (11), Gemma3-270M F16 llama.cpp GPU (6.2), SmolLM2-360M Q8_0 llama.cpp GPU (3.76), SmolLM2-360M F16 llama.cpp GPU (2.01), Qwen3-0.6B Q8_0 llama.cpp GPU (2.82), Qwen3-0.6B F16 llama.cpp GPU (1.43), Qwen3-1.7B Q8_0 llama.cpp GPU (0.88), Qwen3-1.7B F16 llama.cpp GPU (0.46), Qwen3-4B Q4_0 llama.cpp GPU (10.9)
- **Decode under 10 tokens/s (37):** SmolLM2-135M Q4 MNN GPU (9.88), SmolLM2-135M Q8_0 llama.cpp GPU (9.26), SmolLM2-135M Q8 MNN GPU (9.84), SmolLM2-135M F16 llama.cpp GPU (9.81), Gemma3-270M Q4_0 llama.cpp GPU (7.09), Gemma3-270M Q4 MNN GPU (8.27), Gemma3-270M Q8_0 llama.cpp GPU (6.11), Gemma3-270M Q8 MNN GPU (8.35), Gemma3-270M F16 llama.cpp GPU (6.35), SmolLM2-360M Q4_0 llama.cpp GPU (9.02), SmolLM2-360M Q4 MNN GPU (9.3), SmolLM2-360M Q8_0 llama.cpp GPU (6.17), SmolLM2-360M Q8 MNN GPU (9.25), SmolLM2-360M F16 llama.cpp GPU (6.34), Qwen3-0.6B Q4_0 llama.cpp GPU (3.49), Qwen3-0.6B Q4 MNN GPU (9.15), Qwen3-0.6B Q8_0 llama.cpp GPU (4.35), Qwen3-0.6B Q8 MNN GPU (8.89), Qwen3-0.6B F16 llama.cpp GPU (4.5), Qwen3-1.7B Q4_0 llama.cpp GPU (2.58), Qwen3-1.7B Q4 MNN GPU (9.06), Qwen3-1.7B Q8_0 llama.cpp GPU (3.24), Qwen3-1.7B Q8 MNN GPU (8.38), Qwen3-1.7B F16 llama.cpp CPU (6.88), Qwen3-1.7B F16 llama.cpp GPU (3.09), Qwen3.5-2B Q8 MNN GPU (9.33), Qwen3.5-2B F16 llama.cpp CPU (6.07), Qwen3-4B Q4_0 llama.cpp CPU (8.93), Qwen3-4B Q4 MNN CPU (8.66), Qwen3-4B Q4_0 llama.cpp GPU (1.66), Qwen3-4B Q4 MNN GPU (6.33), Qwen3-4B Q8 MNN CPU (4.85), Qwen3-4B Q8 MNN GPU (0.71), Qwen3.5-4B Q4_0 llama.cpp CPU (8.01), Qwen3.5-4B Q4 MNN CPU (9.25), Qwen3.5-4B Q4 MNN GPU (7.07), Qwen3.5-4B Q8 MNN GPU (3.96)
- **Energy over 31.3 J per request (9):** Qwen3-1.7B F16 llama.cpp CPU (43.4 J), Qwen3.5-2B F16 llama.cpp CPU (47.9 J), Qwen3-4B Q4_0 llama.cpp CPU (32.6 J), Qwen3-4B Q4 MNN CPU (34.5 J), Qwen3-4B Q4_0 llama.cpp GPU (50.4 J), Qwen3-4B Q8 MNN CPU (57.1 J), Qwen3-4B Q8 MNN GPU (86.7 J), Qwen3.5-4B Q4_0 llama.cpp CPU (36.5 J), Qwen3.5-4B Q8 MNN GPU (44.3 J)
- **No energy reading (5):** SmolLM2-360M F16 llama.cpp GPU, Qwen3-0.6B Q8_0 llama.cpp GPU, Qwen3-0.6B F16 llama.cpp GPU, Qwen3-1.7B Q8_0 llama.cpp GPU, Qwen3-1.7B F16 llama.cpp GPU
- **Cannot run on this phone (25):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B Q4_0 llama.cpp GPU (not run), Qwen3.5-0.8B Q8_0 llama.cpp GPU (not run), Qwen3.5-0.8B F16 llama.cpp GPU (not run), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN CPU (does not fit in RAM), Qwen3-1.7B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-2B Q4_0 llama.cpp GPU (not run), Qwen3.5-2B Q8_0 llama.cpp GPU (not run), Qwen3.5-2B F16 MNN CPU (does not fit in RAM), Qwen3.5-2B F16 llama.cpp GPU (not run), Qwen3.5-2B F16 MNN GPU (crash/error (exit 139)), Qwen3-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp GPU (crash/error (exit 1)), Qwen3-4B F16 llama.cpp CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 llama.cpp GPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (does not fit in RAM), Qwen3.5-4B Q4_0 llama.cpp GPU (not run), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3.5-4B Q8 MNN CPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp GPU (not run)

</details>

### M19

**Medium · OnePlus 15 · multiconer · Read-later entity tags** (dedicated app): tag people, places and products in a saved article, sentence by sentence. 22 prefilled + 35 answer tokens per request (153-token prefix cached); first token ≤ 1 s, answer done ≤ 5 s; 200 requests ≤ 1% of a charge a day.

Limits: peak memory ≤ 6,000 MB · prefill ≥ 22 tokens/s · decode ≥ 9 tokens/s · energy ≤ 5.06 J per request.

**Pick: Qwen3.5-2B Q4, MNN, GPU** (1,470 MB, 669 / 43.2 tokens/s, 3.64 J). Kept 60 of 104 configurations (58%); 33 filtered out; 11 cannot run on this phone. The Factory's most accurate multiconer student (0.6532 micro-F1, Qwen3-4B-Instruct-2507 Q8_0) **does not fit** under these limits.

![M19](figures/scenarios/M19.png)

<details><summary>Kept pool (60), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-2B Q4 MNN GPU **(pick)** | 1,470 | 669 | 43.2 | 3.64 |
| Qwen3.5-2B Q4_0 llama.cpp GPU | 2,980 | 641 | 38.1 | 4.83 |
| Qwen3.5-2B Q4 MNN CPU | 1,512 | 158 | 37.2 | 3.69 |
| Qwen3.5-2B Q4_0 llama.cpp CPU | 2,523 | 150 | 32.7 | 5.05 |
| Qwen3-1.7B Q4 MNN CPU | 1,286 | 103 | 36.8 | 3.42 |
| Qwen3-1.7B Q4_0 llama.cpp CPU | 2,140 | 144 | 34.9 | 4.54 |
| Qwen3-1.7B Q4 MNN GPU | 1,443 | 486 | 25.6 | 4.64 |
| Qwen3.5-0.8B F16 llama.cpp GPU | 4,685 | 847 | 35 | 4.76 |
| Qwen3.5-0.8B F16 MNN CPU | 3,068 | 250 | 34.5 | 3.89 |
| Qwen3.5-0.8B Q8 MNN CPU | 940 | 356 | 69.2 | 1.93 |
| Qwen3.5-0.8B Q8_0 llama.cpp CPU | 1,735 | 316 | 59.6 | 2.54 |
| Qwen3.5-0.8B Q8_0 llama.cpp GPU | 2,273 | 1,041 | 53 | 3.19 |
| Qwen3.5-0.8B Q8 MNN GPU | 1,108 | 982 | 52.6 | 2.7 |
| Qwen3.5-0.8B Q4 MNN CPU | 568 | 337 | 80 | 1.36 |
| Qwen3.5-0.8B Q4 MNN GPU | 733 | 1,292 | 75.9 | 1.49 |
| Qwen3.5-0.8B Q4_0 llama.cpp GPU | 1,883 | 1,120 | 61.4 | 2.17 |
| Qwen3.5-0.8B Q4_0 llama.cpp CPU | 1,115 | 307 | 60.1 | 2.26 |
| Qwen3-0.6B F16 llama.cpp GPU | 4,464 | 627 | 41.2 | 3.89 |
| Qwen3-0.6B F16 MNN CPU | 2,081 | 184 | 37.3 | 3.56 |
| Qwen3-0.6B Q8_0 llama.cpp CPU | 1,291 | 315 | 67.8 | 2.11 |
| Qwen3-0.6B Q8 MNN CPU | 1,029 | 424 | 66.4 | 1.94 |
| Qwen3-0.6B Q8_0 llama.cpp GPU | 2,017 | 472 | 57.6 | 2.66 |
| Qwen3-0.6B Q8 MNN GPU | 1,002 | 1,178 | 25.6 | 3.23 |
| Qwen3-0.6B Q4 MNN CPU | 589 | 398 | 79 | 1.41 |
| Qwen3-0.6B Q4_0 llama.cpp CPU | 833 | 309 | 72 | 1.79 |
| Qwen3-0.6B Q4_0 llama.cpp GPU | 1,552 | 1,680 | 61.7 | 2.49 |
| Qwen3-0.6B Q4 MNN GPU | 707 | 1,252 | 32 | 2.27 |
| SmolLM2-360M F16 llama.cpp GPU | 2,225 | 901 | 59 | 2.6 |
| SmolLM2-360M F16 MNN CPU | 1,035 | 326 | 58.4 | 2.2 |
| SmolLM2-360M F16 llama.cpp CPU | 779 | 95.5 | 50.3 | 3.05 |
| SmolLM2-360M Q8 MNN CPU | 509 | 524 | 99.6 | 1.14 |
| SmolLM2-360M Q8_0 llama.cpp CPU | 824 | 472 | 98.4 | 1.26 |
| SmolLM2-360M Q8_0 llama.cpp GPU | 1,326 | 679 | 79.6 | 1.92 |
| SmolLM2-360M Q8 MNN GPU | 624 | 1,562 | 37 | 2.28 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 509 | 456 | 125 | 0.933 |
| SmolLM2-360M Q4 MNN CPU | 340 | 488 | 115 | 0.869 |
| SmolLM2-360M Q4_0 llama.cpp GPU | 1,009 | 1,830 | 85.6 | 1.58 |
| SmolLM2-360M Q4 MNN GPU | 444 | 1,653 | 39.3 | 1.94 |
| Gemma3-270M F16 llama.cpp CPU | 602 | 282 | 81.8 | 1.75 |
| Gemma3-270M F16 MNN CPU | 1,528 | 861 | 67.9 | 1.55 |
| Gemma3-270M F16 llama.cpp GPU | 2,534 | 1,888 | 55.8 | 1.9 |
| Gemma3-270M Q8_0 llama.cpp CPU | 634 | 1,105 | 169 | 0.765 |
| Gemma3-270M Q8 MNN CPU | 694 | 1,329 | 101 | 0.986 |
| Gemma3-270M Q8_0 llama.cpp GPU | 1,591 | 1,551 | 84.6 | 1.37 |
| Gemma3-270M Q8 MNN GPU | 524 | 3,614 | 23.8 | 1.82 |
| Gemma3-270M Q4_0 llama.cpp CPU | 535 | 1,090 | 186 | 0.59 |
| Gemma3-270M Q4 MNN CPU | 285 | 1,278 | 116 | 0.715 |
| Gemma3-270M Q4_0 llama.cpp GPU | 1,538 | 2,875 | 73.2 | 1.27 |
| Gemma3-270M Q4 MNN GPU | 391 | 3,889 | 27.4 | 1.57 |
| SmolLM2-135M F16 MNN CPU | 352 | 845 | 127 | 0.658 |
| SmolLM2-135M F16 llama.cpp CPU | 309 | 260 | 119 | 1.13 |
| SmolLM2-135M F16 llama.cpp GPU | 1,265 | 2,430 | 97.5 | 1.13 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 326 | 1,045 | 226 | 0.482 |
| SmolLM2-135M Q8 MNN CPU | 238 | 1,087 | 185 | 0.603 |
| SmolLM2-135M Q8_0 llama.cpp GPU | 846 | 1,896 | 99.3 | 1.23 |
| SmolLM2-135M Q8 MNN GPU | 342 | 3,626 | 40 | 1.33 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 220 | 1,032 | 261 | 0.448 |
| SmolLM2-135M Q4 MNN CPU | 170 | 1,027 | 206 | 0.373 |
| SmolLM2-135M Q4_0 llama.cpp GPU | 791 | 3,634 | 93.2 | 1.14 |
| SmolLM2-135M Q4 MNN GPU | 274 | 3,666 | 42.2 | 1.26 |

</details>

<details><summary>Filtered out (33) and cannot run (11)</summary>

- **Peak memory over 6,000 MB (8):** Qwen3-1.7B F16 llama.cpp GPU (11,362 MB), Qwen3.5-2B F16 MNN CPU (6,475 MB), Qwen3.5-2B F16 llama.cpp GPU (10,039 MB), Qwen3-4B Q8_0 llama.cpp CPU (8,715 MB), Qwen3-4B Q8_0 llama.cpp GPU (9,544 MB), Qwen3-4B F16 llama.cpp CPU (8,212 MB), Qwen3-4B F16 llama.cpp GPU (18,196 MB), Qwen3.5-4B Q8_0 llama.cpp GPU (6,406 MB)
- **Prefill under 22 tokens/s (2):** Qwen3-1.7B F16 llama.cpp CPU (15.9), Qwen3-4B F16 llama.cpp CPU (8.93)
- **Decode under 9 tokens/s (2):** Qwen3-4B F16 llama.cpp CPU (6.87), Qwen3-4B F16 llama.cpp GPU (7.42)
- **Energy over 5.06 J per request (33):** Qwen3-0.6B F16 llama.cpp CPU (5.15 J), Qwen3.5-0.8B F16 llama.cpp CPU (6.09 J), Qwen3-1.7B Q4_0 llama.cpp GPU (5.37 J), Qwen3-1.7B Q8_0 llama.cpp CPU (5.3 J), Qwen3-1.7B Q8 MNN CPU (5.64 J), Qwen3-1.7B Q8_0 llama.cpp GPU (6.99 J), Qwen3-1.7B Q8 MNN GPU (6.89 J), Qwen3-1.7B F16 llama.cpp CPU (14.5 J), Qwen3-1.7B F16 MNN CPU (9.52 J), Qwen3-1.7B F16 llama.cpp GPU (10.3 J), Qwen3.5-2B Q8_0 llama.cpp CPU (5.75 J), Qwen3.5-2B Q8 MNN CPU (5.37 J), Qwen3.5-2B Q8_0 llama.cpp GPU (6.81 J), Qwen3.5-2B Q8 MNN GPU (6.61 J), Qwen3.5-2B F16 llama.cpp CPU (14.7 J), Qwen3.5-2B F16 MNN CPU (10.3 J), Qwen3.5-2B F16 llama.cpp GPU (10.8 J), Qwen3-4B Q4_0 llama.cpp CPU (10.4 J), Qwen3-4B Q4 MNN CPU (8.42 J), Qwen3-4B Q4_0 llama.cpp GPU (11.2 J), Qwen3-4B Q4 MNN GPU (10.5 J), Qwen3-4B Q8_0 llama.cpp CPU (12.7 J), Qwen3-4B Q8_0 llama.cpp GPU (16 J), Qwen3-4B Q8 MNN GPU (16.5 J), Qwen3-4B F16 llama.cpp CPU (34.3 J), Qwen3-4B F16 llama.cpp GPU (24.2 J), Qwen3.5-4B Q4_0 llama.cpp CPU (11.2 J), Qwen3.5-4B Q4 MNN CPU (7.4 J), Qwen3.5-4B Q4_0 llama.cpp GPU (10.4 J), Qwen3.5-4B Q4 MNN GPU (8.42 J), Qwen3.5-4B Q8 MNN CPU (13 J), Qwen3.5-4B Q8_0 llama.cpp GPU (14.8 J), Qwen3.5-4B Q8 MNN GPU (15.3 J)
- **Cannot run on this phone (11):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-2B F16 MNN GPU (crash/error (exit 139)), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM)

</details>

### M20

**Medium · Galaxy S23 · xlam_bfcl · Shortcuts app** (dedicated app): an on-device shortcuts app that turns a typed request into an action call. 35 prefilled + 35 answer tokens per request (310-token prefix cached); first token ≤ 1 s, answer done ≤ 5 s; 20 requests ≤ 1% of a charge a day.

Limits: peak memory ≤ 2,800 MB · prefill ≥ 35 tokens/s · decode ≥ 9 tokens/s · energy ≤ 27 J per request.

**Pick: Qwen3.5-4B Q4, MNN, CPU** (2,609 MB, 49.9 / 14.6 tokens/s, 24.3 J). Kept 48 of 104 configurations (46%); 34 filtered out; 22 cannot run on this phone. The Factory's most accurate xlam_bfcl student (0.8520 argument match, Qwen3.5-4B Q4_K_M) fits under these limits.

![M20](figures/scenarios/M20.png)

<details><summary>Kept pool (48), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-4B Q4 MNN CPU **(pick)** | 2,609 | 49.9 | 14.6 | 24.3 |
| Qwen3-4B Q4 MNN CPU | 2,782 | 53.5 | 14.1 | 25 |
| Qwen3.5-2B Q8 MNN CPU | 2,685 | 128 | 20.9 | 16.3 |
| Qwen3.5-2B Q4 MNN CPU | 1,236 | 134 | 34.1 | 12 |
| Qwen3.5-2B Q4 MNN GPU | 1,458 | 252 | 28 | 8.47 |
| Qwen3.5-2B Q4_0 llama.cpp CPU | 2,522 | 132 | 21.2 | 14.7 |
| Qwen3.5-2B Q4_0 llama.cpp GPU | 2,247 | 109 | 11.3 | 13.4 |
| Qwen3-1.7B Q8 MNN CPU | 2,397 | 132 | 20.4 | 15.5 |
| Qwen3-1.7B Q4 MNN CPU | 1,290 | 138 | 31.3 | 11.9 |
| Qwen3-1.7B Q4_0 llama.cpp CPU | 2,140 | 119 | 24.4 | 13.2 |
| Qwen3.5-0.8B Q8 MNN CPU | 1,345 | 274 | 47 | 7.68 |
| Qwen3.5-0.8B Q8_0 llama.cpp CPU | 1,734 | 260 | 41.2 | 8.74 |
| Qwen3.5-0.8B Q8 MNN GPU | 1,083 | 379 | 35.1 | 6.71 |
| Qwen3.5-0.8B Q8_0 llama.cpp GPU | 2,164 | 163 | 15.2 | 10.7 |
| Qwen3.5-0.8B Q4 MNN CPU | 691 | 273 | 73.6 | 5.1 |
| Qwen3.5-0.8B Q4 MNN GPU | 712 | 454 | 46.1 | 4.08 |
| Qwen3.5-0.8B Q4_0 llama.cpp GPU | 1,310 | 157 | 13.4 | 9.51 |
| Qwen3-0.6B F16 MNN CPU | 1,721 | 240 | 26.5 | 12.6 |
| Qwen3-0.6B Q8 MNN CPU | 856 | 368 | 49.8 | 6.97 |
| Qwen3-0.6B Q8_0 llama.cpp CPU | 1,390 | 216 | 47.1 | 7.6 |
| Qwen3-0.6B Q4 MNN CPU | 548 | 371 | 72.7 | 5 |
| Qwen3-0.6B Q4_0 llama.cpp CPU | 832 | 232 | 49.8 | 6.69 |
| Qwen3-0.6B Q4_0 llama.cpp GPU | 1,506 | 133 | 14.9 | 7.53 |
| Qwen3-0.6B Q4 MNN GPU | 696 | 559 | 9.74 | 6.14 |
| SmolLM2-360M F16 MNN CPU | 826 | 405 | 40.8 | 7.68 |
| SmolLM2-360M F16 llama.cpp CPU | 779 | 42.1 | 25.9 | 14.6 |
| SmolLM2-360M Q8 MNN CPU | 499 | 553 | 79.9 | 4.35 |
| SmolLM2-360M Q8_0 llama.cpp CPU | 824 | 348 | 75.2 | 4.86 |
| SmolLM2-360M Q4 MNN CPU | 323 | 554 | 115 | 3.17 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 508 | 366 | 95.2 | 3.72 |
| SmolLM2-360M Q4_0 llama.cpp GPU | 961 | 219 | 49.5 | 4.42 |
| SmolLM2-360M Q4 MNN GPU | 433 | 763 | 9.09 | 5.22 |
| Gemma3-270M F16 MNN CPU | 1,487 | 1,082 | 56.2 | 5.64 |
| Gemma3-270M F16 llama.cpp CPU | 601 | 127 | 38.4 | 8.43 |
| Gemma3-270M Q8_0 llama.cpp CPU | 634 | 790 | 118 | 3.15 |
| Gemma3-270M Q8 MNN CPU | 567 | 1,465 | 82.2 | 3.93 |
| Gemma3-270M Q4_0 llama.cpp CPU | 534 | 799 | 133 | 2.74 |
| Gemma3-270M Q4 MNN CPU | 273 | 1,511 | 108 | 3 |
| Gemma3-270M Q4_0 llama.cpp GPU | 1,498 | 361 | 33.3 | 3.61 |
| SmolLM2-135M F16 MNN CPU | 340 | 976 | 112 | 2.89 |
| SmolLM2-135M F16 llama.cpp CPU | 309 | 120 | 68.5 | 5.67 |
| SmolLM2-135M Q8 MNN CPU | 230 | 1,509 | 175 | 1.96 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 326 | 786 | 169 | 2.11 |
| SmolLM2-135M Q8 MNN GPU | 329 | 1,753 | 9.09 | 4.19 |
| SmolLM2-135M Q4 MNN CPU | 162 | 1,518 | 224 | 1.56 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 220 | 793 | 204 | 1.76 |
| SmolLM2-135M Q4_0 llama.cpp GPU | 747 | 410 | 39.6 | 2.79 |
| SmolLM2-135M Q4 MNN GPU | 259 | 1,725 | 9.13 | 3.69 |

</details>

<details><summary>Filtered out (34) and cannot run (22)</summary>

- **Peak memory over 2,800 MB (18):** Qwen3-0.6B F16 llama.cpp GPU (3,602 MB), Qwen3.5-0.8B F16 MNN CPU (3,135 MB), Qwen3.5-0.8B F16 llama.cpp GPU (5,376 MB), Qwen3-1.7B Q4_0 llama.cpp GPU (3,069 MB), Qwen3-1.7B Q8_0 llama.cpp CPU (3,787 MB), Qwen3-1.7B Q8_0 llama.cpp GPU (4,429 MB), Qwen3-1.7B F16 llama.cpp CPU (4,196 MB), Qwen3-1.7B F16 llama.cpp GPU (7,795 MB), Qwen3.5-2B Q8_0 llama.cpp CPU (4,141 MB), Qwen3.5-2B Q8_0 llama.cpp GPU (3,650 MB), Qwen3.5-2B Q8 MNN GPU (3,315 MB), Qwen3.5-2B F16 llama.cpp CPU (3,907 MB), Qwen3-4B Q4_0 llama.cpp CPU (4,513 MB), Qwen3-4B Q4_0 llama.cpp GPU (5,400 MB), Qwen3-4B Q4 MNN GPU (2,966 MB), Qwen3.5-4B Q4_0 llama.cpp CPU (4,893 MB), Qwen3.5-4B Q4_0 llama.cpp GPU (3,775 MB), Qwen3.5-4B Q4 MNN GPU (3,033 MB)
- **Prefill under 35 tokens/s (14):** SmolLM2-135M Q8_0 llama.cpp GPU (25.8), SmolLM2-135M F16 llama.cpp GPU (23.3), Gemma3-270M Q8_0 llama.cpp GPU (26.8), Gemma3-270M F16 llama.cpp GPU (24.4), SmolLM2-360M Q8_0 llama.cpp GPU (8.9), SmolLM2-360M F16 llama.cpp GPU (7.69), Qwen3-0.6B Q8_0 llama.cpp GPU (6.29), Qwen3-0.6B F16 llama.cpp CPU (29.6), Qwen3-0.6B F16 llama.cpp GPU (5.35), Qwen3.5-0.8B F16 llama.cpp CPU (26.4), Qwen3-1.7B Q8_0 llama.cpp GPU (2.05), Qwen3-1.7B F16 llama.cpp CPU (9.25), Qwen3-1.7B F16 llama.cpp GPU (1.69), Qwen3.5-2B F16 llama.cpp CPU (9.4)
- **Decode under 9 tokens/s (11):** Gemma3-270M Q4 MNN GPU (8.98), Gemma3-270M Q8 MNN GPU (8.89), SmolLM2-360M Q8 MNN GPU (8.56), Qwen3-0.6B Q8 MNN GPU (8.45), Qwen3-1.7B Q4 MNN GPU (8.52), Qwen3-1.7B Q8 MNN GPU (7.99), Qwen3-1.7B F16 llama.cpp CPU (5.73), Qwen3.5-2B F16 llama.cpp CPU (5.25), Qwen3-4B Q4_0 llama.cpp GPU (8.69), Qwen3-4B Q4 MNN GPU (6.71), Qwen3.5-4B Q4_0 llama.cpp GPU (6.45)
- **Energy over 27 J per request (8):** Qwen3-0.6B F16 llama.cpp GPU (32.5 J), Qwen3-1.7B Q8_0 llama.cpp GPU (64.1 J), Qwen3-1.7B F16 llama.cpp CPU (57 J), Qwen3-1.7B F16 llama.cpp GPU (97.2 J), Qwen3.5-2B F16 llama.cpp CPU (58.2 J), Qwen3-4B Q4_0 llama.cpp CPU (28.3 J), Qwen3.5-4B Q4_0 llama.cpp CPU (30.9 J), Qwen3.5-4B Q4_0 llama.cpp GPU (28.9 J)
- **No energy reading (1):** Qwen3.5-0.8B Q4_0 llama.cpp CPU
- **Cannot run on this phone (22):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN CPU (does not fit in RAM), Qwen3-1.7B F16 MNN GPU (does not fit in RAM), Qwen3.5-2B F16 MNN CPU (does not fit in RAM), Qwen3.5-2B F16 llama.cpp GPU (crash/error (exit 1)), Qwen3.5-2B F16 MNN GPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp GPU (does not fit in RAM), Qwen3-4B Q8 MNN GPU (does not fit in RAM), Qwen3-4B F16 llama.cpp CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 llama.cpp GPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3.5-4B Q8 MNN CPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp GPU (does not fit in RAM), Qwen3.5-4B Q8 MNN GPU (does not fit in RAM)

</details>

### H01

**Hard · Galaxy S23 · clinc150 · Voice-assistant intent router** (system voice assistant): route each spoken request to the skill that handles it. 515 prefilled + 4 answer tokens per request (540-token prefix cached); first token ≤ 0.5 s, answer done ≤ 2 s; 20 requests ≤ 1% of a charge a day.

Limits: peak memory ≤ 1,536 MB · prefill ≥ 1,030 tokens/s · decode ≥ 3 tokens/s · energy ≤ 27 J per request.

**Pick: Gemma3-270M F16, MNN, CPU** (1,489 MB, 1,082 / 56.2 tokens/s, 3.69 J). Kept 9 of 104 configurations (9%); 73 filtered out; 22 cannot run on this phone. The Factory's most accurate clinc150 student (0.9372 macro-F1, Qwen3-4B-Instruct-2507 Q8_0) **does not fit** under these limits.

![H01](figures/scenarios/H01.png)

<details><summary>Kept pool (9), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Gemma3-270M F16 MNN CPU **(pick)** | 1,489 | 1,082 | 56.2 | 3.69 |
| Gemma3-270M Q8 MNN CPU | 568 | 1,465 | 82.2 | 2.88 |
| Gemma3-270M Q8 MNN GPU | 516 | 1,589 | 8.89 | 1.6 |
| Gemma3-270M Q4 MNN CPU | 274 | 1,511 | 108 | 2.68 |
| Gemma3-270M Q4 MNN GPU | 380 | 1,622 | 8.98 | 1.46 |
| SmolLM2-135M Q8 MNN CPU | 242 | 1,509 | 175 | 2.76 |
| SmolLM2-135M Q8 MNN GPU | 341 | 1,753 | 9.09 | 1.43 |
| SmolLM2-135M Q4 MNN CPU | 174 | 1,518 | 224 | 2.59 |
| SmolLM2-135M Q4 MNN GPU | 271 | 1,725 | 9.13 | 1.33 |

</details>

<details><summary>Filtered out (73) and cannot run (22)</summary>

- **Peak memory over 1,536 MB (36):** Gemma3-270M Q8_0 llama.cpp GPU (1,547 MB), Gemma3-270M F16 llama.cpp GPU (2,488 MB), SmolLM2-360M F16 llama.cpp GPU (2,200 MB), Qwen3-0.6B Q4_0 llama.cpp GPU (1,566 MB), Qwen3-0.6B Q8_0 llama.cpp GPU (2,030 MB), Qwen3-0.6B F16 llama.cpp CPU (1,686 MB), Qwen3-0.6B F16 MNN CPU (1,781 MB), Qwen3-0.6B F16 llama.cpp GPU (3,662 MB), Qwen3.5-0.8B Q8_0 llama.cpp CPU (1,741 MB), Qwen3.5-0.8B Q8_0 llama.cpp GPU (2,171 MB), Qwen3.5-0.8B F16 llama.cpp CPU (1,647 MB), Qwen3.5-0.8B F16 MNN CPU (3,141 MB), Qwen3.5-0.8B F16 llama.cpp GPU (5,383 MB), Qwen3-1.7B Q4_0 llama.cpp CPU (2,200 MB), Qwen3-1.7B Q4_0 llama.cpp GPU (3,129 MB), Qwen3-1.7B Q8_0 llama.cpp CPU (3,847 MB), Qwen3-1.7B Q8 MNN CPU (2,457 MB), Qwen3-1.7B Q8_0 llama.cpp GPU (4,489 MB), Qwen3-1.7B Q8 MNN GPU (2,368 MB), Qwen3-1.7B F16 llama.cpp CPU (4,255 MB), Qwen3-1.7B F16 llama.cpp GPU (7,854 MB), Qwen3.5-2B Q4_0 llama.cpp CPU (2,529 MB), Qwen3.5-2B Q4_0 llama.cpp GPU (2,253 MB), Qwen3.5-2B Q8_0 llama.cpp CPU (4,148 MB), Qwen3.5-2B Q8 MNN CPU (2,691 MB), Qwen3.5-2B Q8_0 llama.cpp GPU (3,657 MB), Qwen3.5-2B Q8 MNN GPU (3,321 MB), Qwen3.5-2B F16 llama.cpp CPU (3,914 MB), Qwen3-4B Q4_0 llama.cpp CPU (4,590 MB), Qwen3-4B Q4 MNN CPU (2,859 MB), Qwen3-4B Q4_0 llama.cpp GPU (5,477 MB), Qwen3-4B Q4 MNN GPU (3,043 MB), Qwen3.5-4B Q4_0 llama.cpp CPU (4,910 MB), Qwen3.5-4B Q4 MNN CPU (2,626 MB), Qwen3.5-4B Q4_0 llama.cpp GPU (3,792 MB), Qwen3.5-4B Q4 MNN GPU (3,050 MB)
- **Prefill under 1,030 tokens/s (73):** SmolLM2-135M Q4_0 llama.cpp CPU (793), SmolLM2-135M Q4_0 llama.cpp GPU (410), SmolLM2-135M Q8_0 llama.cpp CPU (786), SmolLM2-135M Q8_0 llama.cpp GPU (25.8), SmolLM2-135M F16 llama.cpp CPU (120), SmolLM2-135M F16 MNN CPU (976), SmolLM2-135M F16 llama.cpp GPU (23.3), Gemma3-270M Q4_0 llama.cpp CPU (799), Gemma3-270M Q4_0 llama.cpp GPU (361), Gemma3-270M Q8_0 llama.cpp CPU (790), Gemma3-270M Q8_0 llama.cpp GPU (26.8), Gemma3-270M F16 llama.cpp CPU (127), Gemma3-270M F16 llama.cpp GPU (24.4), SmolLM2-360M Q4_0 llama.cpp CPU (366), SmolLM2-360M Q4 MNN CPU (554), SmolLM2-360M Q4_0 llama.cpp GPU (219), SmolLM2-360M Q4 MNN GPU (763), SmolLM2-360M Q8_0 llama.cpp CPU (348), SmolLM2-360M Q8 MNN CPU (553), SmolLM2-360M Q8_0 llama.cpp GPU (8.9), SmolLM2-360M Q8 MNN GPU (735), SmolLM2-360M F16 llama.cpp CPU (42.1), SmolLM2-360M F16 MNN CPU (405), SmolLM2-360M F16 llama.cpp GPU (7.69), Qwen3-0.6B Q4_0 llama.cpp CPU (232), Qwen3-0.6B Q4 MNN CPU (371), Qwen3-0.6B Q4_0 llama.cpp GPU (133), Qwen3-0.6B Q4 MNN GPU (559), Qwen3-0.6B Q8_0 llama.cpp CPU (216), Qwen3-0.6B Q8 MNN CPU (368), Qwen3-0.6B Q8_0 llama.cpp GPU (6.29), Qwen3-0.6B Q8 MNN GPU (540), Qwen3-0.6B F16 llama.cpp CPU (29.6), Qwen3-0.6B F16 MNN CPU (240), Qwen3-0.6B F16 llama.cpp GPU (5.35), Qwen3.5-0.8B Q4_0 llama.cpp CPU (291), Qwen3.5-0.8B Q4 MNN CPU (273), Qwen3.5-0.8B Q4_0 llama.cpp GPU (157), Qwen3.5-0.8B Q4 MNN GPU (454), Qwen3.5-0.8B Q8_0 llama.cpp CPU (260), Qwen3.5-0.8B Q8 MNN CPU (274), Qwen3.5-0.8B Q8_0 llama.cpp GPU (163), Qwen3.5-0.8B Q8 MNN GPU (379), Qwen3.5-0.8B F16 llama.cpp CPU (26.4), Qwen3.5-0.8B F16 MNN CPU (217), Qwen3.5-0.8B F16 llama.cpp GPU (159), Qwen3-1.7B Q4_0 llama.cpp CPU (119), Qwen3-1.7B Q4 MNN CPU (138), Qwen3-1.7B Q4_0 llama.cpp GPU (107), Qwen3-1.7B Q4 MNN GPU (219), Qwen3-1.7B Q8_0 llama.cpp CPU (106), Qwen3-1.7B Q8 MNN CPU (132), Qwen3-1.7B Q8_0 llama.cpp GPU (2.05), Qwen3-1.7B Q8 MNN GPU (211), Qwen3-1.7B F16 llama.cpp CPU (9.25), Qwen3-1.7B F16 llama.cpp GPU (1.69), Qwen3.5-2B Q4_0 llama.cpp CPU (132), Qwen3.5-2B Q4 MNN CPU (134), Qwen3.5-2B Q4_0 llama.cpp GPU (109), Qwen3.5-2B Q4 MNN GPU (252), Qwen3.5-2B Q8_0 llama.cpp CPU (112), Qwen3.5-2B Q8 MNN CPU (128), Qwen3.5-2B Q8_0 llama.cpp GPU (113), Qwen3.5-2B Q8 MNN GPU (203), Qwen3.5-2B F16 llama.cpp CPU (9.4), Qwen3-4B Q4_0 llama.cpp CPU (44.5), Qwen3-4B Q4 MNN CPU (53.5), Qwen3-4B Q4_0 llama.cpp GPU (40.4), Qwen3-4B Q4 MNN GPU (88.4), Qwen3.5-4B Q4_0 llama.cpp CPU (50.8), Qwen3.5-4B Q4 MNN CPU (49.9), Qwen3.5-4B Q4_0 llama.cpp GPU (47.5), Qwen3.5-4B Q4 MNN GPU (115)
- **Energy over 27 J per request (26):** SmolLM2-135M Q8_0 llama.cpp GPU (66.2 J), SmolLM2-135M F16 llama.cpp GPU (78.4 J), Gemma3-270M Q8_0 llama.cpp GPU (62.1 J), Gemma3-270M F16 llama.cpp GPU (72.5 J), SmolLM2-360M Q8_0 llama.cpp GPU (194 J), SmolLM2-360M F16 llama.cpp CPU (68.3 J), SmolLM2-360M F16 llama.cpp GPU (228 J), Qwen3-0.6B Q8_0 llama.cpp GPU (280 J), Qwen3-0.6B F16 llama.cpp CPU (92.3 J), Qwen3-0.6B F16 llama.cpp GPU (342 J), Qwen3.5-0.8B F16 llama.cpp CPU (97.2 J), Qwen3-1.7B Q4_0 llama.cpp CPU (28.4 J), Qwen3-1.7B Q8_0 llama.cpp CPU (34 J), Qwen3-1.7B Q8_0 llama.cpp GPU (754 J), Qwen3-1.7B F16 llama.cpp CPU (286 J), Qwen3-1.7B F16 llama.cpp GPU (1,126 J), Qwen3.5-2B Q8_0 llama.cpp CPU (33.3 J), Qwen3.5-2B Q8 MNN CPU (27.2 J), Qwen3.5-2B F16 llama.cpp CPU (258 J), Qwen3-4B Q4_0 llama.cpp CPU (71 J), Qwen3-4B Q4 MNN CPU (60 J), Qwen3-4B Q4_0 llama.cpp GPU (58.6 J), Qwen3-4B Q4 MNN GPU (38.1 J), Qwen3.5-4B Q4_0 llama.cpp CPU (66.6 J), Qwen3.5-4B Q4 MNN CPU (61.4 J), Qwen3.5-4B Q4_0 llama.cpp GPU (46.9 J)
- **No energy reading (1):** Qwen3.5-0.8B Q4_0 llama.cpp CPU
- **Cannot run on this phone (22):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN CPU (does not fit in RAM), Qwen3-1.7B F16 MNN GPU (does not fit in RAM), Qwen3.5-2B F16 MNN CPU (does not fit in RAM), Qwen3.5-2B F16 llama.cpp GPU (crash/error (exit 1)), Qwen3.5-2B F16 MNN GPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp GPU (does not fit in RAM), Qwen3-4B Q8 MNN GPU (does not fit in RAM), Qwen3-4B F16 llama.cpp CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 llama.cpp GPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3.5-4B Q8 MNN CPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp GPU (does not fit in RAM), Qwen3.5-4B Q8 MNN GPU (does not fit in RAM)

</details>

### H02

**Hard · OnePlus 15 · sms_spam · Messaging app spam check** (background service): the default messaging app checks each incoming text before notifying. 42 prefilled + 2 answer tokens per request (67-token prefix cached); first token ≤ 1 s, answer done ≤ 5 s; 50 requests ≤ 0.5% of a charge a day.

Limits: peak memory ≤ 512 MB · prefill ≥ 42 tokens/s · decode ≥ 1 tokens/s · energy ≤ 10.1 J per request.

**Pick: SmolLM2-360M Q8, MNN, CPU** (509 MB, 524 / 99.6 tokens/s, 0.226 J). Kept 14 of 104 configurations (13%); 79 filtered out; 11 cannot run on this phone. The Factory's most accurate sms_spam student (0.9609 minority-class F1, Qwen3-1.7B Q4_K_M) **does not fit** under these limits.

![H02](figures/scenarios/H02.png)

<details><summary>Kept pool (14), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| SmolLM2-360M Q8 MNN CPU **(pick)** | 509 | 524 | 99.6 | 0.226 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 509 | 456 | 125 | 0.215 |
| SmolLM2-360M Q4 MNN CPU | 340 | 488 | 115 | 0.189 |
| SmolLM2-360M Q4 MNN GPU | 444 | 1,653 | 39.3 | 0.215 |
| Gemma3-270M Q4 MNN CPU | 285 | 1,278 | 116 | 0.0963 |
| Gemma3-270M Q4 MNN GPU | 391 | 3,889 | 27.4 | 0.125 |
| SmolLM2-135M F16 MNN CPU | 352 | 845 | 127 | 0.118 |
| SmolLM2-135M F16 llama.cpp CPU | 309 | 260 | 119 | 0.421 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 326 | 1,045 | 226 | 0.0834 |
| SmolLM2-135M Q8 MNN CPU | 238 | 1,087 | 185 | 0.0996 |
| SmolLM2-135M Q8 MNN GPU | 342 | 3,626 | 40 | 0.113 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 220 | 1,032 | 261 | 0.0797 |
| SmolLM2-135M Q4 MNN CPU | 170 | 1,027 | 206 | 0.0711 |
| SmolLM2-135M Q4 MNN GPU | 274 | 3,666 | 42.2 | 0.107 |

</details>

<details><summary>Filtered out (79) and cannot run (11)</summary>

- **Peak memory over 512 MB (79):** SmolLM2-135M Q4_0 llama.cpp GPU (791 MB), SmolLM2-135M Q8_0 llama.cpp GPU (846 MB), SmolLM2-135M F16 llama.cpp GPU (1,265 MB), Gemma3-270M Q4_0 llama.cpp CPU (535 MB), Gemma3-270M Q4_0 llama.cpp GPU (1,538 MB), Gemma3-270M Q8_0 llama.cpp CPU (634 MB), Gemma3-270M Q8 MNN CPU (694 MB), Gemma3-270M Q8_0 llama.cpp GPU (1,591 MB), Gemma3-270M Q8 MNN GPU (524 MB), Gemma3-270M F16 llama.cpp CPU (602 MB), Gemma3-270M F16 MNN CPU (1,528 MB), Gemma3-270M F16 llama.cpp GPU (2,534 MB), SmolLM2-360M Q4_0 llama.cpp GPU (1,009 MB), SmolLM2-360M Q8_0 llama.cpp CPU (824 MB), SmolLM2-360M Q8_0 llama.cpp GPU (1,326 MB), SmolLM2-360M Q8 MNN GPU (624 MB), SmolLM2-360M F16 llama.cpp CPU (779 MB), SmolLM2-360M F16 MNN CPU (1,035 MB), SmolLM2-360M F16 llama.cpp GPU (2,225 MB), Qwen3-0.6B Q4_0 llama.cpp CPU (833 MB), Qwen3-0.6B Q4 MNN CPU (589 MB), Qwen3-0.6B Q4_0 llama.cpp GPU (1,552 MB), Qwen3-0.6B Q4 MNN GPU (707 MB), Qwen3-0.6B Q8_0 llama.cpp CPU (1,291 MB), Qwen3-0.6B Q8 MNN CPU (1,029 MB), Qwen3-0.6B Q8_0 llama.cpp GPU (2,017 MB), Qwen3-0.6B Q8 MNN GPU (1,002 MB), Qwen3-0.6B F16 llama.cpp CPU (1,626 MB), Qwen3-0.6B F16 MNN CPU (2,081 MB), Qwen3-0.6B F16 llama.cpp GPU (4,464 MB), Qwen3.5-0.8B Q4_0 llama.cpp CPU (1,115 MB), Qwen3.5-0.8B Q4 MNN CPU (568 MB), Qwen3.5-0.8B Q4_0 llama.cpp GPU (1,883 MB), Qwen3.5-0.8B Q4 MNN GPU (733 MB), Qwen3.5-0.8B Q8_0 llama.cpp CPU (1,735 MB), Qwen3.5-0.8B Q8 MNN CPU (940 MB), Qwen3.5-0.8B Q8_0 llama.cpp GPU (2,273 MB), Qwen3.5-0.8B Q8 MNN GPU (1,108 MB), Qwen3.5-0.8B F16 llama.cpp CPU (1,641 MB), Qwen3.5-0.8B F16 MNN CPU (3,068 MB), Qwen3.5-0.8B F16 llama.cpp GPU (4,685 MB), Qwen3-1.7B Q4_0 llama.cpp CPU (2,140 MB), Qwen3-1.7B Q4 MNN CPU (1,286 MB), Qwen3-1.7B Q4_0 llama.cpp GPU (3,113 MB), Qwen3-1.7B Q4 MNN GPU (1,443 MB), Qwen3-1.7B Q8_0 llama.cpp CPU (3,520 MB), Qwen3-1.7B Q8 MNN CPU (2,716 MB), Qwen3-1.7B Q8_0 llama.cpp GPU (5,169 MB), Qwen3-1.7B Q8 MNN GPU (2,479 MB), Qwen3-1.7B F16 llama.cpp CPU (4,115 MB), Qwen3-1.7B F16 MNN CPU (5,220 MB), Qwen3-1.7B F16 llama.cpp GPU (11,362 MB), Qwen3.5-2B Q4_0 llama.cpp CPU (2,523 MB), Qwen3.5-2B Q4 MNN CPU (1,512 MB), Qwen3.5-2B Q4_0 llama.cpp GPU (2,980 MB), Qwen3.5-2B Q4 MNN GPU (1,470 MB), Qwen3.5-2B Q8_0 llama.cpp CPU (4,142 MB), Qwen3.5-2B Q8 MNN CPU (2,206 MB), Qwen3.5-2B Q8_0 llama.cpp GPU (4,157 MB), Qwen3.5-2B Q8 MNN GPU (2,810 MB), Qwen3.5-2B F16 llama.cpp CPU (3,907 MB), Qwen3.5-2B F16 MNN CPU (6,475 MB), Qwen3.5-2B F16 llama.cpp GPU (10,039 MB), Qwen3-4B Q4_0 llama.cpp CPU (4,561 MB), Qwen3-4B Q4 MNN CPU (2,772 MB), Qwen3-4B Q4_0 llama.cpp GPU (5,647 MB), Qwen3-4B Q4 MNN GPU (2,964 MB), Qwen3-4B Q8_0 llama.cpp CPU (8,715 MB), Qwen3-4B Q8_0 llama.cpp GPU (9,544 MB), Qwen3-4B Q8 MNN GPU (4,975 MB), Qwen3-4B F16 llama.cpp CPU (8,212 MB), Qwen3-4B F16 llama.cpp GPU (18,196 MB), Qwen3.5-4B Q4_0 llama.cpp CPU (5,263 MB), Qwen3.5-4B Q4 MNN CPU (2,609 MB), Qwen3.5-4B Q4_0 llama.cpp GPU (4,633 MB), Qwen3.5-4B Q4 MNN GPU (3,040 MB), Qwen3.5-4B Q8 MNN CPU (5,355 MB), Qwen3.5-4B Q8_0 llama.cpp GPU (6,406 MB), Qwen3.5-4B Q8 MNN GPU (5,586 MB)
- **Prefill under 42 tokens/s (4):** Qwen3-1.7B F16 llama.cpp CPU (15.9), Qwen3.5-2B F16 llama.cpp CPU (23.5), Qwen3-4B Q4 MNN CPU (41), Qwen3-4B F16 llama.cpp CPU (8.93)
- **Energy over 10.1 J per request (1):** Qwen3-4B F16 llama.cpp CPU (14.3 J)
- **Cannot run on this phone (11):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-2B F16 MNN GPU (crash/error (exit 139)), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM)

</details>

### H03

**Hard · OnePlus 8 Pro · calendar_json · Voice 'add to my calendar'** (system voice assistant): create an event from a spoken request. 40 prefilled + 85 answer tokens per request (370-token prefix cached); first token ≤ 0.5 s, answer done ≤ 2 s; 3 requests ≤ 0.5% of a charge a day.

Limits: peak memory ≤ 1,536 MB · prefill ≥ 80 tokens/s · decode ≥ 57 tokens/s · energy ≤ 104 J per request.

**Pick: SmolLM2-360M Q4_0, llama.cpp, CPU** (509 MB, 379 / 71.7 tokens/s, 8.65 J). Kept 11 of 104 configurations (11%); 68 filtered out; 25 cannot run on this phone. The Factory's most accurate calendar_json student (0.8112 argument match, Qwen3.5-0.8B Q4_K_M) **does not fit** under these limits.

![H03](figures/scenarios/H03.png)

<details><summary>Kept pool (11), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| SmolLM2-360M Q4_0 llama.cpp CPU **(pick)** | 509 | 379 | 71.7 | 8.65 |
| SmolLM2-360M Q4 MNN CPU | 312 | 326 | 67.6 | 8.57 |
| Gemma3-270M Q8_0 llama.cpp CPU | 634 | 1,013 | 70.4 | 8.86 |
| Gemma3-270M Q4_0 llama.cpp CPU | 534 | 1,015 | 84.3 | 7.13 |
| Gemma3-270M Q4 MNN CPU | 261 | 898 | 65.3 | 7.98 |
| SmolLM2-135M F16 llama.cpp CPU | 310 | 448 | 75.5 | 8.72 |
| SmolLM2-135M F16 MNN CPU | 458 | 722 | 66 | 8.74 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 326 | 917 | 116 | 5.36 |
| SmolLM2-135M Q8 MNN CPU | 217 | 867 | 95 | 5.58 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 220 | 919 | 150 | 3.98 |
| SmolLM2-135M Q4 MNN CPU | 152 | 836 | 138 | 3.82 |

</details>

<details><summary>Filtered out (68) and cannot run (25)</summary>

- **Peak memory over 1,536 MB (31):** Gemma3-270M F16 llama.cpp GPU (1,886 MB), Qwen3-0.6B Q8_0 llama.cpp GPU (1,908 MB), Qwen3-0.6B F16 llama.cpp CPU (1,626 MB), Qwen3-0.6B F16 MNN CPU (1,811 MB), Qwen3-0.6B F16 llama.cpp GPU (2,344 MB), Qwen3.5-0.8B Q8_0 llama.cpp CPU (1,735 MB), Qwen3.5-0.8B F16 llama.cpp CPU (1,642 MB), Qwen3.5-0.8B F16 MNN CPU (2,906 MB), Qwen3-1.7B Q4_0 llama.cpp CPU (2,140 MB), Qwen3-1.7B Q4_0 llama.cpp GPU (2,753 MB), Qwen3-1.7B Q8_0 llama.cpp CPU (3,678 MB), Qwen3-1.7B Q8 MNN CPU (2,416 MB), Qwen3-1.7B Q8_0 llama.cpp GPU (4,474 MB), Qwen3-1.7B Q8 MNN GPU (2,072 MB), Qwen3-1.7B F16 llama.cpp CPU (4,196 MB), Qwen3-1.7B F16 llama.cpp GPU (4,908 MB), Qwen3.5-2B Q4_0 llama.cpp CPU (2,523 MB), Qwen3.5-2B Q8_0 llama.cpp CPU (4,141 MB), Qwen3.5-2B Q8 MNN CPU (2,974 MB), Qwen3.5-2B Q8 MNN GPU (2,221 MB), Qwen3.5-2B F16 llama.cpp CPU (3,908 MB), Qwen3-4B Q4_0 llama.cpp CPU (4,560 MB), Qwen3-4B Q4 MNN CPU (2,755 MB), Qwen3-4B Q4_0 llama.cpp GPU (5,216 MB), Qwen3-4B Q4 MNN GPU (2,580 MB), Qwen3-4B Q8 MNN CPU (5,065 MB), Qwen3-4B Q8 MNN GPU (4,179 MB), Qwen3.5-4B Q4_0 llama.cpp CPU (5,264 MB), Qwen3.5-4B Q4 MNN CPU (2,875 MB), Qwen3.5-4B Q4 MNN GPU (2,655 MB), Qwen3.5-4B Q8 MNN GPU (5,968 MB)
- **Prefill under 80 tokens/s (29):** SmolLM2-135M Q8_0 llama.cpp GPU (11.4), SmolLM2-135M F16 llama.cpp GPU (5.44), Gemma3-270M Q4_0 llama.cpp GPU (77.8), Gemma3-270M Q8_0 llama.cpp GPU (11), Gemma3-270M F16 llama.cpp GPU (6.2), SmolLM2-360M Q4_0 llama.cpp GPU (58), SmolLM2-360M Q8_0 llama.cpp GPU (3.76), SmolLM2-360M F16 llama.cpp GPU (2.01), Qwen3-0.6B Q4_0 llama.cpp GPU (35.1), Qwen3-0.6B Q8_0 llama.cpp GPU (2.82), Qwen3-0.6B F16 llama.cpp GPU (1.43), Qwen3-1.7B Q4_0 llama.cpp GPU (28.9), Qwen3-1.7B Q4 MNN GPU (77.3), Qwen3-1.7B Q8_0 llama.cpp GPU (0.88), Qwen3-1.7B Q8 MNN GPU (73.8), Qwen3-1.7B F16 llama.cpp CPU (27.4), Qwen3-1.7B F16 llama.cpp GPU (0.46), Qwen3.5-2B Q4 MNN CPU (77.9), Qwen3.5-2B F16 llama.cpp CPU (28.2), Qwen3-4B Q4_0 llama.cpp CPU (41.1), Qwen3-4B Q4 MNN CPU (32.1), Qwen3-4B Q4_0 llama.cpp GPU (10.9), Qwen3-4B Q4 MNN GPU (31.1), Qwen3-4B Q8 MNN CPU (31), Qwen3-4B Q8 MNN GPU (26.4), Qwen3.5-4B Q4_0 llama.cpp CPU (39.8), Qwen3.5-4B Q4 MNN CPU (29.6), Qwen3.5-4B Q4 MNN GPU (39.5), Qwen3.5-4B Q8 MNN GPU (32.7)
- **Decode under 57 tokens/s (68):** SmolLM2-135M Q4_0 llama.cpp GPU (13.3), SmolLM2-135M Q4 MNN GPU (9.88), SmolLM2-135M Q8_0 llama.cpp GPU (9.26), SmolLM2-135M Q8 MNN GPU (9.84), SmolLM2-135M F16 llama.cpp GPU (9.81), Gemma3-270M Q4_0 llama.cpp GPU (7.09), Gemma3-270M Q4 MNN GPU (8.27), Gemma3-270M Q8 MNN CPU (46.2), Gemma3-270M Q8_0 llama.cpp GPU (6.11), Gemma3-270M Q8 MNN GPU (8.35), Gemma3-270M F16 llama.cpp CPU (42.8), Gemma3-270M F16 MNN CPU (31.1), Gemma3-270M F16 llama.cpp GPU (6.35), SmolLM2-360M Q4_0 llama.cpp GPU (9.02), SmolLM2-360M Q4 MNN GPU (9.3), SmolLM2-360M Q8_0 llama.cpp CPU (51.2), SmolLM2-360M Q8 MNN CPU (44.6), SmolLM2-360M Q8_0 llama.cpp GPU (6.17), SmolLM2-360M Q8 MNN GPU (9.25), SmolLM2-360M F16 llama.cpp CPU (30.3), SmolLM2-360M F16 MNN CPU (25.9), SmolLM2-360M F16 llama.cpp GPU (6.34), Qwen3-0.6B Q4_0 llama.cpp CPU (48.2), Qwen3-0.6B Q4 MNN CPU (42.8), Qwen3-0.6B Q4_0 llama.cpp GPU (3.49), Qwen3-0.6B Q4 MNN GPU (9.15), Qwen3-0.6B Q8_0 llama.cpp CPU (30.3), Qwen3-0.6B Q8 MNN CPU (27.8), Qwen3-0.6B Q8_0 llama.cpp GPU (4.35), Qwen3-0.6B Q8 MNN GPU (8.89), Qwen3-0.6B F16 llama.cpp CPU (18.3), Qwen3-0.6B F16 MNN CPU (16.5), Qwen3-0.6B F16 llama.cpp GPU (4.5), Qwen3.5-0.8B Q4_0 llama.cpp CPU (34.8), Qwen3.5-0.8B Q4 MNN CPU (45.9), Qwen3.5-0.8B Q4 MNN GPU (24.1), Qwen3.5-0.8B Q8_0 llama.cpp CPU (23.1), Qwen3.5-0.8B Q8 MNN CPU (26), Qwen3.5-0.8B Q8 MNN GPU (17.9), Qwen3.5-0.8B F16 llama.cpp CPU (14.2), Qwen3.5-0.8B F16 MNN CPU (14.4), Qwen3-1.7B Q4_0 llama.cpp CPU (21.1), Qwen3-1.7B Q4 MNN CPU (19.1), Qwen3-1.7B Q4_0 llama.cpp GPU (2.58), Qwen3-1.7B Q4 MNN GPU (9.06), Qwen3-1.7B Q8_0 llama.cpp CPU (12), Qwen3-1.7B Q8 MNN CPU (10.9), Qwen3-1.7B Q8_0 llama.cpp GPU (3.24), Qwen3-1.7B Q8 MNN GPU (8.38), Qwen3-1.7B F16 llama.cpp CPU (6.88), Qwen3-1.7B F16 llama.cpp GPU (3.09), Qwen3.5-2B Q4_0 llama.cpp CPU (17.4), Qwen3.5-2B Q4 MNN CPU (20.7), Qwen3.5-2B Q4 MNN GPU (14.2), Qwen3.5-2B Q8_0 llama.cpp CPU (10.6), Qwen3.5-2B Q8 MNN CPU (11.2), Qwen3.5-2B Q8 MNN GPU (9.33), Qwen3.5-2B F16 llama.cpp CPU (6.07), Qwen3-4B Q4_0 llama.cpp CPU (8.93), Qwen3-4B Q4 MNN CPU (8.66), Qwen3-4B Q4_0 llama.cpp GPU (1.66), Qwen3-4B Q4 MNN GPU (6.33), Qwen3-4B Q8 MNN CPU (4.85), Qwen3-4B Q8 MNN GPU (0.71), Qwen3.5-4B Q4_0 llama.cpp CPU (8.01), Qwen3.5-4B Q4 MNN CPU (9.25), Qwen3.5-4B Q4 MNN GPU (7.07), Qwen3.5-4B Q8 MNN GPU (3.96)
- **Energy over 104 J per request (3):** Qwen3-4B Q4_0 llama.cpp GPU (108 J), Qwen3-4B Q8 MNN CPU (122 J), Qwen3-4B Q8 MNN GPU (185 J)
- **No energy reading (5):** SmolLM2-360M F16 llama.cpp GPU, Qwen3-0.6B Q8_0 llama.cpp GPU, Qwen3-0.6B F16 llama.cpp GPU, Qwen3-1.7B Q8_0 llama.cpp GPU, Qwen3-1.7B F16 llama.cpp GPU
- **Cannot run on this phone (25):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B Q4_0 llama.cpp GPU (not run), Qwen3.5-0.8B Q8_0 llama.cpp GPU (not run), Qwen3.5-0.8B F16 llama.cpp GPU (not run), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN CPU (does not fit in RAM), Qwen3-1.7B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-2B Q4_0 llama.cpp GPU (not run), Qwen3.5-2B Q8_0 llama.cpp GPU (not run), Qwen3.5-2B F16 MNN CPU (does not fit in RAM), Qwen3.5-2B F16 llama.cpp GPU (not run), Qwen3.5-2B F16 MNN GPU (crash/error (exit 139)), Qwen3-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp GPU (crash/error (exit 1)), Qwen3-4B F16 llama.cpp CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 llama.cpp GPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (does not fit in RAM), Qwen3.5-4B Q4_0 llama.cpp GPU (not run), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3.5-4B Q8 MNN CPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp GPU (not run)

</details>

### H04

**Hard · Redmi 9A · xlam_bfcl · Smartwatch actions relay** (background service): requests spoken to a paired watch, turned into calls on the phone. 35 prefilled + 35 answer tokens per request (310-token prefix cached); first token ≤ 1 s, answer done ≤ 5 s; 20 requests ≤ 0.5% of a charge a day.

Limits: peak memory ≤ 512 MB · prefill ≥ 35 tokens/s · decode ≥ 9 tokens/s · energy ≤ 17.4 J per request.

**Pick: SmolLM2-135M Q4, MNN, CPU** (158 MB, 36.5 / 16.3 tokens/s, 3.11 J). Kept 1 of 52 configurations (2%); 33 filtered out; 18 cannot run on this phone. The Factory's most accurate xlam_bfcl student (0.8520 argument match, Qwen3.5-4B Q4_K_M) **does not fit** under these limits.

![H04](figures/scenarios/H04.png)

<details><summary>Kept pool (1), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| SmolLM2-135M Q4 MNN CPU **(pick)** | 158 | 36.5 | 16.3 | 3.11 |

</details>

<details><summary>Filtered out (33) and cannot run (18)</summary>

- **Peak memory over 512 MB (22):** SmolLM2-135M F16 MNN CPU (637 MB), Gemma3-270M Q8 MNN CPU (745 MB), Gemma3-270M F16 llama.cpp CPU (590 MB), Gemma3-270M F16 MNN CPU (1,681 MB), SmolLM2-360M F16 llama.cpp CPU (773 MB), SmolLM2-360M F16 MNN CPU (1,614 MB), Qwen3-0.6B Q4_0 llama.cpp CPU (572 MB), Qwen3-0.6B Q4 MNN CPU (673 MB), Qwen3-0.6B Q8_0 llama.cpp CPU (907 MB), Qwen3-0.6B Q8 MNN CPU (1,023 MB), Qwen3-0.6B F16 llama.cpp CPU (1,612 MB), Qwen3.5-0.8B Q4_0 llama.cpp CPU (599 MB), Qwen3.5-0.8B Q4 MNN CPU (715 MB), Qwen3.5-0.8B Q8_0 llama.cpp CPU (910 MB), Qwen3.5-0.8B Q8 MNN CPU (1,241 MB), Qwen3.5-0.8B F16 llama.cpp CPU (1,615 MB), Qwen3-1.7B Q4_0 llama.cpp CPU (1,340 MB), Qwen3-1.7B Q4 MNN CPU (1,543 MB), Qwen3-1.7B Q8 MNN CPU (2,357 MB), Qwen3.5-2B Q4_0 llama.cpp CPU (1,307 MB), Qwen3.5-2B Q4 MNN CPU (1,663 MB), Qwen3.5-2B Q8_0 llama.cpp CPU (2,116 MB)
- **Prefill under 35 tokens/s (29):** SmolLM2-135M Q4_0 llama.cpp CPU (11.6), SmolLM2-135M Q8_0 llama.cpp CPU (11.2), SmolLM2-135M Q8 MNN CPU (32.5), SmolLM2-135M F16 llama.cpp CPU (1.54), Gemma3-270M Q4_0 llama.cpp CPU (11.7), Gemma3-270M Q8_0 llama.cpp CPU (11.3), Gemma3-270M F16 llama.cpp CPU (1.64), SmolLM2-360M Q4_0 llama.cpp CPU (5.39), SmolLM2-360M Q4 MNN CPU (14.8), SmolLM2-360M Q8_0 llama.cpp CPU (5.14), SmolLM2-360M Q8 MNN CPU (12.7), SmolLM2-360M F16 llama.cpp CPU (0.54), SmolLM2-360M F16 MNN CPU (15.9), Qwen3-0.6B Q4_0 llama.cpp CPU (3.31), Qwen3-0.6B Q4 MNN CPU (11.4), Qwen3-0.6B Q8_0 llama.cpp CPU (3.18), Qwen3-0.6B Q8 MNN CPU (9.59), Qwen3-0.6B F16 llama.cpp CPU (0.38), Qwen3.5-0.8B Q4_0 llama.cpp CPU (4.59), Qwen3.5-0.8B Q4 MNN CPU (9.1), Qwen3.5-0.8B Q8_0 llama.cpp CPU (4.31), Qwen3.5-0.8B Q8 MNN CPU (7.75), Qwen3.5-0.8B F16 llama.cpp CPU (0.33), Qwen3-1.7B Q4_0 llama.cpp CPU (1.78), Qwen3-1.7B Q4 MNN CPU (4.75), Qwen3-1.7B Q8 MNN CPU (3.76), Qwen3.5-2B Q4_0 llama.cpp CPU (2.2), Qwen3.5-2B Q4 MNN CPU (4.58), Qwen3.5-2B Q8_0 llama.cpp CPU (2.03)
- **Decode under 9 tokens/s (32):** SmolLM2-135M Q4_0 llama.cpp CPU (5.76), SmolLM2-135M Q8_0 llama.cpp CPU (5.6), SmolLM2-135M F16 llama.cpp CPU (1.09), SmolLM2-135M F16 MNN CPU (8.17), Gemma3-270M Q4_0 llama.cpp CPU (4.65), Gemma3-270M Q4 MNN CPU (7.72), Gemma3-270M Q8_0 llama.cpp CPU (4.56), Gemma3-270M Q8 MNN CPU (6.71), Gemma3-270M F16 llama.cpp CPU (0.59), Gemma3-270M F16 MNN CPU (4.2), SmolLM2-360M Q4_0 llama.cpp CPU (2.95), SmolLM2-360M Q4 MNN CPU (8.58), SmolLM2-360M Q8_0 llama.cpp CPU (2.82), SmolLM2-360M Q8 MNN CPU (7.55), SmolLM2-360M F16 llama.cpp CPU (0.43), SmolLM2-360M F16 MNN CPU (4.1), Qwen3-0.6B Q4_0 llama.cpp CPU (1.68), Qwen3-0.6B Q4 MNN CPU (5.83), Qwen3-0.6B Q8_0 llama.cpp CPU (1.67), Qwen3-0.6B Q8 MNN CPU (5.35), Qwen3-0.6B F16 llama.cpp CPU (0.26), Qwen3.5-0.8B Q4_0 llama.cpp CPU (2.17), Qwen3.5-0.8B Q4 MNN CPU (5.82), Qwen3.5-0.8B Q8_0 llama.cpp CPU (2.2), Qwen3.5-0.8B Q8 MNN CPU (4.65), Qwen3.5-0.8B F16 llama.cpp CPU (0.21), Qwen3-1.7B Q4_0 llama.cpp CPU (1.07), Qwen3-1.7B Q4 MNN CPU (3.35), Qwen3-1.7B Q8 MNN CPU (2.49), Qwen3.5-2B Q4_0 llama.cpp CPU (1.24), Qwen3.5-2B Q4 MNN CPU (3.25), Qwen3.5-2B Q8_0 llama.cpp CPU (1.2)
- **Energy over 17.4 J per request (16):** SmolLM2-135M F16 llama.cpp CPU (43.2 J), Gemma3-270M F16 llama.cpp CPU (63 J), SmolLM2-360M Q8_0 llama.cpp CPU (18.6 J), SmolLM2-360M F16 llama.cpp CPU (114 J), Qwen3-0.6B Q4_0 llama.cpp CPU (26.9 J), Qwen3-0.6B Q8_0 llama.cpp CPU (31.2 J), Qwen3-0.6B F16 llama.cpp CPU (176 J), Qwen3.5-0.8B Q4_0 llama.cpp CPU (28.8 J), Qwen3.5-0.8B Q8_0 llama.cpp CPU (34 J), Qwen3.5-0.8B F16 llama.cpp CPU (263 J), Qwen3-1.7B Q4_0 llama.cpp CPU (51.4 J), Qwen3-1.7B Q4 MNN CPU (21.8 J), Qwen3-1.7B Q8 MNN CPU (34 J), Qwen3.5-2B Q4_0 llama.cpp CPU (57.5 J), Qwen3.5-2B Q4 MNN CPU (25.1 J), Qwen3.5-2B Q8_0 llama.cpp CPU (64.6 J)
- **Cannot run on this phone (18):** Qwen3-0.6B F16 MNN CPU (does not fit in RAM), Qwen3.5-0.8B F16 MNN CPU (does not fit in RAM), Qwen3-1.7B Q8_0 llama.cpp CPU (crash/error (exit 1)), Qwen3-1.7B F16 llama.cpp CPU (does not fit in RAM), Qwen3-1.7B F16 MNN CPU (does not fit in RAM), Qwen3.5-2B Q8 MNN CPU (does not fit in RAM), Qwen3.5-2B F16 llama.cpp CPU (does not fit in RAM), Qwen3.5-2B F16 MNN CPU (does not fit in RAM), Qwen3-4B Q4_0 llama.cpp CPU (does not fit in RAM), Qwen3-4B Q4 MNN CPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B F16 llama.cpp CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3.5-4B Q4_0 llama.cpp CPU (does not fit in RAM), Qwen3.5-4B Q4 MNN CPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3.5-4B Q8 MNN CPU (does not fit in RAM)

</details>

### H05

**Hard · Galaxy S23 · goemotions · Keyboard tone check** (keyboard (input method)): show the tone of a message before it is sent. 57 prefilled + 5 answer tokens per request (85-token prefix cached); first token ≤ 0.3 s, answer done ≤ 1 s; 100 requests ≤ 1% of a charge a day.

Limits: peak memory ≤ 300 MB · prefill ≥ 190 tokens/s · decode ≥ 8 tokens/s · energy ≤ 5.4 J per request.

**Pick: Gemma3-270M Q4, MNN, CPU** (273 MB, 1,511 / 108 tokens/s, 0.666 J). Kept 5 of 104 configurations (5%); 77 filtered out; 22 cannot run on this phone. The Factory's most accurate goemotions student (0.5979 Ekman macro-F1, Qwen3-4B-Instruct-2507 Q8_0) **does not fit** under these limits.

![H05](figures/scenarios/H05.png)

<details><summary>Kept pool (5), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Gemma3-270M Q4 MNN CPU **(pick)** | 273 | 1,511 | 108 | 0.666 |
| SmolLM2-135M Q8 MNN CPU | 230 | 1,509 | 175 | 0.538 |
| SmolLM2-135M Q4 MNN CPU | 162 | 1,518 | 224 | 0.469 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 220 | 793 | 204 | 0.663 |
| SmolLM2-135M Q4 MNN GPU | 259 | 1,725 | 9.13 | 0.619 |

</details>

<details><summary>Filtered out (77) and cannot run (22)</summary>

- **Peak memory over 300 MB (77):** SmolLM2-135M Q4_0 llama.cpp GPU (747 MB), SmolLM2-135M Q8_0 llama.cpp CPU (326 MB), SmolLM2-135M Q8_0 llama.cpp GPU (821 MB), SmolLM2-135M Q8 MNN GPU (329 MB), SmolLM2-135M F16 llama.cpp CPU (309 MB), SmolLM2-135M F16 MNN CPU (340 MB), SmolLM2-135M F16 llama.cpp GPU (1,221 MB), Gemma3-270M Q4_0 llama.cpp CPU (534 MB), Gemma3-270M Q4_0 llama.cpp GPU (1,498 MB), Gemma3-270M Q4 MNN GPU (379 MB), Gemma3-270M Q8_0 llama.cpp CPU (634 MB), Gemma3-270M Q8 MNN CPU (567 MB), Gemma3-270M Q8_0 llama.cpp GPU (1,546 MB), Gemma3-270M Q8 MNN GPU (515 MB), Gemma3-270M F16 llama.cpp CPU (601 MB), Gemma3-270M F16 MNN CPU (1,487 MB), Gemma3-270M F16 llama.cpp GPU (2,486 MB), SmolLM2-360M Q4_0 llama.cpp CPU (508 MB), SmolLM2-360M Q4 MNN CPU (323 MB), SmolLM2-360M Q4_0 llama.cpp GPU (961 MB), SmolLM2-360M Q4 MNN GPU (433 MB), SmolLM2-360M Q8_0 llama.cpp CPU (824 MB), SmolLM2-360M Q8 MNN CPU (499 MB), SmolLM2-360M Q8_0 llama.cpp GPU (1,324 MB), SmolLM2-360M Q8 MNN GPU (614 MB), SmolLM2-360M F16 llama.cpp CPU (779 MB), SmolLM2-360M F16 MNN CPU (826 MB), SmolLM2-360M F16 llama.cpp GPU (2,179 MB), Qwen3-0.6B Q4_0 llama.cpp CPU (832 MB), Qwen3-0.6B Q4 MNN CPU (548 MB), Qwen3-0.6B Q4_0 llama.cpp GPU (1,506 MB), Qwen3-0.6B Q4 MNN GPU (696 MB), Qwen3-0.6B Q8_0 llama.cpp CPU (1,390 MB), Qwen3-0.6B Q8 MNN CPU (856 MB), Qwen3-0.6B Q8_0 llama.cpp GPU (1,970 MB), Qwen3-0.6B Q8 MNN GPU (1,005 MB), Qwen3-0.6B F16 llama.cpp CPU (1,626 MB), Qwen3-0.6B F16 MNN CPU (1,721 MB), Qwen3-0.6B F16 llama.cpp GPU (3,602 MB), Qwen3.5-0.8B Q4_0 llama.cpp CPU (1,114 MB), Qwen3.5-0.8B Q4 MNN CPU (691 MB), Qwen3.5-0.8B Q4_0 llama.cpp GPU (1,310 MB), Qwen3.5-0.8B Q4 MNN GPU (712 MB), Qwen3.5-0.8B Q8_0 llama.cpp CPU (1,734 MB), Qwen3.5-0.8B Q8 MNN CPU (1,345 MB), Qwen3.5-0.8B Q8_0 llama.cpp GPU (2,164 MB), Qwen3.5-0.8B Q8 MNN GPU (1,083 MB), Qwen3.5-0.8B F16 llama.cpp CPU (1,641 MB), Qwen3.5-0.8B F16 MNN CPU (3,135 MB), Qwen3.5-0.8B F16 llama.cpp GPU (5,376 MB), Qwen3-1.7B Q4_0 llama.cpp CPU (2,140 MB), Qwen3-1.7B Q4 MNN CPU (1,290 MB), Qwen3-1.7B Q4_0 llama.cpp GPU (3,069 MB), Qwen3-1.7B Q4 MNN GPU (1,443 MB), Qwen3-1.7B Q8_0 llama.cpp CPU (3,787 MB), Qwen3-1.7B Q8 MNN CPU (2,397 MB), Qwen3-1.7B Q8_0 llama.cpp GPU (4,429 MB), Qwen3-1.7B Q8 MNN GPU (2,309 MB), Qwen3-1.7B F16 llama.cpp CPU (4,196 MB), Qwen3-1.7B F16 llama.cpp GPU (7,795 MB), Qwen3.5-2B Q4_0 llama.cpp CPU (2,522 MB), Qwen3.5-2B Q4 MNN CPU (1,236 MB), Qwen3.5-2B Q4_0 llama.cpp GPU (2,247 MB), Qwen3.5-2B Q4 MNN GPU (1,458 MB), Qwen3.5-2B Q8_0 llama.cpp CPU (4,141 MB), Qwen3.5-2B Q8 MNN CPU (2,685 MB), Qwen3.5-2B Q8_0 llama.cpp GPU (3,650 MB), Qwen3.5-2B Q8 MNN GPU (3,315 MB), Qwen3.5-2B F16 llama.cpp CPU (3,907 MB), Qwen3-4B Q4_0 llama.cpp CPU (4,513 MB), Qwen3-4B Q4 MNN CPU (2,782 MB), Qwen3-4B Q4_0 llama.cpp GPU (5,400 MB), Qwen3-4B Q4 MNN GPU (2,966 MB), Qwen3.5-4B Q4_0 llama.cpp CPU (4,893 MB), Qwen3.5-4B Q4 MNN CPU (2,609 MB), Qwen3.5-4B Q4_0 llama.cpp GPU (3,775 MB), Qwen3.5-4B Q4 MNN GPU (3,033 MB)
- **Prefill under 190 tokens/s (40):** SmolLM2-135M Q8_0 llama.cpp GPU (25.8), SmolLM2-135M F16 llama.cpp CPU (120), SmolLM2-135M F16 llama.cpp GPU (23.3), Gemma3-270M Q8_0 llama.cpp GPU (26.8), Gemma3-270M F16 llama.cpp CPU (127), Gemma3-270M F16 llama.cpp GPU (24.4), SmolLM2-360M Q8_0 llama.cpp GPU (8.9), SmolLM2-360M F16 llama.cpp CPU (42.1), SmolLM2-360M F16 llama.cpp GPU (7.69), Qwen3-0.6B Q4_0 llama.cpp GPU (133), Qwen3-0.6B Q8_0 llama.cpp GPU (6.29), Qwen3-0.6B F16 llama.cpp CPU (29.6), Qwen3-0.6B F16 llama.cpp GPU (5.35), Qwen3.5-0.8B Q4_0 llama.cpp GPU (157), Qwen3.5-0.8B Q8_0 llama.cpp GPU (163), Qwen3.5-0.8B F16 llama.cpp CPU (26.4), Qwen3.5-0.8B F16 llama.cpp GPU (159), Qwen3-1.7B Q4_0 llama.cpp CPU (119), Qwen3-1.7B Q4 MNN CPU (138), Qwen3-1.7B Q4_0 llama.cpp GPU (107), Qwen3-1.7B Q8_0 llama.cpp CPU (106), Qwen3-1.7B Q8 MNN CPU (132), Qwen3-1.7B Q8_0 llama.cpp GPU (2.05), Qwen3-1.7B F16 llama.cpp CPU (9.25), Qwen3-1.7B F16 llama.cpp GPU (1.69), Qwen3.5-2B Q4_0 llama.cpp CPU (132), Qwen3.5-2B Q4 MNN CPU (134), Qwen3.5-2B Q4_0 llama.cpp GPU (109), Qwen3.5-2B Q8_0 llama.cpp CPU (112), Qwen3.5-2B Q8 MNN CPU (128), Qwen3.5-2B Q8_0 llama.cpp GPU (113), Qwen3.5-2B F16 llama.cpp CPU (9.4), Qwen3-4B Q4_0 llama.cpp CPU (44.5), Qwen3-4B Q4 MNN CPU (53.5), Qwen3-4B Q4_0 llama.cpp GPU (40.4), Qwen3-4B Q4 MNN GPU (88.4), Qwen3.5-4B Q4_0 llama.cpp CPU (50.8), Qwen3.5-4B Q4 MNN CPU (49.9), Qwen3.5-4B Q4_0 llama.cpp GPU (47.5), Qwen3.5-4B Q4 MNN GPU (115)
- **Decode under 8 tokens/s (5):** Qwen3-1.7B Q8 MNN GPU (7.99), Qwen3-1.7B F16 llama.cpp CPU (5.73), Qwen3.5-2B F16 llama.cpp CPU (5.25), Qwen3-4B Q4 MNN GPU (6.71), Qwen3.5-4B Q4_0 llama.cpp GPU (6.45)
- **Energy over 5.4 J per request (24):** SmolLM2-135M Q8_0 llama.cpp GPU (7.73 J), SmolLM2-135M F16 llama.cpp GPU (9.16 J), Gemma3-270M Q8_0 llama.cpp GPU (7.35 J), Gemma3-270M F16 llama.cpp GPU (8.65 J), SmolLM2-360M Q8_0 llama.cpp GPU (22.2 J), SmolLM2-360M F16 llama.cpp CPU (8.87 J), SmolLM2-360M F16 llama.cpp GPU (26.1 J), Qwen3-0.6B Q8_0 llama.cpp GPU (31.8 J), Qwen3-0.6B F16 llama.cpp CPU (12.2 J), Qwen3-0.6B F16 llama.cpp GPU (39.1 J), Qwen3.5-0.8B F16 llama.cpp CPU (13.2 J), Qwen3-1.7B Q8_0 llama.cpp CPU (5.66 J), Qwen3-1.7B Q8_0 llama.cpp GPU (85.1 J), Qwen3-1.7B F16 llama.cpp CPU (36.6 J), Qwen3-1.7B F16 llama.cpp GPU (127 J), Qwen3.5-2B Q8_0 llama.cpp CPU (5.72 J), Qwen3.5-2B F16 llama.cpp CPU (33.9 J), Qwen3-4B Q4_0 llama.cpp CPU (10.9 J), Qwen3-4B Q4 MNN CPU (9.38 J), Qwen3-4B Q4_0 llama.cpp GPU (9.46 J), Qwen3-4B Q4 MNN GPU (7.05 J), Qwen3.5-4B Q4_0 llama.cpp CPU (10.8 J), Qwen3.5-4B Q4 MNN CPU (9.43 J), Qwen3.5-4B Q4_0 llama.cpp GPU (8.57 J)
- **No energy reading (1):** Qwen3.5-0.8B Q4_0 llama.cpp CPU
- **Cannot run on this phone (22):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN CPU (does not fit in RAM), Qwen3-1.7B F16 MNN GPU (does not fit in RAM), Qwen3.5-2B F16 MNN CPU (does not fit in RAM), Qwen3.5-2B F16 llama.cpp GPU (crash/error (exit 1)), Qwen3.5-2B F16 MNN GPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp GPU (does not fit in RAM), Qwen3-4B Q8 MNN GPU (does not fit in RAM), Qwen3-4B F16 llama.cpp CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 llama.cpp GPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3.5-4B Q8 MNN CPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp GPU (does not fit in RAM), Qwen3.5-4B Q8 MNN GPU (does not fit in RAM)

</details>

### H06

**Hard · OnePlus 15 · gec_bea19 · English-learner keyboard** (keyboard (input method)): a keyboard for English learners that suggests a correction when a sentence is finished. 24 prefilled + 20 answer tokens per request (58-token prefix cached); first token ≤ 0.3 s, answer done ≤ 1 s; 200 requests ≤ 1% of a charge a day.

Limits: peak memory ≤ 300 MB · prefill ≥ 80 tokens/s · decode ≥ 29 tokens/s · energy ≤ 5.06 J per request.

**Pick: Gemma3-270M Q4, MNN, CPU** (285 MB, 1,278 / 116 tokens/s, 0.424 J). Kept 5 of 104 configurations (5%); 88 filtered out; 11 cannot run on this phone. The Factory's most accurate gec_bea19 student (0.5647 ERRANT F0.5, Qwen3-4B-Instruct-2507 Q8_0) **does not fit** under these limits.

![H06](figures/scenarios/H06.png)

<details><summary>Kept pool (5), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Gemma3-270M Q4 MNN CPU **(pick)** | 285 | 1,278 | 116 | 0.424 |
| SmolLM2-135M Q8 MNN CPU | 238 | 1,087 | 185 | 0.363 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 220 | 1,032 | 261 | 0.271 |
| SmolLM2-135M Q4 MNN CPU | 170 | 1,027 | 206 | 0.227 |
| SmolLM2-135M Q4 MNN GPU | 274 | 3,666 | 42.2 | 0.73 |

</details>

<details><summary>Filtered out (88) and cannot run (11)</summary>

- **Peak memory over 300 MB (88):** SmolLM2-135M Q4_0 llama.cpp GPU (791 MB), SmolLM2-135M Q8_0 llama.cpp CPU (326 MB), SmolLM2-135M Q8_0 llama.cpp GPU (846 MB), SmolLM2-135M Q8 MNN GPU (342 MB), SmolLM2-135M F16 llama.cpp CPU (309 MB), SmolLM2-135M F16 MNN CPU (352 MB), SmolLM2-135M F16 llama.cpp GPU (1,265 MB), Gemma3-270M Q4_0 llama.cpp CPU (535 MB), Gemma3-270M Q4_0 llama.cpp GPU (1,538 MB), Gemma3-270M Q4 MNN GPU (391 MB), Gemma3-270M Q8_0 llama.cpp CPU (634 MB), Gemma3-270M Q8 MNN CPU (694 MB), Gemma3-270M Q8_0 llama.cpp GPU (1,591 MB), Gemma3-270M Q8 MNN GPU (524 MB), Gemma3-270M F16 llama.cpp CPU (602 MB), Gemma3-270M F16 MNN CPU (1,528 MB), Gemma3-270M F16 llama.cpp GPU (2,534 MB), SmolLM2-360M Q4_0 llama.cpp CPU (509 MB), SmolLM2-360M Q4 MNN CPU (340 MB), SmolLM2-360M Q4_0 llama.cpp GPU (1,009 MB), SmolLM2-360M Q4 MNN GPU (444 MB), SmolLM2-360M Q8_0 llama.cpp CPU (824 MB), SmolLM2-360M Q8 MNN CPU (509 MB), SmolLM2-360M Q8_0 llama.cpp GPU (1,326 MB), SmolLM2-360M Q8 MNN GPU (624 MB), SmolLM2-360M F16 llama.cpp CPU (779 MB), SmolLM2-360M F16 MNN CPU (1,035 MB), SmolLM2-360M F16 llama.cpp GPU (2,225 MB), Qwen3-0.6B Q4_0 llama.cpp CPU (833 MB), Qwen3-0.6B Q4 MNN CPU (589 MB), Qwen3-0.6B Q4_0 llama.cpp GPU (1,552 MB), Qwen3-0.6B Q4 MNN GPU (707 MB), Qwen3-0.6B Q8_0 llama.cpp CPU (1,291 MB), Qwen3-0.6B Q8 MNN CPU (1,029 MB), Qwen3-0.6B Q8_0 llama.cpp GPU (2,017 MB), Qwen3-0.6B Q8 MNN GPU (1,002 MB), Qwen3-0.6B F16 llama.cpp CPU (1,626 MB), Qwen3-0.6B F16 MNN CPU (2,081 MB), Qwen3-0.6B F16 llama.cpp GPU (4,464 MB), Qwen3.5-0.8B Q4_0 llama.cpp CPU (1,115 MB), Qwen3.5-0.8B Q4 MNN CPU (568 MB), Qwen3.5-0.8B Q4_0 llama.cpp GPU (1,883 MB), Qwen3.5-0.8B Q4 MNN GPU (733 MB), Qwen3.5-0.8B Q8_0 llama.cpp CPU (1,735 MB), Qwen3.5-0.8B Q8 MNN CPU (940 MB), Qwen3.5-0.8B Q8_0 llama.cpp GPU (2,273 MB), Qwen3.5-0.8B Q8 MNN GPU (1,108 MB), Qwen3.5-0.8B F16 llama.cpp CPU (1,641 MB), Qwen3.5-0.8B F16 MNN CPU (3,068 MB), Qwen3.5-0.8B F16 llama.cpp GPU (4,685 MB), Qwen3-1.7B Q4_0 llama.cpp CPU (2,140 MB), Qwen3-1.7B Q4 MNN CPU (1,286 MB), Qwen3-1.7B Q4_0 llama.cpp GPU (3,113 MB), Qwen3-1.7B Q4 MNN GPU (1,443 MB), Qwen3-1.7B Q8_0 llama.cpp CPU (3,520 MB), Qwen3-1.7B Q8 MNN CPU (2,716 MB), Qwen3-1.7B Q8_0 llama.cpp GPU (5,169 MB), Qwen3-1.7B Q8 MNN GPU (2,479 MB), Qwen3-1.7B F16 llama.cpp CPU (4,115 MB), Qwen3-1.7B F16 MNN CPU (5,220 MB), Qwen3-1.7B F16 llama.cpp GPU (11,362 MB), Qwen3.5-2B Q4_0 llama.cpp CPU (2,523 MB), Qwen3.5-2B Q4 MNN CPU (1,512 MB), Qwen3.5-2B Q4_0 llama.cpp GPU (2,980 MB), Qwen3.5-2B Q4 MNN GPU (1,470 MB), Qwen3.5-2B Q8_0 llama.cpp CPU (4,142 MB), Qwen3.5-2B Q8 MNN CPU (2,206 MB), Qwen3.5-2B Q8_0 llama.cpp GPU (4,157 MB), Qwen3.5-2B Q8 MNN GPU (2,810 MB), Qwen3.5-2B F16 llama.cpp CPU (3,907 MB), Qwen3.5-2B F16 MNN CPU (6,475 MB), Qwen3.5-2B F16 llama.cpp GPU (10,039 MB), Qwen3-4B Q4_0 llama.cpp CPU (4,561 MB), Qwen3-4B Q4 MNN CPU (2,772 MB), Qwen3-4B Q4_0 llama.cpp GPU (5,647 MB), Qwen3-4B Q4 MNN GPU (2,964 MB), Qwen3-4B Q8_0 llama.cpp CPU (8,715 MB), Qwen3-4B Q8_0 llama.cpp GPU (9,544 MB), Qwen3-4B Q8 MNN GPU (4,975 MB), Qwen3-4B F16 llama.cpp CPU (8,212 MB), Qwen3-4B F16 llama.cpp GPU (18,196 MB), Qwen3.5-4B Q4_0 llama.cpp CPU (5,263 MB), Qwen3.5-4B Q4 MNN CPU (2,609 MB), Qwen3.5-4B Q4_0 llama.cpp GPU (4,633 MB), Qwen3.5-4B Q4 MNN GPU (3,040 MB), Qwen3.5-4B Q8 MNN CPU (5,355 MB), Qwen3.5-4B Q8_0 llama.cpp GPU (6,406 MB), Qwen3.5-4B Q8 MNN GPU (5,586 MB)
- **Prefill under 80 tokens/s (13):** Qwen3-0.6B F16 llama.cpp CPU (67.2), Qwen3.5-0.8B F16 llama.cpp CPU (61), Qwen3-1.7B F16 llama.cpp CPU (15.9), Qwen3-1.7B F16 MNN CPU (79.4), Qwen3.5-2B F16 llama.cpp CPU (23.5), Qwen3-4B Q4_0 llama.cpp CPU (56.4), Qwen3-4B Q4 MNN CPU (41), Qwen3-4B Q8_0 llama.cpp CPU (58.8), Qwen3-4B Q8_0 llama.cpp GPU (63.7), Qwen3-4B F16 llama.cpp CPU (8.93), Qwen3.5-4B Q4_0 llama.cpp CPU (59.8), Qwen3.5-4B Q4 MNN CPU (62.5), Qwen3.5-4B Q8 MNN CPU (67.6)
- **Decode under 29 tokens/s (30):** Gemma3-270M Q4 MNN GPU (27.4), Gemma3-270M Q8 MNN GPU (23.8), Qwen3-0.6B Q8 MNN GPU (25.6), Qwen3-1.7B Q4 MNN GPU (25.6), Qwen3-1.7B Q8_0 llama.cpp GPU (28.1), Qwen3-1.7B Q8 MNN GPU (22.8), Qwen3-1.7B F16 llama.cpp CPU (15.9), Qwen3-1.7B F16 MNN CPU (13.6), Qwen3-1.7B F16 llama.cpp GPU (17.1), Qwen3.5-2B Q8_0 llama.cpp GPU (27.6), Qwen3.5-2B Q8 MNN GPU (26), Qwen3.5-2B F16 llama.cpp CPU (14.7), Qwen3.5-2B F16 MNN CPU (14.1), Qwen3.5-2B F16 llama.cpp GPU (16.4), Qwen3-4B Q4_0 llama.cpp CPU (16.3), Qwen3-4B Q4 MNN CPU (16.8), Qwen3-4B Q4_0 llama.cpp GPU (16.7), Qwen3-4B Q4 MNN GPU (19.7), Qwen3-4B Q8_0 llama.cpp CPU (13.8), Qwen3-4B Q8_0 llama.cpp GPU (12.7), Qwen3-4B Q8 MNN GPU (12.6), Qwen3-4B F16 llama.cpp CPU (6.87), Qwen3-4B F16 llama.cpp GPU (7.42), Qwen3.5-4B Q4_0 llama.cpp CPU (15.9), Qwen3.5-4B Q4 MNN CPU (16.9), Qwen3.5-4B Q4_0 llama.cpp GPU (14.5), Qwen3.5-4B Q4 MNN GPU (21.7), Qwen3.5-4B Q8 MNN CPU (14.2), Qwen3.5-4B Q8_0 llama.cpp GPU (12.6), Qwen3.5-4B Q8 MNN GPU (13.4)
- **Energy over 5.06 J per request (20):** Qwen3-1.7B F16 llama.cpp CPU (9.78 J), Qwen3-1.7B F16 MNN CPU (5.86 J), Qwen3-1.7B F16 llama.cpp GPU (6.04 J), Qwen3.5-2B F16 llama.cpp CPU (9.59 J), Qwen3.5-2B F16 MNN CPU (6.11 J), Qwen3.5-2B F16 llama.cpp GPU (6.23 J), Qwen3-4B Q4_0 llama.cpp CPU (6.41 J), Qwen3-4B Q4 MNN CPU (5.49 J), Qwen3-4B Q4_0 llama.cpp GPU (6.64 J), Qwen3-4B Q4 MNN GPU (6.35 J), Qwen3-4B Q8_0 llama.cpp CPU (7.79 J), Qwen3-4B Q8_0 llama.cpp GPU (9.66 J), Qwen3-4B Q8 MNN GPU (9.79 J), Qwen3-4B F16 llama.cpp CPU (23.1 J), Qwen3-4B F16 llama.cpp GPU (14.3 J), Qwen3.5-4B Q4_0 llama.cpp CPU (6.85 J), Qwen3.5-4B Q4_0 llama.cpp GPU (6.21 J), Qwen3.5-4B Q8 MNN CPU (8.21 J), Qwen3.5-4B Q8_0 llama.cpp GPU (8.75 J), Qwen3.5-4B Q8 MNN GPU (9.02 J)
- **Cannot run on this phone (11):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-2B F16 MNN GPU (crash/error (exit 139)), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM)

</details>

### H07

**Hard · OnePlus 8 Pro · multiconer · Long-press smart actions** (background service): a system feature: find the entities in text the user long-presses on screen, to offer actions. 22 prefilled + 35 answer tokens per request (153-token prefix cached); first token ≤ 1 s, answer done ≤ 5 s; 20 requests ≤ 0.5% of a charge a day.

Limits: peak memory ≤ 512 MB · prefill ≥ 22 tokens/s · decode ≥ 9 tokens/s · energy ≤ 15.7 J per request.

**Pick: SmolLM2-360M Q8, MNN, CPU** (492 MB, 342 / 44.6 tokens/s, 5.35 J). Kept 14 of 104 configurations (13%); 65 filtered out; 25 cannot run on this phone. The Factory's most accurate multiconer student (0.6532 micro-F1, Qwen3-4B-Instruct-2507 Q8_0) **does not fit** under these limits.

![H07](figures/scenarios/H07.png)

<details><summary>Kept pool (14), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| SmolLM2-360M Q8 MNN CPU **(pick)** | 492 | 342 | 44.6 | 5.35 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 509 | 379 | 71.7 | 3.64 |
| SmolLM2-360M Q4 MNN CPU | 312 | 326 | 67.6 | 3.61 |
| SmolLM2-360M Q4 MNN GPU | 333 | 299 | 9.3 | 4.87 |
| Gemma3-270M Q8 MNN CPU | 395 | 926 | 46.2 | 4.67 |
| Gemma3-270M Q4 MNN CPU | 261 | 898 | 65.3 | 3.32 |
| SmolLM2-135M F16 llama.cpp CPU | 310 | 448 | 75.5 | 3.69 |
| SmolLM2-135M F16 MNN CPU | 458 | 722 | 66 | 3.64 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 326 | 917 | 116 | 2.24 |
| SmolLM2-135M Q8 MNN CPU | 217 | 867 | 95 | 2.33 |
| SmolLM2-135M Q8 MNN GPU | 253 | 743 | 9.84 | 3.57 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 220 | 919 | 150 | 1.67 |
| SmolLM2-135M Q4 MNN CPU | 152 | 836 | 138 | 1.61 |
| SmolLM2-135M Q4 MNN GPU | 186 | 743 | 9.88 | 3.29 |

</details>

<details><summary>Filtered out (65) and cannot run (25)</summary>

- **Peak memory over 512 MB (63):** SmolLM2-135M Q4_0 llama.cpp GPU (681 MB), SmolLM2-135M Q8_0 llama.cpp GPU (734 MB), SmolLM2-135M F16 llama.cpp GPU (886 MB), Gemma3-270M Q4_0 llama.cpp CPU (534 MB), Gemma3-270M Q4_0 llama.cpp GPU (1,429 MB), Gemma3-270M Q8_0 llama.cpp CPU (634 MB), Gemma3-270M Q8_0 llama.cpp GPU (1,478 MB), Gemma3-270M F16 llama.cpp CPU (602 MB), Gemma3-270M F16 MNN CPU (1,435 MB), Gemma3-270M F16 llama.cpp GPU (1,886 MB), SmolLM2-360M Q4_0 llama.cpp GPU (901 MB), SmolLM2-360M Q8_0 llama.cpp CPU (825 MB), SmolLM2-360M Q8_0 llama.cpp GPU (1,216 MB), SmolLM2-360M Q8 MNN GPU (514 MB), SmolLM2-360M F16 llama.cpp CPU (779 MB), SmolLM2-360M F16 MNN CPU (803 MB), SmolLM2-360M F16 llama.cpp GPU (1,389 MB), Qwen3-0.6B Q4_0 llama.cpp CPU (833 MB), Qwen3-0.6B Q4 MNN CPU (537 MB), Qwen3-0.6B Q4_0 llama.cpp GPU (1,315 MB), Qwen3-0.6B Q4 MNN GPU (546 MB), Qwen3-0.6B Q8_0 llama.cpp CPU (1,440 MB), Qwen3-0.6B Q8 MNN CPU (962 MB), Qwen3-0.6B Q8_0 llama.cpp GPU (1,908 MB), Qwen3-0.6B Q8 MNN GPU (844 MB), Qwen3-0.6B F16 llama.cpp CPU (1,626 MB), Qwen3-0.6B F16 MNN CPU (1,811 MB), Qwen3-0.6B F16 llama.cpp GPU (2,344 MB), Qwen3.5-0.8B Q4_0 llama.cpp CPU (1,114 MB), Qwen3.5-0.8B Q4 MNN CPU (550 MB), Qwen3.5-0.8B Q4 MNN GPU (583 MB), Qwen3.5-0.8B Q8_0 llama.cpp CPU (1,735 MB), Qwen3.5-0.8B Q8 MNN CPU (926 MB), Qwen3.5-0.8B Q8 MNN GPU (959 MB), Qwen3.5-0.8B F16 llama.cpp CPU (1,642 MB), Qwen3.5-0.8B F16 MNN CPU (2,906 MB), Qwen3-1.7B Q4_0 llama.cpp CPU (2,140 MB), Qwen3-1.7B Q4 MNN CPU (1,270 MB), Qwen3-1.7B Q4_0 llama.cpp GPU (2,753 MB), Qwen3-1.7B Q4 MNN GPU (1,211 MB), Qwen3-1.7B Q8_0 llama.cpp CPU (3,678 MB), Qwen3-1.7B Q8 MNN CPU (2,416 MB), Qwen3-1.7B Q8_0 llama.cpp GPU (4,474 MB), Qwen3-1.7B Q8 MNN GPU (2,072 MB), Qwen3-1.7B F16 llama.cpp CPU (4,196 MB), Qwen3-1.7B F16 llama.cpp GPU (4,908 MB), Qwen3.5-2B Q4_0 llama.cpp CPU (2,523 MB), Qwen3.5-2B Q4 MNN CPU (1,218 MB), Qwen3.5-2B Q4 MNN GPU (1,259 MB), Qwen3.5-2B Q8_0 llama.cpp CPU (4,141 MB), Qwen3.5-2B Q8 MNN CPU (2,974 MB), Qwen3.5-2B Q8 MNN GPU (2,221 MB), Qwen3.5-2B F16 llama.cpp CPU (3,908 MB), Qwen3-4B Q4_0 llama.cpp CPU (4,560 MB), Qwen3-4B Q4 MNN CPU (2,755 MB), Qwen3-4B Q4_0 llama.cpp GPU (5,216 MB), Qwen3-4B Q4 MNN GPU (2,580 MB), Qwen3-4B Q8 MNN CPU (5,065 MB), Qwen3-4B Q8 MNN GPU (4,179 MB), Qwen3.5-4B Q4_0 llama.cpp CPU (5,264 MB), Qwen3.5-4B Q4 MNN CPU (2,875 MB), Qwen3.5-4B Q4 MNN GPU (2,655 MB), Qwen3.5-4B Q8 MNN GPU (5,968 MB)
- **Prefill under 22 tokens/s (11):** SmolLM2-135M Q8_0 llama.cpp GPU (11.4), SmolLM2-135M F16 llama.cpp GPU (5.44), Gemma3-270M Q8_0 llama.cpp GPU (11), Gemma3-270M F16 llama.cpp GPU (6.2), SmolLM2-360M Q8_0 llama.cpp GPU (3.76), SmolLM2-360M F16 llama.cpp GPU (2.01), Qwen3-0.6B Q8_0 llama.cpp GPU (2.82), Qwen3-0.6B F16 llama.cpp GPU (1.43), Qwen3-1.7B Q8_0 llama.cpp GPU (0.88), Qwen3-1.7B F16 llama.cpp GPU (0.46), Qwen3-4B Q4_0 llama.cpp GPU (10.9)
- **Decode under 9 tokens/s (26):** Gemma3-270M Q4_0 llama.cpp GPU (7.09), Gemma3-270M Q4 MNN GPU (8.27), Gemma3-270M Q8_0 llama.cpp GPU (6.11), Gemma3-270M Q8 MNN GPU (8.35), Gemma3-270M F16 llama.cpp GPU (6.35), SmolLM2-360M Q8_0 llama.cpp GPU (6.17), SmolLM2-360M F16 llama.cpp GPU (6.34), Qwen3-0.6B Q4_0 llama.cpp GPU (3.49), Qwen3-0.6B Q8_0 llama.cpp GPU (4.35), Qwen3-0.6B Q8 MNN GPU (8.89), Qwen3-0.6B F16 llama.cpp GPU (4.5), Qwen3-1.7B Q4_0 llama.cpp GPU (2.58), Qwen3-1.7B Q8_0 llama.cpp GPU (3.24), Qwen3-1.7B Q8 MNN GPU (8.38), Qwen3-1.7B F16 llama.cpp CPU (6.88), Qwen3-1.7B F16 llama.cpp GPU (3.09), Qwen3.5-2B F16 llama.cpp CPU (6.07), Qwen3-4B Q4_0 llama.cpp CPU (8.93), Qwen3-4B Q4 MNN CPU (8.66), Qwen3-4B Q4_0 llama.cpp GPU (1.66), Qwen3-4B Q4 MNN GPU (6.33), Qwen3-4B Q8 MNN CPU (4.85), Qwen3-4B Q8 MNN GPU (0.71), Qwen3.5-4B Q4_0 llama.cpp CPU (8.01), Qwen3.5-4B Q4 MNN GPU (7.07), Qwen3.5-4B Q8 MNN GPU (3.96)
- **Energy over 15.7 J per request (23):** Gemma3-270M F16 llama.cpp GPU (15.8 J), SmolLM2-360M Q8_0 llama.cpp GPU (19.1 J), Qwen3.5-0.8B F16 llama.cpp CPU (18.9 J), Qwen3.5-0.8B F16 MNN CPU (16.4 J), Qwen3-1.7B Q4_0 llama.cpp GPU (21.8 J), Qwen3-1.7B Q8_0 llama.cpp CPU (21.4 J), Qwen3-1.7B Q8 MNN CPU (22.2 J), Qwen3-1.7B Q8 MNN GPU (18.4 J), Qwen3-1.7B F16 llama.cpp CPU (39.6 J), Qwen3.5-2B Q8_0 llama.cpp CPU (23.7 J), Qwen3.5-2B Q8 MNN CPU (21.3 J), Qwen3.5-2B Q8 MNN GPU (16.9 J), Qwen3.5-2B F16 llama.cpp CPU (43.5 J), Qwen3-4B Q4_0 llama.cpp CPU (29.5 J), Qwen3-4B Q4 MNN CPU (31.5 J), Qwen3-4B Q4_0 llama.cpp GPU (45.5 J), Qwen3-4B Q4 MNN GPU (26.4 J), Qwen3-4B Q8 MNN CPU (51.3 J), Qwen3-4B Q8 MNN GPU (76.6 J), Qwen3.5-4B Q4_0 llama.cpp CPU (33 J), Qwen3.5-4B Q4 MNN CPU (28.4 J), Qwen3.5-4B Q4 MNN GPU (23.4 J), Qwen3.5-4B Q8 MNN GPU (39.4 J)
- **No energy reading (5):** SmolLM2-360M F16 llama.cpp GPU, Qwen3-0.6B Q8_0 llama.cpp GPU, Qwen3-0.6B F16 llama.cpp GPU, Qwen3-1.7B Q8_0 llama.cpp GPU, Qwen3-1.7B F16 llama.cpp GPU
- **Cannot run on this phone (25):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B Q4_0 llama.cpp GPU (not run), Qwen3.5-0.8B Q8_0 llama.cpp GPU (not run), Qwen3.5-0.8B F16 llama.cpp GPU (not run), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN CPU (does not fit in RAM), Qwen3-1.7B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-2B Q4_0 llama.cpp GPU (not run), Qwen3.5-2B Q8_0 llama.cpp GPU (not run), Qwen3.5-2B F16 MNN CPU (does not fit in RAM), Qwen3.5-2B F16 llama.cpp GPU (not run), Qwen3.5-2B F16 MNN GPU (crash/error (exit 139)), Qwen3-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp GPU (crash/error (exit 1)), Qwen3-4B F16 llama.cpp CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 llama.cpp GPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (does not fit in RAM), Qwen3.5-4B Q4_0 llama.cpp GPU (not run), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3.5-4B Q8 MNN CPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp GPU (not run)

</details>

### H08

**Hard · Redmi 9A · topv2 · Reminders app quick add** (feature inside an app): parse a typed reminder in the reminders app. 17 prefilled + 40 answer tokens per request (876-token prefix cached); first token ≤ 0.5 s, answer done ≤ 3 s; 10 requests ≤ 0.5% of a charge a day.

Limits: peak memory ≤ 950 MB · prefill ≥ 34 tokens/s · decode ≥ 16 tokens/s · energy ≤ 34.7 J per request.

**Pick: SmolLM2-135M Q4, MNN, CPU** (167 MB, 36.5 / 16.3 tokens/s, 3.01 J). Kept 1 of 52 configurations (2%); 33 filtered out; 18 cannot run on this phone. The Factory's most accurate topv2 student (0.5990 exact match, Qwen3-4B-Instruct-2507 Q8_0) **does not fit** under these limits.

![H08](figures/scenarios/H08.png)

<details><summary>Kept pool (1), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| SmolLM2-135M Q4 MNN CPU **(pick)** | 167 | 36.5 | 16.3 | 3.01 |

</details>

<details><summary>Filtered out (33) and cannot run (18)</summary>

- **Peak memory over 950 MB (13):** Gemma3-270M F16 MNN CPU (1,683 MB), SmolLM2-360M F16 MNN CPU (1,630 MB), Qwen3-0.6B Q8_0 llama.cpp CPU (953 MB), Qwen3-0.6B Q8 MNN CPU (1,069 MB), Qwen3-0.6B F16 llama.cpp CPU (1,658 MB), Qwen3.5-0.8B Q8 MNN CPU (1,246 MB), Qwen3.5-0.8B F16 llama.cpp CPU (1,620 MB), Qwen3-1.7B Q4_0 llama.cpp CPU (1,386 MB), Qwen3-1.7B Q4 MNN CPU (1,589 MB), Qwen3-1.7B Q8 MNN CPU (2,403 MB), Qwen3.5-2B Q4_0 llama.cpp CPU (1,312 MB), Qwen3.5-2B Q4 MNN CPU (1,668 MB), Qwen3.5-2B Q8_0 llama.cpp CPU (2,121 MB)
- **Prefill under 34 tokens/s (29):** SmolLM2-135M Q4_0 llama.cpp CPU (11.6), SmolLM2-135M Q8_0 llama.cpp CPU (11.2), SmolLM2-135M Q8 MNN CPU (32.5), SmolLM2-135M F16 llama.cpp CPU (1.54), Gemma3-270M Q4_0 llama.cpp CPU (11.7), Gemma3-270M Q8_0 llama.cpp CPU (11.3), Gemma3-270M F16 llama.cpp CPU (1.64), SmolLM2-360M Q4_0 llama.cpp CPU (5.39), SmolLM2-360M Q4 MNN CPU (14.8), SmolLM2-360M Q8_0 llama.cpp CPU (5.14), SmolLM2-360M Q8 MNN CPU (12.7), SmolLM2-360M F16 llama.cpp CPU (0.54), SmolLM2-360M F16 MNN CPU (15.9), Qwen3-0.6B Q4_0 llama.cpp CPU (3.31), Qwen3-0.6B Q4 MNN CPU (11.4), Qwen3-0.6B Q8_0 llama.cpp CPU (3.18), Qwen3-0.6B Q8 MNN CPU (9.59), Qwen3-0.6B F16 llama.cpp CPU (0.38), Qwen3.5-0.8B Q4_0 llama.cpp CPU (4.59), Qwen3.5-0.8B Q4 MNN CPU (9.1), Qwen3.5-0.8B Q8_0 llama.cpp CPU (4.31), Qwen3.5-0.8B Q8 MNN CPU (7.75), Qwen3.5-0.8B F16 llama.cpp CPU (0.33), Qwen3-1.7B Q4_0 llama.cpp CPU (1.78), Qwen3-1.7B Q4 MNN CPU (4.75), Qwen3-1.7B Q8 MNN CPU (3.76), Qwen3.5-2B Q4_0 llama.cpp CPU (2.2), Qwen3.5-2B Q4 MNN CPU (4.58), Qwen3.5-2B Q8_0 llama.cpp CPU (2.03)
- **Decode under 16 tokens/s (33):** SmolLM2-135M Q4_0 llama.cpp CPU (5.76), SmolLM2-135M Q8_0 llama.cpp CPU (5.6), SmolLM2-135M Q8 MNN CPU (13.2), SmolLM2-135M F16 llama.cpp CPU (1.09), SmolLM2-135M F16 MNN CPU (8.17), Gemma3-270M Q4_0 llama.cpp CPU (4.65), Gemma3-270M Q4 MNN CPU (7.72), Gemma3-270M Q8_0 llama.cpp CPU (4.56), Gemma3-270M Q8 MNN CPU (6.71), Gemma3-270M F16 llama.cpp CPU (0.59), Gemma3-270M F16 MNN CPU (4.2), SmolLM2-360M Q4_0 llama.cpp CPU (2.95), SmolLM2-360M Q4 MNN CPU (8.58), SmolLM2-360M Q8_0 llama.cpp CPU (2.82), SmolLM2-360M Q8 MNN CPU (7.55), SmolLM2-360M F16 llama.cpp CPU (0.43), SmolLM2-360M F16 MNN CPU (4.1), Qwen3-0.6B Q4_0 llama.cpp CPU (1.68), Qwen3-0.6B Q4 MNN CPU (5.83), Qwen3-0.6B Q8_0 llama.cpp CPU (1.67), Qwen3-0.6B Q8 MNN CPU (5.35), Qwen3-0.6B F16 llama.cpp CPU (0.26), Qwen3.5-0.8B Q4_0 llama.cpp CPU (2.17), Qwen3.5-0.8B Q4 MNN CPU (5.82), Qwen3.5-0.8B Q8_0 llama.cpp CPU (2.2), Qwen3.5-0.8B Q8 MNN CPU (4.65), Qwen3.5-0.8B F16 llama.cpp CPU (0.21), Qwen3-1.7B Q4_0 llama.cpp CPU (1.07), Qwen3-1.7B Q4 MNN CPU (3.35), Qwen3-1.7B Q8 MNN CPU (2.49), Qwen3.5-2B Q4_0 llama.cpp CPU (1.24), Qwen3.5-2B Q4 MNN CPU (3.25), Qwen3.5-2B Q8_0 llama.cpp CPU (1.2)
- **Energy over 34.7 J per request (8):** SmolLM2-135M F16 llama.cpp CPU (37.9 J), Gemma3-270M F16 llama.cpp CPU (61.6 J), SmolLM2-360M F16 llama.cpp CPU (98.5 J), Qwen3-0.6B F16 llama.cpp CPU (156 J), Qwen3.5-0.8B F16 llama.cpp CPU (236 J), Qwen3-1.7B Q4_0 llama.cpp CPU (46.6 J), Qwen3.5-2B Q4_0 llama.cpp CPU (52.8 J), Qwen3.5-2B Q8_0 llama.cpp CPU (59.7 J)
- **Cannot run on this phone (18):** Qwen3-0.6B F16 MNN CPU (does not fit in RAM), Qwen3.5-0.8B F16 MNN CPU (does not fit in RAM), Qwen3-1.7B Q8_0 llama.cpp CPU (crash/error (exit 1)), Qwen3-1.7B F16 llama.cpp CPU (does not fit in RAM), Qwen3-1.7B F16 MNN CPU (does not fit in RAM), Qwen3.5-2B Q8 MNN CPU (does not fit in RAM), Qwen3.5-2B F16 llama.cpp CPU (does not fit in RAM), Qwen3.5-2B F16 MNN CPU (does not fit in RAM), Qwen3-4B Q4_0 llama.cpp CPU (does not fit in RAM), Qwen3-4B Q4 MNN CPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B F16 llama.cpp CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3.5-4B Q4_0 llama.cpp CPU (does not fit in RAM), Qwen3.5-4B Q4 MNN CPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3.5-4B Q8 MNN CPU (does not fit in RAM)

</details>

### H09

**Hard · Galaxy S23 · dialogsum · Dialer call summary** (feature inside an app): the phone's built-in dialer summarizes a short recorded call (from its transcript). 175 prefilled + 40 answer tokens per request (30-token prefix cached); first token ≤ 0.5 s, then ≥ 5 tokens/s; 3 requests ≤ 0.5% of a charge a day.

Limits: peak memory ≤ 1,024 MB · prefill ≥ 350 tokens/s · decode ≥ 5 tokens/s · energy ≤ 90 J per request.

**Pick: Qwen3.5-0.8B Q4, MNN, GPU** (712 MB, 454 / 46.1 tokens/s, 5.67 J). Kept 25 of 104 configurations (24%); 57 filtered out; 22 cannot run on this phone. The Factory's most accurate dialogsum student (0.4817 ROUGE-L, Qwen3-4B-Instruct-2507 Q8_0) **does not fit** under these limits.

![H09](figures/scenarios/H09.png)

<details><summary>Kept pool (25), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-0.8B Q4 MNN GPU **(pick)** | 712 | 454 | 46.1 | 5.67 |
| Qwen3-0.6B Q8 MNN CPU | 856 | 368 | 49.8 | 10.4 |
| Qwen3-0.6B Q8 MNN GPU | 1,005 | 540 | 8.45 | 9.57 |
| Qwen3-0.6B Q4 MNN CPU | 548 | 371 | 72.7 | 7.96 |
| Qwen3-0.6B Q4 MNN GPU | 696 | 559 | 9.74 | 8.09 |
| SmolLM2-360M F16 MNN CPU | 826 | 405 | 40.8 | 10.8 |
| SmolLM2-360M Q8 MNN CPU | 499 | 553 | 79.9 | 6.6 |
| SmolLM2-360M Q8 MNN GPU | 614 | 735 | 8.56 | 7.71 |
| SmolLM2-360M Q4 MNN CPU | 323 | 554 | 115 | 5.2 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 508 | 366 | 95.2 | 6.62 |
| SmolLM2-360M Q4 MNN GPU | 433 | 763 | 9.09 | 6.67 |
| Gemma3-270M Q8_0 llama.cpp CPU | 634 | 790 | 118 | 4.82 |
| Gemma3-270M Q8 MNN CPU | 567 | 1,465 | 82.2 | 5.14 |
| Gemma3-270M Q8 MNN GPU | 515 | 1,589 | 8.89 | 6.06 |
| Gemma3-270M Q4_0 llama.cpp CPU | 534 | 799 | 133 | 4.24 |
| Gemma3-270M Q4 MNN CPU | 273 | 1,511 | 108 | 4.05 |
| Gemma3-270M Q4 MNN GPU | 379 | 1,622 | 8.98 | 5.05 |
| SmolLM2-135M F16 MNN CPU | 340 | 976 | 112 | 4.15 |
| SmolLM2-135M Q8 MNN CPU | 230 | 1,509 | 175 | 2.91 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 326 | 786 | 169 | 3.52 |
| SmolLM2-135M Q8 MNN GPU | 329 | 1,753 | 9.09 | 5.04 |
| SmolLM2-135M Q4 MNN CPU | 162 | 1,518 | 224 | 2.42 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 220 | 793 | 204 | 3.08 |
| SmolLM2-135M Q4_0 llama.cpp GPU | 747 | 410 | 39.6 | 4.32 |
| SmolLM2-135M Q4 MNN GPU | 259 | 1,725 | 9.13 | 4.45 |

</details>

<details><summary>Filtered out (57) and cannot run (22)</summary>

- **Peak memory over 1,024 MB (49):** SmolLM2-135M F16 llama.cpp GPU (1,221 MB), Gemma3-270M Q4_0 llama.cpp GPU (1,498 MB), Gemma3-270M Q8_0 llama.cpp GPU (1,546 MB), Gemma3-270M F16 MNN CPU (1,487 MB), Gemma3-270M F16 llama.cpp GPU (2,486 MB), SmolLM2-360M Q8_0 llama.cpp GPU (1,324 MB), SmolLM2-360M F16 llama.cpp GPU (2,179 MB), Qwen3-0.6B Q4_0 llama.cpp GPU (1,506 MB), Qwen3-0.6B Q8_0 llama.cpp CPU (1,390 MB), Qwen3-0.6B Q8_0 llama.cpp GPU (1,970 MB), Qwen3-0.6B F16 llama.cpp CPU (1,626 MB), Qwen3-0.6B F16 MNN CPU (1,721 MB), Qwen3-0.6B F16 llama.cpp GPU (3,602 MB), Qwen3.5-0.8B Q4_0 llama.cpp CPU (1,114 MB), Qwen3.5-0.8B Q4_0 llama.cpp GPU (1,310 MB), Qwen3.5-0.8B Q8_0 llama.cpp CPU (1,734 MB), Qwen3.5-0.8B Q8 MNN CPU (1,345 MB), Qwen3.5-0.8B Q8_0 llama.cpp GPU (2,164 MB), Qwen3.5-0.8B Q8 MNN GPU (1,083 MB), Qwen3.5-0.8B F16 llama.cpp CPU (1,641 MB), Qwen3.5-0.8B F16 MNN CPU (3,135 MB), Qwen3.5-0.8B F16 llama.cpp GPU (5,376 MB), Qwen3-1.7B Q4_0 llama.cpp CPU (2,140 MB), Qwen3-1.7B Q4 MNN CPU (1,290 MB), Qwen3-1.7B Q4_0 llama.cpp GPU (3,069 MB), Qwen3-1.7B Q4 MNN GPU (1,443 MB), Qwen3-1.7B Q8_0 llama.cpp CPU (3,787 MB), Qwen3-1.7B Q8 MNN CPU (2,397 MB), Qwen3-1.7B Q8_0 llama.cpp GPU (4,429 MB), Qwen3-1.7B Q8 MNN GPU (2,309 MB), Qwen3-1.7B F16 llama.cpp CPU (4,196 MB), Qwen3-1.7B F16 llama.cpp GPU (7,795 MB), Qwen3.5-2B Q4_0 llama.cpp CPU (2,522 MB), Qwen3.5-2B Q4 MNN CPU (1,236 MB), Qwen3.5-2B Q4_0 llama.cpp GPU (2,247 MB), Qwen3.5-2B Q4 MNN GPU (1,458 MB), Qwen3.5-2B Q8_0 llama.cpp CPU (4,141 MB), Qwen3.5-2B Q8 MNN CPU (2,685 MB), Qwen3.5-2B Q8_0 llama.cpp GPU (3,650 MB), Qwen3.5-2B Q8 MNN GPU (3,315 MB), Qwen3.5-2B F16 llama.cpp CPU (3,907 MB), Qwen3-4B Q4_0 llama.cpp CPU (4,513 MB), Qwen3-4B Q4 MNN CPU (2,782 MB), Qwen3-4B Q4_0 llama.cpp GPU (5,400 MB), Qwen3-4B Q4 MNN GPU (2,966 MB), Qwen3.5-4B Q4_0 llama.cpp CPU (4,893 MB), Qwen3.5-4B Q4 MNN CPU (2,609 MB), Qwen3.5-4B Q4_0 llama.cpp GPU (3,775 MB), Qwen3.5-4B Q4 MNN GPU (3,033 MB)
- **Prefill under 350 tokens/s (54):** SmolLM2-135M Q8_0 llama.cpp GPU (25.8), SmolLM2-135M F16 llama.cpp CPU (120), SmolLM2-135M F16 llama.cpp GPU (23.3), Gemma3-270M Q8_0 llama.cpp GPU (26.8), Gemma3-270M F16 llama.cpp CPU (127), Gemma3-270M F16 llama.cpp GPU (24.4), SmolLM2-360M Q4_0 llama.cpp GPU (219), SmolLM2-360M Q8_0 llama.cpp CPU (348), SmolLM2-360M Q8_0 llama.cpp GPU (8.9), SmolLM2-360M F16 llama.cpp CPU (42.1), SmolLM2-360M F16 llama.cpp GPU (7.69), Qwen3-0.6B Q4_0 llama.cpp CPU (232), Qwen3-0.6B Q4_0 llama.cpp GPU (133), Qwen3-0.6B Q8_0 llama.cpp CPU (216), Qwen3-0.6B Q8_0 llama.cpp GPU (6.29), Qwen3-0.6B F16 llama.cpp CPU (29.6), Qwen3-0.6B F16 MNN CPU (240), Qwen3-0.6B F16 llama.cpp GPU (5.35), Qwen3.5-0.8B Q4_0 llama.cpp CPU (291), Qwen3.5-0.8B Q4 MNN CPU (273), Qwen3.5-0.8B Q4_0 llama.cpp GPU (157), Qwen3.5-0.8B Q8_0 llama.cpp CPU (260), Qwen3.5-0.8B Q8 MNN CPU (274), Qwen3.5-0.8B Q8_0 llama.cpp GPU (163), Qwen3.5-0.8B F16 llama.cpp CPU (26.4), Qwen3.5-0.8B F16 MNN CPU (217), Qwen3.5-0.8B F16 llama.cpp GPU (159), Qwen3-1.7B Q4_0 llama.cpp CPU (119), Qwen3-1.7B Q4 MNN CPU (138), Qwen3-1.7B Q4_0 llama.cpp GPU (107), Qwen3-1.7B Q4 MNN GPU (219), Qwen3-1.7B Q8_0 llama.cpp CPU (106), Qwen3-1.7B Q8 MNN CPU (132), Qwen3-1.7B Q8_0 llama.cpp GPU (2.05), Qwen3-1.7B Q8 MNN GPU (211), Qwen3-1.7B F16 llama.cpp CPU (9.25), Qwen3-1.7B F16 llama.cpp GPU (1.69), Qwen3.5-2B Q4_0 llama.cpp CPU (132), Qwen3.5-2B Q4 MNN CPU (134), Qwen3.5-2B Q4_0 llama.cpp GPU (109), Qwen3.5-2B Q4 MNN GPU (252), Qwen3.5-2B Q8_0 llama.cpp CPU (112), Qwen3.5-2B Q8 MNN CPU (128), Qwen3.5-2B Q8_0 llama.cpp GPU (113), Qwen3.5-2B Q8 MNN GPU (203), Qwen3.5-2B F16 llama.cpp CPU (9.4), Qwen3-4B Q4_0 llama.cpp CPU (44.5), Qwen3-4B Q4 MNN CPU (53.5), Qwen3-4B Q4_0 llama.cpp GPU (40.4), Qwen3-4B Q4 MNN GPU (88.4), Qwen3.5-4B Q4_0 llama.cpp CPU (50.8), Qwen3.5-4B Q4 MNN CPU (49.9), Qwen3.5-4B Q4_0 llama.cpp GPU (47.5), Qwen3.5-4B Q4 MNN GPU (115)
- **Energy over 90 J per request (6):** Qwen3-0.6B Q8_0 llama.cpp GPU (102 J), Qwen3-0.6B F16 llama.cpp GPU (127 J), Qwen3-1.7B Q8_0 llama.cpp GPU (270 J), Qwen3-1.7B F16 llama.cpp CPU (139 J), Qwen3-1.7B F16 llama.cpp GPU (405 J), Qwen3.5-2B F16 llama.cpp CPU (133 J)
- **No energy reading (1):** Qwen3.5-0.8B Q4_0 llama.cpp CPU
- **Cannot run on this phone (22):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN CPU (does not fit in RAM), Qwen3-1.7B F16 MNN GPU (does not fit in RAM), Qwen3.5-2B F16 MNN CPU (does not fit in RAM), Qwen3.5-2B F16 llama.cpp GPU (crash/error (exit 1)), Qwen3.5-2B F16 MNN GPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp GPU (does not fit in RAM), Qwen3-4B Q8 MNN GPU (does not fit in RAM), Qwen3-4B F16 llama.cpp CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 llama.cpp GPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3.5-4B Q8 MNN CPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp GPU (does not fit in RAM), Qwen3.5-4B Q8 MNN GPU (does not fit in RAM)

</details>

### H10

**Hard · OnePlus 8 Pro · ner_bc5cdr · Paper reader app** (dedicated app): highlight drug and disease names in abstracts, sentence by sentence, as the user reads. 32 prefilled + 45 answer tokens per request (40-token prefix cached); first token ≤ 1 s, answer done ≤ 5 s; 200 requests ≤ 2% of a charge a day.

Limits: peak memory ≤ 4,600 MB · prefill ≥ 32 tokens/s · decode ≥ 12 tokens/s · energy ≤ 6.26 J per request.

**Pick: Qwen3.5-0.8B Q4, MNN, GPU** (583 MB, 207 / 24.1 tokens/s, 5.66 J). Kept 14 of 104 configurations (13%); 65 filtered out; 25 cannot run on this phone. The Factory's most accurate ner_bc5cdr student (0.8301 span F1, Qwen3.5-0.8B Q4_K_M) fits under these limits.

![H10](figures/scenarios/H10.png)

<details><summary>Kept pool (14), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-0.8B Q4 MNN GPU **(pick)** | 583 | 207 | 24.1 | 5.66 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 509 | 379 | 71.7 | 4.74 |
| SmolLM2-360M Q4 MNN CPU | 312 | 326 | 67.6 | 4.7 |
| Gemma3-270M Q8_0 llama.cpp CPU | 634 | 1,013 | 70.4 | 4.76 |
| Gemma3-270M Q8 MNN CPU | 395 | 926 | 46.2 | 6.03 |
| Gemma3-270M Q4_0 llama.cpp CPU | 534 | 1,015 | 84.3 | 3.84 |
| Gemma3-270M Q4 MNN CPU | 261 | 898 | 65.3 | 4.29 |
| SmolLM2-135M F16 llama.cpp CPU | 310 | 448 | 75.5 | 4.81 |
| SmolLM2-135M F16 MNN CPU | 458 | 722 | 66 | 4.71 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 326 | 917 | 116 | 2.91 |
| SmolLM2-135M Q8 MNN CPU | 217 | 867 | 95 | 3.02 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 220 | 919 | 150 | 2.18 |
| SmolLM2-135M Q4 MNN CPU | 152 | 836 | 138 | 2.09 |
| SmolLM2-135M Q4_0 llama.cpp GPU | 681 | 105 | 13.3 | 5.76 |

</details>

<details><summary>Filtered out (65) and cannot run (25)</summary>

- **Peak memory over 4,600 MB (5):** Qwen3-1.7B F16 llama.cpp GPU (4,908 MB), Qwen3-4B Q4_0 llama.cpp GPU (5,216 MB), Qwen3-4B Q8 MNN CPU (5,065 MB), Qwen3.5-4B Q4_0 llama.cpp CPU (5,264 MB), Qwen3.5-4B Q8 MNN GPU (5,968 MB)
- **Prefill under 32 tokens/s (18):** SmolLM2-135M Q8_0 llama.cpp GPU (11.4), SmolLM2-135M F16 llama.cpp GPU (5.44), Gemma3-270M Q8_0 llama.cpp GPU (11), Gemma3-270M F16 llama.cpp GPU (6.2), SmolLM2-360M Q8_0 llama.cpp GPU (3.76), SmolLM2-360M F16 llama.cpp GPU (2.01), Qwen3-0.6B Q8_0 llama.cpp GPU (2.82), Qwen3-0.6B F16 llama.cpp GPU (1.43), Qwen3-1.7B Q4_0 llama.cpp GPU (28.9), Qwen3-1.7B Q8_0 llama.cpp GPU (0.88), Qwen3-1.7B F16 llama.cpp CPU (27.4), Qwen3-1.7B F16 llama.cpp GPU (0.46), Qwen3.5-2B F16 llama.cpp CPU (28.2), Qwen3-4B Q4_0 llama.cpp GPU (10.9), Qwen3-4B Q4 MNN GPU (31.1), Qwen3-4B Q8 MNN CPU (31), Qwen3-4B Q8 MNN GPU (26.4), Qwen3.5-4B Q4 MNN CPU (29.6)
- **Decode under 12 tokens/s (40):** SmolLM2-135M Q4 MNN GPU (9.88), SmolLM2-135M Q8_0 llama.cpp GPU (9.26), SmolLM2-135M Q8 MNN GPU (9.84), SmolLM2-135M F16 llama.cpp GPU (9.81), Gemma3-270M Q4_0 llama.cpp GPU (7.09), Gemma3-270M Q4 MNN GPU (8.27), Gemma3-270M Q8_0 llama.cpp GPU (6.11), Gemma3-270M Q8 MNN GPU (8.35), Gemma3-270M F16 llama.cpp GPU (6.35), SmolLM2-360M Q4_0 llama.cpp GPU (9.02), SmolLM2-360M Q4 MNN GPU (9.3), SmolLM2-360M Q8_0 llama.cpp GPU (6.17), SmolLM2-360M Q8 MNN GPU (9.25), SmolLM2-360M F16 llama.cpp GPU (6.34), Qwen3-0.6B Q4_0 llama.cpp GPU (3.49), Qwen3-0.6B Q4 MNN GPU (9.15), Qwen3-0.6B Q8_0 llama.cpp GPU (4.35), Qwen3-0.6B Q8 MNN GPU (8.89), Qwen3-0.6B F16 llama.cpp GPU (4.5), Qwen3-1.7B Q4_0 llama.cpp GPU (2.58), Qwen3-1.7B Q4 MNN GPU (9.06), Qwen3-1.7B Q8 MNN CPU (10.9), Qwen3-1.7B Q8_0 llama.cpp GPU (3.24), Qwen3-1.7B Q8 MNN GPU (8.38), Qwen3-1.7B F16 llama.cpp CPU (6.88), Qwen3-1.7B F16 llama.cpp GPU (3.09), Qwen3.5-2B Q8_0 llama.cpp CPU (10.6), Qwen3.5-2B Q8 MNN CPU (11.2), Qwen3.5-2B Q8 MNN GPU (9.33), Qwen3.5-2B F16 llama.cpp CPU (6.07), Qwen3-4B Q4_0 llama.cpp CPU (8.93), Qwen3-4B Q4 MNN CPU (8.66), Qwen3-4B Q4_0 llama.cpp GPU (1.66), Qwen3-4B Q4 MNN GPU (6.33), Qwen3-4B Q8 MNN CPU (4.85), Qwen3-4B Q8 MNN GPU (0.71), Qwen3.5-4B Q4_0 llama.cpp CPU (8.01), Qwen3.5-4B Q4 MNN CPU (9.25), Qwen3.5-4B Q4 MNN GPU (7.07), Qwen3.5-4B Q8 MNN GPU (3.96)
- **Energy over 6.26 J per request (57):** SmolLM2-135M Q8_0 llama.cpp GPU (11.7 J), SmolLM2-135M F16 llama.cpp GPU (18 J), Gemma3-270M Q4_0 llama.cpp GPU (8.94 J), Gemma3-270M Q8_0 llama.cpp GPU (15 J), Gemma3-270M Q8 MNN GPU (6.36 J), Gemma3-270M F16 llama.cpp CPU (7.88 J), Gemma3-270M F16 MNN CPU (9.17 J), Gemma3-270M F16 llama.cpp GPU (21.4 J), SmolLM2-360M Q4_0 llama.cpp GPU (8.43 J), SmolLM2-360M Q4 MNN GPU (6.29 J), SmolLM2-360M Q8_0 llama.cpp CPU (6.52 J), SmolLM2-360M Q8 MNN CPU (6.94 J), SmolLM2-360M Q8_0 llama.cpp GPU (26.4 J), SmolLM2-360M Q8 MNN GPU (7.67 J), SmolLM2-360M F16 llama.cpp CPU (11.8 J), SmolLM2-360M F16 MNN CPU (11.5 J), Qwen3-0.6B Q4_0 llama.cpp CPU (7.75 J), Qwen3-0.6B Q4 MNN CPU (7.22 J), Qwen3-0.6B Q4_0 llama.cpp GPU (17.5 J), Qwen3-0.6B Q4 MNN GPU (7.71 J), Qwen3-0.6B Q8_0 llama.cpp CPU (10.3 J), Qwen3-0.6B Q8 MNN CPU (11.2 J), Qwen3-0.6B Q8 MNN GPU (10.5 J), Qwen3-0.6B F16 llama.cpp CPU (19.5 J), Qwen3-0.6B F16 MNN CPU (18.3 J), Qwen3.5-0.8B Q4_0 llama.cpp CPU (10.2 J), Qwen3.5-0.8B Q4 MNN CPU (7.04 J), Qwen3.5-0.8B Q8_0 llama.cpp CPU (14.2 J), Qwen3.5-0.8B Q8 MNN CPU (11.5 J), Qwen3.5-0.8B Q8 MNN GPU (9.38 J), Qwen3.5-0.8B F16 llama.cpp CPU (24.6 J), Qwen3.5-0.8B F16 MNN CPU (21.2 J), Qwen3-1.7B Q4_0 llama.cpp CPU (17.8 J), Qwen3-1.7B Q4 MNN CPU (18.1 J), Qwen3-1.7B Q4_0 llama.cpp GPU (28.3 J), Qwen3-1.7B Q4 MNN GPU (15.8 J), Qwen3-1.7B Q8_0 llama.cpp CPU (27.7 J), Qwen3-1.7B Q8 MNN CPU (28.8 J), Qwen3-1.7B Q8 MNN GPU (23.8 J), Qwen3-1.7B F16 llama.cpp CPU (51.8 J), Qwen3.5-2B Q4_0 llama.cpp CPU (20.2 J), Qwen3.5-2B Q4 MNN CPU (16.6 J), Qwen3.5-2B Q4 MNN GPU (12.9 J), Qwen3.5-2B Q8_0 llama.cpp CPU (30.8 J), Qwen3.5-2B Q8 MNN CPU (27.6 J), Qwen3.5-2B Q8 MNN GPU (21.8 J), Qwen3.5-2B F16 llama.cpp CPU (56.8 J), Qwen3-4B Q4_0 llama.cpp CPU (38.5 J), Qwen3-4B Q4 MNN CPU (41.2 J), Qwen3-4B Q4_0 llama.cpp GPU (59.3 J), Qwen3-4B Q4 MNN GPU (34.3 J), Qwen3-4B Q8 MNN CPU (66.7 J), Qwen3-4B Q8 MNN GPU (98.9 J), Qwen3.5-4B Q4_0 llama.cpp CPU (42.9 J), Qwen3.5-4B Q4 MNN CPU (37.1 J), Qwen3.5-4B Q4 MNN GPU (30.3 J), Qwen3.5-4B Q8 MNN GPU (50.9 J)
- **No energy reading (5):** SmolLM2-360M F16 llama.cpp GPU, Qwen3-0.6B Q8_0 llama.cpp GPU, Qwen3-0.6B F16 llama.cpp GPU, Qwen3-1.7B Q8_0 llama.cpp GPU, Qwen3-1.7B F16 llama.cpp GPU
- **Cannot run on this phone (25):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B Q4_0 llama.cpp GPU (not run), Qwen3.5-0.8B Q8_0 llama.cpp GPU (not run), Qwen3.5-0.8B F16 llama.cpp GPU (not run), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN CPU (does not fit in RAM), Qwen3-1.7B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-2B Q4_0 llama.cpp GPU (not run), Qwen3.5-2B Q8_0 llama.cpp GPU (not run), Qwen3.5-2B F16 MNN CPU (does not fit in RAM), Qwen3.5-2B F16 llama.cpp GPU (not run), Qwen3.5-2B F16 MNN GPU (crash/error (exit 139)), Qwen3-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp GPU (crash/error (exit 1)), Qwen3-4B F16 llama.cpp CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 llama.cpp GPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (does not fit in RAM), Qwen3.5-4B Q4_0 llama.cpp GPU (not run), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3.5-4B Q8 MNN CPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp GPU (not run)

</details>

### H11

**Hard · OnePlus 15 · clinc150 · Banking app assistant** (feature inside an app): route a typed question in a bank's assistant chat to the right flow; non-banking intents are answered as out-of-scope. 515 prefilled + 4 answer tokens per request (540-token prefix cached); first token ≤ 0.5 s, answer done ≤ 3 s; 1 requests ≤ 0.5% of a charge a day.

Limits: peak memory ≤ 1,024 MB · prefill ≥ 1,030 tokens/s · decode ≥ 2 tokens/s · energy ≤ 506 J per request.

**Pick: Qwen3.5-0.8B Q4, MNN, GPU** (739 MB, 1,292 / 75.9 tokens/s, 1.7 J). Kept 17 of 104 configurations (16%); 76 filtered out; 11 cannot run on this phone. The Factory's most accurate clinc150 student (0.9372 macro-F1, Qwen3-4B-Instruct-2507 Q8_0) **does not fit** under these limits.

![H11](figures/scenarios/H11.png)

<details><summary>Kept pool (17), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-0.8B Q4 MNN GPU **(pick)** | 739 | 1,292 | 75.9 | 1.7 |
| Qwen3-0.6B Q4 MNN GPU | 767 | 1,252 | 32 | 1.86 |
| SmolLM2-360M Q8 MNN GPU | 645 | 1,562 | 37 | 1.5 |
| SmolLM2-360M Q4 MNN GPU | 465 | 1,653 | 39.3 | 1.53 |
| Gemma3-270M Q8_0 llama.cpp CPU | 636 | 1,105 | 169 | 1.08 |
| Gemma3-270M Q8 MNN CPU | 696 | 1,329 | 101 | 0.985 |
| Gemma3-270M Q8 MNN GPU | 526 | 3,614 | 23.8 | 0.64 |
| Gemma3-270M Q4_0 llama.cpp CPU | 536 | 1,090 | 186 | 0.978 |
| Gemma3-270M Q4 MNN CPU | 287 | 1,278 | 116 | 0.779 |
| Gemma3-270M Q4 MNN GPU | 393 | 3,889 | 27.4 | 0.619 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 338 | 1,045 | 226 | 0.758 |
| SmolLM2-135M Q8 MNN CPU | 250 | 1,087 | 185 | 0.889 |
| SmolLM2-135M Q8_0 llama.cpp GPU | 858 | 1,896 | 99.3 | 0.856 |
| SmolLM2-135M Q8 MNN GPU | 354 | 3,626 | 40 | 0.615 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 232 | 1,032 | 261 | 0.732 |
| SmolLM2-135M Q4_0 llama.cpp GPU | 803 | 3,634 | 93.2 | 0.671 |
| SmolLM2-135M Q4 MNN GPU | 286 | 3,666 | 42.2 | 0.582 |

</details>

<details><summary>Filtered out (76) and cannot run (11)</summary>

- **Peak memory over 1,024 MB (63):** SmolLM2-135M F16 llama.cpp GPU (1,277 MB), Gemma3-270M Q4_0 llama.cpp GPU (1,540 MB), Gemma3-270M Q8_0 llama.cpp GPU (1,592 MB), Gemma3-270M F16 MNN CPU (1,529 MB), Gemma3-270M F16 llama.cpp GPU (2,536 MB), SmolLM2-360M Q4_0 llama.cpp GPU (1,030 MB), SmolLM2-360M Q8_0 llama.cpp GPU (1,348 MB), SmolLM2-360M F16 MNN CPU (1,056 MB), SmolLM2-360M F16 llama.cpp GPU (2,246 MB), Qwen3-0.6B Q4_0 llama.cpp GPU (1,612 MB), Qwen3-0.6B Q8_0 llama.cpp CPU (1,351 MB), Qwen3-0.6B Q8 MNN CPU (1,088 MB), Qwen3-0.6B Q8_0 llama.cpp GPU (2,077 MB), Qwen3-0.6B Q8 MNN GPU (1,062 MB), Qwen3-0.6B F16 llama.cpp CPU (1,686 MB), Qwen3-0.6B F16 MNN CPU (2,141 MB), Qwen3-0.6B F16 llama.cpp GPU (4,524 MB), Qwen3.5-0.8B Q4_0 llama.cpp CPU (1,121 MB), Qwen3.5-0.8B Q4_0 llama.cpp GPU (1,890 MB), Qwen3.5-0.8B Q8_0 llama.cpp CPU (1,742 MB), Qwen3.5-0.8B Q8_0 llama.cpp GPU (2,280 MB), Qwen3.5-0.8B Q8 MNN GPU (1,115 MB), Qwen3.5-0.8B F16 llama.cpp CPU (1,647 MB), Qwen3.5-0.8B F16 MNN CPU (3,075 MB), Qwen3.5-0.8B F16 llama.cpp GPU (4,691 MB), Qwen3-1.7B Q4_0 llama.cpp CPU (2,200 MB), Qwen3-1.7B Q4 MNN CPU (1,345 MB), Qwen3-1.7B Q4_0 llama.cpp GPU (3,173 MB), Qwen3-1.7B Q4 MNN GPU (1,503 MB), Qwen3-1.7B Q8_0 llama.cpp CPU (3,580 MB), Qwen3-1.7B Q8 MNN CPU (2,776 MB), Qwen3-1.7B Q8_0 llama.cpp GPU (5,229 MB), Qwen3-1.7B Q8 MNN GPU (2,539 MB), Qwen3-1.7B F16 llama.cpp CPU (4,174 MB), Qwen3-1.7B F16 MNN CPU (5,280 MB), Qwen3-1.7B F16 llama.cpp GPU (11,422 MB), Qwen3.5-2B Q4_0 llama.cpp CPU (2,529 MB), Qwen3.5-2B Q4 MNN CPU (1,518 MB), Qwen3.5-2B Q4_0 llama.cpp GPU (2,986 MB), Qwen3.5-2B Q4 MNN GPU (1,477 MB), Qwen3.5-2B Q8_0 llama.cpp CPU (4,148 MB), Qwen3.5-2B Q8 MNN CPU (2,213 MB), Qwen3.5-2B Q8_0 llama.cpp GPU (4,163 MB), Qwen3.5-2B Q8 MNN GPU (2,817 MB), Qwen3.5-2B F16 llama.cpp CPU (3,913 MB), Qwen3.5-2B F16 MNN CPU (6,481 MB), Qwen3.5-2B F16 llama.cpp GPU (10,045 MB), Qwen3-4B Q4_0 llama.cpp CPU (4,638 MB), Qwen3-4B Q4 MNN CPU (2,849 MB), Qwen3-4B Q4_0 llama.cpp GPU (5,724 MB), Qwen3-4B Q4 MNN GPU (3,041 MB), Qwen3-4B Q8_0 llama.cpp CPU (8,792 MB), Qwen3-4B Q8_0 llama.cpp GPU (9,621 MB), Qwen3-4B Q8 MNN GPU (5,052 MB), Qwen3-4B F16 llama.cpp CPU (8,289 MB), Qwen3-4B F16 llama.cpp GPU (18,273 MB), Qwen3.5-4B Q4_0 llama.cpp CPU (5,280 MB), Qwen3.5-4B Q4 MNN CPU (2,626 MB), Qwen3.5-4B Q4_0 llama.cpp GPU (4,650 MB), Qwen3.5-4B Q4 MNN GPU (3,057 MB), Qwen3.5-4B Q8 MNN CPU (5,372 MB), Qwen3.5-4B Q8_0 llama.cpp GPU (6,423 MB), Qwen3.5-4B Q8 MNN GPU (5,603 MB)
- **Prefill under 1,030 tokens/s (67):** SmolLM2-135M Q4 MNN CPU (1,027), SmolLM2-135M F16 llama.cpp CPU (260), SmolLM2-135M F16 MNN CPU (845), Gemma3-270M F16 llama.cpp CPU (282), Gemma3-270M F16 MNN CPU (861), SmolLM2-360M Q4_0 llama.cpp CPU (456), SmolLM2-360M Q4 MNN CPU (488), SmolLM2-360M Q8_0 llama.cpp CPU (472), SmolLM2-360M Q8 MNN CPU (524), SmolLM2-360M Q8_0 llama.cpp GPU (679), SmolLM2-360M F16 llama.cpp CPU (95.5), SmolLM2-360M F16 MNN CPU (326), SmolLM2-360M F16 llama.cpp GPU (901), Qwen3-0.6B Q4_0 llama.cpp CPU (309), Qwen3-0.6B Q4 MNN CPU (398), Qwen3-0.6B Q8_0 llama.cpp CPU (315), Qwen3-0.6B Q8 MNN CPU (424), Qwen3-0.6B Q8_0 llama.cpp GPU (472), Qwen3-0.6B F16 llama.cpp CPU (67.2), Qwen3-0.6B F16 MNN CPU (184), Qwen3-0.6B F16 llama.cpp GPU (627), Qwen3.5-0.8B Q4_0 llama.cpp CPU (307), Qwen3.5-0.8B Q4 MNN CPU (337), Qwen3.5-0.8B Q8_0 llama.cpp CPU (316), Qwen3.5-0.8B Q8 MNN CPU (356), Qwen3.5-0.8B Q8 MNN GPU (982), Qwen3.5-0.8B F16 llama.cpp CPU (61), Qwen3.5-0.8B F16 MNN CPU (250), Qwen3.5-0.8B F16 llama.cpp GPU (847), Qwen3-1.7B Q4_0 llama.cpp CPU (144), Qwen3-1.7B Q4 MNN CPU (103), Qwen3-1.7B Q4_0 llama.cpp GPU (729), Qwen3-1.7B Q4 MNN GPU (486), Qwen3-1.7B Q8_0 llama.cpp CPU (150), Qwen3-1.7B Q8 MNN CPU (136), Qwen3-1.7B Q8_0 llama.cpp GPU (164), Qwen3-1.7B Q8 MNN GPU (443), Qwen3-1.7B F16 llama.cpp CPU (15.9), Qwen3-1.7B F16 MNN CPU (79.4), Qwen3-1.7B F16 llama.cpp GPU (225), Qwen3.5-2B Q4_0 llama.cpp CPU (150), Qwen3.5-2B Q4 MNN CPU (158), Qwen3.5-2B Q4_0 llama.cpp GPU (641), Qwen3.5-2B Q4 MNN GPU (669), Qwen3.5-2B Q8_0 llama.cpp CPU (159), Qwen3.5-2B Q8 MNN CPU (169), Qwen3.5-2B Q8_0 llama.cpp GPU (551), Qwen3.5-2B Q8 MNN GPU (458), Qwen3.5-2B F16 llama.cpp CPU (23.5), Qwen3.5-2B F16 MNN CPU (113), Qwen3.5-2B F16 llama.cpp GPU (437), Qwen3-4B Q4_0 llama.cpp CPU (56.4), Qwen3-4B Q4 MNN CPU (41), Qwen3-4B Q4_0 llama.cpp GPU (315), Qwen3-4B Q4 MNN GPU (191), Qwen3-4B Q8_0 llama.cpp CPU (58.8), Qwen3-4B Q8_0 llama.cpp GPU (63.7), Qwen3-4B Q8 MNN GPU (180), Qwen3-4B F16 llama.cpp CPU (8.93), Qwen3-4B F16 llama.cpp GPU (88.2), Qwen3.5-4B Q4_0 llama.cpp CPU (59.8), Qwen3.5-4B Q4 MNN CPU (62.5), Qwen3.5-4B Q4_0 llama.cpp GPU (281), Qwen3.5-4B Q4 MNN GPU (275), Qwen3.5-4B Q8 MNN CPU (67.6), Qwen3.5-4B Q8_0 llama.cpp GPU (240), Qwen3.5-4B Q8 MNN GPU (204)
- **Cannot run on this phone (11):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-2B F16 MNN GPU (crash/error (exit 139)), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM)

</details>

### H12

**Hard · Redmi 9A · topv2 · Smartwatch command relay** (background service): parse reminder and weather commands relayed from a paired watch. 17 prefilled + 40 answer tokens per request (876-token prefix cached); first token ≤ 1 s, answer done ≤ 5 s; 30 requests ≤ 1% of a charge a day.

Limits: peak memory ≤ 512 MB · prefill ≥ 17 tokens/s · decode ≥ 10 tokens/s · energy ≤ 23.2 J per request.

**Pick: SmolLM2-135M Q8, MNN, CPU** (234 MB, 32.5 / 13.2 tokens/s, 3.64 J). Kept 2 of 52 configurations (4%); 32 filtered out; 18 cannot run on this phone. The Factory's most accurate topv2 student (0.5990 exact match, Qwen3-4B-Instruct-2507 Q8_0) **does not fit** under these limits.

![H12](figures/scenarios/H12.png)

<details><summary>Kept pool (2), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| SmolLM2-135M Q8 MNN CPU **(pick)** | 234 | 32.5 | 13.2 | 3.64 |
| SmolLM2-135M Q4 MNN CPU | 167 | 36.5 | 16.3 | 3.01 |

</details>

<details><summary>Filtered out (32) and cannot run (18)</summary>

- **Peak memory over 512 MB (23):** SmolLM2-135M F16 MNN CPU (646 MB), Gemma3-270M Q8 MNN CPU (746 MB), Gemma3-270M F16 llama.cpp CPU (591 MB), Gemma3-270M F16 MNN CPU (1,683 MB), SmolLM2-360M Q8 MNN CPU (525 MB), SmolLM2-360M F16 llama.cpp CPU (790 MB), SmolLM2-360M F16 MNN CPU (1,630 MB), Qwen3-0.6B Q4_0 llama.cpp CPU (618 MB), Qwen3-0.6B Q4 MNN CPU (719 MB), Qwen3-0.6B Q8_0 llama.cpp CPU (953 MB), Qwen3-0.6B Q8 MNN CPU (1,069 MB), Qwen3-0.6B F16 llama.cpp CPU (1,658 MB), Qwen3.5-0.8B Q4_0 llama.cpp CPU (604 MB), Qwen3.5-0.8B Q4 MNN CPU (720 MB), Qwen3.5-0.8B Q8_0 llama.cpp CPU (915 MB), Qwen3.5-0.8B Q8 MNN CPU (1,246 MB), Qwen3.5-0.8B F16 llama.cpp CPU (1,620 MB), Qwen3-1.7B Q4_0 llama.cpp CPU (1,386 MB), Qwen3-1.7B Q4 MNN CPU (1,589 MB), Qwen3-1.7B Q8 MNN CPU (2,403 MB), Qwen3.5-2B Q4_0 llama.cpp CPU (1,312 MB), Qwen3.5-2B Q4 MNN CPU (1,668 MB), Qwen3.5-2B Q8_0 llama.cpp CPU (2,121 MB)
- **Prefill under 17 tokens/s (28):** SmolLM2-135M Q4_0 llama.cpp CPU (11.6), SmolLM2-135M Q8_0 llama.cpp CPU (11.2), SmolLM2-135M F16 llama.cpp CPU (1.54), Gemma3-270M Q4_0 llama.cpp CPU (11.7), Gemma3-270M Q8_0 llama.cpp CPU (11.3), Gemma3-270M F16 llama.cpp CPU (1.64), SmolLM2-360M Q4_0 llama.cpp CPU (5.39), SmolLM2-360M Q4 MNN CPU (14.8), SmolLM2-360M Q8_0 llama.cpp CPU (5.14), SmolLM2-360M Q8 MNN CPU (12.7), SmolLM2-360M F16 llama.cpp CPU (0.54), SmolLM2-360M F16 MNN CPU (15.9), Qwen3-0.6B Q4_0 llama.cpp CPU (3.31), Qwen3-0.6B Q4 MNN CPU (11.4), Qwen3-0.6B Q8_0 llama.cpp CPU (3.18), Qwen3-0.6B Q8 MNN CPU (9.59), Qwen3-0.6B F16 llama.cpp CPU (0.38), Qwen3.5-0.8B Q4_0 llama.cpp CPU (4.59), Qwen3.5-0.8B Q4 MNN CPU (9.1), Qwen3.5-0.8B Q8_0 llama.cpp CPU (4.31), Qwen3.5-0.8B Q8 MNN CPU (7.75), Qwen3.5-0.8B F16 llama.cpp CPU (0.33), Qwen3-1.7B Q4_0 llama.cpp CPU (1.78), Qwen3-1.7B Q4 MNN CPU (4.75), Qwen3-1.7B Q8 MNN CPU (3.76), Qwen3.5-2B Q4_0 llama.cpp CPU (2.2), Qwen3.5-2B Q4 MNN CPU (4.58), Qwen3.5-2B Q8_0 llama.cpp CPU (2.03)
- **Decode under 10 tokens/s (32):** SmolLM2-135M Q4_0 llama.cpp CPU (5.76), SmolLM2-135M Q8_0 llama.cpp CPU (5.6), SmolLM2-135M F16 llama.cpp CPU (1.09), SmolLM2-135M F16 MNN CPU (8.17), Gemma3-270M Q4_0 llama.cpp CPU (4.65), Gemma3-270M Q4 MNN CPU (7.72), Gemma3-270M Q8_0 llama.cpp CPU (4.56), Gemma3-270M Q8 MNN CPU (6.71), Gemma3-270M F16 llama.cpp CPU (0.59), Gemma3-270M F16 MNN CPU (4.2), SmolLM2-360M Q4_0 llama.cpp CPU (2.95), SmolLM2-360M Q4 MNN CPU (8.58), SmolLM2-360M Q8_0 llama.cpp CPU (2.82), SmolLM2-360M Q8 MNN CPU (7.55), SmolLM2-360M F16 llama.cpp CPU (0.43), SmolLM2-360M F16 MNN CPU (4.1), Qwen3-0.6B Q4_0 llama.cpp CPU (1.68), Qwen3-0.6B Q4 MNN CPU (5.83), Qwen3-0.6B Q8_0 llama.cpp CPU (1.67), Qwen3-0.6B Q8 MNN CPU (5.35), Qwen3-0.6B F16 llama.cpp CPU (0.26), Qwen3.5-0.8B Q4_0 llama.cpp CPU (2.17), Qwen3.5-0.8B Q4 MNN CPU (5.82), Qwen3.5-0.8B Q8_0 llama.cpp CPU (2.2), Qwen3.5-0.8B Q8 MNN CPU (4.65), Qwen3.5-0.8B F16 llama.cpp CPU (0.21), Qwen3-1.7B Q4_0 llama.cpp CPU (1.07), Qwen3-1.7B Q4 MNN CPU (3.35), Qwen3-1.7B Q8 MNN CPU (2.49), Qwen3.5-2B Q4_0 llama.cpp CPU (1.24), Qwen3.5-2B Q4 MNN CPU (3.25), Qwen3.5-2B Q8_0 llama.cpp CPU (1.2)
- **Energy over 23.2 J per request (13):** SmolLM2-135M F16 llama.cpp CPU (37.9 J), Gemma3-270M F16 llama.cpp CPU (61.6 J), SmolLM2-360M F16 llama.cpp CPU (98.5 J), Qwen3-0.6B Q4_0 llama.cpp CPU (25.1 J), Qwen3-0.6B Q8_0 llama.cpp CPU (29.2 J), Qwen3-0.6B F16 llama.cpp CPU (156 J), Qwen3.5-0.8B Q4_0 llama.cpp CPU (27.1 J), Qwen3.5-0.8B Q8_0 llama.cpp CPU (31.6 J), Qwen3.5-0.8B F16 llama.cpp CPU (236 J), Qwen3-1.7B Q4_0 llama.cpp CPU (46.6 J), Qwen3-1.7B Q8 MNN CPU (31.4 J), Qwen3.5-2B Q4_0 llama.cpp CPU (52.8 J), Qwen3.5-2B Q8_0 llama.cpp CPU (59.7 J)
- **Cannot run on this phone (18):** Qwen3-0.6B F16 MNN CPU (does not fit in RAM), Qwen3.5-0.8B F16 MNN CPU (does not fit in RAM), Qwen3-1.7B Q8_0 llama.cpp CPU (crash/error (exit 1)), Qwen3-1.7B F16 llama.cpp CPU (does not fit in RAM), Qwen3-1.7B F16 MNN CPU (does not fit in RAM), Qwen3.5-2B Q8 MNN CPU (does not fit in RAM), Qwen3.5-2B F16 llama.cpp CPU (does not fit in RAM), Qwen3.5-2B F16 MNN CPU (does not fit in RAM), Qwen3-4B Q4_0 llama.cpp CPU (does not fit in RAM), Qwen3-4B Q4 MNN CPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B F16 llama.cpp CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3.5-4B Q4_0 llama.cpp CPU (does not fit in RAM), Qwen3.5-4B Q4 MNN CPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3.5-4B Q8 MNN CPU (does not fit in RAM)

</details>

### H13

**Hard · Galaxy S23 · calendar_json · Calendar quick add** (feature inside an app): type an event in plain language in the calendar app. 40 prefilled + 85 answer tokens per request (370-token prefix cached); first token ≤ 0.5 s, answer done ≤ 3 s; 5 requests ≤ 0.5% of a charge a day.

Limits: peak memory ≤ 1,024 MB · prefill ≥ 80 tokens/s · decode ≥ 34 tokens/s · energy ≤ 54 J per request.

**Pick: Qwen3.5-0.8B Q4, MNN, CPU** (691 MB, 273 / 73.6 tokens/s, 11.4 J). Kept 23 of 104 configurations (22%); 59 filtered out; 22 cannot run on this phone. The Factory's most accurate calendar_json student (0.8112 argument match, Qwen3.5-0.8B Q4_K_M) fits under these limits.

![H13](figures/scenarios/H13.png)

<details><summary>Kept pool (23), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-0.8B Q4 MNN CPU **(pick)** | 691 | 273 | 73.6 | 11.4 |
| Qwen3.5-0.8B Q4 MNN GPU | 712 | 454 | 46.1 | 9.58 |
| Qwen3-0.6B Q8 MNN CPU | 856 | 368 | 49.8 | 16.1 |
| Qwen3-0.6B Q4 MNN CPU | 548 | 371 | 72.7 | 11.4 |
| Qwen3-0.6B Q4_0 llama.cpp CPU | 832 | 232 | 49.8 | 15 |
| SmolLM2-360M F16 MNN CPU | 826 | 405 | 40.8 | 18 |
| SmolLM2-360M Q8 MNN CPU | 499 | 553 | 79.9 | 10 |
| SmolLM2-360M Q8_0 llama.cpp CPU | 824 | 348 | 75.2 | 10.9 |
| SmolLM2-360M Q4 MNN CPU | 323 | 554 | 115 | 7.17 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 508 | 366 | 95.2 | 8.23 |
| SmolLM2-360M Q4_0 llama.cpp GPU | 961 | 219 | 49.5 | 9.96 |
| Gemma3-270M F16 llama.cpp CPU | 601 | 127 | 38.4 | 18.4 |
| Gemma3-270M Q8_0 llama.cpp CPU | 634 | 790 | 118 | 7.23 |
| Gemma3-270M Q8 MNN CPU | 567 | 1,465 | 82.2 | 9.34 |
| Gemma3-270M Q4_0 llama.cpp CPU | 534 | 799 | 133 | 6.28 |
| Gemma3-270M Q4 MNN CPU | 273 | 1,511 | 108 | 7.08 |
| SmolLM2-135M F16 MNN CPU | 340 | 976 | 112 | 6.74 |
| SmolLM2-135M F16 llama.cpp CPU | 309 | 120 | 68.5 | 11.6 |
| SmolLM2-135M Q8 MNN CPU | 230 | 1,509 | 175 | 4.55 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 326 | 786 | 169 | 4.76 |
| SmolLM2-135M Q4 MNN CPU | 162 | 1,518 | 224 | 3.58 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 220 | 793 | 204 | 3.92 |
| SmolLM2-135M Q4_0 llama.cpp GPU | 747 | 410 | 39.6 | 6.4 |

</details>

<details><summary>Filtered out (59) and cannot run (22)</summary>

- **Peak memory over 1,024 MB (49):** SmolLM2-135M F16 llama.cpp GPU (1,221 MB), Gemma3-270M Q4_0 llama.cpp GPU (1,498 MB), Gemma3-270M Q8_0 llama.cpp GPU (1,546 MB), Gemma3-270M F16 MNN CPU (1,487 MB), Gemma3-270M F16 llama.cpp GPU (2,486 MB), SmolLM2-360M Q8_0 llama.cpp GPU (1,324 MB), SmolLM2-360M F16 llama.cpp GPU (2,179 MB), Qwen3-0.6B Q4_0 llama.cpp GPU (1,506 MB), Qwen3-0.6B Q8_0 llama.cpp CPU (1,390 MB), Qwen3-0.6B Q8_0 llama.cpp GPU (1,970 MB), Qwen3-0.6B F16 llama.cpp CPU (1,626 MB), Qwen3-0.6B F16 MNN CPU (1,721 MB), Qwen3-0.6B F16 llama.cpp GPU (3,602 MB), Qwen3.5-0.8B Q4_0 llama.cpp CPU (1,114 MB), Qwen3.5-0.8B Q4_0 llama.cpp GPU (1,310 MB), Qwen3.5-0.8B Q8_0 llama.cpp CPU (1,734 MB), Qwen3.5-0.8B Q8 MNN CPU (1,345 MB), Qwen3.5-0.8B Q8_0 llama.cpp GPU (2,164 MB), Qwen3.5-0.8B Q8 MNN GPU (1,083 MB), Qwen3.5-0.8B F16 llama.cpp CPU (1,641 MB), Qwen3.5-0.8B F16 MNN CPU (3,135 MB), Qwen3.5-0.8B F16 llama.cpp GPU (5,376 MB), Qwen3-1.7B Q4_0 llama.cpp CPU (2,140 MB), Qwen3-1.7B Q4 MNN CPU (1,290 MB), Qwen3-1.7B Q4_0 llama.cpp GPU (3,069 MB), Qwen3-1.7B Q4 MNN GPU (1,443 MB), Qwen3-1.7B Q8_0 llama.cpp CPU (3,787 MB), Qwen3-1.7B Q8 MNN CPU (2,397 MB), Qwen3-1.7B Q8_0 llama.cpp GPU (4,429 MB), Qwen3-1.7B Q8 MNN GPU (2,309 MB), Qwen3-1.7B F16 llama.cpp CPU (4,196 MB), Qwen3-1.7B F16 llama.cpp GPU (7,795 MB), Qwen3.5-2B Q4_0 llama.cpp CPU (2,522 MB), Qwen3.5-2B Q4 MNN CPU (1,236 MB), Qwen3.5-2B Q4_0 llama.cpp GPU (2,247 MB), Qwen3.5-2B Q4 MNN GPU (1,458 MB), Qwen3.5-2B Q8_0 llama.cpp CPU (4,141 MB), Qwen3.5-2B Q8 MNN CPU (2,685 MB), Qwen3.5-2B Q8_0 llama.cpp GPU (3,650 MB), Qwen3.5-2B Q8 MNN GPU (3,315 MB), Qwen3.5-2B F16 llama.cpp CPU (3,907 MB), Qwen3-4B Q4_0 llama.cpp CPU (4,513 MB), Qwen3-4B Q4 MNN CPU (2,782 MB), Qwen3-4B Q4_0 llama.cpp GPU (5,400 MB), Qwen3-4B Q4 MNN GPU (2,966 MB), Qwen3.5-4B Q4_0 llama.cpp CPU (4,893 MB), Qwen3.5-4B Q4 MNN CPU (2,609 MB), Qwen3.5-4B Q4_0 llama.cpp GPU (3,775 MB), Qwen3.5-4B Q4 MNN GPU (3,033 MB)
- **Prefill under 80 tokens/s (21):** SmolLM2-135M Q8_0 llama.cpp GPU (25.8), SmolLM2-135M F16 llama.cpp GPU (23.3), Gemma3-270M Q8_0 llama.cpp GPU (26.8), Gemma3-270M F16 llama.cpp GPU (24.4), SmolLM2-360M Q8_0 llama.cpp GPU (8.9), SmolLM2-360M F16 llama.cpp CPU (42.1), SmolLM2-360M F16 llama.cpp GPU (7.69), Qwen3-0.6B Q8_0 llama.cpp GPU (6.29), Qwen3-0.6B F16 llama.cpp CPU (29.6), Qwen3-0.6B F16 llama.cpp GPU (5.35), Qwen3.5-0.8B F16 llama.cpp CPU (26.4), Qwen3-1.7B Q8_0 llama.cpp GPU (2.05), Qwen3-1.7B F16 llama.cpp CPU (9.25), Qwen3-1.7B F16 llama.cpp GPU (1.69), Qwen3.5-2B F16 llama.cpp CPU (9.4), Qwen3-4B Q4_0 llama.cpp CPU (44.5), Qwen3-4B Q4 MNN CPU (53.5), Qwen3-4B Q4_0 llama.cpp GPU (40.4), Qwen3.5-4B Q4_0 llama.cpp CPU (50.8), Qwen3.5-4B Q4 MNN CPU (49.9), Qwen3.5-4B Q4_0 llama.cpp GPU (47.5)
- **Decode under 34 tokens/s (49):** SmolLM2-135M Q4 MNN GPU (9.13), SmolLM2-135M Q8 MNN GPU (9.09), Gemma3-270M Q4_0 llama.cpp GPU (33.3), Gemma3-270M Q4 MNN GPU (8.98), Gemma3-270M Q8 MNN GPU (8.89), Gemma3-270M F16 llama.cpp GPU (29.3), SmolLM2-360M Q4 MNN GPU (9.09), SmolLM2-360M Q8_0 llama.cpp GPU (31.6), SmolLM2-360M Q8 MNN GPU (8.56), SmolLM2-360M F16 llama.cpp CPU (25.9), SmolLM2-360M F16 llama.cpp GPU (26), Qwen3-0.6B Q4_0 llama.cpp GPU (14.9), Qwen3-0.6B Q4 MNN GPU (9.74), Qwen3-0.6B Q8_0 llama.cpp GPU (26.5), Qwen3-0.6B Q8 MNN GPU (8.45), Qwen3-0.6B F16 llama.cpp CPU (16.4), Qwen3-0.6B F16 MNN CPU (26.5), Qwen3-0.6B F16 llama.cpp GPU (22.2), Qwen3.5-0.8B Q4_0 llama.cpp GPU (13.4), Qwen3.5-0.8B Q8_0 llama.cpp GPU (15.2), Qwen3.5-0.8B F16 llama.cpp CPU (13.7), Qwen3.5-0.8B F16 MNN CPU (20.9), Qwen3.5-0.8B F16 llama.cpp GPU (11.2), Qwen3-1.7B Q4_0 llama.cpp CPU (24.4), Qwen3-1.7B Q4 MNN CPU (31.3), Qwen3-1.7B Q4_0 llama.cpp GPU (12.2), Qwen3-1.7B Q4 MNN GPU (8.52), Qwen3-1.7B Q8_0 llama.cpp CPU (20.5), Qwen3-1.7B Q8 MNN CPU (20.4), Qwen3-1.7B Q8_0 llama.cpp GPU (16.3), Qwen3-1.7B Q8 MNN GPU (7.99), Qwen3-1.7B F16 llama.cpp CPU (5.73), Qwen3-1.7B F16 llama.cpp GPU (11.2), Qwen3.5-2B Q4_0 llama.cpp CPU (21.2), Qwen3.5-2B Q4_0 llama.cpp GPU (11.3), Qwen3.5-2B Q4 MNN GPU (28), Qwen3.5-2B Q8_0 llama.cpp CPU (19.4), Qwen3.5-2B Q8 MNN CPU (20.9), Qwen3.5-2B Q8_0 llama.cpp GPU (11.3), Qwen3.5-2B Q8 MNN GPU (19), Qwen3.5-2B F16 llama.cpp CPU (5.25), Qwen3-4B Q4_0 llama.cpp CPU (10.8), Qwen3-4B Q4 MNN CPU (14.1), Qwen3-4B Q4_0 llama.cpp GPU (8.69), Qwen3-4B Q4 MNN GPU (6.71), Qwen3.5-4B Q4_0 llama.cpp CPU (10), Qwen3.5-4B Q4 MNN CPU (14.6), Qwen3.5-4B Q4_0 llama.cpp GPU (6.45), Qwen3.5-4B Q4 MNN GPU (15.3)
- **Energy over 54 J per request (10):** Qwen3-1.7B Q8_0 llama.cpp GPU (89.9 J), Qwen3-1.7B F16 llama.cpp CPU (114 J), Qwen3-1.7B F16 llama.cpp GPU (138 J), Qwen3.5-2B F16 llama.cpp CPU (119 J), Qwen3-4B Q4_0 llama.cpp CPU (62.8 J), Qwen3-4B Q4 MNN CPU (55.6 J), Qwen3-4B Q4_0 llama.cpp GPU (59.8 J), Qwen3-4B Q4 MNN GPU (55.6 J), Qwen3.5-4B Q4_0 llama.cpp CPU (69.4 J), Qwen3.5-4B Q4_0 llama.cpp GPU (66.4 J)
- **No energy reading (1):** Qwen3.5-0.8B Q4_0 llama.cpp CPU
- **Cannot run on this phone (22):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN CPU (does not fit in RAM), Qwen3-1.7B F16 MNN GPU (does not fit in RAM), Qwen3.5-2B F16 MNN CPU (does not fit in RAM), Qwen3.5-2B F16 llama.cpp GPU (crash/error (exit 1)), Qwen3.5-2B F16 MNN GPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp GPU (does not fit in RAM), Qwen3-4B Q8 MNN GPU (does not fit in RAM), Qwen3-4B F16 llama.cpp CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 llama.cpp GPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3.5-4B Q8 MNN CPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp GPU (does not fit in RAM), Qwen3.5-4B Q8 MNN GPU (does not fit in RAM)

</details>

### H14

**Hard · OnePlus 15 · dialogsum · Chat catch-up** (feature inside an app): summarize the last ~10 unread messages of a one-to-one conversation when it is opened. 175 prefilled + 40 answer tokens per request (30-token prefix cached); first token ≤ 0.5 s, then ≥ 5 tokens/s; 10 requests ≤ 0.5% of a charge a day.

Limits: peak memory ≤ 1,024 MB · prefill ≥ 350 tokens/s · decode ≥ 5 tokens/s · energy ≤ 50.6 J per request.

**Pick: Qwen3.5-0.8B Q8, MNN, CPU** (940 MB, 356 / 69.2 tokens/s, 3.05 J). Kept 27 of 104 configurations (26%); 66 filtered out; 11 cannot run on this phone. The Factory's most accurate dialogsum student (0.4817 ROUGE-L, Qwen3-4B-Instruct-2507 Q8_0) **does not fit** under these limits.

![H14](figures/scenarios/H14.png)

<details><summary>Kept pool (27), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-0.8B Q8 MNN CPU **(pick)** | 940 | 356 | 69.2 | 3.05 |
| Qwen3.5-0.8B Q4 MNN GPU | 733 | 1,292 | 75.9 | 2.15 |
| Qwen3-0.6B Q8 MNN GPU | 1,002 | 1,178 | 25.6 | 4.22 |
| Qwen3-0.6B Q4 MNN CPU | 589 | 398 | 79 | 2.46 |
| Qwen3-0.6B Q4 MNN GPU | 707 | 1,252 | 32 | 3.07 |
| SmolLM2-360M Q8 MNN CPU | 509 | 524 | 99.6 | 1.9 |
| SmolLM2-360M Q8_0 llama.cpp CPU | 824 | 472 | 98.4 | 2.08 |
| SmolLM2-360M Q8 MNN GPU | 624 | 1,562 | 37 | 2.97 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 509 | 456 | 125 | 1.66 |
| SmolLM2-360M Q4 MNN CPU | 340 | 488 | 115 | 1.51 |
| SmolLM2-360M Q4_0 llama.cpp GPU | 1,009 | 1,830 | 85.6 | 2.18 |
| SmolLM2-360M Q4 MNN GPU | 444 | 1,653 | 39.3 | 2.6 |
| Gemma3-270M Q8_0 llama.cpp CPU | 634 | 1,105 | 169 | 1.16 |
| Gemma3-270M Q8 MNN CPU | 694 | 1,329 | 101 | 1.38 |
| Gemma3-270M Q8 MNN GPU | 524 | 3,614 | 23.8 | 2.21 |
| Gemma3-270M Q4_0 llama.cpp CPU | 535 | 1,090 | 186 | 0.941 |
| Gemma3-270M Q4 MNN CPU | 285 | 1,278 | 116 | 1.02 |
| Gemma3-270M Q4 MNN GPU | 391 | 3,889 | 27.4 | 1.93 |
| SmolLM2-135M F16 MNN CPU | 352 | 845 | 127 | 1.05 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 326 | 1,045 | 226 | 0.756 |
| SmolLM2-135M Q8 MNN CPU | 238 | 1,087 | 185 | 0.928 |
| SmolLM2-135M Q8_0 llama.cpp GPU | 846 | 1,896 | 99.3 | 1.61 |
| SmolLM2-135M Q8 MNN GPU | 342 | 3,626 | 40 | 1.66 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 220 | 1,032 | 261 | 0.711 |
| SmolLM2-135M Q4 MNN CPU | 170 | 1,027 | 206 | 0.609 |
| SmolLM2-135M Q4_0 llama.cpp GPU | 791 | 3,634 | 93.2 | 1.47 |
| SmolLM2-135M Q4 MNN GPU | 274 | 3,666 | 42.2 | 1.57 |

</details>

<details><summary>Filtered out (66) and cannot run (11)</summary>

- **Peak memory over 1,024 MB (61):** SmolLM2-135M F16 llama.cpp GPU (1,265 MB), Gemma3-270M Q4_0 llama.cpp GPU (1,538 MB), Gemma3-270M Q8_0 llama.cpp GPU (1,591 MB), Gemma3-270M F16 MNN CPU (1,528 MB), Gemma3-270M F16 llama.cpp GPU (2,534 MB), SmolLM2-360M Q8_0 llama.cpp GPU (1,326 MB), SmolLM2-360M F16 MNN CPU (1,035 MB), SmolLM2-360M F16 llama.cpp GPU (2,225 MB), Qwen3-0.6B Q4_0 llama.cpp GPU (1,552 MB), Qwen3-0.6B Q8_0 llama.cpp CPU (1,291 MB), Qwen3-0.6B Q8 MNN CPU (1,029 MB), Qwen3-0.6B Q8_0 llama.cpp GPU (2,017 MB), Qwen3-0.6B F16 llama.cpp CPU (1,626 MB), Qwen3-0.6B F16 MNN CPU (2,081 MB), Qwen3-0.6B F16 llama.cpp GPU (4,464 MB), Qwen3.5-0.8B Q4_0 llama.cpp CPU (1,115 MB), Qwen3.5-0.8B Q4_0 llama.cpp GPU (1,883 MB), Qwen3.5-0.8B Q8_0 llama.cpp CPU (1,735 MB), Qwen3.5-0.8B Q8_0 llama.cpp GPU (2,273 MB), Qwen3.5-0.8B Q8 MNN GPU (1,108 MB), Qwen3.5-0.8B F16 llama.cpp CPU (1,641 MB), Qwen3.5-0.8B F16 MNN CPU (3,068 MB), Qwen3.5-0.8B F16 llama.cpp GPU (4,685 MB), Qwen3-1.7B Q4_0 llama.cpp CPU (2,140 MB), Qwen3-1.7B Q4 MNN CPU (1,286 MB), Qwen3-1.7B Q4_0 llama.cpp GPU (3,113 MB), Qwen3-1.7B Q4 MNN GPU (1,443 MB), Qwen3-1.7B Q8_0 llama.cpp CPU (3,520 MB), Qwen3-1.7B Q8 MNN CPU (2,716 MB), Qwen3-1.7B Q8_0 llama.cpp GPU (5,169 MB), Qwen3-1.7B Q8 MNN GPU (2,479 MB), Qwen3-1.7B F16 llama.cpp CPU (4,115 MB), Qwen3-1.7B F16 MNN CPU (5,220 MB), Qwen3-1.7B F16 llama.cpp GPU (11,362 MB), Qwen3.5-2B Q4_0 llama.cpp CPU (2,523 MB), Qwen3.5-2B Q4 MNN CPU (1,512 MB), Qwen3.5-2B Q4_0 llama.cpp GPU (2,980 MB), Qwen3.5-2B Q4 MNN GPU (1,470 MB), Qwen3.5-2B Q8_0 llama.cpp CPU (4,142 MB), Qwen3.5-2B Q8 MNN CPU (2,206 MB), Qwen3.5-2B Q8_0 llama.cpp GPU (4,157 MB), Qwen3.5-2B Q8 MNN GPU (2,810 MB), Qwen3.5-2B F16 llama.cpp CPU (3,907 MB), Qwen3.5-2B F16 MNN CPU (6,475 MB), Qwen3.5-2B F16 llama.cpp GPU (10,039 MB), Qwen3-4B Q4_0 llama.cpp CPU (4,561 MB), Qwen3-4B Q4 MNN CPU (2,772 MB), Qwen3-4B Q4_0 llama.cpp GPU (5,647 MB), Qwen3-4B Q4 MNN GPU (2,964 MB), Qwen3-4B Q8_0 llama.cpp CPU (8,715 MB), Qwen3-4B Q8_0 llama.cpp GPU (9,544 MB), Qwen3-4B Q8 MNN GPU (4,975 MB), Qwen3-4B F16 llama.cpp CPU (8,212 MB), Qwen3-4B F16 llama.cpp GPU (18,196 MB), Qwen3.5-4B Q4_0 llama.cpp CPU (5,263 MB), Qwen3.5-4B Q4 MNN CPU (2,609 MB), Qwen3.5-4B Q4_0 llama.cpp GPU (4,633 MB), Qwen3.5-4B Q4 MNN GPU (3,040 MB), Qwen3.5-4B Q8 MNN CPU (5,355 MB), Qwen3.5-4B Q8_0 llama.cpp GPU (6,406 MB), Qwen3.5-4B Q8 MNN GPU (5,586 MB)
- **Prefill under 350 tokens/s (43):** SmolLM2-135M F16 llama.cpp CPU (260), Gemma3-270M F16 llama.cpp CPU (282), SmolLM2-360M F16 llama.cpp CPU (95.5), SmolLM2-360M F16 MNN CPU (326), Qwen3-0.6B Q4_0 llama.cpp CPU (309), Qwen3-0.6B Q8_0 llama.cpp CPU (315), Qwen3-0.6B F16 llama.cpp CPU (67.2), Qwen3-0.6B F16 MNN CPU (184), Qwen3.5-0.8B Q4_0 llama.cpp CPU (307), Qwen3.5-0.8B Q4 MNN CPU (337), Qwen3.5-0.8B Q8_0 llama.cpp CPU (316), Qwen3.5-0.8B F16 llama.cpp CPU (61), Qwen3.5-0.8B F16 MNN CPU (250), Qwen3-1.7B Q4_0 llama.cpp CPU (144), Qwen3-1.7B Q4 MNN CPU (103), Qwen3-1.7B Q8_0 llama.cpp CPU (150), Qwen3-1.7B Q8 MNN CPU (136), Qwen3-1.7B Q8_0 llama.cpp GPU (164), Qwen3-1.7B F16 llama.cpp CPU (15.9), Qwen3-1.7B F16 MNN CPU (79.4), Qwen3-1.7B F16 llama.cpp GPU (225), Qwen3.5-2B Q4_0 llama.cpp CPU (150), Qwen3.5-2B Q4 MNN CPU (158), Qwen3.5-2B Q8_0 llama.cpp CPU (159), Qwen3.5-2B Q8 MNN CPU (169), Qwen3.5-2B F16 llama.cpp CPU (23.5), Qwen3.5-2B F16 MNN CPU (113), Qwen3-4B Q4_0 llama.cpp CPU (56.4), Qwen3-4B Q4 MNN CPU (41), Qwen3-4B Q4_0 llama.cpp GPU (315), Qwen3-4B Q4 MNN GPU (191), Qwen3-4B Q8_0 llama.cpp CPU (58.8), Qwen3-4B Q8_0 llama.cpp GPU (63.7), Qwen3-4B Q8 MNN GPU (180), Qwen3-4B F16 llama.cpp CPU (8.93), Qwen3-4B F16 llama.cpp GPU (88.2), Qwen3.5-4B Q4_0 llama.cpp CPU (59.8), Qwen3.5-4B Q4 MNN CPU (62.5), Qwen3.5-4B Q4_0 llama.cpp GPU (281), Qwen3.5-4B Q4 MNN GPU (275), Qwen3.5-4B Q8 MNN CPU (67.6), Qwen3.5-4B Q8_0 llama.cpp GPU (240), Qwen3.5-4B Q8 MNN GPU (204)
- **Energy over 50.6 J per request (1):** Qwen3-4B F16 llama.cpp CPU (84.7 J)
- **Cannot run on this phone (11):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-2B F16 MNN GPU (crash/error (exit 139)), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM)

</details>

### H15

**Hard · OnePlus 8 Pro · sms_spam · Messaging app spam check** (background service): the default messaging app checks each incoming text before notifying. 42 prefilled + 2 answer tokens per request (67-token prefix cached); first token ≤ 1 s, answer done ≤ 5 s; 50 requests ≤ 0.5% of a charge a day.

Limits: peak memory ≤ 512 MB · prefill ≥ 42 tokens/s · decode ≥ 1 tokens/s · energy ≤ 6.26 J per request.

**Pick: SmolLM2-360M Q8, MNN, CPU** (492 MB, 342 / 44.6 tokens/s, 0.962 J). Kept 16 of 104 configurations (15%); 63 filtered out; 25 cannot run on this phone. The Factory's most accurate sms_spam student (0.9609 minority-class F1, Qwen3-1.7B Q4_K_M) **does not fit** under these limits.

![H15](figures/scenarios/H15.png)

<details><summary>Kept pool (16), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| SmolLM2-360M Q8 MNN CPU **(pick)** | 492 | 342 | 44.6 | 0.962 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 509 | 379 | 71.7 | 0.82 |
| SmolLM2-360M Q4 MNN CPU | 312 | 326 | 67.6 | 0.831 |
| SmolLM2-360M Q4 MNN GPU | 333 | 299 | 9.3 | 0.62 |
| Gemma3-270M Q8 MNN CPU | 395 | 926 | 46.2 | 0.516 |
| Gemma3-270M Q8 MNN GPU | 430 | 736 | 8.35 | 0.409 |
| Gemma3-270M Q4 MNN CPU | 261 | 898 | 65.3 | 0.422 |
| Gemma3-270M Q4 MNN GPU | 295 | 746 | 8.27 | 0.373 |
| SmolLM2-135M F16 llama.cpp CPU | 310 | 448 | 75.5 | 0.962 |
| SmolLM2-135M F16 MNN CPU | 458 | 722 | 66 | 0.526 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 326 | 917 | 116 | 0.403 |
| SmolLM2-135M Q8 MNN CPU | 217 | 867 | 95 | 0.377 |
| SmolLM2-135M Q8 MNN GPU | 253 | 743 | 9.84 | 0.331 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 220 | 919 | 150 | 0.347 |
| SmolLM2-135M Q4 MNN CPU | 152 | 836 | 138 | 0.325 |
| SmolLM2-135M Q4 MNN GPU | 186 | 743 | 9.88 | 0.31 |

</details>

<details><summary>Filtered out (63) and cannot run (25)</summary>

- **Peak memory over 512 MB (63):** SmolLM2-135M Q4_0 llama.cpp GPU (681 MB), SmolLM2-135M Q8_0 llama.cpp GPU (734 MB), SmolLM2-135M F16 llama.cpp GPU (886 MB), Gemma3-270M Q4_0 llama.cpp CPU (534 MB), Gemma3-270M Q4_0 llama.cpp GPU (1,429 MB), Gemma3-270M Q8_0 llama.cpp CPU (634 MB), Gemma3-270M Q8_0 llama.cpp GPU (1,478 MB), Gemma3-270M F16 llama.cpp CPU (602 MB), Gemma3-270M F16 MNN CPU (1,435 MB), Gemma3-270M F16 llama.cpp GPU (1,886 MB), SmolLM2-360M Q4_0 llama.cpp GPU (901 MB), SmolLM2-360M Q8_0 llama.cpp CPU (825 MB), SmolLM2-360M Q8_0 llama.cpp GPU (1,216 MB), SmolLM2-360M Q8 MNN GPU (514 MB), SmolLM2-360M F16 llama.cpp CPU (779 MB), SmolLM2-360M F16 MNN CPU (803 MB), SmolLM2-360M F16 llama.cpp GPU (1,389 MB), Qwen3-0.6B Q4_0 llama.cpp CPU (833 MB), Qwen3-0.6B Q4 MNN CPU (537 MB), Qwen3-0.6B Q4_0 llama.cpp GPU (1,315 MB), Qwen3-0.6B Q4 MNN GPU (546 MB), Qwen3-0.6B Q8_0 llama.cpp CPU (1,440 MB), Qwen3-0.6B Q8 MNN CPU (962 MB), Qwen3-0.6B Q8_0 llama.cpp GPU (1,908 MB), Qwen3-0.6B Q8 MNN GPU (844 MB), Qwen3-0.6B F16 llama.cpp CPU (1,626 MB), Qwen3-0.6B F16 MNN CPU (1,811 MB), Qwen3-0.6B F16 llama.cpp GPU (2,344 MB), Qwen3.5-0.8B Q4_0 llama.cpp CPU (1,114 MB), Qwen3.5-0.8B Q4 MNN CPU (550 MB), Qwen3.5-0.8B Q4 MNN GPU (583 MB), Qwen3.5-0.8B Q8_0 llama.cpp CPU (1,735 MB), Qwen3.5-0.8B Q8 MNN CPU (926 MB), Qwen3.5-0.8B Q8 MNN GPU (959 MB), Qwen3.5-0.8B F16 llama.cpp CPU (1,642 MB), Qwen3.5-0.8B F16 MNN CPU (2,906 MB), Qwen3-1.7B Q4_0 llama.cpp CPU (2,140 MB), Qwen3-1.7B Q4 MNN CPU (1,270 MB), Qwen3-1.7B Q4_0 llama.cpp GPU (2,753 MB), Qwen3-1.7B Q4 MNN GPU (1,211 MB), Qwen3-1.7B Q8_0 llama.cpp CPU (3,678 MB), Qwen3-1.7B Q8 MNN CPU (2,416 MB), Qwen3-1.7B Q8_0 llama.cpp GPU (4,474 MB), Qwen3-1.7B Q8 MNN GPU (2,072 MB), Qwen3-1.7B F16 llama.cpp CPU (4,196 MB), Qwen3-1.7B F16 llama.cpp GPU (4,908 MB), Qwen3.5-2B Q4_0 llama.cpp CPU (2,523 MB), Qwen3.5-2B Q4 MNN CPU (1,218 MB), Qwen3.5-2B Q4 MNN GPU (1,259 MB), Qwen3.5-2B Q8_0 llama.cpp CPU (4,141 MB), Qwen3.5-2B Q8 MNN CPU (2,974 MB), Qwen3.5-2B Q8 MNN GPU (2,221 MB), Qwen3.5-2B F16 llama.cpp CPU (3,908 MB), Qwen3-4B Q4_0 llama.cpp CPU (4,560 MB), Qwen3-4B Q4 MNN CPU (2,755 MB), Qwen3-4B Q4_0 llama.cpp GPU (5,216 MB), Qwen3-4B Q4 MNN GPU (2,580 MB), Qwen3-4B Q8 MNN CPU (5,065 MB), Qwen3-4B Q8 MNN GPU (4,179 MB), Qwen3.5-4B Q4_0 llama.cpp CPU (5,264 MB), Qwen3.5-4B Q4 MNN CPU (2,875 MB), Qwen3.5-4B Q4 MNN GPU (2,655 MB), Qwen3.5-4B Q8 MNN GPU (5,968 MB)
- **Prefill under 42 tokens/s (24):** SmolLM2-135M Q8_0 llama.cpp GPU (11.4), SmolLM2-135M F16 llama.cpp GPU (5.44), Gemma3-270M Q8_0 llama.cpp GPU (11), Gemma3-270M F16 llama.cpp GPU (6.2), SmolLM2-360M Q8_0 llama.cpp GPU (3.76), SmolLM2-360M F16 llama.cpp GPU (2.01), Qwen3-0.6B Q4_0 llama.cpp GPU (35.1), Qwen3-0.6B Q8_0 llama.cpp GPU (2.82), Qwen3-0.6B F16 llama.cpp GPU (1.43), Qwen3-1.7B Q4_0 llama.cpp GPU (28.9), Qwen3-1.7B Q8_0 llama.cpp GPU (0.88), Qwen3-1.7B F16 llama.cpp CPU (27.4), Qwen3-1.7B F16 llama.cpp GPU (0.46), Qwen3.5-2B F16 llama.cpp CPU (28.2), Qwen3-4B Q4_0 llama.cpp CPU (41.1), Qwen3-4B Q4 MNN CPU (32.1), Qwen3-4B Q4_0 llama.cpp GPU (10.9), Qwen3-4B Q4 MNN GPU (31.1), Qwen3-4B Q8 MNN CPU (31), Qwen3-4B Q8 MNN GPU (26.4), Qwen3.5-4B Q4_0 llama.cpp CPU (39.8), Qwen3.5-4B Q4 MNN CPU (29.6), Qwen3.5-4B Q4 MNN GPU (39.5), Qwen3.5-4B Q8 MNN GPU (32.7)
- **Decode under 1 tokens/s (1):** Qwen3-4B Q8 MNN GPU (0.71)
- **Energy over 6.26 J per request (14):** SmolLM2-135M Q8_0 llama.cpp GPU (7.07 J), SmolLM2-135M F16 llama.cpp GPU (14 J), Gemma3-270M Q8_0 llama.cpp GPU (7.21 J), Gemma3-270M F16 llama.cpp GPU (12.7 J), SmolLM2-360M Q8_0 llama.cpp GPU (20.9 J), Qwen3-1.7B F16 llama.cpp CPU (11.6 J), Qwen3.5-2B F16 llama.cpp CPU (11.7 J), Qwen3-4B Q4_0 llama.cpp CPU (7.47 J), Qwen3-4B Q4 MNN CPU (9.07 J), Qwen3-4B Q4_0 llama.cpp GPU (10.9 J), Qwen3-4B Q8 MNN CPU (10.7 J), Qwen3-4B Q8 MNN GPU (8.66 J), Qwen3.5-4B Q4_0 llama.cpp CPU (7.89 J), Qwen3.5-4B Q4 MNN CPU (7.69 J)
- **No energy reading (5):** SmolLM2-360M F16 llama.cpp GPU, Qwen3-0.6B Q8_0 llama.cpp GPU, Qwen3-0.6B F16 llama.cpp GPU, Qwen3-1.7B Q8_0 llama.cpp GPU, Qwen3-1.7B F16 llama.cpp GPU
- **Cannot run on this phone (25):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B Q4_0 llama.cpp GPU (not run), Qwen3.5-0.8B Q8_0 llama.cpp GPU (not run), Qwen3.5-0.8B F16 llama.cpp GPU (not run), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN CPU (does not fit in RAM), Qwen3-1.7B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-2B Q4_0 llama.cpp GPU (not run), Qwen3.5-2B Q8_0 llama.cpp GPU (not run), Qwen3.5-2B F16 MNN CPU (does not fit in RAM), Qwen3.5-2B F16 llama.cpp GPU (not run), Qwen3.5-2B F16 MNN GPU (crash/error (exit 139)), Qwen3-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp GPU (crash/error (exit 1)), Qwen3-4B F16 llama.cpp CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 llama.cpp GPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (does not fit in RAM), Qwen3.5-4B Q4_0 llama.cpp GPU (not run), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3.5-4B Q8 MNN CPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp GPU (not run)

</details>

### H16

**Hard · Redmi 9A · gec_bea19 · English-learning feedback** (dedicated app): correct a learner's English practice sentence in a language-learning app. 24 prefilled + 20 answer tokens per request (58-token prefix cached); first token ≤ 1 s, answer done ≤ 5 s; 50 requests ≤ 1% of a charge a day.

Limits: peak memory ≤ 1,500 MB · prefill ≥ 24 tokens/s · decode ≥ 5 tokens/s · energy ≤ 13.9 J per request.

**Pick: Gemma3-270M Q8, MNN, CPU** (745 MB, 35.2 / 6.71 tokens/s, 3.84 J). Kept 5 of 52 configurations (10%); 29 filtered out; 18 cannot run on this phone. The Factory's most accurate gec_bea19 student (0.5647 ERRANT F0.5, Qwen3-4B-Instruct-2507 Q8_0) **does not fit** under these limits.

![H16](figures/scenarios/H16.png)

<details><summary>Kept pool (5), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Gemma3-270M Q8 MNN CPU **(pick)** | 745 | 35.2 | 6.71 | 3.84 |
| Gemma3-270M Q4 MNN CPU | 326 | 39.9 | 7.72 | 3.46 |
| SmolLM2-135M F16 MNN CPU | 637 | 43 | 8.17 | 3.57 |
| SmolLM2-135M Q8 MNN CPU | 225 | 32.5 | 13.2 | 2.27 |
| SmolLM2-135M Q4 MNN CPU | 158 | 36.5 | 16.3 | 1.87 |

</details>

<details><summary>Filtered out (29) and cannot run (18)</summary>

- **Peak memory over 1,500 MB (8):** Gemma3-270M F16 MNN CPU (1,681 MB), SmolLM2-360M F16 MNN CPU (1,614 MB), Qwen3-0.6B F16 llama.cpp CPU (1,612 MB), Qwen3.5-0.8B F16 llama.cpp CPU (1,615 MB), Qwen3-1.7B Q4 MNN CPU (1,543 MB), Qwen3-1.7B Q8 MNN CPU (2,357 MB), Qwen3.5-2B Q4 MNN CPU (1,663 MB), Qwen3.5-2B Q8_0 llama.cpp CPU (2,116 MB)
- **Prefill under 24 tokens/s (28):** SmolLM2-135M Q4_0 llama.cpp CPU (11.6), SmolLM2-135M Q8_0 llama.cpp CPU (11.2), SmolLM2-135M F16 llama.cpp CPU (1.54), Gemma3-270M Q4_0 llama.cpp CPU (11.7), Gemma3-270M Q8_0 llama.cpp CPU (11.3), Gemma3-270M F16 llama.cpp CPU (1.64), SmolLM2-360M Q4_0 llama.cpp CPU (5.39), SmolLM2-360M Q4 MNN CPU (14.8), SmolLM2-360M Q8_0 llama.cpp CPU (5.14), SmolLM2-360M Q8 MNN CPU (12.7), SmolLM2-360M F16 llama.cpp CPU (0.54), SmolLM2-360M F16 MNN CPU (15.9), Qwen3-0.6B Q4_0 llama.cpp CPU (3.31), Qwen3-0.6B Q4 MNN CPU (11.4), Qwen3-0.6B Q8_0 llama.cpp CPU (3.18), Qwen3-0.6B Q8 MNN CPU (9.59), Qwen3-0.6B F16 llama.cpp CPU (0.38), Qwen3.5-0.8B Q4_0 llama.cpp CPU (4.59), Qwen3.5-0.8B Q4 MNN CPU (9.1), Qwen3.5-0.8B Q8_0 llama.cpp CPU (4.31), Qwen3.5-0.8B Q8 MNN CPU (7.75), Qwen3.5-0.8B F16 llama.cpp CPU (0.33), Qwen3-1.7B Q4_0 llama.cpp CPU (1.78), Qwen3-1.7B Q4 MNN CPU (4.75), Qwen3-1.7B Q8 MNN CPU (3.76), Qwen3.5-2B Q4_0 llama.cpp CPU (2.2), Qwen3.5-2B Q4 MNN CPU (4.58), Qwen3.5-2B Q8_0 llama.cpp CPU (2.03)
- **Decode under 5 tokens/s (22):** SmolLM2-135M F16 llama.cpp CPU (1.09), Gemma3-270M Q4_0 llama.cpp CPU (4.65), Gemma3-270M Q8_0 llama.cpp CPU (4.56), Gemma3-270M F16 llama.cpp CPU (0.59), Gemma3-270M F16 MNN CPU (4.2), SmolLM2-360M Q4_0 llama.cpp CPU (2.95), SmolLM2-360M Q8_0 llama.cpp CPU (2.82), SmolLM2-360M F16 llama.cpp CPU (0.43), SmolLM2-360M F16 MNN CPU (4.1), Qwen3-0.6B Q4_0 llama.cpp CPU (1.68), Qwen3-0.6B Q8_0 llama.cpp CPU (1.67), Qwen3-0.6B F16 llama.cpp CPU (0.26), Qwen3.5-0.8B Q4_0 llama.cpp CPU (2.17), Qwen3.5-0.8B Q8_0 llama.cpp CPU (2.2), Qwen3.5-0.8B Q8 MNN CPU (4.65), Qwen3.5-0.8B F16 llama.cpp CPU (0.21), Qwen3-1.7B Q4_0 llama.cpp CPU (1.07), Qwen3-1.7B Q4 MNN CPU (3.35), Qwen3-1.7B Q8 MNN CPU (2.49), Qwen3.5-2B Q4_0 llama.cpp CPU (1.24), Qwen3.5-2B Q4 MNN CPU (3.25), Qwen3.5-2B Q8_0 llama.cpp CPU (1.2)
- **Energy over 13.9 J per request (14):** SmolLM2-135M F16 llama.cpp CPU (26.7 J), Gemma3-270M F16 llama.cpp CPU (37.8 J), SmolLM2-360M F16 llama.cpp CPU (71 J), Qwen3-0.6B Q4_0 llama.cpp CPU (16.3 J), Qwen3-0.6B Q8_0 llama.cpp CPU (19 J), Qwen3-0.6B F16 llama.cpp CPU (108 J), Qwen3.5-0.8B Q4_0 llama.cpp CPU (17.5 J), Qwen3.5-0.8B Q8_0 llama.cpp CPU (20.7 J), Qwen3.5-0.8B F16 llama.cpp CPU (161 J), Qwen3-1.7B Q4_0 llama.cpp CPU (31.4 J), Qwen3-1.7B Q8 MNN CPU (20.7 J), Qwen3.5-2B Q4_0 llama.cpp CPU (35.1 J), Qwen3.5-2B Q4 MNN CPU (15.4 J), Qwen3.5-2B Q8_0 llama.cpp CPU (39.4 J)
- **Cannot run on this phone (18):** Qwen3-0.6B F16 MNN CPU (does not fit in RAM), Qwen3.5-0.8B F16 MNN CPU (does not fit in RAM), Qwen3-1.7B Q8_0 llama.cpp CPU (crash/error (exit 1)), Qwen3-1.7B F16 llama.cpp CPU (does not fit in RAM), Qwen3-1.7B F16 MNN CPU (does not fit in RAM), Qwen3.5-2B Q8 MNN CPU (does not fit in RAM), Qwen3.5-2B F16 llama.cpp CPU (does not fit in RAM), Qwen3.5-2B F16 MNN CPU (does not fit in RAM), Qwen3-4B Q4_0 llama.cpp CPU (does not fit in RAM), Qwen3-4B Q4 MNN CPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B F16 llama.cpp CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3.5-4B Q4_0 llama.cpp CPU (does not fit in RAM), Qwen3.5-4B Q4 MNN CPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3.5-4B Q8 MNN CPU (does not fit in RAM)

</details>

### H17

**Hard · Galaxy S23 · xlam_bfcl · Voice-assistant actions** (system voice assistant): turn a spoken request into a call to one of the assistant's phone actions (send a message, set an alarm, get the weather). 35 prefilled + 35 answer tokens per request (310-token prefix cached); first token ≤ 0.5 s, answer done ≤ 2 s; 20 requests ≤ 1% of a charge a day.

Limits: peak memory ≤ 1,536 MB · prefill ≥ 70 tokens/s · decode ≥ 24 tokens/s · energy ≤ 27 J per request.

**Pick: Qwen3.5-2B Q4, MNN, CPU** (1,236 MB, 134 / 34.1 tokens/s, 12 J). Kept 31 of 104 configurations (30%); 51 filtered out; 22 cannot run on this phone. The Factory's most accurate xlam_bfcl student (0.8520 argument match, Qwen3.5-4B Q4_K_M) **does not fit** under these limits.

![H17](figures/scenarios/H17.png)

<details><summary>Kept pool (31), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-2B Q4 MNN CPU **(pick)** | 1,236 | 134 | 34.1 | 12 |
| Qwen3.5-2B Q4 MNN GPU | 1,458 | 252 | 28 | 8.47 |
| Qwen3-1.7B Q4 MNN CPU | 1,290 | 138 | 31.3 | 11.9 |
| Qwen3.5-0.8B Q8 MNN CPU | 1,345 | 274 | 47 | 7.68 |
| Qwen3.5-0.8B Q8 MNN GPU | 1,083 | 379 | 35.1 | 6.71 |
| Qwen3.5-0.8B Q4 MNN CPU | 691 | 273 | 73.6 | 5.1 |
| Qwen3.5-0.8B Q4 MNN GPU | 712 | 454 | 46.1 | 4.08 |
| Qwen3-0.6B Q8 MNN CPU | 856 | 368 | 49.8 | 6.97 |
| Qwen3-0.6B Q8_0 llama.cpp CPU | 1,390 | 216 | 47.1 | 7.6 |
| Qwen3-0.6B Q4 MNN CPU | 548 | 371 | 72.7 | 5 |
| Qwen3-0.6B Q4_0 llama.cpp CPU | 832 | 232 | 49.8 | 6.69 |
| SmolLM2-360M F16 MNN CPU | 826 | 405 | 40.8 | 7.68 |
| SmolLM2-360M Q8 MNN CPU | 499 | 553 | 79.9 | 4.35 |
| SmolLM2-360M Q8_0 llama.cpp CPU | 824 | 348 | 75.2 | 4.86 |
| SmolLM2-360M Q4 MNN CPU | 323 | 554 | 115 | 3.17 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 508 | 366 | 95.2 | 3.72 |
| SmolLM2-360M Q4_0 llama.cpp GPU | 961 | 219 | 49.5 | 4.42 |
| Gemma3-270M F16 MNN CPU | 1,487 | 1,082 | 56.2 | 5.64 |
| Gemma3-270M F16 llama.cpp CPU | 601 | 127 | 38.4 | 8.43 |
| Gemma3-270M Q8_0 llama.cpp CPU | 634 | 790 | 118 | 3.15 |
| Gemma3-270M Q8 MNN CPU | 567 | 1,465 | 82.2 | 3.93 |
| Gemma3-270M Q4_0 llama.cpp CPU | 534 | 799 | 133 | 2.74 |
| Gemma3-270M Q4 MNN CPU | 273 | 1,511 | 108 | 3 |
| Gemma3-270M Q4_0 llama.cpp GPU | 1,498 | 361 | 33.3 | 3.61 |
| SmolLM2-135M F16 MNN CPU | 340 | 976 | 112 | 2.89 |
| SmolLM2-135M F16 llama.cpp CPU | 309 | 120 | 68.5 | 5.67 |
| SmolLM2-135M Q8 MNN CPU | 230 | 1,509 | 175 | 1.96 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 326 | 786 | 169 | 2.11 |
| SmolLM2-135M Q4 MNN CPU | 162 | 1,518 | 224 | 1.56 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 220 | 793 | 204 | 1.76 |
| SmolLM2-135M Q4_0 llama.cpp GPU | 747 | 410 | 39.6 | 2.79 |

</details>

<details><summary>Filtered out (51) and cannot run (22)</summary>

- **Peak memory over 1,536 MB (35):** Gemma3-270M Q8_0 llama.cpp GPU (1,546 MB), Gemma3-270M F16 llama.cpp GPU (2,486 MB), SmolLM2-360M F16 llama.cpp GPU (2,179 MB), Qwen3-0.6B Q8_0 llama.cpp GPU (1,970 MB), Qwen3-0.6B F16 llama.cpp CPU (1,626 MB), Qwen3-0.6B F16 MNN CPU (1,721 MB), Qwen3-0.6B F16 llama.cpp GPU (3,602 MB), Qwen3.5-0.8B Q8_0 llama.cpp CPU (1,734 MB), Qwen3.5-0.8B Q8_0 llama.cpp GPU (2,164 MB), Qwen3.5-0.8B F16 llama.cpp CPU (1,641 MB), Qwen3.5-0.8B F16 MNN CPU (3,135 MB), Qwen3.5-0.8B F16 llama.cpp GPU (5,376 MB), Qwen3-1.7B Q4_0 llama.cpp CPU (2,140 MB), Qwen3-1.7B Q4_0 llama.cpp GPU (3,069 MB), Qwen3-1.7B Q8_0 llama.cpp CPU (3,787 MB), Qwen3-1.7B Q8 MNN CPU (2,397 MB), Qwen3-1.7B Q8_0 llama.cpp GPU (4,429 MB), Qwen3-1.7B Q8 MNN GPU (2,309 MB), Qwen3-1.7B F16 llama.cpp CPU (4,196 MB), Qwen3-1.7B F16 llama.cpp GPU (7,795 MB), Qwen3.5-2B Q4_0 llama.cpp CPU (2,522 MB), Qwen3.5-2B Q4_0 llama.cpp GPU (2,247 MB), Qwen3.5-2B Q8_0 llama.cpp CPU (4,141 MB), Qwen3.5-2B Q8 MNN CPU (2,685 MB), Qwen3.5-2B Q8_0 llama.cpp GPU (3,650 MB), Qwen3.5-2B Q8 MNN GPU (3,315 MB), Qwen3.5-2B F16 llama.cpp CPU (3,907 MB), Qwen3-4B Q4_0 llama.cpp CPU (4,513 MB), Qwen3-4B Q4 MNN CPU (2,782 MB), Qwen3-4B Q4_0 llama.cpp GPU (5,400 MB), Qwen3-4B Q4 MNN GPU (2,966 MB), Qwen3.5-4B Q4_0 llama.cpp CPU (4,893 MB), Qwen3.5-4B Q4 MNN CPU (2,609 MB), Qwen3.5-4B Q4_0 llama.cpp GPU (3,775 MB), Qwen3.5-4B Q4 MNN GPU (3,033 MB)
- **Prefill under 70 tokens/s (21):** SmolLM2-135M Q8_0 llama.cpp GPU (25.8), SmolLM2-135M F16 llama.cpp GPU (23.3), Gemma3-270M Q8_0 llama.cpp GPU (26.8), Gemma3-270M F16 llama.cpp GPU (24.4), SmolLM2-360M Q8_0 llama.cpp GPU (8.9), SmolLM2-360M F16 llama.cpp CPU (42.1), SmolLM2-360M F16 llama.cpp GPU (7.69), Qwen3-0.6B Q8_0 llama.cpp GPU (6.29), Qwen3-0.6B F16 llama.cpp CPU (29.6), Qwen3-0.6B F16 llama.cpp GPU (5.35), Qwen3.5-0.8B F16 llama.cpp CPU (26.4), Qwen3-1.7B Q8_0 llama.cpp GPU (2.05), Qwen3-1.7B F16 llama.cpp CPU (9.25), Qwen3-1.7B F16 llama.cpp GPU (1.69), Qwen3.5-2B F16 llama.cpp CPU (9.4), Qwen3-4B Q4_0 llama.cpp CPU (44.5), Qwen3-4B Q4 MNN CPU (53.5), Qwen3-4B Q4_0 llama.cpp GPU (40.4), Qwen3.5-4B Q4_0 llama.cpp CPU (50.8), Qwen3.5-4B Q4 MNN CPU (49.9), Qwen3.5-4B Q4_0 llama.cpp GPU (47.5)
- **Decode under 24 tokens/s (39):** SmolLM2-135M Q4 MNN GPU (9.13), SmolLM2-135M Q8 MNN GPU (9.09), Gemma3-270M Q4 MNN GPU (8.98), Gemma3-270M Q8 MNN GPU (8.89), SmolLM2-360M Q4 MNN GPU (9.09), SmolLM2-360M Q8 MNN GPU (8.56), Qwen3-0.6B Q4_0 llama.cpp GPU (14.9), Qwen3-0.6B Q4 MNN GPU (9.74), Qwen3-0.6B Q8 MNN GPU (8.45), Qwen3-0.6B F16 llama.cpp CPU (16.4), Qwen3-0.6B F16 llama.cpp GPU (22.2), Qwen3.5-0.8B Q4_0 llama.cpp GPU (13.4), Qwen3.5-0.8B Q8_0 llama.cpp GPU (15.2), Qwen3.5-0.8B F16 llama.cpp CPU (13.7), Qwen3.5-0.8B F16 MNN CPU (20.9), Qwen3.5-0.8B F16 llama.cpp GPU (11.2), Qwen3-1.7B Q4_0 llama.cpp GPU (12.2), Qwen3-1.7B Q4 MNN GPU (8.52), Qwen3-1.7B Q8_0 llama.cpp CPU (20.5), Qwen3-1.7B Q8 MNN CPU (20.4), Qwen3-1.7B Q8_0 llama.cpp GPU (16.3), Qwen3-1.7B Q8 MNN GPU (7.99), Qwen3-1.7B F16 llama.cpp CPU (5.73), Qwen3-1.7B F16 llama.cpp GPU (11.2), Qwen3.5-2B Q4_0 llama.cpp CPU (21.2), Qwen3.5-2B Q4_0 llama.cpp GPU (11.3), Qwen3.5-2B Q8_0 llama.cpp CPU (19.4), Qwen3.5-2B Q8 MNN CPU (20.9), Qwen3.5-2B Q8_0 llama.cpp GPU (11.3), Qwen3.5-2B Q8 MNN GPU (19), Qwen3.5-2B F16 llama.cpp CPU (5.25), Qwen3-4B Q4_0 llama.cpp CPU (10.8), Qwen3-4B Q4 MNN CPU (14.1), Qwen3-4B Q4_0 llama.cpp GPU (8.69), Qwen3-4B Q4 MNN GPU (6.71), Qwen3.5-4B Q4_0 llama.cpp CPU (10), Qwen3.5-4B Q4 MNN CPU (14.6), Qwen3.5-4B Q4_0 llama.cpp GPU (6.45), Qwen3.5-4B Q4 MNN GPU (15.3)
- **Energy over 27 J per request (8):** Qwen3-0.6B F16 llama.cpp GPU (32.5 J), Qwen3-1.7B Q8_0 llama.cpp GPU (64.1 J), Qwen3-1.7B F16 llama.cpp CPU (57 J), Qwen3-1.7B F16 llama.cpp GPU (97.2 J), Qwen3.5-2B F16 llama.cpp CPU (58.2 J), Qwen3-4B Q4_0 llama.cpp CPU (28.3 J), Qwen3.5-4B Q4_0 llama.cpp CPU (30.9 J), Qwen3.5-4B Q4_0 llama.cpp GPU (28.9 J)
- **No energy reading (1):** Qwen3.5-0.8B Q4_0 llama.cpp CPU
- **Cannot run on this phone (22):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN CPU (does not fit in RAM), Qwen3-1.7B F16 MNN GPU (does not fit in RAM), Qwen3.5-2B F16 MNN CPU (does not fit in RAM), Qwen3.5-2B F16 llama.cpp GPU (crash/error (exit 1)), Qwen3.5-2B F16 MNN GPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp GPU (does not fit in RAM), Qwen3-4B Q8 MNN GPU (does not fit in RAM), Qwen3-4B F16 llama.cpp CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 llama.cpp GPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3.5-4B Q8 MNN CPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp GPU (does not fit in RAM), Qwen3.5-4B Q8 MNN GPU (does not fit in RAM)

</details>

### H18

**Hard · OnePlus 15 · goemotions · Keyboard tone check** (keyboard (input method)): show the tone of a message before it is sent. 57 prefilled + 5 answer tokens per request (85-token prefix cached); first token ≤ 0.3 s, answer done ≤ 1 s; 100 requests ≤ 1% of a charge a day.

Limits: peak memory ≤ 300 MB · prefill ≥ 190 tokens/s · decode ≥ 8 tokens/s · energy ≤ 10.1 J per request.

**Pick: Gemma3-270M Q4, MNN, CPU** (285 MB, 1,278 / 116 tokens/s, 0.175 J). Kept 5 of 104 configurations (5%); 88 filtered out; 11 cannot run on this phone. The Factory's most accurate goemotions student (0.5979 Ekman macro-F1, Qwen3-4B-Instruct-2507 Q8_0) **does not fit** under these limits.

![H18](figures/scenarios/H18.png)

<details><summary>Kept pool (5), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Gemma3-270M Q4 MNN CPU **(pick)** | 285 | 1,278 | 116 | 0.175 |
| SmolLM2-135M Q8 MNN CPU | 238 | 1,087 | 185 | 0.172 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 220 | 1,032 | 261 | 0.136 |
| SmolLM2-135M Q4 MNN CPU | 170 | 1,027 | 206 | 0.119 |
| SmolLM2-135M Q4 MNN GPU | 274 | 3,666 | 42.2 | 0.226 |

</details>

<details><summary>Filtered out (88) and cannot run (11)</summary>

- **Peak memory over 300 MB (88):** SmolLM2-135M Q4_0 llama.cpp GPU (791 MB), SmolLM2-135M Q8_0 llama.cpp CPU (326 MB), SmolLM2-135M Q8_0 llama.cpp GPU (846 MB), SmolLM2-135M Q8 MNN GPU (342 MB), SmolLM2-135M F16 llama.cpp CPU (309 MB), SmolLM2-135M F16 MNN CPU (352 MB), SmolLM2-135M F16 llama.cpp GPU (1,265 MB), Gemma3-270M Q4_0 llama.cpp CPU (535 MB), Gemma3-270M Q4_0 llama.cpp GPU (1,538 MB), Gemma3-270M Q4 MNN GPU (391 MB), Gemma3-270M Q8_0 llama.cpp CPU (634 MB), Gemma3-270M Q8 MNN CPU (694 MB), Gemma3-270M Q8_0 llama.cpp GPU (1,591 MB), Gemma3-270M Q8 MNN GPU (524 MB), Gemma3-270M F16 llama.cpp CPU (602 MB), Gemma3-270M F16 MNN CPU (1,528 MB), Gemma3-270M F16 llama.cpp GPU (2,534 MB), SmolLM2-360M Q4_0 llama.cpp CPU (509 MB), SmolLM2-360M Q4 MNN CPU (340 MB), SmolLM2-360M Q4_0 llama.cpp GPU (1,009 MB), SmolLM2-360M Q4 MNN GPU (444 MB), SmolLM2-360M Q8_0 llama.cpp CPU (824 MB), SmolLM2-360M Q8 MNN CPU (509 MB), SmolLM2-360M Q8_0 llama.cpp GPU (1,326 MB), SmolLM2-360M Q8 MNN GPU (624 MB), SmolLM2-360M F16 llama.cpp CPU (779 MB), SmolLM2-360M F16 MNN CPU (1,035 MB), SmolLM2-360M F16 llama.cpp GPU (2,225 MB), Qwen3-0.6B Q4_0 llama.cpp CPU (833 MB), Qwen3-0.6B Q4 MNN CPU (589 MB), Qwen3-0.6B Q4_0 llama.cpp GPU (1,552 MB), Qwen3-0.6B Q4 MNN GPU (707 MB), Qwen3-0.6B Q8_0 llama.cpp CPU (1,291 MB), Qwen3-0.6B Q8 MNN CPU (1,029 MB), Qwen3-0.6B Q8_0 llama.cpp GPU (2,017 MB), Qwen3-0.6B Q8 MNN GPU (1,002 MB), Qwen3-0.6B F16 llama.cpp CPU (1,626 MB), Qwen3-0.6B F16 MNN CPU (2,081 MB), Qwen3-0.6B F16 llama.cpp GPU (4,464 MB), Qwen3.5-0.8B Q4_0 llama.cpp CPU (1,115 MB), Qwen3.5-0.8B Q4 MNN CPU (568 MB), Qwen3.5-0.8B Q4_0 llama.cpp GPU (1,883 MB), Qwen3.5-0.8B Q4 MNN GPU (733 MB), Qwen3.5-0.8B Q8_0 llama.cpp CPU (1,735 MB), Qwen3.5-0.8B Q8 MNN CPU (940 MB), Qwen3.5-0.8B Q8_0 llama.cpp GPU (2,273 MB), Qwen3.5-0.8B Q8 MNN GPU (1,108 MB), Qwen3.5-0.8B F16 llama.cpp CPU (1,641 MB), Qwen3.5-0.8B F16 MNN CPU (3,068 MB), Qwen3.5-0.8B F16 llama.cpp GPU (4,685 MB), Qwen3-1.7B Q4_0 llama.cpp CPU (2,140 MB), Qwen3-1.7B Q4 MNN CPU (1,286 MB), Qwen3-1.7B Q4_0 llama.cpp GPU (3,113 MB), Qwen3-1.7B Q4 MNN GPU (1,443 MB), Qwen3-1.7B Q8_0 llama.cpp CPU (3,520 MB), Qwen3-1.7B Q8 MNN CPU (2,716 MB), Qwen3-1.7B Q8_0 llama.cpp GPU (5,169 MB), Qwen3-1.7B Q8 MNN GPU (2,479 MB), Qwen3-1.7B F16 llama.cpp CPU (4,115 MB), Qwen3-1.7B F16 MNN CPU (5,220 MB), Qwen3-1.7B F16 llama.cpp GPU (11,362 MB), Qwen3.5-2B Q4_0 llama.cpp CPU (2,523 MB), Qwen3.5-2B Q4 MNN CPU (1,512 MB), Qwen3.5-2B Q4_0 llama.cpp GPU (2,980 MB), Qwen3.5-2B Q4 MNN GPU (1,470 MB), Qwen3.5-2B Q8_0 llama.cpp CPU (4,142 MB), Qwen3.5-2B Q8 MNN CPU (2,206 MB), Qwen3.5-2B Q8_0 llama.cpp GPU (4,157 MB), Qwen3.5-2B Q8 MNN GPU (2,810 MB), Qwen3.5-2B F16 llama.cpp CPU (3,907 MB), Qwen3.5-2B F16 MNN CPU (6,475 MB), Qwen3.5-2B F16 llama.cpp GPU (10,039 MB), Qwen3-4B Q4_0 llama.cpp CPU (4,561 MB), Qwen3-4B Q4 MNN CPU (2,772 MB), Qwen3-4B Q4_0 llama.cpp GPU (5,647 MB), Qwen3-4B Q4 MNN GPU (2,964 MB), Qwen3-4B Q8_0 llama.cpp CPU (8,715 MB), Qwen3-4B Q8_0 llama.cpp GPU (9,544 MB), Qwen3-4B Q8 MNN GPU (4,975 MB), Qwen3-4B F16 llama.cpp CPU (8,212 MB), Qwen3-4B F16 llama.cpp GPU (18,196 MB), Qwen3.5-4B Q4_0 llama.cpp CPU (5,263 MB), Qwen3.5-4B Q4 MNN CPU (2,609 MB), Qwen3.5-4B Q4_0 llama.cpp GPU (4,633 MB), Qwen3.5-4B Q4 MNN GPU (3,040 MB), Qwen3.5-4B Q8 MNN CPU (5,355 MB), Qwen3.5-4B Q8_0 llama.cpp GPU (6,406 MB), Qwen3.5-4B Q8 MNN GPU (5,586 MB)
- **Prefill under 190 tokens/s (27):** SmolLM2-360M F16 llama.cpp CPU (95.5), Qwen3-0.6B F16 llama.cpp CPU (67.2), Qwen3-0.6B F16 MNN CPU (184), Qwen3.5-0.8B F16 llama.cpp CPU (61), Qwen3-1.7B Q4_0 llama.cpp CPU (144), Qwen3-1.7B Q4 MNN CPU (103), Qwen3-1.7B Q8_0 llama.cpp CPU (150), Qwen3-1.7B Q8 MNN CPU (136), Qwen3-1.7B Q8_0 llama.cpp GPU (164), Qwen3-1.7B F16 llama.cpp CPU (15.9), Qwen3-1.7B F16 MNN CPU (79.4), Qwen3.5-2B Q4_0 llama.cpp CPU (150), Qwen3.5-2B Q4 MNN CPU (158), Qwen3.5-2B Q8_0 llama.cpp CPU (159), Qwen3.5-2B Q8 MNN CPU (169), Qwen3.5-2B F16 llama.cpp CPU (23.5), Qwen3.5-2B F16 MNN CPU (113), Qwen3-4B Q4_0 llama.cpp CPU (56.4), Qwen3-4B Q4 MNN CPU (41), Qwen3-4B Q8_0 llama.cpp CPU (58.8), Qwen3-4B Q8_0 llama.cpp GPU (63.7), Qwen3-4B Q8 MNN GPU (180), Qwen3-4B F16 llama.cpp CPU (8.93), Qwen3-4B F16 llama.cpp GPU (88.2), Qwen3.5-4B Q4_0 llama.cpp CPU (59.8), Qwen3.5-4B Q4 MNN CPU (62.5), Qwen3.5-4B Q8 MNN CPU (67.6)
- **Decode under 8 tokens/s (2):** Qwen3-4B F16 llama.cpp CPU (6.87), Qwen3-4B F16 llama.cpp GPU (7.42)
- **Energy over 10.1 J per request (1):** Qwen3-4B F16 llama.cpp CPU (21.2 J)
- **Cannot run on this phone (11):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-2B F16 MNN GPU (crash/error (exit 139)), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM)

</details>

### H19

**Hard · OnePlus 8 Pro · ner_bc5cdr · Reference-manager highlight tags** (feature inside an app): tag the drugs and diseases in a sentence the user highlights in a reference-manager app. 32 prefilled + 45 answer tokens per request (40-token prefix cached); first token ≤ 0.5 s, answer done ≤ 3 s; 20 requests ≤ 0.5% of a charge a day.

Limits: peak memory ≤ 1,024 MB · prefill ≥ 64 tokens/s · decode ≥ 18 tokens/s · energy ≤ 15.7 J per request.

**Pick: Qwen3.5-0.8B Q8, MNN, CPU** (926 MB, 182 / 26 tokens/s, 11.5 J). Kept 23 of 104 configurations (22%); 56 filtered out; 25 cannot run on this phone. The Factory's most accurate ner_bc5cdr student (0.8301 span F1, Qwen3.5-0.8B Q4_K_M) fits under these limits.

![H19](figures/scenarios/H19.png)

<details><summary>Kept pool (23), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| Qwen3.5-0.8B Q8 MNN CPU **(pick)** | 926 | 182 | 26 | 11.5 |
| Qwen3.5-0.8B Q4 MNN CPU | 550 | 167 | 45.9 | 7.04 |
| Qwen3.5-0.8B Q4 MNN GPU | 583 | 207 | 24.1 | 5.66 |
| Qwen3-0.6B Q8 MNN CPU | 962 | 239 | 27.8 | 11.2 |
| Qwen3-0.6B Q4_0 llama.cpp CPU | 833 | 261 | 48.2 | 7.75 |
| Qwen3-0.6B Q4 MNN CPU | 537 | 227 | 42.8 | 7.22 |
| SmolLM2-360M F16 llama.cpp CPU | 779 | 161 | 30.3 | 11.8 |
| SmolLM2-360M F16 MNN CPU | 803 | 280 | 25.9 | 11.5 |
| SmolLM2-360M Q8_0 llama.cpp CPU | 825 | 377 | 51.2 | 6.52 |
| SmolLM2-360M Q8 MNN CPU | 492 | 342 | 44.6 | 6.94 |
| SmolLM2-360M Q4_0 llama.cpp CPU | 509 | 379 | 71.7 | 4.74 |
| SmolLM2-360M Q4 MNN CPU | 312 | 326 | 67.6 | 4.7 |
| Gemma3-270M F16 llama.cpp CPU | 602 | 484 | 42.8 | 7.88 |
| Gemma3-270M Q8_0 llama.cpp CPU | 634 | 1,013 | 70.4 | 4.76 |
| Gemma3-270M Q8 MNN CPU | 395 | 926 | 46.2 | 6.03 |
| Gemma3-270M Q4_0 llama.cpp CPU | 534 | 1,015 | 84.3 | 3.84 |
| Gemma3-270M Q4 MNN CPU | 261 | 898 | 65.3 | 4.29 |
| SmolLM2-135M F16 llama.cpp CPU | 310 | 448 | 75.5 | 4.81 |
| SmolLM2-135M F16 MNN CPU | 458 | 722 | 66 | 4.71 |
| SmolLM2-135M Q8_0 llama.cpp CPU | 326 | 917 | 116 | 2.91 |
| SmolLM2-135M Q8 MNN CPU | 217 | 867 | 95 | 3.02 |
| SmolLM2-135M Q4_0 llama.cpp CPU | 220 | 919 | 150 | 2.18 |
| SmolLM2-135M Q4 MNN CPU | 152 | 836 | 138 | 2.09 |

</details>

<details><summary>Filtered out (56) and cannot run (25)</summary>

- **Peak memory over 1,024 MB (43):** Gemma3-270M Q4_0 llama.cpp GPU (1,429 MB), Gemma3-270M Q8_0 llama.cpp GPU (1,478 MB), Gemma3-270M F16 MNN CPU (1,435 MB), Gemma3-270M F16 llama.cpp GPU (1,886 MB), SmolLM2-360M Q8_0 llama.cpp GPU (1,216 MB), SmolLM2-360M F16 llama.cpp GPU (1,389 MB), Qwen3-0.6B Q4_0 llama.cpp GPU (1,315 MB), Qwen3-0.6B Q8_0 llama.cpp CPU (1,440 MB), Qwen3-0.6B Q8_0 llama.cpp GPU (1,908 MB), Qwen3-0.6B F16 llama.cpp CPU (1,626 MB), Qwen3-0.6B F16 MNN CPU (1,811 MB), Qwen3-0.6B F16 llama.cpp GPU (2,344 MB), Qwen3.5-0.8B Q4_0 llama.cpp CPU (1,114 MB), Qwen3.5-0.8B Q8_0 llama.cpp CPU (1,735 MB), Qwen3.5-0.8B F16 llama.cpp CPU (1,642 MB), Qwen3.5-0.8B F16 MNN CPU (2,906 MB), Qwen3-1.7B Q4_0 llama.cpp CPU (2,140 MB), Qwen3-1.7B Q4 MNN CPU (1,270 MB), Qwen3-1.7B Q4_0 llama.cpp GPU (2,753 MB), Qwen3-1.7B Q4 MNN GPU (1,211 MB), Qwen3-1.7B Q8_0 llama.cpp CPU (3,678 MB), Qwen3-1.7B Q8 MNN CPU (2,416 MB), Qwen3-1.7B Q8_0 llama.cpp GPU (4,474 MB), Qwen3-1.7B Q8 MNN GPU (2,072 MB), Qwen3-1.7B F16 llama.cpp CPU (4,196 MB), Qwen3-1.7B F16 llama.cpp GPU (4,908 MB), Qwen3.5-2B Q4_0 llama.cpp CPU (2,523 MB), Qwen3.5-2B Q4 MNN CPU (1,218 MB), Qwen3.5-2B Q4 MNN GPU (1,259 MB), Qwen3.5-2B Q8_0 llama.cpp CPU (4,141 MB), Qwen3.5-2B Q8 MNN CPU (2,974 MB), Qwen3.5-2B Q8 MNN GPU (2,221 MB), Qwen3.5-2B F16 llama.cpp CPU (3,908 MB), Qwen3-4B Q4_0 llama.cpp CPU (4,560 MB), Qwen3-4B Q4 MNN CPU (2,755 MB), Qwen3-4B Q4_0 llama.cpp GPU (5,216 MB), Qwen3-4B Q4 MNN GPU (2,580 MB), Qwen3-4B Q8 MNN CPU (5,065 MB), Qwen3-4B Q8 MNN GPU (4,179 MB), Qwen3.5-4B Q4_0 llama.cpp CPU (5,264 MB), Qwen3.5-4B Q4 MNN CPU (2,875 MB), Qwen3.5-4B Q4 MNN GPU (2,655 MB), Qwen3.5-4B Q8 MNN GPU (5,968 MB)
- **Prefill under 64 tokens/s (25):** SmolLM2-135M Q8_0 llama.cpp GPU (11.4), SmolLM2-135M F16 llama.cpp GPU (5.44), Gemma3-270M Q8_0 llama.cpp GPU (11), Gemma3-270M F16 llama.cpp GPU (6.2), SmolLM2-360M Q4_0 llama.cpp GPU (58), SmolLM2-360M Q8_0 llama.cpp GPU (3.76), SmolLM2-360M F16 llama.cpp GPU (2.01), Qwen3-0.6B Q4_0 llama.cpp GPU (35.1), Qwen3-0.6B Q8_0 llama.cpp GPU (2.82), Qwen3-0.6B F16 llama.cpp GPU (1.43), Qwen3-1.7B Q4_0 llama.cpp GPU (28.9), Qwen3-1.7B Q8_0 llama.cpp GPU (0.88), Qwen3-1.7B F16 llama.cpp CPU (27.4), Qwen3-1.7B F16 llama.cpp GPU (0.46), Qwen3.5-2B F16 llama.cpp CPU (28.2), Qwen3-4B Q4_0 llama.cpp CPU (41.1), Qwen3-4B Q4 MNN CPU (32.1), Qwen3-4B Q4_0 llama.cpp GPU (10.9), Qwen3-4B Q4 MNN GPU (31.1), Qwen3-4B Q8 MNN CPU (31), Qwen3-4B Q8 MNN GPU (26.4), Qwen3.5-4B Q4_0 llama.cpp CPU (39.8), Qwen3.5-4B Q4 MNN CPU (29.6), Qwen3.5-4B Q4 MNN GPU (39.5), Qwen3.5-4B Q8 MNN GPU (32.7)
- **Decode under 18 tokens/s (48):** SmolLM2-135M Q4_0 llama.cpp GPU (13.3), SmolLM2-135M Q4 MNN GPU (9.88), SmolLM2-135M Q8_0 llama.cpp GPU (9.26), SmolLM2-135M Q8 MNN GPU (9.84), SmolLM2-135M F16 llama.cpp GPU (9.81), Gemma3-270M Q4_0 llama.cpp GPU (7.09), Gemma3-270M Q4 MNN GPU (8.27), Gemma3-270M Q8_0 llama.cpp GPU (6.11), Gemma3-270M Q8 MNN GPU (8.35), Gemma3-270M F16 llama.cpp GPU (6.35), SmolLM2-360M Q4_0 llama.cpp GPU (9.02), SmolLM2-360M Q4 MNN GPU (9.3), SmolLM2-360M Q8_0 llama.cpp GPU (6.17), SmolLM2-360M Q8 MNN GPU (9.25), SmolLM2-360M F16 llama.cpp GPU (6.34), Qwen3-0.6B Q4_0 llama.cpp GPU (3.49), Qwen3-0.6B Q4 MNN GPU (9.15), Qwen3-0.6B Q8_0 llama.cpp GPU (4.35), Qwen3-0.6B Q8 MNN GPU (8.89), Qwen3-0.6B F16 MNN CPU (16.5), Qwen3-0.6B F16 llama.cpp GPU (4.5), Qwen3.5-0.8B Q8 MNN GPU (17.9), Qwen3.5-0.8B F16 llama.cpp CPU (14.2), Qwen3.5-0.8B F16 MNN CPU (14.4), Qwen3-1.7B Q4_0 llama.cpp GPU (2.58), Qwen3-1.7B Q4 MNN GPU (9.06), Qwen3-1.7B Q8_0 llama.cpp CPU (12), Qwen3-1.7B Q8 MNN CPU (10.9), Qwen3-1.7B Q8_0 llama.cpp GPU (3.24), Qwen3-1.7B Q8 MNN GPU (8.38), Qwen3-1.7B F16 llama.cpp CPU (6.88), Qwen3-1.7B F16 llama.cpp GPU (3.09), Qwen3.5-2B Q4_0 llama.cpp CPU (17.4), Qwen3.5-2B Q4 MNN GPU (14.2), Qwen3.5-2B Q8_0 llama.cpp CPU (10.6), Qwen3.5-2B Q8 MNN CPU (11.2), Qwen3.5-2B Q8 MNN GPU (9.33), Qwen3.5-2B F16 llama.cpp CPU (6.07), Qwen3-4B Q4_0 llama.cpp CPU (8.93), Qwen3-4B Q4 MNN CPU (8.66), Qwen3-4B Q4_0 llama.cpp GPU (1.66), Qwen3-4B Q4 MNN GPU (6.33), Qwen3-4B Q8 MNN CPU (4.85), Qwen3-4B Q8 MNN GPU (0.71), Qwen3.5-4B Q4_0 llama.cpp CPU (8.01), Qwen3.5-4B Q4 MNN CPU (9.25), Qwen3.5-4B Q4 MNN GPU (7.07), Qwen3.5-4B Q8 MNN GPU (3.96)
- **Energy over 15.7 J per request (32):** SmolLM2-135M F16 llama.cpp GPU (18 J), Gemma3-270M F16 llama.cpp GPU (21.4 J), SmolLM2-360M Q8_0 llama.cpp GPU (26.4 J), Qwen3-0.6B Q4_0 llama.cpp GPU (17.5 J), Qwen3-0.6B F16 llama.cpp CPU (19.5 J), Qwen3-0.6B F16 MNN CPU (18.3 J), Qwen3.5-0.8B F16 llama.cpp CPU (24.6 J), Qwen3.5-0.8B F16 MNN CPU (21.2 J), Qwen3-1.7B Q4_0 llama.cpp CPU (17.8 J), Qwen3-1.7B Q4 MNN CPU (18.1 J), Qwen3-1.7B Q4_0 llama.cpp GPU (28.3 J), Qwen3-1.7B Q4 MNN GPU (15.8 J), Qwen3-1.7B Q8_0 llama.cpp CPU (27.7 J), Qwen3-1.7B Q8 MNN CPU (28.8 J), Qwen3-1.7B Q8 MNN GPU (23.8 J), Qwen3-1.7B F16 llama.cpp CPU (51.8 J), Qwen3.5-2B Q4_0 llama.cpp CPU (20.2 J), Qwen3.5-2B Q4 MNN CPU (16.6 J), Qwen3.5-2B Q8_0 llama.cpp CPU (30.8 J), Qwen3.5-2B Q8 MNN CPU (27.6 J), Qwen3.5-2B Q8 MNN GPU (21.8 J), Qwen3.5-2B F16 llama.cpp CPU (56.8 J), Qwen3-4B Q4_0 llama.cpp CPU (38.5 J), Qwen3-4B Q4 MNN CPU (41.2 J), Qwen3-4B Q4_0 llama.cpp GPU (59.3 J), Qwen3-4B Q4 MNN GPU (34.3 J), Qwen3-4B Q8 MNN CPU (66.7 J), Qwen3-4B Q8 MNN GPU (98.9 J), Qwen3.5-4B Q4_0 llama.cpp CPU (42.9 J), Qwen3.5-4B Q4 MNN CPU (37.1 J), Qwen3.5-4B Q4 MNN GPU (30.3 J), Qwen3.5-4B Q8 MNN GPU (50.9 J)
- **No energy reading (5):** SmolLM2-360M F16 llama.cpp GPU, Qwen3-0.6B Q8_0 llama.cpp GPU, Qwen3-0.6B F16 llama.cpp GPU, Qwen3-1.7B Q8_0 llama.cpp GPU, Qwen3-1.7B F16 llama.cpp GPU
- **Cannot run on this phone (25):** SmolLM2-135M F16 MNN GPU (crash/error (exit 139)), Gemma3-270M F16 MNN GPU (crash/error (exit 139)), SmolLM2-360M F16 MNN GPU (crash/error (exit 139)), Qwen3-0.6B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-0.8B Q4_0 llama.cpp GPU (not run), Qwen3.5-0.8B Q8_0 llama.cpp GPU (not run), Qwen3.5-0.8B F16 llama.cpp GPU (not run), Qwen3.5-0.8B F16 MNN GPU (crash/error (exit 139)), Qwen3-1.7B F16 MNN CPU (does not fit in RAM), Qwen3-1.7B F16 MNN GPU (crash/error (exit 139)), Qwen3.5-2B Q4_0 llama.cpp GPU (not run), Qwen3.5-2B Q8_0 llama.cpp GPU (not run), Qwen3.5-2B F16 MNN CPU (does not fit in RAM), Qwen3.5-2B F16 llama.cpp GPU (not run), Qwen3.5-2B F16 MNN GPU (crash/error (exit 139)), Qwen3-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp GPU (crash/error (exit 1)), Qwen3-4B F16 llama.cpp CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3-4B F16 llama.cpp GPU (does not fit in RAM), Qwen3-4B F16 MNN GPU (does not fit in RAM), Qwen3.5-4B Q4_0 llama.cpp GPU (not run), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3.5-4B Q8 MNN CPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp GPU (not run)

</details>

### H20

**Hard · Redmi 9A · multiconer · Long-press smart actions** (background service): a system feature: find the entities in text the user long-presses on screen, to offer actions. 22 prefilled + 35 answer tokens per request (153-token prefix cached); first token ≤ 1 s, answer done ≤ 5 s; 20 requests ≤ 0.5% of a charge a day.

Limits: peak memory ≤ 512 MB · prefill ≥ 22 tokens/s · decode ≥ 9 tokens/s · energy ≤ 17.4 J per request.

**Pick: SmolLM2-135M Q8, MNN, CPU** (225 MB, 32.5 / 13.2 tokens/s, 3.39 J). Kept 2 of 52 configurations (4%); 32 filtered out; 18 cannot run on this phone. The Factory's most accurate multiconer student (0.6532 micro-F1, Qwen3-4B-Instruct-2507 Q8_0) **does not fit** under these limits.

![H20](figures/scenarios/H20.png)

<details><summary>Kept pool (2), most capable first</summary>

| Configuration | Peak memory (MB) | Prefill (tokens/s) | Decode (tokens/s) | Energy (J per request) |
|---|--:|--:|--:|--:|
| SmolLM2-135M Q8 MNN CPU **(pick)** | 225 | 32.5 | 13.2 | 3.39 |
| SmolLM2-135M Q4 MNN CPU | 158 | 36.5 | 16.3 | 2.8 |

</details>

<details><summary>Filtered out (32) and cannot run (18)</summary>

- **Peak memory over 512 MB (22):** SmolLM2-135M F16 MNN CPU (637 MB), Gemma3-270M Q8 MNN CPU (745 MB), Gemma3-270M F16 llama.cpp CPU (590 MB), Gemma3-270M F16 MNN CPU (1,681 MB), SmolLM2-360M F16 llama.cpp CPU (773 MB), SmolLM2-360M F16 MNN CPU (1,614 MB), Qwen3-0.6B Q4_0 llama.cpp CPU (572 MB), Qwen3-0.6B Q4 MNN CPU (673 MB), Qwen3-0.6B Q8_0 llama.cpp CPU (907 MB), Qwen3-0.6B Q8 MNN CPU (1,023 MB), Qwen3-0.6B F16 llama.cpp CPU (1,612 MB), Qwen3.5-0.8B Q4_0 llama.cpp CPU (599 MB), Qwen3.5-0.8B Q4 MNN CPU (715 MB), Qwen3.5-0.8B Q8_0 llama.cpp CPU (910 MB), Qwen3.5-0.8B Q8 MNN CPU (1,241 MB), Qwen3.5-0.8B F16 llama.cpp CPU (1,615 MB), Qwen3-1.7B Q4_0 llama.cpp CPU (1,340 MB), Qwen3-1.7B Q4 MNN CPU (1,543 MB), Qwen3-1.7B Q8 MNN CPU (2,357 MB), Qwen3.5-2B Q4_0 llama.cpp CPU (1,307 MB), Qwen3.5-2B Q4 MNN CPU (1,663 MB), Qwen3.5-2B Q8_0 llama.cpp CPU (2,116 MB)
- **Prefill under 22 tokens/s (28):** SmolLM2-135M Q4_0 llama.cpp CPU (11.6), SmolLM2-135M Q8_0 llama.cpp CPU (11.2), SmolLM2-135M F16 llama.cpp CPU (1.54), Gemma3-270M Q4_0 llama.cpp CPU (11.7), Gemma3-270M Q8_0 llama.cpp CPU (11.3), Gemma3-270M F16 llama.cpp CPU (1.64), SmolLM2-360M Q4_0 llama.cpp CPU (5.39), SmolLM2-360M Q4 MNN CPU (14.8), SmolLM2-360M Q8_0 llama.cpp CPU (5.14), SmolLM2-360M Q8 MNN CPU (12.7), SmolLM2-360M F16 llama.cpp CPU (0.54), SmolLM2-360M F16 MNN CPU (15.9), Qwen3-0.6B Q4_0 llama.cpp CPU (3.31), Qwen3-0.6B Q4 MNN CPU (11.4), Qwen3-0.6B Q8_0 llama.cpp CPU (3.18), Qwen3-0.6B Q8 MNN CPU (9.59), Qwen3-0.6B F16 llama.cpp CPU (0.38), Qwen3.5-0.8B Q4_0 llama.cpp CPU (4.59), Qwen3.5-0.8B Q4 MNN CPU (9.1), Qwen3.5-0.8B Q8_0 llama.cpp CPU (4.31), Qwen3.5-0.8B Q8 MNN CPU (7.75), Qwen3.5-0.8B F16 llama.cpp CPU (0.33), Qwen3-1.7B Q4_0 llama.cpp CPU (1.78), Qwen3-1.7B Q4 MNN CPU (4.75), Qwen3-1.7B Q8 MNN CPU (3.76), Qwen3.5-2B Q4_0 llama.cpp CPU (2.2), Qwen3.5-2B Q4 MNN CPU (4.58), Qwen3.5-2B Q8_0 llama.cpp CPU (2.03)
- **Decode under 9 tokens/s (32):** SmolLM2-135M Q4_0 llama.cpp CPU (5.76), SmolLM2-135M Q8_0 llama.cpp CPU (5.6), SmolLM2-135M F16 llama.cpp CPU (1.09), SmolLM2-135M F16 MNN CPU (8.17), Gemma3-270M Q4_0 llama.cpp CPU (4.65), Gemma3-270M Q4 MNN CPU (7.72), Gemma3-270M Q8_0 llama.cpp CPU (4.56), Gemma3-270M Q8 MNN CPU (6.71), Gemma3-270M F16 llama.cpp CPU (0.59), Gemma3-270M F16 MNN CPU (4.2), SmolLM2-360M Q4_0 llama.cpp CPU (2.95), SmolLM2-360M Q4 MNN CPU (8.58), SmolLM2-360M Q8_0 llama.cpp CPU (2.82), SmolLM2-360M Q8 MNN CPU (7.55), SmolLM2-360M F16 llama.cpp CPU (0.43), SmolLM2-360M F16 MNN CPU (4.1), Qwen3-0.6B Q4_0 llama.cpp CPU (1.68), Qwen3-0.6B Q4 MNN CPU (5.83), Qwen3-0.6B Q8_0 llama.cpp CPU (1.67), Qwen3-0.6B Q8 MNN CPU (5.35), Qwen3-0.6B F16 llama.cpp CPU (0.26), Qwen3.5-0.8B Q4_0 llama.cpp CPU (2.17), Qwen3.5-0.8B Q4 MNN CPU (5.82), Qwen3.5-0.8B Q8_0 llama.cpp CPU (2.2), Qwen3.5-0.8B Q8 MNN CPU (4.65), Qwen3.5-0.8B F16 llama.cpp CPU (0.21), Qwen3-1.7B Q4_0 llama.cpp CPU (1.07), Qwen3-1.7B Q4 MNN CPU (3.35), Qwen3-1.7B Q8 MNN CPU (2.49), Qwen3.5-2B Q4_0 llama.cpp CPU (1.24), Qwen3.5-2B Q4 MNN CPU (3.25), Qwen3.5-2B Q8_0 llama.cpp CPU (1.2)
- **Energy over 17.4 J per request (15):** SmolLM2-135M F16 llama.cpp CPU (36.7 J), Gemma3-270M F16 llama.cpp CPU (57.1 J), SmolLM2-360M F16 llama.cpp CPU (96.2 J), Qwen3-0.6B Q4_0 llama.cpp CPU (23.7 J), Qwen3-0.6B Q8_0 llama.cpp CPU (27.5 J), Qwen3-0.6B F16 llama.cpp CPU (150 J), Qwen3.5-0.8B Q4_0 llama.cpp CPU (25.5 J), Qwen3.5-0.8B Q8_0 llama.cpp CPU (29.9 J), Qwen3.5-0.8B F16 llama.cpp CPU (226 J), Qwen3-1.7B Q4_0 llama.cpp CPU (44.5 J), Qwen3-1.7B Q4 MNN CPU (19 J), Qwen3-1.7B Q8 MNN CPU (29.8 J), Qwen3.5-2B Q4_0 llama.cpp CPU (50.2 J), Qwen3.5-2B Q4 MNN CPU (21.8 J), Qwen3.5-2B Q8_0 llama.cpp CPU (56.6 J)
- **Cannot run on this phone (18):** Qwen3-0.6B F16 MNN CPU (does not fit in RAM), Qwen3.5-0.8B F16 MNN CPU (does not fit in RAM), Qwen3-1.7B Q8_0 llama.cpp CPU (crash/error (exit 1)), Qwen3-1.7B F16 llama.cpp CPU (does not fit in RAM), Qwen3-1.7B F16 MNN CPU (does not fit in RAM), Qwen3.5-2B Q8 MNN CPU (does not fit in RAM), Qwen3.5-2B F16 llama.cpp CPU (does not fit in RAM), Qwen3.5-2B F16 MNN CPU (does not fit in RAM), Qwen3-4B Q4_0 llama.cpp CPU (does not fit in RAM), Qwen3-4B Q4 MNN CPU (does not fit in RAM), Qwen3-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3-4B Q8 MNN CPU (does not fit in RAM), Qwen3-4B F16 llama.cpp CPU (does not fit in RAM), Qwen3-4B F16 MNN CPU (does not fit in RAM), Qwen3.5-4B Q4_0 llama.cpp CPU (does not fit in RAM), Qwen3.5-4B Q4 MNN CPU (does not fit in RAM), Qwen3.5-4B Q8_0 llama.cpp CPU (does not fit in RAM), Qwen3.5-4B Q8 MNN CPU (does not fit in RAM)

</details>


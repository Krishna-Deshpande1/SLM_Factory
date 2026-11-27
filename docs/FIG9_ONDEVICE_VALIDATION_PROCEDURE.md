# Fig. 9a/9b on-device validation: step-by-step procedure

Goal: run the two final models of Fig. 9a/9b on their real phones with real held-out requests, and compare the
measured numbers directly with each requirement (and with what our lookup table predicted).

The measurement kit already exists: `hardware/Benchmark-Harness/paper_table5/fig9_validation/` on
`evanly-gh/SLM_Factory` `origin/main` (commit c5d26e9, "Harness: on-phone validation of the Fig. 9 models"). Its own
`README.md` is the authority for flags and statistics. This document is the order of operations plus what to check
and report.

## What is being measured

| | Fig. 9a (scenario `m07`) | Fig. 9b (scenario `h09`) |
|---|---|---|
| Phone | OnePlus 8 Pro (IN2025) | Galaxy S23 (SM-S911x) |
| Model | `evanlyhf/MobileAIFactory-BC5CDR-NER-Qwen3.5-0.8B-MNN-4bit-OnePlus8Pro` | `evanlyhf/MobileAIFactory-DialogSum-Qwen3-0.6B-MNN-8bit-GalaxyS23` |
| Engine | MNN, CPU, 4 threads | MNN, CPU, 4 threads |
| Peak memory | <= 5,800 MB | <= 1,024 MB |
| Prefill | >= 2.96 tokens/s | >= 350 tokens/s |
| Decode | >= 5 tokens/s | >= 5 tokens/s |
| Energy per request | <= 15.66 J | <= 90 J |
| Lookup table says (`docs/RESULTS.md`) | 550 MB peak, prefill 166.6 t/s, decode 45.9 t/s, 1.4e5 uJ/token decode | 856 MB peak, prefill 368.0 t/s, decode 49.8 t/s, 1.8e5 uJ/token decode |
| Profile's per-request energy | 7.04 J | 10.4 J |

300 consecutive held-out requests per run, real prompt and answer lengths, back to back.

## Step 0. Get the kit (without disturbing your existing repos)

The kit is only on `origin/main` of Evan's repo. Your local `~/SLM_Factory_GitHub` has diverged from it (ahead 223,
behind 227), so do not pull or merge there. Make a separate, detached checkout of `origin/main`:

```bash
git -C ~/SLM_Factory_GitHub fetch origin
git -C ~/SLM_Factory_GitHub worktree add --detach ~/SLM_Factory_fig9 origin/main
```

Everything below runs from `~/SLM_Factory_fig9/hardware/Benchmark-Harness/paper_table5` (call it `PT5`). This is a new
folder; nothing in your repos changes. (Alternative: a fresh `git clone git@github.com:evanly-gh/SLM_Factory.git`.)

## Step 1. Get the request files from Evan

`requests/m07.jsonl` and `requests/h09.jsonl` are not in git (DialogSum text is CC BY-NC-SA). They are not on this
machine yet. Ask Evan for them, put them in `PT5/fig9_validation/requests/`, then verify:

```bash
cd PT5/fig9_validation/requests
shasum -a 256 m07.jsonl h09.jsonl
# m07: 6df1d6c33a57505f13b112c190283165f2ebcdbbbddf2c5dbd303a55fe71342c
# h09: 8f1a392f7950c8eec508be30964785778182e5df65b62eac203a0b6b2ee45cd1
```

Do not run anything until both hashes match.

## Step 2. One-time computer setup

Follow `PT5/README.md` "One-time setup". On this Mac you already have `adb`
(`~/Library/Android/sdk/platform-tools`), a JDK (openjdk 17, has `javac`) and Android NDKs 27/29/30. Still needed in
the new checkout:

- the `.venv_pb` environment from `PT5/requirements.txt` (includes `huggingface_hub` and `perfetto`);
- CMake from Android Studio's SDK Manager;
- about 1.3 GB free for the two models (about 38 GB free now);
- the computer and both phones on the same Wi-Fi network.

## Step 3. Build MNN and the request runner (once, about 15 minutes)

```bash
cd PT5
python fig9_validation/build_pb_requests.py
```

This builds MNN at the commit the factory scored the models with (47ccf6c) plus the `pb_requests` runner. If 47ccf6c
does not build or load, use the documented fallback and **write down that you did**:

```bash
python fig9_validation/build_pb_requests.py --mnn-ref master --push --serial <serial>
# then add --mnn-sha <the commit it prints> to every run_fig9.py command
```

## Step 4. OnePlus 8 Pro, Fig. 9a (`m07`)

Start with the phone charged above about 80%, in a cool room. Plug in by USB (`adb devices` shows `<USB_SERIAL>`).

```bash
python fig9_validation/build_pb_requests.py --push-only --serial <USB_SERIAL>
python fig9_validation/run_fig9.py --scenario m07 --serial <USB_SERIAL> --prepare
python energy_probe.py wireless --serial <USB_SERIAL>
```

`--prepare` pushes the model (about 0.65 GB) and the requests and measures nothing. `energy_probe.py wireless` prints
`<IP>:5555`. **Unplug the cable now.** Energy is only valid on battery, and the run refuses to start on external power.

Headline run (reference answer lengths, three batches, each from a cool start):

```bash
python fig9_validation/run_fig9.py --scenario m07 --serial <IP>:5555 --repeats 3
```

Sensitivity run (the model's own answer lengths):

```bash
python fig9_validation/run_fig9.py --scenario m07 --serial <IP>:5555 --answer-length eos
```

## Step 5. Galaxy S23, Fig. 9b (`h09`)

Same as step 4 with `h09` and the S23's serial. Charge above about 80% first.

```bash
python fig9_validation/build_pb_requests.py --push-only --serial <USB_SERIAL>
python fig9_validation/run_fig9.py --scenario h09 --serial <USB_SERIAL> --prepare
python energy_probe.py wireless --serial <USB_SERIAL>      # then UNPLUG
python fig9_validation/run_fig9.py --scenario h09 --serial <IP>:5555 --repeats 3
python fig9_validation/run_fig9.py --scenario h09 --serial <IP>:5555 --answer-length eos
```

## Rules while running

- Let the cool-down gate wait (battery <= 28 C before each batch). Never bypass it.
- Never use `--allow-powered` for the reported runs.
- Do not edit thresholds or measurement code to make a run pass. If a run aborts, read `session.json` and `raw/` in
  its results folder, fix the cause, and rerun that batch.
- Ctrl+C restores the phone's settings.
- Report what you measure, including any FAIL. Do not rerun until it passes.
- Expect 10-40 minutes per batch, mostly cool-down. Per phone: 3 batches for the headline plus 1 for the sensitivity
  run, so roughly 40 minutes to 2.5 hours. Whole task: about 3-6 hours including the build.

## Step 6. Collect and check the results

Each run writes `PT5/results/fig9_<scenario>_<profile>_<answer-length>_<stamp>/` with `summary.md`, `summary.json`,
`requests.csv`, `session.json`, `raw/` and `energy/`. To recompute a summary without the phone:

```bash
python fig9_validation/run_fig9.py --summarize <results dir>
```

Per phone, fill this table from `summary.md` (headline run) and mark PASS/FAIL:

| Number | Requirement | Lookup table | Measured (median across 3 repeats, with spread) | PASS/FAIL |
|---|---|---|---|---|
| Peak memory (max Pss; VmHWM as a check) | | | | |
| Prefill tokens/s, median | | | | |
| Prefill tokens/s, p95 (slow tail = 5th percentile) | | | | |
| Decode tokens/s, median | | | | |
| Decode tokens/s, p95 (slow tail) | | | | |
| Energy per request (batch energy net of idle / 300) | | | | |

Also record: Android version and model of each phone, thermal throttling during a batch (battery temperature and CPU
caps are logged), a gate that kept waiting, whether the MNN fallback was used, and any Wi-Fi drop in airplane mode.
Send Evan the whole results folder for every run plus this note.

## How to read the comparison with the lookup table

The question you care about is how accurate the lookup table is. Read the numbers like this:

- Compare against the **requirement** for PASS/FAIL (this is what Fig. 9 claims).
- Compare against the **lookup table** to judge accuracy, but expect differences that are not lookup-table errors:
  the profile was measured on the base model with a synthetic 256 + 256-token workload, while this run uses the
  fine-tuned export (HQQ for M07, 8-bit for H09) with real requests and fresh context for every request.
- Requirement-shaped energy and time to first token will read conservatively high, because the requirement assumed a
  cached instruction prefix (40 / 30 tokens) and this run prefills every request in full. Prefill tokens/s is
  comparable.
- Energy is whole phone net of idle, the same definition as the lookup table. It is a batch total divided by 300,
  not a per-request measurement. The per-request values in `requests.csv` are indicative only.
- Requests run back to back, so the phone warms during a batch. Only the batch start is cool.

## Known risks

- MNN 47ccf6c may not build or load on a phone (fallback above).
- The OnePlus 8 Pro is awake with only the panel off during runs, because it caps its CPU when asleep. This matches
  its profile.
- The profile's 8 Pro prefill (166.6 t/s) has a large spread (+/- 16), so a measured median somewhat different from it
  is not necessarily an error.

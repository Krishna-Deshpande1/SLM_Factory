## SLM Factory Hardware Repository

This repository contains the work that I've done for integrating SLM Inference on various mobile devices across various inference engines (llama.cpp, MNN), gathering metrics, and storing results. This is a work in progress.

## Phases

| | Question it answers | Where | Results |
|---|---|---|---|
| Base tooling | How do I convert a model and benchmark it on a phone (speed, memory, energy)? | `Model-Conversion/`, `SmolChat-Android/`, `Benchmark-Harness/` (autobench, sweep), `mnn-benchmark-harness/` | `Benchmark-Harness/sweep_results/` |
| **Phase 1** | Per phone, which model × quantization × engine × backend is fast, small and frugal enough? (model-pool lookup table + replication of the paper's Table 5) | `Benchmark-Harness/paper_table5/` | `Benchmark-Harness/paper_table5/results/all_results.md`, [`docs/RESULTS.md`](docs/RESULTS.md) |
| **Phase 2** | Do the ten fine-tuned models still answer correctly when run on the phone with llama.cpp, on CPU and on GPU? | `Benchmark-Harness/ondevice_eval/` | [`docs/ondevice_full_eval_results.md`](docs/ondevice_full_eval_results.md), [`docs/ondevice_full_eval_gpu_vs_cpu.md`](docs/ondevice_full_eval_gpu_vs_cpu.md) |

Phase 1 measures how fast and how large; Phase 2 measures how accurate. Phase 2 reuses Phase 1's pinned and head llama.cpp builds and its phone setup.

## Repository layout

| Path | What it is |
|---|---|
| `Model-Conversion/` | `convert_to_gguf.py` (Hugging Face → BF16 / Q4_K_M / Q8_0 GGUF) and `convert_to_mnn.py` (Hugging Face → MNN 16 / 4 / 8-bit) |
| `SmolChat-Android/` | The SmolChat Android app (llama.cpp runtime) with a headless benchmark receiver, and the vendored `llama.cpp` it is built from (also used for GGUF conversion) |
| `Benchmark-Harness/` | `run_autobench.py` (benchmarks a GGUF in SmolChat), `bench_common.py` (shared readiness gate, page-cache eviction, Perfetto energy), `run_model_sweep.sh` (unattended sweep over models × engines × backends × precisions) |
| `Benchmark-Harness/paper_table5/` | **Phase 1**: the Table 5 replication harness; measures the model pool on each phone (prefill / decode tokens/s, energy, size, peak memory), replicates the paper on the OnePlus 15, and builds the lookup table `results/all_results.md`. Own setup and instructions in its [README](Benchmark-Harness/paper_table5/README.md) |
| `Benchmark-Harness/ondevice_eval/` | **Phase 2**: on-device **accuracy** of the ten fine-tuned models (llama.cpp `llama-server` on the phone, CPU and GPU, whole eval sets), with the runner, scorers, eval sets and results. Own instructions in its [README](Benchmark-Harness/ondevice_eval/README.md) |
| `Benchmark-Harness/mnn_eval/` | **Phase 2 (MNN)**: on-device accuracy of the ten MNN fine-tuned models (MNN `Llm` API, CPU and OpenCL GPU, whole eval sets); see its README and [`docs/mnn_ondevice_eval_results.md`](docs/mnn_ondevice_eval_results.md) |
| `mnn-benchmark-harness/` | `run_mnn_autobench.py` (benchmarks an MNN model in MNN Chat), `compare_engines.py` (result tables and filters) |
| `docs/` | Write-ups: [`RESULTS.md`](docs/RESULTS.md) (Phase 1: four phones in the paper's Table 5 layout), `HARNESS_VALIDATION.md`, `BASELINE_COMPARISON*.md`, `SCENARIOS.md`, `REQUIREMENTS.md`, `BENCHMARKING_GUIDE.md`, `DEBUG.md` (Phase 1 and the harness); `ondevice_full_eval_results.md` and `ondevice_full_eval_gpu_vs_cpu.md` (Phase 2) |
| `Power-Monitor/` | Optional Monsoon HVPM power-meter reading, used by both harnesses when a meter is attached |
| `scripts/` | `setup_mnn.sh` / `setup_mnn.ps1`: fetch and build the MNN export toolchain |
| `MNN/`, `.venv`, `.venv_mnn` | Created by setup (git-ignored) |

## Setup

### 1. Prerequisites

- **Python 3.10–3.12** (3.12 recommended). 3.13+ is not supported: llama.cpp's converter pins numpy 1.26.
- **Git** and **CMake ≥ 3.22**.
- **A C++ compiler**: Visual Studio 2022 or its Build Tools with "Desktop development with C++" (Windows), Xcode Command Line Tools (macOS), or `build-essential` (Linux). Needed to build `llama-quantize` and `MNNConvert`.
- **Android Studio**, with these installed from its SDK Manager:
  - Android SDK Platform-Tools (`adb`)
  - NDK `27.2.12479018`
  - CMake `3.22.1`

  The scripts find the SDK through `ANDROID_HOME` / `ANDROID_SDK_ROOT`, or Android Studio's default location (`%LOCALAPPDATA%\Android\Sdk`, `~/Library/Android/sdk`, `~/Android/Sdk`). Set `ANDROID_NDK_HOME` to use a different NDK.
- **A Hugging Face account.** Gated models (e.g. `google/gemma-3-270m-it`) need their licence accepted on the model page and a login: `hf auth login` (after step 2).
- **For the sweep script only:** bash. On Windows, use Git Bash.

### 2. Python environment

From the repo root:

```bash
# macOS / Linux
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

```powershell
# Windows (PowerShell)
py -3.12 -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

If a Monsoon power meter is attached, install its library together with the main requirements:
`python -m pip install -r requirements.txt -r requirements-monsoon.txt`.

### 3. llama.cpp tools (GGUF conversion)

Nothing to do up front: `convert_to_gguf.py` uses the vendored `SmolChat-Android/llama.cpp`, and builds `llama-quantize` with CMake the first time it is needed. To build it ahead of time:

```bash
cmake -S SmolChat-Android/llama.cpp -B SmolChat-Android/llama.cpp/build -DCMAKE_BUILD_TYPE=Release
cmake --build SmolChat-Android/llama.cpp/build --config Release --target llama-quantize -j
```

### 4. MNN export toolchain (MNN conversion)

Fetches MNN 3.6.1 (commit `47ccf6c6bb5b`) into `MNN/`, builds `MNNConvert`, and creates `.venv_mnn` with the exporter's dependencies (`requirements-mnn.txt`):

```bash
bash scripts/setup_mnn.sh                                     # macOS / Linux
```

```powershell
powershell -ExecutionPolicy Bypass -File scripts\setup_mnn.ps1   # Windows; run from a "Developer PowerShell for VS 2022" if cmake can't find the compiler
```

Re-running skips finished stages; `--force` / `-Force` rebuilds. To use an existing MNN install instead, set `SLM_MNN_ROOT`, `SLM_MNN_LLMEXPORT`, `SLM_MNN_CONVERT_BIN` and `SLM_MNN_PYTHON`.

### 5. Android apps

**SmolChat (llama.cpp).** Build the CPU and OpenCL APKs and install the one you want to benchmark:

```bash
cd SmolChat-Android
./gradlew :app:assembleCpuDebug :app:assembleOpenclDebug      # Windows: gradlew.bat ...
adb install -r app/build/outputs/apk/cpu/debug/app-cpu-debug.apk
```

Gradle needs `ANDROID_HOME` set (or a `SmolChat-Android/local.properties` with `sdk.dir=...`; Android Studio writes it when you open the project).

**MNN Chat (MNN).** `run_mnn_autobench.py` drives a modified MNN Chat build (`com.alibaba.mnnllm.android` with a `.benchmark.headless.BenchmarkHeadlessReceiver`). **Its source is not in this repository**; it lives in my MNN fork, [`Krishna-Deshpande1/MNN`](https://github.com/Krishna-Deshpande1/MNN) (`master`, commit `3d20497a4`), under `apps/Android/MnnLlmChat/`. Five commits on top of upstream `alibaba/MNN` add the headless benchmark receiver, the warm-up/trials sweep, OpenCL record/replay switching, per-sample power sampling and wall-clock timing tags. Build it with the "Development" section of that app's README (native MNN libraries first, then Gradle; the `standard` flavor) and install it with `adb install -r`. The APK I used was built on 2026-09-29, before the last commit (`3d20497a4`, timing tags), so rebuild from that commit if you need those tags. I have not rebuilt the app from a clean clone.

### 6. Phone

Enable Developer options and USB debugging (or wireless debugging), then check `adb devices` lists the phone. Energy numbers are only valid while the phone is not charging, so use wireless debugging with the cable unplugged for energy runs.

## Usage

Convert a model (outputs land in the `--output` directory):

```bash
cd Model-Conversion
python convert_to_gguf.py --model HuggingFaceTB/SmolLM2-135M-Instruct --output output-smollm2-135m-instruct --quant ALL
python convert_to_mnn.py  --model HuggingFaceTB/SmolLM2-135M-Instruct --output mnn-output-smollm2-135m-instruct --quant ALL
```

Benchmark one configuration:

```bash
cd Benchmark-Harness
python run_autobench.py --model ../Model-Conversion/output-smollm2-135m-instruct/smollm2-135m-instruct-q4_k_m.gguf --n-gpu-layers 0 --energy --output result.json

cd ../mnn-benchmark-harness
adb push ../Model-Conversion/mnn-output-smollm2-135m-instruct/smollm2-135m-instruct-mnn-q4 /data/local/tmp/mnn_models/
python run_mnn_autobench.py --model-path /data/local/tmp/mnn_models/smollm2-135m-instruct-mnn-q4 --backend-type cpu --energy --output result.json
```

Run the whole sweep (converts, installs, pushes and benchmarks every model × engine × backend × precision; resumable):

```bash
bash Benchmark-Harness/run_model_sweep.sh --plan    # show what would run
bash Benchmark-Harness/run_model_sweep.sh
python mnn-benchmark-harness/compare_engines.py --results-dir Benchmark-Harness/sweep_results --list
```

### Accuracy of the fine-tuned models on the phone

**Phase 2.** Separate from the speed/energy benchmarks above: `Benchmark-Harness/ondevice_eval/` runs each of the ten fine-tuned GGUFs (clinc150, sms_spam, calendar_json, xlam_bfcl, ner_bc5cdr, goemotions, gec_bea19, multiconer, dialogsum, topv2) through `llama-server` on the phone and scores the answers with the factory's scorers. It needs:

- `adb` and a prepared phone (step 6), plus Python 3 for the scripts; the model-conversion and MNN setup in steps 2–5 is not needed.
- The `llama-server` binaries in `Benchmark-Harness/paper_table5/third_party/out/` (untracked). `build_llama_server.py` builds them from Phase 1's pinned and head llama.cpp checkouts, so Phase 1's build environment (see its README) must be set up first.
- The fine-tuned GGUFs on Hyak (not in the repo), reached over an ssh ControlMaster.

```bash
cd Benchmark-Harness/ondevice_eval
python3 build_llama_server.py                          # once: llama-server binaries (pinned; --ref head for the Qwen3.5 build)
python3 -u run_full.py --cell gpu --tasks clinc150     # whole eval set; --cell cpu for CPU; omit --tasks for all ten
python3 ondevice_task.py score --task clinc150 --cell gpu --full   # re-score saved outputs, no phone needed
```

The head-build tasks were also re-run on llama.cpp `9c2e0e4` (`build_llama_9c2e.py`, `run_9c2e_rerun.sh`, results in `ondevice_full_9c2e0e4/`); the docs show both commits side by side. MNN accuracy is in `Benchmark-Harness/mnn_eval/`.

Results (OnePlus 15, full eval sets, CPU and GPU): [`docs/ondevice_full_eval_results.md`](docs/ondevice_full_eval_results.md) and [`docs/ondevice_full_eval_gpu_vs_cpu.md`](docs/ondevice_full_eval_gpu_vs_cpu.md). Method, required files and caveats are in the folder's README. Run times there are not performance numbers.

### Environment variables

| Variable | Effect |
|---|---|
| `ANDROID_HOME`, `ANDROID_SDK_ROOT`, `ANDROID_NDK_HOME` | Android SDK / NDK location |
| `SLM_MNN_ROOT`, `SLM_MNN_LLMEXPORT`, `SLM_MNN_CONVERT_BIN`, `SLM_MNN_PYTHON` | Use an MNN toolchain other than `MNN/` + `.venv_mnn` |
| `SLM_MNN_QUANT_BLOCK`, `SLM_MNN_HQQ`, `SLM_MNN_LM_QUANT_BIT` | Override the MNN export recipe (default: 4-bit uses block 32 + HQQ; lm_head at 8-bit) |
| `SLM_QUANT_TIMEOUT_S` | Fixed wall-clock limit for each conversion step |
| `ONDEVICE_SERIAL`, `ERRANT_VENV` | `ondevice_eval` only: phone serial (or `--serial`), and the venv holding ERRANT for the gec_bea19 scorer |

## Known gaps

- The modified MNN Chat app's source is not in this repository but in my MNN fork (see step 5); building it from a clean clone has not been tested, and the APK used for the existing results predates the fork's last commit.
- `Benchmark-Harness/paper_table5/` (Phase 1) has its own environment (`.venv_pb`) and setup, described in its README, and is not covered by the setup above. `Benchmark-Harness/run_llamacpp_table5.py` is a separate work in progress.
- Phase 2 covers llama.cpp (`ondevice_eval/`) and MNN (`mnn_eval/`). The MNN runs use the head MNN build only, because the paper-pinned MNN cannot load the exported models. Like the llama.cpp runs, they need Hyak, the phone and untracked builds, and `prompts.jsonl` is not committed.
- Phase 2 cannot be re-run from the repo alone: it needs the fine-tuned GGUFs on Hyak, the untracked `llama-server` binaries (built with `build_llama_server.py` on top of Phase 1's build setup), and a connected phone. The saved outputs can be re-scored offline (`ondevice_eval/scripts/setup_ondevice_envs.sh` builds the ERRANT and `rouge_score` environments).
- Phase 2's `eval/`, `data/` and `agent/` are copies of the factory's code that match no single upstream commit exactly (65 of 68 files match the 2026-09-29 commit `1af85ff`, three come from the 2026-11-05 state); see `ondevice_eval/PROVENANCE.md`.
- Phase 2 run times are not performance numbers, and the head llama.cpp build's server log does not print GPU offload, so offload for the three head-build tasks (ner_bc5cdr, sms_spam, calendar_json) rests on a separate probe.

<!-- Language: English | 🇹🇷 Türkçe: [README.tr.md](README.tr.md) -->

# Unlocking Tensor-Core Throughput on an RTX 4060 Ti 16 GB (AD106) — My Benchmarks

🇹🇷 **Türkçe sürüm: [README.tr.md](README.tr.md)**

This repository documents **my own before/after measurements** after restoring the full FP16 / BF16 / TF32 tensor rate (with FP32 accumulation) on a **GeForce RTX 4060 Ti 16 GB (AD106)**.

It is an **experience report with benchmarks only**. It does **not** contain or redistribute any NVIDIA firmware, the unlock payload, register offsets, or the tools themselves. For those, see the original open-source projects linked below.

> [!WARNING]
> **Disclaimer.** Experimental; done on my own hardware for research/educational purposes. **No VBIOS/firmware is modified** — the changes are volatile and reset on a full (cold) power-off. This may violate NVIDIA's driver EULA and/or local anti-circumvention law, and may affect your warranty. I am not a lawyer and this is not legal advice. **Use at your own risk.**

## TL;DR

- Consumer Ada (RTX 40) cards run FP16/BF16/TF32 tensor ops **with FP32 accumulation at half rate**. Open-source *pre-driver* tools restore the full rate — the same rate NVIDIA's professional cards get on the same silicon.
- On my 4060 Ti 16 GB the capped paths **roughly doubled**, the uncapped control path was **unchanged**, and output correctness was verified.
- It worked on **both Linux and Windows**. The change is **volatile** (resets on cold power-off) with **no persistent writes** to the card.

## Benchmark

![Tensor throughput: stock vs. unlocked](benchmark_chart.png)

| Instruction (precision) | Stock / locked | Unlocked | Change |
|---|---:|---:|---:|
| FP16 → FP32 accumulate (FMLA32) | 48.3 TFLOP/s | 96.5 TFLOP/s | **2.00×** |
| BF16 → FP32 accumulate (FMLA32) | 48.3 TFLOP/s | 96.5 TFLOP/s | **2.00×** |
| TF32 → FP32 accumulate (FMLA32) | 24.2 TFLOP/s | 48.3 TFLOP/s | **2.00×** |
| FP8 (E4M3) → FP32 accumulate | 96.5 TFLOP/s | 192.0 TFLOP/s | **2.00×** |
| FP16 → FP16 accumulate (FMLA16, *control*) | 96.6 TFLOP/s | 96.5 TFLOP/s | ~1.0× |
| INT8 → INT32 accumulate (IMLA1) | 193 TOP/s | 192 TOP/s | ~1.0× |
| Scalar FP32 FMA (CUDA cores, FFMA) | 23.6 TFLOP/s | 23.5 TFLOP/s | ~1.0× |

**Status:** `MEASURED_THROTTLED` → `MEASURED_UNLOCKED` · FP16/FP32 ratio **2.00× → 1.00×** · correctness verified both runs.

The `FP16 → FP16` row is the control: it is **not** affected by the cap, so it staying flat confirms the measurement is sound. Only the **FP32-accumulate** paths move.

## Test system

| | |
|---|---|
| GPU | Gigabyte GeForce RTX 4060 Ti 16 GB |
| Die / arch | AD106 · Ada Lovelace · `sm_89` |
| SMs / boost | 34 SM · ~2565 MHz |
| VRAM | 16380 MiB · GDDR6 · 128-bit |
| Driver / CUDA | 620.73 · CUDA 13.5 |
| OS tested | Ubuntu 24.04 (Linux) and Windows 11 |

## What the cap is, briefly

NVIDIA ships GeForce cards with the tensor-core rate for FP16/BF16/TF32 **with FP32 accumulation** limited to half of what the same silicon can do. This is the path nearly all AI training and un-quantized inference uses. The professional / workstation cards built on the same die run it at full rate. The unlock removes that software/firmware limit **before the driver binds the card**, so the GPU runs at the full (pro) rate for that session.

## What it means in practice

- **~2× on tensor matmul (FP16/BF16).** This helps matmul-bound work: diffusion image generation (ComfyUI / SDXL) and LoRA / fine-tuning.
- **Little or no change for quantized GGUF LLM inference** — that path doesn't exercise these instructions the same way.
- **It does not make it a bigger card.** Memory bandwidth (128-bit, ~288 GB/s), SM count, gaming and ray-tracing are unchanged. On the tensor-matmul path *alone* the unlocked rate lands around a stock RTX 4080's tensor rate, but overall the card is still a 4060 Ti — bandwidth-bound stages see much less than 2×.

## Steps (high level)

I did **not** write any of the unlock code — I used the existing open-source projects on my own card and measured the result. These are the steps at a high level; I'm intentionally **not** reproducing the register offsets, firmware steps, or build configuration here — those live in the original projects.

**Linux (`gpu-unlock-ada`)**
1. Install the kernel-module project for your distro (it fetches the pinned NVIDIA inputs and verifies them by SHA-256).
2. Add the project's opt-in boot option for your exact card (experimental flag + PCI address) to the kernel command line.
3. Full cold power-off, then boot. The module runs *before* the NVIDIA driver and restores the rate.
4. Verify with the project's PTX benchmark and `nvidia-smi`.

**Windows (`GPU-Tensor-Unlock-Universal`, USB mode)**
1. Run the tool; it detects the card and generates the matching profile automatically.
2. Build a bootable **FAT32 USB** (USB mode — *not* the internal-disk mode).
3. Full cold power-off, boot from the USB, confirm at the prompt; it applies the unlock and then chains into Windows.
4. Verify with the built-in tensor benchmark.

Measurement in both cases is the projects' CUDA PTX tensor-core benchmark (raw `mma` instructions via the CUDA Driver API), which reports a `THROTTLED` / `UNLOCKED` verdict. No VBIOS flash in either path; both reset on a cold power-off.

## FAQ

- **Is it permanent?** No — it's volatile. A full cold power-off reverts the card to stock. You re-apply each session (boot the USB on Windows, or the module runs at boot on Linux).
- **Did it brick or corrupt anything?** No. There are no persistent writes, and the benchmark verified output correctness after the unlock.
- **Does it help gaming?** No. Gaming, FP32 shading and ray-tracing are unaffected.
- **Does it help local LLMs?** Little for quantized GGUF inference. It helps FP16/BF16 **matmul** — diffusion and training.
- **Warranty / legal?** It may violate NVIDIA's EULA and/or local anti-circumvention law, and may affect your warranty. Your call, your risk.

## Safety / reversibility

- No writes to VBIOS / NVRAM / EEPROM. All changes are volatile BAR0 MMIO + PCI config.
- A full **cold power-off** resets the card to stock. On Windows the USB simply isn't booted; on Linux the kernel-command-line option is removed.
- On any mismatch the tools abort cleanly before touching the card, and the output was correctness-verified after unlock.

## Original projects (credit + links)

All credit for the research and the tooling goes to these authors:

- **Zagitta/gpu-unlock** — the Ampere (RTX 30) project this builds on → https://github.com/Zagitta/gpu-unlock
- **JustAResearcher/gpu-unlock-ada** — the Ada (RTX 40) fork I used on Linux → https://github.com/JustAResearcher/gpu-unlock-ada
- **MindAllik/GPU-Tensor-Unlock-Universal** — the unified Windows/UEFI + Linux suite I used on Windows → https://github.com/MindAllik/GPU-Tensor-Unlock-Universal

Related work also exists for Turing (RTX 20) and for KohakUnlock — see the above repos for references.

## Appendix — raw benchmark output

Exact medians from the CUDA PTX tensor benchmark on my card.

**Stock (locked)**
```
FP16 -> FP16 accumulate (FMLA16): 96.58 TFLOP/s
FP16 -> FP32 accumulate (FMLA32): 48.29 TFLOP/s
BF16 -> FP32 accumulate (FMLA32): 48.29 TFLOP/s
TF32 -> FP32 accumulate (FMLA32): 24.15 TFLOP/s
FP8 (E4M3) -> FP32 accumulate   : 96.52 TFLOP/s
INT8 -> INT32 accumulate (IMLA1): 193.19 TOP/s
Scalar FP32 FMA (CUDA, FFMA)    : 23.58 TFLOP/s
status: MEASURED_THROTTLED   (FP16/FP32 ratio 2.00x)
```

**Unlocked**
```
FP16 -> FP16 accumulate (FMLA16): 96.54 TFLOP/s
FP16 -> FP32 accumulate (FMLA32): 96.54 TFLOP/s
BF16 -> FP32 accumulate (FMLA32): 96.54 TFLOP/s
TF32 -> FP32 accumulate (FMLA32): 48.27 TFLOP/s
FP8 (E4M3) -> FP32 accumulate   : 191.95 TFLOP/s
INT8 -> INT32 accumulate (IMLA1): 192.17 TOP/s
Scalar FP32 FMA (CUDA, FFMA)    : 23.46 TFLOP/s
status: MEASURED_UNLOCKED    (FP16/FP32 ratio 1.00x)
```

---

*License for this write-up: CC BY 4.0. The linked tools are GPL-2.0 and are **not** included here.*

# Wan family (Wan 2.1 1.3B / Wan 2.2 TI2V-5B / Wan 2.2 A14B) and speed-ups on 8 GB NVIDIA GPUs — target: ~5 s clip in ~1 min on RTX 5060 8 GB + 20 GB RAM

Research date: 2026-12-19. Note: lilting.ch, civitai.com, discuss.huggingface.co were blocked for direct fetch in this session but were read via the Exa fetch tool; Reddit threads were not directly read (only via secondary sources). "MEASURED" = someone ran it and published the number; "CLAIM" = vendor/author marketing or estimate.

## 1. Which Wan models are open / current (as of late 2026)?

### Takeaway
The newest Wan with open weights is still Wan 2.2 (July 2025) plus 2.2-generation spin-offs (Animate-2, Aug 2026). Wan 2.5, 2.6, 2.7 and 3.0 are API-only, so the local choice is Wan 2.1 1.3B, Wan 2.2 TI2V-5B, or Wan 2.2 A14B (two 14B experts), plus community distills.

### Cited Findings
- Wan 2.1 (Feb 25 2025) and Wan 2.2 (Jul 28 2025) are Apache 2.0 open weights; Wan 2.5 (Sep 2025), 2.6 (Dec 16 2025), 2.7 (Apr 2026), 3.0 (Aug 2026) have no open weights as of Oct 25 2026 — [modeltrends.ai](https://modeltrends.ai/ai-model-guides/which-wan-models-are-open-source)
- Same conclusion checked Nov 4 2026 against Wan-Video GitHub org — [reapi.ai](https://reapi.ai/resources/wan-video-versions-compared); and Nov 2026 "newest open Wan releases are Wan 2.2 based: Animate-2 and Wan-Dancer" — [ultracut.app](https://ultracut.app/blog/comfyui-video-generation-wan-2-2-vs-ltx-2-3)
- File sizes (ComfyUI): A14B each expert fp8_scaled 14.29 GB (fp16 28.58 GB); TI2V-5B fp16 10.00 GB; umt5_xxl fp8 text encoder 6.74 GB; Wan2.2 VAE 1.41 GB, Wan2.1 VAE 0.25 GB — [nodegrove.io, 2026-11-03](https://nodegrove.io/create/wan-2.2)
- A14B GGUF per-expert sizes: Q2_K 5.30 GB, Q3_K_M 7.17 GB, Q4_K_M 9.65 GB, Q6_K 12.0 GB, Q8_0 15.4 GB — [computingforgeeks, updated 2026-12-15](https://computingforgeeks.com/run-wan-video-generation-locally/)
- TI2V-5B GGUF (QuantStack): Q2_K 1.85 GB … Q4_K_M 3.43 GB … Q8_0 5.4 GB — [alexanderharte.com, 2026-10-16](https://www.alexanderharte.com/wan-2-2-comfyui-guide/)
- Official Wan 2.1 README: T2V-1.3B needs 8.19 GB VRAM, ~4 min for 5 s 480p on RTX 4090 without optimizations — [Wan2.1 README](https://cdn.jsdelivr.net/gh/Wan-Video/Wan2.1@main/README.md)

### Inferences
- For an 8 GB card in Dec 2026, "best Wan" means a choice among 1.3B (fast, weakest), 5B (middle; 720p native, 24 fps), and 14B A14B + 4-step LoRA (best quality, heaviest RAM/offload).

### Gaps
- No evidence any newer Wan (2.5+) will be released openly.

## 2. Measured generation times on 8 GB cards (the core evidence)

### Takeaway
No source shows a full-quality Wan 2.2 14B 5-second clip in ~1 minute on any 8 GB card; measured 14B 4-step runs on 8 GB are ~2 min for ~2 s clips and ~4–7 min for 5 s clips. The only Wan routes measured near 1 minute on 8 GB-class hardware are Wan 2.2 TI2V-5B at 832×480 (142 s at 20 steps on an RTX 3070; implies ~1 min at 4 steps with a Turbo/FastWan distill) and the distilled 1.3B family (FastWan / Self-Forcing / CausVid).

### Cited Findings — Wan 2.2 TI2V-5B on 8 GB (MEASURED)
- RTX 3070 8 GB, 49 GB RAM, ComfyUI 0.29 DynamicVRAM, 5B **fp16 (no quant)**, 20 steps: 832×480/33f = 55.8 s; 832×480/49f = 81.0 s; **832×480/81f = 142.2 s** (119 s sampling at 6.0 s/it + 23 s VAE); 1280×704/121f = 798 s; 1280×704/81f = 1,022 s (VAE thrash). Author concludes 832×480/81f is the practical ceiling — [Qiita, 2026-08-04](https://qiita.com/Kiyoaki_SUgiyama/items/d85b79d1373f26eb22dc)
- RTX 3070 Ti 8 GB, 30 GB RAM, ComfyUI 0.41, 5B, 20 steps CFG 5: 832×480/49f = 73 s wall (fp16), 76 s (Q8_0), 92 s (Q4_K_M incl. encoder load); 1280×704/121f = 10 min 52 s (fp16) / 11 min 0 s (Q4_K_M). GGUF quants barely change per-step speed (3.0–3.3 s/step) — [alexanderharte.com, 2026-10-16](https://www.alexanderharte.com/wan-2-2-comfyui-guide/)
- RTX 2080 SUPER 8 GB, 32 GB RAM, 1280×704 ~5 s: **Wan 2.2 5B Turbo GGUF Q6_K, 4 steps ≈ 4 min 40 s; same with `--fast` etc. ≈ 2 min 45 s**; 5B Q8_0 14 steps ≈ 10 min 20 s. Turbo drifts the camera. VAE Decode (Tiled, tile 512) was the biggest fix (non-tiled VAE alone took >19 min) — [hamutetublog, 2026-12-08](https://hamutetublog.com/en/local-ai-video-generation-8gb-vram-comfyui/)
- RTX 4060 8 GB, 32 GB RAM: 5B fp8 (Kijai) 480×480, 30 steps = 95 s; 50 steps = 114 s; 768×480 50 steps = 179 s; author judged 5B quality "rough/distorted" vs 14B Rapid — [lilting.ch, 2026-03-06](https://lilting.ch/en/articles/wan22-comfyui-rtx4060-i2v)
- RTX 3060 Ti 8 GB, 32 GB RAM, WanGP, **FastWan 2.2 TI2V-5B 3 steps**, 480×832, 49 frames (2 s @24fps): end-to-end 191.9 s incl. WanGP cold start/model load; **denoise only 9.56 s**; peak VRAM 4,250 MiB; **peak system RAM 31,058 MiB**. Fun-InP 1.3B (20 steps) took 241 s, denoise 87.5 s — [kevin-luo/gen-video-tool benchmark](https://github.com/kevin-luo/gen-video-tool/blob/main/docs/LOCAL_MODEL_BENCHMARK.md) (date not stated, 2026 software: PyTorch 2.10/cu130)
- RTX 2070 8 GB (unsloth Studio), 5B 1280×704×121, 20 steps: 684.7 s, 28.7 s/step, peak 6.46 GB — [unsloth PR #22407, 2026-12-09](https://github.com/unslothai/unsloth/pull/22407)
- RTX 3080 Laptop 16 GB (TensorSharp, ggml): **Wan2_2-TI2V-5B-Turbo Q4_0, 4 steps, 1088×832×121f = 429 s, of which VAE decode 305 s** — shows VAE dominates once steps are distilled — [TensorSharp2 docs](https://github.com/SciSharp/TensorSharp2/blob/main/docs/models/wan.md)

### Cited Findings — Wan 2.2 A14B (14B) on 8 GB (MEASURED)
- RTX 4060 8 GB, 32 GB RAM, Phr00t WAN2.2-14B-Rapid-AllInOne (22 GB file), `--lowvram`, 480×480, **33 frames**, 4 steps CFG1: **111 s total** (4 steps = 45 s at 11.46 s/it; 4.57 GB in VRAM, 11.07 GB offloaded). Better quality than 5B — [lilting.ch, 2026-03-06](https://lilting.ch/en/articles/wan22-comfyui-rtx4060-i2v)
- RTX 4060 Laptop 8 GB: A14B fp8 + 4-step LightX2V ≈ 250–266 s per clip vs 491–524 s for 5B at 20 steps (4 prompts, Nov 26 2026); resolution/frames/RAM not given; secondary source citing an unnamed benchmark — [iconic18.com, 2026-12-06](https://iconic18.com/wan-2-2-comfyui-setup-fastest-4-step-fp8-workflows/)
- RTX 5060 8 GB, 32 GB RAM: Wan 2.2 I2V A14B Remix Q3_K_M GGUF, 2+4 steps, 480×832, ~5 s: **~400 s without upscale/RIFE**, ~10 min with 4x upscale + RIFE. Blackwell notes: SageAttention must be "auto" (explicit `sageattn_qk_int8_pv_fp16_cuda` crashes on sm_120), use PyTorch cu130 and `--disable-async-offload` — [Civitai workflow, 2026-03-21/29](https://civitai.com/models/2470813/wan-22-i2v-gguf-my-8gb-daily-workflow-or-upscale-rife)
- RTX 3070 8 GB, 32 GB RAM, Wan 2.2 Animate 14B Q3_K_M + 4-step LightX2V, 848×480: 77-frame window = 15–16 min (zero Wan weights fit on GPU, ~80 s/step); 33-frame window 116 s with cached text encoding — [jutsustudio, 2026-11-26](https://jutsustudio.com/blog/wan-2-2-animate-8gb-vram/)
- Loomance app telemetry (Wan 2.2 I2V A14B fp8 + lightx2v, 12+12 steps, user-chosen settings, 27 Oct–2 Dec 2026): **RTX 5060 avg 13.3 min/video (9 PCs, 32 videos)**; 4060 Ti 19.2; 5060 Laptop 20.0; 4060 20.9; 3070 21.6; 4060 Laptop 26.7; 3060 Ti 32.3 min. Not a controlled test — [loomance.app, updated 2026-12-03](https://loomance.app/blog/wan-2-2-8gb-gpu-vram-vs-ram)
- RTX 3070 8 GB + 16 GB RAM, Wan2.2 I2V GGUF Q6 + 4-step lightx2v, 544×960 81f incl. upscale+interp: 11 min, "the only downside is 59 GB swap file it required" (user comment, Feb 17 2026) — [CivArchive workflow](https://civarchive.com/models/2272369?modelVersionId=2619455)
- RTX 3070 8 GB, 32 GB RAM, Rapid-AIO 14B 4 steps 720×480: "around 45 s per frame" (Aug 2025, vague) — [aistudynow](https://aistudynow.com/wan-2-2-comfyui-workflow-runs-on-just-8gb-vram/)

### Cited Findings — Wan 2.1 1.3B family on 8 GB-class (MEASURED, sparse)
- Self-Forcing 1.3B (ComfyUI workflow) on an **8 GB RTX 4070 Laptop, 32 GB RAM: 120 s T2V, 170 s I2V(VACE)** (user comment, Jun 12 2025; frames/res not stated, default is 832×480/81f) — [CivArchive Self-Forcing workflow](https://civarchive.com/models/1668005?modelVersionId=1894947)
- RTX 3060 12 GB: 1024×576, 81 frames, 4 steps with Sage + CausVid: 3–4 min (same page) — [CivArchive](https://civarchive.com/models/1668005?modelVersionId=1894947)
- RTX 3060 (12 GB): 1.3B + CausVid LoRA 0.5, 6 steps, 960×544, 65 frames ≈ 100 s (May 2025 comment) — [CivArchive Lightning/CausVid LoRA page](https://civarchive.com/models/1585622?modelVersionId=1794411)
- Tesla T4 (16 GB, slower than 5060), Wan2.1 1.3B 832×480 **33 frames**: FastWan 3 steps + tiny VAE 19.7 s; FastWan 3 steps full VAE 29.8 s; CausVid 8 steps 75 s; 30-step defaults 176 s; 81 frames at defaults 687 s; with `--vram-limit 8` GB 158 s (same as 12 GB) — [Ecto-Inference-Engine](https://github.com/SVJSimplify/Ecto-Inference-Engine) (Dec 2026)
- RTX 5080 16 GB: 1.3B fp16 30 steps 832×480/81f = 174 s — [vram16, 2026-12-18](https://vram16.ullu-egg.com/en/models/wan2-1-t2v/)

### Inferences
- Wan 2.2 5B fp16 832×480×81 at 20 steps = 142 s on a 3070 → sampling 6 s/step. With a 4-step distill (Turbo) or 3-step FastWan, sampling drops to ~18–24 s; plus ~23 s VAE and text encode ≈ **~50–70 s warm** on a 3070-class card. RTX 5060 should be similar or a bit faster (Loomance telemetry ranks 5060 above 3070/4060). This is the most plausible "~1 min for 5 s" Wan route, at 832×480 (or 704×1280 needs ~3 min). This is extrapolation, not a direct measurement on a 5060.
- 5 s at 24 fps (121 frames) with the 5B at 832×480 will cost more (attention grows superlinearly); 81 frames at 16 fps is the cheaper target.
- 14B + lightx2v on 8 GB: measured ~2 min for 33 frames (4060), so ~5 s/81 frames ≈ 4–7 min. Not 1 min.
- FastWan 1.3B / Self-Forcing 1.3B fit fully in 8 GB and are the absolute fastest Wan options; Self-Forcing on an 8 GB laptop 4070 measured 120 s; FastWan on a desktop 5060 likely well under 1 min (estimate), but quality is lowest of the family.

### Gaps
- No controlled, warm benchmark of Wan 2.2 5B Turbo/FastWan at 832×480×81 on an RTX 5060 8 GB itself was found.
- No direct Reddit thread could be read in this session.
- RTX 5060 desktop PCIe lane width not verified here (affects offload speed).

## 3. Official / vendor speed claims (for extrapolation; mostly 24 GB+ GPUs)

### Takeaway
Distillation gives 10–25× fewer DiT passes; on 4090/5090 the best distilled Wan runs are seconds-scale, but the claims mostly exclude text-encoding and VAE, which dominate on 8 GB cards.

### Cited Findings
- FastWan2.1-1.3B: 5 s 480p video in 5 s end-to-end on H200 (denoise 1 s) and **21 s on RTX 4090 (denoise 2.8 s)**; FastWan2.2-5B: 5 s 720p in 16 s on H200 (CLAIM, Aug 4 2025) — [Hao AI Lab blog](https://haoailab.com/blogs/fastvideo_post_training/)
- FastWan models: 3-step inference; 1.3B trained 61×448×832; 5B trained 121×704×1280 — [FastVideo docs](https://haoailab.com/FastVideo/distillation/dmd/), [HF FastWan2.2-5B](https://huggingface.co/FastVideo/FastWan2.2-TI2V-5B-FullAttn-Diffusers/raw/main/README.md)
- FastWan-QAD-FP8-1.3B: 5 s 480p in ~3.4 s on RTX 4090; FastWan-QAD-1.3B (NVFP4) ~1.78 s on RTX 5090 (Blackwell FP4) (CLAIM) — [HF FastWan-QAD-FP8-1.3B](https://huggingface.co/FastVideo/FastWan-QAD-FP8-1.3B)
- RTX 5090 measured by a user: FastWan-5B 720p 5 s ≈ 45 s; 5B base 720p ≈ 3 min; Rapid-AIO 14B 720p 5 s ≈ 4:15 (warm, Aug 25 2025) — [FNGarvin/fastwan-moviegen discussion](https://github.com/FNGarvin/fastwan-moviegen/discussions/1)
- WanGP changelog v7.76 (Aug 10 2025): "FastWan 2.2 5B … only 20s to generate 121 frames at 720p. The snag is that VAE is twice as slow" — [WanGP CHANGELOG](https://github.com/deepbeepmeep/Wan2GP/blob/main/docs/CHANGELOG.md)
- WanGP issue #707: RTX 5060 Ti 16 GB, profile 2, FastWan 5B 720p 5 s: denoise ~20–27 s but ~2 min 30 s total, majority VAE decode; RTX 4080 Super 105 s total (9 steps, incl. RIFE) (user reports, Aug 2025) — [Wan2GP issue #707](https://github.com/deepbeepmeep/Wan2GP/issues/707)
- Self-Forcing 1.3B: ~10 FPS streaming on a 4090 "with some optimizations", ~16–17 FPS on H100, 832×480; repo tested on ≥24 GB GPUs + 64 GB RAM (CLAIM) — [self-forcing.github.io](https://self-forcing.github.io/), [GitHub](https://github.com/guandeh17/Self-Forcing), [arXiv 2506.08009](https://arxiv.org/html/2506.08009v1)
- TurboDiffusion (thu-ml): Wan2.1-1.3B 480p 81f: 184 s → 1.9 s; Wan2.1-14B 480p 1676 s → 9.9 s; Wan2.2-I2V-A14B 720p 4549 s → 38 s on RTX 5090, excluding text encoder and VAE; quantized 1.3B footprint ~5 GB (CLAIM) — [TurboDiffusion README](https://github.com/thu-ml/TurboDiffusion/blob/main/README.md), [DeepWiki benchmarks](https://deepwiki.com/thu-ml/TurboDiffusion/7.1-benchmarks-and-speedup-analysis)
- LightX2V: "Run 14B models for 480P/720P … with only 8GB VRAM + 16GB RAM"; distilled fp8/int8 Wan2.1-I2V-14B-480P "enable fast inference using lightx2v on RTX 4060" (CLAIM, no 4060 timing published); RTX 4090 480p 81f: Wan2GP profile 3 779 s vs LightX2V distill (4-step, offload) 63–68 s — [LightX2V README](https://github.com/ModelTC/lightx2v/blob/836e6f65/README.md), [HF model card](https://huggingface.co/lightx2v/Wan2.1-I2V-14B-480P-StepDistill-CfgDistill-Lightx2v), [LightX2V benchmark doc](https://github.com/ModelTC/LightX2V/blob/main/docs/EN/source/getting%5Fstarted/benchmark_source.md)
- LightX2V low-resource doc caveat: "8GB VRAM and 16/32GB RAM do not guarantee that every config will run" — [LightX2V docs](https://github.com/ModelTC/LightX2V/blob/main/docs/EN/source/deploy_guides/for_low_resource.md)

### Inferences
- An RTX 5060 (8 GB) has much less compute than a 4090/5090 (roughly 1/4–1/6, not sourced here) and must offload, so seconds-scale vendor claims translate to tens of seconds to minutes. The Blackwell-only NVFP4 path (FastWan-QAD-1.3B, WanGP NV FP4) is a potential 5060-specific advantage.

### Gaps
- No vendor publishes 8 GB timings for FastWan or TurboDiffusion; TurboDiffusion targets 4090/5090 and recommends torch 2.8.

## 4. Wan2GP (WanGP) for 8 GB

### Takeaway
WanGP (v21.30, Dec 14 2026) claims 4 GB VRAM / 8 GB RAM minimum and has memory profiles; Profile 4 (default) streams models block-by-block from pinned RAM, Profile 5 is the low-RAM failsafe. It ships FastWan 5B and lightx2v accelerators and RTX 50 NVFP4/INT8 support, but publishes no per-GPU 8 GB Wan timing table.

### Cited Findings
- "Run supported models locally with as little as 4 GB of VRAM and 8 GB of RAM"; latest release v21.30 on 14 Dec 2026; RTX 50XX: sage2/sage3 attention options, PyTorch 2.10 / Triton 3.6 for INT8 and NV FP4 — [Wan2GP README](https://github.com/deepbeepmeep/Wan2GP)
- Profiles: 1 = fastest, most RAM+VRAM; 2 = all models in reserved RAM, streamed; 3 = whole model in VRAM; 4 (recommended) = main models in reserved RAM, streamed part by part; 4+ saves ~1 GB VRAM; 5 = failsafe, almost no reserved RAM; 0 = like 4 but releases reserved RAM between models. `--max-vram 8` emulates an 8 GB card; `--max-ram 24` sets a RAM budget; pinned RAM default 40% on Windows — [WanGP CLI docs](https://github.com/deepbeepmeep/Wan2GP/blob/main/docs/CLI.md)
- v17.17 (Oct 7 2026): Profile 4 up to 25% faster and up to 50% less VRAM; Profile 5 up to 50% faster — [WanGP CHANGELOG](https://github.com/deepbeepmeep/Wan2GP/blob/main/docs/CHANGELOG.md)
- WanGP docs (older Getting Started): 1.3B needs ~6 GB VRAM; 6–8 GB VRAM → 1.3B models — [GETTING_STARTED](https://raw.githubusercontent.com/DeepBeepMeep/Wan2GP/main/docs/GETTING_STARTED.md), [MODELS.md](https://github.com/deepbeepmeep/Wan2GP/blob/3a742932/docs/MODELS.md)
- Third-party guide recommends `--profile 5` for 8 GB and claims SageAttention `sage2` roughly halves time (CLAIM) — [theagentmemo, Aug 2026](https://www.theagentmemo.co/memos/ai-video-on-your-own-computer)
- RTX 4090 test: 5B int8 WanGP profile 4, 1280×704×121, 20 steps = 156 s warm, peak VRAM 14.3 GiB, peak RAM 17.6 GiB; WanGP default for 5B is 50 steps (346 s) — [atomic.chat, 2026-10-09](https://atomic.chat/blog/guides/best-local-ai-video-generators)
- HF forum user, RTX 5060 Ti 16 GB + 32 GB RAM in WanGP/Forge Neo: 5 s I2V took 5 h 20 min before accelerators, ~1 h with Lightning LoRAs (misconfiguration suspected) (Oct 2026) — [HF forum](https://discuss.huggingface.co/t/wan2gp-best-setting-for-fasteste-generation/190559)

### Gaps
- No official WanGP "GPU-poor" timing table for 8 GB found in current docs (the README no longer shows one).

## 5. System RAM: is 20 GB enough?

### Takeaway
20 GB RAM is fine for Wan 2.1 1.3B and Wan 2.2 5B (GGUF/fp8) in ComfyUI, but tight for Wan 2.2 14B: one 12 GB-card test showed 16 GB RAM worked at the same speed (models on a PCIe 5.0 NVMe), while several 8 GB users report 21–31 GB RAM use or huge swap files. Expect 14B on 20 GB to depend on a large pagefile and a fast NVMe SSD.

### Cited Findings
- RTX 5070 12 GB, Wan 2.2 I2V A14B fp8 + lightx2v, 832×480×81: with 64 GB RAM 15:49–16:06; same PC limited to 16 GB RAM 16:00–16:13, same s/step; ComfyUI pinned 5.8 GB and streamed from NVMe (fast_disk=True); SATA/HDD untested — [loomance.app, 2026-10-19/12-03](https://loomance.app/blog/wan-2-2-8gb-gpu-vram-vs-ram)
- Loomance telemetry: "with the same GPU, PCs with 16GB of RAM were not consistently slower than PCs with 32GB or 64GB" — [loomance.app](https://loomance.app/blog/wan-2-2-8gb-gpu-vram-vs-ram)
- RTX 3070 8 GB, Wan Animate 14B Q3_K_M: ComfyUI took 21–24 GB RAM, free RAM fell under 400 MB on a 32 GB machine; "RAM is the real limit" — [jutsustudio, 2026-11-26](https://jutsustudio.com/blog/wan-2-2-animate-8gb-vram/)
- RTX 3070 8 GB + 16 GB RAM ran 14B GGUF Q6 workflow but needed a 59 GB swap file — [CivArchive comment, Feb 2026](https://civarchive.com/models/2272369?modelVersionId=2619455)
- Claim: Wan 2.2 14B on 8 GB "crashes instantly on 16–32 GB System RAM unless you expand your Windows Pagefile to 64 GB+" (unverified guide, 2026-12-17) — [dev.to](https://dev.to/yiying_lu_a91b24a290ea302/running-comfyui-wan-22-14b-on-rtx-4060-8gb-and-rtx-3060-4070-ti-12gb-exact-launch-flags-bck)
- RTX 4060 8 GB: Rapid AIO 14B offloaded 11 GB to RAM; "32GB main memory is plenty" — [lilting.ch](https://lilting.ch/en/articles/wan22-comfyui-rtx4060-i2v)
- 5B on 8 GB (2080 SUPER, 32 GB): "Plenty left" RAM for Wan 5B setups; `--disable-dynamic-vram` raised committed memory to 34 GB — [hamutetublog](https://hamutetublog.com/en/local-ai-video-generation-8gb-vram-comfyui/)
- WanGP FastWan 5B on 3060 Ti 8 GB peaked at 31 GB system RAM (32 GB PC) — WanGP fills available reserved RAM — [gen-video-tool benchmark](https://github.com/kevin-luo/gen-video-tool/blob/main/docs/LOCAL_MODEL_BENCHMARK.md)
- Text encoder umT5-XXL fp8 stages ~6.4 GB by itself — [alexanderharte.com](https://www.alexanderharte.com/wan-2-2-comfyui-guide/); caching conditioning skips it — [jutsustudio](https://jutsustudio.com/blog/wan-2-2-animate-8gb-vram/)

### Inferences
- With 20 GB RAM: prefer ComfyUI DynamicVRAM (pins less RAM, streams from NVMe) or WanGP with `--max-ram`/Profile 5; use GGUF Q4/Q3 for 14B experts (9.65/7.17 GB each) and a Q4–Q5 GGUF text encoder; set a large pagefile. 5B (10 GB fp16, 3.4–5.4 GB GGUF) + 6.7 GB encoder fits comfortably.

### Gaps
- No measured 14B run on exactly 8 GB VRAM + 20 GB RAM was found.

## 6. Quality comparisons: 1.3B vs 5B vs 14B (+lightning)

### Takeaway
Community tests consistently rank 14B + 4-step lightx2v above 5B, and 5B above 1.3B; distillation (Turbo/FastWan/lightning) costs some motion/prompt adherence.

### Cited Findings
- RTX 4060: 14B Rapid 4-step (111 s) "completely different from the 5B results. No shape distortion"; 5B fp8 at 480×480 "simply the quality ceiling" — [lilting.ch](https://lilting.ch/en/articles/wan22-comfyui-rtx4060-i2v)
- 4060 Laptop: 14B fp8 4-step ~2× faster "AND looks sharper" than 5B 20-step (secondary) — [iconic18](https://iconic18.com/wan-2-2-comfyui-setup-fastest-4-step-fp8-workflows/)
- RTX 4090: A14B "delivered the best hands, faces, and human details of any model tested"; Lightning LoRA cut 360 s → 44 s but changes composition; 5B "occasionally overlooks subtle positional prompts" — [atomic.chat](https://atomic.chat/blog/guides/best-local-ai-video-generators)
- 5B Turbo: camera drifts even with fixed-camera prompt; Q8_0 at 14 steps for cleaner hands/faces — [hamutetublog](https://hamutetublog.com/en/local-ai-video-generation-8gb-vram-comfyui/)
- 3060 Ti same-frame test: FastWan 2.2 5B (3 steps) beat Fun-InP 1.3B in motion (+41.5% optical flow), sharpness (+86.6%) and speed — [gen-video-tool](https://github.com/kevin-luo/gen-video-tool/blob/main/docs/LOCAL_MODEL_BENCHMARK.md)
- 1.3B at 30 steps gives "a flat illustration style" — [vram16](https://vram16.ullu-egg.com/en/models/wan2-1-t2v/)
- Self-Forcing 1.3B VBench total 84.31 vs Wan2.1-1.3B 84.26 vs CausVid 81.20 (authors' paper) — [arXiv](https://arxiv.org/html/2506.08009v1); users: "prompt adherence and loras are quite bad" — [CivArchive](https://civarchive.com/models/1668005?modelVersionId=1894947)
- Civitai 5060 user found base Remix 14B without lightx2v gives better quality at same step count; lightx2v for fast iteration — [Civitai](https://civitai.com/models/2470813/wan-22-i2v-gguf-my-8gb-daily-workflow-or-upscale-rife)

### Inferences
- For "max quality within ~1 min" on a 5060 8 GB: Wan 2.2 TI2V-5B with a 3–4-step distill (FastWan 2.2 5B or 5B Turbo) at ~832×480, 81 frames, tiled VAE, is the best Wan candidate that plausibly hits ~1 min. 14B + lightx2v is better quality but ~4–7 min for 5 s on 8 GB. 1.3B FastWan/Self-Forcing is fastest but lowest quality.

### Gaps
- No blind side-by-side of 5B-FastWan vs 14B-lightning at equal resolution on 8 GB.

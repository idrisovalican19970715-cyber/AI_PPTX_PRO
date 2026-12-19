# LTX video model family on 8 GB VRAM consumer NVIDIA GPUs (target: RTX 5060 8 GB, 20 GB system RAM, ~5 s clip in ~1 min)

Research date: 2026-12-19. Network note: direct WebFetch to nvidia.com, modelfit.io and aistudynow.com was blocked in this session; pages were read via the Exa fetch tool instead (same URLs). No Reddit page was fetched directly; Reddit opinions come from a Reddit snapshot mirror (reddit.sentinel-team.org) and are labelled as such.

Model generations, for orientation: LTX-Video 0.9.x (2B and 13B, T5-XXL text encoder, 2024-2025); LTX-2 (19B, Gemma 3 12B encoder, Jan 2026); LTX-2.3 (22B, Gemma 3 12B, Mar 2026); LTX-2.5 (22B, Gemma 4 12B with projection, Jul/Aug 2026) — [GenVidKit](https://www.genvidkit.com/blog/ltx-video-12gb-vram-workflow); [VRAM16 LTX-2.5](https://vram16.ullu-egg.com/en/models/ltx-2-5/).

## Q1. Measured generation times on 8 GB cards (and 12/16 GB for extrapolation)

### Takeaway
No source shows LTX-2 / 2.3 / 2.5 (19-22B) making a 5 s clip in about 1 minute on a real 8 GB card. Measured 8 GB runs take about 3 to 10 minutes, all with 32 GB of system RAM. The one family member that does reach the ~1 minute target is the old **LTX-Video 0.9.8 2B distilled**. It does a 121-frame 832×480 clip in 30 s on a 12 GB RTX 3060 and 1216×704 5 s in 23 s on a 16 GB RTX 5080. On 6 GB and 4 GB cards it runs in about 1-2 minutes at lower resolution.

### Cited Findings

**LTX-2.x (19-22B) on 8 GB (measured, user reports)**
- RTX 4060 8 GB, 32 GB RAM, LTX-2.3 GGUF workflow (`LTX-2.3_-_I2V_T2V_Basic_GGUF.json`), ComfyUI portable cu126 build v0.24.0: "720 p 5 second video takes almost 190 second". User souravroy-dev, comment dated 2026-06-10. Quant and steps not stated. — [ComfyUI issue #14345](https://github.com/comfyanonymous/ComfyUI/issues/14345)
- RTX 2080 SUPER 8 GB, 32 GB DDR4, ComfyUI v0.46.0, LTX-2.5 distilled `UD-Q2_K_XL` GGUF (unsloth), default two-stage template, no launch flags. Times: 768×512 4 s in 4.5-6 min; 768×512 5 s in 6.5 min; 1280×704 4 s in 6 min; 1280×704 5 s in 9.5 min; 1920×1088 4 s in 19 min; 768×512 4 s without the refine pass in 3.5 min. A changed prompt adds about 3 min of text encoding. Peak VRAM 7.7-8.0 GB. "RAM usage sat at 31.9GB while generating". Q3_K_M was slower (326 s → 386 s) with near-identical output. Published 2026-12-02. — [Hamutetsu's Workshop](https://hamutetublog.com/en/ltx-2-5-comfyui-8gb-vram-video-with-audio/)
- **RTX 5060 8 GB (the target card)**, telemetry from the SimpliGen app: LTX 2.5 image-to-video at 5 s and 1024×768 has a typical (median) time of 3 min 1 s across 37 machines. 3 s at 1024×768 takes 2 min 39 s (3 machines). LTX 2.5 multi-reference at 4 s and 704×1280 takes 4 min 2 s. Wan 2.2 14B I2V at 5 s and 1280×720 takes 4 min 27 s (9 machines). The page "Assumes 32 GB or more of system RAM". Quant and steps are not disclosed (it is a commercial app preset). Undated page, covering the last 180 days. — [SimpliGen RTX 5060 page](https://www.simpligen.io/gpu/rtx-5060-8gb)
- RTX 3070 Ti laptop 8 GB, LTX-2 19B distilled FP8 in the custom nalexand fork with Web UI: "~300..400 sec" for every preset. Examples: 1280×704 up to 177 frames (i2v) / 257 (t2v), 1920×1088 81/121 frames. Add "+60 sec for prompt". A later update says "1280x704 11sec 24fps, 1920x1088 5sec 24fps" in 385-415 s. Uses DistilledPipeline with 8+4 steps. These are the author's own figures. — [nalexand/LTX-2-OPTIMIZED](https://github.com/nalexand/LTX-2-OPTIMIZED)
- RTX 3050 6 GB, LTX-2.3 Q4 GGUF with CPU offload: "485 sec for 5 sec 1280×720". Second-hand quote of Kijai/LTXV2_comfy discussion #7. — [smeltcore recipe](https://smeltcore.com/recipes/ltx-video-2-3-on-rtx-5060-ti-gguf-video-generation-in-comfyui/)
- Claimed ~1 minute on "8 GB": the aistudynow guide (2026-05-08) uses LTX-2.3 distilled 1.1 Q4_K_M plus Gemma 3 12B Q3_K_XL GGUF. Pass 1 (6 steps) "spike[s] to exactly 8.1GB … takes about 44 seconds" and pass 2 (2 steps) takes "about 15 seconds". **Caveats:** the author tested on a 32 GB card with `--reserve-vram 24` to simulate 8 GB. Resolution and frame count are not stated. The upscale pass was skipped. The two times come from two separate runs with cached state. Treat this as a simulated, unverified claim. — [aistudynow](https://aistudynow.com/how-to-run-ltx-2-3-on-an-8gb-gpu-without-oom-errors/)
- Several blog "benchmark tables" for LTX-2 GGUF on an RTX 4060 (e.g. 512×512, 17 frames, 25 steps, 3-5 min) are unsourced "community testing" on SEO sites, use a non-distilled step count, and conflict with the measured runs above. Low reliability. — [zimage.run](https://zimage.run/blog/how-to-install-ltx-2-gguf-models-comfyui); [ltx-2.run](https://ltx-2.run/blog/how-to-install-ltx-2-gguf-models-comfyui/); [ltx2-video.com](https://ltx2-video.com/blog/ltx-2-vram-requirements) (the last claims 8-12 min for 512×288 5 s on 8 GB, also unsourced)

**LTX-2.x on 12/16 GB (measured, for extrapolation)**
- RTX 5080 16 GB, 64 GB RAM, ComfyUI 0.38.0, PyTorch 2.14+cu130, LTX-2.3 dev fp8 + distilled LoRA 0.5, 8+3 steps. 768×512 5 s in 26.1 s; 1280×720 5 s (121 frames) in 45.4 s; 1280×720 10 s in 71.7 s. Peak system RAM 36-50 GB; generation added about 20-23 GB over the idle baseline. Published 2026-10-01. — [VRAM16 LTX-2.3](https://vram16.ullu-egg.com/en/models/ltx-2-3/)
- RTX 5080 16 GB, LTX-2.5 distilled int8 (text encoder int8 too), 8+3 steps. 768×512 5 s in 21.9 s; 1280×704 5 s in 41.2 s; peak system RAM up to ~55 GB. Published 2026-11-20. — [VRAM16 LTX-2.5](https://vram16.ullu-egg.com/en/models/ltx-2-5/)
- RTX 5060 Ti 16 GB (Blackwell sm_120), 32 GB RAM + 32 GB pagefile, LTX-2.5 distilled Q3_K_M GGUF. 768×448×97 frames in 41.9 s; 1920×1088×97 in 183 s. Rule of thumb from the author: about 0.97 s per megapixel-frame. Peak VRAM 13.8-15.5 GiB. Measured 2026-08-13. — [smeltcore LTX-2.5 on 5060 Ti](https://smeltcore.com/recipes/ltx-2-5-on-rtx-5060-ti-22b-audio-video-in-16-gb-via-a-community-q3-k-m-gguf/)
- RTX 5060 Ti 16 GB, LTX-2.5 Q3_K_M + int8 Gemma 4 encoder, 1216×672 4 s (97 frames): median 219.5 s; 1280×704 121 frames: 294-311 s. Video VAE decode alone took 118-210 s on this card. RTX 5080: 106 s for the same 4 s clip. Process RAM 34-50 GiB. Measured 2026-09. — [ai-hardware-zukan](https://ai-hardware-zukan.com/ltx25-16gb-vram-model-swap-cost-benchmark/)
- RTX 4070 12 GB, 48 GB RAM, official LTX-2.5 I2V template with int8 files: 736×1280 5 s in 6 min 55 s (first run). Peak VRAM 11.4 GB, peak system RAM 45 GB. Run by かみもと on note.com, 2026-08-12. — [GenVidKit](https://www.genvidkit.com/blog/ltx-video-12gb-vram-workflow)
- RTX 3060 12 GB, 32 GB RAM, LTX-2.3 two-stage template, assumed 1280×720 10 s at 25 fps: 11 min 28 s, stage 1 at 22.8 s/it. RTX 5060 Ti 16 GB, 48 GB RAM, 608×800 241 frames: 459 s. Both from 2026-06. — [ComfyUI issue #14345](https://github.com/comfyanonymous/ComfyUI/issues/14345)
- RTX 5070 Ti, LTX-2.3 NVFP4 distilled, 8 steps, ~960×960 with 121-125 frames: about 92-120 s end to end. The owner says sampling is only ~10% of total time; offloading and RAM are the bottleneck. Dated 2026-04-23. — [HF discussion, GitMylo/LTX2.3-Quant-formats](https://huggingface.co/GitMylo/LTX2.3-Quant-formats/discussions/2)

**LTX-Video 0.9.x 2B/13B (old line, measured)**
- RTX 3060 12 GB, 30 GiB RAM, Linux, LTX-Video 0.9.8 2B distilled bf16, 7+3 steps, 832×480, 121 frames at 24 fps: **30.1 s warm** (T2V) and 30.8 s (I2V); cold load 21 s; peak VRAM 11.7 GB. The T5-XXL encoder was run on the CPU because it did not fit. Peak system RAM 26.0 GB including the desktop; peak process RSS 17.1 GiB. For comparison, Wan 2.1 1.3B took 538 s for 81 frames. Published 2026-12-16. — [measuredllm](https://measuredllm.com/notebook/local-video-generation-rtx3060/)
- RTX 5080 16 GB, 0.9.8 distilled, 8 steps, stock ComfyUI nodes. 2B bf16: 768×512 4 s in 8.9 s; 1216×704 5 s in 23.2 s (T2V) / 19.1 s (I2V); 10 s in 37.7 s. 13B fp8: 1216×704 5 s in 46.6 s. System RAM increase only ~3-4 GB (2B) and 3-9 GB (13B). T5-XXL fp8 encoder (4.9 GB). No audio, and camera instructions "barely worked". Published 2026-12-09. — [VRAM16 LTX-Video](https://vram16.ullu-egg.com/en/models/ltx-video/)
- GTX 1060 6 GB, LTX-Video 2B 0.9.8 distilled Q8_0 GGUF, I2V 512×320, 121 frames: 105-121 s total (generator ~56 s, VAE decode ~42 s). Max GPU use 5.8 GB. 2026-10-21. — [Weeyuga benchmarks](https://benchmarks.weeyuga.com/benchmarks/60dc7d74.html)
- GTX 1650 Mobile 4 GB, 32 GB RAM, 0.9.6 distilled, 768×512, 49 frames, 8 steps: "1 minute exactly"; 1024×768 129 frames ≈ 10 min. Another user: 0.9.6 distilled on 8 GB at "high resolution and 249 frames takes total 4 minutes". Comments from 2025-04/05. — [LTX-Video issue #144](https://github.com/Lightricks/LTX-Video/issues/144)
- Community LTX-VideoQ8 fork (8-bit): claims "720x480x121 videos in under a minute on RTX 4060 Laptop GPU with 8GB VRAM" and "up to 3X speed up in NVIDIA ADA GPUs". This is the fork author's claim, quoted second-hand. — [smeltcore LTX-Video 2B recipe](https://smeltcore.com/recipes/ltx-video-2b-rtx-4060-ti-16gb/)
- Lightricks maintainer (second-hand quote): 2B has been run "with 6GB of VRAM and 16GB of RAM with some tricks (quantized clip encoder, etc) … 512x512 resolution with 50 frames"; "On an RTX 4090 users have generated 121 frames in 11 seconds". — [smeltcore LTX-Video 2B recipe](https://smeltcore.com/recipes/ltx-video-2b-rtx-4060-ti-16gb/)

### Inferences
- LTX-2.x on 8 GB: the best measured 8 GB number is about 190 s for 720p 5 s (RTX 4060, LTX-2.3 GGUF, 32 GB RAM). The RTX 5060 fleet median for LTX-2.5 is about 3 min at 1024×768 5 s. Both are roughly 3× slower than the 1-minute target. A 1-minute 5 s clip on 8 GB is realistic only at about 512-768 px width with the refine pass skipped and a cached prompt. Even then the 2080 SUPER measurement (3.5 min for 768×512 4 s without refine) argues against it; the RTX 5060 should be faster than a 2080 SUPER, but no source quantifies by how much.
- LTX-Video 0.9.8 2B distilled is the only LTX model with sourced evidence of a 5 s / 121-frame clip in ≤ 1 min on hardware weaker than or similar to an RTX 5060: 30 s at 832×480 on an RTX 3060 12 GB, and ~2 min at 512×320 even on a GTX 1060 6 GB. On an 8 GB RTX 5060, 768×512 or 832×480 × 121 frames in about 30-60 s is plausible. This is an inference: there is no direct 5060 measurement, and the 8 GB limit may force VAE tiling or a GGUF Q8 transformer, which adds time.
- The VAE decode is a large and often ignored part of total time on mid-range cards: 42 s of 105-121 s on the GTX 1060, and 118-210 s on the RTX 5060 Ti 16 GB for LTX-2.5.

### Gaps
- No public, fixed-configuration benchmark of any LTX model on an RTX 5060 8 GB, apart from the SimpliGen app median (quant, steps and RAM not disclosed).
- No measured 8 GB run of LTX-2.x with only 16-24 GB of system RAM.
- I did not fetch Reddit benchmark threads directly; per-user Reddit timings for 8 GB cards are therefore missing.

## Q2. Minimal working LTX-2 / 2.3 / 2.5 setup on 8 GB VRAM, and whether 20 GB system RAM is enough

### Takeaway
LTX-2.x does run on 8 GB VRAM through ComfyUI's weight offload (DynamicVRAM) and GGUF quants. System RAM, not VRAM, is the binding limit. Every measured 8-16 GB run used 32-64 GB of RAM: the 8 GB runs sat at about 32 GB, and the 16 GB runs peaked at 36-55 GB. With **20 GB of RAM, LTX-2.x is high-risk**. It would need the smallest Q2/Q3 transformer, a GGUF text encoder, and a large pagefile, and it will likely swap (slow) or OOM. LTX-Video 0.9.8 2B fits 20 GB comfortably.

### Cited Findings
- Minimal 8 GB recipe for LTX-2.3 (aistudynow, simulated 8 GB):
  - Files: `ltx-2.3-22b-distilled-1.1-Q4_K_M.gguf` (~14.2 GB), `gemma-3-12b-it-qat-UD-Q3_K_XL.gguf` (~6.14 GB) via DualCLIPLoader (GGUF), `ltx-2.3_text_projection_bf16` (2.31 GB), video VAE (1.45 GB), audio VAE (365 MB).
  - Launch flags: `--lowvram --reserve-vram 1 --cache-lru 10 --preview-method taesd` (or `none`).
  - Patch nodes: Sage Attention, memory-efficient attention, chunk feed-forward.
  - Skip the built-in latent upscaler, which spikes to ~14 GB; use the RTX Video Super Resolution node afterwards instead.
  - Source: [aistudynow](https://aistudynow.com/how-to-run-ltx-2-3-on-an-8gb-gpu-without-oom-errors/)
- Measured 8 GB recipe for LTX-2.5 on a 2080 SUPER: unsloth `UD-Q2_K_XL` (9.5 GB) via ComfyUI-GGUF, **no extra flags**. ComfyUI 0.46's DynamicVRAM kept 5.6 GB of the model in VRAM and 3.8 GB in RAM. `--fp8_e4m3fn-text-enc` made it slower (6 → 11 min) without lowering RAM. `--disable-dynamic-vram` was also slower (6 → 8 min). The unsloth repo has only a bf16 Gemma 4 encoder (24.5 GB), held fully in system RAM, so RAM sat at 31.9 GB. The author: "System RAM ran out before VRAM did, so 32GB of RAM is the real requirement… on a 16GB machine, that file would not fit". — [Hamutetsu's Workshop](https://hamutetublog.com/en/ltx-2-5-comfyui-8gb-vram-video-with-audio/)
- GGUF sizes (transformer):
  - LTX-2.3 distilled 1.1 (unsloth): Q2_K 7.94 GB, Q3_K_M 10.63 GB, Q4_K_M 14.19 GB.
  - LTX-2 19B (unsloth): Q2_K 8.10 GB, Q4_K_M 12.84 GB.
  - Gemma 3 12B GGUF encoder (unsloth): Q2_K 4.77 GB, Q4_K_M 7.30 GB.
  - Gemma 4 12B with projection for LTX-2.5 (elix3r): Q2_K 5.96 GB, Q4_K_M 8.41 GB.
  - Embeddings connector: 2.31 GB (LTX-2.3) and 2.86 GB (LTX-2).
  - Same-named quants differ between publishers (e.g. LTX-2.3 Q4_K_M: QuantStack 17.76 GB vs unsloth 14.19 GB).
  - Source: [GenVidKit](https://www.genvidkit.com/blog/ltx-video-12gb-vram-workflow)
- LTX-2.5 distilled GGUF quality (unsloth, LPIPS vs bf16; lower is better): Q2_K 8.46 GB / 0.567; UD-Q2_K_XL 9.50 GB / 0.416; Q3_K_M 11.30 GB / 0.390; UD-Q3_K_XL 12.0 GB / 0.310; UD-Q4_K_XL 14.0 GB / 0.320. The card recommends UD-Q2_K_XL "on small cards". — [unsloth/LTX-2.5-GGUF](https://huggingface.co/unsloth/LTX-2.5-GGUF)
- Official LTX-2.5 "lower-VRAM" ComfyUI files: distilled transformer int8-convrot 21.50 GB, Gemma 4 int8 encoder 15.37 GB, VAE 1.45 GB (total 38.33 GB); NVFP4 transformer 18.72 GB. Lightricks' own docs put the minimum at 32 GB VRAM and call anything below "unsupported". — [GenVidKit](https://www.genvidkit.com/blog/ltx-video-12gb-vram-workflow)
- RAM data points:
  - LTX-2.3 fp8 on a 16 GB card added ~20 GB (768×512 5 s) to ~23 GB (720p 5 s) of system RAM over idle; the site recommends 64 GB. — [VRAM16 LTX-2.3](https://vram16.ullu-egg.com/en/models/ltx-2-3/)
  - LTX-2.5 Q3_K_M on 16 GB: process RAM 34.6-48.5 GiB. `--disable-pinned-memory` cut process RAM by 15 GiB (48.5 → 33.5) with no measurable speed loss. — [ai-hardware-zukan](https://ai-hardware-zukan.com/ltx25-16gb-vram-model-swap-cost-benchmark/)
  - On the RTX 5060 Ti 16 GB the recipe required 32 GB RAM plus a fixed ≥32 GB pagefile: "A host-RAM OOM here reads exactly like a VRAM problem". — [smeltcore LTX-2.5 on 5060 Ti](https://smeltcore.com/recipes/ltx-2-5-on-rtx-5060-ti-22b-audio-video-in-16-gb-via-a-community-q3-k-m-gguf/)
  - Unsloth Studio "Low VRAM" mode for LTX-2.5 GGUF Q4_K_M: 24.6 GB GPU peak and 44.3 GB system RAM. — [Unsloth docs](https://unsloth.ai/docs/models/ltx-2.5)
- ComfyUI regressions: after v0.24 (June 2026) many users saw LTX-2.3 slow down 2-5×. Reported fixes include an older build, `--disable-dynamic-vram`, `--cache-classic`, or PyTorch 2.10+cu130. The issue was still open on 2026-11-30. — [ComfyUI issue #14345](https://github.com/comfyanonymous/ComfyUI/issues/14345)
- LTX-Video 0.9.8 2B: checkpoint 6.3 GB (model + VAE), T5-XXL fp8 encoder 4.9 GB, ~3-4 GB system RAM increase while running on a 16 GB card. — [VRAM16 LTX-Video](https://vram16.ullu-egg.com/en/models/ltx-video/)
  - One 6 GB workflow used 512×320 × 121 frames with a Q8_0 GGUF; at least 5.5 GB of RAM was still free during the run. — [Weeyuga](https://benchmarks.weeyuga.com/benchmarks/60dc7d74.html)
  - On 8 GB, use lower resolution and tiled VAE with tiles below 512. — [LTX-Video issue #144](https://github.com/Lightricks/LTX-Video/issues/144)

### Inferences
- Rough RAM budget for LTX-2.3 on 20 GB RAM, using the smallest sane files: Q2_K transformer 7.94 GB + Gemma 3 Q2_K 4.77 GB + connector 2.31 GB + VAEs ~1.8 GB ≈ 16.8 GB of weights. Windows, the browser and ComfyUI come on top of that. Generation working memory measured elsewhere was another 20+ GB at 16 GB VRAM (VRAM16), though part of that is pinned-memory staging. This suggests 20 GB RAM can only work with Q2/Q3 files, `--disable-pinned-memory`, a large SSD pagefile, and little else running. Expect swapping, and expect generation well above 3 minutes. This is an inference; no source tested ≤24 GB RAM.
- The Q4_K_M + Gemma Q3 combination from the aistudynow guide (~20.3 GB of weights) alone exceeds 20 GB RAM.
- LTX-Video 0.9.8 2B (6.3 GB + 4.9 GB fp8 T5) fits easily within 20 GB RAM and 8 GB VRAM, if the T5 encoder is offloaded or run in fp8/GGUF.

### Gaps
- No measured LTX-2.x run on a 16-24 GB RAM machine was found.
- No exact numbers for how much a pagefile slows down LTX-2.x on SATA versus NVMe SSD.

## Q3. Blackwell / RTX 50 specifics: NVFP4, FP8, CUDA version, NVIDIA speedup claims

### Takeaway
Blackwell (RTX 50) supports NVFP4, which NVIDIA and ComfyUI say gives about 2-3× faster sampling and 60% less VRAM for LTX-2 than BF16/FP8. This needs PyTorch built for CUDA 13.0 (cu130). On an 8 GB RTX 5060 the gain is limited: the LTX NVFP4 files are 18.7 GB (LTX-2.5) and do not fit in VRAM, so offloading and RAM dominate. There are also reported quality problems with NVFP4 on LTX-2.3.

### Cited Findings
- NVIDIA (marketing, CES, 2026-01-05): "performance is 3x faster and VRAM is reduced by 60% with RTX 50 Series' NVFP4 format, and performance is 2x faster and VRAM is reduced by 40% with NVFP8". NVIDIA also says it optimized ComfyUI by 40% and improved "weight streaming" to use system RAM when VRAM runs out. — [NVIDIA blog](https://blogs.nvidia.com/blog/rtx-ai-garage-ces-2026-open-models-video-generation/)
- NVIDIA's later GDC post (per search summary, Spanish edition): 2.5× faster with NVFP4 and 1.7× with FP8, measured on an RTX 5090 with LTX-2 at 512×768, 100 frames, 20 steps. LTX-2.3 NVFP4 was then "coming soon". Not fetched directly. — [NVIDIA GDC blog](https://blogs.nvidia.com/blog/rtx-ai-garage-flux-ltx-video-comfyui-gdc/)
- ComfyUI (2026-01-09):
  - NVFP4 gives "~2x performance boost compared to using fp8 or bf16/fp16" on RTX 50 / Blackwell Pro, but "only … if you are running PyTorch built with CUDA 13.0 (cu130). Otherwise … sampling may actually be up to 2x slower than fp8".
  - Async offload and pinned memory are on by default and give 10-50% faster sampling when weights do not fit VRAM. The gain depends on PCIe generation and lane count; tests included an RTX 3070 8 GB.
  - Source: [Comfy blog](https://blog.comfy.org/p/new-comfyui-optimizations-for-nvidia)
- NVIDIA's own LTX-2.3 FirstFrame/LastFrame guide (2026-03-17) lists system requirements of 16 GB VRAM (RTX 5070 Ti or higher), Windows 11 and 64 GB RAM. It recommends 1280×720 with 20-30 steps. No 8 GB guidance. — [NVIDIA guide](https://www.nvidia.com/en-us/geforce/news/rtx-ai-video-generation-guide/)
- An RTX 5090 user got LTX-2 19B NVFP4 720p 143 frames in about 66 s end to end, "~30-40% slower than NVIDIA's expected 40-45 s" (2026-01-08, GitHub issue, via aggregator). — [VRAM Ready benchmarks](https://vramready.com/benchmarks/)
- NVFP4 quality for LTX-2.3 (quant author, 2026-04-21): "nvfp4 doesn't work very well for ltx 2.3. Even the official quant runs into the same issues… outputs are grayish, or become gray over time for image to video". He recommends fp8 scaled instead. — [HF discussion](https://huggingface.co/GitMylo/LTX2.3-Quant-formats/discussions/2)
- The LTX-2.5 NVFP4 distilled transformer is 18.72 GB, needs RTX 50-series, and works in ComfyUI or ltx-pipelines with `--quantization nvfp4-prequant`. — [unsloth/LTX-2.5-GGUF model card listing](https://huggingface.co/unsloth/LTX-2.5-GGUF); [GenVidKit](https://www.genvidkit.com/blog/ltx-video-12gb-vram-workflow)
- RTX 5060 Ti 16 GB (sm_120) LTX-2.5 recipe ran with torch 2.12.0.dev+cu128 on GGUF (not NVFP4). — [smeltcore](https://smeltcore.com/recipes/ltx-2-5-on-rtx-5060-ti-22b-audio-video-in-16-gb-via-a-community-q3-k-m-gguf/)

### Inferences
- For an RTX 5060 8 GB, NVFP4 is unlikely to deliver NVIDIA's 3×. The 18.7 GB NVFP4 file must stream from RAM over the RTX 5060's PCIe 5.0 x8 link (the card's link width is general knowledge, not from these sources), and a 20 GB RAM machine cannot hold it plus the encoder. GGUF Q2/Q3 is the more practical route on this card.
- Any Blackwell install needs a cu128+ PyTorch to run at all on sm_120, and cu130 to get NVFP4 acceleration (per ComfyUI).

### Gaps
- No NVFP4 measurement of any LTX model on an 8 GB RTX 50 card was found.
- I did not fetch NVIDIA's GDC post directly; its 2.5×/1.7× figures come from a search summary.

## Q4. Quality reputation versus Wan 2.2

### Takeaway
Community consensus through 2026: Wan 2.2 has better image and motion quality, physics, prompt adherence, I2V identity preservation and LoRA support. LTX-2.3/2.5 wins on speed per second of video, native audio, length (10-20 s) and 24 fps, at the cost of many more retries. LTX-Video 0.9.8 2B has no audio and weak camera control, and is a clear step below LTX-2.x in quality.

### Cited Findings
- Reddit (mirror snapshot, 2026-05/07), u/boobkake22:
  - "Wan 2.2 has the slight edge currently for image quality overall… The real advantages of LTX-2.3 over Wan 2.2 are audio and length… The real advantages of Wan 2.2 are prompt adherance, LoRA support, and image/motion quality".
  - "LTX-2.3 *requires* very explicit and verbose prompting".
  - Speed: "not night and day".
  - Sources: [snapshot 1](https://reddit.sentinel-team.org/posts/1ush08r/snapshots/2026-07-10T23%3A07%3A45.807656Z); [snapshot 2](https://reddit.sentinel-team.org/posts/1thhqdl/snapshots/2026-05-20T08%3A41%3A11.972716Z)
- The same user later (snapshot 2026-09-12): "LTX-2.3 does not create clean outputs. Motion artifacts are extremely common"; "Some of my LTX-2.3 clips with multiple characters speaking have 20 to 30 attempts"; LTX-2.3/2.5 "has the fastest generation speed". — [snapshot 3](https://reddit.sentinel-team.org/posts/1wc0v5h/snapshots/2026-09-12T09%3A45%3A44.744592Z)
- An RTX 5090 user on the same thread: Wan 2.2 FP8 10 s 720p at 16 fps takes 9 min; LTX-2.3 BF16 takes 2.5 min at 24 fps with sound. "Does Wan have better motion, anatomy, and quality? Absolutely." — [snapshot 2](https://reddit.sentinel-team.org/posts/1thhqdl/snapshots/2026-05-20T08%3A41%3A11.972716Z)
- WaveSpeed blog (RTX 4090, 2026-03, self-described uncontrolled notes): LTX-2.3 was 10-14× faster than Wan 2.2 (once ~18×). Wan held fabric, skin and wood texture better and gave "weightier" camera motion; LTX was "occasionally floaty". — [WaveSpeed](https://wavespeed.ai/blog/posts/ltx-2-3-vs-wan-2-2-comparison-2026/)
- Ultracut (2026-11-24): comparing distilled with distilled (Wan 2.2 + 4-step Lightning LoRA at 71-108 s for 81 frames on an RTX 4090D), "the two are much closer than either camp claims". LTX is faster per second of output. — [Ultracut](https://ultracut.app/blog/comfyui-video-generation-wan-2-2-vs-ltx-2-3)
- LTX-2.5 vs LTX-2.3: better prompt following in the same test (the requested cat appears), and Lightricks says distilled quality "improved a lot". — [VRAM16 LTX-2.5](https://vram16.ullu-egg.com/en/models/ltx-2-5/)
- LTX-Video 0.9.8: "makes no audio, and camera-motion instructions barely worked". Recommended use is drafting with 2B, then re-rendering with 13B. — [VRAM16 LTX-Video](https://vram16.ullu-egg.com/en/models/ltx-video/)
- Model card (via smeltcore): 2B distilled is a "Smaller model, slight quality reduction compared to 13b distilled". — [smeltcore](https://smeltcore.com/recipes/ltx-video-2b-rtx-4060-ti-16gb/)
- Japanese RTX 5060 Ti 16 GB user: the default LTX-2.3 workflow at first gave mostly static "slides" with crushed faces; a tuned workflow gave ~9 s 1280×960 in 541 s with quality "cloud-level for simple low-motion clips" (2026-03-11). — [note.com Catapp-Art3D](https://note.com/catap_art3d/n/n540825acdbff)

### Inferences
- For an 8 GB / 20 GB RAM machine aiming at ~1 min per 5 s clip, the realistic LTX choice is LTX-Video 0.9.8 2B distilled. It is fast, but noticeably below Wan 2.2 and LTX-2.x in quality, with no audio.
- LTX-2.3/2.5 gives better quality and audio but needs ~3-10 min per clip on 8 GB and ideally 32 GB RAM.

### Gaps
- No controlled, side-by-side quality metric (VBench or similar) between LTX-2.x Q2/Q3 GGUF and Wan 2.2 at 8 GB-feasible settings was found. Quality judgements are community opinion.

# Open video models other than LTX/Wan on an 8 GB NVIDIA GPU (RTX 5060 8 GB + 20 GB RAM)

Research date: 2026-12-19. Network note: huggingface.co and lilting.ch could not be fetched directly with WebFetch (DNS block in the session); their content was read through the Exa fetch/search tool instead. Speeds marked "measured" come from a named person or team running named hardware. Speeds marked "claim" or "estimate" do not.

## FramePack / FramePack-F1 (lllyasviel)

### Takeaway
FramePack really does run in about 6 GB of VRAM, but it is about 30-60x too slow for the 1-minute target. The official speed is 1.5-2.5 s per frame on a desktop RTX 4090. A 5 s clip is about 150 frames at 30 fps. The only measured 8 GB run (RTX 4060 Laptop, 32 GB RAM) took 56 minutes for 4.83 s. The real bottleneck is system RAM: the 13B bf16 transformer is about 26 GB and has to stay in CPU RAM, so 20 GB of RAM is not enough without fp8/GGUF variants.

### Cited Findings
- Official minimum is "At least 6GB GPU memory". Speed on a desktop RTX 4090 is "2.5 seconds/frame (unoptimized) or 1.5 seconds/frame (teacache)". Laptop GPUs (3070ti, 3060) are "about 4x to 8x slower". No system-RAM figure is given. TeaCache "is not really lossless". — [lllyasviel/FramePack README](https://github.com/lllyasviel/FramePack)
- MEASURED (article dated 2026-06-25): RTX 4060 Laptop 8 GB / 32 GB RAM / Win11, FramePack-F1 at default settings (25 steps, TeaCache on, 640 bucket). Output was 4.83 s, 145 frames, 608×640. Total time was 3363 s (56 min), or 23.2 s/frame. Peak VRAM was 5.75 GB reserved. GPU utilization was 2-12% because the 26 GB bf16 transformer spilled to the pagefile. The author says roughly 48-64 GB of RAM is needed to reach the official speed range. Model downloads total about 40 GB (16 GB text encoder/VAE + 26 GB transformer + 0.8 GB SigLIP). Peak RAM commit at load is about 43 GB. — [lilting.ch, 2026-06-25](https://lilting.ch/en/articles/local-long-video-fastwan-framepack-rocm)
- Tom's Hardware covered FramePack's 6 GB VRAM support (2025). — [Tom's Hardware](https://www.tomshardware.com/tech-industry/artificial-intelligence/framepack-can-generate-ai-videos-locally-with-just-6gb-of-vram)
- A Clore.ai guide cites about 30 s/frame on an RTX 3060 12 GB and calls about 30 s/frame "normal" for 6 GB GPUs. This is a third-party guide, not an independent benchmark. — [docs.clore.ai FramePack](https://docs.clore.ai/guides/video-generation/framepack)

### Inferences
- My arithmetic: 5 s at 30 fps is about 150 frames. On an RTX 4090 that is 150×1.5 = 225 s (about 3.75 min) with TeaCache, or 150×2.5 = 375 s (about 6 min) without. With lllyasviel's 4-8x laptop slowdown, an 8 GB card would take about 15-50 min even with enough RAM. The best case is still roughly 15x over the 1-minute target.
- With 20 GB of RAM (less than the 32 GB in the measured run), the official bf16 package would page even harder than in the 56-minute run. FramePack is not viable for "5 s in 1 min" on this machine.
- Quality is good. In the measured run, identity was preserved across all 145 frames. Its strength is long, stable image-to-video, not speed.

### Gaps
- I found no measured FramePack run on an RTX 5060 desktop. I found no measured run of the fp8/GGUF FramePackWrapper (ComfyUI) on 8 GB with 16-24 GB RAM.

## HunyuanVideo 1.5 (Tencent, 8.3B), including the step-distilled 480p model and cache

### Takeaway
Tencent's official minimum is 14 GB VRAM with offload. The best official speed claim is "within 75 seconds" on an RTX 4090 with the step-distilled 480p I2V model. Measured 8 GB runs are 11 minutes per 4 s at 720p (RTX 4060 8 GB / 32 GB RAM) and about 56 s per denoising step at 121 frames (RTX 4070 Laptop 8 GB, custom FP8 + block streaming). The 1-minute target is not met on 8 GB. RAM needs (text encoder 7B plus 8.3B transformer, about 35 GB of bf16 weights) are tight for 20 GB.

### Cited Findings
- Official: "Minimum GPU Memory: 14 GB (with model offloading enabled)". Base generation is 480p/720p with SR to 1080p. Default length is 121 frames (about 5 s at 24 fps). The 480p I2V step-distilled model came out on Dec 05, 2025 and runs 8 or 12 steps (12 recommended). On an RTX 4090, end-to-end time is "reduced by 75%" and a single 4090 "can generate videos within 75 seconds". Cache inference (deepcache/teacache/taylorcache) was added Nov 27, 2025. CFG-distilled mode gives about a 2x speedup. Sparse attention needs H-series GPUs. FP8 GEMM support came on Dec 23, 2025. — [Tencent-Hunyuan/HunyuanVideo-1.5 README](https://github.com/Tencent-Hunyuan/HunyuanVideo-1.5)
- CLAIM: deepbeepmeep says WanGP runs HunyuanVideo 1.5 "as low 6 GB of VRAM" with an 8-step accelerator LoRA (GitHub issue, 2025-11-25). No timing is given. — [HunyuanVideo-1.5 issue #13](https://github.com/Tencent-Hunyuan/HunyuanVideo-1.5/issues/13)
- MEASURED (user report, 2025-11-26): "it takes 11 minute on my gpu for a 4 second 720 p video. My gpu is 4060 8gb and ram 32 gb with ryzen 5700g" (WanGP). Another user found quality at low step counts "not so good" compared with Wan 2.2 plus lightning LoRAs. — [Wan2GP issue #1171](https://github.com/deepbeepmeep/Wan2GP/issues/1171)
- MEASURED (blog, 2026-10-03): RTX 4070 Laptop 8 GB + 32 GB RAM, 480p I2V step-distilled at 12 steps, 241 frames at 720×544 (10 s at 24 fps), about 50 min. Getting this to work took custom FP8 weight storage, block streaming from RAM, and a custom loader. Denoising step for 121 frames fell from 85 s to 56 s. Peak VRAM was about 4.7 GB. Peak RAM commit at load fell from 36.8 GB to about 20 GB. A 33-frame clip took about 4 min. On Windows, overflowing VRAM silently pages to RAM and runs 4x or more slower. — [Stellarica, 2026-10-03](https://stellarica.io/blog/hunyuan_8gb)
- MEASURED (2026-10-12): RTX 5060 Ti 16 GB, `hunyuanvideo1.5_480p_t2v_cfg_distilled_fp8_scaled`, 848×480, 121 frames, 20 steps, 663 s, peak 14.3 GB. On 8 GB this file is "Offload only — short by 4.6 GB". The suggested 8 GB file is Q4_K_M GGUF (5.1 GB). — [vramready.com](https://vramready.com/files/hunyuanvideo1-5-480p-t2v-cfg-distilled-fp8-scaled/)
- User reports from Nov/Dec 2025: a 4060 Ti 16 GB took 129 s per step at 640×480 with 81 frames on the cfg-distilled fp8 model. A 4-step LoRA at 832×480 took "a little over 1 minute… around 1:32" (GPU not stated in the excerpt). The step-distilled 480p I2V model at 8 steps took "less than 2 mins" (GPU not stated). An RTX 5090 took 284 s for 5 s at 848×480 with the 720p model. — [HF discussion Comfy-Org/Hunyuan-Video-1.5 #1](https://huggingface.co/Comfy-Org/Hunyuan-Video-1.5/discussions/1)
- File sizes: fp8 transformer 8.33 GB, Qwen2.5-VL 7B text encoder 9.38 GB in fp8, GGUF Q4_K_M 5.09 GB. No GGUF of the step-distilled model exists. Their arithmetic is that "16 GB of system RAM will swap, 32 GB is the first size with room" for the 720p template. No measured 8 GB ComfyUI run had been published as of 2026-10-09. — [GenVidKit, 2026-10-09](https://www.genvidkit.com/blog/hunyuanvideo-1-5-vram-requirements)
- LightX2V publishes 4-step distilled 480p T2V models: 16.7 GB bf16 and 8.85 GB FP8. The roughly 25x speedup is the publisher's claim. — [lightx2v/Hy1.5-Distill-Models](https://huggingface.co/lightx2v/Hy1.5-Distill-Models)

### Inferences
- My arithmetic from Stellarica: about 56 s/step × 12 steps ≈ 11 min of denoising for 5 s at 720×544 on an 8 GB laptop GPU. This matches the independent 11-minute 4060 report. With a 4-step LoRA the estimate is about 4 min, still about 4x over target.
- With 20 GB RAM, the fp8 transformer (8.3 GB) plus the fp8 text encoder (9.4 GB) plus the OS leaves almost no headroom. Expect pagefile thrashing unless a GGUF Q4 transformer is used and the text encoder is unloaded after encoding.
- Quality reputation: strong at 720p with many steps. Community users rate low-step 8 GB setups below Wan 2.2 plus lightning LoRAs.

### Gaps
- I found no measured run on an RTX 5060 8 GB. The hardware behind the "1:32" and "<2 min" HF reports is not stated, and they are likely 16-24 GB cards.

## Kandinsky 5.0 Video Lite (2B) and Kandinsky 6.0 Video Lite (3B)

### Takeaway
Kandinsky 5 Lite distilled (16 steps) takes 35 s for a 5 s clip on an H100. Officially it needs about 12 GB VRAM, and no 8 GB run has been published. Kandinsky 6 Lite Distill (released 2026-10-06, 10 steps, video plus audio) has official consumer benchmarks: 68 s on an RTX 4090 and 173.7 s on an RTX 5060 Ti 16 GB for 5 s SD (480×864). Its 16 GB preset peaks at 7.9 GiB VRAM at SD, but it needs host RAM for all weights plus pinned copies. On an 8 GB RTX 5060 it would take at least 3 minutes and is not officially supported.

### Cited Findings
- Kandinsky 5.0 T2V Lite (2B, released 2025-09-29) H100 latency for 5 s: SFT (100 NFE) 139 s, no-CFG (50 NFE) 77 s, distill (16 NFE) 35 s. Measured on an H100 80 GB with FlashAttention 3. Example resolution is 768×512. — [HF model card kandinskylab/Kandinsky-5.0-T2V-Lite-sft-5s](https://huggingface.co/kandinskylab/Kandinsky-5.0-T2V-Lite-sft-5s)
- Kandinsky 5 update 2025-10-19: "Now generation should work on the GPUS with 12 GB of memory" (NF4 Qwen2.5-VL, VAE tiling). Earlier, 2025-10-07: "entire pipeline now running at 24 GB with offloading". — [kandinsky-5 README](https://github.com/kandinskylab/kandinsky-5/blob/03ee722e/README.md)
- CLAIM (third party): "deployable on 12GB VRAM via offloading". — [madebyagents.com](https://www.madebyagents.com/models/kandinsky-5-0-video-lite)
- Kandinsky 6.0 Video (Lite 3B = 2B video + 0.6B audio + 0.4B cross; Pro 29B) was released 2026-10-06 under MIT, with Diffusers and ComfyUI support. It generates 5 s clips with 44 kHz audio and has an SR stage to 1080p. — [kandinskylab/kandinsky-6](https://github.com/kandinskylab/kandinsky-6); [arXiv 2610.05608](https://arxiv.org/html/2610.05608v1)
- MEASURED (official) Kandinsky 6, 5 s clip, base 480×864, excluding weight load:
  - Lite Distill SD (PiFlow, 10 steps): RTX 4090 68.0 s, RTX 5060 Ti 16 GB 173.7 s, RTX 5090 44.2 s, H100 31.2 s.
  - Lite SD (50 steps, MagCache): RTX 4090 267.9 s, RTX 5060 Ti 834.9 s.
  - The RTX 5060 Ti used SageAttention and NF4 Qwen.
  — [kandinskylab/kandinsky-6 README](https://github.com/kandinskylab/kandinsky-6)
- Official memory: presets exist for 32/24/16 GB only. The 16 GB preset peaks at 7.9 GiB allocated at SD, but "On a real 16 GB card the process occupies 15.1 GiB". "Host RAM must be large enough to hold the full set of model weights together with their pinned copies… If some of them are paged out to disk… generation time degrades sharply." — [arXiv 2610.05608 §6.2](https://arxiv.org/html/2610.05608v1)
- Quality claim (vendor): K5 Lite "ranks #1 among open-source models in its class" and "outperforms larger Wan models (5B and 14B)". — [HF model card](https://huggingface.co/kandinskylab/Kandinsky-5.0-T2V-Lite-sft-5s)

### Inferences
- The RTX 5060 desktop has less compute and half the memory of the 5060 Ti 16 GB. Even with perfect offloading it should be no faster than 173.7 s for K6 Lite Distill SD, which is about 3x over the 1-minute target. This is an inference with no measurement.
- K5 Lite distill (35 s on H100) would plausibly take several minutes on an 8 GB card, given the K6 ratio of H100 31 s to 5060 Ti 174 s (about 5.6x).

### Gaps
- I found no measured Kandinsky 5 or 6 run on any 8 GB GPU, and no official 8 GB preset.

## CogVideoX-2B / 5B (THUDM / zai-org)

### Takeaway
CogVideoX-2B is the lightest by VRAM: an official 4 GB minimum with all diffusers optimizations. But it takes about 90 s on an A100 for its 6 s clip (720×480, only 8 fps, 49 frames). The memory optimizations needed for 8 GB slow it 3-4x. It is older (2024) and its quality is below current models. It will not reach 1 minute on an 8 GB card.

### Cited Findings
- CogVideoX-2B: 720×480, 8 fps, 6 s. "diffusers FP16: 4GB minimum*". Takes "~90 seconds" on one A100 and "~45 seconds" on one H100 at 50 steps. CogVideoX-5B: from 5 GB, about 180 s on A100. CogVideoX1.5-5B: 1360×768, 16 fps, from 10 GB, about 1000 s on A100. With optimizations disabled, "memory consumption will multiply… However, speed will increase by about 3-4 times". The project says 2B runs "on older GPUs like GTX 1080TI". — [CogVideo README](https://raw.githubusercontent.com/zai-org/CogVideo/main/README.md)
- User report (via search snippet): a GTX 1070 8 GB took about 565 s for CogVideoX-5B. — [HF discussion THUDM/CogVideoX-5b #8](https://huggingface.co/THUDM/CogVideoX-5b/discussions/8) (not opened directly)

### Inferences
- An A100 at 90 s implies several minutes on an RTX 5060 8 GB with the CPU offload and tiling needed to fit. Its 8 fps output is also choppy.

### Gaps
- I found no measured CogVideoX-2B time on an RTX 30/40/50 8 GB card.

## Mochi 1, SkyReels V2, Pyramid Flow, AnimateDiff-Lightning

### Takeaway
None of these is a fit. Mochi (10B) needs under 20-24 GB even in ComfyUI. SkyReels V2 1.3B has a 14.7 GB peak at 540p. Pyramid Flow can go under 8 GB with sequential offload but takes 5.5 min on an A100 for 5 s at 768p. AnimateDiff-Lightning is very fast (2-8 steps, SD1.5-based) and fits 8 GB easily, but it is an older 16-frame SD1.5 motion-module approach with much lower coherence.

### Cited Findings
- Mochi 1: about 60 GB VRAM on a single GPU in the official repo. "ComfyUI can optimize Mochi to run on less than 20GB VRAM". Output is 480p. — [genmoai/mochi](https://github.com/genmoai/mochi/tree/main). Diffusers bf16 needs 22 GB. — [HF genmo/mochi-1-preview](https://huggingface.co/genmo/mochi-1-preview). ComfyUI: "fit in <24GB of VRAM" (2024-11-04). — [ComfyUI blog](https://blog.comfy.org/p/mochi-1)
- SkyReels V2: "Generating a 540P video using the 1.3B model requires approximately 14.7GB peak VRAM". Default is 50 steps, 97 frames at 24 fps. — [SkyworkAI/SkyReels-V2](https://github.com/skyworkai/skyreels-v2/). Throughput is 0.49 FPS on an H100. — [Self Forcing paper Table 1](https://self-forcing.github.io/static/self_forcing.pdf)
- Pyramid Flow (2B miniFLUX): `enable_sequential_cpu_offload()` allows "less than 8GB of GPU memory". 5 s at 768p at 24 fps takes "5.5 minutes on a single A100". The 384p checkpoint is limited to 5 s. — [jy0205/Pyramid-Flow](https://github.com/jy0205/Pyramid-Flow?tab=readme-ov-file). Estimated peak (third party, not measured): 7.3 GB with sequential offload. — [doesitrun.ai](https://doesitrun.ai/models/pyramid-flow-miniflux/)
- AnimateDiff-Lightning: distilled from AnimateDiff SD1.5 v2 into 1/2/4/8 steps. "more than ten times faster than the original AnimateDiff". Best with stylized base models. — [ByteDance/AnimateDiff-Lightning](https://huggingface.co/ByteDance/AnimateDiff-Lightning)

### Gaps
- I found no published 8 GB timing for AnimateDiff-Lightning producing a 5 s clip. It natively makes 16-frame clips, so 5 s needs context windows or extension.

## Newer (2025-2026) fast, low-VRAM options: autoregressive "Forcing" models (note: Wan2.1-1.3B derivatives)

### Takeaway
The only models with measured numbers near the 1-minute target on 8 GB are Self-Forcing and Causal-Forcing distillations of Wan2.1-T2V-1.3B: 4-step (or 2-step) autoregressive models with a peak of about 5 GB at 480p. They are technically Wan derivatives. One 8 GB laptop user (RTX 4070 mobile, 32 GB RAM) reported 120 s for T2V in ComfyUI. On an H100 they generate faster than real time. Quality is good on VBench but visibly below full models, and users report "an obvious quality drop". Hunyuan/Kandinsky/FramePack class models do not come close to 1 minute on 8 GB.

### Cited Findings
- Self Forcing (Adobe/UT Austin): 1.3B, 832×480, 17 FPS throughput, 0.69 s latency on an H100. VBench total is 84.31 vs 84.26 for Wan2.1-1.3B at 50 steps (0.78 FPS). "~10 FPS on a single 4090 with some optimizations". — [self-forcing.github.io](https://self-forcing.github.io/); [paper](https://self-forcing.github.io/static/self_forcing.pdf)
- Peak VRAM at 480p measured on a B200: Self Forcing 4-step 4.8 GB, CausVid 4.5 GB, Causal Forcing 5.0 GB, Wan2.1-1.3B 50-step 6.8 GB. — [Ultra Flash arXiv 2606.09150, Table 25 (2026-06-08)](https://arxiv.org/abs/2606.09150)
- USER REPORT (2025-06-12): Self-Forcing ComfyUI workflow "runs in 120 sec (170 sec for i2v) on my 8gb business laptop with a 4070 mobile chip. using only 80% vram and 56% of the 32GB RAM". Another user on an RTX 3060 got 1024×576 at 81 frames and 4 steps in 3-4 min. — [CivArchive workflow comments](https://civarchive.com/models/1668005?modelVersionId=1894947)
- Causal Forcing++ 2-step: 7.05 s generator time and 12.31 s end to end on an RTX 5090, 832×480, 81 frames at 16 fps. Someone on a 3060 reported 11 s for a 2-second clip. "very fast, but an obvious quality drop". — [comfy.icu CausalForcingGenerate](https://comfy.icu/node/CausalForcingGenerate)
- Self-Forcing in the browser (WebGPU/ONNX): 5 s, 81 frames, 832×480 in about 55 s on an RTX 5090, 12.4 GiB peak. — [HF cgb/wan21-self-forcing-onnx-webgpu](https://huggingface.co/cgb/wan21-self-forcing-onnx-webgpu)
- Other 2026 real-time AR research (Causal Forcing Feb 2026, Helios 14B Mar 2026, Reward Forcing CVPR 2026, LongLive ICLR 2026, DSA Jun 2026) reports throughput only on H100/B200. Most are Wan-1.3B-based; Helios is 14B. — [Causal Forcing](https://arxiv.org/html/2602.02214v2); [Helios](https://arxiv.org/abs/2603.04379); [LongLive](https://arxiv.org/abs/2509.22622); [Reward Forcing](https://openaccess.thecvf.com/content/CVPR2026/papers/Lu_Reward_Forcing_Efficient_Streaming_Video_Generation_with_Rewarded_Distribution_Matching_CVPR_2026_paper.pdf); [DSA](https://arxiv.org/abs/2606.04432)
- Krea Realtime 14B (Self-Forcing distilled from Wan 2.1 14B): 11 fps on a B200, about 45 GB VRAM on an H100. Not an 8 GB option. — [krea/krea-realtime-video](https://huggingface.co/krea/krea-realtime-video); [VACE adaptation arXiv 2602.14381](https://arxiv.org/abs/2602.14381)

### Inferences
- The RTX 5060 desktop (Blackwell) should be roughly comparable to or faster than an RTX 4070 Laptop 8 GB. A Self-Forcing or Causal-Forcing 1.3B clip of about 5 s at 480p (81 frames at 16 fps) could plausibly land at about 1-2 minutes including VAE decode. A 2-step Causal Forcing++ run could come in under 1 minute. This is an inference from the reports above, not a measurement on a 5060.
- These are the only family that plausibly meets "5 s in about 1 min" on 8 GB VRAM with 20 GB RAM: about 2.6 GB fp16 weights for 1.3B plus a UMT5-XXL text encoder. But they are Wan-derived and lower quality than full models.

### Gaps
- I found no published measurement on an RTX 5060 8 GB for any model in this file. I found no measurement of Self-Forcing or Causal-Forcing with exactly 20 GB of system RAM. The UMT5 text encoder size and RAM behaviour at 20 GB are unverified.
- Beyond the Wan-derived AR models, Kandinsky 6 Lite and HunyuanVideo 1.5 step-distilled, I found no notable 2026 open video model that publishes 8 GB benchmarks.

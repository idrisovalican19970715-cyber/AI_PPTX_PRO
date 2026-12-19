# Cost of a 5-second AI video clip on rented GPUs (open models) vs APIs, plus free compute — as of 2026-12-19

Method note: official pricing pages (runpod.io, vast.ai, modal.com, civitai.com) could not be fetched from this session (network block), so prices come from search snippets of late-2026 trackers/reviews (Nov–Dec 2026) and from Salad's own pricing page. All numbers were accessed 2026-12-19. $/clip = hourly price x generation time / 3600, compute only (no idle/load overhead unless stated).

## 1. Hourly GPU prices (RunPod, Vast.ai, Salad, TensorDock, Novita, Lambda, Comfy Cloud, Russian clouds)

### Takeaway
Cheapest practical rates: RTX 4090 ~$0.31–0.47/h (Vast verified/median, RunPod Community $0.34), RTX 5090 ~$0.59–0.69/h, H100 ~$1.84–2.69/h. Serverless and managed ComfyUI cost 3–10x more per hour. Russian clouds: RTX 4090 ~65–87 RUB/h.

### Cited Findings
- RunPod Pods (late 2026): RTX 4090 Community ~$0.34/h, Secure ~$0.89/h; RTX 5090 Community ~$0.69/h, Secure ~$1.39/h (raised from $1.19 on Nov 12, 2026); H100 SXM $2.69 Community / $4.39 Secure; H100 PCIe $1.99 / $2.89 — [gpueconomy.com RunPod Nov 2026](https://gpueconomy.com/providers/runpod); [Aliteq RunPod review](https://aliteq.com/runpod-review); [memetik.ai RunPod pricing Sep 2026](https://www.memetik.ai/guides/runpod-pricing) (older snapshot lists 4090 at $0.74/h — conflict).
- RunPod Serverless: H100 $5.89/h; RTX 4090 workers ~$1.34/h (one source: $1.10/h for 24 GB tier); per-second billing including cold start and idle timeout (default 5 s) for flex workers — [cloudgpuhub RunPod pricing](https://cloudgpuhub.com/pricing/runpod-pricing/); [hackceleration RunPod pricing](https://hackceleration.com/labs/runpod-pricing).
- Vast.ai (~Dec 10, 2026): RTX 4090 from $0.43 (typical $0.47), RTX 5090 from $0.59 (typical $0.67), H100 PCIe from $1.84 (typical $2.44) — [Aliteq, Dec 2026](https://aliteq.com/runpod-vs-vast-vs-lambda-cheapest-gpu-cloud).
- Vast.ai Dec 2026: RTX 4090 cheapest $0.07 (deverified, 90% reliable), cheapest 98%+ reliable $0.31, median $0.43; RTX 5090 cheapest $0.38, median $0.66; H100 SXM $2.16 / median $3.33 — [DEV: Vast.ai prices Dec 2026](https://dev.to/fastgpu/vastai-gpu-prices-december-2026-the-cheapest-listing-vs-the-cheapest-reliable-machine-2hai); Vast's own guide: 5090 from $0.39 / median $0.66, 4090 median $0.47, H100 SXM $1.68 — [vast.ai live pricing guide](https://vast.ai/article/how-much-does-it-cost-to-rent-a-gpu-in-the-cloud-live-pricing-guide).
- SaladCloud (own page): RTX 4090 from $0.16/h, RTX 5090 from $0.25/h (lowest, most interruptible priority tier); per-second billing — [salad.com/pricing](https://salad.com/pricing/). Lowest on-demand 4090 at Salad ~$0.33/h — [amcompute RTX 4090 Nov 2026](https://www.amcompute.com/gpu-cloud-prices/rtx-4090).
- TensorDock: RTX 4090 from $0.35/h; H100 SXM $2.25/h (GPU-only) — [northflank cheapest GPU providers](https://northflank.com/blog/cheapest-cloud-gpu-providers); [gpurentalprices Lambda vs TensorDock Oct 2026](https://gpurentalprices.com/vs/lambda-vs-tensordock).
- Novita: RTX 4090 $0.335/h (spot, Sep 2026) — [computeprices Novita](https://computeprices.com/providers/novita/gpus/rtx4090); another source "from $0.18/h spot" (conflict).
- Lambda: H100 SXM $3.99/h (Oct 2026) or $4.89/h 1x ($4.59/GPU on 8x) — conflicting — [gpurentalprices](https://gpurentalprices.com/vs/lambda-vs-tensordock). No 4090/5090 at Lambda.
- Comfy Cloud (comfy.org): plans Standard $20/mo (4,200 credits), Creator $35 (7,400), Pro $100 (21,100); free tier 5 GPU runs; billed per second of active GPU; effective GPU rate quoted as $3.49/h (RTX PRO 6000 96 GB) or $4.54/h (0.266 credits/s) — sources conflict — [bitesizeai Comfy Cloud vs RunPod](https://www.bitesizeai.com/comfy-cloud-vs-runpod/); [DEV Comfy Cloud review](https://dev.to/handsonaitools/comfy-cloud-review-gpu-options-credit-prices-and-a-test-on-the-free-runs-964); [techpresso](https://academy.techpresso.co/reviews/is-comfy-cloud-worth-it).
- RunPod ComfyUI templates (official IDs) exist; a Civitai creator using a RunPod Wan 2.2 template found RTX 5090 the best speed/cost value — [Aliteq RunPod ComfyUI template](https://aliteq.com/runpod-comfyui-template); [Civitai "Yet Another Workflow" Wan 2.2 RunPod template](https://civitai.com/articles/32248/yet-another-workflow-for-wan-22-step-by-step-with-runpod-template-v050).
- Russia: Immers.cloud RTX 4090 ~83–87 RUB/h (vGPU 82.76 / 86.74 RUB/h); Selectel 4090 65 RUB/h or 85.89 RUB/h (conflict), dedicated from 56,900 RUB/mo; Yandex Cloud has no 4090 — T4 70.27 RUB/h (preemptible 17.56), A100 80GB ~410 RUB/h, H100 ~1200 RUB/h (undated) — [gpuindex.ru RTX 4090 (from 39.27 RUB/h)](https://gpuindex.ru/gpus/nvidia-rtx-4090); [GPURadar price comparison](https://gpuradar.ru/guides/sravnenie-cen-gpu-arendy/); [awesome-gpu-cloud-russia](https://github.com/gpunz/awesome-gpu-cloud-russia); [Habr cloud GPU prices](https://habr.com/ru/articles/1114580/).
- Modal Starter: $0 + compute, $30/month free credits, up to 10 GPU concurrency, no rollover — [Spheron free GPU credits 2026](https://www.spheron.network/blog/free-gpu-cloud-credits-2026/).

### Inferences
- For a hobbyist, RunPod Community 4090 ($0.34) or Vast verified 4090 ($0.31–0.47) and 5090 ($0.59–0.69) are the sweet spot; H100 is rarely worth it for distilled models.
- Russian 4090 at ~85 RUB/h is roughly 2x the Vast/RunPod USD price at typical exchange rates, but payable with Russian cards.

### Gaps
- Official live pages for RunPod, Vast, Modal per-second GPU rates (L40S, A100, H100) could not be fetched; A100 and L40S hourly prices were not found in snippets.
- No Salad/Novita H100 or TensorDock/Novita 5090 prices found.

## 2. Measured generation times and computed $/clip (5 s clip)

### Takeaway
With distilled models, compute cost per 5 s clip on a rented 4090/5090 is roughly $0.002–0.02 (0.2–2 cents); the headline numbers are LTX-2.x distilled (~16–44 s on 4090), Kandinsky 6 Lite distill (68 s 4090 / 44 s 5090), HunyuanVideo 1.5 step-distill (≤75 s 4090), Wan 2.2 14B + lightx2v (~1–3 min on 4090 in ComfyUI; 9–27 s on 5090 with NVFP4 LightX2V).

### Cited Findings (times)
- Wan 2.2 14B LightX2V NVFP4 on RTX 5090 (Blackwell only): 720p 4-step 22.5 s T2V / 26.7 s I2V end-to-end vs 2,668 s for 40-step — [LightX2V Wan2.2 Distill / LightWan2.2](https://huggingface.co/lightx2v/LightWan2.2-A14B); 480p T2V 4-step ~9.1 s — same card. LightX2V README: Wan 2.2 14B NVFP4 4 NFE >50x speedup vs 40 NFE on single 5090 — [LightX2V README](https://raw.githubusercontent.com/ModelTC/LightX2V/main/README.md).
- Wan 2.2 14B + Lightning LoRA on RTX 4090 (ComfyUI): 480p 5 s clip ~1–3 min (vs 40–50 min standard) — [earngenix](https://www.earngenix.com/workflows/wan-2-2-fast-comfyui); self-test avg 2.4 min with LightX2V vs 9.2 min standard — [apatero](https://apatero.com/blog/wan-2-2-painteri2v-lightx2v-high-motion-video-guide-2025) (inconsistent page, low confidence).
- Wan 2.2 A14B distilled 4-step 480x832, 81 frames on A100: 48 s (vs 809 s default) — [Unified Sciences](https://unified-sciences.com/blog/video-distillation/).
- Wan 2.2 Lightning 4 steps on H100 (RunPod guide): ~108 s first run, 71 s second; resolution not clearly stated — [RunPod Wan 2.2 ComfyUI guide](https://www.runpod.io/articles/guides/comfyui-wan-2-2). Third-party: ~1:45 for 720p 5 s Wan 2.2 on RTX 5090 — [bestgpuforai](https://bestgpuforai.com/articles/best-gpu-for-wan-2-2/).
- Wan 2.2 full (non-distilled) 5 s: H100 SXM 652 s fp16 / 616 s fp8; RTX 5090 1,297 s — [RunPod best GPU for AI video](https://www.runpod.io/articles/guides/best-gpu-for-ai-video).
- LTX-2.3 distilled: 15.3 s per clip on 5090, 15.8 s on 4090 (clip length/res not stated in snippet) — [RunPod best GPU for AI video](https://www.runpod.io/articles/guides/best-gpu-for-ai-video). LTX-2.5 distilled on 4090: 5 s clips ~43.7–43.9 s — [runaihome LTX-2.5 guide](https://runaihome.com/blog/ltx-2-5-local-ai-video-hardware-guide-2026/) / [ltx-ai.com review](https://ltx-ai.com/blog/ltx-2-5-review-local-audiovisual-video-generation). RTX 5090 720p 4 s clip ~25 s (NVIDIA guide via secondary) — [compute-market](https://www.compute-market.com/blog/gpu-for-ai-video-sora-runway-kling-2026).
- HunyuanVideo 1.5 480p I2V step-distilled (8 or 12 steps recommended): up to 75% faster, single RTX 4090 generates a video within 75 s (official) — [tencent/HunyuanVideo-1.5](https://huggingface.co/tencent/HunyuanVideo-1.5). Only 480p I2V; no independent measurement found.
- Kandinsky 6.0 Lite Distill SD (480x864, PiFlow 10 steps, 5 s T2V with audio): 68.0 s RTX 4090, 44.2 s RTX 5090; Lite Distill Full HD: 208.9 s / 140.3 s — [kandinskylab/kandinsky-6 GitHub](https://github.com/kandinskylab/kandinsky-6); Pro SD on 4090: 955.4 s full → 235.0 s distilled — [arXiv 2610.05608](https://arxiv.org/html/2610.05608v2).

### Computed $/clip (compute only; my arithmetic from the cited prices and times)
| Model / setting | GPU, price | Time | $/clip |
|---|---|---|---|
| Wan 2.2 14B lightx2v 480p (ComfyUI) | 4090 RunPod Comm. $0.34 | ~144 s (2.4 min) | ~$0.014 (range $0.006–0.017 for 1–3 min) |
| same | 4090 Vast median $0.47 | 144 s | ~$0.019 |
| Wan 2.2 14B LightX2V NVFP4 480p | 5090 $0.69 | 9.1 s | ~$0.002 |
| Wan 2.2 14B LightX2V NVFP4 720p I2V | 5090 $0.69 | 26.7 s | ~$0.005 |
| Wan 2.2 720p ComfyUI (3rd-party) | 5090 $0.69 | ~105 s | ~$0.020 |
| Wan 2.2 Lightning 4-step | H100 PCIe $1.99 | 71–108 s | $0.039–0.060 |
| LTX-2.3 distilled | 4090 $0.34 | 15.8 s | ~$0.0015 |
| LTX-2.5 distilled 5 s | 4090 $0.34 | ~44 s | ~$0.004 |
| LTX 720p 4 s | 5090 $0.69 | ~25 s | ~$0.005 |
| HunyuanVideo 1.5 480p I2V distill | 4090 $0.34 | ≤75 s | ~$0.007 |
| Kandinsky 6 Lite Distill SD | 4090 $0.34 / 5090 $0.69 | 68 s / 44.2 s | ~$0.0064 / ~$0.0085 |
| Kandinsky 6 Lite Distill Full HD | 4090 $0.34 / 5090 $0.69 | 208.9 s / 140.3 s | ~$0.020 / ~$0.027 |
| HunyuanVideo 1.5 on RunPod Serverless 4090 | $1.34 | 75 s | ~$0.028 |
| any 60 s job on Comfy Cloud | $3.49–4.54 | 60 s | ~$0.058–0.076 |
| HunyuanVideo 1.5 on Immers.cloud 4090 | ~85 RUB/h | 75 s | ~1.8 RUB |

Overhead (inference, not sourced): pod boot + downloading 15–30 GB of weights typically takes several minutes; e.g. 10 min of paid idle on a $0.34 4090 = $0.057 per session. Amortised over 30–50 clips this adds ~$0.001–0.002/clip; for a single clip it dominates (~$0.06–0.07 total). Persistent network volumes avoid re-downloads but cost storage.

### Comparison with APIs
- fal.ai Wan 2.2: ~$0.04/s at 480p, $0.08/s at 720p (=> $0.20 / $0.40 per 5 s clip); Wan 2.2 Turbo ~$0.05 (480p) / $0.10 (720p) per 5 s video — [aiidelist cheapest Wan 2.2 API](https://aiidelist.com/blog/cheapest-wan-2-2-api-pricing-2026); [aivideoatlas Wan pricing](https://aivideoatlas.com/pricing/wan/).
- LTX-2 Fast on fal: $0.04/s at 1080p with audio (=> $0.20/5 s), $0.08/s 1440p, $0.16/s 4K — [genrates LTX-2](https://genrates.com/models/ltx-2); [genrates fal](https://genrates.com/providers/fal).

### Inferences
- Self-hosting distilled open models on a rented 4090/5090 is ~10–100x cheaper per clip than API prices ($0.002–0.02 vs $0.05–0.40), but only when generating batches in one session; for 1–2 clips, boot/idle overhead makes the Turbo API ($0.05–0.10/clip) competitive.
- Best value: RTX 5090 at ~$0.6–0.7/h (32 GB fits 720p Wan/LTX without offload); H100 is not cost-efficient for distilled pipelines.

### Gaps
- No clean, independent 4090 timing for Wan 2.2 14B + lightx2v at 480p/720p (81 frames); the 22.5 s/9.1 s 5090 figures require NVFP4 LightX2V (Blackwell), not ComfyUI.
- HunyuanVideo 1.5 75 s and Kandinsky 6 timings are vendor-reported only.
- No sourced pod boot/model-load times.

## 3. Free GPU options

### Takeaway
Free compute is real but slow or small: Kaggle 2xT4 ~30 h/week; Colab free T4 (unpublished quota, ~13 min per SD 5 s clip with Wan + lightx2v); HF ZeroGPU 5 min/day free (40 min on $9 PRO); Lightning AI one-time credits (~75 T4 h / ~5 L40S h); Modal $30/month (recurring).

### Cited Findings
- Kaggle: 30 h/week GPU quota (sometimes higher), ~12 h sessions; P100 reportedly retired 15 Sep 2026, now 2x T4 — [Kaggle efficient GPU usage docs](https://www.kaggle.com/docs/efficient-gpu-usage); [fastero Kaggle GPU 2026](https://fastero.com/blog/kaggle-gpu). Linking Colab Pro/Pro+ adds 15/30 GPU h/week (promo) — same source.
- Colab free: T4 quota not published, subject to availability — [axiomi.si Colab vs Kaggle](https://axiomi.si/guides/google-colab-vs-kaggle-gpu). Wan 2.2 (A14B + lightx2v) Colab notebook: 5 s SD clip ~13 min on T4, 4 s 720p ~28 min — [penioj Colab guide](https://penioj.blogspot.com/2025/08/how-to-use-wan22-google-colab-notebooks.html). Wan 2.2 TI2V-5B on Colab T4: ~128 s/it, ~20 min for 10 iterations (user report) — [stable-diffusion-art / willitrunai search results](https://willitrunai.com/video-models/wan-video-2-2-ti2v-5b); T4 estimate 12–25 min per 4 s clip — [computingforgeeks](https://computingforgeeks.com/run-wan-video-generation-locally/).
- HF ZeroGPU: free account 5 min/day GPU (unauthenticated 2 min), PRO ($9/mo) 40 min/day, Enterprise 60; resets 24 h after first use; hardware reportedly RTX Pro 6000 Blackwell; overage $1 per 10 min for paid users — [Spheron free GPU credits 2026](https://www.spheron.network/blog/free-gpu-cloud-credits-2026/); [tensorcore.si](https://tensorcore.si/free-gpu-for-ai/).
- Lightning AI: up to 30 free credits (~80 GPU h claimed; 5 credits granted up front, expire in 12 months); ≈75 h T4, 31 h L4, 10 h A100 40GB, 5 h L40S, 3 h RTX Pro 6000; Studios restart every 4 h — [aifree.dev free GPU cloud](https://aifree.dev/compare/free-gpu-cloud); [Spheron](https://www.spheron.network/blog/free-gpu-cloud-credits-2026/) (sources conflict).
- Modal: $30/month free credits, no rollover — [Spheron](https://www.spheron.network/blog/free-gpu-cloud-credits-2026/).
- Comfy Cloud free tier: 5 GPU runs, no card — [bitesizeai](https://www.bitesizeai.com/comfy-cloud-vs-runpod/).

### Inferences
- Kaggle 30 h/week at ~13 min/clip ≈ ~130 SD clips/week theoretically (T4 has 16 GB, no bf16/FP8 — heavy offload; LTX-2.x / Kandinsky 6 practicality on T4 unverified).
- ZeroGPU 5 min/day ≈ a few distilled clips/day on a fast Blackwell GPU if a public Space for the model exists.
- Modal $30/month: at ~$2–4/h for an L40S/A100-class GPU (unsourced), that is ~8–15 GPU-hours, i.e. hundreds of distilled clips per month — best "free" option if you can write a Python deploy.

### Gaps
- Modal per-second GPU prices could not be fetched (modal.com blocked); Colab free quota undisclosed; no T4 benchmark for LTX-2.x, HunyuanVideo 1.5 or Kandinsky 6.

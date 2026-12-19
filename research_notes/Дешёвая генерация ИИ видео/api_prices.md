# Pay-per-use API prices for AI video generation, normalized to USD per 5-second clip (as of 2026-12-19)

Method note: direct fetches of fal.ai, openai.com, ai.google.dev and artificialanalysis.ai were blocked by this session's network, so pages were read through the Exa search/fetch index (which returned the live pages and their stated "last updated" dates). Every price below is per second of OUTPUT video unless stated; 5 s cost = rate x 5. All prices checked/published between 2026-11-29 and 2026-12-19 unless flagged. Nothing below is older than 3 months except where marked "historical".

IMPORTANT landscape changes vs. what the brief assumed:
- OpenAI Sora 2 / Sora 2 Pro API is SHUT DOWN (2026-09-24). No longer purchasable.
- Veo 3.1 *Preview* models were shut down on the Gemini API (AI Studio) on 2026-10-22; Veo 3.1 / Fast / Lite remain on Google Cloud (Gemini platform / Vertex) and on resellers (fal, WaveSpeed, Atlas Cloud).
- The frontier moved: the Dec-2026 Artificial Analysis leaderboard top is Muse Video 2 (Meta, released 2026-12-16), PixVerse V7, HappyWan (Alibaba), Wan 3.0, MiniMax H3, Seedance 2.5, Kling 4.0. Wan 2.2/2.5, LTX-2, Seedance 1.x, Hailuo 02/2.3, Kling 2.x are now legacy/bottom-tier.

---

## 1. Aggregator prices (fal, Replicate, WaveSpeed, Runware, Atlas Cloud, Kie.ai, Segmind, OpenRouter, etc.)

### Takeaway
On aggregators, a decent 5-second 720p clip with audio now costs roughly $0.15-$0.50. Muse Video 2 (#1 on Artificial Analysis) is $0.04/s on fal until 2027-01-01, so a 5 s clip is $0.20. The cheapest models anywhere (Grok Imagine 1.5 Lite, LTX-2.3 Fast, Veo 3.1 Lite silent) are about $0.15 per 5 s, but they rank much lower on quality.

### Cited Findings

**Price table: USD per 5 s at 720p (unless noted). "A" = audio included or stated, "S" = silent, "?" = audio not stated**

| Model | Provider | $/s | **5 s cost** | Notes / date | Source |
|---|---|---|---|---|---|
| Muse Video 2 (Meta), 720p only, A | fal.ai | $0.04 promo (list $0.08) | **$0.20** promo / $0.40 list | 50% off until midnight PT 2027-01-01; text/image/reference-to-video | [fal Muse Video 2](https://fal.ai/muse-video-2) |
| Muse Video 2, A | OpenRouter (provider: Meta) | $0.08 | $0.40 | released 2026-12-16; ~50 s end-to-end latency | [OpenRouter](https://openrouter.ai/meta/muse-video-2) |
| Grok Imagine Video 1.5 Lite, ? | Atlas Cloud / Runway API | $0.03 | $0.15 | lowest verified 720p price, 2026-12-16 | [json2video](https://json2video.com/video-models/) |
| Veo 3.1 Lite | fal.ai | $0.03 S / $0.05 A | $0.15 S / $0.25 A | 2026-12-01 | [InferenceHub](https://inferencehub.org/blog/cheapest-video-generation-api-2026) |
| Veo 3.1 Lite, ? | WaveSpeed / Atlas Cloud | $0.05 | $0.25 | max 8 s; 2026-12-16 | [json2video](https://json2video.com/video-models/) |
| LTX-2.5 Fast | Replicate | $0.03 | $0.15 | lowest tracked, 2026-12-01 | [InferenceHub](https://inferencehub.org/blog/cheapest-video-generation-api-2026) |
| LTX-2.5 Fast, ? | Kie.ai / Atlas | $0.054 / $0.099 | $0.27 / $0.50 | 2026-12-10 | [json2video](https://json2video.com/video-models/) |
| PixVerse V6 | Kie.ai | $0.036 S / $0.048 A | $0.18 / $0.24 | 2026-12-10 | [json2video](https://json2video.com/video-models/) |
| PixVerse V6 | WaveSpeed / Atlas | $0.045 S / $0.06 A | $0.225 / $0.30 | Replicate is 2x ($0.09/$0.12) | [json2video](https://json2video.com/video-models/) |
| PixVerse V7 (AA #2 T2V), ? | Kie.ai / Runway API | $0.071 | $0.355 | WaveSpeed $0.08 ($0.40) | [json2video](https://json2video.com/video-models/) |
| MiniMax H3 (768p) | KIE | $0.04 | $0.20 | lowest tracked | [InferenceHub](https://inferencehub.org/blog/cheapest-video-generation-api-2026) |
| MiniMax H3 (768p) | fal.ai | $0.06 | $0.30 | | [InferenceHub](https://inferencehub.org/blog/cheapest-video-generation-api-2026) |
| Gemini Omni Flash 1.2, ? | Kie.ai / Atlas / WaveSpeed / Replicate | $0.045 / $0.0596 / $0.07 / $0.105 | $0.225 / $0.30 / $0.35 / $0.525 | 2026-12-10/13 | [json2video](https://json2video.com/video-models/) |
| Wan 3.0, ? | Kie.ai / Atlas | $0.08 | $0.40 | | [json2video](https://json2video.com/video-models/) |
| Wan 3.0 | Replicate / fal / WaveSpeed / OpenRouter | $0.07-$0.10 | $0.35-$0.50 | WaveSpeed promo $0.09 | [InferenceHub](https://inferencehub.org/blog/cheapest-video-generation-api-2026); [KreatorFlow](https://kreatorflow.ai/ai-video-api-pricing) |
| Wan 3.0, 480p / 1080p | fal | $0.05 / $0.20 | $0.25 / $1.00 | | [VideoRouter index](https://videorouter.sh/pricing-index) |
| HappyWan (AA #3 T2V, #1 I2V), ? | Atlas / WaveSpeed / Kie / Runway | $0.09 / $0.095 promo / $0.10 / $0.10 | $0.45-$0.50 | 2026-12-16 | [json2video](https://json2video.com/video-models/) |
| Wan 2.6 / Wan 2.7, ? | Atlas / Kie / WaveSpeed | $0.07-$0.10 | $0.35-$0.50 | legacy | [json2video](https://json2video.com/video-models/) |
| Veo 3.1 Fast | WaveSpeed | $0.08 S / $0.10 A | $0.40 / $0.50 | | [json2video](https://json2video.com/video-models/) |
| Veo 3.1 Fast | Atlas | $0.08 S / $0.096 A | $0.40 / $0.48 | | [json2video](https://json2video.com/video-models/) |
| Veo 3.1 Fast | fal | $0.10 S / $0.15 A | $0.50 / $0.75 | | [InferenceHub](https://inferencehub.org/blog/cheapest-video-generation-api-2026) |
| Vidu Q4 | fal (audio incl.) / Kie / WaveSpeed | $0.095 / $0.076 / $0.08 | $0.475 / $0.38 / $0.40 | | [InferenceHub](https://inferencehub.org/blog/cheapest-video-generation-api-2026); [json2video](https://json2video.com/video-models/) |
| Kling 4.0 Flash, ? | Kie / Atlas / Replicate | $0.085 / $0.0857 / $0.094 | $0.43-$0.47 | | [json2video](https://json2video.com/video-models/) |
| Kling 4.0, ? | Atlas / WaveSpeed promo / Replicate / Runware | $0.118 / $0.141 / $0.157 / $0.157 | $0.59-$0.79 | | [json2video](https://json2video.com/video-models/); [bookmarksfor.dev](https://bookmarksfor.dev/ai/image-and-video-generation-apis-compared) |
| Luma Ray 3.2, ? | Replicate | $0.06 for 5 s clips | $0.30 | WaveSpeed $0.20/s ($1.00) | [json2video](https://json2video.com/video-models/) |
| Hailuo 2.3 (768p), legacy | Replicate / WaveSpeed | $0.0467-$0.056 | ~$0.28 | per-clip pricing (6 s or 10 s) | [json2video](https://json2video.com/video-models/) |
| Seedance 2.0 Mini, ? | Kie / WaveSpeed promo / Runway | $0.041 / $0.096 / $0.15 | $0.205 / $0.48 / $0.75 | | [json2video](https://json2video.com/video-models/) |
| Seedance 2.0 Fast | Kie / Replicate | $0.124 / $0.15 | $0.62 / $0.75 | | [json2video](https://json2video.com/video-models/) |
| Seedance 2.0 | Runware / Segmind / Replicate / WaveSpeed / fal | $0.159 / $0.159 / $0.18 / $0.24 / $0.303 | $0.80-$1.52 | | [KreatorFlow](https://kreatorflow.ai/ai-video-api-pricing) |
| Seedance 2.5, A | Replicate / Runware | $0.2312 / $0.2331 | ~$1.16 | 480p: $0.1028/s = $0.51 per 5 s | [ClipCost](https://clipcosts.com/api-pricing.html); [dev.to AIVideoWatch](https://dev.to/watchingyourback1/cheapest-seedance-25-api-in-dec-2026-33-platforms-benchmarked-480p-vs-720p-per-second-rates-43ij) |
| Seedance 2.5, A | WaveSpeed (promo) / fal (token-billed) | $0.324 / $0.473 | $1.62 / $2.37 | 2026-12-14 | [ClipCost](https://clipcosts.com/api-pricing.html) |
| Seedance 2.6 Flash, A | Replicate / WaveSpeed / Segmind | $0.1015 / $0.152 / $0.168 | $0.51 / $0.76 / $0.84 | 2026-12-18 | [dev.to AIVideoWatch 2.6](https://dev.to/watchingyourback1/cheapest-seedance-26-26-flash-api-in-dec-2026-elyum-vs-byteplus-vs-replicate-vs-pika-vs-falai-501m) |
| Seedance 2.6, A | Replicate / Runware / fal | $0.253 / $0.255 / $0.488 | $1.27 / $1.28 / $2.44 | | same |
| Veo 3.1 (standard) | fal / WaveSpeed | $0.20 S / $0.40 A | $1.00 / $2.00 | | [InferenceHub](https://inferencehub.org/blog/cheapest-video-generation-api-2026) |

1080p examples (per 5 s): Wan 3.0 on fal $1.00 ([VideoRouter](https://videorouter.sh/pricing-index)); Veo 3.1 Lite $0.40 with audio, which is Google's official price ([Google Cloud](https://cloud.google.com/model-garden/pricing)); LTX-2.5 Fast $0.65 ([LTX](https://docs.ltx.io/pricing)); MiniMax H3-Max-Turbo via fal $0.40 ([MiniMax](https://platform.minimax.io/docs/pricing/overview)); Seedance 2.6 Flash $1.02 on Replicate.

- Pricing traps: Seedance on fal is billed in video tokens, not seconds; audio can double the price (Veo 3.1 goes from $0.20 to $0.40/s); KIE, Muapi and Poyo often price per clip. — [InferenceHub](https://inferencehub.org/blog/cheapest-video-generation-api-2026)
- One tracker lists "Seedance 2.0 Mini on fal at $0.007/s ($0.056 per 8 s clip)". — [aiselect.online](https://aiselect.online/pricing/ai-video-api). **Unverified outlier:** it is about 6x below every other Seedance 2.0 Mini price found (official BytePlus is $0.076/s, per [json2video](https://json2video.com/video-models/)). Treat it as a likely 480p, promo or data error.
- Cheapest resellers (Kie.ai, PopNow, EggAPI) often undercut official prices by half. Trade-offs: prepaid balances, fewer guarantees, and repricing without notice. — [InferenceHub](https://inferencehub.org/blog/cheapest-video-generation-api-2026)

### Inferences
- **Best value overall right now: Muse Video 2 on fal at $0.20 per 5 s** (720p, with audio, #1 by ELO in both T2V and I2V). This holds only until 2027-01-01. After that it is $0.40 per 5 s, which is still top value.
- **Cheapest that still ranks near the top:** MiniMax H3 768p via KIE ($0.20 per 5 s, AA ELO 1161) and PixVerse V7 via Kie.ai ($0.355 per 5 s, ELO 1209).
- **Absolute cheapest for drafts:** Grok Imagine 1.5 Lite, LTX-2.3/2.5 Fast or Veo 3.1 Lite silent, at about $0.15 per 5 s, but ELO is low (826-987).
- Seedance 2.5/2.6 and Veo 3.1 standard cost 3-10x more per 5 s, and Veo 3.1 now ranks below the 2026-H2 models.

### Gaps
- Could not confirm Together AI, DeepInfra, Novita or SiliconFlow video prices: they did not appear in any Dec-2026 tracker I found. They may not carry the current top video models.
- Runware's and Segmind's own pages could not be fetched directly. Their numbers come from third-party trackers (KreatorFlow, AIVideoWatch).
- Many json2video rows say "audio not stated".

---

## 2. First-party API prices

### Takeaway
The cheapest first-party options for 5 s at 720-768p are MiniMax H3-Lite ($0.20), Veo 3.1 Lite on Google Cloud ($0.25 with audio), LTX-2.3 Fast ($0.15) and Muse Video 2 from Meta ($0.40). Wan 3.0/HappyWan from Alibaba costs about $0.41-$0.50. Sora 2 is gone.

### Cited Findings

| Vendor / model | 480p | 720p (768p for MiniMax) | 1080p | Audio | 5 s @720p | Source (date) |
|---|---|---|---|---|---|---|
| **Google Veo 3.1 Lite** (Google Cloud / Gemini platform) | — | $0.05 A / $0.03 S | $0.08 A / $0.05 S | optional | **$0.25 A / $0.15 S** | [Google Cloud pricing](https://cloud.google.com/model-garden/pricing) |
| Veo 3.1 Fast | — | $0.10 A / $0.08 S | $0.12 A / $0.10 S | optional | $0.50 / $0.40 | same |
| Veo 3.1 | — | $0.40 A / $0.20 S | same | optional | $2.00 / $1.00 | same |
| Gemini Omni Flash 1.2 (Gemini API) | — | $0.07, audio incl. | — | yes | $0.35 | [json2video](https://json2video.com/video-models/) (checked 2026-11-29) |
| Gemini Omni Flash 1.1 (Gemini API) | — | ~$0.10 (token-billed: 5,792 tokens/s at $17.50/M) | — | yes | ~$0.50 | [Gemini API pricing](https://ai.google.dev/gemini-api/docs/pricing?authuser=1) (updated 2026-10-27) |
| **OpenAI Sora 2 / 2 Pro** | — | was $0.10 (Sora 2) / $0.30 (Pro) | Pro $0.70 | — | **N/A, shut down 2026-09-24** | [Drizzle](https://www.drizzle.gg/models/sora-2-pricing); [Tokenify](https://www.tokenify.dev/learn/sora-api-alternatives-2026/) |
| **Meta Muse Video 2** (api.meta.ai) | — | $0.08 (720p only) | — | yes | $0.40 | [Meta dev](https://dev.meta.ai/models/muse-video); [Meta blog 2026-12-16](https://research.meta.ai/blog/muse-video2-and-image2) |
| **MiniMax H3** | (via RunningHub $0.038) | $0.08 | 2K $0.13 | yes | $0.40 | [MiniMax pricing](https://platform.minimax.io/docs/pricing/overview) |
| MiniMax H3-Highspeed | $0.04 | $0.06 | — | yes | $0.30 | same |
| **MiniMax H3-Lite** | $0.025 | $0.04 | — | yes | **$0.20** (480p: $0.125) | same |
| MiniMax H3-NC (Nunchux, extended) | $0.022 | $0.03 | — | yes | $0.15 | same |
| MiniMax H3-Max-Turbo (fal-served) | $0.025 | $0.04 | $0.08 | yes | $0.20 | same |
| **Kling 4.0** (official, 1 unit ≈ $0.157 in the $500 pack; ~$0.149-0.154 with pack discounts) | — | 1.0 unit ≈ $0.157 | 1.5 units ≈ $0.235 | — | ~$0.79 | [Kling dev pricing](https://kling.ai/dev/pricing); [Kling docs](https://kling.ai/document-api/pricing/base/video); [nanoai.run](https://nanoai.run/kling-4-0) |
| Kling 4.0 Flash | — | 0.6 units ≈ $0.094 | — | — | ~$0.47 | same |
| Kling 3.0 | — | 0.6 S / 0.9 A units (≈$0.094 / $0.141) | 0.8 / 1.2 units | optional | ~$0.47 / $0.71 | same |
| **ByteDance BytePlus ModelArk** Seedance 2.0 Mini / 2.0 Fast / 2.0 / 2.5 Flash | — | $0.076 / $0.12 / $0.152 / $0.152 | — | ? | $0.38 / $0.60 / $0.76 / $0.76 | [json2video](https://json2video.com/video-models/) |
| BytePlus Seedance 2.5 | $0.103 | $0.231 | — | yes | $1.16 | [dev.to AIVideoWatch](https://dev.to/watchingyourback1/cheapest-seedance-25-api-in-dec-2026-33-platforms-benchmarked-480p-vs-720p-per-second-rates-43ij) |
| BytePlus Seedance 2.6 Flash / 2.6 | — | $0.1015 / $0.253 | $0.204 / $0.622 | yes | $0.51 / $1.27 | [dev.to AIVideoWatch 2.6](https://dev.to/watchingyourback1/cheapest-seedance-26-26-flash-api-in-dec-2026-elyum-vs-byteplus-vs-replicate-vs-pika-vs-falai-501m) |
| **Alibaba Model Studio Wan 3.0** (Global scope / International Singapore) | $0.0413 / $0.05 | $0.0825 / $0.10 | $0.165 / $0.20 | yes, same price | $0.41 / $0.50 | [Alibaba wan3.0-video](https://www.alibabacloud.com/help/en/model-studio/wan3-0-video) (updated 2026-12-15) |
| Alibaba **HappyWan** (Global / International) | $0.0413 / $0.05 | $0.0825 / $0.10 | $0.165 / $0.20 | audio on or off, same price | $0.41 / $0.50 | [Alibaba happywan](https://www.alibabacloud.com/help/en/model-studio/happywan) (2026-12-17); [Alibaba blog](https://www.alibabacloud.com/blog/from-brief-to-final-cut-happywan-is-now-available_603885) |
| HappyWan-Prime (fast), International output | $0.068 | $0.14 | $0.28 | | $0.70 | same blog |
| **Lightricks LTX-2.3 Fast / Pro** | — | $0.03 / $0.04 | $0.06 / $0.08 | — | $0.15 / $0.20 | [LTX docs pricing](https://docs.ltx.io/pricing) |
| LTX-2.5 Fast / Pro | — | $0.09 / $0.12 | $0.13 / $0.17 | audio included | $0.45 / $0.60 | same; [LTX blog](https://ltx.io/blog/best-video-generation-apis) |
| Runway Gen-4.5 | — | $0.12 | — | — | $0.60 | [InferenceHub](https://inferencehub.org/blog/cheapest-video-generation-api-2026) |
| xAI Grok Imagine Video | — | $0.05 base | — | — | $0.25 | same |

- Veo 3.1 Preview on the Gemini API (`veo-3.1-*-generate-preview`) was shut down on 2026-10-22. Google says to migrate to Gemini Omni Flash or to the GA models on the Gemini Enterprise Agent Platform. — [Google AI Studio video docs](https://aistudio.google.com/docs/video)
- **Conflict:** gptx.io says it checked Veo 3.1 Lite/Fast/Standard prices "on Google's official Gemini API" pricing page on 2026-12-07. — [gptx](https://gptx.io/pricing/veo-3/). Google's docs say the Gemini API preview is shut down, so these prices now apply to Google Cloud.
- Veo GA models (`veo-3.1-generate-001`, `veo-3.1-fast-generate-001`) list "Pay-as-you-go: Not supported; Fixed quota / Provisioned Throughput: Supported" on the Gemini platform model page (updated 2026-12-18). — [Google Cloud docs](https://docs.cloud.google.com/gemini/platform/models/veo/3-1-generate). In practice, pay-per-use Veo is easiest through resellers (fal, WaveSpeed, Atlas).
- Veo clip lengths are fixed at 4, 6 or 8 s; 1080p needs 8 s, so a 1080p Veo "5 s clip" is billed as 8 s. — [Gemini API video docs](https://ai.google.dev/gemini-api/docs/video?authuser=0)
- Hailuo 2.3 (legacy MiniMax) is priced per clip: $0.28 per 768p 6 s, $0.56 per 10 s. Hailuo 2.3 Fast is $0.19 per 6 s. — [ClipCost](https://clipcosts.com/api-pricing.html)

### Inferences
- The cheapest first-party 5 s clip with audio that is in the top ~10 on quality is MiniMax H3 at $0.40 (768p). H3-Lite is $0.20, but it is not separately ranked on AA.
- Kling API requires prepaid packs ($500+ for the standard packs; a $9.80 trial pack exists per GenMagic below), so it is not ideal for small budgets.

### Gaps
- Could not confirm whether Gemini Omni Flash 1.2's $0.07/s is the current official Gemini API rate. The Google pricing page fetch was truncated before the video section.
- Kling units are converted at the $500-pack price (~$0.154-0.157). Trial-pack unit price not confirmed.

---

## 3. Cheapest at acceptable (720p) quality + free signup credits

### Takeaway
Cheapest good 5 s clip: **Muse Video 2 on fal, $0.20 until 2027-01-01** (then $0.40 on fal, Meta or OpenRouter). Runners-up: MiniMax H3 768p ($0.20 on KIE, $0.40 official) and PixVerse V7 on Kie.ai ($0.355). Free credits are small: Alibaba's 30 free seconds of Wan 3.0 (Singapore) is the most useful, and WaveSpeed gives $1.

### Cited Findings
- Alibaba: new Model Studio/QwenCloud users get **30 s of Wan 3.0 free** (Singapore region, 90 days), about six 5-second clips with sound. Free quotas for Wan 2.6/2.7/Prime were removed for new users on 2026-10-29. — [GenMagic](https://genmagic.co/blog/free-ai-video-image-api-credits)
- WaveSpeed: **$1 free** for eligible new accounts, no card, credits never expire. — [aivideoapis.com](https://aivideoapis.com/providers/wavespeed/); [SeedRouter](https://seedrouter.ai/blog/fal-ai-alternatives)
- Runware: **$2 free** with a business-email signup; Startup Program up to $1,000. — [bookmarksfor.dev](https://bookmarksfor.dev/ai/image-and-video-generation-apis-compared); [aifree.dev](https://aifree.dev/learn/free-video-generation-api)
- Atlas Cloud: "$1 free credit" after adding a payment method (its llms.txt says $5). — [aivideoapis.com Atlas](https://aivideoapis.com/ko/providers/atlascloud/)
- Kie.ai: 80 credits (~$0.40). GenMagic: $0.50. — [GenMagic](https://genmagic.co/blog/free-ai-video-image-api-credits)
- Replicate: "Try for Free" collection with free runs of `minimax/video-01` (old model; count not published). — [aifree.dev](https://aifree.dev/learn/free-video-generation-api)
- fal: no fixed signup credit; startup program $1k-$5k for EU/Asia teams with traction. fal's generator page offers free MiniMax H3 Max runs (web, not API). — [SeedRouter](https://seedrouter.ai/blog/fal-ai-alternatives); [Perq](https://perq.sh/blog/ai-image-video-pack-explained); [aifree.dev](https://aifree.dev/learn/free-video-generation-api)
- No free video credit on: Google Gemini API, BytePlus (Seedance needs $30 balance to activate), Kling (cheapest start: $9.80 trial pack), OpenRouter. The Google Cloud $300 new-customer credit may or may not cover Veo. — [GenMagic](https://genmagic.co/blog/free-ai-video-image-api-credits)
- Agnes AI: `agnes-video-2.5-flash` free at about 1 request a minute (limited-time promo). — [aifree.dev](https://aifree.dev/learn/free-video-generation-api)
- Expect about 3 generations per usable clip with text prompts. Image-to-video from an approved still needs fewer retries. — [InferenceHub](https://inferencehub.org/blog/cheapest-video-generation-api-2026)

### Inferences
- Effective cost per usable 5 s clip at 3 tries: Muse Video 2 on fal ~$0.60 (promo), MiniMax H3 via KIE ~$0.60, Veo 3.1 Lite with audio ~$0.75, Seedance 2.5 ~$3.50.
- Generate at 720p and upscale rather than generating at 1080p. Turn native audio off if you will add your own voiceover (saves 30-50% on Veo, Kling and PixVerse).

### Gaps
- Free-credit amounts change often. The fal and Replicate amounts are unpublished.

---

## 4. Quality (Artificial Analysis Video Arena ELO) x price = value

### Takeaway
On a quality-per-dollar basis, Muse Video 2 dominates: it has the highest ELO and is among the cheapest. HeyGen Video 1, Pika H3 Flex, MiniMax H3 and MAGI-2 are also strong value. Veo 3.1 (all tiers), LTX and Seedance 2.5 are poor value now.

### Cited Findings
AA-Video-T2V v2.1 leaderboard (with audio; Kling 3.0 1080p Pro anchored at 1000). The AA "Pricing" column is per minute, so 5 s = AA $/min ÷ 12. — [AA T2V](https://artificialanalysis.ai/video/leaderboard/text-to-video); [AA I2V](https://artificialanalysis.ai/video/leaderboard/image-to-video)

| Model | T2V ELO (rank) | I2V ELO (rank) | AA $/min | 5 s at AA price | Cheapest 5 s found | ELO points above 1000 per $ (5 s, cheapest) |
|---|---|---|---|---|---|---|
| Muse Video 2 (720p) | 1260 (#1) | 1185 (#3) | $4.80 | $0.40 | $0.20 (fal promo) | 1300 |
| PixVerse V7 | 1209 (#2) | 1186 (#2) | $8.45 | $0.70 | $0.355 (Kie) | 589 |
| HappyWan | 1197 (#3) | 1186 (#1) | $12.00 | $1.00 | $0.41 (Alibaba Global) / $0.45 (Atlas) | 480 |
| Agnes Video 3.0 Preview | 1174 (#4) | — | $4.80 | $0.40 | — | 435 |
| Wan 3.0 | 1169 (#6) | 1107 (#20) | $12.00 | $1.00 | $0.35 (Replicate) | 483 |
| MiniMax H3 (768p) | 1161 (#7) | 1133 (#11) | $4.80 | $0.40 | $0.20 (KIE) | 805 |
| Seedance 2.5 | 1151 (#9) | 1158 (#4) | $34.12 | $2.84 | $1.16 (BytePlus/Replicate) | 130 |
| MAGI-2 | 1149 (#11) | 1156 (#5) | $4.80 | $0.40 | — | 373 |
| Gemini Omni Flash 1.2 | 1148 (#13) | 1083 (#23) | $6.26 | $0.52 | $0.225 (Kie) | 658 |
| HeyGen Video 1 | 1146 (#14) | 1127 (#12) | $2.40 | $0.20 | — | 730 |
| Kling 4.0 | 1143 (#15) | 1137 (#10) | $12.60 | $1.05 | $0.59 (Atlas) | 242 |
| Pika H3 Flex | 1119 (#21) | 1112 (#19) | $2.10 | $0.175 | — | 680 |
| Seedance 2.5 Flash (720p) | 1117 (#22) | 1126 (#13) | $9.00 | $0.75 | $0.76 (BytePlus) | 156 |
| Grok Imagine Video 1.5 Lite | 987 (#33) | 991 (#35) | $8.40 | $0.70 | $0.15 (Atlas) | <0 |
| Veo 3.1 | 962 (#35) | 950 (#37) | $24.00 | $2.00 | $1.00 silent | <0 |
| Veo 3.1 Fast | 950 (#36) | 928 (#40) | $7.20 | $0.60 | $0.40 | <0 |
| Veo 3.1 Lite | 949 (#37) | 932 (#38) | $4.80 | $0.40 | $0.15 silent / $0.25 audio | <0 |
| LTX-2.5 Fast / Pro | 932 / 931 | 913 / 914 | $7.80 / $10.20 | $0.65 / $0.85 | $0.15 (Replicate) | <0 |
| Vidu Q3 Turbo | 900 | 895 | $3.90 | $0.325 | — | <0 |
| LTX-2.3 Fast | 826 (#43) | 828 (#46) | $3.60 | $0.30 | $0.15 (LTX official) | <0 |

- The LLMBoard mirror (updated 2026-12-19) shows slightly different numbers: Muse Video 2 at 1248 T2V / 1184 I2V, plus a new "Kung Fu Santa Preview" at 1196 T2V / 1175 I2V. — [LLMBoard T2V](https://www.llmboard.ai/benchmarks/aa-text-to-video-738); [LLMBoard I2V](https://www.llmboard.ai/benchmarks/aa-image-to-video-712). The rankings shift daily; the top 3 is the same.
- A separate blind leaderboard (Higgsfield, 2026-11-24) ranked Seedance 2.5 first, then MAGI-2. Higgsfield sells these models, so this ranking may be biased. — [InferenceHub](https://inferencehub.org/blog/cheapest-video-generation-api-2026)

### Inferences
- The value column (ELO points above 1000 per dollar for 5 s) is my own arithmetic, not an AA metric. It uses the cheapest verified 720p/768p price and mixes audio/silent and promo/list prices, so it is indicative only.
- Ranking for "decent clip as cheaply as possible": (1) Muse Video 2 on fal while the promo lasts, (2) MiniMax H3 768p (KIE $0.20 / official $0.40), (3) HeyGen Video 1 or Pika H3 Flex (~$0.18-0.20 at AA prices; provider not verified), (4) PixVerse V7 on Kie ($0.355), (5) HappyWan/Wan 3.0 on Alibaba Global ($0.41).

### Gaps
- No direct provider page was verified for HeyGen Video 1, Pika H3 Flex, Agnes Video 3.0 or MAGI-2. Their prices are only AA's per-minute figure. MAGI-2 is reported as 1080p-only at $0.078/s on EggAPI, and "contact sales" on Higgsfield ([InferenceHub](https://inferencehub.org/blog/cheapest-video-generation-api-2026)).
- AA's main arena page could not be fetched; the numbers come from AA's leaderboard sub-pages via Exa.

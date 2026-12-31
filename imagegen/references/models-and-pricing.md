# Models and pricing

Verified against APIMART documentation and public endpoints on 2026-09-12. Query again for current prices.

| Runnable model | Use | Images/request |
| --- | --- | --- |
| `gpt-image-2.5-flare` | Default; routine generation and editing | 1–4 |
| `gpt-image-2.5-sunburst` | Precision editing | 1–4 |
| `gpt-image-2.6-flare` | GPT Image 2.6; 2.5 parameters plus masks | 1–4 |
| `gpt-image-2.6-sunburst` | GPT Image 2.6; 2.5 parameters plus masks | 1–4 |
| `gemini-nano-banana-3` | Extreme ratios, up to 8K, Google search | 1–4 (1 for 8K or search) |
| `gpt-image-2` | Legacy minimal parameter profile | 1 |
| `gpt-image-2-official` | Legacy quality controls and masks | 1–4 |
| `gemini-3.1-flash-image-preview` | Google search/image grounding | 1–4 |

The two 2.5 models accept the same parameter contract. Use low, medium, high, xhigh, max or auto quality; the CLI defaults to medium to avoid auto reserving the maximum quality budget. 2.5 supports all 15 documented aspect ratios at 1K/2K/4K, plus exact dimensions validated locally. The size tier is not a promise that every side is that many pixels: square 4K maps to 2880×2880. Exact dimensions ignore the resolution field. For edits, omitting size lets the service infer dimensions from references.

The two 2.6 models take the same still-image parameters as 2.5 in this CLI, including the medium quality default, and also accept a PNG alpha mask (`--mask`, transparent areas are edited) with at least one `--image`. GIF, SVG, markup and `complexity` are not exposed.

`gemini-nano-banana-3` supports generation and reference editing with `auto` or 1:1, 1:4, 1:8, 2:3, 3:2, 3:4, 4:1, 4:3, 4:5, 5:4, 8:1, 9:16, 16:9, 21:9; exact pixel sizes are rejected. Resolution is 1k, 2k, 4k or 8k (8k needs n=1 and cannot be a saved default). Up to 14 references (service limits: 20 MB each, 64 MB total). Output is png (CLI default) or jpeg; transparency requires png. Quality, compression, moderation and masks are not supported. `--google-search` requires n=1; `--google-image-search` also requires `--google-search`. Upscaling, layer decomposition and SVG are not exposed.

Local reference files must be PNG/JPEG/WebP/GIF, at most 20 MiB each. They upload using `POST /v1/uploads/images`; generation receives URL strings, never Base64. Upload URLs are public and temporary (72 hours according to the upload documentation).

## Commands

```text
imagegen models
imagegen models --live --json
imagegen models --prices
imagegen prices --model gpt-image-2.5-flare --json
imagegen config set model gpt-image-2.5-sunburst
```

`models` is offline and lists bundled runnable profiles. `--live` calls the authenticated `GET /v1/models?expand=parameters&category=image`; account restrictions affect its results. New or unadapted models are marked `discovery only` and include the server parameter contract in JSON. A catalog entry does not imply the CLI can safely submit to it; adding a runnable profile requires verified parameters and tests. `gpt-image-2.5-ext` is a separate APIMART route, not an alias for either official 2.5 profile.

`prices` calls the public `GET /api/pricing/model?model=...` without Authorization. For token models it returns `data.pricing`, including `effective_rates` and units. Use those effective rates directly; do not apply the discount again. Missing rates mean unknown or inapplicable, never zero. The public default group quote can differ from account billing.

For older per-image contracts, JSON preserves the legacy quote with an explicit **payable rate unverified** status. Do not compare those raw numbers as verified account prices. Check the APIMART pricing page/account before choosing on that basis.

The public 2.5 quote observed on 2026-09-12 was USD per million tokens: text input 4, cached text input 1, image input 6.4, cached image input 1.6, image output 24. This is a dated example, not a baked-in tariff. Total cost also depends on actual input/output tokens, quality, dimensions, reference images and count. The CLI returns task-reported `cost` and `usage` when available; it does not invent a per-image total. Check actual balance and spend with `imagegen balance`, `imagegen usage` and `imagegen logs` ([cli.md](cli.md#account-balance-usage-and-logs)); `auth check` does not verify balance.

## Authoritative references

- [GPT Image 2.5 request contract](https://docs.apimart.ai/en/api-reference/images/gpt-image-2.5/generation)
- [GPT Image 2.6 request contract](https://docs.apimart.ai/en/api-reference/images/gpt-image-2.6/generation)
- [Nano Banana 3 request contract](https://docs.apimart.ai/en/api-reference/images/gemini-nano-banana-3/generation)
- [Model metadata API](https://docs.apimart.ai/en/api-reference/texts/models/list)
- [Public pricing contract](https://docs.apimart.ai/en/api-reference/texts/qwen3.8-max/pricing) — generic TokenPricingV2 contract despite the URL name
- [Image uploads](https://docs.apimart.ai/en/api-reference/uploads/images)
- [APIMART pricing](https://apimart.ai/pricing)

---
translations:
  zh-CN: README.zh-CN.md
---
# fal.ai

**English** | [简体中文](README.zh-CN.md)

Runs [fal.ai](https://fal.ai/) model endpoints through fal's [queue API](https://fal.ai/docs/documentation/model-apis/inference/queue). A curated set of current image and video models answers the OpenAI Images and Videos APIs. Other fal endpoints run through the plugin's own fal route, using ten placeholder models that the channel maps to the endpoints you choose.

## Channel setup

- Install the plugin, then add a channel of the Task Plugin type and bind it to `byaiden_fal`.
- The key is a fal API key from the [fal dashboard](https://fal.ai/dashboard/keys). The plugin sends it as `Authorization: Key YOUR_FAL_KEY`.
- Leave the API address empty to use `https://queue.fal.run`. Its backup host `https://queue.falrun.com`, or a proxy in front of the queue, also works; do not use the synchronous `https://fal.run` host.
- Add the models you offer to the channel. Model names are fal endpoint ids, such as `fal-ai/flux/dev`; the full list is below.
- To offer any other fal endpoint, add one of the placeholder models `fal-endpoint-1` to `fal-endpoint-10` and map it to the endpoint id in the channel's model mapping, for example `{"fal-endpoint-1": "fal-ai/recraft/v3/text-to-image"}`. Clients then call `fal-endpoint-1`. The gateway serves only the models the plugin declares, so an endpoint id that is neither curated nor behind a placeholder is refused, and channel aliases of a placeholder get no usage fields to price.

## Models and endpoints

| Endpoint | What it does | Models |
| --- | --- | --- |
| `POST /fal/requests` | fal's queue: `{"model", "input", "priority"?, "start_timeout"?}`; `input` is the fal endpoint's own input | every declared model |
| `GET /fal/requests/{request_id}` | Status and result in fal's shape | every declared model |
| `POST /v1/images/generations` | OpenAI Images API: `prompt`, `n`, `size`, `output_format`, plus fal's own fields such as `image_size`, `aspect_ratio`, `resolution`, `seed` | curated image models |
| `POST /v1/images/edits` | OpenAI image edits; every `image` goes to `image_urls` | the curated `.../edit` image models, `kling/v4/image-to-image` and the FLUX 3.1 `.../edit-image` models |
| `POST /v1/videos` | OpenAI video API: `prompt`, `seconds`, `size`, `input_reference`, plus fal's own fields such as `resolution`, `aspect_ratio`, `generate_audio` | curated video models |

Curated image models: `fal-ai/flux/dev`, `fal-ai/flux/schnell`, `fal-ai/flux-2-pro`, `fal-ai/flux-2-pro/edit`, `fal-ai/nano-banana-pro`, `fal-ai/nano-banana-pro/edit`, `fal-ai/bytedance/seedream/v4.5/text-to-image`, `fal-ai/bytedance/seedream/v4.5/edit`, `bytedance/seedream/v5/pro/text-to-image`, `bytedance/seedream/v5/pro/edit`, `kling/v4/text-to-image`, `kling/v4/image-to-image`, `kling/v4/long-image`, `blackforestlabs/flux-3.1/text-to-image`, `blackforestlabs/flux-3.1/edit-image`, `blackforestlabs/flux-3.1/fast/text-to-image`, `blackforestlabs/flux-3.1/fast/edit-image`.

Curated video models, each as text to video and image to video: `fal-ai/kling-video/v3/pro/...`, `kling/v4/...`, `alibaba/wan-3.0/...`, `minimax/h3/...`, `google/gemini-omni-flash/v1.2/...`, `xai/grok-imagine-video/v1.5/...` (`text-to-video` and `image-to-video`), and `fal-ai/veo3.1` with `fal-ai/veo3.1/image-to-video`.

The fal routes also work under the plugin's prefix, as `/byaiden_fal/fal/requests`. Clients poll `GET /fal/requests/{request_id}`: `status` is `IN_QUEUE`, `IN_PROGRESS` or `COMPLETED`; a finished request carries the model output in `response`, with every fal media URL replaced by the gateway's download address, and a failed one carries `error`. For a task from `POST /v1/videos`, clients poll `GET /v1/videos/{task_id}` and download the file from `GET /v1/videos/{task_id}/content`. The OpenAI Images endpoints wait for the images and answer with their URLs, or with base64 data when the request sets `response_format: "b64_json"`.

On curated models the plugin checks the input against the model's documented fields and sends the price-setting fields (`num_images`, `image_size` or `resolution`, `duration`, the audio switch) explicitly, so the reserved charge matches what fal renders. Placeholder endpoints pass `input` to fal as it is.

## Billing

Each model has its own usage fields; save a task expression per model. Prices are USD, and the gateway charges USD x 500000 quota before group ratios.

- Image models report `images` (output images), `megapixels` (each image rounded up to whole megapixels of 1024 x 1024 pixels, then summed), `input_images`, `extra_input_images` (the input images after the first, counted once per output image: fal charges every output image of a Seedream 5.0 Pro edit for each additional input image), `large_output` (Nano Banana Pro at `4K`, Seedream 5.0 Pro above 1536 x 1536), `web_search` and `units`.
- Kling Image V4 models (`kling/v4/...` images) report `images` (output images), `resolution` (`2K`, `4K`, `8K`; the long image `1K` or `2K`), `input_images` (reference images plus elements on image to image; style, subject or product images on the long image), `layout` (`image`, or the long image's `webpage`, `ecommerce_short`, `ecommerce_medium`, `ecommerce_long`) and `units`. fal charges each delivered image by its resolution (the long image by layout and resolution) plus 0.003 per reference image or element per request. A series (`result_type: "series"`) reserves `series_amount` images, or 10 when it is `"auto"`, and settles on the images delivered.
- FLUX 3.1 models (`blackforestlabs/flux-3.1/...`, standard and fast) report `images` (one per request), `resolution` (`1K`, `2K`, `4K`) and `units`. fal charges one price per image by its resolution; the aspect ratio and the number of reference images (up to 10 on the edit endpoints) do not change it. The plugin always sends `resolution`, fal's `1k` when the request leaves it out. On the OpenAI Images API, `size` picks the resolution from its longer side (above 2048 pixels `4k`, above 1024 `2k`, otherwise `1k`) and the nearest aspect ratio, unless the request sets `resolution` or `aspect_ratio` itself.
- Video models report `seconds`, `resolution` (`360p`, `480p`, `720p`, `768p`, `1080p`, `2k`, `4k`), `audio` and `units`.
- The placeholder models report `units` only.
- `units` is fal's own billing unit count. fal returns it in the `X-Fal-Billable-Units` header of the result, already counted in the unit the endpoint is priced in, so the cost is `units` times the endpoint's unit price from [fal's pricing API](https://fal.ai/docs/documentation/model-apis/pricing) or the model page. Until the result arrives, the plugin reserves an estimate: requested images, megapixels or seconds on curated models, and on placeholders the requested `num_images`, the requested `duration` in seconds, or one unit.
- When the task finishes, images settle on the images fal delivered and their real sizes, and `units` settles on fal's header when present. Failed requests are refunded in full; fal does not charge them either.

Recommended expressions at fal's list prices on the day of writing (check each model page before use). Each one has a single number per usage field, so the gateway's model page shows it as a price table; add your margin by multiplying those numbers rather than appending a factor such as `* 1.2`, which stops the page from showing the table:

| Model | Expression |
| --- | --- |
| `fal-ai/flux/dev` | `tier("base", u("megapixels") * 0.025)` |
| `fal-ai/flux/schnell` | `tier("base", u("megapixels") * 0.003)` |
| `fal-ai/flux-2-pro` | `tier("base", u("images") * 0.015 + u("megapixels") * 0.015)` |
| `fal-ai/flux-2-pro/edit` | `tier("base", u("images") * 0.015 + u("megapixels") * 0.015 + u("input_images") * 0.015)` |
| `fal-ai/nano-banana-pro`, `.../edit` | `u("large_output") == true && u("web_search") == true ? tier("4k search", u("images") * 0.3 + 0.015) : u("large_output") == true ? tier("4k", u("images") * 0.3) : u("web_search") == true ? tier("search", u("images") * 0.15 + 0.015) : tier("standard", u("images") * 0.15)` |
| `fal-ai/bytedance/seedream/v4.5/...` (both) | `tier("base", u("images") * 0.04)` |
| `bytedance/seedream/v5/pro/text-to-image` | `u("large_output") == true ? tier("2k", u("images") * 0.135) : tier("1.5k", u("images") * 0.0675)` |
| `bytedance/seedream/v5/pro/edit` | `u("large_output") == true ? tier("2k", u("images") * 0.135 + u("extra_input_images") * 0.0045) : tier("1.5k", u("images") * 0.0675 + u("extra_input_images") * 0.0045)` |
| `kling/v4/text-to-image` | `u("resolution") == "8K" ? tier("8K", u("images") * 0.157) : u("resolution") == "4K" ? tier("4K", u("images") * 0.094) : tier("2K", u("images") * 0.063)` |
| `kling/v4/image-to-image` | `u("resolution") == "8K" ? tier("8K", u("images") * 0.157 + u("input_images") * 0.003) : u("resolution") == "4K" ? tier("4K", u("images") * 0.094 + u("input_images") * 0.003) : tier("2K", u("images") * 0.063 + u("input_images") * 0.003)` |
| `kling/v4/long-image` | `u("layout") == "webpage" && u("resolution") == "2K" ? tier("webpage 2K", u("images") * 0.596 + u("input_images") * 0.003) : u("layout") == "webpage" ? tier("webpage 1K", u("images") * 0.549 + u("input_images") * 0.003) : u("layout") == "ecommerce_long" && u("resolution") == "2K" ? tier("ecommerce long 2K", u("images") * 0.862 + u("input_images") * 0.003) : u("layout") == "ecommerce_long" ? tier("ecommerce long 1K", u("images") * 0.784 + u("input_images") * 0.003) : u("layout") == "ecommerce_medium" && u("resolution") == "2K" ? tier("ecommerce medium 2K", u("images") * 0.549 + u("input_images") * 0.003) : u("layout") == "ecommerce_medium" ? tier("ecommerce medium 1K", u("images") * 0.47 + u("input_images") * 0.003) : u("resolution") == "2K" ? tier("ecommerce short 2K", u("images") * 0.282 + u("input_images") * 0.003) : tier("ecommerce short 1K", u("images") * 0.235 + u("input_images") * 0.003)` |
| `blackforestlabs/flux-3.1/text-to-image`, `blackforestlabs/flux-3.1/edit-image` | `u("resolution") == "4K" ? tier("4K", u("images") * 0.28) : u("resolution") == "2K" ? tier("2K", u("images") * 0.06) : tier("1K", u("images") * 0.03)` |
| `blackforestlabs/flux-3.1/fast/...` (both) | `u("resolution") == "4K" ? tier("4K", u("images") * 0.11) : u("resolution") == "2K" ? tier("2K", u("images") * 0.04) : tier("1K", u("images") * 0.015)` |
| `fal-ai/kling-video/v3/pro/...` (both) | `u("audio") == true ? tier("audio", u("seconds") * 0.168) : tier("muted", u("seconds") * 0.112)` |
| `kling/v4/...` (both) | `u("resolution") == "1080p" ? tier("1080p", u("seconds") * 0.235) : tier("720p", u("seconds") * 0.157)` |
| `alibaba/wan-3.0/...` (both) | `u("resolution") == "1080p" ? tier("1080p", u("seconds") * 0.2) : u("resolution") == "720p" ? tier("720p", u("seconds") * 0.1) : tier("480p", u("seconds") * 0.05)` |
| `minimax/h3/...` (both) | `u("resolution") == "4k" ? tier("4k", u("seconds") * 0.16) : u("resolution") == "2k" ? tier("2k", u("seconds") * 0.13) : u("resolution") == "768p" ? tier("768p", u("seconds") * 0.06) : tier("480p", u("seconds") * 0.05)` |
| `google/gemini-omni-flash/v1.2/...` (both) | `u("resolution") == "4k" ? tier("4k", u("seconds") * 0.2457) : u("resolution") == "1080p" ? tier("1080p", u("seconds") * 0.1229) : u("resolution") == "720p" ? tier("720p", u("seconds") * 0.0819) : tier("360p", u("seconds") * 0.0273)` |
| `fal-ai/veo3.1`, `fal-ai/veo3.1/image-to-video` | `u("resolution") == "4k" && u("audio") == true ? tier("4k audio", u("seconds") * 0.6) : u("resolution") == "4k" ? tier("4k muted", u("seconds") * 0.4) : u("audio") == true ? tier("audio", u("seconds") * 0.4) : tier("muted", u("seconds") * 0.2)` |
| `xai/grok-imagine-video/v1.5/...` (both) | `u("resolution") == "1080p" ? tier("1080p", u("seconds") * 0.25) : u("resolution") == "720p" ? tier("720p", u("seconds") * 0.14) : tier("480p", u("seconds") * 0.08)` |
| `fal-endpoint-1` to `fal-endpoint-10` | `tier("base", u("units") * P)`, where `P` is the unit price of the endpoint the slot maps to |

Notes on these prices: FLUX.2 Pro charges input megapixels too, and the edit expression counts each input image as one megapixel. Seedream 5.0 Pro prices are marked tentative by fal. Gemini Omni Flash also charges input tokens, which the expression leaves out. Kling v3 voice control costs more than plain audio and is not covered. Any curated model can instead be priced on `units` with its fal unit price, which follows fal's own count exactly. The Kling Image V4 expressions follow fal's published rule exactly: per delivered image at its resolution, plus 0.003 per reference image or element. The FLUX 3.1 expressions follow fal's published rule exactly as well: one price per image by resolution.

## Example

```bash
curl https://your-gateway.example.com/v1/images/generations \
  -H "Authorization: Bearer ***" \
  -H "Content-Type: application/json" \
  -d '{"model": "fal-ai/flux/dev", "prompt": "A paper boat on a calm pond, watercolor", "size": "1024x1024", "n": 1}'
```

Any fal endpoint behind a placeholder, through fal's queue:

```bash
curl https://your-gateway.example.com/fal/requests \
  -H "Authorization: Bearer ***" \
  -H "Content-Type: application/json" \
  -d '{"model": "fal-endpoint-1", "input": {"prompt": "A lighthouse at dusk", "style": "digital_illustration"}}'
```

Poll the request with the `request_id` from the reply:

```bash
curl https://your-gateway.example.com/fal/requests/{request_id} \
  -H "Authorization: Bearer ***"
```

## Through another New API gateway

When one gateway (outer) forwards to another one (middle) that holds the fal channel, install this plugin on both:

- Middle gateway: the Task Plugin channel from Channel setup, with its own prices and the model mapping of the placeholder models.
- Outer gateway: a **New API** channel (type 60) with the middle gateway's address as Base URL, one of its tokens as key, and this plugin picked under upstream task plugins. Add the curated models and the placeholders you use; leave the placeholders unmapped there (the middle gateway serves only the declared model names and maps them itself).

The outer plugin sends every request, OpenAI ones included, to the middle gateway's `POST /byaiden_fal/fal/requests` as `{model, input}` (with `priority` and `start_timeout` when set) and polls `GET /byaiden_fal/fal/requests/{id}`, with `Authorization: Bearer` and the token (no fal key). Downloads go through the middle gateway's signed links, so its server address (System Settings) must be reachable from the outer gateway. The outer gateway's native routes and videos show its own download addresses; OpenAI image replies carry the middle gateway's signed links, which work without a key.

Billing on the outer gateway: `images`, `megapixels`, `input_images`, `extra_input_images`, `large_output`, `web_search`, `layout`, `seconds`, `resolution` and `audio` are computed the same way from the request and the delivered files, so the per-model expressions above work unchanged. fal's `X-Fal-Billable-Units` header does not pass the middle gateway, so on the outer gateway `units` stays the estimate (the curated image models compute it from the delivered images, everything else keeps the reservation). Price the outer gateway with the per-model expressions, not with `units`; for the placeholder models, `units` there is one per request, per requested image or per requested second.

## Limits

- Native routes take only `Authorization: Bearer` with a gateway token; fal's own SDKs, which send `Key` auth to fal's URLs, cannot point at the gateway unchanged.
- `sync_mode: true` is rejected, because its data-URI output leaves nothing to fetch from the queue. Webhooks are not offered; the gateway polls.
- Inputs are URLs or data URIs. On the OpenAI endpoints, uploaded files are sent to fal as data URIs. `mask` is not supported on image edits.
- FLUX 3.1 renders one image per request: on the OpenAI Images API `n` above 1 is rejected; send separate requests for more images.
- fal keeps a request's result for one hour, or six minutes when it is 10 KB or larger, so the gateway reads it as soon as the status turns `COMPLETED`. Output files stay on fal's media hosts until the fal account's media expiration removes them; the gateway serves the downloads from there.
- Only output files on fal's media hosts (`fal.media`, `*.fal.media`, `*.fal.ai`, `*.fal.run`, and `storage.googleapis.com/falserverless/`) become downloadable artifacts. Outputs that are text only are returned as they are.
- The OpenAI Images endpoints wait up to the gateway's protocol timeout (`TASK_PLUGIN_PROTOCOL_TIMEOUT_SECONDS`, 600 seconds by default). A client that gives up and retries starts a new, separately charged request.

New API artifact downloads use the middle gateway’s `/v1/tasks/{id}/artifacts/{key}/content` endpoint with Bearer authentication; vendor CDN requests remain credentialless.

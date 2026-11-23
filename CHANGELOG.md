---
changelogVersion: 1
plugin: "byaiden_fal"
version: "1.2.0"
locale: "en"
translations:
  zh-CN: CHANGELOG.zh-CN.md
---

# Changelog

## [1.2.0]

### Added

- Kling Image V4 on fal: `kling/v4/text-to-image`, `kling/v4/image-to-image` (1 to 10 reference images and up to 7 elements) and `kling/v4/long-image` (a long webpage or ecommerce product page image). They answer the OpenAI Images API (`/v1/images/generations`, and `/v1/images/edits` for image to image) and fal's queue route; the plugin checks the input against fal's schema and sends the image count, result type and resolution explicitly.
- Usage profiles for these models with `images`, `resolution` (`1K`, `2K`, `4K`, `8K`), `input_images` (reference images and elements), `layout` (`image`, `webpage`, `ecommerce_short`, `ecommerce_medium`, `ecommerce_long`) and `units`. The README lists ready-to-paste expressions at fal's list prices that show as price tables on the gateway's model page. A series with `series_amount: "auto"` reserves 10 images and settles on the images delivered.

### Fixed

- On the OpenAI Images API, `n: 1` no longer fails on `fal-ai/flux-2-pro` and `fal-ai/flux-2-pro/edit`, which have no `num_images` input.

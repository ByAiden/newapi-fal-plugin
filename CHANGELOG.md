---
changelogVersion: 1
plugin: "byaiden_fal"
version: "1.3.0"
locale: "en"
translations:
  zh-CN: CHANGELOG.zh-CN.md
---

# Changelog

## [1.3.0]

### Added

- FLUX 3.1 from Black Forest Labs on fal as named models: `blackforestlabs/flux-3.1/text-to-image` and `blackforestlabs/flux-3.1/edit-image` (1 to 10 reference images), plus the lower-priced fast mode `blackforestlabs/flux-3.1/fast/text-to-image` and `blackforestlabs/flux-3.1/fast/edit-image`. They answer the OpenAI Images API (`/v1/images/generations`, and `/v1/images/edits` for the edit endpoints) and fal's queue route; the plugin checks the input against fal's schema, including the `bounding_boxes` layout boxes, and always sends `resolution` (fal's default `1k` when the request leaves it out).
- A usage profile for these models with `images`, `resolution` (`1K`, `2K`, `4K`) and `units`. fal charges one price per image by its resolution, whatever the aspect ratio or number of reference images; the README lists ready-to-paste expressions at fal's list prices that show as price tables on the gateway's model page.

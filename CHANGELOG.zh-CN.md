---
changelogVersion: 1
plugin: "byaiden_fal"
version: "1.2.0"
locale: "zh-CN"
---

# Changelog

## [1.2.0]

### Added

- 支持 fal 上的 Kling Image V4：`kling/v4/text-to-image`、`kling/v4/image-to-image`（1 到 10 张参考图，最多 7 个元素）和 `kling/v4/long-image`（网页或电商详情页长图）。它们可通过 OpenAI 图片接口（`/v1/images/generations`，图生图用 `/v1/images/edits`）和 fal 队列路由调用；插件按 fal 的输入结构校验参数，并显式发送图片数量、结果类型和分辨率。
- 为这些模型新增用量配置：`images`、`resolution`（`1K`、`2K`、`4K`、`8K`）、`input_images`（参考图和元素）、`layout`（`image`、`webpage`、`ecommerce_short`、`ecommerce_medium`、`ecommerce_long`）和 `units`。README 给出按 fal 标价、可直接粘贴的表达式，在模型广场上显示为价格表。`series_amount: "auto"` 的组图预扣 10 张，按实际交付的张数结算。

### Fixed

- 在 OpenAI 图片接口上，`fal-ai/flux-2-pro` 和 `fal-ai/flux-2-pro/edit` 传 `n: 1` 不再报错（这两个模型没有 `num_images` 参数）。

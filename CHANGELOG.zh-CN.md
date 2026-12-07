---
changelogVersion: 1
plugin: "byaiden_fal"
version: "1.3.0"
locale: "zh-CN"
---

# Changelog

## [1.3.0]

### Added

- 新增 fal 上 Black Forest Labs 的 FLUX 3.1 命名模型：`blackforestlabs/flux-3.1/text-to-image`、`blackforestlabs/flux-3.1/edit-image`（1 到 10 张参考图），以及价格更低的 fast 版 `blackforestlabs/flux-3.1/fast/text-to-image` 和 `blackforestlabs/flux-3.1/fast/edit-image`。它们可通过 OpenAI 图片接口（`/v1/images/generations`，编辑端点用 `/v1/images/edits`）和 fal 队列路由调用；插件按 fal 的输入结构校验参数（包括 `bounding_boxes` 布局框），并总是显式发送 `resolution`（请求未填时为 fal 默认的 `1k`）。
- 为这些模型新增用量配置：`images`、`resolution`（`1K`、`2K`、`4K`）和 `units`。fal 只按分辨率对每张图片收一个价格，与宽高比和参考图数量无关；README 给出按 fal 标价、可直接粘贴的表达式，在模型广场上显示为价格表。

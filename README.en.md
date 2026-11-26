# dsh-qq-ui

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

A QQ-inspired skin plugin for the **DeepSeek Harness (DSH) Web UI**.

> 中文文档：[README.md](./README.md) · Changelog: [CHANGELOG.md](./CHANGELOG.md)

## Preview

Automatically switches between **Windows / macOS** QQ variants based on the host
platform (`<html data-platform>`), each with light and dark themes. Real rendered
screenshots, reproducible via `node scripts/render-preview.mjs`:

![QQ-inspired skin preview](./assets/preview.png)

Automatically switches between **Windows / macOS** variants based on the host
platform, each with light and dark themes. To see every platform/theme combination,
run `node scripts/render-preview.mjs` and open the generated
`test/_preview/{index,dark}.html` pages in a browser.

- **QQ blue** `#12B7F5` accent (send button, emphasis, focus ring)
- **Light-gray chat surface** `#EDEDED` with white sidebar/cards
- **Blue send bubbles** `#12B7F5` with white text; white AI reply bubbles
- **QQ chat layout**: your messages right-aligned in blue bubbles with a round
  blue avatar, AI replies left-aligned in white bubbles with a round brand-colored
  avatar (drawn with pseudo-elements, no DOM injection); reasoning rows untouched
- Large radii (10–14px), soft shadows, tailless bubbles (QQ NT look)
- Light/dark themes: dark mode follows QQ dark (`#111111` base, deep-blue bubbles)

Pure CSS design-token overrides: zero runtime dependencies, no component
replacement, no session-data access, no network requests. Disabling the plugin
fully restores the official UI.

## Install

```bash
# From GitHub (recommended)
dsh plugin --profile desktop add github:JAKE1266/dsh-qq-ui

# From local source
dsh plugin --profile desktop add link:C:/Users/lenovo/Documents/deepseek-harness/default-workspace/dsh-qq-ui
```

Restart DSH to take effect. If another skin plugin is enabled (e.g.
`dsh-wechat-ui`, `dsh-kimi-ui`), disable it first to avoid two token sets
overriding each other:

```bash
dsh plugin --profile desktop remove dsh-wechat-ui
```

## Development

```bash
node scripts/build.mjs   # generate client/client.js from src/
node test/run-all.mjs    # zero-dependency self-contained checks
```

- `src/tokens.mjs` — all design values (light/dark palettes, geometry tokens, structural CSS)
- `src/client.mjs` — browser-half source (style injection + idempotent teardown)
- `client/client.js` — build artifact (factory-style CJS, committed; no build on install)
- `lib/index.mjs` — host-half placeholder
- `cordis.patch.yml` — profile-layer mount declaration

To recolor, edit `src/tokens.mjs` and rebuild. Check
`<html data-dsh-qq-skin="1.0.0">` in DevTools to confirm the skin is active.

## Design provenance & disclaimer

This plugin is an **inspired-by redesign**, not a pixel-perfect copy of Tencent's
official QQ design assets. Color values are derived from the public look and feel
of QQ (NT desktop) and adapted to DSH token semantics and WCAG contrast — they are
inferred, not extracted from any copyrighted artifact. QQ and Tencent trademarks
belong to Tencent; this plugin is not affiliated with or endorsed by Tencent.

## License

MIT
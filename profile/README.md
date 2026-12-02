<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/org-banner-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="assets/org-banner-light.png" />
    <img alt="Still — Modular desktop wallpaper engine" src="assets/org-banner-light.png" width="100%" />
  </picture>
</p>

<p align="center">
  <a href="https://still.numolen.com">Website</a>
  ·
  <a href="https://still.numolen.com/download/">Download</a>
  ·
  <a href="https://still.numolen.com/docs/">Documentation</a>
  ·
  <a href="https://still.numolen.com/docs/reference/translations/">Translations</a>
</p>

Still aggregates Bing, NASA APOD, Unsplash, Wallhaven, Reddit, Earth View, ArtStation, MediaRSS, and local image folders into one fast, low-footprint desktop client for Windows, macOS, and Linux. Extensions run inside zero-WASI WebAssembly sandboxes, desktop display setters talk directly to native OS APIs, and personal source credentials remain strictly on device.

### Repositories

| Repository | Scope | License |
| --- | --- | --- |
| [**`still-app/still`**](https://github.com/still-app/still) | Desktop client (Flutter + Rust FFI), headless CLI, core engine, native OS display drivers, 17 built-in Wasm plugins, LAN TLS 1.3 sync, and hardware super-resolution | MPL-2.0 |
| [**`still-app/still-cloud`**](https://github.com/still-app/still-cloud) | Self-hostable Rust + PostgreSQL sync server for cross-device library state and ephemeral wallpaper relay | AGPL-3.0-only |
| [**`still-app/still-plugins`**](https://github.com/still-app/still-plugins) | Signed HTTPS plugin update channel (`catalog.json`) with SHA-256 verification and reproducible source | MPL-2.0 |

Still is available in 12 languages. Community translations and bug fixes are welcome via [still-app/still](https://github.com/still-app/still) and the [translation guide](https://still.numolen.com/docs/reference/translations/). See [TRADEMARKS.md](https://github.com/still-app/still/blob/main/TRADEMARKS.md) for brand and fork naming rules.

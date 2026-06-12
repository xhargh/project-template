# goomit — Agent notes

## Issue tracker

Local markdown-based backlog. See `.opencode/project.json` for conventions.

- Issue prefix: `GOOM`
- Backlog: `backlog/`
- Order: `backlog/GOOM Backlog Order.md`
- Index: `backlog/GOOM Backlog Index.md`

## Key decisions

- **Language:** Rust
- **Windowing:** winit
- **Rendering:** wgpu (GPU)
- **Screen capture:** xcap (X11 + Wayland)
- **UI:** keyboard-driven, no widget toolkit
- **Text rendering:** ab_glyph

See [SPEC.md](SPEC.md) for full spec.

## General

- Always keep user facing README.md up to date


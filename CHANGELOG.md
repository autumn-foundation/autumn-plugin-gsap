# Changelog

## [Unreleased]

## [0.4.0] - 2026-12-16

### Changed

- **Breaking:** Support `autumn-web` 0.12. The plugin now needs `autumn-web`
  0.12. Apps on `autumn-web` 0.11 stay on 0.3.0.

## [0.3.0] - 2026-11-20

### Changed

- **Breaking:** Support `autumn-web` 0.11. The plugin now needs `autumn-web`
  0.11. Apps on `autumn-web` 0.10 stay on 0.2.0.

## 0.2.0 (2026-11-06)

### Changed

- **Breaking:** Support `autumn-web` 0.10. The plugin now needs `autumn-web`
  0.10 and Rust 1.97. Apps on `autumn-web` 0.9 stay on 0.1.0.

## 0.1.0 (2026-10-08)

First release.

- `GsapPlugin` serves GSAP 3.15.0, ScrollTrigger and SplitText through the Autumn 0.8 plugin asset seam.
- `gsap_script()` and `gsap_stylesheet()` write tags with SRI hashes.
- The `Gsap` builder has 15 presets, custom `Props`, stagger and SplitText.
- `Parallax` and `Gsap::scroll_progress()` follow the scroll.
- The `Timeline` builder has typed `Position` values.
- Typed values: `Ease`, `ScrollPos`, `ToggleActions`, `Scrub`, `Repeat`, `Play`, `Tag`.
- `init.js` scans on load and on `htmx:load`.
- `init.js` stops the animations of removed content, and does not replay content that stays.
- htmx history snapshots get no GSAP state. Back restores clean content that animates again.
- `init.js` checks each attribute value. A bad value gets a warning and the default.
- Elements do not animate for reduced motion. A setting change after load also applies.
- `init.js` skips `data-gsap-ignore` and `hx-disable` regions.
- Tests: unit, property, golden fixture (Rust and JS), and Playwright e2e with an `init.js` coverage gate.

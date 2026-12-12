# TESTING

Living verification outline: which features are live-verified in this fork.
Unit tests are a gate, not a substitute for a live box.

Gates (run before marking a feature box):

- [x] `cargo fmt` clean on changed crates
- [x] `cargo clippy -p lightcraft-ui-egui` — no new warnings in changed files
- [x] `cargo test -p lightcraft-ui-egui --lib profile_browser` (virtualization, search, shortcut, hover/apply) — 5/5 pass

## Profile browser (large imported LUT packs)

- [x] Headless: 200 imported LUT profiles — only visible cells are built; scroll brings later pack rows (`profile_browser_with_a_large_lut_pack_builds_only_visible_cells`)
- [x] Headless: search narrows to matches; Escape clears (`profile_browser_search_narrows_the_list`)
- [x] Headless: `Alt+Shift+P` opens the Profile Browser (`alt_shift_p_opens_the_profile_browser`)
- [x] Headless: hover preview, apply, favourite star still work (`profile_browser_previews_on_hover_and_applies_on_click`)
- [x] Live GUI (`lightcraft --control 7980`): imported 220 unique `.cube` files; Profile Browser built **14** cells (not 242); `profileSearch` present; Film Pack group header present with pack cells virtualized out; `frameMs` ≈ 6–12; `variantTextures` ≈ 14–23; `renderQueue` 0 when idle
- [ ] Live GUI: search typing and `Alt+Shift+P` via the control channel were flaky in this environment (compositor/focus); headless tests use the same control methods and pass — re-check on a normal desktop session

## Not features

- List (non-thumbnail) mode for the profile browser — not implemented
- Persistent per-(photo × profile) thumbnail store beyond `PreviewCache` — not implemented
- LUT downsample-on-import (e.g. 144³ → 33³) — not implemented (would touch `craft-libs`)

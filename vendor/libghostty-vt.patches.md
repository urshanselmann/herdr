# libghostty-vt local patches

This file tracks intentional local changes applied on top of the vendored
`libghostty-vt` source. Remove a patch only when the vendored source commit
contains the upstream behavior and the listed verification still passes.

## 0001 default lib-vt panes to grapheme clustering

status: active

patch: `vendor/patches/libghostty-vt/0001-default-grapheme-cluster-mode.patch`

herdr issue: https://github.com/herdrdev/herdr/issues/243

upstream discussion: not opened; libghostty-vt currently exposes current mode mutation but no C API for configuring terminal default modes

upstream pr: not opened

vendored base: `c5a21edfcbc2d5b46540ad91b7980aca31f5f1f3`

local files:

- `vendor/libghostty-vt/src/terminal/c/terminal.zig`

reason: Herdr renders terminal cells directly and requires DEC private mode
2027 to store flags, ZWJ emoji, and other multi-codepoint grapheme clusters in
one cell. This patch makes clustering active for new terminals and keeps it as
the reset default so RIS (`ESC c`) does not disable it.

remove when: libghostty-vt exposes a C API for setting default mode 2027, or
upstream makes grapheme clustering the lib-vt default, and the reset-survival
regression passes without this patch.

verification:

```sh
cargo nextest run --locked grapheme_cluster_mode_is_default_and_survives_full_reset
cargo nextest run --locked grapheme_cluster_mode_renders_flag_emoji_in_single_wide_cell
cargo nextest run --locked grapheme_cluster_mode_renders_zwj_family_in_single_wide_cell
```

## 0002 expose modifyOtherKeys mode through terminal data

status: active

patch: `vendor/patches/libghostty-vt/0002-expose-modify-other-keys-mode.patch`

herdr issue: none; fixes the performance regression exposed by
https://github.com/herdrdev/herdr/pull/2303

upstream discussion: not opened

upstream pr: not opened

vendored base: `c5a21edfcbc2d5b46540ad91b7980aca31f5f1f3`

local files:

- `vendor/libghostty-vt/include/ghostty/vt/terminal.h`
- `vendor/libghostty-vt/src/terminal/c/terminal.zig`

reason: Herdr must know whether xterm modifyOtherKeys mode 2 is active to
request printable key releases from the outer terminal. The formatter API can
recover this fact only by formatting the active screen and scrollback. A typed
terminal-data query exposes the authoritative scalar without formatting or
allocation.

remove when: the vendored source exposes an equivalent scalar query for
modifyOtherKeys mode 2 and Herdr can use it without this patch.

verification:

```sh
cargo nextest run --locked modify_other_keys_query_tracks_mode_two
cargo nextest run --locked host_report_all_supplies_printable_releases_for_event_type_only_panes
python3 -m unittest scripts.test_vendor_libghostty_vt scripts.test_ui_hot_path_architecture
```

## 0003 migrate cursor style and hyperlink refs on scroll clear

status: active

patch: `vendor/patches/libghostty-vt/0003-migrate-cursor-refs-on-scroll-clear.patch`

herdr issue: none filed; observed as a herdr server general protection fault in
musl `mallocng` (`alloc_slot`) after ~2 days of uptime with six agent panes

upstream discussion: none opened; upstream found the same defect by fuzzing

upstream pr: fixed upstream by ghostty commit `9313d580c6` "terminal: fix stale
cursor style/hyperlink state after scroll clear", which is newer than the
vendored base

vendored base: `c5a21edfcbc2d5b46540ad91b7980aca31f5f1f3`

local files:

- `vendor/libghostty-vt/src/terminal/Screen.zig`

reason: a cursor style or hyperlink ID indexes a `RefCountedSet` stored in the
memory of the page the cursor pin points at. The reset path in `cursorReload`
replaced the pin directly instead of going through `cursorChangePin`, so after
`scrollClear` (ED 22, and the ED 2 prompt heuristic) or a reflow moved the
active area onto another page, the cursor kept IDs from its old page. On the
destination page those IDs were dead or aliased unrelated entries, and the next
print attached a live cell to them. Herdr builds libghostty-vt with
`-Doptimize=ReleaseFast`, so the vendored assertions are compiled out and the
damage is silent: the reference counts corrupt the page's style and hyperlink
sets, and the process dies later inside an unrelated allocation.

remove when: the vendored source commit contains ghostty `9313d580c6` (or its
successor) and the verification below still passes without this patch.

verification:

```sh
LIBGHOSTTY_VT_OPTIMIZE=ReleaseSafe cargo nextest run --locked scroll_clear_across_pages_keeps_cursor_refs_page_local
just test-vt-safety
python3 -m unittest scripts.test_vendor_libghostty_vt
```

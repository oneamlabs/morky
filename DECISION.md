# Decisions

Decisions about Marky that are not obvious from the code, with the reasons and the evidence behind them. Newest first. Each entry says what was decided, what else was considered, and what it costs; change one only with new evidence, and add a new entry rather than rewriting an old one.

## 2026-12-02: A preview block centres its reading measure in a child, not on the item

Context: the preview's reading column is capped at 760 px, and a pane wider than that (Preview only, or a wide window) left it against the left edge. `preview_item` put `w_full().max_w(760).mx_auto()` on the list item itself. The virtualised list lays each item out as its own root (`layout_as_root`), and Taffy 0.15 does not resolve auto margins on a root node (`compute/mod.rs`: "TODO: support auto margins for root node?"), so the cap applied but the centring did not.

### Decision

- **The item spans the pane; a child holds the measure.** The item keeps `w_full()` and the block sits in an inner `div().w_full().max_w(px(760.)).mx_auto().px_4()`. The item's root is the full pane width, and auto margins resolve normally on its child.

### Options considered

| Question | Chosen | Rejected, and why |
| --- | --- | --- |
| Where the cap and centring live | A child of the item | **On the item**: `mx_auto` is silently ignored at a list item's root, so the column stays left-aligned. **A fixed left padding on the item**: the pane width is not known when the item renders, so it cannot centre. |

### Evidence

- A preview-only window on a 1920 px display: the 760 px column sits centred, 485 px from each edge, with the block's 16 px padding inside it.
- `cargo clippy --workspace --all-targets -- -D warnings` clean; `cargo test --workspace` 150 passed, 2 ignored; `cargo build --release --workspace` clean.

### Consequences

- Any future change to the preview's measure must stay on the child; putting it back on the item regresses to a left-aligned column with no error.

## 2026-11-26: The update check uses WinHTTP, and only when asked

Context: the About box needed to say whether a newer release exists, which means asking GitHub. The program carries no HTTP client — adding `reqwest` or `ureq` would pull a TLS stack (rustls or OpenSSL) into a program whose whole reason to exist is being small, against a 24 MB hard budget.

### Decision

- **WinHTTP, through `windows-sys`.** `update.rs` opens a session, sends one `GET` to `api.github.com/repos/vikasdfghjl/marky/releases/latest`, and reads `tag_name`. WinHTTP is in Windows, resolves through the user's proxy settings, uses the system certificate store, and costs no dependency — only the `Win32_Networking_WinHttp` feature on the `windows-sys` crate already in the tree.
- **The check runs only on request.** **Help > About Marky** shows the box; **Check for updates** sends the request. Nothing is sent at startup, and nothing about the document or the machine leaves the app.
- **The request runs on the background executor**, never the frame, so a slow network cannot stall the window. Timeouts are set (5 s connect, 10 s receive), and the answer is capped at 1 MiB.
- **Versions compare by number, not text.** `is_newer` splits on `.`, ignores a leading `v` and any `-prerelease`/`+build` suffix, and compares component by component, so `0.10.0` beats `0.9.0` where a string compare would not.
- **About is a card over the panes, not a platform dialog.** A native `window.prompt` cannot hold a button; a card can display the result and offer Download. It is dismissible with Esc, Close or a click outside.
- **A primary button's label follows the accent.** `accent::on_accent` returns black or white by whichever clears more contrast, because the accent is the user's arbitrary colour; `Color::Base` on `Color::Accent` fell to about 3.3:1 on the default blue in the dark theme.

### Options considered

| Question | Chosen | Rejected, and why |
| --- | --- | --- |
| HTTP client | WinHTTP via `windows-sys` | **`reqwest`**: pulls hyper, tokio and a TLS stack into a program with a 24 MB budget. **`ureq`**: smaller, but still adds rustls and root-certs to a Windows-only app that already has a system HTTP stack. **No check**: the user asked for it. |
| When to check | Only when the user asks | **On startup**: a private request at every launch, and a network stall in the path to the first frame. **Daily in the background**: needs persistence, a scheduler and a way to surface the answer unasked. |
| Where the result shows | The About card | **A native prompt**: cannot hold the Download button, and closes before the answer arrives. **The status bar**: too small for the version, the comparison and a download. |
| Where About lives | The new Help menu | **The File menu**: works, but Windows apps put About under Help, and the File menu was already the longest. |
| Version comparison | Numeric, suffix-tolerant | **String compare**: `0.10.0` would sort below `0.9.0`. **A semver crate**: a dependency for one function. |

### Evidence

- `cargo clippy --workspace --all-targets -- -D warnings` clean; `cargo test --workspace` 150 passed, 2 ignored.
- The ignored `update::tests::talks_to_github` was run against the live API and returned `v0.4.8`.
- `scripts/e2e.ps1`: 50 PASS, 4 documented SKIP. The five new checks cover Help > About Marky opening, the version line, the Check for updates button, the check showing an answer, and Esc closing it.
- Driven by hand through UI Automation: the Help menu and its three items appear, Alt+H opens it, and the card read "Marky is up to date (latest is 0.4.8)".
- `on_accent` is tested over six accents, and never picks the less readable of black and white.

### Consequences

- The version check depends on GitHub's `releases/latest`, which skips drafts and prereleases; a prerelease build compares against the newest stable, which is the intended reading.
- If the owner or repository name changes, `update::HOST`/`PATH` and `RELEASES_URL` are the one place to edit.
- The check is unauthenticated: GitHub allows 60 requests an hour per IP, far more than a person clicking the button will use.

## 2026-11-26: The window adopts the Windows 11 look

Context: the platform integration was already native (OS caption, DWM dark mode, Segoe UI, IME, AccessKit, single instance, embedded icon) but the paint was Tailwind's `zinc` ladder plus `blue-600`, with no corner radii, no shadows and a hardcoded accent. It read as a themed Win32 app, not a Windows 11 one. The role refactor above made the restyle possible without touching 73 call sites.

### Decision

- **WinUI 3's values, not Tailwind's.** `theme.rs` now holds Fluent's surfaces (`#F3F3F3` / `#202020` base, `#FFFFFF` / `#2B2B2B` card), a `#0000000F`-equivalent stroke, WinUI's text and semantic colours, and the 14 px body / 12 px caption type scale.
- **Fluent geometry.** 4 px radii on controls (buttons, tabs, fields, choice rows) and 8 px on overlays (menus, tooltips), with a 1 px stroke on cards and `shadow_md` under overlays. `theme::RADIUS_CONTROL` and `RADIUS_OVERLAY` are the only radii; a view does not invent one.
- **The accent is the user's.** `accent.rs` reads `HKCU\Software\Microsoft\Windows\DWM\AccentColor` (an `ABGR` DWORD) with `windows-sys`'s registry API, falling back to `#0078D4`, once a second alongside the high-contrast poll. `AccentText` is a separate role because `#0078D4` on white is only 3.4:1 — `accent_text_on` walks the user's accent towards white or black until it clears 4.5:1, since the accent is arbitrary.
- **The app draws its own caption row.** `appears_transparent: true` hides the OS caption; `editor/chrome/title_bar.rs` draws the app icon, the tabs and the window buttons in the app's theme. This is what fixes the mismatch the native caption could not: GPUI derives the caption's dark mode from Windows' theme alone, so Theme = Dark on a Light system gave a light caption over a dark window.
- **Caption buttons are siblings of the drag area, and carry no `on_click`.** GPUI performs the minimize/maximize/close itself from `WM_NCLBUTTONUP` and decides what is what from the frame's `window_control_area` hitboxes. A drag area wrapping the buttons answered `HTCAPTION` for them; an `on_click` consumed the mouse-up first. Both were tried and measured.
- **Caption glyphs are SVG.** `U+2750` (restore) is absent from Segoe UI and fell back to a plain square, making restore and maximize identical. `icons.rs` draws the four glyphs as geometry instead. An SVG in GPUI is an alpha mask tinted by its **own** `text_color`, which does not inherit — without it the glyph is invisible.
- **The maximize glyph tracks `Window::is_maximized()`**, and `observe_window_bounds` now calls `cx.notify()` so a platform-driven resize repaints it.

### Options considered

| Question | Chosen | Rejected, and why |
| --- | --- | --- |
| Palette | WinUI 3 values in `theme.rs` | **Keep Tailwind**: the app does not look like its platform. **A second "Fluent" theme beside the old one**: two palettes to keep in step, and the contrast test would only cover one. |
| Accent source | The registry, via `windows-sys` | **WinRT `UISettings`**: a new dependency and COM initialisation for one DWORD. **`DwmGetColorizationColor`**: undocumented. **Fixed `#0078D4`**: ignores the user's personalisation. |
| Accent as text | Derive with a contrast walk | **A static `AccentText` per theme**: wrong for non-default accents, which is most users. **Skip it**: accent text would fail 4.5:1 on white. |
| Window frame | The app draws the caption | **Native caption**: cannot follow the app's theme, which is the visible bug. **Merged row without custom buttons**: loses snap layouts' button hit-testing. |
| Caption buttons | `window_control_area` only; no `on_click` | **`on_click` per button**: consumed the mouse-up before GPUI's handler, so nothing happened. **Nested inside one drag area**: the drag area won the hit-test. Both verified broken on screen. |
| Caption glyphs | SVG geometry | **Font glyphs**: `U+2750` is missing and silently falls back. **Segoe Fluent Icons by name**: a font dependency GPUI cannot fall back through, and absent on Windows 10. |
| Mica | **Not done** | GPUI exposes `MicaBackdrop` and this pin implements it, but the root is opaque and making it translucent needs an alpha-aware contrast test and re-checked readability. Deferred rather than half-done; the surface colours already match the Win11 backdrop, so the seam is not visible. |

### Evidence

- `cargo clippy --workspace --all-targets -- -D warnings` clean; `cargo test --workspace` 146 passed, 1 ignored; `cargo build --release --workspace` succeeds.
- `scripts/e2e.ps1`: 45 PASS, 4 documented SKIP. The window title still reaches `MainWindowTitle` and every dialog-free flow works with the app-drawn caption.
- Pixel samples from the release build: dark `#202020` base, `#1C1C1C` preview, `#2B2B2B` active tab; light `#F3F3F3` chrome and `#FFFFFF` editor. Both match the tokens exactly.
- Caption buttons clicked on a release build at 125% DPI: maximize, restore and minimize each worked (verified with `IsZoomed` / `IsIconic`).
- Under the old native caption, a light-themed app on a dark Windows got a dark title bar (`#394B5A` sampled at the caption). The app-drawn row is `#F3F3F3` — the bug is gone.
- The accent conversion is tested against a value read from this machine: `AccentColor` `0xFF484A4C` → `0x4C4A48`, which matches `ColorizationColor` `0xC44C4A48`.
- `accent_text_on` is tested over seven accents (including pure black, white, red, green) against both themes' cards, and always clears 4.5:1.

### Consequences

- Tab clicks and drags are handled in the caption row; a future drag-your-tab-out feature must not let a drag area swallow the tab strip.
- `main.rs` no longer gets an OS caption, so anything relying on caption hit-testing must go through `window_control_area`.
- Mica is the remaining piece of the Windows 11 look and needs its own pass; the deferred option is recorded above rather than left implicit.
- DPI is not abstracted: the caption's 46×32 px metrics are logical pixels and scale correctly, but any caption test written against physical coordinates must account for the display scale (a 125% display made an early manual check look like a failure).

## 2026-11-26: Colours are roles, not hex pairs

Context: the UI carried 73 `tone(dark, dark_value, light_value)` calls with raw hex across 13 files (144 literals in total), and `high_contrast` inferred what a colour *meant* from its brightness (`dark_value > 0x202020`, `blueish()`, `is_vivid()`). That worked only because the palette happened to be Tailwind's zinc ladder, and it made any restyle a 73-site edit with no way to verify it. The contrast test re-typed 20 hex pairs by hand instead of reading the real ones, so it asserted a copy and passed while the UI could fail.

### Decision

- **`src/theme.rs` owns every colour.** A view names a [`Color`] role (`Base`, `Card`, `Stroke`, `Accent`, `Selection`, …); `theme::color(dark, role)` returns the value. No hex outside the module except the syntax highlighter's own hues.
- **High contrast maps by role, not by luminance.** `high_contrast::resolve(role, value)` looks the role up in an explicit table (`base`→`COLOR_WINDOW`, `surface`→`COLOR_BTNFACE`, accents→`COLOR_HOTLIGHT`, highlights→`COLOR_HIGHLIGHT`). `blueish`, `is_vivid` and the `0x202020` threshold are deleted. A restyle can no longer silently misclassify a surface.
- **Overloaded pairs got distinct roles.** `0x27272a/0xf4f4f5` was both the menu bar and the code-block background; `0x3f3f46/0xd4d4d8` was border, divider and hover; `0x52525b/0xd4d4d8` was border and pressed-button fill. Each is now its own role, so a theme change moves one thing rather than three.
- **The contrast test reads the palette.** `contrast.rs` iterates `theme::palette(dark)` and asserts by role, including pairs it never checked (text on a code block, the menu highlight, an active tab, a placeholder). It is verified to fail when a token is broken.
- **Syntax colours stay a highlighter theme**, but under high contrast they now collapse onto the system colours (`high_contrast::syntax_color`). Previously code ignored high contrast entirely.
- **`math.rs` draws formulas in `PreviewText`** rather than a hardcoded float RGB, so formulas follow both themes and high contrast.

### Options considered

| Question | Chosen | Rejected, and why |
| --- | --- | --- |
| Where colours live | A `theme` module with named roles | **Keep `tone(dark, a, b)`**: every restyle is a 73-site edit, and nothing can check it. **A `Theme` struct passed down every call**: plumbing through cached views for no gain, since `dark` is already the only variable. |
| High-contrast mapping | An explicit role → system-colour table | **Keep luminance inference**: guesses, breaks on any palette whose surfaces are close in brightness (WinUI's are), and cannot be tested meaningfully. |
| Contrast test | Read `theme::palette` | **Keep the hand-written list**: it asserts a copy, so it can pass while the UI fails — which is what it was doing. |
| Syntax colours | Own hues, mapped only under high contrast | **Move them into `theme` roles**: a highlighter theme is a different concern with 20+ hues, and role names would not help. **Leave them out of high contrast**: the gap that made code unreadable on a system palette. |

### Evidence

- `cargo clippy --workspace --all-targets -- -D warnings` clean; `cargo test --workspace` 143 passed, 1 ignored.
- The new contrast test failed on its first run with a real pre-existing bug: the find field's placeholder was 3.67:1 in the dark theme (`0x71717a` on `0x18181b`). The old test could not see it. `text_disabled` is now `0x8b8b93`.
- Breaking a token deliberately (`text_quiet` → `0x555555`) fails the test in three places, so it is not vacuous.
- Step 0 was a no-visual-change refactor: every role's value in both themes is the exact hex it replaced.

### Consequences

- Adding a colour means adding a role, a field in both palettes and a match arm; the compiler names any arm missed.
- `theme::value` is test-only (`#[cfg(test)]`) because views take `Rgba`; `contrast.rs` uses it for the numeric assertions.
- The syntax highlighter's hues still live in `syntax.rs`; a restyle of code colour is a separate, deliberate edit.

## 2026-11-25: A UI pass on the window chrome

Context: a screenshot review found interaction-state gaps (toolbar focus, invisible scroll position, ambiguous toggles), layout gaps (no pane boundaries or splitters, no New affordance) and typography gaps (flat preview hierarchy, long lines, debug metrics in the status bar).

### Decision

- **Commands return focus themselves.** Toolbar and menu commands that do not move focus call `restore_editor_focus`, which picks the editor, or the preview when the editor is hidden. Tab clicks do the same. A command that closes the window sets `window_closing` first, so the same helper cannot focus a removed view; Find focuses the editor before dropping its field, whose focus would otherwise be cleared with it.
- **Scrollbars are thin read-only indicators.** `editor/scrollbar.rs` draws a proportional thumb from `ListState` metrics (and the editor's horizontal `ScrollHandle`), inside each pane. They show position and overflow; wheel and keyboard scrolling remain the input. A draggable scrollbar would need its own entity with a notify path through the cached panes, which is left for later.
- **Pane edges are visible and draggable.** A six-pixel handle with a one-pixel line sits between outline/editor and editor/preview; the outline is clamped to 140–400 px and the split to 15–85%. The splitter maps the pointer through the last laid-out editor/preview viewports, so it works with the outline and side panels. Widths are per-session, not settings.
- **Toggle state uses fill, weight and hover**, not colour alone; the focus ring stays a separate signal.
- **The outline marks and follows the caret.** The current heading gets a dot and the accent colour, `set_current` reveals it, long headings ellipsize with a tooltip, and levels 1–2 are bold while 5–6 are muted.
- **Preview typography:** h3–h6 get distinct sizes, h5–h6 are muted, blocks are capped at 760 px and centred, and the body colour is softened to `#e4e4e7` in the dark theme (the contrast test tracks it).
- **Chrome affordances:** a + button on the tab strip, horizontal scrolling for many tabs, File > About Marky, hover feedback on toolbar/tabs/outline rows, and tooltips on CRLF/UTF-8 labels. Startup and parse timings leave the status bar and stay in `marky.log`/the perf log.

### Options considered

| Question | Chosen | Rejected, and why |
| --- | --- | --- |
| Scrollbars | Read-only overlay thumbs | **Draggable scrollbars now**: each cached pane would need a scrollbar entity whose own notify must bust the pane cache; the position cue is the user-facing gap. **GPUI defaults**: lists reserve space but draw nothing. |
| Splitters | Drag handles in the window | **Fixed panes**: the screenshot review's complaint. **Persisted in settings**: this is session layout, not a preference, and would need a schema field and control for no clear gain. |
| Focus after toolbar | Explicit restore helper | **Let the button keep focus**: typing then goes nowhere. **Restore the previous focus blindly**: after hiding the editor the previous focus is the hidden editor. |
| Outline current | Dot + accent + reveal | **Colour only**: uncertain at a glance and fails the colour-only principle. **No reveal**: the highlight can sit off-screen. |
| Preview width | 760 px centred column | **Full pane width**: prose runs very long on wide windows. **A user setting**: one readable default is enough. |

### Evidence

- Clippy clean, 141 tests pass (140 with all features), and `scripts/e2e.ps1` passes 45 checks with 4 documented skips, run twice.
- A fresh screenshot of the release build verifies the markers, dividers, scrollbars, preview hierarchy and status bar; the titlebar icon is present. The stray blue block from the first screenshot could not be reproduced (it is most likely a selection). The screenshot also caught two issues fixed in the same pass: the preview's first scrollbar frame was missing until a nudge, and a full stop after a link wrapped onto the next line.

### Consequences

- Split widths reset on launch and on window recreation.
- Scrollbars are indicators, not drag targets; adding drag means giving each pane a scrollbar view that notifies its host cache.
- The menu focus-handling helper now has one home (`restore_editor_focus`); new chrome commands should use it rather than `focus_editor`.
- The About prompt takes the focus (it is marked as a focus-moving command), so the menu handler does not steal it back.

## 2026-11-25: Node is dropped; notices come from xtask

Context: `package.json`, `package-lock.json`, `tsconfig.scripts.json` and one 181-line TypeScript file existed only to generate `THIRD_PARTY_NOTICES.txt`. That made Node a development requirement and `npm audit` a CI step that could fail on the generator's own dependencies, unrelated to Marky.

### Decision

- **A new workspace member, `xtask`, generates the notices.** `cargo run -p xtask -- notices` runs `cargo metadata` and `cargo tree` (the same commands the TypeScript did), reads each crate's license files, groups identical texts, and writes the file. It uses `serde_json` and `regex`, both already in the lockfile.
- **The output matches the old generator.** Package ids are sorted with `-` and `_` ignored (`localeCompare`'s primary weight), so `bit_field` stays before `bit-set` and `float-cmp` before `float_next`; license-file selection, MIT/BSD templates, author parsing and the 80-column rule are ported as-is. The only intended diff is the header's generator command and the order of a few shared-text groups.
- **The Node files are deleted**: `package.json`, `package-lock.json`, `tsconfig.scripts.json`, `scripts/third-party-notices.ts`; `.gitignore` loses `node_modules/`. CI drops `setup-node`, `npm ci`, the `tsc` check and `npm audit`; it runs `cargo run -p xtask -- notices` and checks the diff. `release.ps1` only syncs `Cargo.lock` and the README badge now.
- **`xtask` ships nothing.** It is a normal workspace member, so `cargo build --release --workspace` builds `xtask.exe` next to `marky.exe`; the installer, portable ZIP and size check only reference `marky.exe`.

### Options considered

| Question | Chosen | Rejected, and why |
| --- | --- | --- |
| Generator | An `xtask` workspace member | **Keep Node**: a second toolchain for one file, plus irrelevant npm advisories. **`cargo-about`**: needs installing in CI, its own config, and a different output. **A second `[[bin]]` in Marky**: mixes a build tool into the app package and makes `cargo build` produce an extra program. |
| Output | Reproduce the old file | **Redesign the notices**: churn for no user benefit, and CI would diff a large rewrite. |
| Workspace | Member, built by `--workspace` | **Standalone crate with its own lockfile**: a second lockfile to keep current; **excluded package**: `cargo run -p xtask` would not work from the root. |

### Evidence

- `cargo run -p xtask -- notices` regenerates the same 321 packages, 166 distinct license texts and 0 without a license file; the committed file changes only in the header and a few group positions.
- `cargo clippy --workspace --all-targets -- -D warnings` and `cargo test --workspace` pass with `xtask` in the workspace; the Marky program is unaffected and still 21.19 MB.

### Consequences

- `cargo build --release --workspace` builds a tool that is never packaged; it is small and not part of the size budgets.
- `Cargo.lock` now records `xtask` and its two direct dependencies; none of them are linked into `marky.exe`.
- Adding a dependency still requires regenerating the notices, now with `cargo run -p xtask -- notices` (`make notices`).

## 2026-11-25: The source editor is its own view

Context: the last piece of the view split. The editor carries Windows text input, IME, the caret and accessibility, so it is the riskiest pane to move; the window also owns the buffer, undo, find matches and every editing rule.

### Decision

- **`SourcePane` owns the editor shell, focus, key context, input handler and a11y node.** It shares the window's `focus` handle, implements `EntityInputHandler`, registers the `InputLayer`, and renders the source div with `key_context("Editor")` and `MultilineTextInput`.
- **Editing state stays on the window.** The buffer, selection, undo, find matches, painted layouts, `render_line`, caret painting and the a11y text gathering remain on `Prototype`; the view asks the window to build each visible line (`app.update(... render_line ...)`). Editing rules therefore stay in one place, and `Document` never becomes an entity.
- **One source view for all tabs.** Per-tab editor scroll already lives in `Document::lines`, and the view has no per-tab state of its own. It is placed uncached: a keystroke must redraw it, so caching would mean notifying it on every edit, caret move and find change for no gain.
- **Editing-key handlers wrap only the source view.** The window root is also an ancestor of the find fields; putting Backspace there would let it reach the document while typing a query. The handlers sit on a wrapper around the source view, with the `Editor` key context doing the second half of the gating.
- **Settings changes notify the cached panes.** Revealing the outline is a settings change; the cached view needed an explicit notify or its first frame could lag.

### Options considered

| Question | Chosen | Rejected, and why |
| --- | --- | --- |
| Where editing state lives | On the window | **Move buffer, selection, undo and find into the view**: duplicates `Document`, breaks its unit tests, and touches saving, recovery, tabs and every command. |
| View count | One shared source view | **One per document**: there is no per-tab view state; scroll is already in `Document::lines`. |
| Caching | Uncached | **Cached with per-edit notify**: every keystroke and caret move would bust it; the parent already redraws for the editor. |
| Key handlers | Wrapper around the source view | **Window root**: a Backspace in the find field would reach the document. **Inside the view**: 30 actions would need forwarding into the window. |
| Line rendering | Window's `render_line`, called by the view | **Move painting into the view now**: larger and not needed for the module boundary; left as a TODO. |

### Evidence

- `cargo clippy --workspace --all-targets -- -D warnings` clean; `cargo test --workspace` 140 passed, 1 ignored (139 with all features).
- `scripts/e2e.ps1`: 45 pass, 4 documented skips, 0 fail, twice in a row. It now checks that a Backspace in the find field leaves the document alone, and the outline and settings checks that were timing-sensitive pass.
- `bench.ps1` on 25 Nov 2026 after the source view: start 466 ms, 17.3 MB after 10 s, typing 1.7 / 2.5 ms p50/p95, preview 34 ms, program 21.19 MB.

### Consequences

- The window still performs the per-line work through the view's item processor; moving painting into the view is the next step in `TODO.md`.
- The source view is thin by design: it is the boundary for focus, input and a11y, not a second home for editing logic.
- A revealed cached pane must be notified (settings changes now do this); adding another cached pane means adding its reveal path to that list.

## 2026-11-25: The preview and outline are cached child views

Context: `TODO.md`'s largest structural item. `Prototype` was one view, so every keystroke rebuilt the menu bar, toolbar, tabs, outline, visible preview blocks and status bar. The preview and outline are the expensive parts and change only on a parse, a theme/font change or a tab switch.

### Decision

- **The preview and outline are `Entity` views** (`editor/preview_pane.rs`, `editor/outline_pane.rs`), placed by the window with `Entity::cached`. GPUI caches the rendered subtree until the entity calls `cx.notify()` (or its bounds/text style change), and a cached view is laid out from a supplied style rather than measured, so each is wrapped in a sized flex cell and given a relative fill.
- **Views live on the window, not on `Document`**: `Prototype::views: HashMap<u64, TabViews>`, keyed by document id. `Document` stays free of GPUI entities, so its unit tests still need no `App`. Each tab keeps its own preview scroll, link selection and outline scroll.
- **The parent feeds content and look**: a parse hands the pane its new blocks, links and changed range; a theme/font change updates every pane; Save As updates the folder; a reload clears both panes. The outline receives the heading under the caret and is notified only when that index changes.
- **Actions go back through a `WeakEntity<Prototype>`**: preview links and outline jumps call the window, which owns the app's link rules and focus. In-preview anchors (`#fn:`, `#fnref:`, other `#`) are handled inside the pane and never reach the window.
- **Cache invalidation is explicit**: wheel scrolling, focus changes, a11y activation, theme/font/folder changes and parse results all notify the pane. A11y and focus need this because their state is not part of the parent's render.
- **The outline stays a `ListState`** inside its view, so arrow-key navigation still calls `scroll_to_reveal_item`.

### Options considered

| Question | Chosen | Rejected, and why |
| --- | --- | --- |
| Number of views | Preview and outline only; editor and chrome stay in the window | **Extract everything now**: the editor carries the input handler, IME, caret and a11y, and is a much larger change. **Keep one view**: every keystroke still rebuilds both expensive panes. |
| Where the views live | A map on `Prototype` keyed by document id | **Fields on `Document`**: `Document` would need `App` in every test and would mix UI into the parse model. **One shared pane**: loses per-tab scroll and selection. |
| Parent callbacks | `WeakEntity<Prototype>` in each pane | **Events plus subscriptions**: more plumbing for a single-window app, and the subscriptions would sit beside the views anyway. |
| Cache style | Relative fill inside a sized wrapper | **Absolute pane sizes**: would not follow window resizes. **Uncached children**: no win, since the parent render still runs. |
| Cache busting | Explicit `cx.notify` from parse/look/focus/scroll/a11y paths | **Cache the parent too**: the editor has to redraw every keystroke. **Let GPUI infer**: it only invalidates on entity notify or bounds/text-style change, so focus rings and wheel scrolling would freeze. |

### Evidence

- `cargo clippy --workspace --all-targets -- -D warnings` clean; `cargo test --workspace` 140 passed, 1 ignored.
- `scripts/e2e.ps1`: 44 pass, 4 documented skips, 0 fail, including preview text pattern, preview link keyboard navigation, outline headings, focus order and the last-tab close.
- `bench.ps1` on 25 Nov 2026 after the split: start 469 ms, 17.8 MB after 10 s, typing 1.8 / 3.0 ms p50/p95, preview 33 ms, program 21.18 MB. All within noise of the previous run.
- `bench-large.ps1 -Via Messages` at 8 MB (25 Nov 2026): start 507 ms, 149 MB idle, **no frame over 50 ms** in the typing burst or with the preview catching up, preview 812 ms (parse 653 ms). This closes the open 8 MB re-run in `TODO.md`.

### Consequences

- A pane that changes visible state must notify itself or its cached subtree is stale. The new views subscribe to focus and list scrolling, and the window notifies them when AccessKit turns on.
- The window's render still builds the editor, chrome and status bar; extracting the editor is the remaining item in `TODO.md`.
- `preview_view` now renders for a `PreviewHost` (the pane), not for `Prototype` directly; any future pane hosting preview blocks implements that one method.
- An image saved next to a document after the preview was built now appears on the next pane redraw (scroll, edit, theme change) rather than within two seconds: `cached_local_image`'s expiry is only consulted when the pane renders. High-contrast switches do notify both panes, so the system palette still applies immediately.

## 2026-11-25: Fixes from a fresh audit

Context: a read-through of every module, script and workflow found a crash-recovery write-ordering race, two ways preview content disappeared (raw HTML, footnotes containing lists), and a set of smaller correctness, thread and documentation gaps. This entry records the choices where a later reader could reasonably pick differently.

### Decision

- **Raw HTML is shown as text.** `Event::Html` and `Event::InlineHtml` are pushed into the block's runs, and a standalone block becomes a paragraph, so `<div>…</div>` reads as written (never executed). This matches markdown-it's `html: false`.
- **Frontmatter is a metadata block.** `Kind::Metadata` is rendered like a plain shaded block and is not run through inline rules, so YAML quotes and links are not rewritten.
- **Footnote ownership is a field.** `Block::footnote: Option<u32>` marks every block of a definition (paragraphs, lists, code, quotes, tables), not only paragraphs. Gathering moves them all; only the last block that can draw runs gets the ↩ backlink. `block_at_line` searches only the body before the appended rule and notes.
- **One ordered writer thread owns `recovery.json`.** Timer writes and the close flush are queued on a `std::sync::mpsc` channel; the flush carries an acknowledgement the closing thread waits on. FIFO order replaces the old detached tasks, which could rename an older snapshot after a newer one.
- **Settings and window geometry are written off the UI thread.** Settings saves get a generation and a mutex so a slower older save cannot overwrite a newer one; closing waits for the task. Geometry is flushed synchronously on close so the debounced task cannot be lost with the view.
- **Opened paths are normalised lexically** with `std::path::absolute` (`. ` and `..` removed); symlinks keep their own spelling. One file is one tab.
- **Stale temp files are swept once per folder per session**, and only when older than an hour, so an interrupted save cannot accumulate while an in-flight write is safe.
- **Outline is a virtualised `ListState`.** The arrow keys call `scroll_to_reveal_item`; only visible headings are built.
- **Formatting stays by hand.** `make fmt` is removed and AGENTS.md says so: the code is deliberately not rustfmt-clean, and CI does not pretend otherwise.
- **CI compiles the optional grammars.** A second test run uses `--all-features`, so `lang-rust`, `lang-c` and `lang-typescript` cannot rot unnoticed.

### Options considered

| Question | Chosen | Rejected, and why |
| --- | --- | --- |
| Raw HTML | Show as text | **Drop it** (before): silent content loss, and unlike markdown-it's `html: false`. **Render it**: the app has no HTML renderer and the privacy rule forbids one. |
| Frontmatter | Metadata block | **Keep dropping it** (before): the old shell showed it and the project taste lists frontmatter. **Treat it as code**: wrong role and highlighted as a language it is not. |
| Footnote gathering | Per-block ownership field | **Only `Kind::Footnote`** (before): lists and code stayed inline and references jumped nowhere. **One block per definition**: loses list/code/table rendering. |
| Recovery ordering | One writer thread with an ordered channel and flush acknowledgement | **Detached tasks plus a generation counter**: a queued task could still be lost when the process exits. **Chain `Task`s and block on close**: the executor handle returned by `Context` has no `block_on` at this GPUI pin, and the pending task would need to be retained and awaited anyway. |
| Settings writes | Background task with latest-generation gate | **Synchronous** (before): a `sync_all` on the UI thread on every toggle. **Fire and forget**: two quick changes could land out of order. |
| Path identity | `std::path::absolute` | **`canonicalize`**: resolves symlinks, changes the displayed path, and costs disk access. **Keep raw strings** (before): duplicate tabs and watchers for one file. |
| Formatting | Hand formatting, no target | **`rustfmt` everywhere**: 510 hunks across all 35 files, noise in every future diff. **Keep `make fmt`**: a target that rewrites the tree is a trap. |

### Evidence

- `cargo clippy --workspace --all-targets -- -D warnings` is clean; `cargo test --workspace` passes 140 tests (1 ignored helper).
- Probes confirmed the old behaviour before the fix: `blocks("<div>hello</div>")` produced no block; `blocks("Text[^1].\n\n[^1]:\n    - a")` produced no `Kind::Footnote`; `block_at_line` returned the appended footnote for a body line; `find_all("İstanbul", "i")` was empty.
- New tests cover raw HTML, frontmatter, footnote lists and line mapping, the Kelvin-sign fold, path normalisation, stale-temp sweeping, leading-space request paths, and uppercase link schemes.

### Consequences

- `Block` gains a field and `Kind` a variant; every block constructor and the preview's exhaustive matches carry them.
- Recovery now has a dedicated thread for the life of the process; it holds only the channel receiver and idle memory is negligible.
- A close can wait for one settings fsync; this is the same wait the old synchronous write imposed, moved off the typing path.
- The `--all-features` CI step doubles the test build's grammar compilation; the default release build is unchanged.

## 2026-11-18: marky.exe carries its own icon

Context: `assets/marky.ico` existed, but only `installer/marky.nsi` used it (`MUI_ICON`). The program had no icon resource: GPUI's `windows-manifest` feature links only `RT_MANIFEST` (its `crates/gpui/resources/windows/gpui.rc` is one line), and the Windows backend never sends `WM_SETICON`. So Explorer, the portable ZIP, Add/Remove Programs (`DisplayIcon` is `$INSTDIR\marky.exe`) and the `.md` association (`DefaultIcon` is `marky.exe,0`) all showed the generic application icon, and the taskbar fell back to the same.

### Decision

- **`build.rs` embeds `assets/marky.ico`** through `assets/marky.rc` (`1 ICON "assets/marky.ico"`), using `embed-resource` — the crate GPUI already builds against for its manifest — as a build dependency. The manifest stays GPUI's; this resource adds only the icon group. The installer keeps using the same .ico, so the two cannot drift.
- **The tile is blue (`#1f6feb`) with a white M and a pale arrow**, replacing the dark `#1e1f22` tile that disappeared on the Windows 11 dark taskbar.
- **Two SVGs.** `app-icon.svg` is the full mark for 32 px and up; `app-icon-small.svg` is the same M without the arrow for 16, 20 and 24 px, where the two shapes merge. `scripts/make-icon.ps1` renders both into every size the shell asks for (16, 20, 24, 32, 40, 48, 64, 96, 256) as PNG entries, so the SVG stays the only artwork and no size is downscaled.
- **One source for the sizes**, so 20, 40 and 96 are supplied rather than left to Windows' downscaling.

### Options considered

| Question | Chosen | Rejected, and why |
| --- | --- | --- |
| Where the icon lives | Embedded in the exe | **Installer-only** (before): the exe, the portable ZIP, the file association and Add/Remove Programs stayed generic. **Runtime `WM_SETICON`**: changes the window only, not Explorer or the ZIP, and GPUI exposes no call for it, so it needs `windows-sys` code for less coverage. |
| Tile colour | Blue, white glyph | **Dark `#1e1f22` tile** (before): invisible on the dark taskbar, as the renders showed. **Transparent glyph**: needs one colour readable on light and dark backgrounds, and loses the app's shape at small sizes. |
| 16–24 px | Separate M-only art | **One M+arrow drawing**: merges into a white blob at 16–24. **A thinner arrow**: still sub-pixel at 16. **No arrow at any size**: drops the Markdown cue the large icon carries. |
| Rasteriser | `resvg` through an example, already in the tree via GPUI | **Committing a hand-made .ico**: nothing regenerates it from the SVG. **ImageMagick or Inkscape**: not installed, a machine dependency for one file. **sharp under Node**: Node is only for the notices. **Rendering in `build.rs`**: adds a rasteriser to every build for a file that changes rarely. |

### Evidence

- Contact sheets rendered from the .ico at 1x, 4x and 8x on light (`#f3f3f3`) and dark (`#202020`) backgrounds: the dark tile vanished on dark, and M+arrow merged at 16–24 px. The chosen art reads at 16 and keeps a clear gap between M and arrow at 32.
- After `cargo build`, `ExtractIconEx` on `target/debug/marky.exe` returns a 32x32 icon (M+arrow) and a 16x16 icon (M), so the resource links correctly next to GPUI's manifest.
- `assets/marky.ico`: 6 sizes, 7,955 bytes before; 9 sizes, 25,771 bytes after. The program grows by about the same and stays far inside the 22 MB target.

### Consequences

- Changing the mark means editing the SVGs and running `scripts/make-icon.ps1`; the generated .ico stays committed because `build.rs` needs it.
- A build dependency, not a runtime one: `npm run notices` covers normal edges, so its output does not change.
- Shortcuts and Add/Remove Programs pick the icon up from the exe with no registry change; the installer's own icon is unchanged.

## 2026-11-10: Enter continues Markdown lists

Context: typing `1. Apple`, Enter, `2. Oranges`, Enter should give `3. ` without typing it. The app's previous CodeMirror editor did this (`markdown()` binds Enter to `insertNewlineContinueMarkup`); the GPUI editor inserted a bare line break.

### Decision

- **Enter in a list item starts the next item**, always on, with no setting: an ordered item gets the next number with the same delimiter (`.` or `)`) and zero padding, a bullet the same bullet, a task item `[ ] `. The indent and the gap after the marker are kept. Text after the caret moves into the new item.
- **Enter on an empty item ends the list**: the marker is removed and the line is left blank.
- **Following items that continue the numbering are renumbered** in the same edit, so one Undo reverts the whole Enter. Renumbering stops at a number that does not follow on, a different delimiter, a line that is not indented under the list, or two blank lines, and looks at most 10,000 lines ahead.
- **Markers are read from the caret's line** with CommonMark's list-item rule (`src/editor/lists.rs`), not from the last parse. **Code, math and Mermaid blocks are excluded** using the last parse's blocks (`preview::in_code_block`).
- **Enter on the indent or the marker, or with a selection, is a plain line break.**

### Options considered

| Question | Chosen | Rejected, and why |
| --- | --- | --- |
| On by default, or a setting | Always on | **A setting**: the previous editor had no switch either, and an empty item's Enter is the way out. A setting needs a field, a reader, a control and a save (AGENTS.md); add one only if someone asks to turn it off. |
| Where list markers are recognised | Text rule on the caret's line | **The last parse's spans or blocks**: the parse runs only after typing pauses, so a line inserted a moment ago (by the previous Enter) has no spans and the second Enter in a row would not continue. AGENTS.md asks the panes to share the parser's rules; the marker rule is CommonMark's own and the tests pin the cases where text only looks like a list (`-5`, `*emphasis*`, `2023.5`, `- - -`). |
| Code fences | Excluded via the last parse's blocks | **No exclusion**: Enter after `- removed` in a diff fence would add `- `. **Scanning upward for fences**: costs time in proportion to the lines above on every Enter. The parse can trail a fence typed a moment ago; that only affects the first Enter after typing the fence. |
| Renumbering later items | Renumber items that continue the sequence | **Leave numbers**: inserting mid-list would leave `2.` twice in the source, although Markdown renders it in order. **Renumber every following item**: would overwrite numbers a writer chose on purpose (`7.` after `2.`). |
| Empty item | Remove the marker, keep a blank line | **Outdent a nested item first** (some editors): more behaviour to learn for one level of nesting; Shift+Tab already outdents. |
| Shift+Enter | Unchanged (the same as Enter in the editor) | **A plain line break on Shift+Enter**: needs a new action, binding and menu entry; not asked for. Revisit if a plain break inside a list is wanted. |

### Evidence

- `lists.rs` tests: numbers, `)` delimiters, zero padding and 9 → 10; bullets, nested indent and tasks; empty items ending the list; splitting an item; renumbering with nested lines and a blank line, and where renumbering stops; text that only looks like a list. `preview.rs` tests that a fence's lines, and only those, count as code.
- `scripts/e2e.ps1`: types `1. Apple`, Enter, `Oranges`, Enter, Enter into an Untitled tab and expects `1. Apple\n2. Oranges\n`.

### Consequences

- A paragraph line that happens to start with `1. ` or `- ` continues as a list on Enter, as in CommonMark, where it is a list.
- Blockquotes (`> `) are not continued; that would be a separate rule.

## 2026-11-10: Main-thread quick wins from the performance audit

Context: a read-through of the code for work on the main thread that grows with the document or waits on the disk. The current budgets have room (typing p95 2.9 ms against 20 ms), so the aim was to remove risks that show on large files, slow disks and many images or formulas, without moving any budget. The findings not done here are in `TODO.md` under "Performance audit (10 Nov 2026)", with the order they should be taken in.

### Decision

- **Saves run on a background thread, one per document at a time.** Save, auto-save and Save As snapshot the rope (cheap), write it with `files::write` on the background executor, and mark the document saved when the write finishes, at the undo step the snapshot was taken (`Buffer::save_point`, `mark_saved_at`). The save point ends the typing group, so a keystroke made during the write keeps the tab dirty. A save asked for while one is running is queued (the latest target wins) and runs next.
- **Closing waits for a running save**, polling every 15 ms, then asks `may_close` again.
- **The external-change check skips a document while Marky's own save to it is running**; the save records the new mtime when it finishes.
- **The recent list is written in the background, and not at all when the path is already first** (every auto-save of the same file). `store::push_recent` holds a lock across its read, change and write.
- **Recovery snapshots take ropes on the main thread and make text on the writing thread.** One helper decides whether anything changed, for the 30-second write and the write on close.
- **Find updates matches per edit.** An edit re-searches only the lines it replaced and shifts later matches (`buffer::splice_matches`). A changed query, a multi-step undo or redo, and a query containing a line break still search the whole document.
- **The preview's links and the outline's headings are gathered on the parse thread** and stored on the document with the blocks they came from.
- **Image paths are cached for 2 seconds, up to 1,000 entries,** per (folder, path as written). A missing image is cached too.
- **Formula layout gets 8 ms per frame after the first frame.** Formulas over the budget show their TeX for a frame and the view asks for another frame. The first frame has no budget.
- **`rust-version = "1.91"`** in `Cargo.toml`, because `str::floor_char_boundary` replaces two hand-written helpers.

### Options considered

| Question | Chosen | Rejected, and why |
| --- | --- | --- |
| Where saves run | Background thread, one in flight per document, later requests queued | **Main thread** (before): `sync_all` plus rename, then a second synced write of `recent.json`, ran inside the frame after a typing pause, tens of ms on OneDrive, HDDs or with antivirus. **Unlimited concurrent saves**: two writes of one file could finish out of order and leave the older text on disk. **Dropping `sync_all`**: gives up the old-or-new-never-torn guarantee that `killed_mid_save_leaves_old_or_new_content` tests. |
| When the tab turns clean | When the write finishes, at the snapshot's undo step | **When the save is requested**: a failed write would show a clean tab with nothing on disk. **Mark the newest step**: text typed during the write would show as saved. |
| Closing during a save | Poll every 15 ms until no save runs, then ask again | **`futures::Shared` on the save task**: a new direct dependency for a wait of a few ms. **A synchronous save on close**: would race the background write to the same file. **Close at once**: the user could lose the save they just asked for. |
| Find while typing | Re-search the edited lines, shift the rest | **Search everything in the background after a pause**: highlights and Replace would use stale offsets until it finished. **Search the rope's chunks without copying**: a query can span a chunk boundary; worth doing for query changes (in `TODO.md`), not needed per keystroke. |
| Links and headings | Gathered by the parse | **Memoise on the main thread by blocks pointer**: still walks every block once per parse on the main thread, and the parse thread already holds them. |
| Image paths | 2-second cache in the view | **Resolve in the parse**: the parse does not know the folder, and Save As would need a re-parse. **Cache without expiry**: an image saved next to the document after it was referenced would never appear. **Invalidate from the file watcher**: it watches only the document's folder, not image subfolders. |
| Formulas on screen at once | 8 ms budget per frame, none on the first frame | **Lay formulas out on a background thread, as diagrams are**: reverses the 7 Nov choice that formulas appear in the first frame (start-up with 48 formulas unchanged, memory lower). **No budget**: a page of new formulas at about 1 ms each blocks the frame. 8 ms is half a 60 Hz frame, leaving the rest for layout and paint. |
| Clippy's `type_complexity` on the image cache | Name the key and value types (`Source`, `Resolved`) | **`#[allow]`**: the names also say what the map holds. |
| Clippy's `too_many_lines` (not enabled in CI) | Left for the view split in `TODO.md` | **Split long functions now**: `render_line` and `blocks_with` would be cut by line count, not by responsibility; the split by subsystem fixes both. |
| Toolchain | `rust-version = "1.91"` only | **Pin `rust-toolchain.toml` now**: CI uses stable and the budgets were last measured on it; pinning is in `TODO.md` with the next benchmark run. |

### Evidence

- Clippy clean with `-D warnings`; 90 tests pass, four new: find matches spliced after edits equal a full search, typing during a background save keeps the document dirty, line ranges exclude the newline, and a spent frame budget defers new formulas but not cached ones.
- Release build: `marky.exe` 21.09 MB (21.07 MB before).
- `scripts/e2e.ps1`: 42 pass, 4 documented skips, 0 fail, including File > Save keeping BOM and CRLF, undo and redo around a save, Open Recent, and auto-save writing and leaving the tab clean.
- `bench.ps1` and `bench-large.ps1` have **not** been run since; the numbers in the README are from 7 Nov.

### Consequences

- The dirty marker clears a few milliseconds after Save, when the file is on disk, not when the key is pressed. A failed save leaves the tab dirty and shows the error in the status bar.
- An external change that lands while Marky is writing the same file is not noticed until the next change event for it.
- Discarding a tab while its save is running drops the save task; the file holds either the old or the new text, never a torn mix.
- Not covered by the e2e harness: closing during a running save, and the formula placeholder (the budget is rarely spent on a fast machine). Both are short, timing-dependent paths.
- A new main-thread cost must be weighed against these choices: do not move saves, recent-list writes or recovery text back onto the main thread, and do not search the whole document per keystroke.

## 2026-11-07: Mermaid moves into marky.exe

Context: the helper program kept the main executable under the previous 12 MB limit, but it added a second file to build, sign, install and supervise. The limit was raised so one executable can carry every Mermaid diagram type.

### Decision

- `merman` is linked into `marky.exe` with all diagram types and the Cytoscape layout.
- The `marky-diagrams.exe` helper and its JSON-line protocol are removed. `diagrams.rs` renders on the background thread with a renderer cached per theme per worker thread, and rasterises the SVG itself so unused bitmaps are dropped with the rest of the preview's images.
- The program budget becomes **22 MB target / 24 MB hard**.

### Evidence

- Release build: `marky.exe` is **21.07 MB**, within the new hard limit.
- Installer 6.27 MB and portable ZIP 8.78 MB; both are smaller than the two-program builds because the duplicated runtime and metadata are gone.
- Clippy clean, 84 tests pass, e2e 42 pass / 4 documented skips / 0 fail, including the Mermaid image check.
- Same session, `scripts/bench.ps1`: start 450 ms, memory 17.5 MB after 10 s, typing p50 1.8 / p95 2.9 ms, preview 31 ms.

### Consequences

- A panic in merman now ends Marky: release builds use `panic = "abort"`, so `catch_unwind` cannot contain it, and the helper's crash isolation is gone. Recovery snapshots bound the loss to 30 seconds of typing. `truncated_diagrams_never_panic` renders every prefix of twenty diagrams, one per diagram family, in both themes (and `truncated_tex_never_panics` does the same for RaTeX), so a panic on half-typed input fails a test instead of a user's session. Switching to `panic = "unwind"` with `catch_unwind` around the renderer is the alternative if a panic is ever reported; it costs unwind tables in the program and needs a size measurement first.
- One executable to build, sign, install and run; no helper process to start, time out or restart.
- Mermaid's roughly 10 MB is always in the program, whether a document has a diagram or not. Idle memory and startup are unchanged within noise (17.5 MB and 450 ms).
- The 15 MB figure considered first was not enough: all diagram types add about 10 MB to the 11.35 MB program. The measured 21.07 MB sets the 24 MB hard limit.

## 2026-11-07: The GPUI prototype becomes Marky; the previous shell and webview are removed

Context: step 6 of [docs/gpui-migration.md](docs/gpui-migration.md). Steps 1–5 had brought the prototype to feature parity, but the installer and CI were still the previous shell's. Removing the previous shell without them would have left no shippable path, so the packaging port and the removal were done together.

### Decision

- `gpui-prototype/` moves to the repository root as `marky`; the previous shell's Rust layer, the TypeScript frontend, Vite, Vitest, the browser stand-in and its dependency are deleted.
- The Rust file modules (`files`, `allowlist`, `diagnostics`, `store`, `watcher`) move into `src/`; `allowlist::link_target` now serves preview links, and the rest of the user-chosen-path gate is gone with the webview.
- The release pipeline is re-pointed at the new programs: `installer/marky.nsi` and `scripts/build-installer.ps1` build a per-user NSIS installer carrying `marky.exe` and `marky-diagrams.exe`; `scripts/package-portable.ps1` makes the portable ZIP; `check-size`, `build-signed`, `release`, the winget manifests, CI and the benchmark workflow use the root `Cargo.toml`.
- `Cargo.toml` becomes the version source; `package.json` remains only for the notice generator.
- Settings, recent files and the single-instance lock use `%APPDATA%\dev.marky.editor`; recovery and the log use `%LOCALAPPDATA%\dev.marky.editor`. The old prototype folder is read once for settings and never written.

### Options considered

| | Keep the previous shell | Remove now, packaging later | **Remove with packaging** |
| --- | --- | --- | --- |
| Shipping app | Two apps to maintain | No installer or release path | One app, one pipeline |
| Risk | The GPUI app stays a prototype | Broken releases between steps | Larger single change, verified end to end |
| Chosen | | | **Yes** |

### Evidence

- `cargo clippy --workspace --all-targets -- -D warnings`, `cargo test --workspace` (85 passed) and `cargo build --release --workspace` pass.
- End-to-end smoke test: 43 pass, 4 skipped, 0 fail. The skips are unchanged native-dialog, OS drag and IME cases.
- Same machine, release build, `scripts/bench.ps1`: start 465 ms (five runs), memory 16.9 MB after 10 s, typing p50 1.8 / p95 2.8 ms, preview 30 ms.
- Sizes: `marky.exe` 11.35 MB, `marky-diagrams.exe` 10.39 MB, installer 6.53 MB, portable ZIP 9.11 MB.

### Consequences

- The app no longer needs WebView2, Node or a frontend build at runtime or install time. Node remains only for `npm run notices`.
- The installer is 0.53 MB over its 6 MB target because it carries both programs; it stays under the 10 MB hard limit. The program remains over its 8 MB target and under the 12 MB hard limit, as accepted on 6 Nov.
- Window geometry is now saved by GPUI itself (`window.json`), not by the previous shell; the settings and data folders are the app's own rather than a prototype's.
- GPUI's pre-1.0 API churn is now the shipping app's problem, not a prototype's. IME reconversion is still blocked upstream.
- The migration document keeps its historical `gpui-prototype/` paths; they describe the state before this move.

## 2026-11-07: GPUI moves to Zed's main at 9a8ab54

Context: the 6 Nov entry below pinned GPUI at `b77ec90` because Cargo seemed to resolve `gpui_platform`'s `gpui` to the stub package in Zed's `tooling/lints/test_fixture` on every later commit. On 7 Nov 2026, while a report to Zed about that was being drafted, the failure did not come back. This entry supersedes the 6 Nov one's choice of commit; its reasons for using Zed's repository at all still hold.

### Decision

- `gpui` and `gpui_platform` come from Zed's repository at **`9a8ab54`**, `main` on 6 Nov 2026 (four months after `b77ec90`).
- No report to Zed: it would have described a failure that cannot be shown.

### Evidence

- A new project depending on both crates resolves them to the real `gpui` 0.2.2, not the 0.0.0 stub, at `78fde14` (the commit that failed on 6 Nov) and at `9a8ab54`; so does the prototype's whole manifest. The 6 Nov failure had another cause, perhaps the prototype's existing lockfile. The fixture is still in Zed's repository.
- The port took one change: key bindings written `secondary-…` now panic in `KeyBinding::new`, because GPUI resolves `secondary` only when told the host OS. They are `ctrl-…` now (Marky is Windows-only, where `secondary` was Ctrl), and a test builds every binding so a change like it fails a test instead of the release build, which closed before showing its window.
- Clippy is clean and all 66 tests pass. In the window, the editor, preview, math, diagrams, menus, settings, keyboard focus and the UI Automation tree (including the editor's text pattern) behave as on `b77ec90`.
- Same session, `typical.md`, two rounds of five runs:

| Build | Start (median) | Memory | Program |
| --- | ---: | ---: | ---: |
| `b77ec90` | 506 / 500 ms | 16.6 / 16.6 MB | 11.04 MB |
| **`9a8ab54`** | 499 / 512 ms | 16.2 / 16.3 MB | 11.21 MB |

  Typing was not measured: the benchmark types into whatever window is in front.

### Consequences

- **Program size 11.21 MB** with step 4's chrome and accessibility, the rest of the preview's syntax and this GPUI: under the README's 12 MB hard limit, 3.2 MB over its 8 MB target. The diagram helper is 10.39 MB.
- Cascadia Code's ligatures now show in the editor (`-->` as an arrow). The app shows them too: Chromium enables them and its CSS does not turn them off.
- Still no `WM_IME_REQUEST` handling in GPUI's Windows backend, so IME reconversion stays out of reach.
- The pin moves again only with a build, the tests, a start-up measurement and an entry here.

## 2026-11-07: Math is ported with RaTeX; Mermaid diagrams move to an on-demand helper with merman

Context: step 3 of [docs/gpui-migration.md](docs/gpui-migration.md), whose "Step 3: math and diagrams without JavaScript" section has the full research. Both were built on 7 Nov 2026.

### Decision

- **Math: RaTeX in the main program.** Inline `$…$`, display `$$…$$` and ```` ```math ```` fences render in the preview as SVG drawn by GPUI, in the theme's text colour. Broken TeX shows its source and the error, as the app does.
- **Diagrams: merman in a separate helper program**, `marky-diagrams.exe`, with all 34 diagram types and the Cytoscape layout. The main program runs it only when a document has a ```` ```mermaid ```` fence, as the app loads Mermaid only then, and draws the SVG it returns. Mermaid's `htmlLabels` is set to false, so every label is SVG text that GPUI can draw.
- No JavaScript engine, as the migration doc requires.

### Options considered

| | Port in the main program | Port in a helper program | Drop |
| --- | --- | --- | --- |
| Math (RaTeX, +3.0 MB) | **Chosen**: formulas are common and inline, so a process round trip per document would delay them | Keeps the main program small, but every math-heavy page waits on the helper | Shows TeX source |
| Diagrams (merman, +6.85 MB for 7 types, +10.2 MB for all 34) | Breaks the 12 MB hard limit | **Chosen**: size goes to the installer; cost only when a document has a diagram | Shows Mermaid source |

### Evidence

Spike, 7 Nov 2026: seven diagram types render in 0.1–2.6 ms each with merman 0.9.3 and draw correctly with resvg 0.46 (GPUI's SVG renderer) once `htmlLabels` is false; formulas render like KaTeX in 0.4–1.2 ms with RaTeX 0.1.15. Sizes are added to an empty program built with the prototype's release profile.

### Consequences

- **Program size: 10.87 MB measured** with math built in (RaTeX added 1.99 MB, less than the 3.0 MB it adds to an empty program, because the prototype already links much of what it needs). Over the README's 8 MB target and under its 12 MB hard limit; choosing RaTeX accepted this, and it replaces the 8.88 MB accepted with the GPUI pin.
- The helper is a second program to build, sign and ship: **`marky-diagrams.exe`, 10.35 MB measured**, in `gpui-prototype/diagrams/`. The main program stays at 10.91 MB. Starting it and getting the first answer takes about 50 ms; it holds 2.9 MB while running.
- One process serves every diagram, one JSON line per diagram, so a diagram that crashes it fails alone (the helper is restarted once). It exits after a minute without a request instead of staying for as long as a document with diagrams is open: diagrams are cached, so it is needed again only when one changes, and an idle prototype then holds no second process.
- A diagram's bitmap costs more memory than the helper (three larger diagrams: 44.6 MB in all, against 16.4 MB without diagrams). GPUI keeps an SVG image's bitmap until it is dropped, so the prototype makes formula and diagram bitmaps itself and drops those no open document contains (`bitmaps.rs`); before that, editing one formula could leave over 100 MB behind. See the migration doc.
- Diagram output differs slightly from Mermaid.js: edge-label backgrounds sit a little off and long class names can overflow their box.

## 2026-11-06: The GPUI prototype uses GPUI from Zed's repository, pinned at b77ec90

Context: [docs/gpui-migration.md](docs/gpui-migration.md), `gpui-prototype/Cargo.toml`.

### Decision

- `gpui` and `gpui_platform` come from `https://github.com/zed-industries/zed` at commit **`b77ec90`** (3 Jul 2026), instead of the crates.io release 0.2.2. Both crates use the same commit.
- Move early: every feature written against 0.2.2 was more to port later.
- The pin moves only on purpose, with a build, the tests and a start-up measurement, and an update to this entry.

### Why this commit and not the newest

The newest `main` (`78fde14`, 6 Nov 2026) does not build as a Git dependency. Zed #58496 (3 Jul 2026) added `tooling/lints/test_fixture`, a workspace with stub packages named `gpui` (0.0.0) and `gpui_shared_string`. Cargo loads every package in a Git dependency's repository, keeps both `gpui` packages because their versions differ, and resolves `gpui_platform`'s `gpui` to the stub. It fails with "gpui does not have feature windows-manifest"; the version (0.46.0) and feature list it prints belong to `usvg` and mislead. `b77ec90` is the commit just before #58496, and it already has what the move is for:

- one Direct3D device instead of two (Zed #49001, 12 Feb 2026)
- AccessKit (Zed #56065, 27 May 2026)
- the `gpui` / `gpui_platform` split and the current API up to July

### Options considered

| Option | For | Against |
| --- | --- | --- |
| Stay on crates.io 0.2.2 | Nothing to change | Two Direct3D devices (~185 ms), no AccessKit, an API that trails Zed by about a year |
| **Zed Git, pinned at `b77ec90` (chosen)** | Zed's own source; all three gains | Four months behind `main`; Cargo downloads the whole Zed repository (about 540 MB, 17 minutes here) |
| Zed Git at the newest commit | Current API | Does not resolve (the fixture above) |
| `gpui-pre` crates.io snapshots (what gpui-kit uses) | Current, small download | Published by a third party (`huacnlee`), not Zed |
| Zed as a Git submodule with path dependencies | Any commit, no resolution clash | A second 540 MB checkout in the repository, and machine-specific paths |

### Evidence

Same session, i5-9300H, `typical.md`, medians of 5 runs:

| Build | Start | Memory | Typing p50 / p95 | Program |
| --- | ---: | ---: | ---: | ---: |
| Prototype on GPUI 0.2.2 (earlier session) | 641 ms | 17.0 MB | 1.4 / 2.7 ms | 8.42 MB |
| **Prototype on Zed `b77ec90`** | **474 ms** | 16.3 MB | 1.4 / 2.4 ms | 8.88 MB |
| Marky 0.3.3 | 810 ms | 102.1 MB | | 6.74 MB |

Start-up phases moved as the profile predicted: GPUI's platform set-up dropped from about 600 to about 400 ms. Start is now 41% faster than Marky, against 25% on 0.2.2. The port took two changes: `gpui_platform::application()` replaces `Application::new()`, and `window.focus` and `on_window_closed` gained a `cx` and a window-id argument. Clippy is clean and all 32 tests pass.

### Consequences

- **Program size: 8.88 MB**, 0.46 MB more than on 0.2.2 (AccessKit and the newer platform code) and 0.88 MB over the README's 8 MB target. **Accepted on 6 Nov 2026**; this supersedes the 8.42 MB accepted for highlighting and is the written acceptance the migration gate asks for.
- The pin cannot move past `b77ec90` until Zed excludes the test fixture from its repository's packages (or renames the stubs). Reporting it upstream would unblock this.
- Cargo keeps the Zed checkout in `~/.cargo/git` (about 0.9 GB with its history).
- API reference for the pin is the source in Cargo's checkout; docs.rs only covers 0.2.2.

## 2026-11-06: Code highlighting in the GPUI prototype uses tree-sitter, with nine grammars

Context: [docs/gpui-migration.md](docs/gpui-migration.md). This applies to `gpui-prototype/`, not the shipping app, which keeps CodeMirror's Lezer parsers.

### Decision

- **tree-sitter** highlights code in fences, in both the editor and the preview, as Zed does. Each fence is highlighted once per change; both panes read the same cached result, so they always agree.
- The default build includes **nine grammars**: Bash, CSS, Go, HTML (with its embedded CSS and JavaScript), JavaScript (with JSX), JSON, Python, TOML and YAML.
- **TypeScript, C and Rust are left out** of the default build. ```` ```ts ```` and ```` ```tsx ```` fences use the JavaScript grammar, which colours everything except type annotations. C and Rust fences stay plain.
- Each grammar is a Cargo feature (`lang-bash`, `lang-rust`, and so on), so a language is added or removed with a flag, for example `cargo build --release --features lang-rust`, without code changes.
- Markdown syntax in the editor (headings, emphasis, code spans, links, quotes, list markers, fences) comes from the same pulldown-cmark parse the preview uses, with no extra dependency. Colours are the app's `--hl-*` light and dark pairs from `styles.css`.

### Options considered

| Option | For | Against |
| --- | --- | --- |
| syntect (Sublime grammars) | 50+ languages in about 1–1.5 MB (estimated, not built) | Regex-based and slower; not what Zed uses |
| **tree-sitter (chosen)** | Accurate, fast, incremental; Zed's approach and grammars | Every grammar is compiled C that adds to the program |
| Markdown syntax only | No size cost | Code in fences stays plain, unlike the app |

### Evidence

Measured on 6 Nov 2026 (i5-9300H, release profile matching the previous shell):

- The prototype was **4.49 MB** before highlighting. With all twelve grammars it was **12.78 MB**, over the README's 12 MB hard limit for the program.
- The compiled grammars add about half their static-library size. Library sizes: TypeScript and TSX 5.79 MB, Bash 2.76, Rust 2.29, C 1.37, Python 1.02, JavaScript 0.92, the tree-sitter runtime 0.92, Go 0.52, YAML 0.46, CSS 0.31, HTML 0.08, TOML 0.08, JSON 0.02.
- The chosen set was estimated at about 8.0 MB and **measured at 8.42 MB**: 0.42 MB over the README's 8 MB target for the program, and under its 12 MB hard limit. Highlighting adds 3.93 MB to the 4.49 MB prototype; the app's program is 6.74 MB.
- **Accepted on 6 Nov 2026: 8.42 MB**, rather than dropping Go and YAML (about 0.5 MB together) to get under 8 MB. This is the written acceptance the migration gate asks for when the program exceeds the target.

Speed with the chosen set, `gpui-prototype/bench.ps1`, medians of 3 runs, on files with about 1,500 fences per MB (Bash, JavaScript, JSON and Rust):

| File | Start | Memory | Typing p50 | Preview after typing stops (parse) | Before highlighting |
| --- | ---: | ---: | ---: | ---: | --- |
| 5 KB (`typical.md`) | 641 ms | 17.0 MB | 1.4 ms | 32 ms (0.2 ms) | unchanged |
| 1 MB | 644 ms | 34.4 MB | 1.6 ms | 205 ms (41 ms) | 29.4 MB, 100 ms (22 ms) |
| 4 MB | 679 ms | 83.4 MB | 1.6 ms | 324 ms (159 ms) | 68.4 MB, 251 ms (92 ms) |

Start-up and typing do not change: grammars are compiled on first use, on the background thread. Large files pay in the background parse and in memory for the colour spans. Marky 0.3.3 takes 475 ms (1 MB) and 1,426 ms (4 MB) to update its preview.

Sets that were weighed: dropping only TypeScript (~9.9 MB), TypeScript and C (~9.2 MB, keeps Rust), and TypeScript, C, Rust and Bash (~6.7 MB, leaves shell fences plain, which are common in READMEs).

### Consequences

- Rust and C code in fences is plain, and TypeScript types are not coloured, until the build budget allows them or grammars load at run time (Zed loads grammars as WebAssembly extensions; that would move their size out of the program and into separate files).
- `tree-sitter-highlight` 0.27 lets the **later** pattern win when several capture the same node. Queries are joined general first and specific last (JavaScript, then TypeScript, then JSX), and the JSON key pattern is repeated at the end, because tree-sitter-json 0.24's query was written for the older first-wins rule. Re-check key colours after upgrading any grammar.
- Adding a grammar back is a size decision: measure the program with the feature on and record the result here.

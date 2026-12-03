# Vercel for Herdr

Vercel is a pure-neutral dark workspace combining Apple's SF Pro / SF Mono typography, crisp hairlines, and Vercel blue focus accents with Herdr 0.1.19's unified sheet architecture. Active tabs flow directly into an elevated `#161616` sheet over a `#0a0a0a` chrome frame, with Spaces and Agents on the left, terminals in the center, and bare Files and Changes panels available on the right.

![Vercel layout with two split terminals and an optional gradient background](preview.png)

## What you see

- A `268 px` sidebar on a `#0a0a0a` chrome frame, with a `46 px` top bar, **Search or run** trigger, Spaces and Agents lists separated by a resizable `1 px` `#262626` divider (`#60a6fa` on hover/drag), and a compact `32 px` footer for machine switching and Settings.
- A `46 px` tab strip where the `35 px` active tab (`#161616` with `9 px` concave feet) merges seamlessly into the rounded terminal sheet below and adapts to full-screen `program_background` colors. Includes the `+` new-tab menu and responsive **Files** and **Changes** buttons.
- A unified `#161616` terminal sheet (`11 px` rounded corners cut against `#0a0a0a`, `8 px` outer right/bottom margins, and an `8 px` left margin when the sidebar is hidden) with a `32 px` pane header showing the running program, folder, and git branch (`folder · branch`). Split panes are separated by a `1 px` `#262626` hairline, use a `1 px` `#60a6fa` focus border (`focus_lone: false`), and fade unfocused splits with a `0.15` veil. Terminal text is `14 px` SF Mono (`400`) with `[6, 18]` padding; the rest of the interface uses SF Pro.
- Bare **Files** and **Changes** panels (`368 px` wide when opened, resizable `280–900 px`) sharing the sheet with a `1 px` `#262626` divider.
- No bottom status row: live agent counts and `Needs you` counters sit directly in the **Agents** heading.

## How it behaves

- Select a space or tab to show its terminals. Click the sidebar button to fold the sidebar to a compact rail or hide it completely (configurable under **Settings › Look › Sidebar button**).
- Configure **Pane gaps** (`Off`, `4`, `8`, or `12`), **Space marks** (`Color` dots or `Letter` badges), **Sidebar button** (`Fold to rail` or `Hide`), and **Helpers** (`Show` or `Folded`) directly in **Settings › Look**. Choosing a pane gap switches from a single unified sheet to individually rounded pane cards (`11 px` corners, `1 px` `#262626` borders) over `#0a0a0a` chrome.
- Hover a pane header to split, zoom, or close that pane; drag the top-center grip to move panes or drag split boundaries to resize them.
- Working agents have amber (`#f5a623`) spinners. Blocked agents use red (`#ff7777`) and show a **Needs you** badge. Newly finished agents use blue (`#60a6fa`) dots. Idle agents use muted gray (`#888888`).
- Optional companion mods from [gridness/herdr-mods](https://github.com/gridness/herdr-mods) (`terminal-background`, `agent-limits`, `agent-spinner`, `tab-drag`, `random-sounds`) work with this layout.

## Built from

- `layouts/vercel.json` starts with Herdr 0.1.19's `main` layout (`cloned_from: { name: "main", version: "0.1.19" }`). Uses `sheet-side` (`top`, `spaces`, `agents`, `foot`) for the sidebar, `sheet-tabs` for the connected tab bar, `sheet-pane` (with `program_background: true`) for pane headers, bare `files` and `changes` (`props.bare: true`) for the right panel, and root `options` for **Settings › Look**. The workspace center uses the `main` block with `content.tab: "active"`.
- `themes/vercel-geist.json` supplies the terminal's 16 ANSI colors and Herdr's pure-neutral dark UI tokens (`#0a0a0a` chrome desk → `#161616` elevated sheet, `#ffffff0f` hover, `#ffffff18` selected, `#262626` opaque hairlines so `corners` work with or without terminal background images). Copy it into `~/.config/herdr-app/themes/` and `layouts/vercel.json` into `~/.config/herdr-app/layouts/`. The root theme is locked to `vercel-geist` in both system appearances.

## Watch out

- Requires Herdr 0.1.19 or later for `sheet-side`, `sheet-tabs`, `sheet-pane`, `corners`, bare `files`/`changes`, and layout `options`.
- `terminal_opacity` defaults to `1` so full-screen programs can tint the pane header and active tab via `program_background`. Enabling an image with the optional [Terminal background mod](https://github.com/gridness/herdr-mods/tree/main/terminal-background) lowers opacity to `0.68`, which disables `program_background` while the wallpaper is active.

## Done when

- Switching to **Vercel** shows the `#0a0a0a` chrome / `#161616` elevated sheet contrast, connected active tab with smooth concave feet, SF Pro / SF Mono fonts, and `#60a6fa` split focus border in both system appearances.
- **Settings › Look** exposes **Pane gaps**, **Sidebar button**, **Space marks**, and **Helpers**, and each option updates the layout cleanly.
- Tabs, split panes, bare **Files**, and bare **Changes** work through standard Herdr controls with zero errors in `herdr-app status`.

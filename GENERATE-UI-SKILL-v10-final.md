---
name: qmas-generate-ui-to-figma
description: 'Workflow skill for generating QMAS UI pages into Figma from Claude design HTML. TRIGGER THIS SKILL WHENEVER: (1) user asks to generate/create/搬/整 a UI page into Figma from an HTML file, Claude design link, or claude.ai/design share; (2) user says "generate ui to figma" or gives a .html file + a Figma file link; (3) user asks to add screens/pages/states to the QMAS Figma file. This skill is the ORCHESTRATION layer — it works TOGETHER with the qmas-design-system skill (v14.1+), which stays MANDATORY for all token/component rules. This skill defines HOW to run the generation job: parse source → analyze states → build one frame per state → audit → screenshot proof. This is an ADD-ON that applies ONLY when the workflow ends in Figma — always used TOGETHER with qmas-design-system (which governs all tokens / components). If the UI is being built to stay in Claude Code or a Claude design / artifact and is NOT going into Figma, you do NOT need this skill — just qmas-design-system.'
---

# Generate UI To Figma — QMAS Workflow (v7)

## ⚠️ MANDATORY — App Shell / Nav & Top-Bar Icons (overrides conflicting icon guidance below)

**Header + Left Nav are NOT free-form Ant Outlined icon work.** Canonical source: [nev and top bar](https://www.figma.com/design/T9HItYJ1nxXEJPiVF5xdxM/Ant-Design-System---v6--QMAS-?node-id=13471-308). Composed references: [Shell / Collapsed](https://www.figma.com/design/T9HItYJ1nxXEJPiVF5xdxM/Ant-Design-System---v6--QMAS-?node-id=13475-427) · [Shell / Expanded](https://www.figma.com/design/T9HItYJ1nxXEJPiVF5xdxM/Ant-Design-System---v6--QMAS-?node-id=13475-531).

1. **Import the existing Header + Sider** (`importComponentByKeyAsync` with the verified Header/Sider keys already listed below, or clone live instances). **Do not rebuild** the shell by composing generic `Outlined/<name>` icons from `↪ Assets`.
2. **Nav / top-bar glyphs** = local v6 components in [qmas icon](https://www.figma.com/design/T9HItYJ1nxXEJPiVF5xdxM/Ant-Design-System---v6--QMAS-?node-id=13471-217) (node `13471:217`), exact names: `home`, `supplier  & factory`, `Product Mgt`, `Testplan`, `Product Testing`, `QC inspeciton`, `Internal QC`, `Factory audit`, `Doc review`, `Icon` (= PO DoC ship), `message`, `notification`, `setting`, `qna`. **Never** v2.1 `Icon/Base`, arbitrary Outlined substitutes, emoji, or approximated SVG.
3. **Only Ant Outlined exceptions in the shell:** hamburger = `Outlined/menu`; avatar glyph = `Outlined/user`.
4. The **Icon discovery → `Outlined/<name>`** gotcha below applies to **page content** (inputs, buttons, alerts, etc.) — **not** to Header / Left Nav / top-bar utility icons. If qmas icon assets are unavailable, **flag explicitly**; never silently substitute. Do not invent component keys.
5. **Pre-delivery visual check (collapsed + expanded):** glyph identity, order, size, colour, selected/idle states vs the nev-and-top-bar references. Conflicts → **this rule wins** (same as design-system Rule 10).

You are converting a **Claude-designed HTML page** (standalone bundler export) into **Figma frames** inside the QMAS product file. The `qmas-design-system` skill governs every token/component decision; THIS skill governs the workflow: source parsing, state enumeration, page layout, and QA.

Working file for Product Screening: `pTcXxElQecZ60nxyuXygbj`. Token library: `T9HItYJ1nxXEJPiVF5xdxM`.

---

## STEP 1 — Parse the source HTML (never screenshot-guess)

Claude design standalone HTMLs are bundler-wrapped. The real app lives inside:

```
<script type="__bundler/template">  → JSON string of the real HTML
  └─ inside it: <script type="text/babel">  → the React JSX source
```

Extract with Python (strip `data:` URIs first — files are ~2 MB of embedded assets):

```python
import re, json
html = open(path, encoding='utf-8').read()
template = json.loads(re.search(r'<script type="__bundler/template">(.*?)</script>', html, re.S).group(1))
jsx = re.search(r'<script type="text/babel"[^>]*>(.*?)</script>', template, re.S).group(1)
```

**The JSX is the single source of truth** for layout values, copy text, token usage (`var(--color-*)`, `var(--text-*)`), and the state machine. Read it fully before building. A browser preview is optional; the JSX is not.

---

## STEP 2 — State analysis (MANDATORY before building)

> Marco's core requirement: **1 UI page = one frame PER distinct UI state**, not just the happy path.

Read the JSX `useState` variables and conditional renders. Enumerate every visually-distinct state, then present the analysis as a table (trigger → UI change) BEFORE building. Standard state checklist — check each against the source:

| State | Look for in JSX |
|---|---|
| **01 Default** | initial `useState` values (note pre-seeded values!) |
| **02 Filled / Ready** | all inputs valid, checkboxes checked |
| **03 Validation Error** | field-level `errors` object → red border (`Status=error` variant) + red `Small/Regular` message bound to `colorError` under EACH failing field; layout shifts down |
| **04 Server / Auth Error** | `authError`-style banner → Alert component `Type=Error`, fields NOT red — different error layer than 03 |
| **05 Loading / Submitting** | `submitting` flag → button label swap + `Disabled=True` on inputs/checkbox (QMAS Button has NO loading variant — use Disabled + label e.g. "Signing In…") |
| **06 Success** | success Alert / redirect — build only if user wants it |
| Empty / zero-data | list pages: empty table state |
| Overlays | Modal / Drawer → separate frame with shell underneath (design-system Rule 10) |

Trim to the states that matter (5 is typical for a form page). Micro-states (hover, focus, password-eye toggle) fold into an existing frame or skip — they live in the component library already.

**Frame naming: `PageName / 0X StateName`** — e.g. `Login / 03 Validation Error`.

---

## STEP 3 — Build the base frame (default state)

1. Frame 1440×900 (taller only if content demands), named `PageName / 01 Default`.
2. Page canvas fill: **Marco prefers `geekblue/1` (#F0F5FF)** over grey `colorBgLayout` — bind the variable, key `c67baee30b6e07c4393308c1baf141247392112d`. Login/auth pages: white `colorBgContainer` full-bleed, NO app shell (design-system Rule 10 exception). All other pages: Header + Sider required — **import the existing shell components**; do **not** rebuild Left Nav / top-bar icons from generic `Outlined/<name>`. Shell glyphs = [qmas icon](https://www.figma.com/design/T9HItYJ1nxXEJPiVF5xdxM/Ant-Design-System---v6--QMAS-?node-id=13471-217) per the top MANDATORY rule / design-system Rule 10.
3. Reuse, don't rebuild: **clone the QMAS logo from an existing Header instance** on the page rather than re-drawing.
4. Bind text styles / color variables by harvesting from existing nodes on the page (`getStyleByIdAsync` / `getVariableByIdAsync` on bound nodes) — avoids re-hunting library keys.

### Verified component keys (Ant Design System - v6 (QMAS))

```
Button Primary      ea1bf5e1a1938d5470bab8292dcaa51ed0dd290a   ComponentSet
Button Default      513ffe289cdcf781eaf16e30543226c93ee91aae   ComponentSet
Button Danger       25cd90c98741332e44ef4b26c9e3b422d5dc9b92   ComponentSet
Input               0dc9d6ccf8aef53660210eeb5699d5ad99db5896   ComponentSet
Password            afac27557df3d98da9bec2bf63dda97dddb470dd   ComponentSet
Checkbox            7840ed58212302d786b54aea662e88582050eaaa   ComponentSet
Alert               2b857760f10c298235e4f180a80860fc4c6106b8   ComponentSet
Search              38e704f41fcbd4c8cf073514e70887e7f2585269   ComponentSet
Header (Top bar)    55828f969e61169f99efe12c8ac9ee29ae591d93   plain COMPONENT → importComponentByKeyAsync
Sider (side bar)    b699ab5db58bef618d8b213738d61e9409962b69   plain COMPONENT → importComponentByKeyAsync
Icon Outlined/mail  022e278b7b055ec9faa5ce0c40ea408fed803e9d   COMPONENT (in Assets page)
Icon Outlined/lock  e3d9d298691ca64a7791931d8d5f9a43e544b719   COMPONENT
Variable colorError 8f581974b3af7d77bc9833224205d4e8e209eb94
Variable geekblue/1 c67baee30b6e07c4393308c1baf141247392112d
Textarea            a494aeefb5b7a2d31b946c729c56e3524ac416f5   (value = inner TEXT node; Size=large for 40px)
Select              46d7ffc228cb7f4fb339cfe3af5ddc4b9ba36690   (display text = inner TEXT "Please Select"; caret built in)
Segmented           3159183f6713abced831d64eb1b7046a702cff06   (Block=True fills width; set each ".Segmented Item > body > Section" TEXT; first item selected by default)
Input Number        9421b0fbc2ce9fb5a9c1947ab19f0b05bc8e02d9
Tag                 b553ad232590ecf28b849edd65ab4330d76200f8   (Text#129:13 text prop, Closable#126:5 bool, Color per-hue variant)
Image               bc85110b3f8ea0aff49d13272c2f23a275aceeb6   (row thumbnail/avatar; variant Placeholder=True, 56×56)
Effect boxShadowButtonDefault  2e83ec687dcd1c3a2e3412fff002ed473fcc7d03   (use on table/filter cards — lighter than boxShadowCard)
NOTE: Input/Select/Textarea have NO value text-property — edit the inner visible TEXT node's characters (load its font first; for a filled value rebind fill to colorText, else keep the grey placeholder). Data-dense rows/fields → override that inner text style to Small/Regular (12px).

Alert sub-components (children of the Alert ComponentSet instance — use when reaching inside an Alert rather than importing separately):
.Alert Close        957804913783cc405ff129c59f1f566772a4e4ca
.Alert Title         7d4f53c9d27703b21efa30471dd2d3f8da4a02a9
.Alert Content      14bc2e9cde075e54e22da1ec4321be171286d2ff
.Alert Extra        65fb49c4a4d258e59de4169a5d069d997b430b61
```

### Hard-won gotchas (do these right the first time)

- **Button label**: text property is `'Text#73:10'`. ALWAYS pick the `Icon Only=False` variant — `Icon Only=True` shows a "+" instead of the label.
- **Button label keys differ by set**: Primary = `Text#73:10`, Default = `Text#4214:4`, Danger = `Text#4214:1`.
- **`Variant=outlined` needs a SECOND pass**: the QMAS Default button ships `Variant=solid` = a **black** button; secondary/Cancel/Add buttons must be `outlined`, but setting `Variant:'outlined'` at `createInstance` time silently doesn't stick — re-run `setProperties({Variant:'outlined'})` in a FOLLOW-UP `use_figma` call. Same timing quirk as `layoutSizingHorizontal='FILL'` on freshly created nodes (set FILL before `resize`, or re-assert it in a later pass).
- **Input prefix icons**: the `prefix` FRAME inside `.Input item` is hidden by default → set `visible = true`, then swap the inner `Icon` instance via its INSTANCE_SWAP property `'Icon#4212:96'` with an imported icon component's `.id`.
- **Input character counter**: hide the `0/200` text (`count` frame) — it's visible on some variants.
- **Input value color**: inner `input text` keeps placeholder grey; for a FILLED value, rebind its fill to `colorText`. Placeholder text stays as the component gives it.
- **Alert message**: set the inner TEXT node's characters; props `ShowIcon#150:8`, `Closable#150:7` are booleans; variant `Type=Error, Description=False, Banner=False`. Full prop map confirmed: `Type` enum = `Success/Warning/Error/Info`, `Banner`/`Closable`/`ShowIcon` booleans, `Action` variant.
- **Alert banner overlapping the title**: when retrofitting an error Alert onto an already-built state frame (not built in from scratch), it can land on top of the page title if inserted directly below it. Position the banner below the title with a proper gap first, THEN shift everything below it down — in this situation the extra push needed was ~58px, on top of the `alertHeight + 20` rule in Step 4.
- **Gradient headline** (e.g. "Welcome Back" #2BB7E4→#1677FF): gradient stops can't fully bind — bind the brand-blue stop to `colorPrimary` via `boundVariables` on the ColorStop, leave the cyan stop raw, and note the exception.
- **Icon discovery (page content only)**: content icons live in token-file page `↪  Assets` → `Outlined` frame (447 components, names `Outlined/<name>`). NOT on the `↪  Icon` page. **Does NOT apply to App Shell:** Header / Left Nav / top-bar utility glyphs use local v6 [qmas icon](https://www.figma.com/design/T9HItYJ1nxXEJPiVF5xdxM/Ant-Design-System---v6--QMAS-?node-id=13471-217) (`13471:217`) inside [nev and top bar](https://www.figma.com/design/T9HItYJ1nxXEJPiVF5xdxM/Ant-Design-System---v6--QMAS-?node-id=13471-308) — import the sider/top bar; never substitute arbitrary `Outlined/<name>` (exceptions: hamburger `Outlined/menu`, avatar `Outlined/user`). If qmas icons are missing, flag — do not approximate.
- **Inside the DS library file, use its LOCAL components, never its own keys** (qmas-design-system v14.17 Rule 0): importing the library's own component keys while working in `T9HItYJ1nxXEJPiVF5xdxM` makes remote self-copies, and the new component fails to publish ("invalid"). Keys are for product files only.
- **MCP stability**: full-file `findAll` scans of the token library CRASH the connection. Query page names first, then `loadAsync()` only the one page you need. If `use_figma` returns HTML/`connection lost`, wait and retry with a lighter query.

---

## STEP 3.5 — Auto-layout & spacing (MANDATORY — Marco's rule)

> **Everything is auto-layout. No absolute-positioned content.** Marco's #1 structural feedback: hand-placed `x/y` nodes are un-maintainable — a field can't be added or a row reordered without re-nudging everything. Every container you build MUST be a real auto-layout frame so content flows, hugs, and stays on-grid automatically.

**The rule in full:**
1. **Every container is an auto-layout frame** (`layoutMode = 'HORIZONTAL' | 'VERTICAL'`). Page shell, cards, filter bars, table, every table **row**, every **cell**, form sections, field (label+input), button rows, chips — all auto-layout. The only things positioned absolutely are true overlays (Modal, Dropdown, Toast, scrim) relative to the frame.
2. **Group atomic clusters into one auto-layout frame** so they move/scale as a unit and are easy to duplicate:
   - **Status chip** = `[icon + label]` in a horizontal AL frame (gap 6, hug) — NOT two loose nodes.
   - **Filter pill** = `[icon + text + caret]` in a horizontal AL frame.
   - **Field** = `[label (+required *) + control]` in a vertical AL frame (gap 6).
   - **Supplier chip** = `[label + close]` in a horizontal AL frame.
   - **Table row** = horizontal AL frame of fixed-width **cell** frames; the rows live in a vertical AL frame so row-to-row spacing/dividers are automatic (use per-side `strokeBottomWeight = 1` on the row for the divider, not a floating rectangle).
3. **Spacing follows the 8px grid — `4 / 8 / 16 / 24 / 32`.** Use `itemSpacing` and the four `padding*` props (never manual gaps between absolute nodes). **`4px` is allowed for dense data** (tight table cells, chip internals, icon-to-number) — reach for it only when 8 is too loose for data density; default to 8/16.
   - **Type scale tracks density too:** data-dense **table row** text and **form-field / placeholder / input value** text use **Small (12px)**, not Base (14px). Base (14px) is the default body size; drop to Small (12px) when rows or fields are data-heavy (pairs with the 4px spacing allowance). For real Input/Select/Textarea component instances, override the inner value/placeholder TEXT node's text style to `Small/Regular` — the component ships at 14px. Table column **headers** stay `Small/Strong` (12px, grey band).
4. **Sizing modes, not magic widths:** flexible columns/fields use `layoutSizingHorizontal = 'FILL'` (`layoutGrow = 1`); fixed columns use `'FIXED'`; labels/chips/pills use `'HUG'`. Row width `FIXED` to the content width; heights `HUG`. This is what makes "add a column / add a field" a one-liner.
5. **Table column alignment** comes from header cells and row cells sharing the **same fixed widths** in matching horizontal AL frames — never eyeball-align header text to row text with x coordinates.
6. **Column header = grey band:** header row gets a subtle grey fill (`colorFillTertiary` / `colorFillQuaternary`) with `colorTextSecondary` text — the standard Ant table-header look, not just grey text floating on white. **Data rows stay white** (transparent on the white card) — only the header row is grey.
7. **Card shadow for data sections:** Table cards and filter/toolbar cards use **`boxShadowButtonDefault`** (subtle) — NOT `boxShadowCard`, which is too heavy/deep for large data surfaces. (Marco's call: `boxShadowCard` looked too dark on the table + filter.)
8. **Row thumbnails / avatars use the real `Image` component** (Placeholder variant), never a hand-built frame with a picture icon.

When retrofitting an already-built absolute-positioned frame, **rebuild the container as auto-layout** rather than nudging — re-parent the existing instances/text into the new AL cells so token bindings survive.

---

## STEP 4 — Clone per state and mutate

Clone the 01 Default frame once per remaining state, then mutate each clone:

- Variant flips via `setProperties` (`Status: 'error'`, `Disabled: 'True'`, `Checked: 'True'`).
- Error messages: new TEXT bound to `Small/Regular` style + `colorError` variable, 4px below the field; shift everything below down (message ≈ +24px each) — keep the 8px grid.
- Alert banners sit between the page title and the first field (20px gaps); shift the form down by `alertHeight + 20`.

**Before positioning anything, re-read actual frame x/y from the file** — Marco moves frames between sessions; never assume the layout you left.

---

## STEP 5 — Page layout in the Figma file

### 5.0 Multi-role flows → role swim-lanes (MANDATORY)

When the page holds a flow with more than one role (buyer teams, supplier, lab, regulatory,
admin), the page layout is the **role swim-lane layout** from `qmas-design-system` (MANDATORY RULE 14 + `references/role-swimlanes.md`):
grey lane per role (rows = the impact-table roles), stage columns from the flow map, one
section per sub-flow inside its lane and column, variants right / pop-ups below with
`step arrow:`s, `flow arrow:` hand-offs through the 1000 px gutters, start + flow map on top,
shared parts at the bottom. It replaces the single row / group-box layout below for those pages.

Build order: flow map (agree it) → `setupLanes` (lanes, columns, sections, empty named frames)
→ shared parts → screens → captions + `relayout` → `drawArrows` → `checkPage` + full-page
screenshot. The scripts are in `references/swimlane-figma-scripts.md` — paste, fill the
CONFIG, run. Read the lane fill back after creating it (it has come out black), and redraw
the `flow arrow:`s after every relayout. A big rebuild goes on a NEW page; keep the old one.

- **ONE Figma page per product flow** (Marco's rule: 唔好分多 page) — all screens on one canvas.
- Main flow frames: a row at `y = 0`, `x` step = 1540 (1440 width + 100 gap).
- **Each UI page's state frames get their own row** (e.g. `y = -1000` above the main flow, or the next free row), ordered 01→0N left to right, same 1540 step.

### 5.1 Scenario / state labels (MANDATORY — Marco's rule)

Every state / scenario frame gets a canvas label above it so a programmer can tell the frames apart without opening them.

| Property | Value |
|---|---|
| Content | `S1 · <what the user did> → <result>` — e.g. `S2 · Only QR Code Name filled → warning (BUG: currently no warning)` |
| Font | Roboto SemiBold (verify the style string with `listAvailableFontsAsync` — `SemiBold` vs `Semi Bold`) |
| Size | **50pt**, line height AUTO |
| Width | same as the frame (1440), `textAutoResize = 'HEIGHT'` — long labels wrap to 2 lines, that's fine |
| Position | `x` = frame x. A **desc** line sits between the label and the frame: desc bottom 24px above the frame, label 10px above the desc — see *Board layout, captions and pop-ups* below (re-compute after wrapping) |
| Colour | bind `colorText` |
| Name | layer name `scenario-label` |

The label is a **designer annotation, not UI** → it is the one documented exception to "bind a QMAS text style" (no 50pt style exists). Do NOT Title-Case it (design-system Rule 9 annotation exception). Exclude `scenario-label` nodes from the STEP 6 binding audit.

### 5.2 Wrap a scenario set in ONE Section

- All frames of one scenario / state set (+ their labels) go into **ONE Figma Section** — never one Section per frame (Marco: "5 張一個 section 夠啦").
- Name: `<Page> / <Topic> Scenarios`, e.g. `Create QR Code / Warning Snack Bar Scenarios`.
- Padding 80px around the content; frames keep the 1540 step (100px gap) inside.
- Build: place frames + labels on the page first, compute bounds, `figma.createSection()`, `resizeWithoutConstraints`, then `appendChild` each node and convert to section-relative x/y.
- When handing off to Notion, **link the Section node** (prominent callout at the top of the task) — per-frame links go in the scenario table.

### 5.3 Notion hand-off = Figma link for every frame, screenshots for main pages (MANDATORY — Marco, 2026-12-07)

Every state frame in the hand-off gets a **clickable Figma link** (design-system MANDATORY RULE 15),
so devs can open the real design. **Screenshots are for the main pages only** (default page, the
main changed state, or one Section overview) — not a must for every state. Written in English.

To add a screenshot:
1. `get_screenshot` the frame (or the Section, `maxDimension` ~2400 for an overview).
2. `curl -fL -o NN-name.png "<image_url>"` into the scratchpad (the URLs are short-lived).
3. `notion-create-file-upload {filename}` → `curl -X POST <upload_url> -H "authorization: <header>" -F file=@NN-name.png`
   → returns `markdown_source` `file-upload://<id>` (status `uploaded`).
4. Insert with `notion-update-page` `insert_content`; phone frames can sit side by side in
   `<columns><column>…`, each image followed by `**①** [Frame name](figma link)`.
   **Gotcha:** every image must be a standalone block — blank line before AND after it, also inside
   `<column>`, or Notion rejects the whole insert ("Images must be standalone blocks").
5. If a frame with a screenshot changes later, re-take it in the same turn.

## Board layout, captions and pop-ups (MANDATORY — Marco, 2026-11-12)

Applies to every QMAS and WBA board, in Figma AND in Claude Design canvases / artifacts.

### Caption + desc above every frame
- Every frame gets **two** texts above it: a **caption** (short title) and a **desc** (one or
  two lines: what the screen is and how the user gets there).
- **desc → frame gap = 24px** (desc bottom sits 24px above the frame top). Caption sits 10px
  above the desc. Both are anchored at the bottom, so extra lines grow upward:
  `desc.y = f.y - 24 - desc.height; cap.y = desc.y - 10 - cap.height` (re-seat after wrapping).
- Both texts are **fixed width = the frame width**, `textAutoResize = 'HEIGHT'`, x = frame x.
  Names `caption:<frameId>` / `desc:<frameId>`. Figma sizes: caption Roboto Bold 60, desc
  Roboto Regular 32 grey (#777). On a canvas, use title notes the same way.
- When a frame grows, moves or is replaced, re-seat its pair and rename it to the new id.

### Pop-ups, dialogs and menus — a 1440 × 900 overlay board
- **Never clone the whole page** to show a dialog or menu open. A dropdown or actions menu
  is its own node, wired with **OVERLAY**.
- A dialog is shown on its own **1440 × 900 board** (the viewport). The board's fill is the
  grey scrim (black, 25–40% opacity). The dialog is **centred in the 900-high viewport**, not
  on the long page: `d.x = (1440 - d.width) / 2; d.y = (900 - d.height) / 2`.
- The **board** is the OVERLAY destination, so the prototype shows the grey scrim and the
  centred dialog. Clicking the board (scrim) = CLOSE. CANCEL, ✕ and the primary action = CLOSE,
  or NAVIGATE when the action leads to another page.
- Place pop-up boards in a row **under the page that opens them**, aligned to that page's
  1440 column. Each board gets its own caption + desc (same 24px rule).
- **Dialog size = qmas-design-system RULE 17:** width S 520 / M 728 / L 1024 only (never a
  custom width), centred, max height 740 on the 900 board (80 gap top and bottom).
- **List / table dialogs** (Select Packaging, Add Existing…): FIXED 740 high in every state
  (data, empty, loading). Header, search row, Pagination and footer are HUG and pinned; the
  table header row stays on top and only the rows scroll (rows frame FILL height,
  `clipsContent = true`, `overflowDirection = 'VERTICAL'`). Draw enough rows that they run past
  the body, so the scroll can be seen. The footer shows "N Selected" on the left and Cancel + ONE
  primary on the right. Reference board: [Pop-up Size — QMAS Rule 17](https://www.figma.com/design/T9HItYJ1nxXEJPiVF5xdxM/Ant-Design-System---v6--QMAS-?node-id=13754-827). Build it as a library `.Modal Base` instance and swap its slot for an AUTO-height body component (a FIXED-height Table plus Count + Pagination). The slot hugs that body (min 107).
- **Long dialogs** (forms): height hugs up to 740; past that the title bar and footer stay
  fixed and the body scrolls (`overflowDirection = 'VERTICAL'`, `clipsContent = true`). Next to
  it, 80px under the board, add a **"· Full Content"** copy with the body hugging its content
  and nothing clipped, so the whole form can be reviewed.
- After moving a dialog into a board, **re-point every reaction** that targeted the dialog
  to the board, including reactions inside instances and in cloned frames. Cloned sections
  can lose their reactions, so re-check them.

### Long filled data — expand / collapse
- When a filled record has too many fields to show (for example a factory profile), build a
  local component with `State = Collapsed | Expanded`. Collapsed shows a 4-row summary;
  SHOW ALL DETAILS / HIDE DETAILS switches variants (CHANGE_TO, smart animate). If different
  records must keep their own data after the toggle, add a second variant axis (for example
  `Tier`), not text overrides, because overrides do not survive a variant switch when the
  layer trees differ.

---

## STEP 6 — QA audit + proof (never skip)

1. Run the binding audit over every new frame (skip nodes inside instances): TEXT without `textStyleId`, solid fills/strokes without `boundVariables.color`, effects without `effectStyleId` → **must all be zero**.
2. Design-system checklist: exactly ONE primary CTA per frame; Title Case + acronyms; shell present (or documented exception); brand layer colors in shell only; **collapsed+expanded nav glyphs match [nev and top bar](https://www.figma.com/design/T9HItYJ1nxXEJPiVF5xdxM/Ant-Design-System---v6--QMAS-?node-id=13471-308) / qmas icon (identity, order, size, colour, selected/idle) — no generic Outlined rebuilds**.
3. `get_screenshot` each new frame, download, and SHOW the user — report any deliberate deviations (e.g. gradient stop exception) explicitly.
4. If this build is handed off in Notion: Figma link for every frame, screenshots of the main pages (STEP 5.3).

---

## Deliverable summary format

Report to Marco: state analysis table → what was built (frame names + node ids) → which components/variants used → binding audit result → screenshots. In Cantonese, concise.

**Every frame you mention gets a Figma link (MANDATORY).** Whenever a reply to Marco names a
frame, section, dialog or node, write it as a clickable markdown link — never a bare node id:
`[Frame name](https://www.figma.com/design/<fileKey>/<FileName>?node-id=<id with ":" → "-">)`
e.g. `[QT · 05 Preview, then send](https://www.figma.com/design/aJIs39okLTRsQMwk96NWrC/SVSI?node-id=4990-23915)`.
In tables, put the link in the cell. This applies to every reply, not only the final summary
(Marco, 2026-10-16: 「你每次講 frame 應該要有 hyper link」).

Last synced: **2026-12-17** (v10 — gotcha: inside the DS library file use its local components, never its own library keys; publish fails "invalid" otherwise. Pairs with qmas-design-system v14.17.)

Previous: **2026-12-08** (v9 — dialog sizes follow qmas-design-system v14.10 RULE 17: widths S 520 / M 728 / L 1024, max height 740 on the 900 board, list dialogs FIXED 740 with pinned header / pagination / footer and only the rows scrolling; long-form max 820 → 740.)

Previous: **2026-12-07** (v8 — STEP 5.3: Notion hand-off gives a Figma link for every state frame, screenshots of the main pages only; upload steps (get_screenshot → curl → notion-create-file-upload → POST → file-upload:// image) and the "images must be standalone blocks" gotcha. STEP 6 item 4. Pairs with qmas-design-system v14.7 RULE 15.)

Previous: **2026-11-24** (v7 — STEP 5.0: multi-role flows use the role swim-lane layout (rules in qmas-design-system v14.6 MANDATORY RULE 14); the Figma scripts setupLanes / relayout / drawArrows / checkPage moved here as `references/swimlane-figma-scripts.md` from the retired `role-swimlane-layout` skill.)

Previous: **2026-11-12** (v6 — board layout rules shared with WBA: label + desc above every frame with a 24px desc-to-frame gap; pop-ups as 1440 × 900 grey scrim boards with the dialog centred in the 900 viewport, used as the OVERLAY destination; long dialogs scroll plus a "· Full Content" copy; re-point reactions after re-parenting; expand / collapse component for long filled records.)

Previous: **2026-10-16** (v5 — every frame/node named in a reply must be a clickable Figma link, never a bare id.)

Previous: **2026-10-13** (v4 — added STEP 5.1 scenario labels: 50pt Roboto SemiBold, frame-wide, bottom 30px above the frame, bound to colorText, documented annotation exception to text-style binding + audit; STEP 5.2: one Section per scenario set (not per frame), 80px padding, link the Section in the Notion hand-off. From the QR Code warning snack bar session.)

Previous: **2026-07-17** (v3 — MAJOR update over v2. Added MANDATORY STEP 3.5 (Auto-layout & spacing): every container is a real auto-layout frame (no absolute-positioned content); group atomic clusters (status chip / filter pill / field / supplier chip / table row+cell); spacing on the 8px grid 4/8/16/24/32 (4px for dense data); FILL/FIXED/HUG sizing; shared cell widths for column alignment. Type-scale density: data-dense table rows + form field/placeholder/value text use Small (12px), not Base (14px). Table/filter cards use boxShadowButtonDefault (not boxShadowCard); data rows white, header grey band; row thumbnails use the real Image component. Form controls MUST be real Input/Select/Textarea/Segmented instances and chips real Tag (closable) — never hand-built boxes; added their component keys + 'components have no value text-prop, edit inner TEXT node'. Gotchas: per-set button label keys (Primary Text#73:10 / Default Text#4214:4 / Danger Text#4214:1), Variant=outlined needs a second setProperties pass (ships black solid), layoutSizingHorizontal=FILL must be set before resize or re-asserted. Two-skill trigger logic baked into descriptions.)

Previous: **2026-07-10** (v2 — added verified Alert sub-component keys (`.Alert Close/Title/Content/Extra`) and the full Alert prop map (`Type` enum Success/Warning/Error/Info, `Banner`/`Closable`/`ShowIcon`/`Action`); added the alert-banner-overlapping-title retrofit gotcha (~58px push). No rule changes otherwise.)

Previous: **2026-07-03** (v1 — initial version, distilled from the Product Screening + Login build sessions. Companion to qmas-design-system v14.1.)

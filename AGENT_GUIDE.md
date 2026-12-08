# Liquid Modular UI — AI Agent Specification

This document is the authoritative, machine-readable design specification for **Liquid Modular UI**.
When building or updating an app with this design system, follow these rules strictly and import `tokens.css` and `components.css` as the single source of truth.

---

## 1. Core Principles

- **Pure Vanilla CSS + Design Tokens:** Use only CSS variables from `tokens.css`. Never introduce Tailwind, Bootstrap, or arbitrary hardcoded hex colors/font sizes.
- **No Emojis in UI or Code:** Use crisp SVG icons (`stroke="currentColor"`, `stroke-linecap="round"`, `stroke-linejoin="round"`). Never use Unicode emojis.
- **No Native Browser Dialogs:** Never use `alert()`, `confirm()`, or `prompt()`. Always use the custom Modal or Toast components.
- **OLED Dark Default + Light Mode:** Default theme is OLED Dark (`#000000` background). Light mode is toggled via `body.theme-light`.
- **Performance Mode:** Toggle `body.performance-mode` to disable `backdrop-filter`, shadows, and animations for low-end devices.

---

## 2. Typography Scale (Strictly 5 Sizes, 4 Weights)

Never invent intermediate sizes (`11px`, `12.5px`, `15px`, `16px`, `17px`, etc.). Always use one of the 5 tokens:

| Token | Value | Weights | Usage |
| :--- | :--- | :--- | :--- |
| `--fs-display` | `26px` | `600` / `700` | Modal titles (`opacity: 0.82`), KPI hero values (`StatCard`), page headings |
| `--fs-title` | `18px` | `700` | Card titles (`.card-title`) |
| `--fs-body` | `14px` | `400` / `500` / `600` | Standard body text, `Button`, `ModularListItem`, `InfoRow`, `Toggle` |
| `--fs-meta` | `13px` | `600` / `400` | Section headers (`600`), card/list/modal subtitles (`400`) |
| `--fs-caption` | `12px` | `600` | Badges, pill buttons (`size="pill"`), status labels, compact metadata |

---

## 3. Concentric Geometry & Zoned Margins

Nested elements must follow the concentric radius rule:

`R_inner = R_outer - padding`

Maximum **2 nested tile levels** inside a card/modal.

### Radii Tokens (`tokens.css`)
- `--radius-modal: 28px` (Modals)
- `--radius-card: 24px` (Main page cards)
- `--radius-subtile: 14px` (Sub-tiles inside cards/modals: `28 - 14 = 14px`)
- `--radius-btn: 12px` (Full-width primary/secondary buttons)
- `--radius-btn-sm: 10px` (Compact buttons)
- `--radius-input: 12px` (Inputs)
- `--radius-pill: 999px` (Pills, badges, BouncyTabs, mobile nav dock)

### Zoned Margin System (`14px` / `28px` / `21px`)
- **Tile Zone (`14px`):** Outer container padding (`Card`, `Modal`) is `14px` on all 4 sides. Sub-tiles (`.card-section--surface`, `.modular-list--card`) sit `14px` from the outer edge.
- **Text Zone (`28px`):** Headings (`margin-left: 14px`), section headers (`margin-left: 14px`), and inner sub-tile text (`padding: 14px`) align on one continuous `28px` vertical sightline.
- **Bottom Action Zone (`21px`):** Footer buttons sit between the `14px` tile zone and `28px` text zone (extra `7px` left, right, bottom → `21px` total margin from outer edge).

---

## 4. Components & Patterns

### Cards (`.card`, `.card-section`, `.stat-card`, `.info-row`)
- Large page cards always use `border-radius: 24px` and `padding: 14px`.
- Interactive cards that support click/long-press must have `.squishable`; static info containers must have `.no-squish`.
- Only include a `subtitle` when genuinely necessary; usually a `title` alone is sufficient.

### Modular Lists (`.modular-list`, `.modular-list-group`, `.modular-list-row`)
- Transparent rows (`min-height: 52px`, `padding: 10px 6px`, `gap: 12px`, `flex-shrink: 0`) without dividers or individual boxes.
- Slot order: `[leading icon] -> [title + inline pill badge / subtitle] -> [trailing action/status + chevron]`.
- Group navigational items (items that open a modal/sub-view) inside a single `<div class="modular-list modular-list--card">` with a right chevron (`>`).

### Buttons (`.btn`, `.btn-primary`, `.btn-secondary`, `.btn-danger`, `.btn-ghost`)
- Sizes: default (`md`: `100%` width, `15px 16px`, `12px` radius), `.btn-sm` (`10px 16px`, `10px` radius), `.btn-pill` (`6px 14px`, `999px` radius, `12px` font).
- Icon-only round buttons must be strictly circular (`width === height`, `padding: 0`, `border-radius: 50%`).
- Disabled / clean-state primary actions use `opacity: 0.4` until changes are made (`isDirty`).

### Modals & Stack Hierarchy
- Standardized sizes: `sm` (`340px`), `md` (`500px`), `lg` (`680px`), `xl` (`850px`).
- **No redundant Close / Cancel / Done buttons** at the bottom of modals. Dismissal happens via the top-right `X` / back `<` icon, backdrop tap, or Escape/Back key.
- **Submodal stack:** Opening a submodal keeps the parent modal in the stack so the submodal automatically shows a back arrow (`<`).
- **Pinned header + scroll gradient:** `.modal-header-pinned` stays fixed while `.modal-body-scroll` scrolls with a top mask gradient.
- Group related sections (header + list/tiles) in a single wrapper `<div>` so the modal's `20px` vertical gap applies cleanly between sections.

### Selection Pills (`BouncyTabs`, `MobileNav`, `TabletNav`)
- Selection pills/indicators must have **no `box-shadow`**, including while dragging.
- Dragging past either edge uses damped rubber-band physics (`elastic = maxOver * (1 - Math.exp(-rawOver / k))`) where both the selection pill and the outer background move by the same `elastic` amount (`translate3d(overPx * 0.5, 0, 0) scale3d(1 + absOver / w, 1 - syDrop, 1)`), keeping the opposite edge pinned and the pulled edge concentric.
- Tapping an outer tab triggers synchronized overshoot stretching on the outer background (and pushes the adjacent mobile folder button to the right when overshooting right).

### Blur & GPU Layer Rule
- Never put `will-change: transform` or `opacity < 1` on a parent container that wraps an element with `backdrop-filter: blur(...)`, as this isolates the GPU layer and breaks the blur effect.

---

## 5. Updating Apps from New Versions

When updating an app to a newer tag of `liquid-modular-ui`:
1. Check `CHANGELOG.md` between the current tag and the target tag.
2. Pull the updated `tokens.css` and `components.css` (via `npm update` or `git submodule update --remote`).
3. Apply any documented migration notes from `CHANGELOG.md`.

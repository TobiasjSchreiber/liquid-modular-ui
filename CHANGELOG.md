# Changelog

All notable changes to **Liquid Modular UI** are documented in this file.
Each release separates **Tokens**, **Components**, and **Migration Notes** so both developers and AI agents can cleanly sync updates into downstream apps.

## [1.0.0] - 2026-12-08

### Tokens
- Initial OLED Dark (`:root`) and Light (`body.theme-light`) color palette, glassmorphism surfaces, and `body.performance-mode` overrides in `tokens.css`.
- 5-step typography scale (`--fs-display`, `--fs-title`, `--fs-body`, `--fs-meta`, `--fs-caption`) and 4 weights.
- Concentric radius tokens (`--radius-modal: 28px`, `--radius-card: 24px`, `--radius-subtile: 14px`, `--radius-btn: 12px`, `--radius-btn-sm: 10px`, `--radius-input: 12px`, `--radius-pill: 999px`).

### Components
- Full modular stylesheet (`components.css`): Sticky headers, Desktop/Tablet & Mobile Floating Dock navigation, App Folder, Cards (`Card`, `CardSection`, `StatCard`, `InfoRow`), `ModularList`, Buttons, Toggles, `BouncyTabs`, Liquid Dropdown, Modals with trigger-morph & stack, Toasts, Global Search Overlay, and Liquid Gooey FAB.
- Synchronized rubber-band edge stretch and tap-overshoot physics for `BouncyTabs` and `MobileNav` (including right-edge folder push and shadow-free selection pills).
- Interactive design guide & live showcase (`index.html`).

### Agent Specification
- Added `AGENT_GUIDE.md` as a concise, machine-readable design specification for AI coding agents.

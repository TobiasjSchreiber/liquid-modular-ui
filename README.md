# Liquid Modular UI

A zero-dependency, mobile-first **Liquid Glass & Concentric Modular Design System** built with pure HTML5, CSS3, and Vanilla JavaScript.

**Live Interactive Guide:** https://tobiasjschreiber.github.io/liquid-modular-ui/

---

## Repository Structure

| File | Purpose |
| :--- | :--- |
| `tokens.css` | Design tokens (OLED Dark / Light themes, 5-step typography, concentric radii, performance mode) |
| `components.css` | Complete component styles (Cards, Modals, ModularList, Buttons, BouncyTabs, Floating Dock, Toasts, Dropdowns) |
| `index.html` | Interactive live design guide & component playground (loads `tokens.css` and `components.css`) |
| `AGENT_GUIDE.md` | Compact, machine-readable design specification for AI coding agents |
| `CHANGELOG.md` | Versioned changelog with migration notes for syncing updates into apps |

---

## Using in Your Own App

### Option 1: Install via Git (React / Vite / Node projects)

Pin a specific release tag so updates are explicit and never break your app unexpectedly:

```bash
npm install github:TobiasjSchreiber/liquid-modular-ui#v1.0.0
```

Import the stylesheets in your entry point:

```ts
import 'liquid-modular-ui/tokens.css';
import 'liquid-modular-ui/components.css';
```

To update to a newer version later:

```bash
npm install github:TobiasjSchreiber/liquid-modular-ui#v1.1.0
```

### Option 2: Git Submodule (Great for AI Agents & Static/Vanilla Apps)

```bash
git submodule add https://github.com/TobiasjSchreiber/liquid-modular-ui.git design-system
```

Pull future design updates and inspect exact diffs:

```bash
git submodule update --remote design-system
git diff design-system
```

---

## Workflow for AI Coding Agents

To have an AI agent adopt or sync this design system in another app:

1. Point the agent to `AGENT_GUIDE.md` (and `tokens.css` / `components.css`).
2. When you update this repository and tag a new release (e.g. `v1.1.0`), document the changes in `CHANGELOG.md`.
3. In your app repository, ask your agent: *"Update the app to `liquid-modular-ui` v1.1.0 according to `CHANGELOG.md`."*

---

## License

MIT

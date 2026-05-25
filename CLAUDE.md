# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

StageMate Portal is a German-language event staffing platform prototype. It is currently a **single self-contained HTML file** (`index.html`) with embedded CSS and JavaScript — no build tooling, no package manager, no framework.

The application is designed to be embedded inside a parent design system that provides CSS custom properties (e.g. `--color-background-primary`, `--color-text-secondary`, `--border-radius-md`). Those variables must be present in the host page for the portal to render correctly.

## Development

No build step or dependency installation is required. Open `index.html` directly in a browser, or serve it with any static file server:

```bash
python3 -m http.server 8080
# or
npx serve .
```

There are no tests, linters, or CI pipelines configured.

## Architecture

The file is structured as three tab-switched **views** controlled by vanilla JS:

| View ID | Tab label | Purpose |
|---|---|---|
| `#view-apply` | Bewerben | Multi-step applicant registration form |
| `#view-jobs` | Jobs | Public listing of available event positions |
| `#view-admin` | Admin | Internal dashboard with applicant table and stats |

`showView(name)` in the `<script>` block drives all navigation — it toggles `.active` on both `.view` divs and `.nav-tab` buttons.

## Design System

### Brand tokens (defined locally in `:root`)
- `--sm-orange: #F47F47` — primary CTA, active states
- `--sm-orange-light: #FEF0E8`
- `--sm-orange-dark: #C45F27` — hover state for orange CTAs
- `--sm-dark: #1E2A35` — sidebar / admin background
- `--sm-blue: #1B3A5C` — nav, hero sections

### Icons
Uses **Tabler Icons** (`ti ti-*` class format). No local dependency — must be loaded by the host environment.

### Status pills
Four applicant statuses with paired dot + pill colour classes:

| Status | Pill class | Dot class |
|---|---|---|
| Neu | `status-new` (blue) | `dot-new` |
| In Prüfung | `status-review` (amber) | `dot-review` |
| Aktiv | `status-active` (green) | `dot-active` |
| Abgelehnt | `status-rejected` (red) | `dot-rejected` |

### Key UI patterns
- **Chips** (`div.chip`): toggle `.selected` via `toggleChip(el)` for multi-select filter groups
- **Job badges**: `badge-new`, `badge-urgent`, `badge-open` — inline coloured labels
- **Stat cards**: `.stat-val.orange / .green / .blue` colour variants
- **Admin table grid**: fixed `grid-template-columns: 2fr 1fr 1fr 1fr 80px` — keep columns in sync between `.table-head` and `.table-row`

## Content Language

All UI text is in **German**. Keep labels, placeholders, and copy in German when extending the portal.

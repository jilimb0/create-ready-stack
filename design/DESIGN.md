---
version: "alpha"
name: "create-ready-stack"
description: "Production-ready full-stack TypeScript CLI generator (Hono 4 / Drizzle / React 19 / Vite 8 / TGWrapper / UI-Library) — design system for developer docs, landing page, and CLI terminal branding."
colors:
  primary: "#3178C6"
  primary-foreground: "#FFFFFF"
  accent: "#60A5FA"
  terminal-green: "#22C55E"
  background: "#0A0F1A"
  surface: "#111827"
  surface-elevated: "#1E293B"
  foreground: "#F8FAFC"
  muted: "#94A3B8"
  border: "#1F2937"
  success: "#22C55E"
  warning: "#F59E0B"
  error: "#EF4444"
typography:
  sans: "system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif"
  mono: "ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace"
  base-size: "16px"
  scale: "1.25"
rounded:
  card: "12px"
  terminal: "10px"
  button: "8px"
  pill: "9999px"
spacing:
  unit: "4px"
  container-max: "1160px"
  section-gap: "48px"
  card-padding: "24px"
components:
  - "CLITerminalHero"
  - "PresetSelectorCard"
  - "StackComparisonMatrix"
  - "FileTreeExplorer"
  - "CopyCommandPill"
  - "BlueprintPreviewPanel"
---

# create-ready-stack Design System

## Overview

`create-ready-stack` is an automated full-stack CLI generator that scaffolds production TypeScript monorepos (`Hono 4` / `Express 5`, `Drizzle ORM` / `Prisma`, `React 19` + `Vite 8` or `Next.js 15`, `@tgwrapper/core`, and `@ui-construction-library/core`) with built-in `.ai/` architecture governance. Its visual identity pairs **TypeScript-blue engineering authority** with **crisp terminal-native CLI ergonomics**.

## Colors

| Token | Value | Usage |
| :--- | :--- | :--- |
| `--crs-primary` | `#3178C6` | TypeScript-inspired primary CTAs, active preset highlights |
| `--crs-primary-fg` | `#FFFFFF` | Text/icons on primary buttons |
| `--crs-accent` | `#60A5FA` | Biome/CLI highlights, interactive links, focus rings |
| `--crs-terminal-green` | `#22C55E` | CLI prompt (`$`), passing test & health-check badges |
| `--crs-bg` | `#0A0F1A` | Primary dark landing & docs canvas |
| `--crs-surface` | `#111827` | Terminal window, preset cards, comparison table |
| `--crs-surface-elevated` | `#1E293B` | Hover states, active tabs, command copy bar |
| `--crs-fg` | `#F8FAFC` | Headings and primary body copy |
| `--crs-muted` | `#94A3B8` | Secondary descriptions, file-tree comments |
| `--crs-border` | `#1F2937` | Card, table, and terminal hairline borders |
| `--crs-warning` | `#F59E0B` | Optional module / partial support indicators |
| `--crs-error` | `#EF4444` | Missing requirement / validation failure |

## Typography

- **Sans (`--crs-font-sans`):** `system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif` — zero external CDN fonts.
- **Mono (`--crs-font-mono`):** `ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace` — used for `npx create-ready-stack init` commands, `--template` flags, and monorepo file trees.
- **Scale:** `12px` (badges), `14px` (CLI output & tables), `16px` (body), `20px` (card titles), `32px–48px` (hero display).

## Layout

- **Landing & Docs Container:** `max-width: 1160px`, `24px` horizontal padding, `48px` vertical section rhythm.
- **Hero Split:** Asymmetric 2-column grid (`1fr` value proposition + `CopyCommandPill` on left; interactive `CLITerminalHero` on right) collapsing to single column below `900px`.
- **Preset Grid:** 3-column responsive grid (`--template saas`, `--template tma`, `--template bot`, plus `agent` / `--blueprint`).

## Elevation & Depth

- **Terminal Window:** Subtle `0 20px 50px rgba(0, 0, 0, 0.55)` shadow with `1px solid #1F2937` border and macOS-style window header bar.
- **Cards & Matrices:** Flat tonal layering (`#111827` on `#0A0F1A`) with `1px solid #1F2937` borders; hover lifts border to `#3178C6`.

## Shapes

- **Cards & Comparison Tables:** `12px` radius.
- **CLI Terminal Window:** `10px` radius.
- **Buttons & Copy Pills:** `8px` radius.
- **Stack / Template Badges:** `9999px` pill radius.

## Components

- **CLITerminalHero:** Interactive terminal preview showing `npx create-ready-stack init`, preset flags (`--template saas|tma|bot|agent`), and live scaffold tree output.
- **PresetSelectorCard:** Card highlighting each starter preset with stack pills, included `.ai/` governance badge, and one-click CLI copy.
- **StackComparisonMatrix:** Feature matrix comparing `create-ready-stack` vs `create-t3-app`, `create-next-app`, and `create-vite`.
- **FileTreeExplorer:** Monospace expandable tree (`backend/`, `web/`, `bot/`, `docs/`, `.ai/`) with role annotations.
- **CopyCommandPill:** Monospace command bar with `$` prefix and accessible copy-to-clipboard feedback.

## Do's and Don'ts

- **Do** keep CLI commands and file trees in crisp `ui-monospace` with high-contrast `#22C55E` / `#60A5FA` syntax accents.
- **Do** use system fonts only (zero external CDN font requests).
- **Do** ensure all status badges and table cells meet WCAG 2.1 AA (`>= 4.5:1` contrast).
- **Don't** clutter the hero with marketing fluff—lead with `npx create-ready-stack init` and concrete stack proof.
- **Don't** display hardcoded secrets or `.env` credentials in example terminal outputs.

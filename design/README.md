# `design/` — create-ready-stack Design System

## English / Русский — Slot Mapping Cheat Sheet

| File / Folder | Design Tool Slot / Назначение |
| :--- | :--- |
| `DESIGN.md` | **Design System Spec** — primary tokens, CLI branding & layout spec. / Спецификация дизайн-системы (токены, CLI-брендинг, компоненты). |
| `INSTRUCTIONS.md` | **Additional Instructions** — copy-paste prompt for the design tool. / Готовый промпт для поля «Дополнительные инструкции». |
| `assets/logos/` | **Brand Logos** — upload logo files from here when available. / Логотипы бренда. |
| `assets/fonts/` | **Local Fonts** — empty by design (system fonts only, zero external CDN). / Локальные шрифты (пусто: только системные шрифты). |
| `assets/code/` | **Reference CSS** — CSS/token references only (never `.ts`/`.tsx`/`.js`). / Референсный CSS и токены. |
| `figma/` | **Figma Exports** — `.fig` / exported frames and specs. / Экспорты и макеты Figma. |

## Inventory of `design/assets/`

- `assets/logos/.gitkeep` (no raster/SVG logo in repo yet)
- `assets/fonts/.gitkeep` (system font stack enforced — zero external CDN fonts)
- `assets/code/.gitkeep` (CLI package; design tokens defined in `DESIGN.md`)

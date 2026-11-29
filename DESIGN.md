# Laya Design System Specification

## 1. Visual Identity & Philosophy

Laya is a sub-35ms deterministic local file organizer with transaction rollback safety.
Its design reflects:
- **Warm utilitarian desktop utility**: Built for engineers, power users, and writers who value tools that do their job with mechanical certainty and zero friction.
- **Scandinavian functionalism**: Clean layouts, intentional whitespace, structured tabular data, high information density without visual clutter, and honest tactile materials.
- **Natural Slate & Earth Accents**: A serene architectural palette based on cool slate and warm timber/paper neutrals, accented with focused deep pine/forest green and warm amber terracotta for status and highlights.
- **Zero fake AI tropes**: No magical purple gradients, neon sparkles, pulsating blur orbs, fake futuristic particle nets, floating decorative badges without interaction, or overstated LLM claims. Every element corresponds directly to real Python CLI functionality: deterministic rule engines, hash collision guards, rollback manifests, and dry-run safety.

---

## 2. Design Tokens

### Color Palette

#### Base Neutral Tokens (Light Mode)
- **Background (`--bg`)**: `#f7f8f6` (Warm linen stone)
- **Background Alt / Subtle (`--bg-subtle`)**: `#eef1ee` (Soft architectural wash)
- **Surface Card (`--surface`)**: `#ffffff` (Pure crisp white)
- **Surface Elevated (`--surface-elevated`)**: `#ffffff`
- **Surface Inset (`--surface-inset`)**: `#f1f4f1`
- **Border Default (`--border`)**: `#dce2dc` (Muted geometric rule)
- **Border Subtle (`--border-subtle`)**: `#e7ebe7`
- **Border Strong / Focus (`--border-focus`)**: `#244b32` (Deep pine focus)
- **Text Main (`--text`)**: `#161c18` (High-contrast deep graphite)
- **Text Muted (`--text-muted`)**: `#526056` (Legible secondary neutral)
- **Text Dim (`--text-dim`)**: `#7b8c80` (Tertiary captions and hotkeys)

#### Dark Mode Tokens (`[data-theme="dark"]`)
- **Background (`--bg`)**: `#111513` (Deep forest obsidian)
- **Background Alt / Subtle (`--bg-subtle`)**: `#161b18`
- **Surface Card (`--surface`)**: `#1a211d` (Dense slate card)
- **Surface Elevated (`--surface-elevated`)**: `#202924`
- **Surface Inset (`--surface-inset`)**: `#141816`
- **Border Default (`--border`)**: `#2a362e`
- **Border Subtle (`--border-subtle`)**: `#222c25`
- **Border Strong / Focus (`--border-focus`)**: `#4e8a60`
- **Text Main (`--text`)**: `#edf2ee`
- **Text Muted (`--text-muted`)**: `#98a89d`
- **Text Dim (`--text-dim`)**: `#67786c`

#### Brand & Functional Accent Tokens
- **Forest Accent (`--forest`)**: `#2d5a3c` (Light) / `#488b5e` (Dark)
- **Forest Hover (`--forest-hover`)**: `#22452e` (Light) / `#5ba472` (Dark)
- **Forest Subtle (`--forest-subtle`)**: `rgba(45, 90, 60, 0.08)` (Light) / `rgba(72, 139, 94, 0.16)` (Dark)
- **Forest Border (`--forest-border`)**: `rgba(45, 90, 60, 0.22)` (Light) / `rgba(72, 139, 94, 0.32)` (Dark)
- **Amber Accent (`--amber`)**: `#c06830` (Light) / `#df7e43` (Dark)
- **Amber Subtle (`--amber-subtle`)**: `rgba(192, 104, 48, 0.08)` (Light) / `rgba(223, 126, 67, 0.16)` (Dark)
- **Amber Border (`--amber-border`)**: `rgba(192, 104, 48, 0.24)` (Light) / `rgba(223, 126, 67, 0.32)` (Dark)

---

### Typography

- **Primary Sans**: `Inter`, `-apple-system`, `BlinkMacSystemFont`, `"Segoe UI"`, `Roboto`, `sans-serif`
- **Monospace**: `JetBrains Mono`, `ui-monospace`, `SFMono-Regular`, `Menlo`, `Monaco`, `monospace`

#### Type Scale
| Token | Font Size | Line Height | Tracking | Weight | Use Case |
|---|---|---|---|---|---|
| `text-display` | 44px (2.75rem) | 1.15 | -0.035em | 700 | Hero title |
| `text-h1` | 32px (2.0rem) | 1.25 | -0.025em | 700 | Primary section headings |
| `text-h2` | 24px (1.5rem) | 1.30 | -0.02em | 600 | Sub-section headings / Modal title |
| `text-h3` | 18px (1.125rem) | 1.40 | -0.01em | 600 | Card titles / Widget headers |
| `text-body-lg` | 17px (1.0625rem) | 1.55 | -0.005em | 400 | Hero lead paragraphs |
| `text-body` | 14px (0.875rem) | 1.60 | 0.0em | 400, 500 | Regular body & table text |
| `text-sm` | 13px (0.8125rem) | 1.50 | +0.01em | 500 | Meta text, tags, controls |
| `text-mono` | 12.5px (0.78rem) | 1.50 | 0.0em | 500 | Code pills, paths, file extensions |
| `text-eyebrow` | 11px (0.6875rem) | 1.40 | +0.08em | 700 | All-caps section indicators |

---

### Spatial System & Grid

- **Base Unit**: `4px`
- **Spacing Scale**:
  - `space-1`: `4px`
  - `space-2`: `8px`
  - `space-3`: `12px`
  - `space-4`: `16px`
  - `space-6`: `24px`
  - `space-8`: `32px`
  - `space-12`: `48px`
  - `space-16`: `64px`
  - `space-24`: `96px`
- **Container Max-Width**: `1080px` centered with `24px` horizontal padding.

---

### Corner Radii

Functional, crisp utilitarian curves without hyper-rounded bubble aesthetics:
- **`radius-xs`**: `4px` (Tags, code blocks, mini badges)
- **`radius-sm`**: `6px` (Buttons, inputs, nav items)
- **`radius-md`**: `10px` (File items, window frames, card containers)
- **`radius-lg`**: `14px` (Major section containers, preview canvas)
- **`radius-full`**: `9999px` (Strictly reserved for segment pills and status indicators)

---

### Elevation & Shadows

Natural ambient shadows without glowing neon halos or diffuse colored blurs:
- **`shadow-none`**: `none`
- **`shadow-xs`**: `0 1px 2px rgba(16, 24, 18, 0.04)`
- **`shadow-sm`**: `0 1px 3px rgba(16, 24, 18, 0.06), 0 1px 2px rgba(16, 24, 18, 0.03)`
- **`shadow-md`**: `0 4px 12px -2px rgba(16, 24, 18, 0.07), 0 2px 4px -1px rgba(16, 24, 18, 0.04)`
- **`shadow-canvas`**: `0 16px 36px -8px rgba(16, 24, 18, 0.12), 0 4px 12px rgba(16, 24, 18, 0.06)`

---

## 3. Component Guidelines & Anti-Slop Principles

1. **Buttons & Controls**:
   - Clean solid fill or structured 1px border.
   - High contrast states (`:hover`, `:active`, `:focus-visible`).
   - Standard keyboard focus ring in `--border-focus`.
   - Never use gradient backgrounds or glowing outlines on action buttons.

2. **File Explorer & Transformation Slider**:
   - Faithful representation of real directory states (`~/Downloads`).
   - True file attributes: extension tag, filename, source directory, destination rule route.
   - Dual-state switch (`Before (Chaotic)` vs `After (Organized)`) and explicit step simulation slider.

3. **Rule Tester**:
   - Shows deterministic rule matching: extension priority, keyword heuristics, category targets, and confidence score.
   - Synchronous instant evaluation without mock delays or fake AI loading spinners.

4. **Honest Copy**:
   - State concrete execution parameters: "Sub-35ms Python CLI", "SHA-256 duplicate detection", "JSON batch rollback manifest", "Dry-run previews".
   - Avoid buzzwords: "Supercharged AI mind", "Magic 10x file sorting", "Autonomous intelligence".

# Design system

This file records the design system that already exists in this codebase. Fill every section from source files. Leave a field blank only when the code does not define it. If values conflict, list both and name the files.

Last audited: YYYY-MM-DD
Auditor: name or agent

## Product and stack

- Product:
- App type: web app / marketing site / both
- Framework:
- Styling: Tailwind / CSS modules / CSS variables / other
- Package manager:
- UI library, if any:
- Key config files:
  - `package.json`
  - Tailwind or CSS entry:
  - Font loading:

## Local app

Used by Onlook or Paper to open the live UI.

- Start command:
- Local URL:
- Port:
- Required env files:

## Color tokens

Record names and values as they appear in code. Prefer CSS variables and theme keys over sampled screenshot colors.

| Token | Value | Defined in | Used for |
| --- | --- | --- | --- |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |

Semantic roles to cover when present:

- Background and surface
- Text primary, secondary, muted
- Border and divider
- Accent / primary action
- Success, warning, danger
- Focus ring

Dark mode: yes / no. If yes, list the dark values or the selector that switches them.

## Typography

- Primary family:
- Secondary family, if any:
- Fallback stack:
- How fonts are loaded:

| Role | Family | Size | Weight | Line height | Letter spacing | Defined in |
| --- | --- | --- | --- | --- | --- | --- |
| Display |  |  |  |  |  |  |
| H1 |  |  |  |  |  |  |
| H2 |  |  |  |  |  |  |
| H3 |  |  |  |  |  |  |
| Body |  |  |  |  |  |  |
| Small / caption |  |  |  |  |  |  |
| Label / button |  |  |  |  |  |  |

## Spacing and grid

- Base spacing unit:
- Common spacing steps:
- Page padding:
- Section spacing:
- Container max width:
- Grid columns:
- Gutters:
- Breakpoints:

| Breakpoint | Min width | Notes |
| --- | --- | --- |
| sm |  |  |
| md |  |  |
| lg |  |  |
| xl |  |  |

Radius, border, and shadow tokens:

| Token | Value | Defined in |
| --- | --- | --- |
|  |  |  |

## Core components

For each component, record the file path, variants, and the tokens it uses.

### Button

- File:
- Variants:
- Sizes:
- Tokens:

### Input

- File:
- Variants:
- Tokens:

### Navigation

- File:
- Pattern: top bar / sidebar / tabs / other
- Tokens:

### Card

- File:
- Tokens:

### Dialog / modal

- File:
- Tokens:

### Other repeated UI

- Name, file, variants, tokens

## Visual rules

Write rules that match the current product. Examples of the kind of rule to capture:

Do:

- Use existing tokens and components before adding new ones.
- Keep type roles consistent with the scale above.
- Keep page layout on the recorded grid and container width.

Don't:

- Introduce a new accent color without updating this file.
- Mix a second spacing scale.
- Restyle a core component in one screen only.

Add product-specific rules from the audit:

- 
- 

## Stitch brief

Paste or summarize this file when exploring in Google Stitch. Ask Stitch to follow these tokens, type roles, and component patterns. Treat Stitch output as exploration. Implementation happens in this repo.

## Open questions

- 

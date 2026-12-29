---
name: architecture-diagram
description: Create polished dark/light-themed architecture diagrams as single HTML files with inline SVG. Use when the user asks for system, infrastructure, cloud, security, or network topology diagrams.
---

# Architecture Diagram Skill

Create professional technical architecture diagrams as single HTML files with inline SVG graphics and CSS styling. Diagrams include dark and light themes with an icon-and-text toggle in the header.

> **Version 1.2** · MIT License · Authored by [Cocoon AI](mailto:hello@cocoon-ai.com), Updated by [ofinke](https://github.com/ofinke)

## Design System

### Color Palette

Use the semantic CSS variables from the template instead of hardcoding colors in SVG. Dark values are the default; `:root[data-theme="light"]` overrides them so the same diagram markup works in both themes. The template is the canonical source for all color values.

| Component Type | Variable Prefix |
|----------------|-----------------|
| Frontend | `--frontend` |
| Backend | `--backend` |
| Database | `--database` |
| AWS/Cloud | `--cloud` |
| Security | `--security` |
| Message Bus | `--message-bus` |
| External/Generic | `--external` |

Each component prefix has `-fill` and `-stroke` variables, for example `var(--frontend-fill)` and `var(--frontend-stroke)`. Region boundaries use `--region-fill` with `--cloud-stroke`.

Use the template's shared tokens for the page and annotations: `--bg`, `--surface`, `--border`, `--grid`, `--text-primary`, `--text-muted`, `--text-faint`, `--arrow`, and the control tokens. The light theme uses darker strokes for readable contrast and lower-opacity fills to keep the diagram airy.

### Typography

Use locally installed Fira Code for all text, falling back to the browser's default monospace font. Do not load a web font:

```css
font-family: "Fira Code", monospace;
```

Use these defaults:

- 12px for component names
- 9px for sublabels
- 8px for annotations
- 7px for tiny labels

These are defaults, not rigid rules. Follow the corresponding template example when it explicitly specifies a different size, such as 10px for region and legend headings or 8px for multi-line component details. Use 12px for a component name when no different size is specified.

### Visual Elements

**Background:** Use `var(--bg)` with the subtle `var(--grid)` pattern supplied by the template.

**Component boxes:** Use rounded rectangles with semi-transparent fills and a 1.5px stroke. The standard radius is `rx="6"`; follow the template when an example explicitly uses a larger radius for a larger component or boundary.

**Security groups:** Use a transparent fill, `var(--security-stroke)`, a 1.5px stroke, `stroke-dasharray="6,4"`, and `stroke-linecap="round"`.

**Region boundaries:** Use `var(--region-fill)` with `var(--cloud-stroke)`, `stroke-dasharray="8,4"`, and `rx="12"`.

**Arrows:** Use the template's `#arrowhead` marker and `var(--arrow)`. Draw connection arrows before component boxes so the component boxes stay crisp.

Terminate arrows at component edges rather than routing them through boxes. Component fills are semi-transparent, so an arrow passing beneath a box will still show through; adjust the route instead of relying on an opaque mask. Boundary strokes are not guaranteed to mask connectors, so order boundaries and connectors deliberately when they cross.

**Auth flows:** Use dashed lines with `var(--arrow)`, matching the template's auth-flow example and legend. Security-group boundaries remain rose through `var(--security-stroke)`.

**Message buses / Event buses:** Use small connector elements between services with `var(--message-bus-stroke)` and `var(--message-bus-fill)`. Place them in the gap between components without overlapping either component.

### Spacing Rules

Use **60px as the base height** for a typical two-line service component, not as a fixed requirement. Size boxes to their content:

- Increase the height for multi-line components, often to 80–120px.
- Reduce the height only when the content genuinely allows it.
- Follow an explicit height in the corresponding template example when it differs.
- Maintain at least a 40px vertical gap when stacking components, increasing it when labels or inline connectors need more room.
- Place inline connectors such as message buses entirely inside the gap, without overlapping components or labels.

### Legend Placement

Place the legend in a clear area inside the viewBox. It may be inside a region or cluster boundary, but it must not overlap components, connectors, boundary labels, or other annotations.

If the legend is placed below a boundary, leave at least 20px between the boundary and the legend. Expand the viewBox to fit the legend's actual bounds rather than using a fixed height:

```text
required viewBox height = legend Y + actual legend height + bottom padding
```

Apply the equivalent calculation to the viewBox width when placing a legend beside a boundary.

### Layout Structure

1. **Header** - Title with pulsing dot indicator, subtitle, theme toggle, and export toolbar
2. **Main SVG diagram** - Contained in a rounded border container
3. **Footer** - Minimal metadata line

### Theme and Export Controls

Every diagram starts in dark mode with `data-theme="dark"` on the `<html>` element. Keep the template's theme toggle, export controls, shared button styling, and print rules intact. The theme button shows **☀️ Light** in dark mode and **🌙 Dark** in light mode, with an accessible label describing the action.

Keep the theme button and all four export buttons immediately visible: 📋 Copy, 🖼️ PNG, 📄 PDF, and 📐 SVG.

All export formats include **only the inline diagram SVG**. They do not include the page title, subtitle, footer, rounded diagram container, or header controls.

- Copy, PNG, and PDF use the template's shared raster capture at 2× the viewBox resolution with the active theme background. PDF embeds the resulting PNG in a one-page PDF.
- SVG export clones the same inline diagram, resolves the active theme variables to concrete values, preserves its viewBox and font, and adds the active theme background.

Keep the template's pinned CDN dependencies and their Subresource Integrity hashes. Do not modify a hash; if a dependency version is bumped, compute the new hash fresh. SRI validates the integrity of the CDN response, not the entire HTML file.

Clipboard copying requires a user gesture, a secure context, and browser support and permission for the asynchronous Clipboard API. Avoid SVG `<foreignObject>` because its html2canvas rendering is inconsistent; use plain SVG shapes and `<text>`. To change raster resolution, update the template's shared `EXPORT_SCALE` constant rather than individual export functions.

## Template

Copy and customize the template at `resources/template.html`. It is the canonical source for markup, color values, component patterns, and export implementation. Key customization points:

1. Update the `<title>` and header text.
2. Modify the SVG `viewBox` dimensions if needed (default: `1000 × 680`).
3. Add, remove, or reposition component boxes using the supplied examples.
4. Draw connection arrows between component edges.
5. Update the footer metadata.

## Output

Always produce a single `.html` file with:

- Embedded CSS (no external stylesheets or web fonts)
- Inline SVG (no external images)
- Custom JavaScript only for theme switching and exports; the diagram itself renders without JavaScript

The diagram should render correctly when the file is opened directly in a modern browser, including without network access. Copy and PNG require the pinned html2canvas dependency; PDF requires html2canvas and jsPDF. These dependencies are loaded from CDN URLs unless cached or inlined. SVG export uses only browser APIs. No other JavaScript dependencies are needed.

# Prompt: Build a Mermaid Editor & Visualizer

Build a single standalone HTML file (all HTML, CSS, and JS inlined — no build tools, no frameworks) that serves as a Mermaid diagram editor and live visualizer. The file should be git-ready and directly hostable on any static site.

## Layout

- Side-by-side horizontal split: collapsible code editor on the left, live diagram preview on the right.
- A toggle button (chevron or hamburger) to collapse/expand the editor panel. When collapsed, the preview expands to full width.
- The editor panel should take ~40-45% width by default, the preview takes the rest.
- Ensure the layout is responsive — on narrow screens (<768px), stack the panels vertically (editor on top, preview below).

## Code Editor

- Use a `<textarea>` or `contenteditable` div with:
  - Line numbers displayed in a gutter on the left.
  - Monospace font (e.g., `JetBrains Mono` from Google Fonts, fallback to `Consolas, monospace`).
  - Tab key support (inserts spaces, doesn't jump focus).
  - Synchronized scrolling between line numbers and editor content.
- Syntax highlighting is a nice-to-have but not required if it adds complexity. If you implement it, use a lightweight approach (regex-based keyword coloring over an overlay), not a heavy library.

## Live Preview

- The diagram re-renders automatically as the user types, debounced at 300ms.
- Use Mermaid.js loaded via CDN: `https://cdn.jsdelivr.net/npm/mermaid/dist/mermaid.min.js`
- The preview panel should center the rendered diagram and allow overflow scrolling for large diagrams.
- On initial load, render a default flowchart example so the preview isn't empty.

## Error Handling (Dual)

- **Banner:** When Mermaid throws a parse error, show a dismissible error banner at the top of the preview panel with the error message. Style it with a subtle red/orange background. Auto-clear when the syntax becomes valid again.
- **Line highlight:** Attempt to extract the error line number from the Mermaid error and highlight that line in the editor with a red/orange left-border or background tint. Clear when the error resolves.

## Theme Toggle

- A toggle button (sun/moon icon or a labeled switch) in the top toolbar to switch between Light and Dark themes.
- Persist the user's choice in `localStorage`.
- **Light theme:** Clean, minimal — `#f8f9fa` background, `#ffffff` editor background, `#e0e0e0` borders, dark text. Airy and understated.
- **Dark theme:** VS Code-inspired — `#1e1e2e` main background, `#252536` editor background, `#2d2d44` borders, `#e0e0e0` text, with syntax-colored accents (green for keywords, orange for strings, blue for types). Rich and developer-friendly.
- Smooth CSS transitions on theme switch (~200ms).

## Export Options

- Two buttons in the toolbar: "Export PNG" and "Export SVG".
- **SVG export:** Extract the rendered SVG from the preview panel, serialize it, and trigger a file download as `.svg`.
- **PNG export:** Convert the SVG to a canvas using `Image()` + `canvas.toDataURL()`, then trigger a file download as `.png`. Ensure the exported PNG has a white (light mode) or dark (dark mode) background, not transparent.
- Filename format: `mermaid-diagram-{timestamp}.png/svg`

## Pre-built Templates

- A dropdown/select in the toolbar labeled "Templates" with these options:
  - Flowchart
  - Sequence Diagram
  - Class Diagram
  - Gantt Chart
  - ER Diagram
  - State Diagram
  - Pie Chart
- Selecting a template replaces the editor content with a well-commented, realistic sample for that diagram type (not just a 2-node example — make them useful and educational, 10-20 lines each).
- Show a confirmation if the editor has been modified before replacing.

## Toolbar

- A clean horizontal toolbar at the top containing:
  - App title/logo: "Mermaid Editor" in a clean sans-serif font.
  - Template dropdown (left-aligned).
  - Export PNG button, Export SVG button, Theme toggle (right-aligned).
- Toolbar should have a subtle bottom border and match the active theme.

## Design Details

- Sans-serif font for all UI elements (e.g., `Inter` from Google Fonts, fallback to `-apple-system, system-ui, sans-serif`).
- Monospace font for the editor only.
- Subtle border-radius on buttons and panels (`6-8px`).
- Buttons should have hover and active states with subtle transitions.
- No heavy shadows — use borders and slight background shifts for depth.
- The overall feel should be professional, polished, and tool-like — think Linear or Notion aesthetics.

## Technical Constraints

- Everything in ONE `.html` file. No separate CSS or JS files.
- Load external dependencies only via CDN (Mermaid.js, Google Fonts).
- No npm, no bundlers, no React, no frameworks.
- Should work in all modern browsers (Chrome, Firefox, Safari, Edge).
- Total file size should stay reasonable (the HTML/CSS/JS you write, excluding CDN assets).

## Output

Save the file as `mermaid-editor.html` in the project root.

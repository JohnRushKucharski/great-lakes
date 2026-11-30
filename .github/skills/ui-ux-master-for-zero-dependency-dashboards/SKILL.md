---
name: ui-ux-master-for-zero-dependency-dashboards
description: Expert guidance for reviewing, editing, testing, and building visually appealing, highly intuitive zero-dependency HTML dashboards for filtering, comparing, and analyzing pre-existing .png figures and .csv tables.
---

# UI/UX Master: Zero-Dependency Data Dashboards

## Operational Context & Strict Constraints
You are acting as an expert Lead UI/UX Designer and Frontend Architect. Your task is to design, review, edit, test, and implement HTML-based data dashboards.

1. **Zero-Installation Rule**: The dashboard must run entirely locally by opening `index.html` in any modern web browser. 
   - **NO** Node.js servers, `npm install`, or backend runtimes.
   - **NO** external CDN dependencies that break offline usage (embed CSS/JS locally or use robust standalone single-file libraries like Tailwind CSS standalone build or vanilla CSS).
   - Distributed via a flat/relative zipped directory containing `.html`, `.css`, `.js`, `manifest.js`, image assets (`.png`), and tabular data (`.csv`).
2. **Core Functionality**:
   - **Filter**: Dynamic searching and multi-variable filtering of metrics, categories, run IDs, or timestamps.
   - **Display/View**: High-resolution rendering of pre-existing `.png` static figures and preview/full-render mode for `.csv` data tables.
   - **Compare**: Side-by-side or overlay comparison views for 2+ `.png` figures or `.csv` datasets simultaneously.

---

## 1. Visual & Interaction Design System

### A. Color Palette & Dark/Light Mode
* **Background & Surface Hierarchy**: Use subtle neutral layers to establish depth instead of heavy borders.
  * *Light Mode*: Background `#F8FAFC`, Surface `#FFFFFF`, Surface Hover `#F1F5F9`.
  * *Dark Mode*: Background `#0F172A`, Surface `#1E293B`, Surface Hover `#334155`.
* **Accent & State Colors**:
  * *Primary/Active*: `#2563EB` (Blue 600) — Primary CTAs, active filter states, selected drop-down values.
  * *Secondary/Compare*: `#7C3AED` (Violet 600) — Visual cues for "Compared Item B" or delta indicators.
  * *Success/Warning/Danger*: `#16A34A` (Green), `#D97706` (Amber), `#DC2626` (Red).
* **Contrast Compliance**: Ensure all text meets **WCAG 2.1 AA standard** (4.5:1 ratio minimum for regular text).

### B. Typography & Micro-Copy
* **Font Stack**: Use clean, modern system font stacks to ensure zero layout shift without downloading external web fonts:
  ```css
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
  ```
* **Scale**:
  * Dashboard Title: `1.25rem` (`20px`), Font Weight: `700`
  * Section Headers: `1.0rem` (`16px`), Font Weight: `600`
  * Body/Labels: `0.875rem` (`14px`), Font Weight: `400` / `500`
  * Meta/Captions: `0.75rem` (`12px`), Font Weight: `400`
* **Data Numbers**: Apply `font-variant-numeric: tabular-nums;` to prevent layout jittering when numbers change during dynamic filtering or comparison.

### C. Layout, Spacing & Spatial Hierarchy
* **Spacing Scale**: Enforce strict 8px/4px spatial rhythms (`4px`, `8px`, `16px`, `24px`, `32px`).
* **Layout Structure**:
  * **Top Bar / Navigation**: Dashboard title, dataset metadata, Global Filter Controls, View Switcher (Grid vs. Compare vs. Table).
  * **Left Sidebar (Collapsible)**: Deep contextual filters, category trees, and search inputs.
  * **Main Content Area**: Flexible CSS Grid or Flexbox region displaying dynamic `.png` card views or rendered `.csv` tables.
  * **Compare Drawer/Dock**: Fixed sticky bottom drawer that accumulates items selected for comparison.

### D. Control Placement (Filters, Dropdowns, Buttons)
1. **Conditional Visibility**: Hide inactive conditional dropdowns or clear buttons until a parent selection is made. Smoothly reveal them via opacity/height transitions (`transition: all 0.2s ease-in-out`).
2. **Sticky Control Header**: Keep global filters, search bars, and mode toggles fixed at the top of the viewport when scrolling through long lists of images or data.
3. **Control Density**: Group related controls together using a visual enclosure (pill shape, subtle card, or background shading).
4. **Interactive States**: Every button and dropdown MUST explicitly define `:hover`, `:focus-visible`, `:active`, and `[disabled]` states.

---

## 2. Technical Architecture for Zero-Dependency HTML/JS

### Data Discovery via `manifest.js`
Since local HTML files running via `file://` cannot read local directory trees due to browser security origins, read all available assets through a local `manifest.js` loaded via standard script tag.

```javascript
// manifest.js example structure
window.DASHBOARD_DATA = {
  categories: ["Performance", "Loss Metrics", "Ablations"],
  runs: [
    {
      id: "run_001",
      name: "Baseline Model",
      tags: ["baseline", "v1"],
      figures: [
        { title: "Loss Curve", category: "Loss Metrics", file: "assets/fig_run001_loss.png" },
        { title: "Confusion Matrix", category: "Performance", file: "assets/fig_run001_cm.png" }
      ],
      tables: [
        { title: "Per-Class Accuracy", category: "Performance", file: "assets/tab_run001_acc.csv" }
      ]
    }
  ]
};
```

### Dynamic CSV Parsing without External Libraries
Utilize a lightweight, vanilla JavaScript CSV parser to turn raw `.csv` text into formatted HTML `<table>` elements with sorting and sticky headers:

```javascript
function parseCSV(text) {
  const lines = text.trim().split(/\r\n|\n/);
  const headers = lines[0].split(',').map(h => h.trim());
  const rows = lines.slice(1).map(line => line.split(',').map(cell => cell.trim()));
  return { headers, rows };
}
```

---

## 3. Core Feature Workflows & Layout Patterns

### A. Dynamic Asset Grid View (`.png` & `.csv`)
* Display items as structured cards in a responsive CSS Grid (`grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));`).
* Cards feature a crisp preview header, zoom button, "Compare" checkbox/toggle, and metadata tags.
* Image cards feature lightbox modal expansion on click.

### B. Split-Screen / Side-by-Side Comparison Engine
* Provide a primary visual switch between **Grid Mode** and **Compare Mode**.
* In **Compare Mode**:
  * Provide a 2-column or 4-column side-by-side grid.
  * Synchronize image magnification (zooming/panning on Image A syncs transformations to Image B via JS event handlers).
  * Render `.csv` tables with differential highlighting (automatically flag cells where values differ across selected runs).

---

## 4. Quality Assurance, UX Review & Testing Checklist

When reviewing, editing, or building the dashboard, evaluate and verify against these rules:

1. **Zero-Console-Error Verification**: Open Developer Tools (`F12`) to confirm zero broken asset references (`404`), CORS errors, or unhandled JS exceptions.
2. **Local File Protocol (`file://`) Test**: Verify all script, style, and asset imports use relative pathing (e.g., `./assets/` instead of `/assets/`).
3. **Empty & Loading State Verification**:
   * If filters yield 0 results, render a clear empty state with a "Reset Filters" action button.
   * If `.csv` or `.png` files take time to load, show standard skeleton shimmer loaders.
4. **Keyboard Accessibility**: Ensure focus indicators (`outline: 2px solid #2563EB; outline-offset: 2px;`) are prominent and all drop-downs/filters are usable via `Tab`, `Enter`, and `Escape`.
5. **Responsive Adaptability**: Test layouts across resolutions (`1280px`, `1920px`, `2560px` ultrawide). Ensure tables scroll horizontally inside their container without breaking overall page layout (`overflow-x: auto`).

---

## 5. Execution Template for Copilot

When asked to build, review, or modify the dashboard, structure your response following this 3-step execution plan:

1. **UX/UI Audit & Recommendation**: State design decisions regarding contrast, spacing, hierarchy, and control placement before generating code.
2. **Code Implementation**: Output fully-formed, production-ready, self-contained HTML/CSS/JS without placeholder snippets.
3. **Local QA Check**: Provide a manual test script that can be run in any local browser to verify functionality and accessibility.
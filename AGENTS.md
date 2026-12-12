# AGENTS.md

Guidelines for AI coding agents working on **3d-figure-builder** (`leenicholes1214/3d-figure-builder`) — the standalone bilingual HKDSE 3D Geometry & Exam Diagram Studio (`index.html`).

---

## 1. Communication & Workflow Rules

- **Clarify Before Executing (Traditional Chinese):** Before implementing any non-trivial feature, solid template, or layout change, ask targeted clarifying questions in **Traditional Chinese** to confirm:
  1. Specific teaching scenarios, 3D construction tools, or export formats required.
  2. Header/title preferences (**always ask** before adding a school name or custom title to the header).
  3. Layout or UX choices when multiple valid designs exist.
- **Preview & Test Before Pushing:** **Never** push or overwrite `main` (GitHub Pages) immediately after editing. Always provide a local/embedded preview first so the user can test it, and only push to `main` after explicit user confirmation.
- **HKDSE Syllabus Boundary:** Keep features aligned with the Hong Kong secondary Mathematics & HKDSE Compulsory Part syllabus (note: True Bearing / Compass Bearing is **out of syllabus** and should not be added).
- **Exact Committee Naming (if ever referenced):** Always write `Enhancing Learning and Teaching Committee` (never `Optimising`).
- **Bilingual HK Standard:** All UI labels, tool hints, toasts, and export labels must support parallel **Traditional Chinese (Hong Kong standard)** and **English** (`zh` / `en`).

---

## 2. Single-File Architecture & Deployment

This repository deploys directly to **GitHub Pages** (`https://leenicholes1214.github.io/3d-figure-builder/`) from the `main` branch root (`/`).

- **Single-File Portability:** Keep HTML, CSS, SVG 3D rendering, and JavaScript self-contained in `index.html` (no build step or bundler; external CDN only for Tailwind CSS `3.4.17` and Google Fonts `Noto Sans TC` / `Inter`).
- **Backup Before Large Edits:** Save a backup copy of `index.html` outside the repository (e.g., in the conversation scratch directory) before major patches.
- **Student Present Mode (`?present=1`):** Preserve `?present=1` / `?student=1` URL query support and `#scene=...` hash sharing so teachers can share clean read-only 360° rotatable 3D figures with students.

---

## 3. Visual, Typography & 3D Math Standards

- **Palette:** Deep maroon (`#7B2418` / `#5A180F`), warm gold (`#FFE17D`), warm off-white canvas background (`#FAF7F5`), and crisp white SVG stage.
- **Math Typography:**
  - Always use `Times New Roman` (`.math-serif`) for vertex labels, dimensions, angles, and coordinate notation.
  - Always use the true Unicode minus sign `−` (`U+2212`)—never an ASCII hyphen `-`—in displayed numbers and equations.
- **Exact 3D Geometry:**
  - Compute all solid vertices, midpoints/ratios, perpendicular feet (to lines and planes), line extensions, and angle arcs using exact 3D vector math.
  - Use **orthographic projection** with uniform 3-axis scaling and automatic dynamic hidden-line dashing based on camera orientation.
  - Preserve **📌 Set Exam View** and **🎯 Exam View** camera/fold reset, draggable vertex labels, high-res 3× PNG copy/download (Color & Exam B&W), vector SVG export, JSON save/load, and `math-hub` `DSE_3D_BANK` code snippet export.

---

## 4. Prohibited Patterns & Verification Checklist

- **No Native Browser Dialogs:** **Never** call `window.alert()`, `window.confirm()`, or `window.prompt()`—use inline modals, toast banners, and clipboard fallbacks instead.
- **Before Pushing to `main`:**
  1. Validate `<script>` blocks in `index.html` via Node.js (`vm.Script`) with **0 syntax errors**.
  2. Provide an interactive preview for the user to test and approve first.

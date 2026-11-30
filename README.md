# Universal Loom & Machine Pattern Studio

A standalone, zero-dependency single-file HTML/CSS/JavaScript web application that simulates loom weaving, samples uploaded images onto warp/weft intersections, animates alternating shuttle passes, and exports machine-readable weaving patterns (`.wif` and `.json`) across arbitrary loom sizes.

## Features

- **Loom Weaving Model (`weaveLoom`)**: Models vertical **warp** columns and horizontal **weft** picks with a binary lift matrix (`1` = warp lifted over weft, `0` = warp lowered / weft over warp), alternating left-to-right and right-to-left shuttle travel per pick, and top/under thread shading.
- **Built-in Weave Drafts**:
  - **Plain Weave (Tabby)**: `(row + col) % 2 === 0`
  - **2/2 Twill**: `(row + col) % 4 < 2`
  - **Herringbone**: Reversing 8-column twill period
- **Uploaded Image Sampling (`sampleImageRgba`)**: Draws any uploaded image onto an offscreen `<canvas>` sized to `(warps × wefts)` using aspect-ratio-preserving cover cropping, auto-adjusting weft count to match image proportions.
- **Any Machine Size & Presets**: Supports custom warp and weft dimensions (`1` to `10,000`) plus presets for 8-shaft table looms (`48 × 48`), 24-shaft dobby looms (`120 × 96`), 512-hook jacquard looms (`512 × 256`), and 1,344-hook TC2 looms (`1344 × 480`).
- **Hybrid Rendering & Frame-Paced Shuttle Animation**:
  - Automatically uses **DOM Grid** cells for smaller looms (`<= 2,500` intersections) and switches to **HTML5 `<canvas>`** for larger looms (with a manual **Auto / DOM / Canvas** override).
  - Animates shuttle picking via `requestAnimationFrame` with adaptive per-frame batching so large patterns complete smoothly.
- **Machine Pattern Export**:
  - **`.WIF` (Weaving Information File v1.1)**: Plain-text loom exchange format including `[WARP]`, `[WEFT]`, `[COLOR PALETTE]`, `[WARP COLORS]`, `[WEFT COLORS]`, and bottom-to-top `[LIFTING]` picks.
  - **`.JSON`**: Structured pattern export containing dimensions, draft name, shuttle direction per pick, and lifted warp column indices.

## Usage

1. Save the HTML code as `index.html` (or `loom.html`).
2. Open the file directly in any modern web browser—no build step, server, or external dependencies required.
3. Choose a **Machine Preset** or enter custom **Warps** and **Wefts**, optionally **Upload Image**, and select a **Weave Draft**.
4. Click **Weave Instant** to render immediately or **Animate Shuttle** to watch the picks weave across the grid.
5. Click **Save Pattern (.WIF)** or **Save Pattern (.JSON)** to download the generated machine pattern file.

## Customizing Drafts & Palettes

- **Add a new weave structure**: Add a `(row, col) => boolean` predicate function to the `DRAFTS` object and a matching `<option>` in `#draftSelect`.
- **Change default thread colors**: Pass custom `warpPalette` and `weftPalette` hex arrays into `weaveLoom(...)` when no image is uploaded.
- **Adjust renderer threshold**: Change `DOM_CELL_THRESHOLD` in the `<script>` block to raise or lower the cell count where automatic rendering switches from DOM to `<canvas>`.

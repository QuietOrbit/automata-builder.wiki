# Export System

Exports the automaton canvas as SVG, PNG, JPEG, or JSON. The pipeline clones the live SVG, inlines computed styles (resolving CSS custom properties), computes content bounds, and renders to the target format.

## SVG Export

### Pipeline

```mermaid
flowchart TD
    A["Live SVG element"] --> B["computeContentBounds()<br/><i>tight AABB + 80px padding</i>"]
    B --> C["Clone SVG<br/><i>deep copy</i>"]
    C --> D["inlineStyles()<br/><i>resolve CSS variables →<br/>inline style attributes</i>"]
    D --> E["Remove grid elements<br/><i>.grid-bg, #grid, #grid-major</i>"]
    E --> F["Insert background rect<br/><i>color from --color-bg</i>"]
    F --> G["Set viewBox to<br/>content bounds"]
    G --> H["Serialize to XML string"]
```

### Style Inlining

The live SVG uses CSS custom properties (`--color-state-fill`, `--color-transition`, etc.) that won't work in a standalone SVG file. `inlineStyles()` resolves these by reading **computed styles** from the original DOM elements:

```typescript
const INLINE_PROPS = ["fill", "stroke", "stroke-width", "font-family", "font-size"];

// Walk both trees in parallel
for (let i = 0; i < origElements.length; i++) {
  const computed = globalThis.getComputedStyle(origElements[i]);
  for (const prop of INLINE_PROPS) {
    const value = computed.getPropertyValue(prop);
    if (value) {
      cloneElements[i].style.setProperty(prop, value);
    }
  }
}
```

This automatically handles light/dark mode — the exported SVG contains the **currently active** theme colors as resolved RGB values.

### Content Bounds

`computeContentBounds()` computes a tight AABB around all state positions with 80px padding (enough for state radius 30 + accept ring 5 + start arrow 45):

```typescript
function computeContentBounds(positions: Position[], padding = 80): Bounds | null
```

Returns `null` for an empty automaton (no export possible).

## Raster Export (PNG / JPEG)

Renders the SVG to a `<canvas>` element at 2x resolution for retina-quality output.

### Pipeline

```mermaid
flowchart TD
    A["Prepared SVG"] --> B["Serialize to XML string"]
    B --> C["Encode as data URL<br/><i>data:image/svg+xml;charset=utf-8,...</i>"]
    C --> D["Load as &lt;img&gt;"]
    D --> E["Create &lt;canvas&gt; at 2x"]
    E --> F{"JPEG?"}
    F -- Yes --> G["Fill white background"]
    F -- No --> H["Draw image onto canvas"]
    G --> H
    H --> I["canvas.toBlob()<br/><i>PNG: lossless / JPEG: 0.95</i>"]
```

**Why 2x?** Standard screens render at 1x, but retina/HiDPI screens use 2x pixel density. Rendering at 2x ensures crisp output on all displays.

**JPEG white fill:** PNG supports transparency, but JPEG does not. Without the white fill, transparent areas would render as black.

## File Saving

### File System Access API (Chromium)

On Chromium browsers (Chrome, Edge), the app uses the File System Access API for a native save dialog:

```typescript
if ("showSaveFilePicker" in globalThis) {
  const handle = await globalThis.showSaveFilePicker({
    suggestedName: filename,
    types: [{ accept: { "image/png": [".png"] } }],
    startIn: lastDirectoryHandle,   // Cached from previous export
  });
  const writable = await handle.createWritable();
  await writable.write(blob);
  await writable.close();
}
```

**Directory caching:** after a successful save, the parent directory handle is cached in module scope. The next export dialog opens in the same directory, improving the workflow for repeated exports.

**Cancellation is silent:** if the user cancels the dialog, the catch block returns without error.

### Anchor Fallback (Firefox / Safari)

On browsers without File System Access API:

```typescript
function triggerDownload(blob: Blob, filename: string) {
  const url = URL.createObjectURL(blob);
  const a = document.createElement("a");
  a.href = url;
  a.download = filename;
  a.click();
  URL.revokeObjectURL(url);
}
```

This creates a temporary object URL, triggers a download via a hidden anchor element, then revokes the URL to free memory.

## JSON Export / Import

JSON export/import lives in the automaton store (not `utils/export.ts`):

```typescript
// Export
function exportJSON(): AutomatonExport {
  return {
    version: 1,
    automaton: { ...deep copy of all state... },
  };
}

// Import
function importJSON(data: AutomatonExport) {
  if (data.version !== 1) return;  // Forward compatibility
  // Restore all state...
}
```

The `AutomatonExport` wrapper includes a `version` field for future format changes. Viewport state (pan, zoom) is preserved in the export so the view looks the same when reimported.

## Key File

- `utils/export.ts` — SVG/PNG/JPEG export pipeline, style inlining, file saving

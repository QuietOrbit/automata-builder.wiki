# Canvas and Viewport

The canvas is a standard SVG element. All pan and zoom is achieved by manipulating the SVG `viewBox` attribute — no CSS transforms, no canvas/WebGL.

## ViewBox Model

The viewBox defines which rectangle of world space is visible:

$$\texttt{viewBox} = \text{"}p_x \;\; p_y \;\; W_{\text{screen}} / z \;\; H_{\text{screen}} / z\text{"}$$

- $p_x, p_y$ — top-left corner of the visible region in world coordinates
- $W_{\text{screen}} / z$ — visible width in world units (shrinks as zoom increases)
- $H_{\text{screen}} / z$ — visible height in world units

Zooming in (larger $z$) makes the viewBox smaller, showing less world space but at higher magnification. Zooming out makes it larger.

## Coordinate Transforms

### Screen to World

Converts mouse/pointer coordinates (client pixels) to SVG world coordinates:

$$w_x = \frac{s_x - \text{rect.left}}{z} + p_x \qquad w_y = \frac{s_y - \text{rect.top}}{z} + p_y$$

### World to Screen

The inverse transform:

$$s_x = (w_x - p_x) \cdot z + \text{rect.left} \qquad s_y = (w_y - p_y) \cdot z + \text{rect.top}$$

## Panning

Panning is implemented as pointer event handlers on the SVG background:

1. **`onPanStart`** — Records the screen-space starting position
2. **`onPanMove`** — Computes screen-space delta, scales by `1/zoom`, updates `pan.x/y`
3. **`onPanEnd`** — Clears panning state

The $1/z$ scaling is critical: at 200% zoom, a 100px mouse movement should only shift the world by 50 units. At 50% zoom, the same movement shifts by 200 units.

## Wheel Zoom (Cursor-Preserving)

The most important UX detail: **the point under the cursor stays fixed during zoom**.

```typescript
function onWheel(event: WheelEvent) {
  // 1. Record world position under cursor BEFORE zoom
  const worldBefore = screenToWorld(event.clientX, event.clientY);

  // 2. Apply zoom
  const delta = -event.deltaY * ZOOM_SENSITIVITY;
  const newZoom = clamp(zoom * (1 + delta), MIN_ZOOM, MAX_ZOOM);

  // 3. Adjust pan so cursor stays over same world point
  pan.x = worldBefore.x - (event.clientX - rect.left) / newZoom;
  pan.y = worldBefore.y - (event.clientY - rect.top) / newZoom;

  zoom = newZoom;
}
```

**Why this works:** if the cursor was at world point $W$ before zoom, we solve for the new pan that maps the same screen pixel back to $W$ under the new zoom level:

$$p_x' = W_x - \frac{s_x - \text{rect.left}}{z'}$$

## Button Zoom

Zoom in/out buttons use a `ZOOM_STEP` of 1.25 (same as Figma/Google Maps). Unlike wheel zoom, button zoom **centers on the viewport** rather than the cursor:

```typescript
function zoomToCenter(targetZoom: number) {
  const center = {
    x: pan.x + rect.width / zoom / 2,
    y: pan.y + rect.height / zoom / 2,
  };
  zoom = clamp(targetZoom, MIN_ZOOM, MAX_ZOOM);
  pan.x = center.x - rect.width / zoom / 2;
  pan.y = center.y - rect.height / zoom / 2;
}
```

## Fit to Content

`fitToContent()` computes the union AABB of all state bounding boxes (accounting for circles, labels, self-loops, and start arrows), then sets zoom and pan to center the content with padding.

The zoom is chosen so the content fills the viewport:

$$z = \min\!\left(\frac{W_{\text{screen}}}{x_{\max} - x_{\min}},\;\; \frac{H_{\text{screen}}}{y_{\max} - y_{\min}}\right)$$

Then pan is set so the content center aligns with the viewport center.

## Drag System

State node dragging is handled by `useDragState`:

### Grab Offset

When a drag starts, the offset from the cursor to the state center is recorded:

```typescript
const worldPos = screenToWorld(event.clientX, event.clientY);
dragOffset = {
  x: state.position.x - worldPos.x,
  y: state.position.y - worldPos.y,
};
```

During drag, the state position is always `cursor + offset`, so the node doesn't snap to the cursor.

### 4px Threshold

A `DRAG_THRESHOLD` of 4 screen pixels prevents click jitter from being interpreted as a drag. The check uses squared Euclidean distance for efficiency:

```typescript
if (dx * dx + dy * dy < DRAG_THRESHOLD * DRAG_THRESHOLD) return;
hasDragged = true;
```

The `hasDragged` flag is used by click handlers to distinguish "clicked a state" from "dragged a state".

## Viewport Store

The viewport store (`stores/viewport.ts`) is a lightweight signal bridge between the sidebar and canvas. It uses a **monotonic counter pattern**:

```typescript
// Sidebar triggers fit
viewportStore.requestFitToContent();  // fitRequestId++

// Canvas watches the counter
watch(() => viewportStore.fitRequestId, () => {
  fitToContent(visualInfos);
});
```

This avoids tight coupling — the sidebar doesn't call canvas methods directly. The store also syncs `panX`, `panY`, and `zoom` back from the canvas so viewport state survives JSON export/import.

## Constants

| Constant | Value | Purpose |
|----------|-------|---------|
| `MIN_ZOOM` | 0.2 | Fully zoomed out |
| `MAX_ZOOM` | 5 | Fully zoomed in |
| `ZOOM_SENSITIVITY` | 0.001 | Wheel deltaY multiplier |
| `ZOOM_STEP` | 1.25 | Button zoom step |
| `DRAG_THRESHOLD` | 4px | Min distance to start dragging |

## Key Files

- `composables/useCanvasInteraction.ts` — pan/zoom, coordinate transforms, fit-to-content
- `composables/useDragState.ts` — state dragging with grab offset and threshold
- `stores/viewport.ts` — fit signal, fullscreen toggle, viewport sync

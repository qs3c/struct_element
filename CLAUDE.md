# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build Commands

```bash
npm run dev      # Start Vite dev server
npm run build    # TypeScript check + production build
npm run lint     # Run ESLint (config file missing, can be ignored)
npm run preview  # Preview production build
```

No test framework is currently configured.

## Architecture

This is a code structure visualization tool built on top of Excalidraw. It uses a **three-layer composited architecture**:

1. **Excalidraw Canvas** (base): Official Excalidraw drawing application
2. **Struct Box Overlay** (middle): React components positioned absolutely over the canvas
3. **Animation Canvas** (top, z-index: 1): HTML5 Canvas for flowing line animations

### Key Pattern: Custom Elements via customData

Struct boxes are standard Excalidraw `rectangle` elements with metadata stored in `customData`:
- Elements are identified by `customData.type === 'struct-box'`
- Metadata includes: name, fields, methods, description, descriptionTitle, currentView, fontSize, color
- **Important**: The underlying rectangle is transparent (`strokeColor: 'transparent'`, `backgroundColor: 'transparent'`) - all visuals come from the overlay component
- Initial size: 280px × 200px

### Position Synchronization

All coordinates transform through `calculateElementPosition()` in `utils/position.ts`:
- Converts Excalidraw canvas coordinates to screen coordinates
- Accounts for zoom level and scroll position
- Struct boxes use absolute positioning with base `pointerEvents: none`
- Interactive regions selectively enable `pointerEvents: auto` when selected

### State Flow

No external state library. Changes flow:
1. User action → `setState`
2. `excalidrawAPI.updateScene()` updates canvas
3. Excalidraw `onChange` handler syncs back to React layer

### Event Handling Strategy

- Base overlay layer has `pointerEvents: none` to let events pass to Excalidraw
- Interactive regions (header, content when selected) toggle `pointerEvents: auto`
- Drag handlers use global `document` event listeners to track mouse outside canvas
- Drag delta is scaled by zoom factor for consistent movement
- In connect mode, clicking header always triggers `onSelect()` regardless of selection state

### Connection System

Press `C` key or click "Connect" button to enter connect mode:
1. Click first struct box (shows "起点" label)
2. Click second struct box
3. Connection created, automatically exits connect mode

Press `Escape` to cancel connect mode. Connections stored in component state, rendered by `FlowingLines.tsx` using Canvas API.

### Animation

`useAnimation.ts` hook manages `requestAnimationFrame` loop:
- Three line styles: straight, curve (quadratic Bezier), orthogonal (right-angle)
- Features: dashed flowing lines, animated dot with gradient, directional arrows
- Only runs when connections exist
- Clears canvas when disabled (fixes "static line" issue after clearing)

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `C` | Toggle connect mode |
| `Escape` | Exit connect mode |

## Key Files

| File | Purpose |
|------|---------|
| `components/ExcalidrawWrapper.tsx` | Main orchestration, toolbar, state management, import/export |
| `components/StructBox/StructBoxContainer.tsx` | Struct container with view switching, drag handling, color config |
| `components/PropertiesPanel.tsx` | Left sidebar: color, font size, line style, info display |
| `components/StructBox/FieldsView.tsx` | Fields list view with expand/collapse, editable |
| `components/StructBox/MethodsView.tsx` | Methods list view with expand/collapse, editable |
| `components/StructBox/DescriptionView.tsx` | Description/info view, editable title and content |
| `hooks/useExcalidrawSync.ts` | Syncs Excalidraw state to React, RAF throttled, import functionality |
| `hooks/useAnimation.ts` | Canvas animation loop for flowing lines |
| `utils/position.ts` | Viewport coordinate transformations |
| `types/index.ts` | TypeScript definitions, `createDefaultStructBox()` helper |

## Toolbar Buttons

- **Import**: Load JSON file with struct definitions and connections
- **Add Struct**: Create new struct box at viewport center
- **Connect [C]**: Toggle connect mode for creating lines between structs
- **Clear Lines**: Remove all connections (only visible when connections exist)
- **Clear All**: Remove all structs and connections (with confirmation)

## Properties Panel (Left Side)

Visible when a struct is selected:
- **Color**: 6 preset colors + custom hex color input
- **Font Size**: S/M/L options
- **Line Style**: Straight, Curve, Orthogonal
- **Info**: Shows description preview and field/method counts

## Technical Notes

- **Color System**: 6 presets (blue, green, black, orange, red, gray) + custom hex colors with auto-generated light/gradient variants via `getColorConfig()`
- **Font Sizes**: Three levels (s/m/l) via CSS classes `.font-size-s`, `.font-size-m`, `.font-size-l`
- **View Cycling**: Fixed array `['description', 'fields', 'methods']`
- **Metadata Updates**: Shallow merge with spread operator (no deep merge)
- **Vite Config**: Sets `process.env.IS_PREACT = 'false'` for Excalidraw compatibility
- **Content Overflow**: Long method signatures are left-aligned with right-side truncation via `overflow: hidden` and `white-space: nowrap` on `.item-signature`

## Import JSON Format

```json
{
  "structs": [
    {
      "name": "StructName",
      "fields": [
        { "name": "fieldName", "type": "string", "description": "..." }
      ],
      "methods": [
        { "name": "methodName", "params": "arg: type", "returnType": "void", "description": "..." }
      ],
      "description": "...",
      "descriptionTitle": "Overview"
    }
  ],
  "connections": [
    { "from": "StructA", "to": "StructB" }
  ]
}
```

## Cross-Device Development Workflow

This project uses `progress.md` to track development progress across multiple devices.

### Commands

| User Says | Action |
|-----------|--------|
| "推送" / "sync" / "push" | Update `progress.md`, commit all changes, push to GitHub |
| "继续开发" / "读取进度" | Read `progress.md` to understand previous progress |

### Sync Command Behavior

When user says "推送", "sync", or "push":
1. Update `progress.md` with latest changes and decisions
2. `git add -A`
3. `git commit` with descriptive message
4. `git push`

### On Another Device

1. User runs `git pull` first
2. User tells Claude Code "继续开发" or similar
3. Read `progress.md` to understand context and continue work

### GitHub Repository

https://github.com/qs3c/struct_element.git

# Plan: viewport overhaul (display options, numbers, wireframe, camera views)

Status: decisions settled with the developer (2026-12-08); not started. This file tracks the build. When a slice lands, `docs/ARCHITECTURE.md` (Viewport) is updated in the same change and the decisions below go into an ADR with the first slice.

## Goal

The viewport shows what a modeler needs to read geometry: every point, point and primitive numbers that hide behind the mesh, a wireframe mode, and camera controls (home, frame, views along an axis) from a toolbar, a gizmo and keys.

Not in scope: orthographic projection (views along an axis stay in perspective; a follow-up, #85), vertex numbers, attribute visualisation beyond `N` and `Cd`, saving the view in the scene file.

## What exists

- Point and primitive numbers: `#pt` / `#prim` buttons in a corner, DOM spans (at most 2000), drawn through the mesh; a primitive's number at the mean of its points' screen positions.
- Points: only loose points are drawn.
- One shading mode: shaded faces with edges on top.
- Camera: tumble, pan, dolly with the mouse (unchanged by this plan); F frames all.

## Decisions

1. **Display toolbar** (#54): a vertical strip of icons along the right edge of the viewport (as Houdini's display options bar; icons our own). It replaces the `#pt` / `#prim` corner buttons. The gizmo sits in the top-right corner above it.
2. **Display options** (#55) are one plain object, `DisplayOptions`: `points` (all points as dots), `pointNumbers`, `primitiveNumbers`, `shading` (`"wireframe" | "shaded" | "shadedWire"`). Kept in localStorage (read and written in try/catch; defaults when unavailable), not in the scene file. The camera is not saved.
3. **Hidden numbers** (#56): a number is drawn only when its element is not hidden by the mesh, decided with the depth buffer: after drawing, read depth once per frame (only while numbers are on) and compare with each label's depth. The decision (`visibleLabels(labels, depth, width, height)`) is a pure function tested in Node; only `readPixels` is in the DOM edge. In wireframe every number is drawn. A primitive's number sits at the projection of its 3D centroid. Numbers are drawn on one 2D canvas over the viewport, not as DOM spans.
4. **Wireframe** (#57): `shading` cycles wireframe → shaded → shaded + wire (the current look). In wireframe, edges and curves are drawn without faces and without depth occlusion.
5. **Views along an axis** (#58): the camera turns to look along the axis and frames the geometry; the projection stays perspective. From the gizmo: front, back, left, right, top, bottom; dragging the gizmo tumbles. From keys: Space+2 top, Space+3 front, Space+4 right, Space+1 back to the free view the camera had before the last axis view. No numpad keys.
6. **Keys** (#59) over the viewport: W cycles shading; H home (the default camera, everything framed); F frames the selection when there is one, else everything. Points and numbers have no keys, only toolbar buttons. Existing keys (S, 2, 4, Esc, Delete, G) are unchanged; Space+digit does not collide with 2 and 4.

## Slices

Each slice is one PR into `develop`, with its tests, a CHANGELOG line, and the ARCHITECTURE.md Viewport section brought up to date.

1. **Toolbar and display options.** (#54) `DisplayOptions` type, defaults, localStorage load/save (`displayOptions.ts`, pure parts tested in Node); the vertical toolbar replacing the corner buttons (`toolbar.ts` in the DOM edge); `Viewport.setDisplayOptions()` / `displayOptions()`. DOM test: a click toggles an option and it survives a remount. ADR for decisions 1–6.
2. **All points.** (#55) `meshBuffers` gains every point's position; the renderer draws them when `points` is on. Loose points stay always visible.
3. **Numbers.** (#56) Primitive centroid projection (`numberLabels`); a 2D canvas overlay for labels; depth readback and `visibleLabels`. Node tests: a cube's back corners and faces are hidden in shaded mode, all shown in wireframe.
4. **Wireframe.** (#57) `shading` in the renderer: which passes run and with what depth test; W key. DOM test: W cycles the mode.
5. **Home and frame selection.** (#58) `homeCamera(bounds, aspect)` and `selectionBounds(geometry, selection)` in pure code; H, F, toolbar buttons.
6. **Axis views and gizmo.** (#59) `axisView(camera, axis, bounds, aspect)`: yaw and pitch for each of the six directions (pitch clamped as tumble clamps it); the gizmo's layout and hit test from the camera (`gizmo.ts`, pure); drawing it on the overlay canvas; Space+digit keys; Space+1 returns to the remembered free camera. Node tests for every axis direction and the hit test; DOM test: a click on the gizmo's top circle gives the top view.

## After the overhaul

7. **Orthographic camera** (#85). A projection switch in `Camera`; whether axis views switch to it automatically is decided with the developer before building.

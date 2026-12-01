---
name: clearly-design
description: Create and revise a native editable design on a Clearly canvas from a request, brand or supplied SVG through MCP tools.
---

# Design on Clearly

Read the workspace brand with clearly_read {type:"brand"}. For new visual work, load the craft with clearly_skill_read ux-design-fundamentals and art-direction. Create a composition with clearly_create, then build each section in ONE clearly_canvas_add call (up to 300 nodes, in reading order): named frames, shapes and text, pen paths (type "path" with d, points or a shape preset) and groups of the layers made earlier in that call (type "group", children); its ops add arrows (connect), copies, live cards, imports and variant sheets in the same call. Then make the section’s layout one clearly_canvas_update call: ops such as auto-layout, wrap, arrange and variable, followed by patches. People watching the canvas see each layer land in turn. All required operations are MCP tools; no local script or executable is needed.

Build artwork as named native path, shape, text and group layers so each part remains editable. Import existing SVG with clearly_canvas_add ops:[{op:"import-svg"}]; expansion reports native layers and retained fragments. Export a native design as SVG with clearly_canvas_export when the person asks for an SVG file.

clearly_canvas_read returns full editable fields and canvasNodesRev. Stored positions are world coordinates; creation with parentId uses parent-relative positions. Prefer targeted edits: one clearly_canvas_update call takes edits:[{ids, patch}] for every layer a revision touches plus any ops, as one revision; clearly_canvas_read view "text" measures texts:[…] and view "measure" answers spacing and overlap questions. Whole-scene replacement requires expectedRev; on a conflict re-read and merge. Preserve unrelated human work.

clearly_canvas_review {target,ids:[artboard id]} returns the saved revision, layout findings and an MCP PNG image. Inspect that image, fix defects, and review again; accept:[{check, ids, reason}] keeps a deliberate finding visible without blocking, and one rule may name every layer with that finding. A clean verdict checks mechanics. Say explicitly when pixels, fonts or media could not be verified.

Track the design work as a ticket, as the connector instructions say; clearly_create makes project, board and ticket artifacts. File a canvas with clearly_edit {type:"composition",target,changes:{file:{projectId}}}. Reuse an existing project; unfiled work remains private.

Use clearly_components_list and clearly_component_read, then clearly_components_instantiate to reuse the workspace library and bound brand. Keep copy in native text nodes.

Use filled frames for sections, cards, sidebars and toolbars, with their contents parented inside, and keep positioned artwork in named artwork frames. Use clearly_canvas_update ops auto-layout for rows, stacks and grids (Hug / Fixed / Fill, min and max, wrap, Auto spacing); children flow in layer order, and child settings are patch fields on the child. The variable op creates and binds workspace variables and text styles and sets light or dark mode; clearly_canvas_read view "variables" lists them. Apply gradient and effects with native node properties or targeted patches.

Draw Bézier curves as path nodes in clearly_canvas_add: anchors and hIn/hOut are parent-relative with parentId, otherwise canvas coordinates. Handles are positions, not offsets. Read the vector network (clearly_canvas_read view "vectors") before editing vertices and handles with the update vertex ops; edits use node-local units.

Group new layers in the same clearly_canvas_add call; group, wrap, arrange, order, flip, rotate and boolean existing layers with clearly_canvas_update ops, and copy them with the add ops duplicate and repeat. Prototype links are update ops link / unlink / set-start. A frame or group carries its descendants.

Before completion inspect the hierarchy, then resize a representative container and extend its copy on a duplicate. Verify reflow and containment separately from the rendered review; a clean pixel review alone does not verify document structure.

Read the artboard, review and inspect its saved pixels, export the requested format, and include the returned openUrl in the handoff.

Choose hierarchy, grid, type scale and colour roles before adding nodes. Name each layer by its visual part. Measure text before placement. If expansion retains SVG fragments, identify which parts are still SVG; never call a redraw a pixel-faithful trace.

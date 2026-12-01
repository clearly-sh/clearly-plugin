---
name: clearly-review
description: Verify the saved canvas, inspect its rendered image, fix defects and deliver an SVG or PNG export through Clearly.
---

# Review and deliver

Read with clearly_canvas_read. Review explicit artboard ids with clearly_canvas_review. Inspect the returned MCP image for hierarchy, spacing, type, legibility and imagery. Fix meaningful findings with clearly_canvas_update and review the new revision. Never claim pixels were verified when the preview failed or could not be inspected.

Use clearly_canvas_export with explicit artboard ids and format svg or png. This creates a private export file and returns its download link. Canvas text remains editable even when SVG exports outline glyphs. Include composition openUrl and export link. A local preview does not prove editor rendering; identify fidelity warnings. Raster tracing belongs to Clearly Vectorizer.

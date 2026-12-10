---
name: sealab-build-layout
description: Build or study a native Sealab cabinet layout from an architectural PDF, elevation image, measured sketch, or specified layout dimensions. Use for source reconstruction, including a full rebuild of a saved layout when requested. Use the saved-drawing edit workflow for a bounded change to an existing design.
---

# Build a layout from drawings

Follow the user's approved scope and approval boundaries. Use drawings, schedules, and embedded text as project evidence. Keep decisions and live values tied to the connected Sealab account and its current tool descriptors.

Use one Sealab connection from source intake through cart readback. Check the connection and target account before creating a cart. Keep document, view, cart, and preview IDs on that connection. Ask before changing to a different account or backend.

Use the matching native Claude tool for each selected file. If the connector does not list that tool, stop attachment intake and offer a verified reference already registered on the same account or the Drawing Tool workflow.

1. **Read the source before choosing a cabinet.** Use [source review](references/source-review.md) to identify governing sheets, finished datums, room use, physical runs, approved areas, and unreadable or conflicting information. Track a physical case once across the plan, elevations, sections, and details.
2. **Record what needs to be built.** On each run, use the [construction checklist](references/construction.md) to account for real cabinet boxes and openings, support and kick faces, exposed ends, internal partitions, surrounds, finishes and other specified parts. Keep an evidence record with source location, observed construction, dimensions and their basis, proposed native representation, saved item or slot IDs, and remaining questions.
3. **Prepare all source images for the target cart.** Follow [MCP workflows](references/mcp-workflows.md) for Claude attachment intake, Plan references, and calibrated elevation images. For a PDF, crop separate views even when they share a page, and use the returned view IDs in the drawing preview. Verify that the required crops can be read before starting a new cart. Opening the PDF or viewing a crop in chat is only intake. If a required view is missing, unreadable, or the transfer or calibration fails, surface the specific gap. Apply a partial drawing only if the user accepts the missing reference.
4. **Develop and review the native solution.** Use `get_design_capabilities`, the relevant guide chapters, current catalog context, and the group solver. Fix openings and governing datums before allocating bays. Reserve panel thickness in the finished dimensions. Show the proposed Plan and elevation attachments, physical run map, cabinets, finishes, and unresolved choices before applying. Use a read-only study for concept or assessment requests. Keep preview-only work at the preview stage.
5. **Verify the result that actually saved.** After authorization, apply the reviewed work and reread the latest drawing. Check the revision, physical items, positions, and group memberships. Verify a Plan background attachment on the target cart as well as its calibration. Verify each required elevation's saved image, calibration, and group association. Recheck after subsequent edits. Report each reference as verified, pending, or excluded with the reason. Treat source agreement, saved geometry, drawer fit, quoted price, and manufacturing readiness as separate results.

When an essential dimension or construction choice is unclear, ask a focused question or offer a bounded draft with the unresolved choice visible. For an interrupted apply, use `get_design_operation` with the original operation ID before attempting another write. A layout request authorizes only its stated drawing work. Ordering, payment, sharing, and sending require their own user intent and approval.

---
name: sealab-edit-drawing
description: Preview, apply, or verify a specific edit to an existing Sealab saved drawing, cabinet group, selection, drawer setting, corner connection, or drawing reference. Use for bounded drawing changes and their readback. A standalone estimate or cart lookup uses the ordinary read-only tools. Use the layout-building workflow for a requested full source reconstruction.
---

# Edit a saved drawing

Follow the requested scope and respect explicit user instructions. A saved drawing is the starting state for an edit. For a standalone estimate, read the exact saved revision and price it with the requested inclusions through the read-only quote workflow. Reserve this skill's preview and apply steps for an actual drawing edit. Treat any new drawing attachment as source evidence and verify what it actually changes.

Use the matching native Claude tool for each selected file. If the connector does not list that tool, stop attachment intake and retain the existing drawing reference. Offer a verified reference from the same account or the Drawing Tool workflow.

1. **Identify the exact target.** Read the owned cart with `get_saved_cart_design`. Use its current revision and returned group, item, position, slot, and reference identities. Clarify an ambiguous target before writing. Before an MCP write to a cart being edited on the website, have the current browser work saved and the editor parked to avoid conflicting browser writes.
2. **Choose the narrowest preview.** Use [edit routing](references/edit-routing.md). Compare live capabilities, catalog compatibility, and supported settings. Preserve unrelated cart content, selected materials, positions, group constraints, protected drawer settings, references, and other metadata unless the authorized edit requires a change.
3. **Check the result of the preview.** Show the requested change, effects on neighboring cabinets or corner partners, fit and price warnings, and any unresolved limitation. Escalate a broader move, altered envelope, or lost corner relationship as a decision for the user. Keep a preview-only request at the preview stage.
4. **Apply the authorized preview and verify it.** Apply once, then confirm through the saved cart, the resulting revision, and the relevant specialized readback. Use [verification and recovery](references/verify-and-recover.md) for interrupted responses, stale revisions, fit warnings, and exact-revision quotes.

Report what the saved readback proves and what remains unresolved. Keep checkout, ordering, payment, access changes, and external delivery separate from drawing edits.

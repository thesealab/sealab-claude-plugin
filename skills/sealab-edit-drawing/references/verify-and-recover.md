# Verify and recover a saved drawing edit

## Review the proposed change

- Record the saved cart ID, current revision, target names and stable identities, and the material change the user can verify. Compare the preview to those facts and review registration, finished extents, appliance apertures, physical support, and corner neighbors when they are affected.
- For a resize, compare the placement anchor and the stored back-edge midpoint separately. Keeping the anchored edge fixed can change a midpoint coordinate. Report the fixed edge and any coordinate changes in the preview and saved readback.
- Show warnings alongside their affected positions. A draft with unverified drawer fit or incomplete prices can still be a draft when the normal tool allows it. An authoritative quote uses the exact saved revision and selected inclusions. Use `validate_saved_cart_drawers` or the current detailed fit path for authoritative drawer follow-up. Keep a manufacturing hold visible even if the preview geometry is valid.
- Where the user asked only for an estimate or information, use available read or study tools and leave the saved cart untouched. Preview approval covers the exact reviewed change. A materially different preview needs another review.

## Recover the actual outcome

1. Apply the reviewed `previewId` once when the change is authorized. Keep the returned receipt and new revision. Read `get_saved_cart_design` to check the persisted target and unaffected neighbors. When relevant, check corners in `review_saved_cart_design`, verify drawer acknowledgement and fit, or check attachment and calibration through saved readback.
2. If a revision is stale or the preview expired, reread the saved drawing. Compare the intervening state to the intended change. Create a fresh preview from the new revision before applying.
3. If the reply was interrupted or the outcome was unconfirmed, call `get_design_operation` with `operationId` for a prepared preview. Use the identifiers supplied by the tool for other supported receipt types, such as `creationId` for directory cart creation or `targetId` and `editId` for a direct drawing edit. A committed receipt means read back the existing result. If status remains unknown or pending, keep it visible and avoid another mutation until the outcome is established.

Finish with the exact target and what was verified on the saved revision, plus any unchanged-by-design geometry the user explicitly asked to protect. If readback is unavailable, describe which result remains unconfirmed.

# Amazon listing fixes: December 18, 2026

Summary of the listing updates made through MixShift, what is still open, and feedback on the integration.

## Files

- `Skratch_Amazon_Cases_to_Open.docx`: case log, Cases 1 to 8, with the December 18 status of each.
- `Skratch_Listing_Fixes_Still_Needed.docx`: fixes still needed that are not on the case log.

## Today's actions

Each update was previewed, checked against the pack, and approved before commit. Amazon accepted updates on 18 SKUs:

- **Diet tags:** removed keto from SDM-MG-440g-CAF. Added gluten free, kosher, vegan and plant based to SDM-AC-440G.
- **Caffeine:** added 50 mg per serving to SDM-MG-440g-CAF and 3S-OGB0-4JYD.
- **Item weight:** corrected the swapped Strawberry Lemonade tubs. SDM-SL-1320g is now 1320 g and SDM-SL-440g is now 440 g.
- **Counts:** SDM-PG-22g/20 now has 20 items, SDM-AC-440G has 1 item, and RDM-HO-50g/10 has 10 servings.
- **Nutrition:**
  - Added a full panel for Apple Cider, SDM-AC-440G (80 cal, sodium 370 mg).
  - Added 80 calories and sodium 400 mg to Blood Orange, SDM-BO-440g.
  - Sent single per-serving records for:
    - SDM-LL-22G/20
    - RDM-HO-50g/10
    - HCDM-LL-53g/8 and HCDM-RB-53g/8
    - ECS-OR, ECS-RB, ECS-SC and ECS-VAR-50g/10
    - ECS-VAR-750g
- **Item Highlight:** removed "helps prevent cramping" from BDM-UN-165g.

## Still open

- **Duplicate nutrition records on 11 listings.** For nutrition, "replace" added the new record next to the old ones instead of replacing them. These must be removed by hand in Seller Central. See the fixes document.
- **Catalog issues on the case log (Cases 1 to 8):**
  1. 380 mg sodium record
  2. Orphan parent B0F2MMCR95 (error 100899)
  3. Passion Fruit Orange Guava bag
  4. Packet box sizes
  5. Parent condition type (error 8115)
  6. Bar sizes
  7. Energy Chews parent $0.00 price (error 13043)
  8. Grape chews "Is Used By Who" warning (90244)

## What improved

- The new write permissions (diet tags, nutrition, item counts, servings, weight) worked on plugin 0.8.25, before the 0.8.26 release.
- Preview caught problems before anything was saved: a duplicate calorie entry (99016), and the caffeine field, which does not apply to chews.
- Batching up to 10 SKUs per change set, with one approval, made the cleanup fast.

## Suggested improvements for the integration

1. **Allow delete on `nutritional_info`.** "Replace" adds records instead of replacing them, and the guard allows only "replace" and "add".
2. **Show a before/after of the attribute in the preview,** for example the number of records after commit.
3. **Make preview and commit validation match.** On the High-Carb 8-packs, serving unit "units" passed preview but failed at commit (90244).
4. **Fix `get_definitions_product_type`.** It returned an error, so allowed values could not be looked up.
5. **Allow writes on parent offers:** condition type (8115) and clearing a parent price (13043).
6. **Re-read the listing automatically a few minutes after commit** and report what actually changed.

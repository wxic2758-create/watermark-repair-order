# Crop, repair, then resize — in that order

The order you do photo work in decides how much of it you have to redo. For a photo with a mark on it, three steps cover most cases, and swapping any two of them costs time.

## 1. Crop first

If the mark sits near an edge — a corner logo, a stamp in the bottom strip — crop it away and the repair never happens. This also cuts the file you upload and the area you have to inspect afterwards.

Do not crop so tightly that the photo loses the composition you wanted. A slightly looser crop that still removes the mark is better than a technically clean crop nobody wants to look at.

## 2. Repair second

Repair at the original resolution, before any resizing. Enlarging first spreads the mark over more pixels and makes the boundary of the repair area harder to keep off clean texture; shrinking first throws away the detail the repair needs to rebuild a plausible surface.

This is also the point to check the repaired area at 100%. Problems introduced here get amplified by anything you do later.

## 3. Resize or upscale last

Resizing after repair keeps the edited area in proportion with the rest of the photo. An upscale is a separate decision: it raises resolution only and can make any leftover mark more visible, so it belongs after the mark is gone, not before.

## Why the order holds for browser tools too

The same three steps work when the editor runs locally in the browser: crop in any tool, repair in a manual brush that only changes the selected area, then resize for the size you actually need. Doing the free manual repair first, on the original file, is what keeps a paid upscale honest — [unwatermark RemoveImageWatermark](https://dewatermarknow.com/) sits that way round, with the local repair and the optional HD upscale as separate steps.

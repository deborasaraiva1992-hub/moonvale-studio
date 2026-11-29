# Project notes for Claude

## Images sent by the user

Whenever the user sends an image to be added to a page, always display it **complete / uncropped**, on every device size (desktop, tablet, mobile). Never use CSS that crops it (e.g. `object-fit: cover` against a fixed-height container) unless the container's aspect ratio is made to match the image's own aspect ratio exactly. If there isn't enough height to overlay other content on top of the full image at narrow widths, stack that content below the image instead of cropping the image to fit.

## "Return to map" icon on region pages

Icon: `icon-return-button.webp` (round, ornate gold-on-navy map/compass design with "RETURN" lettering built into the artwork). An earlier plain icon with no text (`icon-back-to-map.webp`) was tried and rejected/removed — don't resurrect it.

- **Placed**: in the Atlas map's region popup (`.dyn-region` in atlas.html), as `.dyn-region__return` — centered horizontally, directly below the "Read the Lore" / "Explore Region" button row (`.dyn-region__actions`), linking to `#map-section`. **Desktop/tablet only** (`min-width:901px`) — hidden on mobile (`display:none` under `max-width:900px`) because on mobile the map and the region banner already appear stacked together on the same screen, so the button is redundant there.
- **Still pending**: the region's own full page (e.g. elarion-vale.html, reached via "Explore Region") still needs this same icon somewhere, linking back to `atlas.html#map-section` — the user hasn't said where yet, so don't add it until they specify. Once they do, replicate the same icon/placement pattern across the other ~30 existing region/character/relic/chronicle pages (pending their approval first, per their earlier request). Ask whether that instance should also be desktop-only or shown on mobile too.

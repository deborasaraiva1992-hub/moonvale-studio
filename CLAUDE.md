# Project notes for Claude

## Images sent by the user

Whenever the user sends an image to be added to a page, always display it **complete / uncropped**, on every device size (desktop, tablet, mobile). Never use CSS that crops it (e.g. `object-fit: cover` against a fixed-height container) unless the container's aspect ratio is made to match the image's own aspect ratio exactly. If there isn't enough height to overlay other content on top of the full image at narrow widths, stack that content below the image instead of cropping the image to fit.

## "Back to map" icon on region pages

Standard to follow whenever a new region/lore page is created (e.g. from the Atlas map's region banner popup, or the full lore page a user reaches by clicking "Read the Lore" / "Explore Region"): include a "back to map" icon/button so the user can return to the Atlas map without fully leaving their exploration flow.

- On the map's banner popup (e.g. `.dyn-region` in atlas.html): add this icon near the existing close (✕) button, so the person can jump straight back to the map/Atlas view.
- On the region's own full page (reached after clicking through from the banner): add the same icon, placed prominently (e.g. near the top nav or as a floating button), linking back to the Atlas map (`atlas.html` or the specific map section).
- Style: a **round** icon-only button, matching the site's existing circular icon buttons (language globe, music toggle, hamburger menu) — thin gold border, translucent dark background, no visible text label. Add a `title`/`aria-label` (e.g. "Back to map") for a hover tooltip and accessibility, rather than a persistent visible caption.
- The user will supply a custom-designed, detailed/elaborate world-map icon (generated via ChatGPT/image tool) to go inside that round button — use that icon once provided rather than a generic/placeholder icon. Ask if it hasn't been supplied yet when this becomes relevant.

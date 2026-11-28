# Project notes for Claude

## Images sent by the user

Whenever the user sends an image to be added to a page, always display it **complete / uncropped**, on every device size (desktop, tablet, mobile). Never use CSS that crops it (e.g. `object-fit: cover` against a fixed-height container) unless the container's aspect ratio is made to match the image's own aspect ratio exactly. If there isn't enough height to overlay other content on top of the full image at narrow widths, stack that content below the image instead of cropping the image to fit.

## "Back to map" icon on region pages

A "back to map" button is planned for region/lore pages (e.g. the Atlas map's region banner popup, and the full lore page reached via "Read the Lore" / "Explore Region"), so the user can return to the Atlas map without fully leaving their exploration flow. **Not yet placed anywhere — the user is deciding exact placement themselves before this gets implemented. Do not add it to any page until they say where it goes.**

- The icon to use is `icon-return-button.webp` (round, ornate gold-on-navy map/compass design with "RETURN" lettering built into the artwork) — a first attempt (`icon-back-to-map.webp`, a plain map icon with no text) was tried on the atlas.html region popup and the Elarion Vale page, but the user said the placement was wrong and removed it; that file and its usages were deleted, replaced by this one.
- Wait for the user to specify where each instance goes before adding it anywhere.

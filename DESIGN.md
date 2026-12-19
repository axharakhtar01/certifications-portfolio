# Design direction (Impeccable, 2026-12-20)

THESIS: A credential register, not a card gallery. Refuses the AI-default same-size card grid, eyebrow kickers, gradient text, icon tiles and hero metrics.
OWN-WORLD: White ground, ink-navy type, one cobalt accent used only for actions and focus. Libre Franklin for display and text; tabular numerals for dates and credential IDs. Ruled rows, generous white space, no shadows, no nested cards.
STORY: Visitor scans years and titles, opens a row for its courses and skills, and verifies the credential at the source in one click.
FIRST VIEWPORT: Name and purpose at top left, search at top right, first credential row immediately below at full width.
FORM: Index/register list with expandable rows. seed: none (pinned) — "beautify the UI experience and remove the AI slop".
FINISH: "unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance".

## v2 polish pass (2026-12-20, impeccable polish)
Committed ink-navy header band carrying the name at display scale; register rows unchanged in structure. Added issuer filter, newest/oldest order, copy-credential-ID with feedback, "/" to focus search, print/PDF stylesheet, 44px+ touch targets, aria-live result count. Detector: clean ([]). Screenshot verification unavailable here (no Chrome/Chromium for `impeccable shot`); verify visually on GitHub Pages after push.

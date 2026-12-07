# IMPL

## Branch feat/mermaid-p2 (ajbarea/techne#528)

Slice: this site's Mermaid figures redrawn to techne's figure system.
- ✅ figure system synced from techne (ajbarea/techne#528): role shapes and colours,
  legend, phone twin, one pulse; `figures.css` + `figures.js` listed in zensical.toml.
- ✅ overview redrawn as three stage rows joined at their borders (no link crosses a
  title), BioRadio to speakers pulse; right-hand chord map is now a table (checked
  against GESTURE_TO_CHORD); state machine pulse walks one session.
- 📋 merge after techne#528; watch the Pages deploy; live-measure first paint, CLS and
  pulse frame time (1920 + 390, both schemes, three loads, techne#522's method).
Shots: briefing shots/2026-12-07/mermaid-p2-figures/.
Verify: `MERMAID_SVG_REQUIRED=1 uv run --no-project --with zensical==0.1.5 python -m zensical build --clean --strict`.

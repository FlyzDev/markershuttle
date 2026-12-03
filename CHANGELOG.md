# Changelog

## 1.0.0 — initial release

- Import markers from XMEML/XML (including OBS recording markers), MarkerShuttle CSV, timestamp text, SRT, and mapped CSV/TSV.
- Place each source relative to where the recording actually starts in the sequence, or at the playhead.
- Queue multiple sources into one active sequence.
- Preview every marker as NEW, DUPLICATE, WILL REPLACE or EXCLUDED before Premiere is changed.
- Preserve or override marker names, comments, durations, types and colors where Premiere supports them; batch edits; manual marker sources.
- Export sequence markers to round-trip CSV and creator formats such as YouTube chapters.
- Reposition or conservatively remove recent imports; markers edited after import are left alone.
- Privacy-bounded Copy Diagnostics.

Requires Premiere Pro 25.6 or newer on Windows or macOS.

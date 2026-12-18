# Changelog

## 0.2.0 — 2026-12-18

- `scripting.md` §14, *Remote Viewers: count the round trips*: the `Screen[...].Open`
  log line for measuring, a DOM returned by a server procedure is a proxy
  (confirmed), parsing XML in the Viewer, caching, fresh copy before edits,
  server-side cut-outs with a read-only fallback, walking server objects on the
  server, row reuse.
- `scripting.md` §11: an XControl property won't take an object with `Set`
  (confirmed); pass `node.xml`.
- `scripting.md` §5: note that server-returned documents are proxies.
- `SKILL.md`: rule 9 (remote Viewers), and the description mentions remote-Viewer
  performance.

## 0.1.0 — 2026-11-09

First version.

- `SKILL.md`: round-trip workflow, tool usage, core script and screen rules.
- References: scripting, screen CSVs, UI design, project setup.
- Scripts: `vbs_tool.py`, `e3csv.py`, `e3units.py`.

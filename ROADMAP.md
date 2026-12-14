# ProDebug Roadmap

Planned work after **1.1.0**. Items are grouped by target version; minor versions (1.x) stay
backward compatible, breaking changes wait for 2.0. Order inside a group is the suggested priority.

## 1.2.0 — Logging helpers

- Optional log channels (`[Conditional]` Info/Warning, prefix + color per system), so projects don't have to write their own.
- `ProDebugUtilities.Strip(string)` to remove rich-text tags for player logs and external log sinks.
- `Size` support (a format with a value that closes correctly, e.g. `<size=20>…</size>`).

## 1.3.0 — Safer input

- Validation for hex strings (missing `#`, wrong length) with a clear warning instead of raw tags in the Console.
- `Colorize(Color, bool includeAlpha)` to keep transparency.
- Lighter defaults or a dark-skin friendly palette for `Blue`, `Purple`, `DarkRed`, `DarkGreen`.

## 1.4.0 — Editor tooling

- ProDebugEditor: copy the generated C# expression (e.g. `"text" % ProDebugUtilities.Gold % ProDebugUtilities.Bold`) to the clipboard.
- Project settings asset for a shared log palette editable in the Inspector.

## 2.0.0 — Breaking changes (only when needed)

- Revisit `TextFormat` so tags with values get a correct closing tag by design.

## Ongoing

- Keep the AI agent skill (`Skills~/unity-pro-debug`) in sync with every API change.
- Add evaluation prompts for the skill (system log colors, SignalBus tracing, stripping logs from builds, raw tag troubleshooting) and check them on each release.
- Continuous integration running Edit/Play Mode tests (e.g. GameCI).

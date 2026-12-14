## [1.1.0] - 2026-12-14

### Added
- **Claude Agent Skill** (`Skills~/unity-pro-debug`): teaches AI assistants how to color and format logs with the package, build a project log palette and per-system log channels, strip logs from release builds, trace SignalBus signals and troubleshoot common problems
  - `SKILL.md`: rules (installation and asmdef check, operator precedence, hex format, value-less `TextFormat` tags, rich text only in the Console, allocations and build stripping), workflow, quick reference with every built-in color and troubleshooting table
  - `references/api.md`: every type and member with exact output, operator rules, rich text support, the ProDebugEditor window, performance and builds, extending without editing the package, testing
  - `references/examples.md`: complete examples (game-event logs, log palette and `[Conditional]` log channels, combat log, SignalBus signal tracer with VContainer, ModelViewMediatorController controller logs, editor-only decoration and stripping tags, state machine log, tests)
  - `templates/`: starting points for a log palette, a log channel, a SignalBus signal tracer and EditMode tests
- README section on using the package with AI assistants (the skill is not part of the `.unitypackage`; copy it from the repository)
- README: install instructions for a specific version tag, helper methods and usage notes (operator precedence, hex format, rich text in player logs)
- `ROADMAP.md` with planned features

### Changed
- N/A

### Fixed
- ProDebugEditor: the scroll view position was never stored, so the window could not be scrolled
- ProDebugEditor: an empty Custom Format produced `<>message</>` in the log; an empty format now leaves the message unformatted
- `ProDebug.Editor` assembly definition: removed the stale `HMProDebug.Runtime` reference
- `.unitypackage`: the Editor and test assembly definitions now reference the Runtime assembly shipped in the package (in 1.0.0 they pointed to a missing GUID, so the Editor window and the tests did not compile)
- README: the Editor section referred to the package as "HMProDebug"

### Removed
- N/A

## [1.0.0] - 2026-01-29

### Added
- Text coloring and formatting functionality for Unity debug logs.
- Predefined color palette (White, Red, Yellow, Green, Blue, Cyan, Magenta, Gray).
- Custom hex color code support (Orange, Olive, Purple, DarkRed, DarkGreen, DarkOrange, Gold).
- Text formatting options (Bold, Italic).
- ProDebugEditor window for easy usage interface.
- Custom color and formatting options.
- Comprehensive unit test coverage (EditMode and PlayMode tests).
- XML documentation.

### Changed
- N/A

### Fixed
- N/A

### Removed
- N/A
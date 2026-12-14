# Templates

Starting points for the project-side code that uses ProDebug. Replace the placeholders, rename
each file to `{ClassName}.cs` (e.g. `LogChannel.cs.txt` → `CombatLog.cs`), and move it to the
project's folder and namespace (e.g. `Utilities/Logging/`).

| Placeholder | Meaning | Example |
|---|---|---|
| `__NAMESPACE__` | The project's namespace (match neighbouring files) | `MyGame.Runtime.Utilities.Logging` |
| `__PALETTE__` | Name of the palette class | `LogPalette` |
| `__CHANNEL__` | System/channel name, PascalCase (palette field, log prefix, class name prefix) | `Combat` |
| `__HEX__` | Channel color, `#RRGGBB` **with** the `#` | `#FF6B6B` |
| `__DEFINE__` | Extra scripting define that keeps Info/Warning logs in release builds | `GAME_LOGS` |
| `__NAME__` | Class name of the signal tracer | `GameSignalTracer` |
| `__SIGNAL__` | A declared SignalBus signal type to trace | `GameOverSignal` |

| File | Becomes | Notes |
|---|---|---|
| `LogPalette.cs.txt` | `{Palette}` static class | Once per project; add one `Colorize` field per channel |
| `LogChannel.cs.txt` | `{Channel}Log` static class | One per system; `[Conditional]` Info/Warning, Error always kept |
| `SignalTracer.cs.txt` | `{Name}` VContainer entry point | Only for projects using SignalBus + VContainer; one Subscribe/Unsubscribe pair per signal |
| `LogFormattingTests.cs.txt` | `{Channel}LogTests` | EditMode tests; the test asmdef must reference `ProDebug.Runtime` and the project assembly |

`LogChannel` needs the palette (`__PALETTE__.__CHANNEL__` and `__PALETTE__.Value`) to exist.

Remember to tell the user what remains: add `__DEFINE__` to *Project Settings → Player →
Scripting Define Symbols* if they want channel logs in a release build, register the tracer
with `builder.RegisterEntryPoint<__NAME__>()` in the scope that declares the signals, and that
colors only render in the Unity Console.

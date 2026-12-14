---
name: unity-pro-debug
description: Write colored and formatted Unity Console logs in a project that uses the ProDebug package (com.emreemiroglu.prodebug). Use whenever the user wants to color or bold/italicize Debug.Log / LogWarning / LogError messages, give each game system (combat, economy, AI, networking, save, signals) its own log color or prefix, build a project-wide log palette or log channel helper, highlight values inside a log line (damage, currency, state names), trace SignalBus signals or Model/View/Mediator/Controller flow in the Console, strip debug logs from release builds, use the ProDebug Editor window (Tools > ProDebug > ProDebugEditor), or write tests for log formatting. Also use when debugging raw "<color=...>" / "<b>" tags showing in the Console, Player.log, logcat or Xcode output, only part of a message being colored, "CS0019: Operator '%' cannot be applied to operands of type 'int' and 'Colorize'", "CS0246: The type or namespace name 'ProDebug' could not be found", a hex color that is ignored, a <size=..> tag that does not close, or GC allocations from logging, and when the code references Colorize, TextFormat, ProDebugUtilities, CachedColor, CachedFormat, FromCustomHex, FromCustomColor, FromCustomFormat, ProDebugEditor or the ProDebug.Runtime namespace.
---

# Unity ProDebug

ProDebug (`com.emreemiroglu.prodebug`, Unity 6000.2+) wraps strings in Unity **rich-text**
tags so `Debug.Log` messages are colored and formatted in the Console. It is three small
types in one namespace, `ProDebug.Runtime`, plus an Editor window:

| Type | Kind | What it does |
|---|---|---|
| `Colorize` | `sealed class` | Holds a `<color=…>` opening tag. `text % colorize` → `<color=#RRGGBB>text</color>` |
| `TextFormat` | `sealed class` | Holds a tag name. `text % format` → `<tag>text</tag>` (`b`, `i`, …) |
| `ProDebugUtilities` | `static class` | Ready-made `Colorize`/`TextFormat` instances (Red, Gold, Bold, …) and helper methods (`CachedColor`, `FromCustomHex`, …) |
| `ProDebugEditor` | `EditorWindow` (`ProDebug.Editor`) | *Tools → ProDebug → ProDebugEditor*: preview a colored/formatted log without code |

```
"Coins: 120" % ProDebugUtilities.Gold % ProDebugUtilities.Bold
      │                 │                        │
      ▼                 ▼                        ▼
 "<b><color=#FFD700>Coins: 120</color></b>"  ──►  Debug.Log(...)  ──►  Console renders it
```

The package does **not** log anything itself and has no log levels, channels, filtering or
stripping: it only returns strings. Everything else (which logs exist, when they are compiled
out, which colors a system uses) is project code — that is what you write with this skill.

## Hard rules

1. **Check installation and assembly references first.**
   - Installed? Look for `com.emreemiroglu.prodebug` in `Packages/manifest.json`
     (or `Packages/packages-lock.json`), or for `Assets/ProDebug/` when imported as a
     `.unitypackage`. If missing, tell the user to add it via
     *Package Manager → Add package from git URL* → `https://github.com/Emre-Emiroglu/ProDebug.git`.
   - Assembly `ProDebug.Runtime` is auto-referenced, so `Assembly-CSharp` sees it. Code in its
     **own asmdef** must list `"ProDebug.Runtime"` in `references` (by name, or by the GUID of
     `ProDebug.Runtime.asmdef.meta`), otherwise
     `CS0246: The type or namespace name 'ProDebug' could not be found`.
   - Add `using ProDebug.Runtime;`. `ProDebug.Editor` is Editor-only — never reference it from
     runtime code.
2. **Never edit the package.** It is read-only under `Packages/` / `Library/PackageCache/`.
   Need a new color, a log channel, `<size>` support or stripping? Write it in the project
   (see `references/api.md#extending-without-editing-the-package`).
3. **`%` is a C# operator with `*`/`/` precedence, left-associative, defined only for
   `string % Colorize` and `string % TextFormat`.**
   - `"HP: " + hp % Red` does **not** compile when `hp` is an `int` (`CS0019`), and with a string
     it colors only the right operand. Parenthesize or format first:
     `("HP: " + hp) % Red`, `$"HP: {hp}" % Red`, or `"HP: " + (hp.ToString() % Red)`.
   - The left side must be a `string`; `Red % "text"` and `someObject % Red` don't compile.
     Call `ToString()` (or use interpolation) for numbers, enums, vectors, names.
   - Chaining wraps from the inside out: `"x" % Red % Bold` → `<b><color=#FF0000>x</color></b>`.
     When colors are nested, the innermost one wins.
4. **Hex strings are inserted verbatim — no validation, no `#` added.**
   `new Colorize("#FFA500")` works; `new Colorize("FFA500")` produces `<color=FFA500>`, which
   Unity does not understand, so the tags are printed literally. Accepted forms are
   `#RRGGBB`, `#RRGGBBAA` and rich-text color names (`orange`, `lime`, …). `Colorize(Color)`
   uses `ColorUtility.ToHtmlStringRGB`, so the **alpha channel is dropped**; use a
   `#RRGGBBAA` string for transparency.
5. **`TextFormat` is for value-less tags only.** It writes `<tag>` and `</tag>` from the same
   string, so `new TextFormat("size=20")` closes with `</size=20>` — not a valid closing tag.
   Use `Bold`/`Italic` (or `new TextFormat("b")`/`"i"`), and write `<size=…>…</size>` yourself in a
   project helper. Don't use `TextFormat("color=…")`; use `Colorize`.
6. **Rich text is a Console feature.** The Unity Console (and IMGUI) renders `b`, `i`, `size`
   and `color`. Player logs (`Player.log`, Android logcat, Xcode, CI output, log files, crash
   reporters) show the **raw tags**. TextMeshPro-only tags (`<u>`, `<s>`, `<mark>`, …) are not
   rendered by the Console. If logs are read outside the Editor, strip tags in builds or only
   decorate in the Editor (see `references/examples.md#6-editor-only-decoration-and-stripping-logs-from-builds`).
7. **Decoration costs allocations; `Debug.Log` is not stripped from builds.** Every `%` builds a
   new string, and the arguments are evaluated even when nobody reads the log. Keep `Colorize`
   instances `static readonly` (never `FromCustomHex(...)` / `new Colorize(...)` per frame),
   and route project logs through a wrapper with
   `[System.Diagnostics.Conditional("UNITY_EDITOR")]` / `"DEVELOPMENT_BUILD"` so calls and their
   string building are compiled out of release builds.
8. **Follow the package's code style** in code you write next to it — `sealed` classes (or
   `static` helpers), `#region` blocks (`Constants`, `Fields`, `Colors`, `Formats`, `Executes`),
   `[SerializeField] private` fields with getters, expression bodies, XML `<summary>` docs —
   unless the project clearly uses another style; then match the project.

## Workflow

1. **Explore.** Check installation/asmdef (rule 1). Find how the project logs today
   (`grep -rn "Debug.Log" Assets`), whether it already has a log wrapper or palette
   (`grep -rn "ProDebugUtilities\|Colorize" Assets`), and whether it uses SignalBus /
   ModelViewMediatorController / VContainer (logs often belong in a controller or a signal tracer).
2. **Decide the shape.**
   - One-off: decorate the message inline (`Debug.Log($"Coins: {coins}" % ProDebugUtilities.Gold)`).
   - Several systems: a project-side palette (`templates/LogPalette.cs.txt`) and a log channel
     per system (`templates/LogChannel.cs.txt`) with `[Conditional]` stripping.
   - Cross-feature tracing: a SignalBus signal tracer (`templates/SignalTracer.cs.txt`).
3. **Write the code** from `templates/` (placeholders in `templates/README.md`) or
   `references/examples.md`. Check the files don't exist yet; never overwrite user code.
   Put new files in the project's folder/namespace convention.
4. **Tell the user** what remains: scripting define symbols if a channel uses a custom one
   (*Project Settings → Player → Scripting Define Symbols*), registering an entry point in a
   VContainer scope, and that colors only show in the Console.
5. **Test** if asked: formatting is pure string logic — EditMode tests with exact expected
   strings (`references/examples.md#8-tests`).

## Quick reference

```csharp
using ProDebug.Runtime;
using UnityEngine;

Debug.Log("Level loaded" % ProDebugUtilities.Green);                       // <color=#00FF00>Level loaded</color>
Debug.LogWarning($"Low HP: {hp}" % ProDebugUtilities.Orange);               // <color=#FFA500>…</color>
Debug.LogError("Save failed" % ProDebugUtilities.Red % ProDebugUtilities.Bold);   // <b><color=#FF0000>…</color></b>
Debug.Log("[Economy] " % ProDebugUtilities.Gold + $"+{amount} coins");      // only the prefix is colored
Debug.Log("Tip" % ProDebugUtilities.Italic);                                // <i>Tip</i>

// Custom colors: cache them.
private static readonly Colorize TeamBlue = new("#2D7FF9");
private static readonly Colorize Ghost = new(new Color(0.6f, 0.8f, 1f));    // alpha is ignored
Debug.Log("Blue team scored" % TeamBlue);

// Method form (same result as the operator).
ProDebugUtilities.CachedColor("Ready", ProDebugUtilities.Cyan);   // "Ready" % Cyan
ProDebugUtilities.CachedFormat("Ready", ProDebugUtilities.Bold);  // "Ready" % Bold
ProDebugUtilities.FromCustomHex("Ready", "#64191e");              // new Colorize each call
ProDebugUtilities.FromCustomColor("Ready", Color.gray);           // <color=#808080>Ready</color>
ProDebugUtilities.FromCustomFormat("Ready", "i");                 // <i>Ready</i>

// Placeholder colored once, formatted later.
Debug.LogFormat("Wave {0} started" % ProDebugUtilities.Cyan, wave);
```

Built-in instances (exact output prefix):

| Field | Tag | Field | Tag |
|---|---|---|---|
| `White` | `<color=#FFFFFF>` | `Orange` | `<color=#FFA500>` |
| `Red` | `<color=#FF0000>` | `Olive` | `<color=#808000>` |
| `Yellow` | `<color=#FFEB04>` (Unity's `Color.yellow`) | `Purple` | `<color=#800080>` |
| `Green` | `<color=#00FF00>` | `DarkRed` | `<color=#8B0000>` |
| `Blue` | `<color=#0000FF>` | `DarkGreen` | `<color=#006400>` |
| `Cyan` | `<color=#00FFFF>` | `DarkOrange` | `<color=#FF8C00>` |
| `Magenta` | `<color=#FF00FF>` | `Gold` | `<color=#FFD700>` |
| `Gray` | `<color=#808080>` | `Bold` / `Italic` | `<b>` / `<i>` |

`Blue`, `Purple`, `DarkRed` and `DarkGreen` are hard to read on the dark Editor skin; prefer
`Cyan`, `Magenta`, `Orange`, `Gold` or a lighter custom hex for important logs.

Full member tables and edge cases: `references/api.md`. Complete examples (log channels,
combat log, SignalBus tracer, MVMC controller logs, state machine, editor-only decoration,
custom palette, tests): `references/examples.md`. Starting points: `templates/`.

## Troubleshooting

| Symptom | Cause → fix |
|---|---|
| `CS0246: The type or namespace name 'ProDebug' could not be found` | Package not installed, missing `using ProDebug.Runtime;`, or the project's asmdef doesn't reference `ProDebug.Runtime`. |
| `CS0019: Operator '%' cannot be applied to operands of type 'int' and 'Colorize'` (or `float`, `Vector3`, an enum, `object`) | The left operand must be a `string`: `hp.ToString() % Red` or `$"{hp}" % Red`. Also caused by precedence: `"HP " + hp % Red` evaluates `hp % Red` first — parenthesize. |
| `CS0019 … 'Colorize' and 'string'` | Operands reversed; write `"text" % color`. |
| Only the last part of the message is colored | Precedence: `"a" + "b" % Red` colors `"b"` only. Use `("a" + "b") % Red`. |
| Raw `<color=…>` tags in the Console | Hex without `#` (`new Colorize("FF0000")`), empty/invalid hex (`<color=>`), a typo in a color name, or a `TextFormat` with a value (`size=20` → `</size=20>`). |
| Raw tags in `Player.log`, logcat, Xcode, CI or a log file | Expected: only the Unity Console renders rich text. Strip tags or decorate only in the Editor (rule 6). |
| `<u>`, `<s>`, `<mark>` don't work | TextMeshPro tags; the Console supports `b`, `i`, `size`, `color`. |
| Color ignores transparency | `Colorize(Color)` drops alpha (`ToHtmlStringRGB`). Use `new Colorize("#RRGGBBAA")`. |
| `ProDebugUtilities.Yellow` is not `#FFFF00` | It is Unity's `Color.yellow` (`#FFEB04`). Use `new Colorize("#FFFF00")` for pure yellow. |
| Nested color has no effect | The innermost `<color>` wins: `("x" % Red) % Blue` stays red. |
| GC allocations / slowdown from logs in `Update` | `%` allocates and `Debug.Log` captures a stack trace. Cache `Colorize`, log on change instead of every frame, wrap logs in `[Conditional]` methods. |
| Logs still in the release build | `Debug.Log` isn't stripped. Use a `[Conditional("UNITY_EDITOR")]` / `"DEVELOPMENT_BUILD"` wrapper or `Debug.unityLogger.logEnabled = false`. |
| `NullReferenceException` in `%` | The `Colorize`/`TextFormat` operand is null (e.g. an uninitialized custom field, or a static field used before it is assigned). A `null` string is fine (becomes empty). |
| Editor window not in the menu | Menu path is *Tools → ProDebug → ProDebugEditor*. If missing, check the Console for compile errors (e.g. `.unitypackage` 1.0.0 asmdef references — update to 1.1.0+). |

## Tests

The package ships EditMode and PlayMode tests (`ProDebug.Tests.EditMode`,
`ProDebug.Tests.PlayMode`) that assert exact output strings. Project tests need an asmdef
that references `ProDebug.Runtime` and the project's own assembly (plus `UnityEngine.TestRunner`,
`UnityEditor.TestRunner`, `nunit.framework.dll`, `defineConstraints: ["UNITY_INCLUDE_TESTS"]`).
Assert on strings (`Assert.AreEqual("<b><color=#FF0000>x</color></b>", …)`) and use
`LogAssert.Expect(LogType.Log, expected)` to check a wrapper actually logged. Tests of
`[Conditional]` wrappers only see the call when the symbol is defined (the Editor defines
`UNITY_EDITOR`). See `references/examples.md#8-tests`.

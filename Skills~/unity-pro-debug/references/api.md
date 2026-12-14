# ProDebug API reference

Package: `com.emreemiroglu.prodebug` · Assemblies: `ProDebug.Runtime` (auto-referenced, no
dependencies) and `ProDebug.Editor` (Editor only) · Namespaces: `ProDebug.Runtime`,
`ProDebug.Editor` · Unity 6000.2+.

## Contents
- [Colorize](#colorize)
- [TextFormat](#textformat)
- [ProDebugUtilities](#prodebugutilities)
- [Operator rules](#operator-rules)
- [Rich text support](#rich-text-support)
- [ProDebugEditor window](#prodebugeditor-window)
- [Performance and builds](#performance-and-builds)
- [Extending without editing the package](#extending-without-editing-the-package)
- [Testing](#testing)

## Colorize

`public sealed class Colorize` — an immutable `<color=…>` opening tag.

| Member | Behaviour |
|---|---|
| `Colorize(Color color)` | Prefix `"<color=#" + ColorUtility.ToHtmlStringRGB(color) + ">"`. Upper-case hex, 6 digits, **alpha ignored**. Channels are clamped to 0–1 and rounded to bytes (`0.5f` → `80`). |
| `Colorize(string hexColor)` | Prefix `"<color=" + hexColor + ">"`, **verbatim**: no `#` added, no validation, no trimming. `null` → `<color=>`. |
| `static string operator %(string text, Colorize color)` | Returns `prefix + text + "</color>"`. A `null` `text` acts as `""`. A `null` `color` throws `NullReferenceException`. |

Notes:
- The prefix is computed once in the constructor; reuse instances (`static readonly`).
- No public members besides the constructors and the operator: you cannot read back the color
  or the prefix. Keep the `Color`/hex next to the instance if you need it.
- Valid `hexColor` values: `#RRGGBB`, `#RRGGBBAA`, or a rich-text color name (`aqua`, `black`,
  `blue`, `brown`, `cyan`, `darkblue`, `fuchsia`, `green`, `grey`, `lightblue`, `lime`,
  `magenta`, `maroon`, `navy`, `olive`, `orange`, `purple`, `red`, `silver`, `teal`, `white`,
  `yellow`). Rich-text names don't always match `Color` constants (`green` is `#008000`, while
  `Color.green`/`ProDebugUtilities.Green` is `#00FF00`).
- From a `Color` with transparency: `new Colorize("#" + ColorUtility.ToHtmlStringRGBA(color))`.

## TextFormat

`public sealed class TextFormat` — an immutable pair of tags built from one string.

| Member | Behaviour |
|---|---|
| `TextFormat(string format)` | Prefix `"<" + format + ">"`, suffix `"</" + format + ">"`. Verbatim, no validation. |
| `static string operator %(string text, TextFormat textFormat)` | Returns `prefix + text + suffix`. `null` text → `""`; `null` format throws `NullReferenceException`. |

Notes:
- Works for tags without a value: `b`, `i` (and any custom tag your own renderer understands).
- **Not** for tags with a value: `new TextFormat("size=20")` → `<size=20>text</size=20>`, and
  `</size=20>` is not a valid closing tag. Write `<size=20>text</size>` yourself.
- `new TextFormat("")` → `<>text</>` (printed literally).

## ProDebugUtilities

`public static class ProDebugUtilities` — shared instances and helper methods. All fields are
`public static readonly`, created in the static constructor.

### Colors (`Colorize(Color)`)

| Field | Source | Output prefix |
|---|---|---|
| `White` | `Color.white` | `<color=#FFFFFF>` |
| `Red` | `Color.red` | `<color=#FF0000>` |
| `Yellow` | `Color.yellow` (1, 0.92, 0.016) | `<color=#FFEB04>` |
| `Green` | `Color.green` | `<color=#00FF00>` |
| `Blue` | `Color.blue` | `<color=#0000FF>` |
| `Cyan` | `Color.cyan` | `<color=#00FFFF>` |
| `Magenta` | `Color.magenta` | `<color=#FF00FF>` |
| `Gray` | `Color.gray` (0.5, 0.5, 0.5) | `<color=#808080>` |

### Hex colors (`Colorize(string)`)

| Field | Output prefix |
|---|---|
| `Orange` | `<color=#FFA500>` |
| `Olive` | `<color=#808000>` |
| `Purple` | `<color=#800080>` |
| `DarkRed` | `<color=#8B0000>` |
| `DarkGreen` | `<color=#006400>` |
| `DarkOrange` | `<color=#FF8C00>` |
| `Gold` | `<color=#FFD700>` |

### Formats (`TextFormat`)

| Field | Output |
|---|---|
| `Bold` | `<b>…</b>` |
| `Italic` | `<i>…</i>` |

### Methods

| Method | Equivalent | Notes |
|---|---|---|
| `string CachedColor(string text, Colorize color)` | `text % color` | For any `Colorize`, not only the built-in ones. |
| `string CachedFormat(string text, TextFormat format)` | `text % format` | |
| `string FromCustomHex(string text, string hex)` | `text % new Colorize(hex)` | Allocates a `Colorize` per call; `hex` needs the `#`. |
| `string FromCustomColor(string text, Color color)` | `text % new Colorize(color)` | Allocates per call; alpha ignored. |
| `string FromCustomFormat(string text, string format)` | `text % new TextFormat(format)` | Allocates per call; value-less tags only. |

None of these log anything — they return strings.

## Operator rules

- `%` is user-defined on `Colorize` and `TextFormat` with the left operand `string`. There is no
  `object`, `int` or `Colorize % string` overload → `CS0019` for anything else.
- Precedence is the multiplicative level (`*`, `/`, `%`), **higher than `+`**:
  `"a" + "b" % Red` → `"a" + ("b" % Red)`.
- Left-associative: `"x" % Red % Bold` → `("x" % Red) % Bold` → `<b><color=#FF0000>x</color></b>`.
  `"x" % Bold % Red` → `<color=#FF0000><b>x</b></color>` (renders the same).
- Interpolation: `$"HP {hp}" % Red` colors the whole line; `$"HP {hp.ToString() % Red}"` colors
  the value only; `$"HP {hp % Red}"` doesn't compile when `hp` is not a string.
- `string.Format` / `Debug.LogFormat`: decorate the format string, the placeholders survive:
  `Debug.LogFormat("Wave {0}" % Cyan, wave)`.
- Compound assignment works: `message %= ProDebugUtilities.Bold;`.

## Rich text support

| Where | Rendered? |
|---|---|
| Unity Console (list and detail pane) | Yes: `b`, `i`, `size`, `color` |
| IMGUI (`GUI.Label`, `EditorGUILayout.LabelField`) | Only with a `GUIStyle` that has `richText = true` |
| uGUI `Text` | When *Rich Text* is enabled on the component |
| TextMeshPro | Yes (and many more tags) |
| `Player.log`, `Editor.log`, logcat, Xcode, CI, log files, crash reporters | **No** — raw tags |

Console notes: the list shows the first line(s) of a message, the detail pane all of it.
Malformed or unknown tags are printed literally.

## ProDebugEditor window

`ProDebug.Editor.ProDebugEditor : EditorWindow` (sealed) — menu *Tools → ProDebug → ProDebugEditor*,
title *Pro Debug Editor*, size 384×192 to 512×256.

| Field in the window | Behaviour |
|---|---|
| **Message** | Text to log (default `Hello Debug!`). |
| **Color Selection Type** | `CachedColor` (popup of the 8 `Color` fields), `CachedHex` (popup of the 7 hex fields), `CustomColor` (color picker, alpha ignored), `CustomHex` (text field, default `#FFFFFF`, needs `#`). |
| **Format Selection Type** | `CachedFormat` → **Cached Format Type** `None`, `Italic`, `Bold`, `All` (`All` = `<b><i>…</i></b>`); `CustomFormat` → free tag name (empty = no format since 1.1.0). |
| **Show Log** | `Debug.Log` of the composed string. |

It's a preview/learning tool: nothing is saved and it generates no code.

## Performance and builds

- Each `%` concatenates (one new string). `FromCustom*` also allocate a `Colorize`/`TextFormat`
  and, for `FromCustomColor`, a hex string.
- `Debug.Log` is expensive (stack trace capture, Console update) and **is not removed** from
  release builds. Its argument expression (including all `%` work) is evaluated before the call.
- Compile logs out with a wrapper marked `[System.Diagnostics.Conditional("UNITY_EDITOR")]`
  (or `"DEVELOPMENT_BUILD"`, or a custom define): the C# compiler removes the call **and its
  argument evaluation** when the symbol is not defined. A `[Conditional]` method must return `void`.
- `Debug.unityLogger.logEnabled = false` silences logs at runtime but still evaluates arguments.
- Stack-trace cost per log type: *Project Settings → Player → Other Settings → Stack Trace*.
- The types are immutable and the operators are pure, so they are safe from any thread
  (`Debug.Log` is thread-safe too).

## Extending without editing the package

Project-side palette (one place for every color the game logs with):
```csharp
public static class LogPalette
{
    public static readonly Colorize Combat = new("#FF6B6B");
    public static readonly Colorize Economy = ProDebugUtilities.Gold;
    public static readonly Colorize Ai = new("#B388FF");
}
```

Tags with values (`size`), and a stripper for player logs:
```csharp
public static class RichText
{
    private static readonly Regex Tags = new("</?(b|i|size|color)(=[^>]*)?>", RegexOptions.Compiled);
    public static string Size(string text, int size) => $"<size={size}>{text}</size>";
    public static string Strip(string text) => Tags.Replace(text, string.Empty);
}
```

Log channel with stripping (see `templates/LogChannel.cs.txt`):
```csharp
public static class CombatLog
{
    private static readonly string Prefix = "[Combat] " % LogPalette.Combat % ProDebugUtilities.Bold;

    [Conditional("UNITY_EDITOR"), Conditional("DEVELOPMENT_BUILD")]
    public static void Info(string message) => Debug.Log(Prefix + message);
}
```

Extension methods are fine too (`public static string Colored(this int value, Colorize c) =>
value.ToString() % c;`), but avoid names that clash with other libraries.

## Testing

- Everything is pure string logic: EditMode `[Test]`s with exact expected strings are enough.
- The package's own tests show the format, e.g. `FromCustomColor("Hello", new Color(0.5f, 0.5f, 0.5f))`
  → `<color=#808080>Hello</color>`; `CachedFormat(CachedFormat("Hello", Bold), Italic)` →
  `<i><b>Hello</b></i>`.
- To test a log wrapper, call `LogAssert.Expect(LogType.Log, expectedString)` (namespace
  `UnityEngine.TestTools`) before calling it; unexpected `LogError`s fail the test unless
  `LogAssert.ignoreFailingMessages = true`.
- Test asmdef: references `ProDebug.Runtime` + the project assembly, `UnityEngine.TestRunner`,
  `UnityEditor.TestRunner`; `overrideReferences: true` with `nunit.framework.dll`;
  `defineConstraints: ["UNITY_INCLUDE_TESTS"]`; `includePlatforms: ["Editor"]` for EditMode.

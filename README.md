# ProDebug
ProDebug is a utility package designed to help developers easily apply text formatting and coloring in Unity's debug logs. This package provides a simple and flexible way to enhance the visual readability of debug messages by allowing text to be colored and formatted using both predefined and custom options.

## Features
ProDebug offers the following capabilities:
* Colorization: Apply predefined or custom colors to text in Unity's debug console.
* Text Formatting: Add bold or italic formatting to text for better emphasis.
* Customization: Supports custom color codes and text formatting styles.
* Editor Integration: A dedicated Unity Editor window for easily managing text colors and formats.
* AI Agent Skill: A Claude skill (`Skills~/unity-pro-debug`) that teaches AI coding assistants how to write colored, formatted and build-safe logs with the package (see [Using with AI assistants](#using-with-ai-assistants-claude-skill)).

## Getting Started
Install via UPM with git URL

`https://github.com/Emre-Emiroglu/ProDebug.git`

To install a specific version, append its tag, e.g. `https://github.com/Emre-Emiroglu/ProDebug.git#ProDebug-1.1.0`.

Clone the repository
```bash
git clone https://github.com/Emre-Emiroglu/ProDebug.git
```
This project is developed using Unity version 6000.2.6f2.

## Usage
* Colorization: You can apply predefined or custom colors to your debug messages.
    ```csharp
    Debug.Log("Hello World!" % ProDebugUtilities.White);
    Debug.Log("Warning!" % ProDebugUtilities.Red);
    Debug.Log("Success!" % ProDebugUtilities.Green);
    ```

* Custom Colors:
    ```csharp
    Color customColor = new Color(1f, 0f, 0f);  // Red color
    Debug.Log("Custom Color!" % new Colorize(customColor));
    Debug.Log("Custom Hex!" % new Colorize("#FFA500"));  // Orange color
    ```
  
* Text Formatting: You can apply bold or italic formatting to your text.
    ```csharp
    Debug.Log("Bold Text" % ProDebugUtilities.Bold);
    Debug.Log("Italic Text" % ProDebugUtilities.Italic);
    ```

* Custom Formats:
    ```csharp
    string customFormat = "b"; // Bold format
    Debug.Log("Custom Formatted Text" % new TextFormat(customFormat));
    ```
  `TextFormat` is meant for tags without a value (`b`, `i`): the closing tag repeats the whole string, so `new TextFormat("size=20")` would close with `</size=20>`.

* Helper methods: `ProDebugUtilities` also offers method versions of the operators.
    ```csharp
    Debug.Log(ProDebugUtilities.CachedColor("Ready", ProDebugUtilities.Cyan));
    Debug.Log(ProDebugUtilities.CachedFormat("Ready", ProDebugUtilities.Bold));
    Debug.Log(ProDebugUtilities.FromCustomHex("Ready", "#64191E"));
    Debug.Log(ProDebugUtilities.FromCustomColor("Ready", Color.gray));
    Debug.Log(ProDebugUtilities.FromCustomFormat("Ready", "i"));
    ```

* Notes:
  * `%` has a higher precedence than `+`, so `"HP: " + hp % ProDebugUtilities.Red` does not do what it looks like; write `$"HP: {hp}" % ProDebugUtilities.Red`. The left operand must be a `string`.
  * Hex strings are used as-is: include the `#` (`"#FFA500"`, not `"FFA500"`). `Colorize(Color)` ignores the alpha channel.
  * Rich text is rendered by the Unity Console only; player logs (`Player.log`, logcat, Xcode) show the raw tags.

* ProDebug Editor: ProDebug also includes a custom Editor window to allow easy selection of colors and formats without writing code.
  * Open the Editor window via the Unity menu: `Tools > ProDebug > ProDebugEditor`.
  * Enter the text you want to log.
  * Select the color and format using dropdowns and input fields.
  * Click the "Show Log" button to see the formatted message in the console.

## Using with AI assistants (Claude Skill)
The package ships an [Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) in
`Skills~/unity-pro-debug/` that teaches AI coding assistants (Claude Code, Claude.ai, etc.) how to color and format
logs with the package, build a project log palette and per-system log channels, strip logs from release builds,
trace SignalBus signals and troubleshoot common problems (operator precedence, raw tags, hex colors).
(The `~` suffix makes Unity ignore the folder, so it adds nothing to your project build.)

The skill contains:
- `SKILL.md` – rules, workflow, quick reference with every built-in color, and troubleshooting
- `references/api.md` – every type and member with exact output, operator rules, rich text support, the Editor window, performance and builds
- `references/examples.md` – complete examples (game-event logs, log palette and channels, combat log, SignalBus tracer, ModelViewMediatorController controller logs, editor-only decoration and stripping, state machine log, tests)
- `templates/` – starting points for a log palette, a log channel, a SignalBus signal tracer and tests

**Claude Code** – copy the folder into your Unity project's skills directory:

```bash
mkdir -p .claude/skills && cp -r Packages/com.emreemiroglu.prodebug/Skills~/unity-pro-debug .claude/skills/
```

If the package was installed via git URL, it lives in `Library/PackageCache/com.emreemiroglu.prodebug@<hash>/` instead;
or clone this repository and copy the folder from there. Use `~/.claude/skills/` to make it available in all projects.

> **Installed from a `.unitypackage`?** The skill is not included there: Unity does not import or export folders ending
> with `~`. Copy `Skills~/unity-pro-debug` from this repository instead.

**Claude.ai / Claude Desktop** – zip the `unity-pro-debug` folder and upload it under *Settings → Capabilities → Skills*.

Then just ask, e.g. *"Give the combat and economy systems their own log colors"*, *"Log every SignalBus signal in color"*,
*"Make sure these debug logs are not in the release build"* or *"Why does my log show raw <color> tags?"*.

## Roadmap
Planned features for upcoming versions are listed in [ROADMAP.md](ROADMAP.md).

## Acknowledgments
Special thanks to the Unity community for their invaluable resources and tools.

For more information, visit the GitHub repository.

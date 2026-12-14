# ProDebug examples

Complete, copy-ready examples (package 1.1.0+). Each one lists the **editor steps** that
cannot be done from code — always pass these on to the user. Colors only render in the Unity
Console; see example 6 for player builds.

## Contents
- [1. Colored game-event logs](#1-colored-game-event-logs)
- [2. Project log palette and log channels](#2-project-log-palette-and-log-channels)
- [3. Combat log with damage types and crits](#3-combat-log-with-damage-types-and-crits)
- [4. SignalBus signal tracer (VContainer)](#4-signalbus-signal-tracer-vcontainer)
- [5. Logging from a ModelViewMediatorController controller](#5-logging-from-a-modelviewmediatorcontroller-controller)
- [6. Editor-only decoration and stripping logs from builds](#6-editor-only-decoration-and-stripping-logs-from-builds)
- [7. State machine transition log](#7-state-machine-transition-log)
- [8. Tests](#8-tests)

## 1. Colored game-event logs

Inline decoration for a handful of logs. Note the parentheses and `ToString()` — `%` binds
tighter than `+` and only accepts a `string` on the left.

```csharp
// LevelFlow.cs
using ProDebug.Runtime;
using UnityEngine;

public sealed class LevelFlow : MonoBehaviour
{
    #region Fields
    [Header("Level Flow Fields")]
    [SerializeField, Min(1)] private int levelIndex = 1;
    [SerializeField, Min(1f)] private float timeLimit = 90f;
    #endregion

    #region Core
    private void Start() =>
        Debug.Log(("Level " + levelIndex + " started") % ProDebugUtilities.Green % ProDebugUtilities.Bold, this);
    #endregion

    #region Executes
    public void Win(float elapsed, int stars) =>
        Debug.Log($"Level {levelIndex} won in {elapsed:0.0}s, stars: " + (stars.ToString() % ProDebugUtilities.Gold));
    public void Fail(string reason) =>
        Debug.LogWarning($"Level {levelIndex} failed: " + (reason % ProDebugUtilities.Orange));
    public void CheckTime(float elapsed)
    {
        if (elapsed > timeLimit)
            Debug.LogError(("Time limit exceeded: " + elapsed.ToString("0.0")) % ProDebugUtilities.Red);
    }
    #endregion
}
```

Passing `this` as the context makes the log ping the object when clicked in the Console.

## 2. Project log palette and log channels

One palette for the whole project plus a static channel per system. The channel methods are
`[Conditional]`, so calls (and the string building in their arguments) disappear from release
builds. Based on `templates/LogPalette.cs.txt` and `templates/LogChannel.cs.txt`.

Editor steps: none. To keep the logs in a release build for a QA build, add `GAME_LOGS` to
*Project Settings → Player → Other Settings → Scripting Define Symbols*.

```csharp
// LogPalette.cs
using ProDebug.Runtime;

namespace MyGame.Runtime.Utilities.Logging
{
    /// <summary>
    /// Every color the game logs with, in one place.
    /// </summary>
    public static class LogPalette
    {
        #region Systems
        public static readonly Colorize Combat = new("#FF6B6B");
        public static readonly Colorize Economy = ProDebugUtilities.Gold;
        public static readonly Colorize Ai = new("#B388FF");
        public static readonly Colorize Save = ProDebugUtilities.Cyan;
        public static readonly Colorize Signals = new("#7FDBFF");
        #endregion

        #region Values
        public static readonly Colorize Value = ProDebugUtilities.Yellow;
        public static readonly Colorize Positive = ProDebugUtilities.Green;
        public static readonly Colorize Negative = new("#FF4136");
        public static readonly Colorize Muted = ProDebugUtilities.Gray;
        #endregion
    }
}
```

```csharp
// EconomyLog.cs
using System.Diagnostics;
using ProDebug.Runtime;
using Debug = UnityEngine.Debug;
using Object = UnityEngine.Object;

namespace MyGame.Runtime.Utilities.Logging
{
    /// <summary>
    /// Economy log channel. Compiled out unless UNITY_EDITOR, DEVELOPMENT_BUILD or GAME_LOGS is defined.
    /// </summary>
    public static class EconomyLog
    {
        #region ReadonlyFields
        private static readonly string Prefix = "[Economy] " % LogPalette.Economy % ProDebugUtilities.Bold;
        #endregion

        #region Executes
        [Conditional("UNITY_EDITOR"), Conditional("DEVELOPMENT_BUILD"), Conditional("GAME_LOGS")]
        public static void Info(string message, Object context = null) => Debug.Log(Prefix + message, context);

        [Conditional("UNITY_EDITOR"), Conditional("DEVELOPMENT_BUILD"), Conditional("GAME_LOGS")]
        public static void Warning(string message, Object context = null) =>
            Debug.LogWarning(Prefix + message, context);

        // Errors are never stripped.
        public static void Error(string message, Object context = null) => Debug.LogError(Prefix + message, context);

        public static string Amount(int amount) =>
            (amount >= 0 ? "+" + amount : amount.ToString()) % (amount >= 0 ? LogPalette.Positive : LogPalette.Negative);
        #endregion
    }
}
```

Usage:
```csharp
EconomyLog.Info($"Coins {EconomyLog.Amount(-50)} → " + (coins.ToString() % LogPalette.Value));
// Console: [Economy] Coins -50 → 950   (prefix bold gold, -50 red, 950 yellow)
```

`using Debug = UnityEngine.Debug;` avoids the clash between `System.Diagnostics.Debug` and
`UnityEngine.Debug` once `System.Diagnostics` is imported for `[Conditional]`.

## 3. Combat log with damage types and crits

A component on the player/enemy that reports every hit; crits are bold, the color depends on
the damage type. Colors are cached in a static array indexed by the enum — no allocation per hit
besides the message itself.

Editor steps: add `CombatLogger` to the object that owns the health logic and call
`LogHit(...)` from it (or from a damage event).

```csharp
// DamageTypes.cs
public enum DamageTypes
{
    Physical,
    Fire,
    Poison,
    True
}
```

```csharp
// CombatLogger.cs
using ProDebug.Runtime;
using UnityEngine;

public sealed class CombatLogger : MonoBehaviour
{
    #region Constants
    private const float LowHealthRatio = 0.25f;
    #endregion

    #region ReadonlyFields
    private static readonly Colorize[] DamageColors =
    {
        ProDebugUtilities.White,          // Physical
        ProDebugUtilities.DarkOrange,     // Fire
        new("#7CFC00"),                   // Poison
        ProDebugUtilities.Magenta         // True
    };
    private static readonly string Prefix = "[Combat] " % new Colorize("#FF6B6B") % ProDebugUtilities.Bold;
    #endregion

    #region Fields
    [Header("Combat Logger Fields")]
    [SerializeField] private bool logHits = true;
    #endregion

    #region Executes
    public void LogHit(string attacker, int damage, DamageTypes damageType, bool isCrit, int health, int maxHealth)
    {
        if (!logHits)
            return;

        string amount = damage.ToString() % DamageColors[(int)damageType];

        if (isCrit)
            amount = (amount + " CRIT") % ProDebugUtilities.Bold;

        string healthText = $"{health}/{maxHealth}";
        healthText %= health <= maxHealth * LowHealthRatio ? ProDebugUtilities.Red : ProDebugUtilities.Gray;

        Debug.Log($"{Prefix}{attacker} → {name}: {amount} {damageType} (HP {healthText})", this);
    }
    public void LogDeath(string killer) =>
        Debug.Log(Prefix + ($"{name} was killed by {killer}" % ProDebugUtilities.Red % ProDebugUtilities.Bold), this);
    #endregion
}
```

## 4. SignalBus signal tracer (VContainer)

In a project that uses VContainer + SignalBus (`SignalBus.Runtime`), a tracer entry point logs
every interesting signal in its own color — very handy to follow game flow. Subscribing to a
signal that was not declared throws `Signal '…' has not been declared. Please declare it.`, so
register the tracer in the scope that declares the signals. Based on `templates/SignalTracer.cs.txt`.

Editor steps: none (the scope is already in the scene). Remove the registration (or guard it with
`#if UNITY_EDITOR || DEVELOPMENT_BUILD`) for release builds.

```csharp
// GameSignals.cs
public readonly struct PlayGameSignal { }
public readonly struct GameOverSignal
{
    #region Properities
    public bool IsSuccess { get; }
    #endregion

    #region Constructor
    public GameOverSignal(bool isSuccess) => IsSuccess = isSuccess;
    #endregion
}
public readonly struct ChangeCurrencySignal
{
    #region Properities
    public int Amount { get; }
    public bool IsSet { get; }
    #endregion

    #region Constructor
    public ChangeCurrencySignal(int amount, bool isSet)
    {
        Amount = amount;
        IsSet = isSet;
    }
    #endregion
}
```

```csharp
// GameSignalTracer.cs
using System;
using ProDebug.Runtime;
using UnityEngine;
using VContainer.Unity;

public sealed class GameSignalTracer : IInitializable, IDisposable
{
    #region ReadonlyFields
    private static readonly Colorize SignalColor = new("#7FDBFF");
    private readonly SignalBus.Runtime.SignalBus _signalBus;
    #endregion

    #region Constructor
    public GameSignalTracer(SignalBus.Runtime.SignalBus signalBus) => _signalBus = signalBus;
    #endregion

    #region Core
    public void Initialize() => SetSubscriptions(true);
    public void Dispose() => SetSubscriptions(false);
    private void SetSubscriptions(bool isSubscribed)
    {
        if (isSubscribed)
        {
            _signalBus.Subscribe<PlayGameSignal>(OnPlayGameSignal);
            _signalBus.Subscribe<GameOverSignal>(OnGameOverSignal);
            _signalBus.Subscribe<ChangeCurrencySignal>(OnChangeCurrencySignal);
        }
        else
        {
            _signalBus.Unsubscribe<PlayGameSignal>(OnPlayGameSignal);
            _signalBus.Unsubscribe<GameOverSignal>(OnGameOverSignal);
            _signalBus.Unsubscribe<ChangeCurrencySignal>(OnChangeCurrencySignal);
        }
    }
    #endregion

    #region SignalReceivers
    private void OnPlayGameSignal(PlayGameSignal signal) => Trace(nameof(PlayGameSignal), string.Empty);
    private void OnGameOverSignal(GameOverSignal signal) =>
        Trace(nameof(GameOverSignal),
            signal.IsSuccess ? "success" % ProDebugUtilities.Green : "fail" % ProDebugUtilities.Red);
    private void OnChangeCurrencySignal(ChangeCurrencySignal signal) =>
        Trace(nameof(ChangeCurrencySignal),
            $"{(signal.IsSet ? "set" : "add")} {signal.Amount.ToString() % ProDebugUtilities.Gold}");
    #endregion

    #region Executes
    private static void Trace(string signalName, string details) =>
        Debug.Log(("[Signal] " + signalName) % SignalColor % ProDebugUtilities.Bold + " " + details);
    #endregion
}
```

Registration, next to the scope's other signal declarations (`DeclareSignal` here is the
project's `IContainerBuilder` extension, as in CoreGameTemplate):

```csharp
// GameScope.cs (excerpt)
protected override void Configure(IContainerBuilder builder)
{
    builder.DeclareSignal<PlayGameSignal>();
    builder.DeclareSignal<GameOverSignal>();
    builder.DeclareSignal<ChangeCurrencySignal>();

#if UNITY_EDITOR || DEVELOPMENT_BUILD
    builder.RegisterEntryPoint<GameSignalTracer>().AsSelf();
#endif
}
```

Side effect: a traced signal always has a subscriber, so SignalBus's
`No subscribers for signal '…'.` warning no longer appears for it.

## 5. Logging from a ModelViewMediatorController controller

Controllers are where state changes happen, so that's where a log belongs (not in the View).
Here a currency controller logs each change with the system color from example 2.

```csharp
// CurrencySettings.cs
using UnityEngine;

[CreateAssetMenu(fileName = "CurrencySettings", menuName = "Game/Currency Settings")]
public sealed class CurrencySettings : ScriptableObject
{
    #region Fields
    [Header("Currency Settings Fields")]
    [SerializeField, Min(0)] private int startCoins = 100;
    #endregion

    #region Getters
    public int StartCoins => startCoins;
    #endregion
}
```

```csharp
// CurrencyModel.cs
using ModelViewMediatorController.Runtime;
using UnityEngine;

public sealed class CurrencyModel : Model<CurrencySettings>
{
    #region Constants
    private const string CoinsKey = "Coins";
    #endregion

    #region Getters
    public int Coins { get; private set; }
    #endregion

    #region Constructor
    public CurrencyModel(CurrencySettings settings) : base(settings) => LoadData();
    #endregion

    #region Executes
    public void SetCoins(int coins)
    {
        Coins = Mathf.Max(0, coins);
        SaveData();
    }
    public override void LoadData() => Coins = PlayerPrefs.GetInt(CoinsKey, Settings.StartCoins);
    public override void SaveData() => PlayerPrefs.SetInt(CoinsKey, Coins);
    #endregion
}
```

```csharp
// CurrencyView.cs
using ModelViewMediatorController.Runtime;
using TMPro;
using UnityEngine;

public sealed class CurrencyView : View
{
    #region Fields
    [Header("Currency View Fields")]
    [SerializeField] private TMP_Text coinText;
    #endregion

    #region Getters
    public TMP_Text CoinText => coinText;
    #endregion
}
```

```csharp
// ChangeCurrencyController.cs
using ModelViewMediatorController.Runtime;
using MyGame.Runtime.Utilities.Logging;
using ProDebug.Runtime;

public sealed class ChangeCurrencyController : Controller<CurrencyModel, CurrencySettings, CurrencyView>
{
    #region Constructor
    public ChangeCurrencyController(CurrencyModel model, CurrencyView view) : base(model, view) { }
    #endregion

    #region Executes
    /// <param name="parameters">[0] int amount, [1] bool isSet (optional, default false)</param>
    public override void Execute(params object[] parameters)
    {
        int amount = (int)parameters[0];
        bool isSet = parameters.Length > 1 && (bool)parameters[1];
        int before = Model.Coins;

        Model.SetCoins(isSet ? amount : before + amount);
        View.CoinText.SetText(Model.Coins.ToString());

        EconomyLog.Info($"Coins {before} → " + (Model.Coins.ToString() % LogPalette.Value) +
                        (" (" + (isSet ? "set" : EconomyLog.Amount(amount)) + ")") % ProDebugUtilities.Italic);
    }
    #endregion
}
```

## 6. Editor-only decoration and stripping logs from builds

Player logs (`Player.log`, logcat, Xcode, cloud log services) show the raw `<color>` tags.
Two options:

**a) Decorate only in the Editor.** A palette whose methods return the text unchanged in builds:

```csharp
// LogStyle.cs
using ProDebug.Runtime;

public static class LogStyle
{
    #region Executes
    public static string Color(string text, Colorize color)
    {
#if UNITY_EDITOR
        return text % color;
#else
        return text;
#endif
    }
    public static string Bold(string text)
    {
#if UNITY_EDITOR
        return text % ProDebugUtilities.Bold;
#else
        return text;
#endif
    }
    #endregion
}
```

**b) Strip tags right before writing to an external sink** (a file logger, an analytics
breadcrumb, a crash reporter). Hook `Application.logMessageReceived` and remove the tags:

```csharp
// PlainTextLogSink.cs
using System.IO;
using System.Text.RegularExpressions;
using UnityEngine;

public sealed class PlainTextLogSink : MonoBehaviour
{
    #region ReadonlyFields
    private static readonly Regex RichTextTags = new("</?(b|i|size|color)(=[^>]*)?>", RegexOptions.Compiled);
    #endregion

    #region Fields
    [Header("Plain Text Log Sink Fields")]
    [SerializeField] private string fileName = "game-log.txt";
    private StreamWriter _writer;
    #endregion

    #region Core
    private void OnEnable()
    {
        _writer = new StreamWriter(Path.Combine(Application.persistentDataPath, fileName), true);
        Application.logMessageReceived += OnLogMessageReceived;
    }
    private void OnDisable()
    {
        Application.logMessageReceived -= OnLogMessageReceived;
        _writer?.Dispose();
        _writer = null;
    }
    #endregion

    #region Receivers
    private void OnLogMessageReceived(string condition, string stackTrace, LogType type) =>
        _writer?.WriteLine($"[{type}] {RichTextTags.Replace(condition, string.Empty)}");
    #endregion
}
```

Editor steps (b): add `PlainTextLogSink` to a persistent object (e.g. the application scope's
GameObject). `Application.logMessageReceived` runs on the main thread only; use
`logMessageReceivedThreaded` if logs come from other threads.

And to remove the logs themselves from release builds, call them through `[Conditional]`
channels (example 2) — `Debug.Log` itself is never stripped.

## 7. State machine transition log

A small enemy AI state machine that logs transitions with the old state gray and the new one
colored. The transition is logged only when the state actually changes (not every frame).

```csharp
// EnemyStates.cs
public enum EnemyStates
{
    Idle,
    Patrol,
    Chase,
    Attack,
    Dead
}
```

```csharp
// EnemyBrain.cs
using ProDebug.Runtime;
using UnityEngine;

public sealed class EnemyBrain : MonoBehaviour
{
    #region ReadonlyFields
    private static readonly Colorize[] StateColors =
    {
        ProDebugUtilities.Gray,       // Idle
        ProDebugUtilities.Cyan,       // Patrol
        ProDebugUtilities.Orange,     // Chase
        ProDebugUtilities.Red,        // Attack
        ProDebugUtilities.DarkRed     // Dead
    };
    #endregion

    #region Fields
    [Header("Enemy Brain Fields")]
    [SerializeField] private Transform target;
    [SerializeField, Min(0f)] private float chaseDistance = 8f;
    [SerializeField, Min(0f)] private float attackDistance = 1.5f;
    [SerializeField] private bool logTransitions = true;
    private EnemyStates _state = EnemyStates.Idle;
    #endregion

    #region Getters
    public EnemyStates State => _state;
    #endregion

    #region Core
    private void Update()
    {
        if (_state == EnemyStates.Dead || !target)
            return;

        float distance = Vector3.Distance(transform.position, target.position);

        if (distance <= attackDistance)
            ChangeState(EnemyStates.Attack);
        else if (distance <= chaseDistance)
            ChangeState(EnemyStates.Chase);
        else
            ChangeState(EnemyStates.Patrol);
    }
    #endregion

    #region Executes
    public void Kill() => ChangeState(EnemyStates.Dead);
    private void ChangeState(EnemyStates next)
    {
        if (next == _state)
            return;

        if (logTransitions)
            Debug.Log($"[AI] {name}: " + (_state.ToString() % ProDebugUtilities.Gray) + " → " +
                      (next.ToString() % StateColors[(int)next] % ProDebugUtilities.Bold), this);

        _state = next;
    }
    #endregion
}
```

Editor steps: add `EnemyBrain` to the enemy, assign **Target** (the player).

## 8. Tests

EditMode tests: formatting is pure string logic, so assert exact strings. `LogAssert` checks a
channel really logs (the Editor defines `UNITY_EDITOR`, so `[Conditional]` calls are kept).

Test asmdef (`MyGame.Tests.EditMode.asmdef`):
```json
{
    "name": "MyGame.Tests.EditMode",
    "references": [
        "ProDebug.Runtime",
        "MyGame.Runtime",
        "UnityEngine.TestRunner",
        "UnityEditor.TestRunner"
    ],
    "includePlatforms": [ "Editor" ],
    "overrideReferences": true,
    "precompiledReferences": [ "nunit.framework.dll" ],
    "autoReferenced": false,
    "defineConstraints": [ "UNITY_INCLUDE_TESTS" ]
}
```

```csharp
// LogFormattingTests.cs
using MyGame.Runtime.Utilities.Logging;
using NUnit.Framework;
using ProDebug.Runtime;
using UnityEngine;
using UnityEngine.TestTools;

public sealed class LogFormattingTests
{
    [Test]
    public void Operator_Chains_From_Inside_Out() =>
        Assert.AreEqual("<b><color=#FF0000>x</color></b>", "x" % ProDebugUtilities.Red % ProDebugUtilities.Bold);

    [Test]
    public void Operator_Binds_Tighter_Than_Plus() =>
        Assert.AreEqual("a<color=#FF0000>b</color>", "a" + "b" % ProDebugUtilities.Red);

    [Test]
    public void Color_Constructor_Ignores_Alpha() =>
        Assert.AreEqual("<color=#FF0000>x</color>", "x" % new Colorize(new Color(1f, 0f, 0f, 0.1f)));

    [Test]
    public void Hex_Constructor_Is_Verbatim() =>
        Assert.AreEqual("<color=FF0000>x</color>", "x" % new Colorize("FF0000"));

    [Test]
    public void Yellow_Is_Unity_Color_Yellow() =>
        Assert.AreEqual("<color=#FFEB04>x</color>", "x" % ProDebugUtilities.Yellow);

    [Test]
    public void Economy_Amount_Is_Signed_And_Colored()
    {
        Assert.AreEqual("+5" % LogPalette.Positive, EconomyLog.Amount(5));
        Assert.AreEqual("-5" % LogPalette.Negative, EconomyLog.Amount(-5));
    }

    [Test]
    public void Economy_Info_Logs_With_Prefix()
    {
        string expected = "[Economy] " % LogPalette.Economy % ProDebugUtilities.Bold + "hello";

        LogAssert.Expect(LogType.Log, expected);

        EconomyLog.Info("hello");
    }
}
```

# Keyboard Shortcuts

Sends one or more keyboard shortcuts to a UI element.

**Package:** `UiPath.UIAutomation.Activities`
**Category:** UI Automation.Application
**Assembly:** `UiPath.UIAutomationNext.Activities`
**Class Name:** `UiPath.UIAutomationNext.Activities.NKeyboardShortcuts`
**Supports scope:** Yes
**Required Scope:** `UiPath.UIAutomationNext.Activities.NApplicationCard`

## Properties

### Input

| Name | Display Name | Kind | Type | Required | Default | Placeholder | Description |
|------|-------------|------|------|----------|---------|-------------|-------------|
| `Target` | Target | Property | [`TargetAnchorable`](common/Target.md#targetanchorable) |  |  |  | The UI element to perform the action on. |
| `ShortcutsArgument` | Shortcuts | InArgument | `string` |  |  |  | The keyboard shortcuts to be sent. |
| `Shortcuts` | Shortcuts | Property | `string` |  |  |  | The keyboard shortcuts to be sent. |
| `VerifyOptions` | Verify execution | Property | [`VerifyExecutionOptions`](common/VerifyExecutionOptions.md) |  |  |  | Define activity execution verification step. |
| `InUiElement` | Input element | InArgument | [`UiElement`](common/UiElement.md) |  |  |  | The Input UI Element defines the screen element that the activity will be executed on. |

### Configuration

| Name | Display Name | Kind | Type | Default | Required | Description |
|------|-------------|------|------|---------|----------|-------------|
| `ActivateBefore` | Activate | InArgument | `bool` |  |  | Bring the target UI element to the foreground and activate it before sending the shortcut. |
| `DelayBetweenShortcuts` | Delay between shortcuts | InArgument | `double` |  |  | Delay (in seconds) between consecutive shortcuts. |
| `DelayBetweenKeys` | Delay between keys | InArgument | `double` |  |  | Delay (in seconds) between consecutive keystrokes. The maximum value is 1 second. |
| `ClickBeforeMode` | Click before typing | InArgument | [`NClickMode`](common/NClickMode.md) |  |  | The type of click to execute in the specified UI element before sending the shortcut. |
| `PointOffset` | Enable offset point | Property | [`PointOffset`](common/PointOffset.md) |  |  | Define an offset point for the activity. Overrides target offset point (if defined). |
| `InteractionMode` | Input mode | InArgument | [`NChildInteractionMode`](common/NChildInteractionMode.md) |  |  | The method used to execute the click. |
| `HealingAgentBehavior` | Healing Agent mode | InArgument | [`NChildHealingAgentBehavior`](common/NChildHealingAgentBehavior.md) |  |  | Configures the Healing Agent actions if they are allowed by Governance or Orchestrator process/job/trigger level settings |
| `ScopeIdentifier` | Scope identifier | Property | `string` |  |  | Attaches the target to a specific scope activity. Use the scope activity's `ScopeGuid` property. |

### Output

| Name | Display Name | Type | Description |
|------|-------------|------|-------------|
| `OutUiElement` | Output element | [`UiElement`](common/UiElement.md) | Output a UI Element to use in other activities as an Input UI Element. |

### Common

| Name | Display Name | Kind | Type | Default | Required | Description |
|------|-------------|------|------|---------|----------|-------------|
| `ContinueOnError` | Continue on error | InArgument | `bool` |  |  | Continue executing the activities in the automation if this activity fails. The default value is False. |
| `Timeout` | Timeout | InArgument | `double` |  |  | The amount of time (in seconds) to wait for the operation to be performed before generating an error. The default value is 30 seconds. |
| `DelayAfter` | Delay after | InArgument | `double` |  |  | Delay (in seconds) after this activity is completed, before next activity starts. The default amount of time is 0.3 seconds. |
| `DelayBefore` | Delay before | InArgument | `double` |  |  | Delay (in seconds) to wait before executing this activity. The default amount of time is 0.2 seconds. |

## CRITICAL: `Shortcuts` vs `ShortcutsArgument`

This activity has **two** shortcut properties -- using the wrong one causes VB bracket parsing failures:

| XAML attribute | C# type | Bracket behavior | When to use |
|----------------|---------|------------------|-------------|
| `Shortcuts` | `string` (plain property) | **Literal text** -- never parsed as an expression | **Always use this** for hardcoded shortcuts |
| `ShortcutsArgument` | `InArgument<string>` | **VB expression** -- `[...]` parsed as VB, will FAIL | Only for dynamic/variable-driven shortcuts |

**NEVER put the [shortcut format](#shortcut-format) directly into `ShortcutsArgument`** -- the VB parser tries to evaluate `d(hk)` as a function call and throws.

## Writing Shortcuts

Write a shortcut the way a menu prints it, and separate several shortcuts with commas:

| `Shortcuts` value | Sends |
|-------------------|-------|
| `Ctrl+S` | Ctrl+S |
| `Ctrl+Shift+T` | Ctrl+Shift+T |
| `Alt+F4` | Alt+F4 |
| `Shift+Tab` | Shift+Tab |
| `Win+R` | Win+R |
| `F5` | F5 |
| `Enter` | Enter |
| `Ctrl+S, Enter` | Ctrl+S, then Enter |
| `Ctrl+A, Delete` | Ctrl+A, then Delete |
| `Alt+H, A, C` | Alt+H, then A, then C (an Office ribbon key sequence) |

- Join the keys of one shortcut with `+`, and separate shortcuts with `,`. Spaces around `+` and `,` are ignored. `DelayBetweenShortcuts` is the pause between shortcuts.
- Key names are case-insensitive. A regular key is a single character and is sent lowercase, so `Ctrl+S` and `Ctrl+s` are the same; add `Shift` for an uppercase letter or a shifted symbol. To type text, use [Type Into](TypeInto.md).
- `Ctrl++` or `Ctrl+Plus` is Ctrl and the `+` key; `Ctrl+,` or `Ctrl+Comma` is Ctrl and the comma key.
- A modifier can be pressed alone: `Alt` presses and releases Alt.
- `RCtrl`, `RShift`, `RAlt` and `RWin` alone send the right-hand key. In a combination the left and right keys are the same, so `RAlt+Q` sends Alt+Q; for an AltGr character, type the character with [Type Into](TypeInto.md).
- A value with an unknown key, a missing key (`Ctrl+`, `Ctrl+S,`) or a missing `+` (`Ctrl S`) fails validation with "Invalid or empty shortcut sequence.". A value that comes from a variable fails with the same message at run time.

### Key names

| Keys | Names (alternatives in parentheses) |
|------|-------------------------------------|
| Modifiers | `Ctrl` (`Control`), `Shift`, `Alt`, `Win` (`Windows`, `Meta`); see [macOS](#macos) for `Cmd` and `Option` |
| Right-hand modifiers | `RCtrl`, `RShift`, `RAlt`, `RWin` (`Right ctrl`, `ControlRight`, ...) |
| Editing | `Enter` (`Return`), `Esc` (`Escape`), `Tab`, `Back` (`Backspace`), `Del` (`Delete`), `Ins` (`Insert`), `Space` |
| Navigation | `Up`, `Down`, `Left`, `Right` (`ArrowUp`, ...), `Home`, `End`, `PgUp` (`PageUp`), `PgDn` (`PageDown`) |
| Function keys | `F1` to `F12` |
| Numeric keypad | `Num0` to `Num9`, `Add`, `Sub` (`Subtract`), `Mul` (`Multiply`), `Div` (`Divide`), `Decimal` |
| Lock keys | `Caps` (`CapsLock`), `Num` (`NumLock`), `Scroll` |
| Other | `Pause`, `Plus`, `Comma`, `Minus`, or any single character: `Ctrl+-`, `Ctrl+[`, `Ctrl+1` |

### macOS

| macOS key | Write |
|-----------|-------|
| Command (⌘) | `Cmd`, `Command` or `Win` |
| Option (⌥) | `Option` or `Alt` |
| Control (⌃) | `Ctrl` |
| Shift (⇧) | `Shift` |

`Cmd+C` copies on macOS. `Ctrl` stays the Control key, so `Ctrl+C` does not copy on macOS. Because `Win` and `Alt` are sent as ⌘ and ⌥ on macOS, `Win+C` sends Win+C on Windows and ⌘C on macOS.

Examples: `Cmd+C` (copy), `Cmd+Shift+T` (reopen tab), `Option+Cmd+Esc` (Force Quit), `Cmd+Space` (Spotlight).

### XAML — hardcoded shortcut

Use the **`Shortcuts`** property (plain `string`):

```xml
<uix:NKeyboardShortcuts Shortcuts="Ctrl+S" Version="V5">
  <uix:NKeyboardShortcuts.Target>
    <uix:TargetAnchorable Version="V6" />
  </uix:NKeyboardShortcuts.Target>
</uix:NKeyboardShortcuts>
```

### XAML — dynamic shortcut from a variable

Use **`ShortcutsArgument`** (`InArgument<string>`) when the shortcut is built at run time. The variable's value takes key combinations too.

```xml
<uix:NKeyboardShortcuts Version="V5">
  <uix:NKeyboardShortcuts.ShortcutsArgument>
    <InArgument x:TypeArguments="x:String">[shortcutValue]</InArgument>
  </uix:NKeyboardShortcuts.ShortcutsArgument>
  <uix:NKeyboardShortcuts.Target>
    <uix:TargetAnchorable Version="V6" />
  </uix:NKeyboardShortcuts.Target>
</uix:NKeyboardShortcuts>
```

To compose a shortcut around a runtime value (for example, a digit picked from data), build the string with `String.Format`:

```text
String.Format("Ctrl+{0}", tabIndex)
```

## Shortcut Format

Recorded shortcuts are stored in this format, and `Shortcuts` accepts it as is. Studio also rewrites a key combination into this format when the activity is opened in the designer. Write key combinations; use this section to read an existing value.

Each shortcut is wrapped in `[d(hk)]`/`[u(hk)]`, and the wrapped shortcuts are concatenated: `Ctrl+S, Enter` is `[d(hk)][d(ctrl)]s[u(ctrl)][u(hk)][d(hk)][k(enter)][u(hk)]`.

| Token | Meaning |
|-------|---------|
| `[d(hk)]`, `[u(hk)]` | Start and end of one shortcut |
| `[d(ctrl)]`, `[u(ctrl)]` | Hold and release Ctrl; likewise `shift`, `alt` and `lwin` |
| `[k(enter)]` | Press a special key, e.g. `[k(tab)]`, `[k(f5)]`, `[k(del)]` |
| `a`, `1`, ` ` (space) | A regular key; a space is the Space key |
| `[[` | The `[` key |

Several modifiers share one block and are released in reverse order: Ctrl+Shift+T is `[d(hk)][d(ctrl)d(shift)]t[u(shift)u(ctrl)][u(hk)]`. In cross-platform projects `command` and `option` are tokens too: ⌘C is `[d(hk)][d(command)]c[u(command)][u(hk)]`.

> **The wrapper is what makes this format different from [Type Into](TypeInto.md)'s.** Inside `[d(hk)]`/`[u(hk)]` the tokens are the same, so Enter is `[d(hk)][k(enter)][u(hk)]` here and a bare `[k(enter)]` in Type Into's `Text`. An unwrapped value such as `[d(ctrl)]a[u(ctrl)]` fails validation with "Invalid or empty shortcut sequence.".

## XAML Example

Run `uip rpa --help` to find the command that retrieves the default XAML for an activity, then run it with the class name `UiPath.UIAutomationNext.Activities.NKeyboardShortcuts`.

## Notes

- This activity must be placed inside a **Use Application/Browser** (`NApplicationCard`) scope.
- The activity has two targets, `Target` and `VerifyOptions.Target`, but a single scope identifier: `ScopeIdentifier` attaches both, so the verification element is looked up in the same scope as `Target`. Set it to the `ScopeGuid` of the scope it attaches to (its card, or the enclosing Element Scope). Linking never sets it: write it with the activity, before linking.
- Supports sending multiple shortcuts in sequence, with configurable delay between them. The activity resolves `Target` once: when a shortcut navigates and replaces the target element, the next shortcut of the same `Shortcuts` value throws `InvalidNodeException: "The UI element is invalid..."`, whatever `DelayBetweenShortcuts` says. Send the follow-up from a separate Keyboard Shortcuts activity, which resolves the target again on the new screen, with a small `DelayBefore` for it to settle.
- Use `ActivateBefore` to ensure the target element has focus before sending shortcuts.
- The `ClickBeforeMode` property allows clicking the element before sending the shortcuts to ensure focus.
- `InteractionMode="HardwareEvents"` is the most reliable mode for keyboard shortcuts.

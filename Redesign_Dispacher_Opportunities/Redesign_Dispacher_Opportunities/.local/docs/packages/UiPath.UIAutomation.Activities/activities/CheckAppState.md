# Check App State

Ensures the automated app is in a specific state, by verifying if a UI element exists or not. A set of user-defined actions are executed based on the detected state.

**Package:** `UiPath.UIAutomation.Activities`
**Category:** UI Automation.Application
**Assembly:** `UiPath.UIAutomationNext.Activities`
**Class Name:** `UiPath.UIAutomationNext.Activities.NCheckState`
**Supports scope:** Yes

## Properties

### Input

| Name | Display Name | Kind | Type | Required | Default | Placeholder | Description |
|------|-------------|------|------|----------|---------|-------------|-------------|
| `Target` | Target | Property | [`TargetAnchorable`](common/Target.md#targetanchorable) |  |  |  | The UI element to perform the action on. |
| `InUiElement` | Input element | InArgument | [`UiElement`](common/UiElement.md) |  |  |  | The Input UI Element defines the screen element that the activity will be executed on. |

### Configuration

| Name | Display Name | Kind | Type | Default | Required | Description |
|------|-------------|------|------|---------|----------|-------------|
| `Timeout` | Timeout (seconds) | InArgument | `double` |  |  | Default value: 5 seconds. The amount of time to wait for the element to appear or disappear, before executing one of the two activity blocks. A timeout of 0 checks once, without waiting. |
| `Mode` | Wait for (appear/disappear) | Property | [`NCheckStateMode`](common/NCheckStateMode.md) | `WaitAppear` |  | Defines whether to wait for an element to appear or disappear, before executing one of the two activity blocks. |
| `CheckVisibility` | Check visibility | Property | `bool` | `false` |  | When enabled, the activity also checks whether the UI element is visible or not. |
| `CheckWindowActive` | Wait active / Wait not active | InArgument | `bool` |  |  | Supported on Windows only; on other platforms the window is always treated as not in the foreground. When `True`, the activity also checks whether the target's top-level window is in the foreground: `WaitAppear` ("Wait active") requires it to be, and `WaitDisappear` ("Wait not active", shown only when already set) counts a target whose window is in the background as gone. Always on in `WindowNotActive`. See [Branches per Mode](#branches-per-mode). |
| `HealingAgentBehavior` | Healing Agent mode | InArgument | [`NChildHealingAgentBehavior`](common/NChildHealingAgentBehavior.md) |  |  | Configures the Healing Agent actions if they are allowed by Governance or Orchestrator process/job/trigger level settings |
| `BranchVisibility` | Toggle branches | Property | `object` |  |  | Configure the visibility of the two branch containers, named after `Mode` (see [Branches per Mode](#branches-per-mode)). You can work with both containers, either one of them, or none. A hidden branch never runs. |
| `ScopeIdentifier` | Scope identifier | Property | `string` |  |  | Attaches the target to a specific scope activity. Use the scope activity's `ScopeGuid` property. |

### Output

| Name | Display Name | Type | Description |
|------|-------------|------|-------------|
| `Exists` | State | `bool` | A true or false value indicating the detected state of the target. With `Mode` `WaitAppear`, `True` when the target appeared within the timeout: found, visible when `CheckVisibility` is enabled, and with its window in the foreground when `CheckWindowActive` is `True`. With `WaitDisappear` and `WindowNotActive`, `False` when the target disappeared within the timeout and `True` when it did not; see [Branches per Mode](#branches-per-mode) for what counts as disappeared. |
| `OutUiElement` | Output element | [`UiElement`](common/UiElement.md) | Output a UI Element to use in other activities as an Input UI Element. |

### Common

| Name | Display Name | Kind | Type | Default | Required | Description |
|------|-------------|------|------|---------|----------|-------------|
| `DelayBefore` | Delay before | InArgument | `double` |  |  | Delay (in seconds) to wait before executing this activity. The default amount of time is 0.2 seconds. |

## XAML Example

Run `uip rpa --help` to find the command that retrieves the default XAML for an activity, then run it with the class name `UiPath.UIAutomationNext.Activities.NCheckState`.

## Branches per Mode

The first branch (`IfExists`) runs when the mode's condition is met within the timeout; the second (`IfNotExists`) runs otherwise. Branch names change with `Mode`.

| Mode | `IfExists` branch runs when | `IfNotExists` branch runs when |
|------|-----------------------------|--------------------------------|
| `WaitAppear` | "Target appears": the target is found within the timeout. | "Target does not appear": the target is not found within the timeout. |
| `WaitDisappear` | "Target disappears": the target is gone within the timeout. | "Target does not disappear": the target is still there after the timeout. |
| `WindowNotActive` | "Window not in foreground": the target's top-level window leaves the foreground, or the target is gone, within the timeout. | "Window still active": after the timeout, the target's window is still in the foreground or, with `CheckVisibility` enabled, the target is still visible. |

With the target's `ElementVisibilityArgument` set to a value other than [`NElementVisibility.None`](common/Target.md#nelementvisibility), a target that fails that visibility check counts as not found: `WaitAppear` waits until the target passes it, and `WaitDisappear` and `WindowNotActive` count the target as gone and take the first branch.

`CheckVisibility` and `CheckWindowActive` add conditions:

- `WaitAppear`: the target must also be visible (`CheckVisibility`) and its top-level window must be in the foreground (`CheckWindowActive`).
- `WaitDisappear`: when either is enabled, a target that is still found also counts as gone when it meets every enabled condition: not visible (`CheckVisibility`) and its window not in the foreground (`CheckWindowActive`).
- `WindowNotActive` behaves like `WaitDisappear` with `CheckWindowActive` always on. With `CheckVisibility` enabled, the first branch needs the target to be both not visible and in a background window.
- `WaitDisappear` and `WindowNotActive`: when `InUiElement` is set, a target that is no longer valid also counts as gone.
- On platforms other than Windows the foreground check always reports the window as not in the foreground. `WaitAppear` with `CheckWindowActive` never succeeds, and `WaitDisappear` with `CheckWindowActive`, like `WindowNotActive`, takes the first branch on the first check, unless `CheckVisibility` is enabled and the target is still visible.

## Notes

- This activity does not require a mandatory parent scope and can be used standalone or inside a scope activity.
- Used standalone, it attaches to the window that its target's `ScopeSelectorArgument` selects, without opening the application, and searches the target inside that window ([Window Selector](common/Target.md#window-selector)). To check the window itself, set `ScopeSelectorArgument` to the window, leave `FullSelectorArgument` empty and set `SearchSteps` to `Selector` alone. A standalone target with no `ScopeSelectorArgument` is never found, and neither validation nor the run reports it.
- Contains two execution branches whose names and conditions depend on `Mode` (see [Branches per Mode](#branches-per-mode)). Activities placed in each branch are executed based on the detected state.
- As the trigger of a `Pick` branch, it stops waiting when another branch's trigger completes first.
- The default timeout is 5 seconds (different from most other activities which default to 30 seconds).
- To also require the element to be visible on screen, not just present in the DOM, set the target's `ElementVisibilityArgument` (see [`TargetAnchorable`](common/Target.md#targetanchorable)). `CheckVisibility` is a legacy property kept for existing workflows.
- `HealingAgentBehavior` applies only to `WaitAppear`, where the Healing Agent acts when the target does not appear within the timeout. In `WaitDisappear` and `WindowNotActive`, a target that is still there after the timeout is an expected outcome, not a failure, so the setting has no effect.
- The `ContinueOnError` and `DelayAfter` properties are hidden in this activity.

# Block User Input

Suppress keyboard/mouse input until the set key combination is pressed, or timeout exceeded.

**Package:** `UiPath.UIAutomation.Activities`
**Category:** UI Automation.Application
**Assembly:** `UiPath.UIAutomationNext.Activities`
**Class Name:** `UiPath.UIAutomationNext.Activities.NBlockUserInput`
**Supports scope:** Yes

## Properties

### Input

| Name | Display Name | Kind | Type | Required | Default | Placeholder | Description |
|------|-------------|------|------|----------|---------|-------------|-------------|
| `Target` | Target | Property | [`TargetAnchorable`](common/Target.md#targetanchorable) |  |  |  | The window to block, used when `IsDesktop` is `False`. Leave empty inside a Use Application/Browser to block its main window. |
| `BlockType` | Input to block | InArgument | [`NBlockInputType`](#nblockinputtype) |  |  |  | Indicates whether both keyboard and/or mouse are blocked. Default value is Both, which means that both keyboard and mouse are blocked. |
| `DisableUnblock` | Keep input blocked | InArgument | `bool` |  |  |  | Keeps user input blocked after this activity finishes. To unblock it, use the Unblock User Input activity. Default: No (input unblocks automatically). |
| `KeyModifiers` | Unblock using key modifiers | InArgument | [`NKeyModifiers`](common/NKeyModifiers.md) |  |  |  | Indicates the key modifiers that are part of the unblock key sequence, alongside the key. The unblock key sequence allows unblocking the user input, while the activity is still executing. |
| `Keys` | Unblock using key | InArgument | `string` |  |  |  | Indicates the key that is part of the unblock key sequence, alongside the key modifiers. The unblock key sequence allows unblocking the user input, while the activity is still executing. |
| `InUiElement` | Input element | InArgument | [`UiElement`](common/UiElement.md) |  |  |  | The Input UI Element defines the screen element that the activity will be executed on. |

### Configuration

| Name | Display Name | Kind | Type | Description |
|------|-------------|------|------|-------------|
| `Allow3rdPartyApps` | Allow 3rd party applications | InArgument | `bool` | Indicates whether input sent by other 3rd party applications is allowed or also blocked. Default value is false. |
| `HealingAgentBehavior` | Healing Agent mode | InArgument | [`NChildHealingAgentBehavior`](common/NChildHealingAgentBehavior.md) | Configures the Healing Agent actions if they are allowed by Governance or Orchestrator process/job/trigger level settings. |
| `FallbackSelectorsCollection` | Collect fallback selectors | InArgument | [`NChildFallbackSelectorsCollection`](common/NChildFallbackSelectorsCollection.md) | Whether this activity collects fallback selectors: when its target's primary targeting method fails and a fallback method finds the element, a selector regenerated from it is saved so the failing one can be corrected. Enabled and Disabled override the project settings. |
| `ScopeIdentifier` | Scope identifier | Property | `string` | Attaches the target to a specific scope activity. Use the scope activity's `ScopeGuid` property. |

### Output

| Name | Display Name | Type | Description |
|------|-------------|------|-------------|
| `OutUiElement` | Output element | [`UiElement`](common/UiElement.md) | Output a UI Element to use in other activities as an Input UI Element. |

### Timings

| Name | Display Name | Kind | Type | Description |
|------|-------------|------|------|-------------|
| `Timeout` | Timeout | InArgument | `double` | The amount of time (in seconds) to wait for the inner body sequence to be performed. If the value is greater than 0, and body has not finished execution within the allotted timeout, then a timeout exception will be thrown. The default value is 0 seconds, which means infinite/no time limit. |

## Enums

### NBlockInputType

`UiPath.UIAutomationNext.Shared.Enums.NBlockInputType`

The kind of user input blocked by the **Block User Input** activity.

| Value | Description |
|-------|-------------|
| `NBlockInputType.Both` | Both keyboard and mouse are blocked during execution. |
| `NBlockInputType.Keyboard` | Only the keyboard is blocked. |
| `NBlockInputType.Mouse` | Only the mouse is blocked. |

## XAML Example

Run `uip rpa --help` to find the command that retrieves the default XAML for an activity, then run it with the class name `UiPath.UIAutomationNext.Activities.NBlockUserInput`.

## Notes

- No mandatory parent scope is required for this activity.
- The hidden `IsDesktop` property (default `True`) selects what is blocked. With `True`, the entire desktop is blocked and `Target` is ignored. With `False`, a single window is blocked: the `Target` or `InUiElement` window or, with neither, the main window of the enclosing Use Application/Browser. In the designer this is the **Blocked area** choice.
- With `IsDesktop="False"` outside a Use Application/Browser, `Target` or `InUiElement` must be set; validation reports "Target or Input UI Element must be set." otherwise.
- The window to block is searched within the project's timeout setting; `Timeout` limits the inner body only.
- `OutUiElement` returns the blocked window. Pass it to the `InUiElement` of **Unblock User Input** to unblock only that window.
- Several blocked windows add up to one block: only the unblock key sequence of the first window lifts it, and the block ends with its last window.
- Use the `BlockType` property to control whether keyboard, mouse, or both input types are blocked.
- Configure `KeyModifiers` and `Keys` to define a key combination that allows the user to manually unblock input.
- When `DisableUnblock` is set to true, input remains blocked until an explicit **Unblock User Input** activity is executed.
- The `Allow3rdPartyApps` option controls whether input from other automation tools or third-party applications is also blocked.

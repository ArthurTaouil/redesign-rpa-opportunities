# Unblock User Input

Unblock keyboard/mouse input that has been previously blocked by a 'Block User Input' activity.

**Package:** `UiPath.UIAutomation.Activities`
**Category:** UI Automation.Application
**Assembly:** `UiPath.UIAutomationNext.Activities`
**Class Name:** `UiPath.UIAutomationNext.Activities.NUnblockUserInput`

## Properties

### Input

| Name | Display Name | Kind | Type | Required | Default | Placeholder | Description |
|------|-------------|------|------|----------|---------|-------------|-------------|
| `InUiElement` | Window to unblock | InArgument | [`UiElement`](common/UiElement.md) |  |  |  | A window previously blocked by a 'Block User Input' activity (use Output element to get the blocked window). Leave empty to unblock the entire desktop. |

### Common

| Name | Display Name | Kind | Type | Description |
|------|-------------|------|------|-------------|
| `ContinueOnError` | Continue on error | InArgument | `bool` | Continue executing the activities in the automation if this activity fails. The default value is False. |
| `DelayAfter` | Delay after | InArgument | `double` | Delay (in seconds) after this activity is completed, before next activity starts. The default amount of time is 0.3 seconds. |
| `DelayBefore` | Delay before | InArgument | `double` | Delay (in seconds) to wait before executing this activity. The default amount of time is 0.2 seconds. |

## XAML Example

Run `uip rpa --help` to find the command that retrieves the default XAML for an activity, then run it with the class name `UiPath.UIAutomationNext.Activities.NUnblockUserInput`.

## Notes

- No mandatory parent scope is required for this activity.
- This activity is used to restore keyboard and mouse input that was previously blocked by a **Block User Input** activity.
- With `InUiElement` set, only that window is unblocked and other blocked windows stay blocked. Without it, every block is lifted: the desktop and all blocked windows.
- The window to unblock comes from `InUiElement` only, typically the `OutUiElement` of the Block User Input activity. The activity takes no target and has no output element.
- Typically used when `DisableUnblock` was set to true on the corresponding Block User Input activity.

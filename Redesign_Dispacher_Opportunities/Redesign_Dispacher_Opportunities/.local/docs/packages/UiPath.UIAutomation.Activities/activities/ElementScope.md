# Element Scope

A container that enables you to attach to an existing UI element and perform multiple actions within it.

**Package:** `UiPath.UIAutomation.Activities`
**Category:** UI Automation.Application
**Assembly:** `UiPath.UIAutomationNext.Activities`
**Class Name:** `UiPath.UIAutomationNext.Activities.NElementScope`
**Scope activity:** Yes
**Supports scope:** Yes

## Properties

### Input

| Name | Display Name | Kind | Type | Required | Default | Placeholder | Description |
|------|-------------|------|------|----------|---------|-------------|-------------|
| `Target` | Target | Property | [`TargetAnchorable`](common/Target.md#targetanchorable) |  |  |  |  |
| `InUiElement` | Input element | InArgument | [`UiElement`](common/UiElement.md) |  |  |  | The Input UI Element defines the screen element that the activity will be executed on. |

### Configuration

| Name | Display Name | Kind | Type | Description |
|------|-------------|------|------|-------------|
| `HealingAgentBehavior` | Healing Agent mode | InArgument | [`NChildHealingAgentBehavior`](common/NChildHealingAgentBehavior.md) | Configures the Healing Agent actions if they are allowed by Governance or Orchestrator process/job/trigger level settings. |
| `ScopeIdentifier` | Scope identifier | Property | `string` | Attaches the target to a specific scope activity. Use the scope activity's `ScopeGuid` property. |
| `ScopeGuid` |  | Property | `string` | Identifies this Element Scope. Targeted activities in its body attach to it by setting `ScopeIdentifier` to this value. |

### Output

| Name | Display Name | Type | Description |
|------|-------------|------|-------------|
| `OutUiElement` | Output element | [`UiElement`](common/UiElement.md) | Output a UI Element to use in other activities as an Input UI Element. |

### Common

| Name | Display Name | Kind | Type | Description |
|------|-------------|------|------|-------------|
| `ContinueOnError` | Continue on error | InArgument | `bool` | Continue executing the activities in the automation if this activity fails. The default value is False. |
| `Timeout` | Timeout | InArgument | `double` | The amount of time (in seconds) to wait for the operation to be performed before generating an error. The default value is 30 seconds. |

## XAML Example

Run `uip rpa --help` to find the command that retrieves the default XAML for an activity, then run it with the class name `UiPath.UIAutomationNext.Activities.NElementScope`.

## Notes

- This activity acts as a container scope. Child activities placed inside it operate within the context of the targeted UI element.
- No `mandatoryParent` is defined, so it can be used at any level, though typically placed inside a **Use Application/Browser** scope.
- The `DelayBefore` and `DelayAfter` properties exist but have no display names or categories in metadata, so they are internal.
- `ScopeGuid` identifies this Element Scope: targeted activities in its body attach to it by setting `ScopeIdentifier` to this value. Every Element Scope needs its own: keep the fresh one from its default activity XAML from `uip rpa` (each call generates a new one), never copy one from another scope or an example. The Element Scope's own `ScopeIdentifier` is the `ScopeGuid` of its enclosing scope, usually the Application Card.

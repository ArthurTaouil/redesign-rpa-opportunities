# Task Completed

> **Agent instruction — read all linked docs before proceeding:** Follow and read every hyperlinked reference document on this page in full before generating XAML. XAML structural patterns (BackupSlots, StoredValue, x:Reference, all-null attributes, namespace declarations) are defined in the linked component, type, and filter docs — not repeated here. If those linked docs also contain hyperlinks to other reference docs, follow those too.

`UiPath.GSuite.Activities.Tasks.Triggers.TaskCompleted`

Trigger that fires when a Google Task is marked as completed.

**Package:** `UiPath.GSuite.Activities`
**Category:** Tasks
**Connector:** `uipath-google-tasks`

## Properties

### Input

| Name | Display Name | Kind | Type | Required | Default | Description |
|------|-------------|------|------|----------|---------|-------------|
| `TaskList` | Task List | `Property` | [`ListOrTaskItemArgument`](components/ListOrTaskItemArgument.md) | No | | The task list to monitor for completed tasks. Picker-only: the trigger designer supports `InputMode="Browse"` alone, so the `UrlOrId`, `UseExisting` and `FullPath` modes documented in [ListOrTaskItemArgument](components/ListOrTaskItemArgument.md) do not apply here. Omit this property to monitor all task lists, or let the user pick a list in Studio. |
| `Filter` | Filter | `Property` | `TriggerTaskFilterCollection` | No | | Filter conditions. Supports: Title, Details, DueDate, CompletedDate. |
| `ConnectionId` | Connection ID | `InArgument` | `string` | No | | The Google Workspace connection to use. |

### Output

| Name | Display Name | Kind | Type | Description |
|------|-------------|------|------|-------------|
| `Result` | Task | `OutArgument` | [`GTask`](types/GTask.md) | The task that was completed. |
| `JobData` | Job Data | `OutArgument` | `JobInformation` | Details about the currently executing job. |

## Output Model

Returns a [`GTask`](types/GTask.md) representing the completed task.

## XAML Example

```xml
<!--
    Namespace declarations for the enclosing root <Activity> element:
    xmlns:gsuite="clr-namespace:UiPath.GSuite.Activities;assembly=UiPath.GSuite.Activities"
-->
<taskTriggers:TaskCompleted
    DisplayName="Task Completed"
    ConnectionId="{x:Null}"
    Result="[completedTask]"
    JobData="[jobInfo]"
    xmlns:taskTriggers="clr-namespace:UiPath.GSuite.Activities.Tasks.Triggers;assembly=UiPath.GSuite.Activities" />
```

## Notes

- This is a trigger activity used in trigger-based workflows.
- The task list is selected through the list picker only (`InputMode="Browse"`) in the Studio designer. The manual modes of [`ListOrTaskItemArgument`](components/ListOrTaskItemArgument.md) are not available on triggers; a `TaskList` saved in one of them opens with no list field.
- If no task list is specified, the trigger monitors all task lists.

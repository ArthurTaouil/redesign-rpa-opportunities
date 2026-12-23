# Extract Table Data

Extracts tabular data from a specified web page or application.

**Package:** `UiPath.UIAutomation.Activities`
**Category:** UI Automation.Application
**Assembly:** `UiPath.UIAutomationNext.Activities`
**Class Name:** `UiPath.UIAutomationNext.Activities.NExtractDataGeneric`
**Supports scope:** Yes
**Required Scope:** `UiPath.UIAutomationNext.Activities.NApplicationCard`

## Properties

### Input

| Name | Display Name | Kind | Type | Required | Default | Placeholder | Description |
|------|-------------|------|------|----------|---------|-------------|-------------|
| `Target` | Target | Property | [`TargetAnchorable`](common/Target.md#targetanchorable) |  |  |  |  |
| `ExtractMetadata` | Extract metadata | InArgument | `string` |  |  |  | An XML string that defines what data to extract from the target application. |
| `ExtractDataSettings` | Table settings | InArgument | `string` |  |  |  | Table settings used when extracting data. |
| `NextLink` | Target (Next button) | Property | [`TargetAnchorable`](common/Target.md#targetanchorable) |  |  |  | The target that identifies the link/button used to navigate to the next page of the table. |

### Configuration

| Name | Display Name | Kind | Type | Description |
|------|-------------|------|------|-------------|
| `InputDataTable` | Input DataTable | InArgument | `DataTable` | Data to append to the extracted data. |
| `LimitExtractionTo` | Limit extraction to | Property | [`LimitType`](common/LimitType.md) | The type of limit to apply when extracting data. |
| `MaximumResults` | Number of items | InArgument | `int` | The maximum number of results to be extracted. If the value is 0, all the identified elements are extracted. |
| `InteractionMode` | Input mode | InArgument | [`NChildInteractionMode`](common/NChildInteractionMode.md) | The method used to execute the click on the next page link if the data spans multiple pages. |
| `DelayBetweenPages` | Delay between pages | InArgument | `double` | The amount of time (in seconds) to wait until the next page is loaded if the data spans multiple pages. |
| `HealingAgentBehavior` | Healing Agent mode | InArgument | [`NChildHealingAgentBehavior`](common/NChildHealingAgentBehavior.md) | Configures the Healing Agent actions if they are allowed by Governance or Orchestrator process/job/trigger level settings. |
| `ScopeIdentifier` | Scope identifier | Property | `string` | Attaches the target to a specific scope activity. Use the scope activity's `ScopeGuid` property. |

### Input/Output

These properties are bidirectional: the activity reads the incoming value **and** writes an updated value back. In XAML, they must be bound to a **variable** — a literal expression is not valid here.

| Name | Display Name | Type | Required | Description |
|------|-------------|------|----------|-------------|
| `DataTable` | Destination data table | `DataTable` |  | Where to save the extracted data. If provided, extracted rows are appended to this table. |

### Output

| Name | Display Name | Type | Description |
|------|-------------|------|-------------|
| `ExtractedData` | DataTable | `T` | Where to save the extracted data. |

### Common

| Name | Display Name | Kind | Type | Description |
|------|-------------|------|------|-------------|
| `ContinueOnError` | Continue on error | InArgument | `bool` | Continue executing the activities in the automation if this activity fails. The default value is False. |
| `Timeout` | Timeout | InArgument | `double` | The amount of time (in seconds) to wait for the operation to be performed before generating an error. The default value is 30 seconds. |
| `DelayAfter` | Delay after | InArgument | `double` | Delay (in seconds) after this activity is completed, before next activity starts. The default amount of time is 0.3 seconds. |
| `DelayBefore` | Delay before | InArgument | `double` | Delay (in seconds) to wait before executing this activity. The default amount of time is 0.2 seconds. |

## XAML Example

Run `uip rpa --help` to find the command that retrieves the default XAML for an activity, then run it with the class name ``UiPath.UIAutomationNext.Activities.NExtractDataGeneric`1``.

## Notes

- This activity must be placed inside a **Use Application/Browser** (`NApplicationCard`) scope.
- The activity has two targets, `Target` and `NextLink`, but a single scope identifier: `ScopeIdentifier` attaches both, so the next-page link is looked up in the same scope as `Target`. Set it to the `ScopeGuid` of the scope it attaches to (its card, or the enclosing Element Scope). Linking never sets it: write it with the activity, before linking.
- The `ExtractMetadata` property is required and contains an XML string that defines the data extraction configuration (columns, selectors, etc.).
- An SAP GUI table needs no capture: `Target` is the ALV grid or table control itself (`<sap id='usr/cntlGRID1/shellcont/shell' />`), `ExtractMetadata` is `<extract-table get_columns_name='1' columns_name_source='Technical' />`, and `ExtractDataSettings` stays unset. The result holds the rows not on display too.
  - ALV grid: the columns carry their technical names (`MATNR`), the same in every logon language.
  - Table control: only the filled rows, with the columns named by their displayed titles in the logon language, whatever `columns_name_source` says. A ticked check box reads `checked`; a column of buttons is empty.
- For multi-page extraction, configure the `NextLink` target to point to the pagination button and adjust `DelayBetweenPages` as needed.
- Use `LimitExtractionTo` and `MaximumResults` to control the volume of extracted data.

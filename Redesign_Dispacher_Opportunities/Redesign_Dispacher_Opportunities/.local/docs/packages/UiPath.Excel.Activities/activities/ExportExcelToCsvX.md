# Export to CSV

`UiPath.Excel.Activities.Business.ExportExcelToCsvX`

Exports the specified range, table, pivotTable or sheet to a CSV file.

**Package:** `UiPath.Excel.Activities`
**Platform:** Windows only
**Required Scope:** `ExcelApplicationCard`

## Properties

### Input
| Name | Display Name | Kind | Type | Required | Default | Description |
|------|-------------|------|------|----------|---------|-------------|
| `FilePath` | Write to what file | InArgument | `string` | Yes | | The file path where the CSV file will be written. |
| `TargetRange` | Write from | InArgument | `IReadRangeRef` | Yes | | The range, table, pivot table, or sheet to export. |

### Options
| Name | Display Name | Kind | Type | Required | Default | Description |
|------|-------------|------|------|----------|---------|-------------|
| `Encoding` | Encoding | InArgument | `string` | No | | The character encoding of the file, for example `utf-8` (with BOM) or `utf-8-nobom`. Empty keeps the default encoding (see Notes). |

## XAML Example
```xml
<excel:ExcelApplicationCard DisplayName="Excel Application Scope">
  <excel:ExportExcelToCsvX
    FilePath="[&quot;C:\Output\data.csv&quot;]"
    TargetRange="[MyRange]"
    DisplayName="Export to CSV" />
</excel:ExcelApplicationCard>
```

## Notes
- The file path must point to a valid location with an existing parent folder; otherwise, an exception is thrown.
- For sheets, the entire sheet is exported as CSV. For ranges, tables, and pivot tables, only the specified data is exported.
- The target range must be valid; otherwise, an `ArgumentNullException` is thrown.
- **Default encoding depends on the machine.** With `Encoding` empty, ranges, tables and pivot tables are written as UTF-8 without BOM, while a whole sheet is saved by Excel in the Windows ANSI code page. If the Windows language differs from the data language, non-ASCII text in a sheet export is replaced by `?`. Set `Encoding` (for example `utf-8`) to get the same output on every machine.
- With `Encoding` set, a sheet export goes through Excel's UTF-8 CSV format, which needs an Excel version with UTF-8 CSV support (a later Excel 2016 update, Excel 2019 or later, or Microsoft 365). On older builds the activity fails with an error saying so.

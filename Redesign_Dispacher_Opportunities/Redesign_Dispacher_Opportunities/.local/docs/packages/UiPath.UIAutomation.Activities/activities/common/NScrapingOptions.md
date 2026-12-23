# NScrapingOptions

`UiPath.UIAutomationNext.Enums.NScrapingOptions`

Options for the text scraping method (used by Get Text). This is a `[Flags]` enum — values can be combined using bitwise OR. Each option applies with one [`NScrapingMethod`](NScrapingMethod.md) only; with any other method it is ignored.

## Values

| Value | Description |
|-------|-------------|
| `NScrapingOptions.None` | No options. |
| `NScrapingOptions.AllowFormatting` | Adds spaces and new lines to align the text as seen on screen. Applies only with `NScrapingMethod.Native`. |
| `NScrapingOptions.IgnoreHiddenText` | Ignores text that is not visible. Visibility is checked through accessibility or element bounds (elements with an empty area are ignored). Applies only with `NScrapingMethod.Fulltext`. |
| `NScrapingOptions.GetWordsCoordinates` | Enables word coordinates. Applies only with `NScrapingMethod.Native`. |

## Usage

Reference values as `NScrapingOptions.<Value>`, e.g. `NScrapingOptions.IgnoreHiddenText`. In XAML, write the value name as a literal: `ScrapingOptions="IgnoreHiddenText"`. Combine flags with bitwise OR: `NScrapingOptions.AllowFormatting | NScrapingOptions.GetWordsCoordinates`.

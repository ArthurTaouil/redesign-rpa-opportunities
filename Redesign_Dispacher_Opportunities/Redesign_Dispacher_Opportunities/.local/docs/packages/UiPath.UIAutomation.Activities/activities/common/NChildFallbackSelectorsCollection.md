# NChildFallbackSelectorsCollection

`UiPath.UIAutomationNext.Enums.NChildFallbackSelectorsCollection`

Per-activity choice of whether fallback selectors are collected: when a target's primary targeting method fails and a fallback method finds the element, a selector regenerated from it is saved so the failing one can be corrected. `Enabled` and `Disabled` override the project settings. Default: `ProjectSettings`.

## Values

| Value | Description |
|-------|-------------|
| `NChildFallbackSelectorsCollection.ProjectSettings` | Use the Fallback Selectors project settings for runs from Studio and for robot jobs. |
| `NChildFallbackSelectorsCollection.SameAsCard` | Use the setting from the parent Application/Browser activity. |
| `NChildFallbackSelectorsCollection.Enabled` | Always collect fallback selectors, whatever the project settings say. |
| `NChildFallbackSelectorsCollection.Disabled` | Never collect fallback selectors, whatever the project settings say. |

## Usage

Reference values as `NChildFallbackSelectorsCollection.<Value>`, e.g. `NChildFallbackSelectorsCollection.SameAsCard`.

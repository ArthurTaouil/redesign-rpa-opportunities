# NCheckStateMode

`UiPath.UIAutomationNext.Enums.NCheckStateMode`

The state condition checked by the **Check App State** activity.

## Values

| Value | Description | Branches (`IfExists` / `IfNotExists`) |
|-------|-------------|---------------------------------------|
| `NCheckStateMode.WaitAppear` | Wait for an element to appear. | "Target appears" / "Target does not appear" |
| `NCheckStateMode.WaitDisappear` | Wait for an element to disappear. | "Target disappears" / "Target does not disappear" |
| `NCheckStateMode.WindowNotActive` | Wait until the element's top-level window is not in the foreground. A target that is gone also counts. Supported on Windows only; on other platforms the window is always treated as not in the foreground. | "Window not in foreground" / "Window still active" |

See [Check App State: Branches per Mode](../CheckAppState.md#branches-per-mode) for when each branch runs and what `Exists` returns.

## Usage

Reference values as `NCheckStateMode.<Value>`, e.g. `NCheckStateMode.WaitAppear`.

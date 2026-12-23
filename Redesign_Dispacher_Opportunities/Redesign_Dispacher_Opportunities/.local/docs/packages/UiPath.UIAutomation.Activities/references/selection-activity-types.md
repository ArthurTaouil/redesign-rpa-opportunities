# Selection Activity Types

Lists the `activityType` values. Activity type tells CLI target's workflow use and tunes generated default selector and CV step. Pass per element as `activityType` in `--refs` JSON of `target-anchorable resolve-defaults` ([uia-create-target-guide.md § TARGET-5](uia-create-target-guide.md#target-5-choose-the-resolution-route-for-each-element)), or set on a staged definition with `target-anchorable update-definition --activity-type` ([uia-edit-target-guide.md § 2 Stage](uia-edit-target-guide.md#2-stage)).

Covers only element-targeting interactions; excludes SAP, Semantic (Fill Form, …), Extract Table Data ([uia-create-target-guide.md § Rules](uia-create-target-guide.md#rules)).

### From the activity class

A workflow names the activity by its XAML class (`<uix:NClick>`), not by its `activityType`:

| Activity class | `activityType` |
|---|---|
| `NCheck` | `Check` |
| `NCheckElement` | `CheckElement` |
| `NCheckState` | `CheckState` |
| `NClick` | `Click` |
| `NClickTrigger` | `ClickTrigger` |
| `NDragAndDrop` | `DragAndDrop` |
| `NElementScope` | `ElementScope` |
| `NFindElements` | `FindElements` |
| `NForEachUiElement` | `ForEachUiElement` |
| `NGetAttribute`, `NGetAttributeGeneric` | `GetAttribute` |
| `NGetText` | `GetText` |
| `NHighlight` | `Highlight` |
| `NHover` | `Hover` |
| `NInjectJsScript` | `InjectJsScript` |
| `NKeyboardShortcuts` | `KeyboardShortcut` |
| `NKeyboardTrigger` | `KeyboardTrigger` |
| `NMouseScroll` | `MouseScroll` |
| `NNativeEventTrigger` | `NativeTrigger` |
| `NSelectItem` | `SelectItem` |
| `NSetFocus` | `SetFocus` |
| `NSetText` | `SetText` |
| `NTakeScreenshot` | `TakeScreenshot` |
| `NTypeInto` | `TypeInto` |
| `NWindowOperation` | `WindowOperations` |

A class not in this table: choose the value from the tables below whose interaction fits the activity; if none fits, `None`.

### Neutral — no activity-specific tuning

| `activityType` | Interaction | Choose when |
|---|---|---|
| `None` | No specific interaction | Intended interaction unknown, or no type below fits. Produces neutral, untuned selector. |

### Pointer / focus / visual — no attribute restrictions

| `activityType` | Interaction | Choose when |
|---|---|---|
| `Click` | Click element | Element is pressed/activated (buttons, links, menu items). |
| `Hover` | Hover over element | Workflow only moves pointer over it. |
| `Highlight` | Visually highlight element | Element is highlighted for demonstration/debugging. |
| `SetFocus` | Put keyboard focus on element | Element only needs focus, without typing. |
| `TakeScreenshot` | Capture element's image | Screenshot of element is taken. |
| `MouseScroll` | Scroll over element | Element is scroll target. |
| `DragAndDrop` | Drag element / drop onto it | Element is drag source or drop destination. |
| `KeyboardShortcut` | Send keystrokes to element | Keys sent while element holds focus. |
| `InjectJsScript` | Run JavaScript against element | Script injected targeting element. |
| `GetAttribute` | Read attribute value | Arbitrary attribute read (does not identify by content). |

### Text read/write — avoid content-reflecting attributes (`text`, `aaname`, `visibleinnertext`, `innertext`)

| `activityType` | Interaction | Choose when |
|---|---|---|
| `TypeInto` | Type text into field | Element is text input workflow fills. |
| `SetText` | Set field's text directly | Text written without simulated typing. |
| `GetText` | Read text from element | Element's text content is read. |

Note: Fixed text (labels, headings, menu items) identifies the element: choose the type of the activity that interacts with it, or `None`, even when the workflow reads that text. `GetText` leaves the target's CV step without text: CV type `Text` becomes `AnyWordGroup`, other CV types keep their type. An `Icon` still matches by its image; any other such target matches every element of its CV type until an anchor, such as the label next to the value, tells it apart ([uia-improve-target-guide.md § Stable CV text](uia-improve-target-guide.md#stable-cv-text)).

### Checkbox / toggle — avoid state attributes (`checked`, `aastate`)

| `activityType` | Interaction | Choose when |
|---|---|---|
| `Check` | Check / uncheck control | Element is checkbox or radio button being toggled. |
| `CheckState` | Read control's state | Element's checked/enabled state read without changing it. |

### Selection — avoid value attributes (`selecteditem`, `value`)

| `activityType` | Interaction | Choose when |
|---|---|---|
| `SelectItem` | Select option | Element is dropdown / combo box / list whose option is chosen. |

### Presence / multiplicity / scope

| `activityType` | Interaction | Choose when |
|---|---|---|
| `CheckElement` | Verify element's presence/state | Workflow checks whether element exists / is in given state. |
| `FindElements` | Find all matching elements | Selector matches a **set** of elements — do not over-constrain to single instance. |
| `ForEachUiElement` | Iterate over matching elements | Workflow loops over every element matching selector. Like `FindElements`, selector matches a set. |
| `ElementScope` | Scope subsequent actions to container | Element is container scoping nested activities. |

### Triggers — monitor an element for an event (strict selector only)

| `activityType` | Interaction | Choose when |
|---|---|---|
| `ClickTrigger` | Fire when element clicked | Element watched for clicks in trigger scope. |
| `KeyboardTrigger` | Fire on key press | Element watched for keyboard input. |
| `NativeTrigger` | Fire on native UI event | Element watched for native UI event. |

### Window-level

| `activityType` | Interaction | Choose when |
|---|---|---|
| `WindowOperations` | Operate on window | Target is window (minimize/maximize/move/close), not inner element. |

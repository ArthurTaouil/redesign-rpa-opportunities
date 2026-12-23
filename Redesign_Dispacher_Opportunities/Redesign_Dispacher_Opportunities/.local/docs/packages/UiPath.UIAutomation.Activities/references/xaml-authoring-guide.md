# XAML Authoring Guide (UI Automation)

Authoring UIA activities in `.xaml` workflows, read after [ui-automation-guide.md](../ui-automation-guide.md). Per-activity docs: [../activities/](../activities/)`<Activity>.md`; each names the class whose default XAML `uip rpa activities get-default-xaml` returns, in its JSON envelope's `Data.message`; there is no `Xaml` field, and `--output plain --output-filter message` prints the XAML alone.

## Multi-Screen Authoring

Here "screen" means a **capture screen**: a UI state needing its own pass of the create target procedure after an app advance, not an Object Repository screen; one Object Repository screen can span several capture passes. Honor caller ordering: capture-first tasks defer authoring until all targets register; otherwise add activities per capture screen as references arrive, and validate each batch.

## Key Concepts

### Scope Activities

A **scope activity** has a `ScopeGuid` (its doc header says `**Scope activity:** Yes`); activities with a target inside its body attach to it through `ScopeIdentifier`: [Use Application/Browser](../activities/ApplicationCard.md) (`NApplicationCard`, [§ Application Card](#application-card-use-applicationbrowser)), [Element Scope](../activities/ElementScope.md) (`NElementScope`, attaches to an existing element; its body acts within it), [SAP Logon](../activities/SAPLogon.md) (`NSAPLogon`, the card for SAP GUI, [sap-guide.md](sap-guide.md)). An activity whose doc lacks that header is not a scope activity, even when "Scope" is in its name (e.g. Browser Dialog Scope): nothing attaches to it.

#### Scope GUIDs

Every scope activity needs its own fresh `ScopeGuid`: take it from the default activity XAML from `uip rpa`, fetched once per scope activity (each call generates a new GUID); never hand-author, reuse, or copy one from the examples here. Keep GUIDs unique: unmatched `ScopeIdentifier` usually fails at runtime; duplicate `ScopeGuid` may bind wrong scope. Validation may miss either.

#### Attaching Activities to a Scope

`ScopeIdentifier` selects the exact scope activity's `ScopeGuid`. Scope activities nest; an activity can attach to any scope activity on its parent chain, and its target must match the selected scope activity, not lexical ancestors.

Set `ScopeIdentifier` on every activity inside a scope activity, also when it attaches to the nearest one: linking never sets it, so write it with the activity, before linking, and update it when moving the activity. An activity with several targets has a scope identifier per target: set every one, as its activity doc describes. Never add `ScopeIdentifier` to an activity without target, nor to a scope activity that cannot have a scope. The activity doc header tells which scope activities can:

- **`**Supports scope:** Yes`** (e.g. `NElementScope`): attaches to its enclosing scope activity; its `ScopeIdentifier` is that scope activity's `ScopeGuid` (usually the card's), never its own.
- **No `Supports scope` header** (e.g. `NApplicationCard`, `NSAPLogon`): finds what it works on by itself (a card through its own `TargetApp`), also when nested in another scope activity. Never set `ScopeIdentifier` on it.

Element Scope inside a card (GUIDs are placeholders, [§ Scope GUIDs](#scope-guids); `Body` wrappers omitted):

```xml
<uix:NApplicationCard ScopeGuid="bb64cb6d-1785-4fd9-bf32-06e59dfa95d3" Version="V2" ...>
  <!-- Element Scope attaches to the card -->
  <uix:NElementScope ScopeGuid="9062d0a8-659c-4810-8da5-66d5ae69bb21" ScopeIdentifier="bb64cb6d-1785-4fd9-bf32-06e59dfa95d3" ...>
    <!-- attaches to the Element Scope -->
    <uix:NClick ScopeIdentifier="9062d0a8-659c-4810-8da5-66d5ae69bb21" ... />
```

### Application Card (Use Application/Browser)

UI activities sit inside an **Application Card** (`uix:NApplicationCard`), which opens or attaches a desktop app or browser; the card has no app `FilePath`/URL of its own, its linked `TargetApp` identifies the app.

**One card per attached application instance**, never per window/dialog/Object Repository screen. Add or nest a card only for another instance, application or process, or after a proven `ByInstance` failure.

#### Window Attach Mode

`AttachMode` (`NAppAttachMode`, default `ByInstance`) controls where inner activities search; change it per [../activities/ApplicationCard.md](../activities/ApplicationCard.md).

- **`ByInstance`** (default, preferred): finds the selector window and attaches all windows of its instance (main window, dialogs, popups, menus, owned children). Each activity's **scope selector** chooses the instance window to search, so one card covers separate same-instance windows.
- **`SingleWindow`**: narrower fallback only after demonstrated `ByInstance` failure. Attaches only the selector window, cannot find same-instance parent/child/dialog targets and always ignores activity scope selectors.

#### One application instance = one card (even with multiple Object Repository screens)

Window selectors determine Object Repository screens (one per titled dialog, popup, child window); attached application instances determine cards. Under one `ByInstance` card each activity's scope selector finds its window within the instance, so the card selector need not match every screen, and owned dialogs and popups validate and run without cards of their own. Never nest for a second Object Repository screen or "scope/selector alignment".

Most dialogs, property sheets, popups and child windows, including Win32 `#32770` Open/Save/Print/Properties, belong to the same instance: same `app=`, different `cls=`/`title=`; reuse its card. Window choice, and a dialog not yet open: [Window Selector](../activities/common/Target.md#window-selector). Example, MS Paint File ▸ Open ▸ Cancel: *Open* is a top-level `#32770` captured as its own Object Repository screen of the attached Paint instance; Cancel's `ScopeSelectorArgument` is `<wnd app='mspaint.exe' cls='#32770' title='Open' />` while the card `TargetApp` is `<wnd app='mspaint.exe' cls='MSPaintApp' title='*Paint*' />`, and one `ByInstance` card spans File, Open and Cancel.

Matching `app=` signals compatibility, not instance identity: a child whose `app=` matches the card's passes validation without proving it is the same instance, and a different `app=` always fails it ([§ Cross-Process Helper Dialogs](#cross-process-helper-dialogs-sign-in-oauth-system-pop-ups)).

#### Nesting Application Cards

Nest for another instance, application or process (App A -> App B); same instance only after a proven attach/find failure. An activity can target any card on its parent chain: for two-app switching, nest the cards, place all activities in the innermost, and attach each to its card's `ScopeGuid` ([§ Attaching Activities to a Scope](#attaching-activities-to-a-scope)). Switching repeats without re-entering a card. App A outer, App B inner (GUIDs are placeholders; `Body` wrappers omitted):

```xml
<uix:NApplicationCard DisplayName="App A (source)" ScopeGuid="d6e973b5-e05d-4bc4-8aa0-fbc1cd3c4430" Version="V2" ...>
  <uix:NApplicationCard DisplayName="App B (target)" ScopeGuid="60d45dc0-da5e-46df-b7c5-fceae2f0f690" Version="V2" ...>
    <!-- reads from App A (outer) -->
    <uix:NGetText TextString="[out_Value]" ScopeIdentifier="d6e973b5-e05d-4bc4-8aa0-fbc1cd3c4430" ... />
    <!-- types into App B (inner) -->
    <uix:NTypeInto Text="[out_Value]" ScopeIdentifier="60d45dc0-da5e-46df-b7c5-fceae2f0f690" ... />
```

#### Cross-Process Helper Dialogs (Sign-in, OAuth, System Pop-ups)

Some sign-in, consent and system dialogs run in a **separate process**: Microsoft Store sign-in in `WWAHost.exe` (not `WinStore.App.exe`); Office desktop sign-in and Microsoft Account flows in `WWAHost.exe` or `Microsoft.AAD.BrokerPlugin`; OAuth pop-ups an enterprise app opens in the system browser; Save/Open/Print/UAC dialogs hosted by `consent.exe`, `dllhost.exe`, etc. A helper-process activity inside the original app's card fails validation with `The indicated element does not belong to the target application/browser.`: the validator compares the child's `ScopeSelectorArgument` with the selected card's `TargetApp`, and a different `app=` always triggers the error despite correct runtime selectors.

Wrap the helper-process activities in a nested card of their own (as in [§ Nesting Application Cards](#nesting-application-cards)): outer `TargetApp` `<wnd app='WinStore.App.exe' title='Microsoft Store' />` with the activity that opens the helper, inner `<wnd app='WWAHost.exe' title='*' />` with the helper's activities, and the activities after the helper closes back in the outer card. Reuse a card only for a confirmed same instance; top-level-window status adds none. Use a helper-card `title='*'` only to span multiple same-instance subdialogs, after CLI stabilization and evaluation ([uia-improve-target-guide.md § Stabilize a window selector](uia-improve-target-guide.md#stabilize-a-window-selector)); stable titles improve selectors but never determine card count. Never hand-edit returned XAML. Capture helper targets per [uia-create-target-references.md § Capturing Targets for Helper Processes](uia-create-target-references.md#capturing-targets-for-helper-processes).

### Target Configuration

Once [uia-create-target-guide.md](uia-create-target-guide.md) has registered the card's screen and the activity elements, write the activities with no `.Target` children and attach the targets per [uia-target-attachment-guide.md](uia-target-attachment-guide.md). Never hand-write `<uix:TargetApp>`/`<uix:TargetAnchorable>`.

A CV-resolved target is an ordinary `TargetAnchorable` (`SearchSteps=CV`) and attaches through `.Target` to any activity that supports a target (`NClick`, `NGetText`, `NTypeInto`, ...). Never switch to the legacy `UiPath.CV.Activities` package for CV-resolved elements: it bypasses the Object Repository.

## XAML-Specific Pitfalls

- **Missing `xmlns:uix`**: every UIA workflow needs `xmlns:uix="http://schemas.uipath.com/workflow/activities/uix"` on the root `<Activity>` element.
- **`UiElement` is in the `ui:` namespace, not `uix:`**: variables and arguments of type [`UiElement`](../activities/common/UiElement.md) are declared `x:TypeArguments="ui:UiElement"` with `xmlns:ui="http://schemas.uipath.com/workflow/activities"`. The type is `UiPath.Core.UiElement` in assembly `UiPath.UiAutomation.Activities` (Windows) or `UiPath.UIAutomationNext.Activities` (portable). A `clr-namespace:UiPath.Core` declaration pointing at another assembly that also declares `UiPath.Core` (for example `UiPath.System.Activities`) loads but fails with a type-resolution error for `UiElement`; a missing or misspelled assembly fails with a `FileNotFoundException`/`FileLoadException` at XAML load time.
- **`HealingAgentBehavior` differs between card and children**: `NApplicationCard` takes `NHealingAgentBehavior` (`Job`, `Disabled`, `RecommendationOnly`); its children (`NClick`, `NTypeInto`, `NCheckState`, ...) take `NChildHealingAgentBehavior`, which adds `SameAsCard`. A card with `SameAsCard` fails: `Failed to create a 'HealingAgentBehavior' from the text 'SameAsCard'`. Never copy a child's value to a new card ([NHealingAgentBehavior](../activities/common/NHealingAgentBehavior.md), [NChildHealingAgentBehavior](../activities/common/NChildHealingAgentBehavior.md)).

## Activities

Docs are `../activities/<Name>.md`, listed below by category, the display name in parentheses where it differs; [../activities/](../activities/) holds them all.

- **Application:** `ApplicationCard` (Use Application/Browser), `Click`, `TypeInto`, `GetText`, `SelectItem`, `CheckUncheck`, `GetAttribute`, `CheckElement` (enabled/disabled state), `Hover`, `Highlight`, `KeyboardShortcuts` (key combinations: `Ctrl+S`, `Alt+H, A, C`), `CheckAppState` (branches on element existence), `TakeScreenshot`, `SaveImage` (writes an in-memory image to a file), `MouseScroll`, `ExtractData` (Extract Table Data), `ScreenPlay` (AI UI task on the attached app), `WindowOperations`, `ElementScope`, `BlockUserInput` / `UnblockUserInput`, `SetFocus`, `GetClipboard` / `SetClipboard`, `FindElements` (child elements), `ForEachUiElement`, `SetText`, `DragAndDrop`, `AccessibilityCheck`, `KeyboardTrigger` (Keypress Event Trigger), `ClickTrigger`, `ApplicationEventTrigger`, `SetProjectSetting` (overrides a UI Automation project setting for the rest of the process), `SetCVServer` (Computer Vision server URL, API key and local-server use at runtime), `StartProcess`.
- **Browser:** `GoToURL`, `NavigateBrowser` (back, forward, close, refresh, Home), `GetURL`, `InjectJsScript` (JavaScript in a `UiElement` page context), `BrowserDialogScope` (alert, confirm, prompt), `BrowserFilePickerScope`, `SetRuntimeBrowser`, `GetBrowserData` / `SetBrowserData` (export / import browser session data).
- **OCR engines** (used with Click OCR Text, Hover OCR Text, Double Click OCR Text, Get OCR Text, Find OCR Text Position): `GoogleCloudOCR` (Google Cloud Vision OCR), `TesseractOCR`, `MicrosoftAzureComputerVisionOCR`.
- **SAP:** `SAPLogon`, `SAPLogin`, `SAPCallTransaction`, `SAPReadStatusbar`, `SAPClickToolbarButton`, `SAPSelectMenuItem`, `SAPExpandTree`, `SAPExpandALVTree`, `SAPExpandALVHierarchicalTable`, `SAPSelectDatesInCalendar`, `SAPClickPictureOnScreen`, `SAPTableCellScope` (attaches to a Table element; contains multiple actions).
- **Semantic** (no targets from the create target procedure): `FillForm`, `UpdateUIElement`, `ClosePopup`, `ExtractFormData`, `ExtractUIData`.

# Coded Authoring Guide (UI Automation)

Authoring UIA calls in coded C# workflows, read after [ui-automation-guide.md](../ui-automation-guide.md). Service accessor: `uiAutomation` (`IUiAutomationAppService`).

**Coded API.** Read [coded-api.md](../coded/coded-api.md) by section: Grep `^#{2,3} ` in it with line numbers; read § Architecture through § Enum Types once, then, for each call you write, its method section (§ IUiAutomationAppService Methods for `Open`, `Attach` and other service calls, § UiTargetApp Methods for calls on a handle) and its options class under § Options Classes. § Common Patterns: worked examples.

## Screen Handle Affinity

Here "screen" means **Object Repository screen** (`Descriptors.<App>.<Screen>.<Element>`), not a capture screen. `Open`/`Attach` returns a `UiTargetApp` handle (`IDisposable`: a `using` declaration disposes it), and **each `UiTargetApp` binds one Object Repository screen**; one screen can yield many handles, one per `Open`/`Attach`. A Screen A descriptor on a Screen B handle fails with `"Target name 'X' is not part of the current screen."`. In multi-screen flows, finish one screen before attaching next.

## Target Resolution

`UiTargetApp` methods take a `string target` (OR screen target name), an `IElementDescriptor` (`Descriptors.MyApp.LoginScreen.Username`), a `TargetAnchorableModel` (indexer `app["targetName"]` / `app[Descriptors.MyApp.Screen.Element]`, or `Target.FromSelector("<…/>")`), or a `RuntimeTarget` from `GetChildren` or `GetRuntimeTarget`. No Object Repository by design, a selector computed at runtime, or selectors received as arguments: [§ Selector-Only Targets](#selector-only-targets-no-object-repository).

## Finding Descriptors

Before any `uiAutomation.*` call, follow steps 1 → 2 → 3 → 4 in order and stop at the first matching descriptor; never skip to Step 4 (UITask).

### Step 1 — Check the project's Object Repository

Read `<PROJECT_DIR>/.local/.codedworkflows/ObjectRepository.cs`: a `Descriptors` class with the `Descriptors.<App>.<Screen>.<Element>` hierarchy.

This file is generated and it lags the Object Repository: registering a screen or element does not update it. An empty body (`public static class Descriptors { }`), no file, or a just-registered element that is absent or carries an older name means the file has not been regenerated since the OR changed, not that nothing is registered; on a freshly scaffolded project that is the normal state, including immediately after a successful `create-elements`, and the usual cause of `CS1061: '__<Screen>' does not contain a definition for '<Element>'`. Regenerate and re-read it before re-capturing anything; a file that stays empty or missing means a missing precondition or trigger (no coded `.cs` on disk, or no per-file `validate` since the OR write), not a missing OR CLI call.

Per-file `uip rpa validate --file-path "<ANY>.cs" --project-dir "<PROJECT_DIR>" --output json` rewrites the file when it is missing or the Object Repository changed, once the host has loaded the project with a `[Workflow]`/`[TestCase]` `.cs` present (a coded stub written before the first `uip rpa` command of the session; registering it in `project.json` `entryPoints` is not required and does not help). Install the UIA package and every other activity package before that command too: the `uiAutomation` accessor in `CodedWorkflow.cs` is built from the packages present when the host first loads the project and does not refresh in-session; a package installed later needs `.local/.codedworkflows/` deleted, the host restarted and `validate` run again. After capture, run `validate` once and read real member names from the file before writing the body. If it cannot be regenerated, `uip rpa get-object-repository` lists the saved entries to confirm existence; they are OR names, not C# members ([§ Descriptor Naming](#descriptor-naming--read-the-generated-names-never-predict-them)), and the `uip rpa uia object-repository` group has no `get`. Add the namespace `using <ProjectNamespace>.ObjectRepository;`; without it, `CS0103: The name 'Descriptors' does not exist in the current context`.

### Step 2 — Check UILibrary NuGet packages

Check `project.json` `dependencies` for `*.UILibrary`, `*.ObjectRepository`, `*.Descriptors`, `*.UIAutomation`; inspect via `uip rpa packages inspect`, and list the apps/screens/elements a library exposes with `uip rpa get-library-object-repository`. For a UILibrary, use the **package**, not project, namespace: `using <PackageNamespace>.ObjectRepository;`.

### Step 3 — Configure the target

Configure it per [uia-create-target-guide.md](uia-create-target-guide.md) (core guide § Configuring Targets), then re-read `ObjectRepository.cs` and search the returned reference IDs for the exact `Descriptors.<App>.<Screen>.<Element>` paths.

### Step 4 — UITask / ScreenPlay (last resort only)

Use ScreenPlay (`UITask`, AI UI interactions without precise selectors) only when Step 3 selectors are unreliable.

### Descriptor Naming — read the generated names, never predict them

Take every member name from the regenerated `ObjectRepository.cs`, not from the names given to `create-elements`. Every character invalid in a C# identifier becomes `_` (spaces, `-`, `.`, `(`, `)`, a trailing space): `Test Click 2018 WPF x86 v2.0(1)` generates `Test_Click_2018_WPF_x86_v2_0_1_`, `Equals Button` `Equals_Button`; a `.` in the project *namespace* survives as a namespace separator. Predicting the identifier (`EqualsButton`) yields `CS1061: '__<Screen>' does not contain a definition for '<Name>'`.

The `<App>` segment depends on the screen inside it: when the app name equals the screen name, the app container carries a `__` prefix (C# forbids a member named like its enclosing type), otherwise it keeps its plain sanitized name: `Calculator` → `Calculator` generates `Descriptors.__Calculator.Calculator.<Element>`, `Calculator_App` → `Calculator` generates `Descriptors.Calculator_App.Calculator.<Element>`. **`CS0117` blames the app segment, `CS1061` the screen or element member.**

Do not rename Object Repository entries to avoid imagined C# collisions: an element named `Equals` generates `public __Equals Equals { get; private set; }` and builds and runs clean.

Renaming an OR element rewrites source files: Studio regenerates `ObjectRepository.cs` and rename-refactors every `Descriptors.*` call site in the project's coded workflows (`...Standard.Plus` becomes `...Standard.Plus_Operator` on disk). **Re-read every affected `.cs` after an OR rename**: writing over it from a stale copy silently reverts the refactor.

## Coded-Specific Pitfalls

- **Type Into tokens passed to `KeyboardShortcut`**: `TypeInto` and `uip rpa uia interact type` take tokens such as `[d(ctrl)]a[u(ctrl)]` or `[k(enter)]`; `KeyboardShortcut` takes key combinations, `"Ctrl+A"`, `"Enter"`, `"Ctrl+A, Delete"`. Token strings throw "Invalid or empty shortcut sequence." ([KeyboardShortcut notes](../coded/coded-api.md#keyboardshortcut-1)).
- **Several shortcuts after a navigation**: `KeyboardShortcut` resolves its target once, like the activity: [KeyboardShortcuts.md § Notes](../activities/KeyboardShortcuts.md#notes).
- **Parametrized descriptor without values**: a descriptor whose selectors carry [variables](selector-variables.md) takes their values from each call's options (`.WithVariable(name, value)` or `Variables`), never from the workflow's own variables or arguments; supply all of them, the window selector's included ([selector-variables.md § In coded workflows](selector-variables.md#in-coded-workflows)). A call without them still builds; at runtime each missing variable is replaced by its name, so the target can fail to match.
- **Block-bodied `using` aborts the run verdict**: `using (var app = uiAutomation.Open(...)) { ... }` raises `IDE0063`, which lands in the run's `Data.errors` and flips `Data.output` to `"Execution aborted. See attached errors for more information"` although the body executed. Use the declaration form, `using var app = ...;`.
- **`LogLevel` is ambiguous when `UiPath.Core.Activities` is imported**: `CS0104: 'LogLevel' is an ambiguous reference between 'UiPath.Core.Activities.LogLevel' and 'UiPath.CodedWorkflows.LogLevel'`. The built-in `Log(message, level)` takes the `UiPath.CodedWorkflows` one, which `using UiPath.CodedWorkflows;` already provides: drop the `UiPath.Core.Activities` import unless the file needs another type from it.

## Conditional Sections

## Selector-Only Targets (no Object Repository)

`Attach`/`Open` accept a `TargetAppModel`, and every `UiTargetApp` action accepts a `TargetAnchorableModel` built by the static `Target` factories, with no Object Repository entry and no `ObjectRepository.cs`; both types and `Target` live in `UiPath.UIAutomationNext.API.Models`. Use them when the project has no Object Repository, the selector is computed at runtime (row index, loop variable, dynamic title), or the workflow receives selectors as arguments. Otherwise use descriptors (§ Finding Descriptors): they carry anchors, CV, and image data, and Studio rename-refactors call sites. `Target` has no anchor factory: a target that needs an anchor stays on the descriptor path.

Selectors still come from target capture (core guide § Mandatory: Generate Targets): take them from the `content` XAML of the captured [definitions](target-definition.md#contents), unescaping its XML entities, instead of registering them; keep each as a named constant or an input parameter.

```csharp
using UiPath.UIAutomationNext.API.Models;
using UiPath.UIAutomationNext.Enums;

// FilePath/Arguments start the app when the selector finds no window
using var app = uiAutomation.Open(new TargetAppModel
{
    Selector = "<wnd app='Numbers'/>",
    FilePath = "/Applications/Numbers.app/Contents/MacOS/Numbers",
    Arguments = docPath,
    IsExactTitleEnabled = true,
}, new TargetAppOptions { OpenMode = NAppOpenMode.IfNotOpen, CloseMode = NAppCloseMode.Never });

// Without TargetAppOptions, Attach never launches the app (coded-api.md § Attach)
var sap = uiAutomation.Attach(new TargetAppModel().WithSelector("<wnd app='*' title='S4H (1) (*)*' />"));

// Runtime-computed selector; full (window included) or partial under the attached app
var cell = Target.FromSelector($"<wnd app='Numbers' title='invoices*'/><ax role='AXTable'/><ax role='AXRow' title='{rowId}'/><ax role='AXCell' idx='1'/>");
app.TypeInto(cell, new TypeIntoOptions { Text = value, EmptyFieldMode = NEmptyFieldMode.SingleLine, ClickBeforeMode = NClickMode.Single, InteractionMode = NChildInteractionMode.Simulate });
sap.Click(Target.FromSelector("<sap id='tbar[1]/btn[8]' />"), new ClickOptions { ClickType = NClickType.Single, MouseButton = NMouseButton.Left, InteractionMode = NChildInteractionMode.Simulate });
```

- `TargetAppModel`: `Selector`, `FilePath`, `Arguments`, `Title`, `Url`, `BrowserType`, `IsExactTitleEnabled`, `Area`. `TargetAppOptions` is the same as on the descriptor path (`OpenMode`, `AttachMode`, `CloseMode`, `Timeout`, `InteractionMode` as `NInteractionMode`, `WebDriverMode`, `WindowResize`, `DialogHandlingOptions`); disposing the handle closes the app unless `CloseMode = NAppCloseMode.Never`.
- `Target` factories: `FromSelector`, `FromFuzzySelector`, `FromSemanticSelector`, `FromImage(imagePath, accuracy)`, `FromComputerVision(...)`; chain `WithScopeSelector`, `WithFuzzySelector(selector, fuzzyAccuracy, fuzzyMatches)`, `WithSemanticSelector`, `WithPointOffset`, `WithFriendlyName`.
- Action options carry the input method as `NChildInteractionMode` (`ClickOptions`, `TypeIntoOptions`); only `TargetAppOptions.InteractionMode` is `NInteractionMode`. `ClickOptions.ClickType` is `NClickType`; `TypeIntoOptions.ClickBeforeMode` is `NClickMode`.
- One `UiTargetApp` per app selector; screen handle affinity does not apply (there is no screen), but a target must still resolve under the attached window.

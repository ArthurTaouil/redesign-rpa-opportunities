# UI Automation Guide

Entry point for `UiPath.UIAutomation.Activities` (coded C# and XAML). Read it in full before the first `uip rpa uia` command; it says when to open every other file.

**Reading by section.** For a pointer `file.md § Heading`, Grep `^##+ ` in that file with line numbers, then Read from the heading's line with `limit` up to the next heading of its level or higher. For "up to its marker", Grep `^## Conditional Sections` with line numbers and Read with `limit` set to that line; the part read says when to read the rest.

**CLI discovery:** [references/cli-reference.md](references/cli-reference.md) inventories `uip rpa uia`; read it by section, never end-to-end, then run `<command> --help` for all flags. Top-level `uip rpa uia --help` intentionally omits subcommands.

---

## Documentation

| File | Read |
|---|---|
| [activities/](activities/)`<Activity>.md`, `activities/common/<Type>.md` | before writing that XAML activity; its property types and enums |
| [coded/coded-api.md](coded/coded-api.md) | coded: by section, per the Coded Authoring Guide |
| [XAML Authoring Guide](references/xaml-authoring-guide.md), [Coded Authoring Guide](references/coded-authoring-guide.md) | before authoring UIA activities in that mode: XAML in full, coded up to its marker; non-authoring contexts skip both |
| [Target Definition](references/target-definition.md) | up to its marker, before the first `target-app`, `target-anchorable` or Object Repository screen/element command; handle definitions (`.json`) only as it states |
| [Target Attachment Guide](references/uia-target-attachment-guide.md) | XAML, up to its marker: attaching OR targets to activities |
| [Create Target Guide](references/uia-create-target-guide.md), [GetText Usage](references/get-text-usage-guide.md), [UI Elements Interaction Guide](references/uia-elements-interaction-guide.md), [SelectItem Usage](references/select-item-usage-guide.md), [Activity Verification](references/activity-verification.md), [Edit Target Guide](references/uia-edit-target-guide.md), [Recover Selector Guide](references/uia-recover-selector-guide.md) | when the section of this guide that links it says |
| [Input Methods](references/input-methods-guide.md) | choosing the input method for `interact` and `InteractionMode`; a silent no-op or screen-bounds error |
| [Extensions Guide](references/extensions-guide.md) | a window or tab marker ([§ Window Baseline](#window-baseline)), an error text naming the UiPath extension, a Java or remote-desktop app without elements |
| [Selector Variables](references/selector-variables.md) | by section: writing a `{{variable}}` token or a `string.Format` selector; a coded call on a parametrized descriptor |
| [Selection Activity Types](references/selection-activity-types.md) | `activityType` values (Create Target Guide TARGET-5) |
| [Improve Target Guide](references/uia-improve-target-guide.md), [Selector Improvement Guide](references/selector-intelligence/selector-improvement-guide.md) | by section, where the create, edit and recover guides point; the second once per run, not as standalone background |
| [Selector Reference](references/selector-intelligence/selector-reference.md) | interpreting a selector, or why one matches or misses; targets still come from the create target procedure |
| [Object Repository](references/object-repository-guide.md) | finding, updating, linking OR entries; their definition files |
| [Indication Fallback Workflow](references/indication-fallback-workflow.md) | from Create Target Guide § Indication Fallback |
| [SAP Automation Guide](references/sap-guide.md) | required before SAP authoring |

---

## Working with UIA CLI

**Command form.** Spell every call out as `uip rpa uia <command>`. With `$PROJECT_DIR`, append `--project-dir "$PROJECT_DIR"` to every call, double-quoted so that a path containing spaces stays one argument. `'uia' requires the 'UiPath.UIAutomation.CLI' package` usually means a split or truncated project path, not a missing package.

**Shell.** Command blocks are Bash; translate only the surrounding shell syntax. A chain must stop on failure: `&&` in Bash and PowerShell 7+; in Windows PowerShell 5.1, which has no `&&`, `A; if ($?) { B }` or a `$LASTEXITCODE` test. An ungated chain runs the consumer after a failed producer and hands it a ref that was never minted.

**Batching.** Chain calls that do not consume each other's output into one invocation. Stop between invocations only when a command's output drives the next decision.

**Paths.** Use forward slashes and double-quote every path argument. Every CLI path (`--folder-path`, `--definition-file-path`, `--project-dir`, paths inside `--refs`, ...) must be absolute, native-host format: on Windows `C:/...`, never relative, git-bash/MSYS/Cygwin `/c/...`, WSL `/mnt/c/...`, or bare `pwd`. A wrong path may silently write artifacts elsewhere or fail with a misleading `path not found`; a backslash inside a JSON option fails with `Bad JSON escape`. In git-bash use `pwd -W` or `cygpath -m`; verify the drive letter.

**JSON options.** `--refs`, `--targets`, `--elements`, `--screens`, `--anchors`, `--search-steps`, `--definition-file-paths`, `--reference-ids` and `--variables` take **single-quoted** JSON inside a double-quoted argument: `--refs "[{'ref':'w1'}]"`. It is the only form every shell passes intact; with `\"`, PowerShell splits the argument (`too many arguments` or `Invalid '--refs' value`). An apostrophe ends its string, so write it as `\'` in every value: paths (`C:/Users/O\'Brien`), names, descriptions, semantic descriptions, selectors, variable values, and values filled in for placeholders or expanded from shell variables. `'C:/p/Confirmation of SO's.xaml'` fails with `After parsing a value an unexpected character was encountered`. Keep literal double quotes out of free-text values. Never rebuild a JSON option by re-expanding a bare variable; keep the single-quoted literal. Each option's JSON Schema is in [references/schemas/](references/schemas/), linked from its command in [cli-reference.md](references/cli-reference.md); its `-file-path` twin (`--refs-file-path`, `--search-steps-file-path`, `--variables-file-path`, ...) reads the JSON from a file, with no shell quoting ([cli-reference.md § JSON input](references/cli-reference.md#json-input)).

**Exit codes.** Check the exit code of every command. On `1` from a command that prints one result per item, retry only the failed items, never the whole batch ([cli-reference.md § Exit codes](references/cli-reference.md#exit-codes)).

**Stdout.** Never suppress command output (`>/dev/null`, `| tail`, `| grep`, command substitution). Commands that write files, snapshots included, print their paths; inspect those artifacts before recapturing.

### Live authoring on a remote machine (`--remote`)

When the UI runs on a remote machine (robot) over a remote session, everything inspected and driven is there: never capture, highlight or interact locally. Before the first remote command, read [cli-reference.md § Remote support](references/cli-reference.md#remote-support) and follow it for the whole task.

---

## Execution Verification Policy

Do **not** add `VerifyOptions` (Click, Hover, Keyboard Shortcuts, Type Into post-verification) while authoring; Type Into's default XAML may already carry the project's own target-less `VerifyExecutionTypeIntoOptions`: keep it as returned ([activity-verification.md § Default XAML already in Auto mode](references/activity-verification.md#default-xaml-already-in-auto-mode)). Exceptions:

- **Requested** in the prompt or in the follow-up below: read [references/activity-verification.md](references/activity-verification.md) in full and apply it.
- **A stated outcome of an action counts as a request.** When the specification states what an action must produce ("confirmation toast appears"), verify it with that action's `VerifyOptions`, not with a separate Check App State plus a throw. After an activity without `VerifyOptions` (Select Item, Check/Uncheck, Go To URL), a later activity targeting the element that shows the outcome is the check; when none does, assert with Check App State on that element, `Timeout` set to how long the outcome may take (default 5s), and throw in its "does not appear" branch.

After finishing the workflow, ask the user whether they want execution verification and, unless the prompt asked for them, fallback targeting methods: which, on which targets. Fallback methods are added by editing targets ([references/uia-edit-target-guide.md](references/uia-edit-target-guide.md)).

---

## Window Baseline

List top-level windows and browser tabs **before UIA work** (target open?) and **around workflow runs** (leaks?). `$WORK_FOLDER` in these docs is the folder for snapshot artifacts and definitions that the [create target procedure](references/uia-create-target-guide.md#target-1-prepare-working-folder) sets up; the CLI creates it if missing.

```bash
uip rpa uia snapshot capture --folder-path "$WORK_FOLDER"
```

**Read the written `window-tree.yml` before making any window or launch decision**: the tree and refs come from its contents, not from command success. Windows use `wN`; browser tabs use `bN` nested under their parent:

```
- Window "Google Chrome" [ref=w2]:
  - /process: chrome.exe
  - BrowserTab "Example" [ref=b1] [selected]:
    - /url: https://example.com/
```

A field renders only when the framework reports it: a missing field means unknown, not absent. A missing expected window may be filtered: retry with `--all-windows`. Tabs are listed only while the UiPath browser extension is installed and can reach their window; `bN` addresses page content, the parent `wN` drives the browser as a desktop application. An `[extension …]`, `[file URL]`, `[requires elevation]`, `[IE mode blocked]` or `[IE protected mode]` marker, or a browser window without `BrowserTab` children: act per the [Extensions Guide](references/extensions-guide.md) before falling back to `wN`. Any other marker: act as the snapshot's own note says.

### Pre-flight (before configuring any target or writing any UIA workflow)

Capture once and read the `.yml`:

- **Present** → run the create target procedure; it attaches.
- **Absent** → launch app, then run the create target procedure.

Do not re-snapshot/poll: the create target procedure owns later capture and attach; pre-flight decides launch only. Never infer app state from `Get-Process`, `tasklist`, `ps`, WMI, window-title scraping or other OS process commands: they report processes, not UIA-visible windows, so background apps and name-mismatched binaries cause wrong launch decisions.

### Diff and close leaked windows (around runs)

Baseline **titles, `/process` values, `/url`s**, not refs: every top-level capture re-mints refs. After the run, capture again, read the new tree, and close the new entries (`uip rpa uia interact window close w3`, or `b2` for a tab) with refs from that **latest snapshot**, never via baseline refs.

---

## Capturing from Manual Test Steps

For Test Manager cases, PDDs, or written "Click/Enter/Select/Verify" steps, capture every interaction target before coding:

1. **Inventory.** Map each `Click`, `Enter`, `Type`, `Select`, `Choose`, `Verify visible`, or `Read` to **one** Object Repository element; an assertion needs the element it reads. A value the workflow reads is a `Read` even when no manual step names it (a typed value read back, a check a guide or test pattern adds): mark its element as read, so step 4 confirms its text while its screen shows the value.
2. **Group by screen state.** A batch ends at a UI advance (submit, navigation, dialog confirmation).
3. **Checklist** `manual step → element name → screen`. Lock count before app launch; later requirements add deltas only.
4. **Capture per screen**, confirming the text of every element the workflow reads before advancing ([Create Target Guide § Multi-Step UI Flows](references/uia-create-target-guide.md#multi-step-ui-flows)). Never advance with unregistered elements.
5. **Code** in step order once every row is registered. Run authoring prerequisites/project discovery now, not earlier.

Every row needs a `Descriptors` path (coded) or an Object Repository reference (XAML). Unmatched row = missed capture/obsolete step; reconcile before coding.

---

## Mandatory: Generate Targets Before Writing Any UI Code

Before any C# (`uiAutomation.Open(...)`, `Descriptors.App.Screen.Element`) or XAML (`<uix:TargetApp>`, `<uix:TargetAnchorable>`) target:

1. **Never hand-write selectors**: invalid syntax or attributes, missing `SearchSteps`/`ContentHash`/`Reference`, or the wrong element fail validation or the run. Even `<webctrl tag='BODY' />` fails without required attributes.
2. **Never infer attributes** from HTML/DOM, tags, or CSS; generate them by probing the live UI tree.
3. **Follow** the create target guide as [§ Configuring Targets](#configuring-targets-object-repository) says; never hand-edit content hashes or reference IDs in workflow XAML. Consumers attach returned final artifacts unchanged.
4. **Never replace UIA with external browser automation.** PowerShell, Selenium, Playwright, Chrome DevTools Protocol, raw DOM JavaScript, HTTP form posts, and `InvokeCode` may serve non-UI setup/diagnostics/data preparation only; never use them, DOM inspection, process lists or ad hoc scripts to explore the UI or choose targets/selectors. Visible interaction requires UIA activities or coded `uiAutomation` with Object Repository descriptors or CLI-captured selectors ([coded-authoring-guide.md § Selector-Only Targets](references/coded-authoring-guide.md#selector-only-targets-no-object-repository)).
5. **CV or semantic when selectors are not viable**: a modern `TargetAnchorable` with `SearchSteps` `TargetSearchSteps.CV` or `TargetSearchSteps.SemanticSelector`, which the create target procedure routes to itself. RDP/VDI/Citrix often need CV. Never use classic CV packages or activities (`UiPath.CV.Activities`, `UiPath.ComputerVision.Activities`, `CVScope`, `CvClick*`, `CvTypeInto*`) for new automation.

Never replace a ground-truth check with judgment, which leaves the decision unverified: shorten narration and repeated round-trips, never a correctness step.

---

## Common UIA Pitfalls

- **Invented keyboard shortcuts replacing targets.** Do not substitute `Ctrl+S`, `Alt+F4`, `Tab` or menu mnemonics for real click/type targets: guessed ones depend on focus, locale and version. Use only hotkey-only commands with no clickable surface, confirmed live.
- **Unnecessary `Delay`.** UIA activities retry their selector until their timeout. Add `Delay` only when all three hold: the wait is not for UI the next UIA activity targets; a non-retry reason exists (unanchored animation, fixed business pause, UI-invisible background job); you can explain why the built-in retry fails.
- **Unnecessary Check App State** (XAML `NCheckState`, coded `WaitState`). UIA activities wait for their target up to `Timeout` (default 30s) and fail with "element not found"; that error is the failure. Add Check App State only when absence is a legitimate state that changes what happens next, most often a popup that may appear after an action (cookie banner, "unsaved changes?"): `Timeout` set to how long it can take to show up (Check App State default: 5s), dismiss it in the "appears" branch, leave the other branch empty. Not as a guard before acting on same target, a page-load wait, an outcome check where `VerifyOptions` apply, or a not-found branch that only throws or logs, except for a run's entry precondition (signed in, start state): one check at entry, not one per step. When the found branch acts on the checked element, pass the check's `OutUiElement` to that activity's `InUiElement`. Right after a navigation, the 5s default reports "absent" while the page still loads.
- **ScreenPlay and `InjectJsScript`**: UITask/ScreenPlay is non-deterministic and slow; `InjectJsScript` only when configured UIA activities fail. Last resort: hard to debug, page-fragile, bypasses Object Repository.
- **Wrong Object Repository references**: never copy references from examples or other projects.
- **[macOS] Menu-bar click silently no-ops under `Simulate`**: `Simulate` never activates the app, so responder-dependent menu items report `disabled`. Add `NWindowOperation` `Operation="ToForeground"` before menu-bar clicks; `ActivateBefore` will not do it.
- **Session-restoring apps** (Notepad tabs, browser sessions, Office document recovery) open into restored state, with volatile titles and dialogs the capture plan does not expect. Read the baseline for restored artifacts before capturing; clear them in a workflow pre-flight step or stabilize selectors against them ([uia-improve-target-guide.md § Stabilize a window selector](references/uia-improve-target-guide.md#stabilize-a-window-selector)).
- **Re-run-hostile workflows.** A UI flow that differs on its second execution (overwrite confirmation, duplicate-record warning) fails every re-run on uncaptured dialogs, and debugging re-runs by design. Author for repeatability: neutralize side effects through non-UI steps before the UI flow, or capture the second-run branch. During the inventory, ask per step: does this behave differently on run 2? A yes adds that branch's elements to the capture checklist.
- **Per-item target in a loop matches a wrong or stale node, or none on items of another kind,** unless the item's varying value is pinned on the item/row selector through the loop variable and text that differs between kinds of item is not kept literal; an upstream search/filter does not guarantee a single runtime match ([Create Target Conditional Sections § When to parametrize](references/uia-create-target-references.md#when-to-parametrize-per-item-actions-in-a-loop)).

---

## Control-Specific Interaction Patterns

Before authoring `TypeInto`, `SelectItem`, or `Click` (coded `uiAutomation.*` too), classify the captured control; never guess then iterate live. A date/time input (type its displayed format, not the ISO `value`), a dropdown, list or combo box of any UI stack (the method follows from its `items`, never from tag or role; [references/select-item-usage-guide.md](references/select-item-usage-guide.md)), or a button disabled during async operations (`DelayBefore`/`DelayAfter`, not `Delay`): read [references/uia-elements-interaction-guide.md](references/uia-elements-interaction-guide.md) in full first. The same guide covers a selector that resolves while the interaction faults with `UI element is invalid`.

---

## Reading Values from the UI

Before capturing a target for `NGetText` or `NGetAttribute` (coded `GetText`/`GetAttribute`), read [references/get-text-usage-guide.md](references/get-text-usage-guide.md) in full. `validate` and a highlight prove the selector finds the element, never what it extracts.

- **Text check:** the create target procedure confirms what every text-reading target extracts and returns the scraping method and option that yield the text, the attribute to read with `Get Attribute` instead, or that the text is unconfirmed ([§ Confirm the text a ref extracts](references/uia-create-target-references.md#confirm-the-text-a-ref-extracts)): author the activity with them. Settle unconfirmed text before the UI leaves that page ([§ Capture Loop](references/uia-create-target-guide.md#capture-loop)).
- **Empty instance:** whenever control flow branches on emptiness, read an instance you expect to be **empty**: `Get Text` may return the accessible name (an empty Excel cell yields `A10`, not `""`).
- **A table over several pages:** Extract Table Data's `NextLink` ([ExtractData.md § Notes](activities/ExtractData.md#notes)).
- **`preview-text` outside the procedure** is for debugging an existing definition that extracts the wrong text ([get-text-usage-guide.md § 4](references/get-text-usage-guide.md#4-debug-an-existing-definition-with-preview-text)).

---

## Configuring Targets (Object Repository)

To find or create a target, read [references/uia-create-target-guide.md](references/uia-create-target-guide.md). To change an existing target: [§ Editing an Existing Target](#editing-an-existing-target).

### Multi-Step UI Flows (Advancing Application State)

Capture loop and Complete-then-advance rule: [uia-create-target-guide.md § Multi-Step UI Flows](references/uia-create-target-guide.md#multi-step-ui-flows).

### Advancing UI State

Advance live UI with `uip rpa uia interact` between captures or to reveal elements. `interact` is stateless: each verb performs one action and leaves the resulting state. It resolves refs from the **latest snapshot regardless of producer**: while the UI is unchanged, reuse refs. After an advance, old e-refs are stale and may silently resolve to newly numbered elements: take refs from a snapshot taken after it. App-level captures re-mint only `eN`; `wN`/`bN` stay valid ([cli-reference § Capture](references/cli-reference.md#capture)).

Prefer `DebuggerApi`/`Simulate` over the `HardwareEvents` default; the method an advance proves becomes the workflow's `InteractionMode` ([input-methods-guide.md § Carry the proven method into the workflow](references/input-methods-guide.md#carry-the-proven-method-into-the-workflow)). Downloads in Chrome are the exception: after a `Simulate` click starts a site's download, the next download a `Simulate` click starts from that site does not happen, as Chrome's Automatic downloads site setting applies; `DebuggerApi` and `HardwareEvents` clicks download each file.

Use every required verb (menu, re-capture the window, item; type, then Enter). `type` takes Type Into's special-key tokens (`"[d(ctrl)]a[u(ctrl)][k(del)]"` clears a field; macOS: `command`/`option` tokens, no auto-conversion). Other verbs (`select`, `hover`, `drag`, `wheel`, window, browser) and key encoding: [cli-reference.md](references/cli-reference.md) § Interact. Before new-state actions, confirm via a window re-capture or `interact screenshot w1`.

---

## Recovering a Target Whose Selector No Longer Resolves

An existing definition that stopped finding its element (not found, several matches, app changed) is repaired **in place**: read [references/uia-recover-selector-guide.md](references/uia-recover-selector-guide.md) in full and follow it. Re-running the create target procedure returns the broken entry unchanged, or leaves a duplicate Object Repository entry and orphans the reference the workflow resolves. A selector that still resolves but looks fragile needs hardening, not recovery: [§ Editing an Existing Target](#editing-an-existing-target).

---

## Editing an Existing Target

To rename, harden, parametrize, anchor, re-point or change the targeting methods of an existing target, edit it in place so it keeps its reference ID; to restore a deleted Object Repository entry that an activity still links to, re-register it. For both, read [references/uia-edit-target-guide.md](references/uia-edit-target-guide.md) and follow it.

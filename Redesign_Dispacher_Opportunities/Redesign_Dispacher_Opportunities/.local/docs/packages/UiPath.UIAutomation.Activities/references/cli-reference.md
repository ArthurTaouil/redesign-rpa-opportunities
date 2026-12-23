# UIAutomation CLI Reference

Entry: `uip rpa uia` (for example, `uip rpa uia object-repository get-apps`).

Command shapes, examples, behavior. Grep `^##`; read matching section; get flags from `<command> --help`. Top-level `uip rpa uia --help` intentionally lists no subcommands.

## Common Options

All commands accept:

| Option | Flags | Description | Required |
|--------|-------|-------------|----------|
| `project-dir` | `--project-dir <project-dir>` | Project directory. | No (default: current directory) |

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Success; for a command that processes several items, every item succeeded. |
| `1` | Failure: the command did not run, or at least one item failed. |

These commands process several items and print one result per item whatever the code, with `IsSuccess` and, for a failed item, the error in `Message`: `object-repository create-elements`, `replace-elements`, `replace-screens`, `move-elements`, `move-screens`, `link-elements`, `get-elements-xaml`; `target-anchorable resolve-defaults`, `preview-text`, `link`, `fuzzify`, `fuzzify-anchors`; `target-app resolve-defaults`. All results are printed to stdout, unless an error fails the whole batch before any item is processed (for example, an invalid option or an unreachable host); in plain output that error is printed to stderr. On `1`, the items with `IsSuccess` true are done (created, replaced, moved, linked, written, or read by `get-elements-xaml` and `preview-text`); match each result to its item and retry only the failed ones, never the whole batch.

## Remote support

`--remote` runs a command against the remote machine (robot) of the active remote session. Only the commands below accept it; every other command fails with the flag.

| Group | Accepts `--remote` | Local only |
|---|---|---|
| `snapshot`, `selector-intelligence`, `interact`, `permissions`, `extensions`, `reset` | all | none |
| `target-app` | `resolve-defaults`, `validate` | `link`, `get-definition`, `create-definition`, `update-definition` |
| `target-anchorable` | `resolve-defaults`, `validate`, `validate-anchor`, `preview-text`, `add-anchor`, `enable-steps`, `enable-anchor-steps` | `link`, `get-definition`, `create-definition`, `update-definition`, `update-anchor-definition`, `disable-steps`, `disable-anchor-steps`, `remove-anchor`, `fuzzify`, `fuzzify-anchors` |
| `object-repository`, `uip rpa indicate-*` | none | all |

When the UI to automate runs on a remote machine reached through a remote session, everything inspected and driven is there: windows, browser tabs, elements, refs, selectors, and what every screenshot shows. Never capture, highlight or interact locally during the task. For the whole task:

1. **Check the remote session first.** Before the first remote command, make sure a remote session is configured and running; if it is not, configure and start it yourself.
2. **Add `--remote` to every remote-capable command, and never to a local-only one.** A remote-capable command without `--remote` reads or drives this machine instead; a local-only command fails with the flag.
3. **Use refs only from a `snapshot capture --remote`** of the current remote state; refs from a local snapshot do not exist on the remote machine, and the other way round.
4. **Files and paths are on this machine.** The working folder, [definitions](target-definition.md), snapshot artifacts, screenshots and extracted tables are written locally, and every path the CLI prints is local. Every path passed in `--folder-path`, `--definition-file-path`, the `--*-file-path` options and inside `--refs` is local too. Only paths the remote process acts on are remote paths: an application to launch, `interact sap logon --sap-logon-path`, a file URL for `interact browser open` / `navigate`, a path typed into the remote UI.
5. **The Object Repository is local**: query and register screens and elements in the local project, without `--remote`.
6. **No indication.** `uip rpa indicate-*` clicks on this machine's screen and cannot reach the remote one. When a remote target cannot be captured, report it and ask the user.
7. **Keys follow the remote machine's OS** when typing: a Windows robot driven from a Mac takes `ctrl` / `alt`, not `command` / `option`.

## JSON input

Every option that takes JSON (`--refs`, `--targets`, `--elements`, `--screens`, `--anchors`, `--search-steps`, `--definition-file-paths`, `--reference-ids`, `--variables`) has a twin named after it with `-file-path` that reads the same JSON from a file: `--refs-file-path <path>`, `--search-steps-file-path <path>`, `--definition-file-paths-file-path <path>`, and so on.

- **One option of a pair.** Passing both fails with an error. A required pair needs one of them. To leave an optional pair out, omit both options: an empty value or an empty file fails.
- **Files.** A file is read as UTF-8, or in the encoding its byte order mark names. A relative path resolves against the current directory, and `-` is an ordinary file name, not standard input. Paths inside the JSON resolve as they do inline: against the current directory, not the folder the file is in. The JSON in a file needs no shell quoting, so use one for a long payload or one with many apostrophes.
- **Errors** name the option and, for a file, its path.

## Variables

Commands that search the live application for a selector accept `--variables <json>` or `--variables-file-path <path>` ([JSON input](#json-input)): selector variable values as a JSON object, variable name -> string value ([`variables.schema.json`](schemas/variables.schema.json)). Required whenever the parts of a selector that the command searches with store `{{variable}}` tokens: each token resolves to its value before the search. A used variable without a value (option omitted, name missing, value not valid inside a selector) fails the command. Check the schema for how the JSON must be formed. Entries the definition does not use are ignored, as are variables of steps that are disabled on the definition; definitions without variables need no `--variables`. Quote the JSON as one literal, like `--refs`.

## Search Step Names

Options that take search step names accept `Strict`, `Fuzzy`, `CV`, `Semantic`, or `Image` (case-insensitive), mapping respectively to the definition's `Selector`, `FuzzySelector`, `CV`, `SemanticSelector`, or `Image` search step.

## Object Repository

**Base command:** `uip rpa uia object-repository`

All commands accept `--output`, except `get-screen-xaml`, which prints plain text and rejects `--output` and `--output-filter`.

`get-apps`, `get-screens`, and `get-elements` print an empty list and exit zero when nothing matches; `get-elements` fails (exit `1`) when `--parent-reference-id` is not a screen or element.

### Applications

#### Create Application

Create application entry.

Syntax: `uip rpa uia object-repository create-app [options]`

```bash
# Version defaults to "1.0.0"
uip rpa uia object-repository create-app --name "My Web App"

uip rpa uia object-repository create-app --name "My Web App" --description "The main web application"

uip rpa uia object-repository create-app --name "My Web App" --version "2.0.0"
```

Notes:

- Names are unique among applications, ignoring case: an application with the same name fails the command with its reference ID in `Message`. Use that application instead.

#### Get Applications

Get all applications.

```bash
uip rpa uia object-repository get-apps [options]
```

Only common options.

```bash
uip rpa uia object-repository get-apps

uip rpa uia object-repository get-apps --project-dir "C:/MyProject"
```

#### Get Application

Get application by reference ID.

Syntax: `uip rpa uia object-repository get-app [options]`

```bash
uip rpa uia object-repository get-app --reference-id "app-123"
```

#### Delete Application

Delete application entry.

Syntax: `uip rpa uia object-repository delete-app [options]`

```bash
uip rpa uia object-repository delete-app --reference-id "app-123"
uip rpa uia object-repository delete-app --reference-id "app-123" --recursive
```

Notes:

- Deleting an application also needs to delete all of its screens and their elements, so an application with screens (`HasScreens` true in `get-apps` / `get-app`) is only deleted when `--recursive` is passed.

### Screens

#### Create Screen

Create screen entry from definition file.

Syntax: `uip rpa uia object-repository create-screen [options]`

```bash
# --app-reference-id is required; create the application first with create-app
uip rpa uia object-repository create-screen --definition-file-path "path/to/login.json" --app-reference-id "app-123"
```

Notes:

- The screen stores the definition's input mode (`target-app update-definition --input-mode`), if any; `link-screen` applies it.
- Names are unique among the screens of an application, ignoring case: a screen with the definition's name fails the command with its reference ID in `Message`. Use that screen, or replace it by passing that reference ID to `replace-screens`.

#### Get Screens

Get screens, optionally filtered.

Syntax: `uip rpa uia object-repository get-screens [options]`

```bash
uip rpa uia object-repository get-screens

# Filter by definition file's window selector
uip rpa uia object-repository get-screens --definition-file-path "path/to/definition.json"

uip rpa uia object-repository get-screens --app-reference-id "app-123"
```

#### Get Screen

Get screen by reference ID.

Syntax: `uip rpa uia object-repository get-screen [options]`

```bash
uip rpa uia object-repository get-screen --reference-id "screen-456"
```

#### Get Screen XAML

Get screen's XAML representation.

Syntax: `uip rpa uia object-repository get-screen-xaml [options]`

```bash
uip rpa uia object-repository get-screen-xaml --reference-id "screen-456"
```

#### Delete Screen

Delete screen entry.

Syntax: `uip rpa uia object-repository delete-screen [options]`

```bash
uip rpa uia object-repository delete-screen --reference-id "screen-456"
uip rpa uia object-repository delete-screen --reference-id "screen-456" --recursive
```

Notes:

- Deleting a screen also needs to delete all of its elements, so a screen with elements (`HasChildElements` true in `get-screens` / `get-screen`) is only deleted when `--recursive` is passed.

### Elements

#### Create Elements

Create multiple element entries under given screen or element in single batch.

Syntax: `uip rpa uia object-repository create-elements [options]`

`--elements <json>`: one `{definitionFilePath?, name?, description?}` entry per element, with `definitionFilePath`, `name`, or both. Full schema: [create-elements.schema.json](schemas/create-elements.schema.json).

```bash
uip rpa uia object-repository create-elements \
  --parent-reference-id "screen-456" \
  --elements "[{'definitionFilePath':'path/to/username.json'},{'definitionFilePath':'path/to/password.json','name':'Password','description':'The password field'}]"

# Container: element without target, holding other elements
uip rpa uia object-repository create-elements \
  --parent-reference-id "screen-456" \
  --elements "[{'name':'Login Form','description':'The username and password fields'}]"

# Elements read from a file: no shell quoting
uip rpa uia object-repository create-elements \
  --parent-reference-id "screen-456" \
  --elements-file-path "path/to/elements.json"
```

Notes:

- `--parent-reference-id` takes a screen or an element at any nesting level.
- A `name` or `description` next to `definitionFilePath` is used instead of the definition's.
- An element created without `definitionFilePath` is a container: it has no target, only holds other elements and cannot be linked to an activity. `get-element-definition` and `get-elements-xaml` do not find it.
- Names are unique among the elements directly under one parent, ignoring case: an entry whose name an element there already has, including one an earlier entry of the same call created, fails with that element's reference ID in `Message`. Use that element, or replace it by passing that reference ID to `replace-elements`.

#### Get Elements

Get child elements of given screen or element.

Syntax: `uip rpa uia object-repository get-elements [options]`

```bash
uip rpa uia object-repository get-elements --parent-reference-id "screen-456" --recursive
uip rpa uia object-repository get-elements --parent-reference-id "elem-789"
```

Notes:

- `--parent-reference-id` takes a screen or an element at any nesting level.
- Without `--recursive`, only the direct children are listed. With `--recursive`, all nested elements are listed in one call, each parent before its children.
- Each element reports its `ParentReferenceId` and `HasChildElements`. Elements without target (containers) are listed with an empty `Target` (`"Target": {}` in JSON).

#### Get Element

Get element by reference ID.

Syntax: `uip rpa uia object-repository get-element [options]`

```bash
uip rpa uia object-repository get-element --reference-id "elem-789"
```

#### Get Elements XAML

Get XAML representation of multiple elements in single batch.

Syntax: `uip rpa uia object-repository get-elements-xaml [options]`

`--reference-ids <json>`: JSON array of the element reference IDs.

```bash
uip rpa uia object-repository get-elements-xaml --reference-ids "['elem-789','elem-012']"
```

#### Delete Element

Delete element entry.

Syntax: `uip rpa uia object-repository delete-element [options]`

```bash
uip rpa uia object-repository delete-element --reference-id "elem-789"
uip rpa uia object-repository delete-element --reference-id "elem-789" --recursive
```

Notes:

- Deleting an element also needs to delete all elements nested under it, so an element with child elements (`HasChildElements` true) is only deleted when `--recursive` is passed.

#### Replace Elements

Replace multiple elements from definition files in single batch.

Syntax: `uip rpa uia object-repository replace-elements [options]`

`--elements <json>`: one `{referenceId, definitionFilePath}` entry per element. Full schema: [replace-elements.schema.json](schemas/replace-elements.schema.json).

```bash
uip rpa uia object-repository replace-elements \
  --elements "[{'referenceId':'elem-789','definitionFilePath':'path/to/username.json'}]"

uip rpa uia object-repository replace-elements \
  --elements "[{'referenceId':'elem-789','definitionFilePath':'path/to/username.json'},{'referenceId':'elem-012','definitionFilePath':'path/to/password.json'}]"
```

Notes:

- An element whose `Type` is `Container`, `None` or missing gets the target's element type as its `Type`; any other element keeps its `Type`.
- Elements nested under a replaced element are not changed; each keeps its own target.
- The element takes the definition's name. A name another element under the same parent already has, ignoring case, including one an earlier entry of the same call gave, fails the entry with that element's reference ID in `Message`. Keeping the element's own name, or changing only its case, never fails.

Replacing an element with its own definition recovers stale or empty coded descriptors while keeping the reference ID: [coded-authoring-guide.md § Step 1](coded-authoring-guide.md).

#### Move Elements

Move elements, with the elements nested under them, under another screen or element in single batch.

Syntax: `uip rpa uia object-repository move-elements [options]`

`--elements <json>`: one `{referenceId, parentReferenceId}` entry per element, `parentReferenceId` being the screen or element to move it under. Full schema: [move-elements.schema.json](schemas/move-elements.schema.json).

```bash
# Group two elements under a container element made with create-elements
uip rpa uia object-repository move-elements \
  --elements "[{'referenceId':'elem-789','parentReferenceId':'elem-345'},{'referenceId':'elem-012','parentReferenceId':'elem-345'}]"

# Back to the top level of a screen, of this application or another one
uip rpa uia object-repository move-elements \
  --elements "[{'referenceId':'elem-789','parentReferenceId':'scr-456'}]"
```

Notes:

- The element keeps its reference ID, name and target, and the elements nested under it move with it. Activities linked to it or to an element nested under it keep working.
- A target keeps the scope selector copied from the window selector of its former screen. After a move to a screen with another window selector, update the moved targets: [object-repository-guide.md § Move elements or screens](object-repository-guide.md#move-elements-or-screens).
- The new parent is a screen, of any application, or an element under a screen. An application or the element itself, or an element nested under it, fails the entry.
- An element already under the new parent succeeds without changes.
- The entries run in order. A name another element under the new parent already has, ignoring case, including one an earlier entry of the same call moved there, fails the entry with that element's reference ID in `Message`; rename one of the two with `replace-elements`, then move it.
- Coded workflows reach an element through its path (`Descriptors.<App>.<Screen>.<Element>`), which a move changes: re-read `ObjectRepository.cs` after the next `uip rpa validate` and update the call sites ([coded-authoring-guide.md § Step 1](coded-authoring-guide.md)).

#### Replace Screens

Replace multiple screens from definition files in single batch.

Syntax: `uip rpa uia object-repository replace-screens [options]`

`--screens <json>`: one `{referenceId, definitionFilePath}` entry per screen. Full schema: [replace-screens.schema.json](schemas/replace-screens.schema.json).

```bash
uip rpa uia object-repository replace-screens \
  --screens "[{'referenceId':'scr-456','definitionFilePath':'path/to/window.json'}]"
```

Notes:

- Each screen takes the input mode of its definition (`target-app update-definition --input-mode`); a definition without one removes the screen's.
- The screen takes the definition's name. A name another screen of the same application version already has, ignoring case, including one an earlier entry of the same call gave, fails the entry with that screen's reference ID in `Message`. Keeping the screen's own name, or changing only its case, never fails.

#### Move Screens

Move screens, with their elements, under another application in single batch.

Syntax: `uip rpa uia object-repository move-screens [options]`

`--screens <json>`: one `{referenceId, parentReferenceId}` entry per screen, `parentReferenceId` being the reference ID of the application to move it to (as printed by `get-apps`). Full schema: [move-screens.schema.json](schemas/move-screens.schema.json).

```bash
uip rpa uia object-repository move-screens \
  --screens "[{'referenceId':'scr-456','parentReferenceId':'app-123'}]"
```

Notes:

- The screen keeps its reference ID, name and definition, and its elements move with it. Activities linked to the screen or to its elements keep working.
- The new parent must be an application, as `get-apps` lists it: any other entry fails the entry.
- A screen already in the application succeeds without changes.
- The entries run in order. A name another screen of the application already has, ignoring case, including one an earlier entry of the same call moved there, fails the entry with that screen's reference ID in `Message`; rename one of the two with `replace-screens`, then move it.
- Coded workflows reach a screen and its elements through their path (`Descriptors.<App>.<Screen>`), which a move changes: re-read `ObjectRepository.cs` after the next `uip rpa validate` and update the call sites ([coded-authoring-guide.md § Step 1](coded-authoring-guide.md)).

### Linking

#### Link Elements

Link one or more elements to activities in XAML workflow.

Syntax: `uip rpa uia object-repository link-elements [options]`

`--elements <json>`: one `{workflowFilePath, activityId, referenceId, targetProperty?}` entry per (activity, element) pair. Full schema: [link-elements.schema.json](schemas/link-elements.schema.json).

```bash
# targetProperty defaults to "Target"
uip rpa uia object-repository link-elements \
  --elements "[{'workflowFilePath':'<PROJECT_DIR>/Main.xaml','activityId':'act-123','referenceId':'elem-789'}]"

# Per-entry target properties and workflow paths
uip rpa uia object-repository link-elements \
  --elements "[{'workflowFilePath':'<PROJECT_DIR>/Main.xaml','activityId':'act-123','referenceId':'elem-789','targetProperty':'Target'},{'workflowFilePath':'<PROJECT_DIR>/Main.xaml','activityId':'act-456','referenceId':'elem-012','targetProperty':'SearchedElement.Target'}]"
```

Notes:

- Only elements with a target can be linked; an element without target (empty `Target` in `get-elements`), or whose target has no targeting methods (`SearchSteps: None`), is reported as an error.

#### Link Screen

Link screen to activity in XAML workflow.

Syntax: `uip rpa uia object-repository link-screen [options]`

```bash
uip rpa uia object-repository link-screen \
  --workflow-file-path "<PROJECT_DIR>/Main.xaml" \
  --activity-id "act-456" \
  --reference-id "screen-789"

# Simulate input on the activity, whatever the screen stores
uip rpa uia object-repository link-screen \
  --workflow-file-path "<PROJECT_DIR>/Main.xaml" \
  --activity-id "act-456" \
  --reference-id "screen-789" \
  --input-mode Simulate
```

Notes:

- The input mode stored on the screen is applied to the Use Application/Browser activity; without one, the activity keeps its own.
- `--input-mode` (values as in [`target-app update-definition`](#update-definition-1)) is applied instead, and the screen keeps its stored mode; `--input-mode None` keeps the activity's own.
- A changed input mode is reported: `The activity's input mode changed from 'Simulate' to 'HardwareEvents'.`

### Definitions

#### Get Element Definition

Get element definition.

Syntax: `uip rpa uia object-repository get-element-definition [options]`

```bash
uip rpa uia object-repository get-element-definition \
  --definition-file-path "path/to/target.json" \
  --reference-id "elem-789"

# Replace a definition file written earlier
uip rpa uia object-repository get-element-definition \
  --definition-file-path "path/to/target.json" \
  --reference-id "elem-789" \
  --overwrite
```

Notes:

- Writes the definition file; an existing file at `--definition-file-path` is refused unless `--overwrite` is given.

#### Get Screen Definition

Get screen definition.

Syntax: `uip rpa uia object-repository get-screen-definition [options]`

```bash
uip rpa uia object-repository get-screen-definition \
  --definition-file-path "path/to/target.json" \
  --reference-id "screen-456"

# Replace a definition file written earlier
uip rpa uia object-repository get-screen-definition \
  --definition-file-path "path/to/target.json" \
  --reference-id "screen-456" \
  --overwrite
```

Notes:

- Writes the definition file; an existing file at `--definition-file-path` is refused unless `--overwrite` is given.

## Target Anchorable

**Base command:** `uip rpa uia target-anchorable`

All commands accept `--output`.

### Link

Link one or more target anchorable definition files to activities in XAML workflow.

Syntax: `uip rpa uia target-anchorable link [options]`

`--targets <json>`: one `{workflowFilePath, activityId, definitionFilePath, targetProperty?}` entry per (activity, definition) pair. Full schema: [link-targets.schema.json](schemas/link-targets.schema.json).

```bash
uip rpa uia target-anchorable link \
  --targets "[{'workflowFilePath':'<PROJECT_DIR>/Main.xaml','activityId':'act-123','definitionFilePath':'path/to/target.json'}]"

# Per-entry target properties and workflow paths
uip rpa uia target-anchorable link \
  --targets "[{'workflowFilePath':'<PROJECT_DIR>/Main.xaml','activityId':'act-123','definitionFilePath':'path/to/t1.json'},{'workflowFilePath':'<PROJECT_DIR>/Main.xaml','activityId':'act-456','definitionFilePath':'path/to/t2.json','targetProperty':'SearchedElement.Target'}]"
```

### Get Definition

Get target anchorable definition.

Syntax: `uip rpa uia target-anchorable get-definition [options]`

```bash
uip rpa uia target-anchorable get-definition \
  --definition-file-path "path/to/target.json" \
  --activity-id "act-1" \
  --workflow-file-path "<PROJECT_DIR>/workflows/Main.xaml"

uip rpa uia target-anchorable get-definition \
  --definition-file-path "path/to/target.json" \
  --activity-id "act-1" \
  --workflow-file-path "<PROJECT_DIR>/workflows/Main.xaml" \
  --target-property "SearchedElement.Target"

# Replace a definition file written earlier
uip rpa uia target-anchorable get-definition \
  --definition-file-path "path/to/target.json" \
  --activity-id "act-1" \
  --workflow-file-path "<PROJECT_DIR>/workflows/Main.xaml" \
  --overwrite
```

Notes:

- Writes the definition file; an existing file at `--definition-file-path` is refused unless `--overwrite` is given.

### Validate

Validate target anchorable definition against live application. Probes live UI for target and its anchors, reports whether it matched. On match, saves screenshot with matched element highlighted next to the definition, as `<definition name>-screenshot.jpg`, and prints its path. Works for both selector-based and Computer Vision (CV) definitions. Exits `0` only on match. A no-match (not found, found but not visible, several matches, `--step` not configured) exits `1` with that result as its error; a search that hits an error (e.g., a targeting method that cannot run) exits `1` and prints that error instead.

Syntax: `uip rpa uia target-anchorable validate [options]`

`--step <step>` validates one targeting method on its own instead of the whole target; takes a [search step name](#search-step-names). The definition is restricted to that step in memory only, so the other enabled methods cannot mask the outcome and the file is not modified. The screenshot is saved as `<definition name>-<step>-screenshot.jpg`, step in lowercase (e.g. `target-strict-screenshot.jpg`, `target-cv-screenshot.jpg`), so validating one method does not replace the screenshot of another. A step that is not enabled on the definition reports `The '<method>' step is not configured on this target, so it could not be validated.`

`--full-screen` widens the screenshot from the matched element and its immediate surroundings to the whole application.

`--ignore-anchors` validates the target without its anchors, dropped in memory only (the file is not modified): shows whether the target is found, and unique, on its own; a target that needs its anchors to tell several matches apart reports the multiple matches. Combines with `--step`. Without it, the anchors take part in the search as they do at runtime.

`--variables <json>` supported ([Variables](#variables)); needed for tokens in the selectors used. With `--step`, only the variables of that step are required, together with those of the window selector and of the anchors. With `--ignore-anchors`, the variables of the anchors are not required.

```bash
uip rpa uia target-anchorable validate \
  --definition-file-path "path/to/target.json"

# Whole application instead of just the match and its surroundings
uip rpa uia target-anchorable validate \
  --definition-file-path "path/to/target.json" \
  --full-screen

# The target alone, without its anchors
uip rpa uia target-anchorable validate \
  --definition-file-path "path/to/target.json" \
  --ignore-anchors

# Definition storing {{productName}}: supply the value it resolves to
uip rpa uia target-anchorable validate \
  --definition-file-path "path/to/target.json" \
  --variables "{'productName':'Wireless Mouse M185'}"
```

### Validate Anchor

Validate one anchor of target anchorable definition against live application, on its own: the anchor at `--index` (0..3) is searched with its own targeting methods inside the target's window selector, without the target. Reports whether it matched. On match, saves screenshot with matched anchor highlighted next to the definition, in a file of its own per anchor and step, so it does not replace the `validate` screenshot, and prints its path. The file is not modified. An index with no anchor fails, naming how many anchors the definition has. A no-match and a search error exit `1`, as for [Validate](#validate).

Syntax: `uip rpa uia target-anchorable validate-anchor [options]`

`--step <step>` validates one targeting method of the anchor on its own; takes a [search step name](#search-step-names). Anchors have no semantic targeting method, so `Semantic` is rejected. A step that is not enabled on the anchor reports `The '<method>' step is not configured on this anchor, so it could not be validated.`

`--full-screen` widens the screenshot to the whole application, as for [Validate](#validate).

`--variables <json>` supported ([Variables](#variables)); only the variables of the window selector and of the validated anchor (with `--step`, of that step) are required.

An anchor that is not unique on its own reports the multiple matches, even when the target's position tells them apart at runtime; `validate` checks the target together with its anchors.

```bash
uip rpa uia target-anchorable validate-anchor \
  --definition-file-path "path/to/target.json" \
  --index 0

# Only the fuzzy selector of the second anchor
uip rpa uia target-anchorable validate-anchor \
  --definition-file-path "path/to/target.json" \
  --index 1 \
  --step fuzzy
```

### Preview Text

Extract text a Get Text activity would return for one or more target anchorable definitions. Searches each target against live application, scrapes its text — same as Studio's Preview Extraction option. Prints extracted text per definition; an element with no text succeeds and reports an empty extraction. Entries are processed independently — failure on one entry does not abort others.

Syntax: `uip rpa uia target-anchorable preview-text [options]`

`--targets <json>`: one `{definitionFilePath, scrapingMethod, allowFormatting, ignoreHiddenText}` entry per definition; only `definitionFilePath` is required. Full schema: [preview-text-targets.schema.json](schemas/preview-text-targets.schema.json).

`--variables <json>` supported ([Variables](#variables)); needed for tokens in the selectors used. One object serves every entry.

`scrapingMethod`: `Default` (when omitted), `TextAttribute`, `Native`, `Fulltext`, `OCR`. `allowFormatting` keeps the text's formatting, with `Native` only; `ignoreHiddenText` skips text that is not visible, with `Fulltext` only: the Get Text activity applies each option with that method alone. Any other combination, `Default` included, fails the command before any target is searched.

```bash
uip rpa uia target-anchorable preview-text \
  --targets "[{'definitionFilePath':'path/to/target.json'}]"

# Several definitions, each with its own scraping method
uip rpa uia target-anchorable preview-text \
  --targets "[{'definitionFilePath':'path/to/t1.json'},{'definitionFilePath':'path/to/t2.json','scrapingMethod':'Fulltext'}]"

# Skip hidden text
uip rpa uia target-anchorable preview-text \
  --targets "[{'definitionFilePath':'path/to/target.json','scrapingMethod':'Fulltext','ignoreHiddenText':true}]"

# Definition storing {{productName}}: supply the value it resolves to
uip rpa uia target-anchorable preview-text \
  --targets "[{'definitionFilePath':'path/to/target.json'}]" \
  --variables "{'productName':'Wireless Mouse M185'}"
```

### Create Definition

Create target anchorable definition file without the live application, from the search step values given. For an application that can be captured, [`resolve-defaults`](#resolve-defaults) generates the definition from the live element instead.

Syntax: `uip rpa uia target-anchorable create-definition [options]`

`--name` (required), `--description` and `--activity-type` ([values](selection-activity-types.md)) are written as by [`update-definition`](#update-definition).

The scope selector comes from exactly one of `--window-definition-file-path` (a target app definition whose selector is used, `{{variable}}` tokens included, as for `resolve-defaults`) and `--scope-selector` (the scope selector itself).

`--search-steps <json>` (required) names the steps to enable, each with its value: `strictSelector` or `fuzzySelector`, and `semantic`. The selectors are relative to the window, like the values of `update-definition`. `cv` and `image` need the live element and fail the command; add `cv` with [`enable-steps`](#enable-steps) once the application can be captured. Full schema: [search-steps.schema.json](schemas/search-steps.schema.json).

`--screenshot-file-path <path>` (optional) stores an image file (PNG, JPEG, GIF or BMP) as the informative screenshot of the element, the picture Studio shows for it. The image is copied into the project. A relative path resolves against the current directory.

```bash
# Element created without the application
uip rpa uia target-anchorable create-definition \
  --definition-file-path "path/to/target.json" \
  --window-definition-file-path "path/to/window.json" \
  --name "Login Button" \
  --activity-type "Click" \
  --search-steps "{'strictSelector':{'value':'<ctrl name=\'Login\' role=\'button\' />'}}"

# Window selector given directly; fuzzy selector with a semantic description
uip rpa uia target-anchorable create-definition \
  --definition-file-path "path/to/target.json" \
  --scope-selector "<html app='msedge.exe' title='Orders*' />" \
  --name "Search Box" \
  --search-steps "{'fuzzySelector':{'value':'<webctrl tag=\'INPUT\' aaname=\'Search\' matching:aaname=\'fuzzy\' fuzzylevel:aaname=\'0.7\' />'},'semantic':{'value':'the search box at the top of the page'}}"
```

Notes:

- Whether the selectors find the element is not checked; run [`validate`](#validate) once the application is available.
- Writes the definition file; an existing file at `--definition-file-path` is refused unless `--overwrite` is given.
- `--scope-selector` and the `--search-steps` values accept variables written as `{{variable}}` ([selector-variables.md](selector-variables.md)).

### Update Definition

Update target anchorable definition file. Only provided options updated; omitted unchanged.

Syntax: `uip rpa uia target-anchorable update-definition [options]`

`--search-steps <json>` sets new values on search steps already enabled on the target: `strictSelector`, `fuzzySelector`, `semantic`, `cv`, `image`. Provide only the steps to change, for example `{'strictSelector':{'value':'<selector xml>'},'cv':{'text':'OK','occurrence':1,'accuracy':0.9}}`. A step that is not enabled fails the command; turn steps on and off with [`enable-steps`](#enable-steps) and [`disable-steps`](#disable-steps). Setting a `semantic` value also sets its find method to `Image`. Only one of `strictSelector` and `fuzzySelector` is ever enabled, so naming both fails with `Only one of 'strictSelector' and 'fuzzySelector' can be specified; they are mutually exclusive.` To leave the search steps unchanged, omit both `--search-steps` and `--search-steps-file-path`: an empty value fails. Full schema: [search-steps.schema.json](schemas/search-steps.schema.json).

```bash
# Update the name and strict selector
uip rpa uia target-anchorable update-definition \
  --definition-file-path "path/to/target.json" \
  --name "Login Button" \
  --search-steps "{'strictSelector':{'value':'<wnd cls=\'LoginForm\' /><ctrl name=\'Login\' role=\'button\' />'}}"

uip rpa uia target-anchorable update-definition \
  --definition-file-path "path/to/target.json" \
  --scope-selector "<wnd cls='LoginForm' />" \
  --activity-type "Click"

uip rpa uia target-anchorable update-definition \
  --definition-file-path "path/to/target.json" \
  --search-steps "{'semantic':{'value':'the primary Login button below the password field'}}"

# Search step values read from a file
uip rpa uia target-anchorable update-definition \
  --definition-file-path "path/to/target.json" \
  --search-steps-file-path "path/to/search-steps.json"
```

Notes:

- Changes the existing definition file in place; takes no `--overwrite`.
- `--scope-selector` and the `--search-steps` values accept variables written as `{{variable}}` ([selector-variables.md](selector-variables.md)).

### Enable Steps

Turn search steps on for target anchorable definition. A step given values takes them as-is; a step given none has them generated from the live element.

Syntax: `uip rpa uia target-anchorable enable-steps [options]`

`--search-steps <json>` (required) names the steps to enable, each with optional values, for example `{'cv':{}}` or `{'fuzzySelector':{'value':'<selector xml>'}}`. Full schema: [search-steps.schema.json](schemas/search-steps.schema.json).

`--variables <json>` supported ([Variables](#variables)); needed for tokens in the selectors used. Required only when enabling a search step would trigger a live search and the existing selectors use tokens.

```bash
# Switch from the strict selector to a fuzzy one with an explicit value (strict is turned off after enabling fuzzy)
uip rpa uia target-anchorable enable-steps \
  --definition-file-path "path/to/target.json" \
  --search-steps "{'fuzzySelector':{'value':'<ctrl name=\'Login\' role=\'button\' />'}}"

# Convert the strict selector to a fuzzy one, without searching (strict is turned off after enabling fuzzy)
uip rpa uia target-anchorable enable-steps \
  --definition-file-path "path/to/target.json" \
  --search-steps "{'fuzzySelector':{}}"

# Add computer vision from the live element, overriding the text it matches
uip rpa uia target-anchorable enable-steps \
  --definition-file-path "path/to/target.json" \
  --search-steps "{'cv':{'text':'Login'}}"

# Definition storing {{productName}}: supply the value the live search resolves it to
uip rpa uia target-anchorable enable-steps \
  --definition-file-path "path/to/target.json" \
  --search-steps "{'semantic':{}}" \
  --variables "{'productName':'Wireless Mouse M185'}"
```

Notes:

- A step that is already enabled is left as it is, and values given for it are ignored; the other steps are still enabled. Change the values of an enabled step with [`update-definition`](#update-definition).
- Generating values needs the live element. The command finds it itself, from the definition's scope selector, so no snapshot is needed, but the application must be open. The element is searched with the definition as it was before the command; not finding it fails the command. A `strictSelector` or `fuzzySelector` given no value is instead converted from the other selector when that one is enabled, without a live search.
- `cv` and `image` are always generated from the live element; values given are applied on top.
- `strictSelector` and `fuzzySelector` are mutually exclusive: enabling one turns the other off, and naming both fails.
- Changes the existing definition file in place; takes no `--overwrite`.

### Disable Steps

Turn search steps off on target anchorable definition.

Syntax: `uip rpa uia target-anchorable disable-steps [options]`

`--search-steps <json>` (required) is a JSON array of the [search step names](#search-step-names) to disable, for example `['CV','Image']`.

```bash
uip rpa uia target-anchorable disable-steps \
  --definition-file-path "path/to/target.json" \
  --search-steps "['CV','Image']"

# Replace the strict selector with computer vision: enable the new step first, then drop the old one
uip rpa uia target-anchorable enable-steps \
  --definition-file-path "path/to/target.json" \
  --search-steps "{'cv':{}}"
uip rpa uia target-anchorable disable-steps \
  --definition-file-path "path/to/target.json" \
  --search-steps "['Strict']"
```

Notes:

- A step that is not enabled is skipped.
- At least one valid step must remain enabled, else the command fails.
- A disabled step's values are removed from the definition: its selector, CV text, accuracy and occurrence, semantic description, or image accuracy and occurrence. Enabling it again does not bring them back.
- Changes the existing definition file in place; takes no `--overwrite`.

### Resolve Defaults

Resolve target anchorable definitions from snapshot refs (`w*`/`b*`/`e*`) or CV refs (`cve*` element / `cvw*` word); write one definition file per entry. CV refs resolve into CV-based definitions. Ref kinds can mix in one call; failures reported per entry. Each entry may also carry `name`/`description`, written to the created definition's metadata immediately (CV refs no longer default `name` to the application's name — set it explicitly if wanted).

Syntax: `uip rpa uia target-anchorable resolve-defaults [options]`

`--refs <json>`: one entry per element, each with `definitionFilePath` plus `ref` or `semanticDescription`, and optional `activityType` ([values](selection-activity-types.md)), `name`, `description`. Full schema: [target-anchorable-refs.schema.json](schemas/target-anchorable-refs.schema.json).

`--variables <json>` supported ([Variables](#variables)); needed for tokens in the window definition's `Selector`. The created definitions keep the `{{variable}}` tokens of the scope selector.

`--window-ref` is required for CV refs (`cve*`/`cvw*`) and for entries with a semantic description

```bash
uip rpa uia target-anchorable resolve-defaults \
  --refs "[{'ref':'e42','definitionFilePath':'path/to/target.json','activityType':'Click'}]" \
  --window-definition-file-path "path/to/window.json" \
  --window-ref "w1"

# Per-entry activity types
uip rpa uia target-anchorable resolve-defaults \
  --refs "[{'ref':'e28','definitionFilePath':'path1.json','activityType':'Click'},{'ref':'e30','definitionFilePath':'path2.json','activityType':'TypeInto'}]" \
  --window-definition-file-path "path/to/window.json"

# Per-entry name/description, set on creation
uip rpa uia target-anchorable resolve-defaults \
  --refs "[{'ref':'e28','definitionFilePath':'path1.json','activityType':'Click','name':'Login Button','description':'Button that submits the login form'}]" \
  --window-definition-file-path "path/to/window.json"

# CV refs picked from cv-tree.yml (requires prior `snapshot capture --type cv`)
uip rpa uia target-anchorable resolve-defaults \
  --refs "[{'ref':'cve4','definitionFilePath':'path1.json','activityType':'Click'},{'ref':'cvw3','definitionFilePath':'path2.json','activityType':'CheckElement'}]" \
  --window-definition-file-path "path/to/window.json" \
  --window-ref "w1"

# From semantic description (no element ref needed): semantic-selector-only target.
uip rpa uia target-anchorable resolve-defaults \
  --refs "[{'definitionFilePath':'path/to/target.json','activityType':'Click','semanticDescription':'the submit button'}]" \
  --window-definition-file-path "path/to/window.json" \
  --window-ref "w1"

# Window selector storing {{customerName}}: supply the value it resolves to
uip rpa uia target-anchorable resolve-defaults \
  --refs "[{'ref':'e42','definitionFilePath':'path/to/target.json','activityType':'Click'}]" \
  --window-definition-file-path "path/to/window.json" \
  --variables "{'customerName':'Contoso'}"

# Entries read from a file: no shell quoting
uip rpa uia target-anchorable resolve-defaults \
  --refs-file-path "path/to/refs.json" \
  --window-definition-file-path "path/to/window.json"

# Replace definition files written earlier
uip rpa uia target-anchorable resolve-defaults \
  --refs "[{'ref':'e42','definitionFilePath':'path/to/target.json','activityType':'Click'}]" \
  --window-definition-file-path "path/to/window.json" \
  --overwrite
```

> **Tip:** Inline JSON with Windows `C:\…` paths fails: `\U` etc. are invalid JSON escapes. Use forward slashes (`C:/Users/...`) inside JSON, inline or in a file. Same applies to `--elements` / `--targets` on link commands.

Notes:

- An existing file at an entry's `definitionFilePath` is refused unless `--overwrite` is given.

### Add Anchor

Resolve anchor element from default or CV snapshot ref, append to target anchorable definition. Target anchorable holds up to four anchors (slots `0..3`); new anchor written to next free slot, command returns that slot index.

Syntax: `uip rpa uia target-anchorable add-anchor [options]`

`--variables <json>` supported ([Variables](#variables)); needed for tokens in the selectors used.

```bash
uip rpa uia target-anchorable add-anchor \
  --element-ref "e28" \
  --window-ref "w1" \
  --definition-file-path "path/to/target.json"

uip rpa uia target-anchorable add-anchor \
  --element-ref "e28" \
  --window-ref "w1" \
  --definition-file-path "path/to/target.json" \
  --name "TitleBar" \
  --description "The window title bar"

# CV anchor from word ref (requires prior `snapshot capture --type cv`)
uip rpa uia target-anchorable add-anchor \
  --element-ref "cvw3" \
  --window-ref "w1" \
  --definition-file-path "path/to/target.json" \
  --name "SubmitLabel" \
  --description "The static 'Submit' caption next to the button"

# Target storing {{productName}}: supply the value it resolves to
uip rpa uia target-anchorable add-anchor \
  --element-ref "e28" \
  --window-ref "w1" \
  --definition-file-path "path/to/target.json" \
  --variables "{'productName':'Wireless Mouse M185'}"
```

Notes:

- A target on a strict selector is converted to a fuzzy selector before the anchor is attached; a strict selector ignores anchors. Its `Hint` then reports the conversion.
- Changes the existing definition file in place; takes no `--overwrite`.

### Remove Anchor

Remove anchor at given index from target anchorable definition. Metadata slots shift down to stay aligned with remaining anchors.

Syntax: `uip rpa uia target-anchorable remove-anchor [options]`

```bash
uip rpa uia target-anchorable remove-anchor \
  --definition-file-path "path/to/target.json" \
  --index 0
```

Notes:

- Removing the last anchor of a target on a fuzzy selector converts that selector to a strict one, the reverse of [`add-anchor`](#add-anchor). Its `Hint` then reports the conversion.
- Changes the existing definition file in place; takes no `--overwrite`.

### Update Anchor Definition

Update anchor properties at given index on target anchorable definition. Only provided options updated; omitted unchanged.

Syntax: `uip rpa uia target-anchorable update-anchor-definition [options]`

`--search-steps <json>` has the same shape and rules as [`update-definition`'s](#update-definition), checked against the anchor's own steps, except `semantic` is not supported on anchors. Full schema: [anchor-search-steps.schema.json](schemas/anchor-search-steps.schema.json).

```bash
# Rename an anchor and tweak its description
uip rpa uia target-anchorable update-anchor-definition \
  --definition-file-path "path/to/target.json" \
  --index 0 \
  --name "TitleBar" \
  --description "The window title bar"

# Replace the anchor's strict selector
uip rpa uia target-anchorable update-anchor-definition \
  --definition-file-path "path/to/target.json" \
  --index 1 \
  --search-steps "{'strictSelector':{'value':'<ctrl name=\'OK\' role=\'button\' />'}}"

# Update CV anchor's text; pick second on-screen occurrence
uip rpa uia target-anchorable update-anchor-definition \
  --definition-file-path "path/to/target.json" \
  --index 2 \
  --search-steps "{'cv':{'text':'Submit','occurrence':2}}"
```

Notes:

- Changes the existing definition file in place; takes no `--overwrite`.

### Enable Anchor Steps

Turn search steps on for the anchor at given index on target anchorable definition.

Syntax: `uip rpa uia target-anchorable enable-anchor-steps [options]`

`--search-steps <json>` (required) names the steps to enable, each with optional values. Full schema: [anchor-search-steps.schema.json](schemas/anchor-search-steps.schema.json).

`--variables <json>` supported ([Variables](#variables)); needed for tokens in the selectors.

```bash
# Add computer vision to the anchor, regenerated from the snapshot
uip rpa uia target-anchorable enable-anchor-steps \
  --definition-file-path "path/to/target.json" \
  --index 0 \
  --search-steps "{'cv':{}}"
```

Notes:

- Same rules as [`enable-steps`](#enable-steps), applied to the anchor's own steps. Change the values of a step already enabled on the anchor with [`update-anchor-definition`](#update-anchor-definition).
- `semantic` is not supported on anchors.
- Changes the existing definition file in place; takes no `--overwrite`.

### Disable Anchor Steps

Turn search steps off on the anchor at given index on target anchorable definition.

Syntax: `uip rpa uia target-anchorable disable-anchor-steps [options]`

`--search-steps <json>` (required) is a JSON array of the [search step names](#search-step-names) to disable.

```bash
uip rpa uia target-anchorable disable-anchor-steps \
  --definition-file-path "path/to/target.json" \
  --index 0 \
  --search-steps "['CV']"
```

Notes:

- Same rules as [`disable-steps`](#disable-steps), applied to the anchor's own steps.
- `Semantic` is not supported on anchors.
- Changes the existing definition file in place; takes no `--overwrite`.

### Fuzzify

Fuzzify selector of one or more target anchorables. Per definition, strict full selector converts to fuzzy selector: fuzzy search step enabled, strict selector step disabled. Definitions are processed independently — failure on one entry does not abort others.

```bash
uip rpa uia target-anchorable fuzzify [options]
```

`--definition-file-paths <json>`: array of definition file paths. Full schema: [fuzzify-definition-file-paths.schema.json](schemas/fuzzify-definition-file-paths.schema.json).

Definition fails to fuzzify (`IsSuccess` false, the reason in `Message`) when its fuzzy selector already enabled, no strict selector enabled to convert, or fuzzy selector generation fails.

```bash
uip rpa uia target-anchorable fuzzify \
  --definition-file-paths "['path/to/target.json']"

uip rpa uia target-anchorable fuzzify \
  --definition-file-paths "['path/to/t1.json','path/to/t2.json']"
```

Notes:

- Each definition file is changed in place; the command takes no `--overwrite`.

### Fuzzify Anchors

Fuzzify selector of an anchor within target anchorable definition file. Like `fuzzify`, but targets anchor at given slot index rather than target itself. Entries are processed independently — failure on one entry does not abort others.

```bash
uip rpa uia target-anchorable fuzzify-anchors [options]
```

`--anchors <json>`: one `{definitionFilePath, index}` entry per anchor; `index` is zero-based and defaults to `0`. Full schema: [fuzzify-anchors.schema.json](schemas/fuzzify-anchors.schema.json).

Anchor fails to fuzzify (`IsSuccess` false, the reason in `Message`) when index out of range, its fuzzy selector already enabled, no strict selector enabled to convert, or fuzzy selector generation fails.

```bash
uip rpa uia target-anchorable fuzzify-anchors \
  --anchors "[{'definitionFilePath':'path/to/target.json','index':0}]"

uip rpa uia target-anchorable fuzzify-anchors \
  --anchors "[{'definitionFilePath':'path/to/t1.json','index':0},{'definitionFilePath':'path/to/t2.json','index':1}]"
```

Notes:

- Each definition file is changed in place; the command takes no `--overwrite`.

## Target App

**Base command:** `uip rpa uia target-app`

All commands accept `--output`.

### Link

Link target application to activity in XAML workflow.

Syntax: `uip rpa uia target-app link [options]`

```bash
uip rpa uia target-app link \
  --definition-file-path "path/to/app.json" \
  --workflow-file-path "<PROJECT_DIR>/Main.xaml" \
  --activity-id "act-123"

# Simulate input on the activity, whatever the definition stores
uip rpa uia target-app link \
  --definition-file-path "path/to/app.json" \
  --workflow-file-path "<PROJECT_DIR>/Main.xaml" \
  --activity-id "act-123" \
  --input-mode Simulate
```

Notes:

- The input mode stored with the definition is applied to the Use Application/Browser activity; without one, the activity keeps its own.
- `--input-mode` (values as in [`update-definition`](#update-definition-1)) is applied instead, and the definition file keeps its stored mode; `--input-mode None` keeps the activity's own.
- A changed input mode is reported: `The activity's input mode changed from 'Simulate' to 'HardwareEvents'.`

### Get Definition

Get target application definition.

Syntax: `uip rpa uia target-app get-definition [options]`

```bash
uip rpa uia target-app get-definition \
  --definition-file-path "path/to/target.json" \
  --activity-id "act-1" \
  --workflow-file-path "<PROJECT_DIR>/workflows/Main.xaml"

# Replace a definition file written earlier
uip rpa uia target-app get-definition \
  --definition-file-path "path/to/target.json" \
  --activity-id "act-1" \
  --workflow-file-path "<PROJECT_DIR>/workflows/Main.xaml" \
  --overwrite
```

Notes:

- Writes the definition file; an existing file at `--definition-file-path` is refused unless `--overwrite` is given.

### Create Definition

Create target app definition file without the live application, from the selector given. For an application that can be captured, [`resolve-defaults`](#resolve-defaults-1) takes the definition from the live window instead.

Syntax: `uip rpa uia target-app create-definition [options]`

```bash
uip rpa uia target-app create-definition \
  --definition-file-path "path/to/app.json" \
  --name "Notepad" \
  --selector "<wnd app='notepad.exe' cls='Notepad' />" \
  --file-path "C:/Windows/notepad.exe"

# Browser tab, opened at a parametrized URL, with Simulate input
uip rpa uia target-app create-definition \
  --definition-file-path "path/to/app.json" \
  --name "Orders" \
  --selector "<html app='msedge.exe' title='Orders*' />" \
  --url "https://contoso.com/orders/{{orderId}}" \
  --input-mode Simulate
```

Notes:

- `--name` and `--selector` are required.
- `--url`, `--file-path`, `--arguments`, `--working-directory` and `--input-mode` follow the rules of [`update-definition`](#update-definition-1).
- `--selector`, `--url`, `--file-path`, `--arguments` and `--working-directory` accept variables written as `{{variable}}` ([selector-variables.md](selector-variables.md)).
- `--screenshot-file-path <path>` (optional) stores an image file (PNG, JPEG, GIF or BMP) as the informative screenshot of the window, the picture Studio shows for it. The image is copied into the project. A relative path resolves against the current directory.
- Whether it finds the window is not checked; run [`validate`](#validate-1) once the application is available.
- Writes the definition file; an existing file at `--definition-file-path` is refused unless `--overwrite` is given.

### Update Definition

Update target app definition file. Only provided options updated; omitted unchanged.

Syntax: `uip rpa uia target-app update-definition [options]`

```bash
uip rpa uia target-app update-definition \
  --definition-file-path "path/to/app.json" \
  --name "My Web App" \
  --selector "<wnd cls='MainWindow' />"

# Point a browser definition at a parametrized URL
uip rpa uia target-app update-definition \
  --definition-file-path "path/to/app.json" \
  --url "https://contoso.com/orders/{{orderId}}"

# Desktop: parametrized executable and arguments, no working directory, Simulate input
uip rpa uia target-app update-definition \
  --definition-file-path "path/to/app.json" \
  --file-path "{{appPath}}" \
  --arguments "{{documentPath}}" \
  --working-directory "" \
  --input-mode Simulate
```

Notes:

- A literal `--selector` also sets the browser type of the definition. The URL, file path, arguments and working directory are kept as they are.
- `--url`, `--file-path`, `--arguments` and `--working-directory` accept `{{variable}}` tokens like `--selector` ([selector-variables.md](selector-variables.md)); an empty value clears the setting.
- `--arguments` (the command-line arguments the application starts with) and `--working-directory` apply to desktop and browser definitions alike; for a browser, the arguments are the browser's.
- `--url` is for browser definitions only: the selector, after any `--selector` in the same call, must be the browser tab's `<html>` selector. Any other literal selector is rejected, including a blank one and a browser's window selector (`<wnd app='chrome.exe' />`).
- `--file-path` is for desktop definitions only: setting it fails without writing when the selector, after any `--selector` in the same call, is a browser tab's `<html>` selector. Clearing is always allowed. To start Chrome or Edge from a custom executable, set *Custom executable path for OpenBrowser Chrome/Edge* in the project settings (UI Automation Classic > Browser).
- `--input-mode` is stored with the definition and applied when it is linked or added to the Object Repository; `--input-mode None` removes it. `Background` is for Windows projects only; cross-platform projects don't offer it, and the command does not check the project type.
- Changes the existing definition file in place; takes no `--overwrite`.

### Resolve Defaults

Resolve target apps from snapshot refs; write target definition files.

Syntax: `uip rpa uia target-app resolve-defaults [options]`

`--refs <json>`: one `{ref, definitionFilePath, name}` entry per window, with optional `description`; `ref` being a top-level `w*`/`b*` ref. Full schema: [target-app-refs.schema.json](schemas/target-app-refs.schema.json).

```bash
uip rpa uia target-app resolve-defaults \
  --refs "[{'ref':'w1','definitionFilePath':'path/to/app.json','name':'My Web App'}]"

uip rpa uia target-app resolve-defaults \
  --refs "[{'ref':'w1','definitionFilePath':'path/to/app.json','name':'My Web App','description':'The main web application'}]"

# Replace definition files written earlier
uip rpa uia target-app resolve-defaults \
  --refs "[{'ref':'w1','definitionFilePath':'path/to/app.json','name':'My Web App'}]" \
  --overwrite
```

Notes:

- Stores the project's default input mode, not one proven live; set the proven one with `update-definition --input-mode` before linking.
- An existing file at an entry's `definitionFilePath` is refused unless `--overwrite` is given.

### Validate

Validate target application definition against live desktop. Probes live UI for application window, reports whether it matched. On match, saves screenshot of application, prints its path. A no-match exits `1` with an error.

Syntax: `uip rpa uia target-app validate [options]`

`--variables <json>` supported ([Variables](#variables)); needed for tokens in the selector.

```bash
uip rpa uia target-app validate \
  --definition-file-path "path/to/app.json"

# Window selector storing {{pageTitle}}: supply the value it resolves to, XML-escaped
uip rpa uia target-app validate \
  --definition-file-path "path/to/app.json" \
  --variables "{'pageTitle':'Rpa&apos;s Challenge'}"
```

## Snapshot

**Base command:** `uip rpa uia snapshot`

Commands print plain text and reject `--output` and `--output-filter`.

**Framework values by platform.** `Default` and `Java` everywhere; `UIA` and `AA` Windows-only; `AX` macOS-only.

**Ref lifecycle.** `uia interact` resolves against latest snapshot regardless of producer. New snapshot replaces prior refs:

- **Top-level snapshots** reset **all** refs and mint fresh `wN`/`bN` — they carry no `eN` refs.
- **App-level snapshots** re-mint `eN`; `wN`/`bN` remain until top-level snapshot changes.
- Old ref may not report stale; it can resolve to current element with same number.

### Capture

Extract live snapshot into `--folder-path`. Positional `w/b-ref` selects scope:

- **Omitted** — desktop top-level windows + browser tabs (`wN`/`bN`): `window-tree.yml`, `top-level-node-tree-info.json`, `top-level-metadata.json`, `top-level-screenshot.png`.
- **Given** — that window's element tree (`eN`): `tree.yml`, `application-level-node-tree-info.json`, `application-level-metadata.json`, `application-screenshot.png`.
- **Given + `--type cv`** — that window's visible elements (`cveN`/`cvwN`): `cv-tree.yml`, `cv-application-screenshot.png`.

Artifacts are written directly into `--folder-path`; stdout opens with an `Artifacts folder:` line giving that folder, then links each artifact by file name relative to it.

Screenshots unannotated; box an element with [`interact highlight`](#highlight). Seed refs from on-disk artifacts with [`snapshot load`](#load).

**CV scope by ref kind.** A browser-tab `bN` restricts `cv-tree.yml` to page content. A `wN` naming a browser window covers the whole browser — page content plus tab strip, address bar, bookmarks — since a window ref means the entire window. `cv-application-screenshot.png` is always the full window grab, so for a `bN` it is wider than the analysed region; map `cveN`/`cvwN` coordinates against the window, not the tree's extent.

Syntax: `uip rpa uia snapshot capture [w/b-ref] [options]`

```bash
# Desktop; pick wN/bN from the rendered tree
uip rpa uia snapshot capture \
  --folder-path "path/to/output"

# Keep every top-level window
uip rpa uia snapshot capture \
  --folder-path "path/to/output" \
  --all-windows

# One window's elements
uip rpa uia snapshot capture w1 \
  --folder-path "path/to/output"

# Retry sparse tree with explicit framework
uip rpa uia snapshot capture w1 \
  --folder-path "path/to/output" \
  --framework uia

# Computer Vision
uip rpa uia snapshot capture b3 \
  --folder-path "path/to/output" \
  --type cv
```

### Load

Seed ref cache from snapshot artifacts already in a folder; reads no live UI. For when refs are gone but artifacts survive — restarted host, or runtime tree dumped on another machine.

Reads whichever of `top-level-node-tree-info.json` / `application-level-node-tree-info.json` is present; fails when neither is. Renders `tree.yml` from element JSON using subsystem from sibling metadata, so a dump shipping only JSON becomes readable. `window-tree.yml` reported as-is when already present; assembling one needs live nodes.

As with capture, stdout opens with an `Artifacts folder:` line giving the absolute folder, even for a relative `--folder-path`, then links each artifact by file name relative to it.

`wN`/`bN` refs resolve live: a top-level node's stored selector is desktop-rooted, so it can be searched for again. `eN` refs are read-only: an element's stored selector is container-relative, and nothing in the artifacts links the element tree to a `wN`. They render in `tree.yml` and feed `selector-intelligence`; `uia interact` reports them stale. For actionable element refs, run `snapshot capture <w/b-ref>` against the live application.

Syntax: `uip rpa uia snapshot load [options]`

```bash
uip rpa uia snapshot load \
  --folder-path "path/to/output"
```

### Semantic Find

Find elements in window or browser tab by natural-language description. Recommended when app is not supported by tree-based snapshot flow. Returns up to 3 matches, each outlined on annotated screenshot in distinct colour and minted a semantic ref (`s1`, `s2`, …) for `interact click`/`type`/`hover`/`wheel`.

```bash
uip rpa uia snapshot semantic-find <w/b-ref> "<description>" [options]
```

Matches in no specific order — identify right one visually by outline colour (each match reports its colour name and hex). No matches and too-many-matches both exit non-zero; refine description. s-refs are screen positions captured at find time: each run resets previous ones, and they go stale if layout changes.

```bash
uip rpa uia snapshot semantic-find b2 "the red Submit button"
uip rpa uia interact click s1

uip rpa uia snapshot semantic-find w1 "row checkbox"
uip rpa uia interact click s2

# Avoid hard-to-spot highlight colours
uip rpa uia snapshot semantic-find w1 "the search box" --exclude-color "yellow,green"

```

## Selector Intelligence

**Base command:** `uip rpa uia selector-intelligence`

Commands print plain text and reject `--output` and `--output-filter`.

### Evaluate

Score one selector against the current snapshot tree. Needs a prior `snapshot capture` or `snapshot load` — refs resolve against the session's extracted tree, not live UI.

`--refs` is a JSON array of refs that pairs positionally with the selector's tags: one ref per tag, same order, last is the target. All refs must come from the same tree — all `eN`, or all `wN`/`bN`. Region refs (`sN`, `cveN`, `cvwN`) are rejected.

Syntax: `uip rpa uia selector-intelligence evaluate --selector <selector> --refs <json> [--variables <json>]`

`--variables <json>` supported ([Variables](#variables)); needed for the `{{variable}}` tokens in `--selector`. Tokens go inside attribute values only (the unresolved selector must still be well-formed XML), and the values must not contain XML syntax that changes the number of tags when resolved in the selector, as that would break the one ref per tag rule.

```bash
# Element selector: three tags, three refs, e12 is the target
uip rpa uia selector-intelligence evaluate \
  --selector "<webctrl tag='DIV' /><webctrl tag='FORM' /><webctrl tag='INPUT' aaname='Search' />" \
  --refs "['e1','e5','e12']"

# Window selector
uip rpa uia selector-intelligence evaluate \
  --selector "<wnd app='chrome.exe' title='Invoices' />" \
  --refs "['w1']"

# Selector storing {{productName}}: supply the value it resolves to
uip rpa uia selector-intelligence evaluate \
  --selector "<webctrl tag='DIV' /><webctrl tag='SPAN' aaname='{{productName}}' />" \
  --refs "['e3','e9']" \
  --variables "{'productName':'Wireless Mouse M185'}"
```

Reports only the reason and exits non-zero when there is an error.

On success, three sections:

| Section | Contents |
| --- | --- |
| Evaluation | evaluated selector plus the refs per tag. Element refs get each tag's `idx` recalculated against the tree; a top-level selector matching several windows exactly gets `idx='*'` on its target tag, and is otherwise echoed unchanged |
| Matching candidates | one `ref` per node the selector matches exactly, target included, up to 10. Any non-target ref is an exact collision |
| Feedback | non-blocking observations: selector not unique, no candidate matched, target not among the candidates (more than 10 nodes match exactly), duplicated attribute values |

### Get Ancestors

Show the target's ancestor chain from the captured snapshot, top-down, one line per node with its role, name and ref.

Syntax: `uip rpa uia selector-intelligence get-ancestors <e-ref> [options]`

`--variables <json>` supported ([Variables](#variables)); needed for the `{{variable}}` tokens in `--selector`.

```bash
uip rpa uia selector-intelligence get-ancestors e92

# Map the selector's tags onto the ancestor chain
uip rpa uia selector-intelligence get-ancestors e92 --selector "<uia automationid='StandardFunctions' /><uia cls='Button' name='Square root' />"

# Selector storing {{productName}}: supply the value it resolves to
uip rpa uia selector-intelligence get-ancestors e9 \
  --selector "<webctrl tag='DIV' /><webctrl tag='SPAN' aaname='{{productName}}' />" \
  --variables "{'productName':'Wireless Mouse M185'}"
```

### Get Selector Attributes

Read the selector attributes from the captured snapshot.

Syntax: `uip rpa uia selector-intelligence get-selector-attributes <any-ref> [options]`

```bash
uip rpa uia selector-intelligence get-selector-attributes e42
```

Values print double-quoted, so padding stays visible; the outer quotes are never part of the value. An attribute with no value prints unquoted.

## Interact

Drive current snapshot refs (`wN`, `bN`, `eN`, `sN`, `cveN`, `cvwN`).

**Base command:** `uip rpa uia interact`

Commands print plain text and reject `--output` and `--output-filter`.

> `--folder-path` is invalid for `interact`; it uses latest snapshot.

Use after `snapshot capture`, or once the create target procedure has captured the current screen. Older refs are reinterpreted against latest snapshot and may resolve differently or fail; see [Snapshot](#snapshot). Every leaf/sub-verb accepts `--visualize` for brief target highlight.

Region refs (`sN` from `semantic-find`, `cveN`/`cvwN` from `capture --type cv`) work with `click`, `type`, `hover`, `drag`, `wheel`, `highlight`, `screenshot`, `get-text` only.

**Input methods by platform.** `HardwareEvents`, `Simulate` and `DebuggerApi` everywhere; `WindowMessages` Windows-only.

### Click

Click UI element.

Syntax: `uip rpa uia interact click <e/s/cv-ref> [options]`

```bash
# Single left click
uip rpa uia interact click e42

uip rpa uia interact click e42 --button Right --modifiers "Shift,Ctrl"

uip rpa uia interact click e42 --type Double --origin TopLeft --offset-x 5 --offset-y 10
```

### Type

Type text into element.

Syntax: `uip rpa uia interact type <e/s/cv-ref> <text> [options]`

```bash
uip rpa uia interact type e42 "hello world"

# Clear a single-line field first, then type
uip rpa uia interact type e42 "new value" --clear-before-mode SingleLine
```

> **Note:** With `HardwareEvents` (default) and `DebuggerApi`, element is clicked before typing (`--click-before-mode Single` by default), so it has keyboard focus. `--click-before-mode None` skips the click: keystrokes go to whichever element has keyboard focus. `Simulate` and `WindowMessages` type without clicking and ignore `--click-before-mode`.

### Hover

Hover over UI element.

Syntax: `uip rpa uia interact hover <e/s/cv-ref> [options]`

```bash
uip rpa uia interact hover e42

# Pixel offset from the default origin (center)
uip rpa uia interact hover e42 --offset-x 10 --offset-y -5

uip rpa uia interact hover e42 --origin TopLeft --offset-x 5 --offset-y -10
```

### Drag

Drag UI element and drop it onto another element.

Syntax: `uip rpa uia interact drag <e/s/cv-ref> <e/s/cv-ref> [options]`

```bash
# Drag e42 onto e57 (left button, element centers)
uip rpa uia interact drag e42 e57

uip rpa uia interact drag e42 e57 --button Right --modifiers Ctrl

# Pick up near the source's top-left corner, drop near the destination's bottom-right corner
uip rpa uia interact drag e42 e57 --source-origin TopLeft --source-offset-x 5 --source-offset-y 5 --destination-origin BottomRight --destination-offset-x -5 --destination-offset-y -5

# Move the cursor in increments instead of jumping, for drop targets that react to intermediate mouse moves (default: Instant)
uip rpa uia interact drag e42 e57 --cursor-motion Smooth
```

### Select

Select item from dropdown.

Syntax: `uip rpa uia interact select <e-ref> <value> [options]`

```bash
uip rpa uia interact select e73 "Second"
```

Works on option-list controls across UI stacks — native `<select>`, desktop combo boxes (WinForms/WPF), Java and SAP lists, web/ARIA comboboxes alike. To decide whether a control is `select`-drivable, read its valid options, and confirm result after selecting: see [select-item-usage-guide.md](select-item-usage-guide.md).

### Wheel

Scroll UI element with mouse wheel.

Syntax: `uip rpa uia interact wheel <e/s/cv-ref> [options]`

```bash
uip rpa uia interact wheel e5 --direction Down --units 10

# Pixel offset from the default origin (center)
uip rpa uia interact wheel e5 --direction Down --units 10 --offset-x 50 --offset-y 0

uip rpa uia interact wheel e5 --direction Down --origin TopLeft --offset-x 30 --offset-y 30
```

> **Note:** Scrolling changes the layout, invalidating all `sN`/`cveN`/`cvwN` refs.

### Scroll into view

Scroll element into view.

Syntax: `uip rpa uia interact scroll-into-view <e-ref> [options]`

```bash
uip rpa uia interact scroll-into-view e42
```

> **Note:** Scrolling changes the layout, invalidating all `sN`/`cveN`/`cvwN` refs.

### Focus

Set keyboard focus to a target.

Syntax: `uip rpa uia interact focus <any-ref> [options]`

### Screenshot

Screenshot entire screen or specific target.

Syntax: `uip rpa uia interact screenshot [any-ref] [options]`

```bash
# Full desktop screenshot
uip rpa uia interact screenshot

uip rpa uia interact screenshot w1

# Full-page browser screenshot
uip rpa uia interact screenshot b2 --full-page

```

### Highlight

Writes screenshot of target's window with colored box drawn around target, confirming what was highlighted. With `--visualize`, same border is also drawn on live screen for fixed duration; `--duration` applies only to that on-screen border.

Syntax: `uip rpa uia interact highlight <any-ref> [options]`

```bash
uip rpa uia interact highlight e5 --color Blue

# Also draw the border on the live screen
uip rpa uia interact highlight e5 --color Blue --duration 5 --visualize

```

### Get

Read attribute value from target.

Syntax: `uip rpa uia interact get <any-ref> <attribute> [options]`

Values print double-quoted, so padding stays visible; the outer quotes are never part of the value. An attribute with no value prints unquoted.

### Get All

Read all available attribute values from target.

Syntax: `uip rpa uia interact get-all <any-ref> [options]`

Values print double-quoted, so padding stays visible; the outer quotes are never part of the value. An attribute with no value prints unquoted.

### Get Text

Read target's text with a scraping method. Prints `text` double-quoted; a target with no text succeeds with `""`.

Syntax: `uip rpa uia interact get-text <any-ref> [options]`

```bash
uip rpa uia interact get-text e5

# Specific scraping method
uip rpa uia interact get-text e5 --scraping-method Fulltext

# Keep line breaks and formatting
uip rpa uia interact get-text e5 --scraping-method Native --allow-formatting

# Skip hidden text
uip rpa uia interact get-text w1 --scraping-method Fulltext --ignore-hidden-text

# Region ref: read only the region
uip rpa uia interact get-text s1 --scraping-method OCR
```

- `--scraping-method`: `Default` (when omitted), `TextAttribute`, `Native`, `Fulltext`, `OCR`. With `Default`, the CLI tries to find the best method for the target.
- `--allow-formatting` keeps the text's formatting, with `Native` only; `--ignore-hidden-text` skips text that is not visible, with `Fulltext` only: the Get Text activity applies each option with that method alone. Any other combination, `Default` included, fails before the target is read.
- Region refs resolve to their window clipped to the region, and the text attribute belongs to the whole window: `Default`, `TextAttribute` and `Fulltext` can return the window's or page's text. Use `--scraping-method OCR` to read the region; `Native` also reads it on desktop apps.

### Extract Table

Extract structured table data from element.

Syntax: `uip rpa uia interact extract-table <e-ref> [options]`

### Window Close

Close window or browser tab.

Syntax: `uip rpa uia interact window close <w/b-ref> [options]`

### Window Foreground

Bring window to foreground.

Syntax: `uip rpa uia interact window foreground <w/b-ref> [options]`

### Window Maximize

Maximize window.

Syntax: `uip rpa uia interact window maximize <w/b-ref> [options]`

### Window Minimize

Minimize window.

Syntax: `uip rpa uia interact window minimize <w/b-ref> [options]`

### Window Restore

Restore window.

Syntax: `uip rpa uia interact window restore <w/b-ref> [options]`

### Window Hide

Hide window.

Syntax: `uip rpa uia interact window hide <w/b-ref> [options]`

### Window Show

Show window.

Syntax: `uip rpa uia interact window show <w/b-ref> [options]`

### Browser Open

Launch new browser and navigate to URL.

Syntax: `uip rpa uia interact browser open [url] [options]`

```bash
# Open the default browser
uip rpa uia interact browser open

uip rpa uia interact browser open "https://example.com" --browser Edge
```

### Browser Navigate

Navigate browser tab to URL.

Syntax: `uip rpa uia interact browser navigate <b-ref> <url> [options]`

```bash
uip rpa uia interact browser navigate b1 "https://example.com"
```

### Browser Eval

Execute JavaScript in browser tab or on element.

Syntax: `uip rpa uia interact browser eval <any-ref> <script> [options]`

```bash
# Tab-level eval
uip rpa uia interact browser eval b1 "() => document.title"

# Element-level eval
uip rpa uia interact browser eval e5 "(el) => el.textContent"

# Run in an isolated world
uip rpa uia interact browser eval b1 "() => document.title" --world Isolated
```

### Browser Tab-New

Open new tab in given browser.

Syntax: `uip rpa uia interact browser tab-new <b-ref> [url] [options]`

```bash
uip rpa uia interact browser tab-new b1 "https://example.com"
```

### Browser Tab-Close

Close browser tab.

Syntax: `uip rpa uia interact browser tab-close <b-ref> [options]`

### Browser Tab-Select

Switch to browser tab.

Syntax: `uip rpa uia interact browser tab-select <b-ref> [options]`

### Browser Go-Back

Navigate back in browser history.

Syntax: `uip rpa uia interact browser go-back <b-ref> [options]`

### Browser Go-Forward

Navigate forward in browser history.

Syntax: `uip rpa uia interact browser go-forward <b-ref> [options]`

### Browser Reload

Reload current page.

Syntax: `uip rpa uia interact browser reload <b-ref> [options]`

### SAP Logon

Launch SAP Logon application and open a connection by name. On success prints opened session's `sapSysSessionId` (`sapSysSessionId=<id>`) — server-side session identifier. To target the session, run `uip rpa uia snapshot capture`, pick the window whose `sapSysSessionId` matches; pass that window's `wN` ref to `sap login`.

Syntax: `uip rpa uia interact sap logon <connection> [options]`

```bash
uip rpa uia interact sap logon "MyConnection"
```

### SAP Login

Fill SAP login screen (client / user / password / language) on an already-open SAP window — the `w-ref` found via `uip rpa uia snapshot capture`, matching the window by the `sapSysSessionId` that `sap logon` printed. The password is **never** passed as a command-line value (which would leak into argv, shell history, and logs): supply it via stdin (piped from a file or secret store) **or** name an environment variable that holds it.

```bash
# stdin, read from a secret file (not a literal):
cat secret.txt | uip rpa uia interact sap login <w-ref> --user <name> --client <nnn> --language <xx> --password-stdin [options]

# or name an environment variable, set out-of-band in a separate step:
export SAP_PASSWORD="$(cat secret.txt)"
uip rpa uia interact sap login <w-ref> --user <name> --client <nnn> --language <xx> --password-env SAP_PASSWORD [options]
```

¹ Exactly one of `--password-stdin` / `--password-env` is required; specifying both is an error.

```bash
# Preferred for unattended/agent runs — set SAP_PASSWORD out-of-band in a separate step, then run:
export SAP_PASSWORD="$(cat secret.txt)"
uip rpa uia interact sap login w1 --user <USER> --client 100 --language EN --password-env SAP_PASSWORD

# Or pipe the secret straight from a file via stdin:
cat secret.txt | uip rpa uia interact sap login w1 --user <USER> --client 100 --language EN --password-stdin
```

### SAP Call Transaction

Run transaction code in open SAP session window (`w-ref` from `snapshot capture`). Okcd-aware equivalent of typing `/nXXXX` into command field.

```bash
uip rpa uia interact sap call-transaction <w-ref> <transaction> [options]
```

```bash
uip rpa uia interact sap call-transaction w1 VA01
```

### SAP Read Status Bar

Read active SAP session's status bar on given window; print message type / number / text.

```bash
uip rpa uia interact sap read-statusbar <w-ref> [options]
```

Prints `Status bar [<type>] <number>: <text>`.
```bash
uip rpa uia interact sap read-statusbar w1
```

### SAP Expand Tree

Expand node in SAP tree control by its slash-separated path (node's `relpath` returned by `interact get <treeRef> items`).

Syntax: `uip rpa uia interact sap expand-tree <e-ref> <node-path> [options]`

```bash
uip rpa uia interact sap expand-tree e12 "Root/Child"
```

### SAP Select Dates In Calendar

Select a date, date range, or week in SAP calendar control (`e-ref` from `snapshot capture`). `--select-type` chooses which date inputs apply.

```bash
uip rpa uia interact sap select-dates-in-calendar <e-ref> [options]
```

Single-date example:

```bash
uip rpa uia interact sap select-dates-in-calendar e34 --date 2026-03-15
```

### SAP Click Picture On Screen

Click SAP picture/image control (`e-ref` from `snapshot capture`). Optionally click at offset within picture and/or hold keyboard modifiers.

Syntax: `uip rpa uia interact sap click-picture-on-screen <e-ref> [options]`

```bash
uip rpa uia interact sap click-picture-on-screen e21 --click-type Double
```

> **Note:** pass picture's inner **`Image`** node, not surrounding `Container`.

## Permissions

**Base command:** `uip rpa uia permissions`

Commands print plain text and reject `--output` and `--output-filter`.

**macOS only.** UI Automation on macOS needs the Screen Recording and Accessibility permissions. These commands run only when this machine is a Mac: elsewhere the CLI does not offer them (`unknown command 'permissions'` or `This command is supported only on: macOS.`), with or without `--remote`. With `--remote`, they check and request the permissions of the remote Mac.

A permission granted while the UI Automation host is running takes effect only after `uip rpa uia reset` restarts the host. `reset` restarts this machine's host only and does not accept `--remote`.

### Get Permissions

Print the status of each permission UI Automation needs (`Enabled`, `Disabled` or `Uncertain`) and the process the permissions are attributed to. When a permission is not `Enabled`, the output ends with the next step to take.

Syntax: `uip rpa uia permissions get [options]`

```bash
uip rpa uia permissions get
```

### Request Accessibility Permission

Open the operating system dialog for the user to grant the Accessibility permission. The grant result is not reported: after the user grants it, run `uip rpa uia reset`, then verify with `permissions get`.

Syntax: `uip rpa uia permissions request-accessibility [options]`

```bash
uip rpa uia permissions request-accessibility
```

### Request Screen Recording Permission

Open the operating system dialog for the user to grant the Screen Recording permission. The grant result is not reported: after the user grants it, run `uip rpa uia reset`, then verify with `permissions get`.

Syntax: `uip rpa uia permissions request-screen-recording [options]`

```bash
uip rpa uia permissions request-screen-recording
```

## Reset

Stop the project's UI Automation host process through its owner Studio; the next command starts a fresh one. Every ref from earlier commands becomes invalid, so capture again afterwards. With `--remote`, it stops the host on the remote machine; the next command with `--remote` starts a fresh one.

Prints plain text and rejects `--output` and `--output-filter`.

Syntax: `uip rpa uia reset [options]`

```bash
uip rpa uia reset
```

## Extensions

**Base command:** `uip rpa uia extensions`

All commands accept `--output`. A successful command returns the fields listed under it as `Data`, with the sentence from its output table in `Message`; `--output plain` prints the values of those fields on one line. A refusal or a failure returns `Result: Failure` with the error and its hint in `Message`, and no data.

Install, uninstall and check the UiPath browser, Java and remote-desktop client extensions. The commands run in the UI Automation host through the UiPath extension installer (`UiPath.DriverExtensions.dll` and `UiPath\SetupExtensions.exe`) that the host loads from the process that started it, such as Studio, or, when that process ships none, from the Studio or Robot installed on the machine. The extension is installed on, or removed from, the host's machine, in the scope given by `--scope`. With `--remote`, the commands run in the remote machine's host and act on the remote machine. A host that finds no installer (any macOS host, or a Windows machine where neither the parent process nor an installed Studio or Robot has the two files) fails every command with the extension's documentation link and a non-zero exit. On macOS, where UiPath Assistant installs the Chrome extension, the answer for `Chrome` gives the steps there instead of the link alone: `This host has no installer for the UiPath extensions. On macOS, install the Chrome extension from UiPath Assistant: ...`

When to run these commands, what each snapshot marker or error text means, and what to do after an install: [extensions-guide.md](extensions-guide.md).

`--type` (required) values: `Chrome`, `Edge` (Chromium-based Microsoft Edge), `Firefox`, `Java`, `Citrix`, `Rdp` (Windows Remote Desktop client), `VMwareHorizon`, `AmazonWorkspaces`.

`--scope` (optional, `install` only) values: `Machine` (default) installs for all users with the installer's machine-wide method, which may prompt for elevation; `User` installs for the current user only, without elevation. `Java` and `Citrix` have a single installer that always runs machine-wide, so `--scope` does not apply to them: they are installed machine-wide and checked like `--scope Machine`. A `Chrome` or `Edge` extension installed in the `User` scope shows up disabled in the browser until the user enables it and restarts the browser, and `install` says so, naming the page (`chrome://extensions`, `edge://extensions`); the `Machine` scope installs it through the browser's policy, which enables it. For `Firefox`, the `User` scope install adds nothing to the browser by itself: it opens Firefox with its prompt to add the extension on the host's machine and leaves that window open, often behind other windows, and the extension works, with no restart, once the user accepts that prompt; `install` says so. `status` reports an installed extension whichever scope installed it; it cannot tell whether the browser has the extension enabled, or whether the Firefox prompt was accepted. On Windows, `install --scope Machine` first reads the host's elevation, which the installer inherits: an elevated host installs without an elevation prompt; otherwise the command installs nothing, fails, and reports the host as not elevated (administrator), where the installer would show a UAC consent prompt on the host machine, not elevated (standard user), where it would ask for administrator credentials there, or as undetermined. The host keeps the elevation of the process that started it, such as Studio, not of the terminal that runs `uip`, and `reset` respawns it with the same token; to change it, restart that parent process from the wanted context.

`--force` (optional, `install` and `uninstall`) installs or upgrades machine-wide, or removes a machine-wide installation, even when the host is not elevated or its elevation is undetermined; the installer's elevation prompt must then be answered at the host machine, which works for an administrator's consent prompt and only with administrator credentials for a standard user. With `--remote`, the prompt appears on the remote machine and the command waits until someone there accepts it. Not consulted by a per-user install or upgrade, or by the removal of a per-user installation.

`--accept-prompts` (optional, `install` and `uninstall`) answers the installer's prompts affirmatively instead of showing them on the host machine: a question gets Yes or OK, so a running browser is closed when the installer asks, and its completion and warning messages are dismissed; each answered prompt is written to the UI Automation log. The elevation prompt is not one of them (see `--force`). Without it, the prompts appear on the host machine and the command waits until someone there answers them, so pass it for a `--remote` install or uninstall, where nobody can.

### Install

Install the extension and wait for the installer's result. An extension the installer already finds installed is left alone unless the installer ships a newer version: the command says where it is installed and exits zero without running the installer, because the installer would only re-run the method that installed it, whatever `--scope` says. When the installer ships a newer version, `install` upgrades in place that way, so `--scope` plays no part: a per-user installation upgrades without elevation, a machine-wide one needs an elevated host or `--force`, and the command reports "upgraded" instead of "installed". Otherwise, on Windows, a machine-wide install (`--scope Machine`, or `Java` and `Citrix` in either scope) without `--force` first requires an elevated host (see `--scope`). The installer runs on the host's machine and may show an elevation prompt (a machine-wide install or upgrade with `--force`) there and, unless `--accept-prompts` is passed, its questions (e.g. whether to close a running browser) and a completion dialog; the command returns once they are answered. With `--remote`, they appear on the remote machine and need someone there, so pass `--accept-prompts`.

Syntax: `uip rpa uia extensions install --type <type> [options]`

```bash
uip rpa uia extensions install --type Chrome
uip rpa uia extensions install --type Chrome --force
uip rpa uia extensions install --type Chrome --scope User
uip rpa uia extensions install --type Edge --accept-prompts --remote
```

| Output | Exit code | Meaning |
| --- | --- | --- |
| `The Chrome extension is installed.` | 0 | the installer reported success and its status shows the extension installed |
| `The Chrome extension is installed. You need to enable it manually from chrome://extensions, then restart the browser.` | 0 | `--scope User` on `Chrome` or `Edge`: registered, but disabled until the user enables it |
| `The Firefox extension is installed for the current user. To finish, bring the Firefox window that the installation opened on the host machine to the front and accept its prompt to add the extension. No restart is needed.` | 0 | `--scope User` on `Firefox`: registered, but not in the browser until the user accepts Firefox's prompt |
| `The Chrome extension is already installed for the current user. If it does not behave as expected, uninstall it, then install it again with --scope User.` or `The Chrome extension is already installed machine-wide. If it does not behave as expected, uninstall it, then install it again.` | 0 | already installed and current: the installer was not run, whatever `--scope` says |
| `The Chrome extension is upgraded.` | 0 | it was installed and the installer shipped a newer version: upgraded in place in the scope that installed it, whatever `--scope` says |
| `Administrator permissions are required to upgrade the Chrome extension, which is installed machine-wide.` or `Elevated (administrator) permissions are required to upgrade the Chrome extension, which is installed machine-wide, and the host's elevation could not be determined.`, followed by a hint for the host's elevation | non-zero | a newer version for a machine-wide installation on a Windows host that is not elevated: nothing was changed. The hints point at `--force` and the UAC prompt or an administrator, and at `--accept-prompts` for the installer's remaining prompts (with the browser-closing warning for a browser extension); one that names `--force` adds that with `--remote` the UAC prompt appears on the remote machine and the command waits until someone there accepts it |
| `Administrator permissions are required to install the Chrome extension machine-wide.` or `Elevated (administrator) permissions are required to install the Chrome extension machine-wide, and the host's elevation could not be determined.`, followed by a hint for the host's elevation | non-zero | a machine-wide install on a Windows host that is not elevated (administrator, standard user, undetermined): nothing was installed. The hint names the way out: `--force` and the UAC prompt, or `--scope User` for a current-user installation (administrator); `--scope User` or an administrator running the install (standard user); either (undetermined). For `Java` and `Citrix`, which have no per-user installation, the hints are those of an upgrade. Each hint also points at `--accept-prompts` for the installer's remaining prompts and, for a browser extension, warns that it then force closes all open browser windows; one that names `--force` adds that with `--remote` the UAC prompt appears on the remote machine and the command waits until someone there accepts it |
| `The installation of the Chrome extension failed. ...` | non-zero | the installer reported a failure, or reported success while its status does not show the extension installed, or still shows the older version after an upgrade; check its prompts on the host machine and the UI Automation log |

`--output json` data: `Type`; `Outcome` (`Installed`, `AlreadyInstalled`, `Upgraded`); `Scope` (`Machine` or `User`, where it is installed); `EnableFrom` (the browser page a per-user `Chrome` or `Edge` extension has to be enabled from, empty otherwise); `Message` (what the command did, as the sentence of the plain output, in the language of the host's machine).

### Uninstall

Uninstall the extension with the method that installed it and wait for the installer's result. There is no scope to choose: the installer removes the installation it finds. When it finds none, the command says so and exits zero without running the installer. On Windows, removing a machine-wide installation (a policy or all-users install, Java) without `--force` first requires an elevated host, read the same way as for `install`; a per-user installation is removed without any elevation check. The installer asks no question on this path, but it still shows its completion message on the host's machine, and the command returns once it is dismissed; `--accept-prompts` dismisses it, so pass it with `--remote`.

Syntax: `uip rpa uia extensions uninstall --type <type> [options]`

```bash
uip rpa uia extensions uninstall --type Chrome
uip rpa uia extensions uninstall --type Chrome --force
uip rpa uia extensions uninstall --type Edge --accept-prompts --remote
```

| Output | Exit code | Meaning |
| --- | --- | --- |
| `The Chrome extension is uninstalled.` | 0 | the installer reported success and its status no longer shows the extension |
| `The Chrome extension is not installed.` | 0 | nothing to remove; the installer was not run |
| `Administrator permissions are required to uninstall the Chrome extension, which is installed machine-wide.` or `Elevated (administrator) permissions are required to uninstall the Chrome extension, which is installed machine-wide, and the host's elevation could not be determined.`, followed by a hint for the host's elevation | non-zero | a machine-wide installation on a Windows host that is not elevated (administrator, standard user, undetermined): nothing was uninstalled. The hint names the way out: `--force` and the UAC prompt, or an administrator running the command (administrator); an administrator running the command (standard user); either (undetermined). Each hint also points at `--accept-prompts` for the completion message; one that names `--force` adds that with `--remote` the UAC prompt appears on the remote machine and the command waits until someone there accepts it |
| `The uninstallation of the Chrome extension failed. ...` | non-zero | the installer reported a failure, or reported success while its status still shows the extension installed; check its prompts on the host machine and the UI Automation log |

`--output json` data: `Type`; `Outcome` (`Uninstalled`, `NotInstalled`); `Message`, as for `install`.

### Status

Report whether the extension is installed, as the installer sees it.

Syntax: `uip rpa uia extensions status --type <type> [options]`

```bash
uip rpa uia extensions status --type Chrome
```

| Output | Meaning |
| --- | --- |
| `The Chrome extension is installed.` | installed, by any method including a browser policy |
| `The Chrome extension is not installed.` | the installer did not find it, or could not query it |

Both exit zero. No usable installer on the host exits non-zero.

`--output json` data: `Type`; `Installed` (`true` or `false`); `Scope` (`Machine` or `User`, where it is installed, empty when it is not; uninstalling a `Machine` one needs an elevated host or `--force`); `Message`, as for `install`.

## Indicate

User-click fallback for targets the create target procedure cannot capture (for example, interaction-revealed compose form).

> Screen-blocking. Confirm readiness first; no short timeout (minutes, not seconds, if any).

> Top-level `uip rpa` commands, outside `uip rpa uia`.

**Base commands:** `uip rpa indicate-application`, `uip rpa indicate-element`

Returns `{ "Data": { "reference": "..." } }` for OR lookup/attachment. Coded `ObjectRepository.cs` picks up the new entries on the next per-file `uip rpa validate`; reread descriptor paths from it.

**Workflow:** indicate screen first, then elements within it using `--parent-id` from screen's `Data.reference`.

### Indicate Application

Create screen entry in Object Repository from user click on target window.

```bash
uip rpa indicate-application [options]
```

When no App exists in `.objects/`, omit `--parent-id` and `--parent-name` — command creates App + AppVersion automatically. When adding to existing App, provide `--parent-id` with **AppVersion** reference.

```bash
uip rpa indicate-application \
  --name "LoginScreen" \
  --description "Main login screen" \
  --project-dir "<PROJECT_DIR>" \
  --output json
```

**Troubleshooting:**

| Error | Cause | Recovery |
|-------|-------|----------|
| `"No application version found matching parentId=..."` | AppVersion reference stale or App never created. | Re-read `.objects/` metadata for fresh reference. If no App exists, call `indicate-application` without `--parent-id` — creates App automatically. |
| `.objects/` has subdirectories but no `.metadata` files | Corrupted/incomplete App from failed creation. | Clear orphan directories and run `indicate-application` without `--parent-id`. |

### Indicate Element

Create element entry under existing screen in Object Repository, from user click on target element.

Syntax: `uip rpa indicate-element [options]`

```bash
uip rpa indicate-element \
  --name "UsernameField" \
  --activity-class-name "TypeInto" \
  --parent-id "<screen-reference>" \
  --project-dir "<PROJECT_DIR>" \
  --output json
```

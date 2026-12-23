# Create Target Guide

Finding or creating Object Repository (OR) targets from the live UI: the create target procedure.

## Inputs

| Input | State / rule |
|---|---|
| Window | `$WINDOW`, the application window or browser tab; ask user if absent. Derive Title Case `$SCREEN_NAME`. Its screen is the target of Use Application/Browser. |
| Elements | Optional `$ELEMENT_LIST`, the elements activities such as Click, Type Into or Get Text act on; absent = screen-only. Configure all elements of one screen in one run (one capture and lookup; selector, CV and semantic targets may mix). Derive Title Case `$ELEMENT_NAMES` (`add to cart button` -> `Add To Cart Button`). |
| Screen reference ID | Optional `$SCREEN_REF_ID` an earlier run returned, for another UI state of the **same window**, only while the current window still matches that screen's window selector; leave it unset when the window changes, or when unsure. Supplied: skips TARGET-3; read [uia-create-target-references.md § Supplied screen reference](uia-create-target-references.md#supplied-screen-reference) at TARGET-2. |
| CV route | `$USE_CV`, default `true`; `false` when the request rules out CV. Routing is per element; always selector-first, no force-CV. Ignored screen-only. |
| Semantic route | `$CONFIGURE_SEMANTIC`, default `true`; `false` when the request rules out semantic selectors. Semantic is the last route. |
| Fallback methods | Optional `$FALLBACK_METHODS`, per element: targeting methods to keep beside the resolving one; none by default. Asked for without naming methods: `auto`, chosen per element in TARGET-11; without naming elements: every element. Independent of the two routes above. Ignored screen-only. |
| Improvement | `$NO_IMPROVE`, default `false`; `true` when the request asks to skip it. Skips 7.2 selector improvement and CV/semantic validation as specified below. |
| Project directory | `$PROJECT_DIR`, the folder holding `project.json`. Run every `uip rpa uia` call from it, or pass `--project-dir "$PROJECT_DIR"` (double-quoted) on every call. |

**`$REMOTE`** in a command is a placeholder you replace in the text, never a shell variable: an unset shell variable expands to nothing and silently runs the command on this machine. Locally, delete it. For a target on a remote machine (robot), write `--remote` in its place in every command of every run, including each screen of a multi-screen capture, and follow [cli-reference.md § Remote support](cli-reference.md#remote-support) from its session check before TARGET-1.

## Rules

1. **Unsupported activities:** the procedure does not configure targets for UI Automation.Semantic activities (Fill Form, Update UI Element, Close Popup, Extract Form Data, Extract UI Data) or Extract Table Data; use [uia-create-target-references.md § Indication Fallback](uia-create-target-references.md#indication-fallback).
2. **Selectors:** to create a target, never call the selector-building `uip rpa uia` commands outside this procedure: that skips improvement and OR registration. Element selectors come only from TARGET-7 `resolve-defaults` or TARGET-7.2 improvement; never compose them from tree/`interact get-all` data. The only hand-written values are the substitutions of [target-definition.md § Update](target-definition.md#update): TARGET-2 window-selector stabilization (its `title`, and a browser tab's `url`) and TARGET-7 value substitution.
3. **Batching:** chain where the steps show it. TARGET-8, TARGET-9, and TARGET-10 are iterative; batch only independent substeps.
4. **Steps:** follow the TARGET steps in order, without commentary between them; after an error, retry or question, resume at the next incomplete step. A CLI error: [uia-create-target-references.md § CLI Pitfalls](uia-create-target-references.md#cli-pitfalls).

## TARGET-1: Prepare Working Folder

Never reuse prior-run artifacts; they may reference another window or app state:

```bash
rm -rf "<PROJECT_DIR>/.local/.uia/.configure-target" && mkdir -p "<PROJECT_DIR>/.local/.uia/.configure-target"
```

`<PROJECT_DIR>` is `$PROJECT_DIR` as an absolute native-host path. Set `$WORK_FOLDER` to that folder; set `$WINDOW_DEFINITION=$WORK_FOLDER/window.json`, `$SCREEN_CREATED=false`. Run cleanup and the TARGET-2 top-level capture in one shell invocation.

## TARGET-2: Create Window Selector

No definition exists, so capture unscoped and search the rendered tree for the expected window in the same round-trip:

```bash
uip rpa uia snapshot capture $REMOTE --folder-path "$WORK_FOLDER" && grep -i -B1 -A2 '<distinctive fragment of $WINDOW: app or title word>' "$WORK_FOLDER/window-tree.yml"
```

Match `$WINDOW` against the hits' titles/app names, partial case-insensitive. Prefer browser-tab `BrowserTab` refs (`bN`) over native browser-window refs for web apps; regular windows use `wN`. Save `$WREF`. No hit, or several plausible hits the context lines cannot separate -> read `window-tree.yml` in full; still unresolved -> show list and ask. Never read the full tree when the bounded search already identified the window.

Resolve the window. `resolve-defaults` prints the written definition's `Selector`: that printed selector is the window identity every later step uses; do not `cat` the definition file for it. With elements, chain the app capture and OR lookup:

```bash
uip rpa uia target-app resolve-defaults $REMOTE \
  --refs "[{'ref':'$WREF','definitionFilePath':'$WORK_FOLDER/window.json','name':'$SCREEN_NAME'}]" \
  --output table \
  && uip rpa uia snapshot capture $REMOTE "$WREF" --folder-path "$WORK_FOLDER" \
  && uip rpa uia object-repository get-screens --definition-file-path "$WORK_FOLDER/window.json" --output table
```

The app capture writes `tree.yml`, `application-level-node-tree-info.json`, `application-level-metadata.json` and `application-screenshot.png`. Screen-only omits only the app-level `snapshot capture`; retain `get-screens`.

**Stabilize the window selector** per [uia-improve-target-guide.md § Stabilize a window selector](uia-improve-target-guide.md#stabilize-a-window-selector), with `$DEF_FILE=$WORK_FOLDER/window.json` and `$CURRENT_WINDOW_SELECTOR` = the printed selector. `$NO_IMPROVE=true` does not skip it. Unstabilized keeps the printed selector; never leave TARGET-2 failing.

The definition stores the tab's URL, or the desktop app's executable, arguments and working directory, as captured; they only start the app. Read [uia-create-target-references.md § Launch values](uia-create-target-references.md#launch-values) when one must vary per run or the app needs start arguments.

## TARGET-3: Find or Register the Screen in the Object Repository

Skip entirely when a screen reference was supplied. Otherwise read the filtered screen listing TARGET-2 returned; do not rerun it. Initialize empty `$SCREEN_REF_ID`. A case-insensitive `Name` match and a same-app/window-title match on the `Selector` of the entry's `Application` are strong signals. Confident match -> save `ReferenceId`; multiple plausible -> ask. Empty list -> leave empty.

### Reuse an existing application (only when no screen matched)

Initialize empty `$APP_REF_ID`.

1. Read the `window.json` selector identity: desktop = `app=` executable (including main window/dialog/`#32770`); browser = URL host, not browser executable (sites are distinct apps).
2. In its own invocation run unfiltered `uip rpa uia object-repository get-screens --output table` (no definition filter, which would hide sibling windows). Empty listing leaves the app ref empty.
3. Take the `AppReferenceId` of the entry whose `Application` (`Selector` `app=`, `Url` host) shows the same executable/URL host. Several matches: prefer best screen/name fit; ask if ambiguous. None: leave it empty.

### Create the application (only when no application matched)

`create-screen` never creates its own container. Derive from the step-1 selector identity, not from `$SCREEN_NAME`: `$APP_NAME` (required), the Title Case application, not the window: desktop = product behind the executable (`notepad.exe` -> `Notepad`), browser = site at the URL host (`careers.acme.com` -> `Acme Careers`); `$APP_DESCRIPTION` (optional, omit the flag when nothing meaningful to say), what the application is (`Acme HR portal, employee-facing web app`). Run in its own invocation:

```bash
uip rpa uia object-repository create-app \
  --name "$APP_NAME" \
  --description "$APP_DESCRIPTION"
```

Save the printed `"ReferenceId": "<id>"` as `$APP_REF_ID`. An application already named `$APP_NAME` fails the command with its reference ID in `Message`: save that one instead. Other failure: show error, stop; never continue to `create-screen` without it.

### Register the screen (only when no screen matched)

Register before element resolution, because `create-screen` reads the live entry URL and later resolution can navigate away. Compose `$SCREEN_DESCRIPTION` with app, purpose, and distinguishing context (`The main login page of the Acme HR portal`). The screen is created inside the required `--app-reference-id` application:

```bash
uip rpa uia target-app update-definition \
  --definition-file-path "$WORK_FOLDER/window.json" \
  --name "$SCREEN_NAME" \
  --description "$SCREEN_DESCRIPTION" \
  && uip rpa uia object-repository create-screen \
  --definition-file-path "$WORK_FOLDER/window.json" \
  --app-reference-id "$APP_REF_ID"
```

It prints the new screen's `ReferenceId`, `Name` and `DefinitionFilePath`; save only the `ReferenceId` value as `$SCREEN_REF_ID`, never the whole output. Set `$SCREEN_CREATED=true`: the screen is new and holds no elements yet. A screen of the application already named `$SCREEN_NAME` fails the command with its reference ID; it shows another window (TARGET-3 matched none), so never replace it: set a more specific `$SCREEN_NAME` with `update-definition --name` and retry. Other failure: show error, stop.

### Screen-only mode exit

No elements: assess the window selector with [uia-improve-target-guide.md § Reliability criteria](uia-improve-target-guide.md#reliability-criteria) 1-3, 5, 6; record fragility warning. The registered/reused screen is the deliverable; jump to Output.

## TARGET-4: Search for Existing Elements in Object Repository

If `$SCREEN_CREATED=true`, no elements exist: put all requests in `$ELEMENTS_TO_CREATE`; skip lookup. With a supplied screen reference, TARGET-2 already returned the listing. Otherwise run:

```bash
uip rpa uia object-repository get-elements --parent-reference-id "$SCREEN_REF_ID" --recursive
```

The listing includes nested elements. Entries without a usable target (`"Target": {}`, or `"SearchSteps": "None"`) are containers, not targets: never match a request to them. Compare every other entry to every request: `Name` (case-insensitive/minor wording) and a stored semantic description of the same UI element are strong signals; `Type` and similar selector attributes support; read `ScreenshotFilePath` when uncertain. Per confident match record `{$ELEMENT_NAME, $ELEMENT_REF_ID, found}` and skip TARGET-5..12 for it; if `$FALLBACK_METHODS` holds methods for it, add them before Output by an edit of its OR entry ([uia-edit-target-guide.md](uia-edit-target-guide.md)). Unmatched requests become `{$INDEX, $ELEMENT, $ELEMENT_NAME}`; `$INDEX` permanently names `target-${INDEX}.json` across every route. A found element a text-reading activity (Get Text) reads skips the TARGET-6 ref check: confirm its stored definition's text before Output ([uia-create-target-references.md § Confirm the text of a definition](uia-create-target-references.md#confirm-the-text-of-a-definition)). If none need creation, make those edits and text checks, then go to Output.

## TARGET-5: Choose the Resolution Route for Each Element

Derive per creation entry: case-sensitive `$ACTIVITY_TYPE_${INDEX}`, the type of the activity that will use the target (default `None`; per activity class: [selection-activity-types.md § From the activity class](selection-activity-types.md#from-the-activity-class), class `NClick` → `activityType` `Click`; a value read from fixed text, such as a label, heading or menu item: the Note of [§ Text read/write](selection-activity-types.md#text-readwrite--avoid-content-reflecting-attributes-text-aaname-visibleinnertext-innertext)); and `$ELEMENT_DESCRIPTION_${INDEX}`, with control type, role/action and screen location (`Button that adds the item to the cart, in the product grid`). With `$ELEMENT_NAME_${INDEX}` they fill every route's `name`/`description` fields and are registered as-is, no later edit needed. Each entry occupies one route:

- `$SELECTOR_ELEMENTS`: TARGET-6/7/8.
- `$CV_ELEMENTS`: [uia-create-target-references.md § TARGET-9](uia-create-target-references.md#target-9-resolve-computer-vision-elements).
- `$SEMANTIC_ELEMENTS`: [uia-create-target-references.md § TARGET-10](uia-create-target-references.md#target-10-resolve-semantic-elements); populated only if semantic enabled.

Every element starts on the selector route and moves on, without asking the user, when the tree has no clear match for it (TARGET-6) or its selector is still fragile after improvement and anchoring (TARGET-8):

| CV | Semantic | Next route |
|---|---|---|
| enabled | either | CV |
| disabled | enabled | Semantic |
| disabled | disabled | None: report the element, or ask the user |

## TARGET-6: Identify Element Reference

`tree.yml`: one node per line; two-space indent = hierarchy. A line holds the role, the accessible `"Name"`, `[ref=eN]` (ref-less lines are context only), states (`[disabled]`, `[offscreen]`, `[invisible]`, `[no rectangle]`, `[items deferred]`, `[sap]`, ...) and an inline `: text` value (newlines render as literal `\n`); `- /attr: value` child lines carry attributes of the node above:

```text
- Container [ref=e30]:
  - Button "Add to cart" [ref=e42]
    - /automationid: addToCart
  - InputBox "Username" [ref=e15] [sap]: john_doe
```

A state or attribute renders only when the framework reports it, so anything missing is unknown, not false.

Search boundedly for each element's text or name, then read the lines around each hit; never read a huge tree unbounded. A hit may land on an `/attr:` line; the owning `[ref=eN]` sits above with less indentation. Parent/sibling lines give section context (panel, dialog, row). Issue all `$SELECTOR_ELEMENTS` searches in one round-trip, not one element per turn.

Pick the candidate whose role matches the requested interaction and whose name, attributes and section context fit the request. Skip `[disabled]`; prefer visible over `[offscreen]`/`[invisible]`/`[no rectangle]` duplicates. For the target of a text-reading activity (Get Text), pick the node that holds the text to read and confirm it now, before TARGET-7, per [uia-create-target-references.md § Confirm the text a ref extracts](uia-create-target-references.md#confirm-the-text-a-ref-extracts). A `[sap]` node near the hit: [uia-create-target-references.md § SAP web nodes](uia-create-target-references.md#sap-web-nodes).

Save each match as `$EREF_${INDEX}`. Several candidates the tree cannot separate, a generic or loosely fitting pick, or an `NGetAttribute` target: [uia-create-target-references.md § Disambiguate with interact](uia-create-target-references.md#disambiguate-with-interact-when-tree-is-inconclusive). Still ambiguous after it, or no clear match: [uia-create-target-references.md § Retry capture with UIA framework](uia-create-target-references.md#retry-capture-with-uia-framework), then route what still has no hit by TARGET-5's matrix.

## TARGET-7: Get Element Selectors

### 7.1: Get the default selector

Each call seeds `ScopeSelectorArgument` from `window.json` and writes a default `TargetAnchorable`. Resolve all once, each entry carrying its own `activityType`, `name` and `description` (TARGET-5):

```bash
uip rpa uia target-anchorable resolve-defaults $REMOTE \
  --window-definition-file-path "$WORK_FOLDER/window.json" \
  --window-ref "$WREF" \
  --refs "[{'ref':'$EREF_1','definitionFilePath':'$WORK_FOLDER/target-1.json','activityType':'$ACTIVITY_TYPE_1','name':'$ELEMENT_NAME_1','description':'$ELEMENT_DESCRIPTION_1'},{'ref':'$EREF_2','definitionFilePath':'$WORK_FOLDER/target-2.json','activityType':'$ACTIVITY_TYPE_2','name':'$ELEMENT_NAME_2','description':'$ELEMENT_DESCRIPTION_2'}]" \
  --output markdown
```

`--window-ref` pins the exact captured window.

### Assess selector reliability

Read [uia-improve-target-guide.md § Reliability criteria](uia-improve-target-guide.md#reliability-criteria) now, once per run. Empty selector list jumps to TARGET-8. `$NO_IMPROVE=true` skips only 7.2; still assess and route selectors.

Read all target definitions' `content` XAML in one parallel batch; assess each `FullSelectorArgument` and the first element's `ScopeSelectorArgument` once. `SearchSteps=FuzzySelector` stays on the selector route as `ANCHOR_PENDING`; strict criteria and 7.2 do not apply, TARGET-8 handles it.

A strict selector is `RELIABLE` only if it meets all seven reliability criteria, judged with `$ACTIVITY_TYPE_${INDEX}` and around `[ref=$EREF_${INDEX}]`. Mark each strict selector `RELIABLE`, `PARAMETRIZE_PENDING`, or `NEEDS_IMPROVEMENT`. If none is `NEEDS_IMPROVEMENT` and no `PARAMETRIZE_PENDING` selector goes to 7.2 (below), skip improvement to TARGET-8; fuzzy entries remain `ANCHOR_PENDING`.

`PARAMETRIZE_PENDING`: an element acted on once per loop item, its identity carried by runtime text varying per item, whether or not it currently resolves uniquely; read [uia-create-target-references.md § When to parametrize](uia-create-target-references.md#when-to-parametrize-per-item-actions-in-a-loop) now. Improve it, then parametrize it: a `PARAMETRIZE_PENDING` selector that fails criteria 1-6 (generated ID, positional, over-specification), or whose per-item attribute is missing from its strict selector, runs 7.2 keeping the per-item attribute, and is re-judged on criteria 1-7; whatever 7.2 concludes, it keeps its mark, and TARGET-11 substitutes its value.

### 7.2: Run improvement on fragile selectors only

Skip if no-improve. Otherwise every `NEEDS_IMPROVEMENT` strict selector, and each `PARAMETRIZE_PENDING` one § Assess sends here, enters `$ELEMENTS_TO_IMPROVE`; never include window entries. Improvement precedes and is not replaced by TARGET-8: reliable improved selectors drop out of anchoring under 8.2 Rule 4. Blocking gate: read/print each element's actual `SearchSteps`; do not infer. Remove fuzzy entries (anchored in TARGET-8). Every remaining entry must run 7.2, seeded with the 7.1 selector; restore it by rerunning 7.1 resolve-defaults if needed.

**For each entry in `$ELEMENTS_TO_IMPROVE`, in index order, improve per [uia-improve-target-guide.md § Improve a selector](uia-improve-target-guide.md#improve-a-selector) and conclude before starting the next entry.** Bind `$DEF_FILE=$WORK_FOLDER/target-${INDEX}.json`, `$EREF=$EREF_${INDEX}`, `$CURRENT_SELECTOR` = that entry's `FullSelectorArgument` as 7.1 wrote it, and `$ACTIVITY_TYPE=$ACTIVITY_TYPE_${INDEX}`.

| Guide outcome | Do |
| --- | --- |
| A `PARAMETRIZE_PENDING` entry, either outcome | Keep its mark and look for no anchor (8.2 rule 0); TARGET-11 parametrizes it. |
| Improved, reliable | Mark `RELIABLE`. |
| Unimproved | Keep `NEEDS_IMPROVEMENT` and look for an anchor: a nearby node meeting 8.3's criteria (stable, close, unique, not already an anchor). Found -> remember it as this entry's anchor candidate for TARGET-8; none -> TARGET-8's reassessment routes the entry to CV/semantic. |

## TARGET-8: Configure Selector Anchors

Selector targets only: CV performs its own anchor refinement inside TARGET-9.3; semantic targets do not use anchors. An anchor is a nearby stable element disambiguating the main target, found by captured-tree reasoning.

### 8.1 Gates and classification

Initialize empty `$STRICT_ELEMENTS_TO_ANCHOR`, `$FUZZY_ELEMENTS_TO_ANCHOR`. Classify only resolved `$SELECTOR_ELEMENTS`; CV/semantic/failed/missing definitions never enter:

- `FuzzySelector`: if any anchor already registered (often auto-added by 7.1), hard skip; never add second. Only no-anchor fuzzy enters `$FUZZY_ELEMENTS_TO_ANCHOR`.
- strict `Selector`: enter `$STRICT_ELEMENTS_TO_ANCHOR`.
- anything else: internal flow error; report and stop.

### 8.2 Decide whether an anchor is needed

For each strict candidate read `FullSelectorArgument`; apply first matching rule:

0. **`PARAMETRIZE_PENDING` or already parametrized -> DROP:** per-item value carried by loop variable; anchor adds fragility, and `add-anchor` would convert strict selector to `FuzzySelector`.
1. **Positional -> KEEP:** any `idx`, `tableRow`, `tableCol`, or other purely positional attribute anywhere. Other label/content constraints (for example `visibleinnertext='*ETH gas*'`) do not offset it.
2. **Volatile-as-identifier -> KEEP:** identity uses target's changing `text`/`aaname`/`name`/`rowName`/`visibleinnertext`/`innertext`, `checked`/`aastate`, or `selecteditem`/`value`. Exception: stable label/header/column used only to scope parent/row/column (for example `colName='Market cap'`, enclosing `TR visibleinnertext='*Solana*'`) does not trigger keep.
3. **Unpinned sibling -> KEEP:** repeated cell/button/row/card sibling without stable row/column/section scope. Already pinned by stable row scope+`colName`, header, etc. does not qualify; a scope matching several runtime nodes (wildcard or shared text covering the discriminating value, for example `name='*by Contoso*'`) is not a pin.
4. **Otherwise -> DROP:** developer identifier or stable row+column scope is unique/stable; anchor adds fragility.

Remove dropped strict entries, then set `$ELEMENTS_TO_ANCHOR` = retained `$STRICT_ELEMENTS_TO_ANCHOR` + `$FUZZY_ELEMENTS_TO_ANCHOR`. Empty -> reassess selector results below.

### 8.3 Find anchor candidates

For each `$ELEMENTS_TO_ANCHOR`, search `tree.yml` for `[ref=$EREF_${INDEX}]` and read the surrounding parent/siblings/leaves; proximity unclear -> read `application-screenshot.png` once. A candidate must be stable (static distinctive text/developer ID, not timestamp/count/row value), close (sibling/adjacent label/within 1-2 levels), unique, and not already an anchor.

Duplicate check: read the definition, enumerate registered anchors, map each selector/name semantically to a tree ref, compare the candidate. Same node -> choose another. Preference: explicit target label, table header for a grid cell, nearest stable neighbor.

Maximum four slots `0..3`; prefer one strong anchor. Add several only when no single candidate disambiguates (row+column headers). Never pad; each adds runtime dependency. No qualified candidate -> retain the original target and leave the selector unresolved for reassessment.

### 8.4 Wire the anchors

Use CLI only. Complete add/assess/remove before the next anchor; removal shifts later indices. For strict mains, `add-anchor` atomically converts `Selector` to anchor-capable `FuzzySelector` (strict ignores anchors); `remove-anchor` of the last anchor on a `FuzzySelector` main converts it back to strict `Selector`; both say so in their `Hint`. Failure stops. Save `$AREF`, Title Case `$ANCHOR_NAME`, returned `$SLOT`:

```bash
uip rpa uia target-anchorable add-anchor $REMOTE \
  --element-ref "$AREF" \
  --window-ref "$WREF" \
  --definition-file-path "$WORK_FOLDER/target-${INDEX}.json" \
  --name "$ANCHOR_NAME" \
  && uip rpa uia target-anchorable validate $REMOTE --definition-file-path "$WORK_FOLDER/target-${INDEX}.json"
```

Verify main target validation and the highlighted match. Then read the slot's `SearchSteps`; anchors may resolve strict or fuzzy (text labels, headers, static text commonly fuzzy). Assess the enabled strict `FullSelectorArgument` or fuzzy `FuzzySelectorArgument` with the [reliability criteria](uia-improve-target-guide.md#reliability-criteria) (identifier, non-positional, stable, unique, ~2 tags). Correct main + reliable anchor -> keep on the selector route. Not found/wrong main/unreliable anchor -> remove, choose another; no valid candidate -> retain the restored original target and leave it unresolved:

```bash
uip rpa uia target-anchorable remove-anchor \
  --definition-file-path "$WORK_FOLDER/target-${INDEX}.json" \
  --index "$SLOT"
```

### Reassess after improvement and selector anchoring, then route stragglers to CV/semantic

Keep reliable strict selectors, `PARAMETRIZE_PENDING` strict selectors, already-anchored fuzzy selectors, and selectors anchored in TARGET-8 in `$SELECTOR_ELEMENTS`. Remove every remaining strict `NEEDS_IMPROVEMENT` or unanchored fuzzy entry and route it by TARGET-5's matrix; CV/semantic overwrites its slot. With no route left, ask whether to register the warned fragile selector or omit it.

Then: a non-empty `$CV_ELEMENTS` with `$USE_CV=true` -> [uia-create-target-references.md § TARGET-9](uia-create-target-references.md#target-9-resolve-computer-vision-elements); a non-empty `$SEMANTIC_ELEMENTS` with `$CONFIGURE_SEMANTIC=true` -> [uia-create-target-references.md § TARGET-10](uia-create-target-references.md#target-10-resolve-semantic-elements); any `PARAMETRIZE_PENDING` entry or a non-empty `$FALLBACK_METHODS` -> [uia-create-target-references.md § TARGET-11](uia-create-target-references.md#target-11-parametrize-and-add-fallback-methods); then TARGET-12.

## TARGET-12: Register Elements in the Object Repository

The screen exists as `$SCREEN_REF_ID`; screen-only never reaches here. Registration set = `$SELECTOR_ELEMENTS` + `$CV_ELEMENTS_FINAL` + `$SEMANTIC_ELEMENTS_FINAL`, ordered by original index. Empty set -> delete the screen only when `$SCREEN_CREATED=true`, report failures, stop; never call `create-elements`.

**Confirm the text of the final definitions first,** for the entries a text-reading activity (Get Text) will use: [uia-create-target-references.md § Confirm the text of a definition](uia-create-target-references.md#confirm-the-text-of-a-definition).

Then register. `--elements` takes one `{'definitionFilePath':...}` entry per element and may mix routes:

```bash
uip rpa uia object-repository create-elements \
  --parent-reference-id "$SCREEN_REF_ID" \
  --elements "[{'definitionFilePath':'$WORK_FOLDER/target-1.json'},{'definitionFilePath':'$WORK_FOLDER/target-2.json'}]" \
  --output table
```

Each element prints a row with its `DefinitionFilePath` (always printed, absolute, forward slashes): a created one its `ReferenceId` and `Name`, a failed one `IsSuccess` false and the error in `Message`. Match rows to elements by that path into `{$ELEMENT_NAME, $ELEMENT_REF_ID, created}` records; never match by output order. A row failing because an element under the screen already has its name is another element (TARGET-4 matched none), so never replace it: give that definition a more specific name (`target-anchorable update-definition --name`) and retry only its entry.

If `$SCREEN_CREATED=true` and zero elements registered (empty set, or every row failed and the command exited `1`), delete the orphan; never delete a reused screen, report failures:

```bash
uip rpa uia object-repository delete-screen --reference-id "$SCREEN_REF_ID"
```

## Output

Return screen reference; element references (table if multiple); screen-only window-selector warning; target/anchor fragility warnings; failures with reasons; registered `CREATED_UNVALIDATED` elements; requested fallback methods added (marked unvalidated under `$NO_IMPROVE`) and not added, per element; per text-reading element, the scraping method and, when one was needed, the `NScrapingOptions` value that yield its text, the attribute to read with Get Attribute instead, or that its text is unconfirmed. No other observations, quality notes, or suggestions.

## Multi-Step UI Flows

Elements may appear only after earlier interactions (compose after "New mail", confirmation after submit); the procedure sees the current state only.

> **Complete-then-advance.** Finish the full procedure, including OR registration, for all currently visible elements before advancing: an advance may irreversibly hide previous elements and break registration.
>
> **One pass per page.** Never capture all pages first and come back to preview their text: coming back means rebuilding each page's state. Never go back to a page already left for a check that was missed there either: report that text as unconfirmed at Output, and debug it only if the finished workflow reads the wrong text ([get-text-usage-guide.md § 4](get-text-usage-guide.md#4-debug-an-existing-definition-with-preview-text)).
>
> **Never test with `uip rpa uia interact` during capture** (autocomplete or button behavior); during capture, interact only advances to the next state for newly revealed targets.

### Capture Loop

1. **Capture the current state completely**, through OR registration; never stop at a raw selector.
2. **Advance within the page** with `uip rpa uia interact` on a captured element or its sibling (fill a field, open a list; [ui-automation-guide.md § Advancing UI State](../ui-automation-guide.md#advancing-ui-state)) and rerun the full procedure for newly visible elements, until the page has no target left to capture. Never explore ahead, and never navigate by typing a URL from memory or training knowledge.
3. **Confirm the page's text** (below). It is the last step on the page: never run the action that leaves the page (Save, Submit, navigation) before it.
4. **Leave the page** with that action, then repeat from step 1 until all targets are in OR.

**Confirm the page's text** (step 3), per text-reading element:

- **Value on screen at capture:** the procedure confirmed it ([uia-create-target-references.md § Confirm the text a ref extracts](uia-create-target-references.md#confirm-the-text-a-ref-extracts)).
- **Field the workflow fills and then reads back:** register it once, on the empty form: that one element serves both the activity that fills it and Get Text, whichever activity type it was created with. Then fill it (step 2) with the value the workflow enters, and confirm that it extracts the entered value with `preview-text` on its registered definition ([uia-create-target-references.md § Confirm the text of a definition](uia-create-target-references.md#confirm-the-text-of-a-definition)).
- **Value that appears or changes after an action** (a status, a computed or read-only value): confirm it the same way, in the state that shows the value the workflow reads.
- **Text reported as unconfirmed:** settle it now, while the page shows the value ([get-text-usage-guide.md § 4](get-text-usage-guide.md#4-debug-an-existing-definition-with-preview-text)).
- **Control flow branches on an empty value:** read an empty instance now ([get-text-usage-guide.md § 2](get-text-usage-guide.md#2-read-an-empty-instance-whenever-control-flow-branches-on-emptiness)).

**Never advance via partial `uip rpa run` / `debug start`:** workflow lifecycle may close app. A newly visible window of another process (sign-in, consent, system dialog): [uia-create-target-references.md § Cross-Process Helper Dialogs](uia-create-target-references.md#cross-process-helper-dialogs-sign-in-oauth-system-pop-ups). A target no bounded capture or advance can expose: [uia-create-target-references.md § Indication Fallback](uia-create-target-references.md#indication-fallback).

# Create Target References

Sections of the [Create Target Guide](uia-create-target-guide.md) that apply only when their condition holds.

## Confirm the text a ref extracts

Every target of a text-reading activity (Get Text, `NGetText`) passes this check before TARGET-7: a ref can identify the right control and still extract other text than the request wants.

```bash
uip rpa uia interact get-text eN $REMOTE
```

The expected text is the value the request wants read, as the window shows it now (the node's inline text in `tree.yml`, or `application-screenshot.png`). Not shown yet (a field the workflow fills before reading it back) -> skip the check for now ([uia-create-target-guide.md § Capture Loop](uia-create-target-guide.md#capture-loop)): keep the pick and report its text as unconfirmed at Output, with that reason. Printed text is that value, complete, with no other text -> keep the ref. Otherwise try, in order, until one yields it:

1. **Scraping methods and options:** `--scraping-method` `TextAttribute`, `Fulltext`, `Native` or `OCR` ([cli-reference.md § Get Text](cli-reference.md#get-text)); add `--allow-formatting` only with `Native` and `--ignore-hidden-text` only with `Fulltext`. The activity applies each option with that method alone, and the command rejects any other combination.
2. **A nearby ref** from `tree.yml` around the pick: a child when the pick returns more than the value, the parent when it returns only part of it, a sibling when the value sits beside it (a label next to its value). A ref that yields the expected text, with any method or option of step 1, and still fits the request replaces `$EREF_${INDEX}`.
3. **An attribute:** `uip rpa uia interact get-all eN $REMOTE` on the pick and those nearby refs. An attribute holds the expected text -> keep that ref and set `$ACTIVITY_TYPE_${INDEX}` to `GetAttribute`: the workflow reads that attribute with Get Attribute instead of Get Text ([get-text-usage-guide.md](get-text-usage-guide.md)). `GetAttribute` does not keep changing values out of the selector as `GetText` does, so in TARGET-7 make sure the selector identifies the element by no attribute whose value may change, the one being read included.

A region ref (`cve*`, `cvw*`, `sN`) is read with `--scraping-method OCR` (`Native` also works on desktop apps): the other methods can return the whole window's text. Step 3 does not apply to it.

Record what yielded the text for Output: the scraping method and, when one was needed, its option as the `NScrapingOptions` value (`AllowFormatting` or `IgnoreHiddenText`, never both), or the attribute. Nothing yields it -> keep the ref that fits the request best and report its text as unconfirmed at Output. An entry that later moves to the CV or semantic route drops this record, and one set to `GetAttribute` goes back to `GetText`: Get Attribute is not valid on that route's target, and the route confirms the text again ([9.2](#92-pick-refs-and-create-definitions), [10.2](#102-resolve-from-the-description)).

## Confirm the text of a definition

`preview-text` checks what a definition extracts, for a text-reading activity's target only: a found element (TARGET-4), which skips the ref check; each final definition before [TARGET-12](uia-create-target-guide.md#target-12-register-elements-in-the-object-repository) registers it, since resolving, improving, anchoring, refining and parametrizing after the ref check can leave a definition that extracts other text (no other entry is previewed); and a field the workflow fills and then reads back, after the fill ([uia-create-target-guide.md § Capture Loop](uia-create-target-guide.md#capture-loop)).

- **Found element:** stage its definition ([target-definition.md § Get from activity / Object Repository](target-definition.md#get-from-activity--object-repository)), one `found-<N>.json` per element, and preview it:

  ```bash
  uip rpa uia object-repository get-element-definition \
    --definition-file-path "$WORK_FOLDER/found-1.json" \
    --reference-id "$ELEMENT_REF_ID" \
    && uip rpa uia target-anchorable preview-text $REMOTE --targets "[{'definitionFilePath':'$WORK_FOLDER/found-1.json'}]"
  ```

- **Final definitions:** preview every `target-${INDEX}.json` as it will be registered in one call, one entry each, with the scraping method and option its ref check recorded ([§ Confirm the text a ref extracts](#confirm-the-text-a-ref-extracts)): `uip rpa uia target-anchorable preview-text $REMOTE --targets "[{'definitionFilePath':'$WORK_FOLDER/target-1.json'},{'definitionFilePath':'$WORK_FOLDER/target-3.json','scrapingMethod':'Fulltext'}]"`. A definition parametrized in [TARGET-11](#target-11-parametrize-and-add-fallback-methods) takes `--variables "{'<variable>':'<current item value>'}"` with the values its `validate` took; without them the command fails. Skip an entry set to `GetAttribute`, which reads an attribute, and an input the workflow fills and then reads back: it does not hold the value yet, so register it without a preview and preview it after the fill.

Printed text is the expected text, as § Confirm the text a ref extracts defines it -> record that scraping method and option for Output (a found element: the default method), replacing the ref's record. Otherwise retry with the scraping methods and options of the ref check's step 1 ([get-text-usage-guide.md § 4](get-text-usage-guide.md#4-debug-an-existing-definition-with-preview-text)) and record the one that yields it; none does, or the entry fails -> report the text as unconfirmed at Output, which does not keep the entry from registration. A definition storing `{{variable}}` tokens needs `--variables` ([cli-reference.md § Variables](cli-reference.md#variables)).

## Supplied screen reference

In TARGET-2, retrieve the supplied screen's definition and elements, and compare its `TargetApp` identity with the selector `resolve-defaults` printed: desktop `app=` plus compatible window identity; browser URL host. Mismatch -> stop; never query/register elements under supplied screen.

```bash
uip rpa uia object-repository get-screen-definition \
  --definition-file-path "$WORK_FOLDER/supplied-screen.json" \
  --reference-id "$SCREEN_REF_ID" \
  && cat "$WORK_FOLDER/supplied-screen.json"

uip rpa uia object-repository get-elements --parent-reference-id "$SCREEN_REF_ID" --recursive
```

## Launch values

`resolve-defaults` stores the live tab's URL in `TargetApp.Url`, and the executable that started a desktop app in `TargetApp.FilePath`, with `TargetApp.Arguments` and `TargetApp.WorkingDirectory`; an app that starts with command-line arguments gets them with `--arguments`. Use Application/Browser uses them only to open or start the app, as its open mode allows: the URL never affects finding the tab, and the launch settings are never used to find the window. Leave them as captured unless they must vary per run (environment base URL, per-item record page, per-environment install folder): then replace that segment with `{{variable}}` via `target-app update-definition --url` / `--file-path` / `--arguments` / `--working-directory` ([selector-variables.md § Browser URL](selector-variables.md#browser-url-target-app), [§ Desktop launch settings](selector-variables.md#desktop-launch-settings-target-app)). Substitute inside the captured value; never compose one or change its host (the host is the app identity TARGET-3 matches), and never point it at a different executable.

## Disambiguate with interact when tree is inconclusive

Interact resolves residual doubt, not routine confirmation; escalate only when several candidates share similar role/name (repeated rows/cards/cells, visible+hidden duplicates) and tree context cannot separate them, the pick is a generic/nameless node (`Container`, `Group`) identified by inference alone, or role or name fits the request only loosely. An `NGetAttribute` target: always `get-all` to choose the attribute to read. These checks select or confirm; never write selectors from their output:

- `uip rpa uia interact highlight eN $REMOTE`: box + screenshot path; read the image to verify the box sits on the intended control.
- `uip rpa uia interact get-all eN $REMOTE`: full live attributes; compare distinguishing `text`, `data-testid`, `automationid`, `position`. With no tree state separating visible from hidden duplicates, prefer refs whose live attributes indicate visibility.
- `uip rpa uia interact get eN items $REMOTE`: an `[items deferred]` DropDown/List omits its options from the tree; read `items` (also `selectedItem`, `selecteditems`) to disambiguate by contents. Prefer `get <attr>` over `get-all` when one attribute suffices.

## SAP web nodes

`[sap]` marks SAP web frameworks (Fiori/UI5, Web GUI, Ariba). Prefer the `[sap]` node over a plain parent/child with the same Name within 1-2 levels, even when its role is generic (`Container`, `Group`) and the plain node is native (`InputBox`, `Button`, `INPUT`): SAP attributes are richer and stabler.

## Retry capture with UIA framework

For unmatched/uncertain elements read `application-level-metadata.json` `subsystem`. Retry only `"aa"`; for `"uia"`, `"webctrl"`, `"html"`, `"java"`, etc., the current framework tree is richer, so proceed to the screenshot.

```bash
rm -f "$WORK_FOLDER/application-level-node-tree-info.json" "$WORK_FOLDER/application-level-metadata.json" "$WORK_FOLDER/application-screenshot.png" "$WORK_FOLDER/tree.yml"
uip rpa uia snapshot capture "$WREF" --folder-path "$WORK_FOLDER" --framework uia $REMOTE
```

Recapture replaces the tree; discard all prior `eN`, re-search. For multiple/no clear candidates, read `application-screenshot.png` once and correlate structure and visuals. Route remaining ambiguity by TARGET-5's matrix; list candidates only when no route remains.

## TARGET-9: Resolve Computer Vision elements

Initialize empty `$CV_ELEMENTS_FINAL` and `$CV_FAILED`. Each entry of `$CV_ELEMENTS` retains `$INDEX`, `$ELEMENT_NAME`, original description, and `$ACTIVITY_TYPE_${INDEX}`; set `$DEF_FILE=$WORK_FOLDER/target-${INDEX}.json`. `target-anchorable resolve-defaults` with `cve*`/`cvw*` refs creates a CV-only `TargetAnchorable`: `SearchSteps=CV`, scope copied from window, CV type/text/areas populated, no selector step.

Read [uia-improve-target-guide.md § Validate](uia-improve-target-guide.md#validate) and [§ CV](uia-improve-target-guide.md#cv) now, once per run; its [§ Stable CV text](uia-improve-target-guide.md#stable-cv-text) governs every `CvText` chosen below.

### 9.1 Capture the CV snapshot

```bash
uip rpa uia snapshot capture "$WREF" --folder-path "$WORK_FOLDER" --type cv $REMOTE
```

Success always writes `cv-tree.yml`, normally `cv-application-screenshot.png`; do not assume the screenshot exists unless stdout links it. Refs are 1-based (`cve1`, `cvw1`; `cve0`/`cvw0` invalid), ordered top-to-bottom/left-to-right:

```text
- Button [ref=cve4] "Submit" [Labels="Email","etc"]
  - Text [ref=cvw3] "First name"
- Text [ref=cvw7] "standalone label"
```

`cve*` = detected element; `cvw*` = OCR word. Nested words lie within their parent region and may occur under several containers. `[Labels=...]` exists only on `cve*` with saved anchor-word relations; prefer it for otherwise-equivalent candidates, then verify the highlight.

### 9.2 Pick refs and create definitions

Choose the expected CV type/ref for each entry: `Button` (clickable button with text/icon), `InputBox` (text field, search box, textarea), `CheckBox`, `RadioButton`, `CloseButton` / `MaximizeButton` / `MinimizeButton` (window buttons), `Icon` (small glyph without text), `ArrowButton` (arrow/chevron/expand), `Cell` (table/grid cell), `Text` (static label), `Image` (picture/logo), `Area` (generic region), `AnyText` (OCR text, no specific control), `AnyWordGroup` (group of words), `AnyIcon`, `Table` (data table/grid), `TableCell` (specific table cell). Grep boundedly, for example `(?i)submit` or `^\s*- Button \[ref=.*Total` on `cv-tree.yml`.

Prefer `cve*` for clickable/editable controls; use `cvw*` only for true standalone text. Expected type absent but the screenshot clearly shows the target -> use the closest type/ref and verify carefully. Avoid volatile text; choose stable text or a textless ref plus anchors. Multiple plausible candidates -> inspect the screenshot or box one with `uip rpa uia interact highlight $REMOTE cve4`; still ambiguous -> add the entry to `$CV_FAILED` with candidate refs and reason `AMBIGUOUS`; never invent.

Target of a text-reading activity: confirm the picked ref per [§ Confirm the text a ref extracts](#confirm-the-text-a-ref-extracts); the nearby refs to try are other `cve*`/`cvw*` refs.

Resolve all remaining entries once, carrying the TARGET-5 `name`/`description`:

```bash
uip rpa uia target-anchorable resolve-defaults --window-definition-file-path "$WINDOW_DEFINITION" --window-ref "$WREF" $REMOTE --output markdown \
  --refs "[{'ref':'$EREF_1','definitionFilePath':'$WORK_FOLDER/target-1.json','activityType':'$ACTIVITY_TYPE_1','name':'$ELEMENT_NAME_1','description':'$ELEMENT_DESCRIPTION_1'}]"
```

Never pass `--folder-path` (unsupported). It prints one section per entry: a successful CV entry lists `ReferenceId`, `DefinitionFilePath`, `SearchSteps` `CV`, and its `CvType`/`CvText` (a selector-based entry lists its `SearchSteps` and `FullSelector`/`FuzzySelector` instead); a failed entry lists `ReferenceId`, `IsSuccess` false and the error in `Message`. Map sections to entries by `ReferenceId`. Add failed entries to `$CV_FAILED` with status `ERROR`; exclude them from validation. A single-entry retry uses the same command with one ref and overwrites the slot.

### 9.3 Validate and refine

For each created definition, `$NO_IMPROVE=true` skips validation: add the entry to `$CV_ELEMENTS_FINAL` with status `CREATED_UNVALIDATED` and `no_improve=true`, then continue.

Otherwise validate and refine it per [uia-improve-target-guide.md § Validate and refine a CV target](uia-improve-target-guide.md#validate-and-refine-a-cv-target), binding `$ACTIVITY_TYPE`, `$ELEMENT_NAME` and `$ELEMENT_DESCRIPTION` to the entry's `_${INDEX}` values. Resolved -> `$CV_ELEMENTS_FINAL` with status `RESOLVED`, caption, and screenshot path. Unresolved -> `$CV_FAILED`: `NOT_FOUND` for absent/no usable ref, `AMBIGUOUS` when duplicates remain, `ERROR` for CLI/CV service failure.

The target of a text-reading activity that validation re-resolves from another ref than the one [9.2](#92-pick-refs-and-create-definitions) checked (`$NEW_EREF`, or a retried ref): a ref with other bounds can extract other text, so confirm that ref as 9.2 does before re-resolving from it; what it yields replaces the earlier record.

After all CV entries, if `$CONFIGURE_SEMANTIC=true`, move each `$CV_FAILED` entry to `$SEMANTIC_ELEMENTS`, preserving index, name, original description, activity type, and CV failure reason; TARGET-10 overwrites the same slot. If `$CONFIGURE_SEMANTIC=false`, retain `$CV_FAILED` for Output. Continue with the routing after TARGET-8's reassessment: TARGET-10, TARGET-11, TARGET-12.

## TARGET-10: Resolve Semantic elements

Initialize empty `$SEMANTIC_ELEMENTS_FINAL` and `$SEMANTIC_FAILED`. Not for screen-only. Semantic is the final standalone semantic-selector-only route, never layered on selector/CV and never anchored. Operate on each existing entry; set `$DEF_FILE=$WORK_FOLDER/target-${INDEX}.json`. For semantic target definition operations only use `target-anchorable resolve-defaults`, `update-definition`, `validate` and, in [TARGET-12](uia-create-target-guide.md#target-12-register-elements-in-the-object-repository), `preview-text`. Read [uia-improve-target-guide.md § Validate](uia-improve-target-guide.md#validate) and [§ Semantic](uia-improve-target-guide.md#semantic) now, once per run.

### 10.1 Ensure an application snapshot is loaded

Any earlier application/CV capture of this run satisfies; only if none exists:

```bash
uip rpa uia snapshot capture $REMOTE "$WREF" --folder-path "$WORK_FOLDER"
```

### 10.2 Resolve from the description

Derive one semantic description per entry per [uia-improve-target-guide.md § Stable description](uia-improve-target-guide.md#stable-description).

Target of a text-reading activity: check the description before resolving it. One entry at a time (each `semantic-find` replaces the earlier `sN` refs), find what the description matches and read the match per [§ Confirm the text a ref extracts](#confirm-the-text-a-ref-extracts):

```bash
uip rpa uia snapshot semantic-find "$WREF" "$SEMANTIC_DESCRIPTION_1" $REMOTE
uip rpa uia interact get-text s1 --scraping-method OCR $REMOTE
```

`semantic-find` prints up to three matches, each outlined on an annotated screenshot ([cli-reference.md § Semantic Find](cli-reference.md#semantic-find)): read the `sN` of the match that is the intended element. There is no nearby ref to try: on no match, too many, a match on another element, or text that is not the expected text, change the description so that it names the element holding the value, within § Stable description, then find and read again. Resolve from the description that yields the expected text.

Each entry uses `semanticDescription` instead of `ref` and carries the TARGET-5 `name`/`description`. `$WREF` is mandatory: there is no window-selector fallback, and omitting it yields `Could not find the application` even with a snapshot. Resolve all entries in one call:

```bash
uip rpa uia target-anchorable resolve-defaults $REMOTE \
  --window-definition-file-path "$WINDOW_DEFINITION" \
  --window-ref "$WREF" \
  --refs "[{'definitionFilePath':'$WORK_FOLDER/target-1.json','activityType':'$ACTIVITY_TYPE_1','semanticDescription':'$SEMANTIC_DESCRIPTION_1','name':'$ELEMENT_NAME_1','description':'$ELEMENT_DESCRIPTION_1'}]" \
  --output markdown
```

Each entry prints one section, in `--refs` order; semantic entries carry no ref, so `ReferenceId` is empty. On success: `SemanticDescription`, `DefinitionFilePath` `$DEF_FILE`, and a `Target` with `ScopeSelector`, `SearchSteps` and `SemanticSelector`. On failure: `IsSuccess` false, `SemanticDescription` and the error in `Message`. Map successes by `DefinitionFilePath`, failures by `SemanticDescription` (or by position when two entries share a description). Add failed entries to `$SEMANTIC_FAILED` with status `ERROR` and exclude them from validation.

### 10.3 Validate and refine

For each created definition, `$NO_IMPROVE=true` skips validation: add it to `$SEMANTIC_ELEMENTS_FINAL` with status `CREATED_UNVALIDATED` and `no_improve=true`, then continue.

Otherwise validate and refine it per [uia-improve-target-guide.md § Validate and refine a semantic target](uia-improve-target-guide.md#validate-and-refine-a-semantic-target), binding `$ACTIVITY_TYPE`, `$ELEMENT_NAME` and `$ELEMENT_DESCRIPTION` to the entry's `_${INDEX}` values. Resolved -> `$SEMANTIC_ELEMENTS_FINAL` with status `RESOLVED` and screenshot path. Unresolved -> `$SEMANTIC_FAILED` with the last validation message: `AMBIGUOUS` when several elements still match, otherwise `NOT_FOUND`; CLI/service failures `ERROR`. Exclude every failed slot from registration. Continue with successes (TARGET-11 when it applies, then TARGET-12) and report failures at Output; do not abort while any element or screen remains worth registering.

The target of a text-reading activity whose description is refined: check the new description as [10.2](#102-resolve-from-the-description) does before setting it.

## TARGET-11: Parametrize and Add Fallback Methods

For each `PARAMETRIZE_PENDING` entry, first apply value substitution ([§ When to parametrize](#when-to-parametrize-per-item-actions-in-a-loop)): read `SearchSteps`, then `update-definition --search-steps` with a `strictSelector` value (strict `Selector`) or a `fuzzySelector` value (`FuzzySelector`); verify the postcondition of [target-definition.md § Update](target-definition.md#update), then confirm with `validate $REMOTE --definition-file-path ... --variables "{'<variable>':'<item value>'}"` for an item of each kind the list holds. Name/description flags do not touch the selector; substitution precedes them.

Empty `$FALLBACK_METHODS` -> TARGET-12. Otherwise add to each element of the registration set (`$SELECTOR_ELEMENTS` + `$CV_ELEMENTS_FINAL` + `$SEMANTIC_ELEMENTS_FINAL`) the methods `$FALLBACK_METHODS` holds for it, and only those; for `auto`, the ones [uia-edit-target-guide.md § Fallback methods](uia-edit-target-guide.md#fallback-methods), **Which**, chooses. Follow only that section, on `$WORK_FOLDER/target-${INDEX}.json`: the definition is new, so the edit guide's staging and write-back do not apply, and TARGET-12 registers it. A parametrized entry's selector now carries its variable, so its added methods carry it too (§ Fallback methods, **Variables**), and every `enable-steps` and `validate` on it takes `--variables`. `$NO_IMPROVE=true` skips validating and refining the added methods: they stay enabled, unvalidated. A method that cannot be added never keeps an element from registration.

## When to parametrize: per-item actions in a loop

**Rule:** a selector matching more than one runtime item must carry the current item's distinguishing value via the loop variable, else it resolves to an arbitrary or stale match. `{{variable}}` input syntax and the `string.Format` form the CLI stores: [selector-variables.md § In definition files](selector-variables.md#in-definition-files).

Applies when an activity runs once per item in a loop (`ForEach` over rows/results/cards/entries) acting on the current item's element. Pin the varying value on the **item/row selector**, not only the leaf control. Do not drop the per-item value because an upstream step (search, filter, prior navigation) narrowed the UI to one match; that fails at runtime:

- Panes/lists don't clear between iterations — non-pinned selector matches a **stale** prior-item node.
- One query returns several qualifying nodes (variants, duplicates) — non-pinned selector is ambiguous.
- Lists repopulate asynchronously — selector resolves before the current item is present.

A `selector-intelligence evaluate` not-unique warning — any non-target ref under `Matching candidates` — is **blocking** for a looped target, not advisory.

A `PARAMETRIZE_PENDING` entry goes through 7.2 only as [uia-create-target-guide.md § Assess selector reliability](uia-create-target-guide.md#assess-selector-reliability) says; value substitution happens in TARGET-11, after it; wildcard only residue not derivable from the loop variable.

Parametrization is the value substitution of [target-definition.md § Update](target-definition.md#update), applied only to the selector this flow configured. Parametrize only the per-item varying value; keep constant constraints (labels, roles, fixed qualifiers) literal. Constant means the same on every item the loop meets, not only on the captured one: a list holding items of several kinds (an invoice and a credit note, an open and a closed order) can word one element differently per kind, so text that changes with the kind is residue. Use `*` only for a residue span not derivable from the loop variable, never over the discriminator.

### Choosing how to parametrize

Read the configured selector; follow the first match:

| Attribute to parametrize | Action |
|--------------------------|--------|
| **Already present** (strict or fuzzy) | Swap that literal value for `{{variable}}` token via `update-definition`, keeping exact attribute set. |
| **Missing from a strict selector** (`SearchSteps` contains `Selector`) | Discover it in [7.2](uia-create-target-guide.md#72-run-improvement-on-fragile-selectors-only) with `selector-intelligence get-selector-attributes`, confirm with `evaluate`, then parametrize the value it wrote. |
| **Missing from a fuzzy selector** (`SearchSteps` is `FuzzySelector`) | [7.2](uia-create-target-guide.md#72-run-improvement-on-fragile-selectors-only) does not act on fuzzy selectors. Parametrize a different already-present attribute expressing the same variation, or **abort** — never hand-add an attribute. |

### Worked example: per-item row in a results list

`ForEach` over `productName`; the loop body clicks the current result row's Add to Cart button. Several sellers list the same product; only the `Contoso` listing qualifies. `resolve-defaults` on the first item returns:

```xml
<ctrl name='Results' role='table' /><ctrl name='View Wireless Mouse M185 by Contoso Wireless Mouse M185 Contoso Electronics *' role='row' rowName='Wireless Mouse M185  Contoso' /><ctrl name='Add to Cart' role='push button' />
```

Substitute per attribute, tag list and attribute names unchanged: `name` -> `'View {{productName}} by Contoso*'` (only the first product-name occurrence; the trailing residue, not derivable from the loop variable, becomes `*`; `by Contoso` stays literal as the discriminator excluding other sellers' rows); `rowName` -> `'{{productName}}  Contoso'` (keep `rowName` two-space gap verbatim):

```bash
uip rpa uia target-anchorable update-definition \
  --definition-file-path "$WORK_FOLDER/target-3.json" \
  --search-steps "{'strictSelector':{'value':'<ctrl name=\'Results\' role=\'table\' /><ctrl name=\'View {{productName}} by Contoso*\' role=\'row\' rowName=\'{{productName}}  Contoso\' /><ctrl name=\'Add to Cart\' role=\'push button\' />'}}"
```

Then validate the stored `string.Format` selector against a live item of each kind the list holds: `target-anchorable validate $REMOTE --definition-file-path ... --variables "{'productName':'<current item value>'}"` (prints the highlighted screenshot; every `{{variable}}` on target and anchors needs an entry, else the command fails naming it; JSON shape: [`variables.schema.json`](schemas/variables.schema.json)). Pick the `--search-steps` entry from `SearchSteps`: strict `Selector` -> `strictSelector`; `FuzzySelector` -> `fuzzySelector`.

## Cross-Process Helper Dialogs (Sign-in, OAuth, System Pop-ups)

Sign-in, consent, or system dialogs may run in a **separate process**, not as a window of the app. Whether one needs its own card: [xaml-authoring-guide.md § Cross-Process Helper Dialogs](xaml-authoring-guide.md#cross-process-helper-dialogs-sign-in-oauth-system-pop-ups); coded workflows attach its screen on its own handle ([coded-authoring-guide.md § Screen Handle Affinity](coded-authoring-guide.md#screen-handle-affinity)).

### Capturing Targets for Helper Processes

Finish/register the host trigger, run [Window Baseline](../ui-automation-guide.md#window-baseline), then launch the helper via `uip rpa uia interact` (e.g. "Sign In"). Configure the newly visible helper window, register its elements, continue. Treat it as its own Complete-then-advance capture screen; never capture through the host selector.

## Indication Fallback

Use indication only when the activity is unsupported ([Rule 1](uia-create-target-guide.md#rules)), or bounded automated advancement/capture cannot expose the target. Post-interaction visibility alone is not indication criterion: if `interact` can expose the target, finish current-state OR registration, advance, then rerun the procedure. Indication requires user to physically click target. Steps, response shape, coded/XAML OR regeneration, CLI reference: [indication-fallback-workflow.md](indication-fallback-workflow.md).

## CLI Pitfalls

Canonical flags, values, artifact names: search [cli-reference.md](cli-reference.md); do not read the full file.

- **`snapshot capture` fails:** app not running, minimized, or invisible.
- **`resolve-defaults` fails:** invalid ref, or element missing.
- **`Target eN not found in snapshot` / `Target eN is stale`:** required snapshot absent (capture first), or ref disappeared/belongs to a replaced snapshot. In remote mode it usually means the refs came from a local `snapshot capture`; re-capture with `--remote`.
- **Definition-file errors** (`Invalid '--refs' value`, a definition with no name): [target-definition.md](target-definition.md).
- **`--remote` on a local-only command fails:** drop the flag. `uip rpa indicate-*` always runs on this machine; for every `uip rpa uia` command, check [cli-reference.md § Remote support](cli-reference.md#remote-support).
- **Interact `unknown option`:** actions accept only interaction-shape flags; discovery/global folder, ref, project-dir-style flags belong to other families.
- **`Could not retrieve the activity from the workflow`:** not an activity-id/display-name/reference-ID issue. Stop after **first** failure for a reference; embed it ([uia-target-attachment-guide.md § Fallback](uia-target-attachment-guide.md#fallback-embedding-or-entries-when-linking-fails)).

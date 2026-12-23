# Improve Target Guide

Improving a target makes its [definition](target-definition.md) identify the **same** element more reliably; it never searches for a different one. Each targeting method is improved through its own search step; read only the section you are sent to:

| `SearchSteps` | Improved by | Section |
|---|---|---|
| `Selector` (strict) | hardening the selector with `selector-intelligence` | [§ Selector](#selector) |
| `CV` | tightening text, accuracy, occurrence or anchors | [§ CV](#cv) |
| `SemanticSelector` | refining the description | [§ Semantic](#semantic) |

`FuzzySelector`, `TextNative` and `Image` steps are never improved; a fuzzy selector is disambiguated with an anchor instead.

## Selector

### Reliability criteria

A strict selector is reliable only if all hold:

1. Every tag has a developer/semantic identifier appropriate to type (`automationid`, `name`, `role`, `aria-label`, `id`, `app`, `cls`); all-last-resort identifiers fail.
2. No purely positional `idx`, `tableRow`, `tableCol`, etc.
3. Values stable: reject purely numeric generated IDs, CSS-in-JS hashes such as `css-1wq41pf`, component IDs with 3+ structural dot segments, framework hashes in tag names.
4. Activity-safe for the definition's `activityType`: `GetText`/`SetText`/`TypeInto` do not primarily identify by `text`, `aaname`, `visibleinnertext`, `innertext`, or a `uia` text element's `name`; `Check`/`Uncheck` not by `checked`/`aastate`; `SelectItem` not by `selecteditem`/`value`.
5. Good structure: typically ~2 tags; 4+ over-specified/fragile; 2-3 meaningful attributes per tag.
6. No `css-selector` attribute.
7. Uniquely resolvable: no tag matches more than one runtime node — fails when wildcard or shared text covers the discriminating value, not merely for containing one. Check, do not assume: per row/card/section scope tag, count matching siblings around the target's `[ref=eN]` in `tree.yml`. Any non-target ref under `selector-intelligence evaluate`'s **Matching candidates** fails this criterion; "matches the first of several" always fails.

Criteria 4 and 7 are element-only; a window selector is judged by 1-3, 5 and 6.

### Improve a selector

Improvement rewrites only a strict `Selector`: the main `TargetAnchorable`'s `FullSelectorArgument`, never an anchor's (an unreliable anchor is replaced, [uia-create-target-guide.md § 8.4](uia-create-target-guide.md#84-wire-the-anchors)). Read the definition's `SearchSteps` first and improve only when it contains `Selector`; never infer it. A window selector is only stabilized ([§ Stabilize a window selector](#stabilize-a-window-selector)).

Inputs: `$DEF_FILE` (the definition), `$EREF` (the target's `eN` in the current snapshot), `$CURRENT_SELECTOR` (its `FullSelectorArgument`) and `$ACTIVITY_TYPE` (its `activityType`). Judge against [§ Reliability criteria](#reliability-criteria). The seed must match the target: improvement hardens it, it does not find a better target. Prefer a unique volatile seed over a generic one; a seed that lost its target is restored with `target-anchorable resolve-defaults` against `$EREF`.

Before the first selector you improve, read [`selector-improvement-guide.md`](selector-intelligence/selector-improvement-guide.md), once per run, never again between selectors.

The commands below read the tree already captured or loaded; capture nothing new, since a re-capture re-mints every `eN`. Improve one selector at a time, steps 1-4 to a conclusion before the next. A selector ends **improved** (step 4), **reliable** (step 2: it needs no change) or **unimproved** (left as it was, still unreliable); the caller decides what follows an unimproved one: an anchor, another targeting method, or a warning.

**Step 1 -- Discover what the tree offers.** Author nothing yet:

```bash
uip rpa uia selector-intelligence get-ancestors "$EREF" --selector "$CURRENT_SELECTOR" $REMOTE
uip rpa uia selector-intelligence get-selector-attributes "$EREF" $REMOTE
```

`get-ancestors` prints the ancestor chain top-down, one line per node with role, name and `eN` ref, annotating each ancestor with the `--selector` tag that matches it. It is the only legal source of additional tags (an added tag must come from the target's ancestry, guide hard rule 3), and shows tags to *remove*: an annotated intermediate container adding no reliability. A `--selector` that misses the target exits nonzero and names the divergent tag: a diagnosis of the current selector, not a failure of discovery. With `{{variable}}` tokens in `$CURRENT_SELECTOR`, pass their values with `--variables` ([cli-reference.md § Get Ancestors](cli-reference.md#get-ancestors)); the annotated and divergent tags keep their tokens.

`get-selector-attributes` prints one node's selector-participating attributes verbatim, empty values included; repeat it per node to include: the target first, then each ancestor worth adding. These outputs are the only legal attribute source -- never lift attributes from `tree.yml`, a screenshot, or `interact get-all`. Values print double-quoted: copy the text between the outer quotes, which never belong in it; padding inside them is part of the value and must be reproduced exactly.

**Step 2 -- Judge the findings** against the guide and criteria 1-7 with `$ACTIVITY_TYPE`. Something usable -> step 3. Nothing raises reliability (no attribute, no added ancestor tag) -> stop: reliable when `$CURRENT_SELECTOR` already meets criteria 1-7 (evaluate it as in step 3), otherwise unimproved.

**Step 3 -- Evaluate the candidate.** Author the improved selector so it satisfies criteria 1-6 in its own right, then evaluate it before writing it anywhere; `evaluate` settles criterion 7:

```bash
uip rpa uia selector-intelligence evaluate $REMOTE --selector "$IMPROVED_SELECTOR" --refs "['<ref of tag 1>','<ref of tag 2>',...]"
```

`--refs` pairs positionally with the selector's tags: one `eN` ref per tag, same order, each taken from the step 1 `get-ancestors` line that tag matches. Never add `idx` -- evaluate recomputes it (guide hard rule 4). With `{{variable}}` tokens, pass `--variables` ([cli-reference.md § Evaluate](cli-reference.md#evaluate)); the computed `idx` on a tag using variables is its position for the passed values. Failure exits nonzero reporting only the reason: fix it and evaluate again.

Accept the selector only when all three hold:

1. The command succeeded.
2. **Matching candidates** lists `$EREF` alone. Every ref listed matches the selector exactly, so any other one is a collision and fails.
3. **Feedback** raises nothing to address -- not unique, target not among the candidates, and duplicated attribute values each fail.

Otherwise revise from step 1's output and evaluate again. After three rejected attempts, stop, unimproved.

**Step 4 -- Persist.** `$EVALUATED_SELECTOR` is step 3's **Evaluation** selector with every apostrophe rewritten as `\'`; `$WINDOW_SELECTOR` is the definition's current `ScopeSelectorArgument`, unchanged. The selector is then improved: step 3 already settled criteria 1-7.

```bash
uip rpa uia target-anchorable update-definition \
  --definition-file-path "$DEF_FILE" \
  --scope-selector "$WINDOW_SELECTOR" \
  --search-steps "{'strictSelector':{'value':'$EVALUATED_SELECTOR'}}"
```

### Stabilize a window selector

A window selector -- a `TargetApp`'s `Selector`, or a `TargetAnchorable`'s `ScopeSelectorArgument` -- takes at most two edits: its `title`, and a browser tab's `url`. Nothing is discovered or added. Inputs: `$DEF_FILE` (the definition to write), `$WREF` (the window's `wN`/`bN` in the current `window-tree.yml`) and `$CURRENT_WINDOW_SELECTOR`. The selector ends **stabilized** (step 2 accepted a trimmed value), **stable** (nothing needed an edit) or **unstabilized** (step 2 rejected the trimmed value); the last two keep `$CURRENT_WINDOW_SELECTOR`, and the caller decides what an unstabilized selector means.

**Step 1 -- Trim the title.** If `title` includes volatile page content beyond app identity, keep only a stable app-identifying substring with wildcards (`title='*10 Unread - dan@ - Outlook*'` -> `title='*Outlook*'`). Kept text must be an original substring ignoring wildcards; the rest of the selector stays byte-identical. A title free of volatile content stays unchanged. A title that must also match a value it shares no text with, such as `Calculator` on a German system (`Rechner`), becomes `*`, provided the selector's other attributes identify the window alone.

**Step 1a -- Trim a browser tab's `url` to its site.** `resolve-defaults` stores the address of the page captured with `*` after it (`url='http://127.0.0.1:8701/orders.html*'`), and `url` matches scheme, host, port and path: once the tab moves to another page of the site, the selector finds no tab. Keep the scheme, host and port and replace the path with `*` (`url='http://127.0.0.1:8701/*'`), as [html-instructions.md](selector-intelligence/tag-names-instructions/html-instructions.md) states. A tab on another host or port, such as the same application in another environment, matches neither form. A selector with nothing to trim in step 1 or 1a is stable: go to step 3.

**Step 2 -- Evaluate the candidate** before writing it:

```bash
uip rpa uia selector-intelligence evaluate $REMOTE --selector "$STABILIZED_WINDOW_SELECTOR" --refs "['$WREF']"
```

It passes when the command succeeds and **Feedback** raises nothing besides several matching windows: unlike [criterion 7](#reliability-criteria) for elements, that is no failure for a window. Accept a passing candidate, unless the original title told those windows apart (compare the **Matching candidates**' titles in `window-tree.yml`): then the trim was too broad, as `Acme CRM - Customers (12 open)` -> `*Acme CRM*` also matching `Acme CRM - Settings`. `evaluate` scores the same captured tree every time, so never re-run a candidate: revise it once (trim what the error or **Feedback** names, or keep more of a too-broad title, `*Acme CRM - Customers*`), and accept the revision if it passes, even when several windows still match; otherwise the selector is unstabilized: go to step 3. A result matching several windows carries `idx='*'` on its window tag, so at runtime any of them will do. `$EVALUATED_WINDOW_SELECTOR` is the **Evaluation** selector of the accepted result.

**Step 3 -- Persist** `$NEW_WINDOW_SELECTOR`: `$EVALUATED_WINDOW_SELECTOR` when stabilized, otherwise `$CURRENT_WINDOW_SELECTOR`. Skip when `$DEF_FILE` already holds it (the definition `resolve-defaults` just wrote). A `TargetApp` takes `target-app update-definition --definition-file-path "$DEF_FILE" --selector "$NEW_WINDOW_SELECTOR"`; a `TargetAnchorable`'s scope, `target-anchorable update-definition --definition-file-path "$DEF_FILE" --scope-selector "$NEW_WINDOW_SELECTOR"`.

## Validate

Validate an improved targeting method on its own: the whole definition can pass on another of its methods, such as a sound strict selector beside a CV step that would fail alone. `$STEP` is the method's [search step name](cli-reference.md#search-step-names):

```bash
uip rpa uia target-anchorable validate $REMOTE --step $STEP --definition-file-path "$DEF_FILE"
```

- Exit `0`: found; `Screenshot` holds the screenshot path when one was taken. Read it and confirm the intended element: a match can be the wrong sibling.
- Exit `1`, not found. No candidate: hidden, occluded, stale, or a wrong selector, ref or description. CV, image, and semantic with the `Image` find method also miss an element outside the visible part of the window: scroll it into view (`interact scroll-into-view`) and validate again.
- Exit `1`, several elements match, so the target could not be uniquely identified.

`target-anchorable validate` and `preview-text` find a browser tab by the address saved when the target was captured (the definition's `BrowserURL`: host and path, without the port), not by the scope selector's `title` and `url`. With several tabs open on that host they search the first: a target in another tab is not found, and one in the first is found, and its tab brought forward, even when the scope names another tab. `target-app validate` searches the window selector as written and selects the tab it matches. Validate with the target's tab the only one open on its host, or the first.

A failed validation is not proof of absence, and a generated default often fails: refine and validate again after every change. Allow at most three refinements per definition. After the third, the definition is unresolved -- ambiguous if the last result was several matches, otherwise not found -- and keeps the last validation message. Do not publish an unresolved definition ([target-definition.md § Validate](target-definition.md#validate)).

Re-resolving ([target-definition.md § Create](target-definition.md#create)) takes `$WINDOW_DEFINITION`, the definition of the target's window, `$WREF`, and the definition's `activityType`, `name` and `description` again, as `$ACTIVITY_TYPE`, `$ELEMENT_NAME` and `$ELEMENT_DESCRIPTION`.

## CV

Applies to a definition whose `SearchSteps` include `CV`. Refinement reads what CV sees in `cv-tree.yml` and takes anchor refs from it. Without a current CV snapshot of `$WREF`, capture one into a work folder `$CV_FOLDER`:

```bash
uip rpa uia snapshot capture "$WREF" $REMOTE --type cv --folder-path "$CV_FOLDER"
```

### Stable CV text

`CvText` matches at runtime. Prefer button captions, static labels, menu items, tabs, column headers. Avoid typed contents, dates/times, counters, prices, badges, session IDs, user names, emails, tenants, environment text. Replace only a volatile caption span with `*`. If every distinguishing string is volatile, change ref, occurrence, or anchors instead of tightening text. A `GetText` target has no `CvText` ([selection-activity-types.md](selection-activity-types.md)): tell it apart with an anchor (refinement 4 below), not with text.

### Validate and refine a CV target

Validate with `$STEP=CV` ([§ Validate](#validate)). Found the intended element -> resolved. Found another element -> refinement cannot move a definition to another element: choose `$NEW_EREF`, re-resolve the definition from it, then validate again:

```bash
uip rpa uia target-anchorable resolve-defaults $REMOTE \
  --window-definition-file-path "$WINDOW_DEFINITION" \
  --window-ref "$WREF" \
  --refs "[{'ref':'$NEW_EREF','definitionFilePath':'$DEF_FILE','activityType':'$ACTIVITY_TYPE','name':'$ELEMENT_NAME','description':'$ELEMENT_DESCRIPTION'}]" \
  --output markdown
```

Not found or several matches -> compare same-type/similar-text candidates in the tree and screenshot. No plausible candidate -> retry a better ref if any; the element is not found only when no usable ref remains. Plausible duplicates -> try applicable refinements in order, each with `target-anchorable update-definition --definition-file-path "$DEF_FILE" --search-steps "<json>"`:

1. Tighten stable text, `{'cv':{'text':'$MORE_SPECIFIC_TEXT'}}`, copied from `cv-tree.yml` as CV read it, not from the DOM text or display name. A caption CV reads as a child word under a `""` control still matches that control. The text is case-sensitive and matched as `searchMode` says. `Fuzzy` (the default of new targets) takes every character as written, so `.`, `|`, `*`, `?` are literal, and finds the text as a substring. `Wildcard` makes `*` any characters within one group of words and `?` exactly one, and the pattern must cover whole words; set it with the text, e.g. `{'cv':{'text':'Invoice *','searchMode':'Wildcard'}}`. `Regex` uses the text as a regular expression only, without fuzzy matching, and an invalid expression is an error. `FuzzyAndRegex` (the default of targets whose `Version` is below `V8`) uses the text as a regular expression when it is a valid one. With `Fuzzy`, `Wildcard` and `FuzzyAndRegex`, fuzzy matching is on via `CvTextAccuracy` (>0, <=1; default 0.7); with `Fuzzy` and `Wildcard` an accuracy of 1 turns it off. Retaining the distinctive caption span is valid. A text that leaves the target not found is cleared with `{'cv':{'text':''}}`.
2. Different captions colliding fuzzily -> raise accuracy, `{'cv':{'accuracy':$CV_TEXT_ACCURACY}}`.
3. True duplicate captions only -> the intended 1-based top-to-bottom/left-to-right occurrence, `{'cv':{'occurrence':$CHOSEN_OCCURRENCE}}`; never use occurrence for textless controls.
4. Add a nearby distinctive anchor, especially for textless `InputBox`, `Cell`, `TableCell`, or icon; avoid sibling-colliding text:

   ```bash
   uip rpa uia target-anchorable add-anchor $REMOTE --element-ref "$AREF" --window-ref "$WREF" --definition-file-path "$DEF_FILE"
   ```

   It prints the added anchor's `"Index": {N}`, its slot; use it as `$SLOT`. Accepts `--name`, `--description`. Never pass `--folder-path`. Refine with `target-anchorable update-anchor-definition --definition-file-path "$DEF_FILE" --index $SLOT --search-steps "{'cv':{'text':'$ANCHOR_TEXT'}}"`. If one anchor is insufficient, a second must use different relative geometry, not reinforce the same side.

Validate again after every text, accuracy, occurrence or anchor change.

## Semantic

Applies to a definition whose `SearchSteps` include `SemanticSelector`.

### Stable description

A semantic description is plain natural language naming the control and its identifying UI details, no selector syntax. It is matched at runtime against whatever is on screen then, so identify the element by what stays the same:

- **Identify by:** control type/role (button, text box, checkbox, dropdown, cell); its static caption, label, or placeholder; the adjacent static label it belongs to; its section, panel, dialog, tab, or column header; stable relative position (`in the top-right toolbar`, `the first row of the results table`).
- **Never mention:** anything the user or the app can change -- current contents of a text box or editable cell, selected dropdown item, checkbox/toggle state, dates/times, counters, totals, prices, badge numbers, session/order/record IDs, user names, emails, tenant or environment names, row data values.
- **Say what the element is and where, not what it currently holds:** `the username text box under the Sign in heading`, not `the text box containing john_doe`. Avoid quoting captions inside the description; if an apostrophe is unavoidable, escape it.

### Validate and refine a semantic target

Validate with `$STEP=Semantic` ([§ Validate](#validate)). Found the described element -> resolved. Found another element, or not found -> refine the description (add a distinguishing role, adjacent label, section, or relative position) and set it in place:

```bash
uip rpa uia target-anchorable update-definition --definition-file-path "$DEF_FILE" --search-steps "{'semantic':{'value':'$NEW_DESCRIPTION'}}"
```

Only the description changes: a selector and its anchors stay, and so does the informative screenshot taken when the definition was created. A failed command counts as a failed attempt.

Resolved with a refined description on a semantic-only definition (`SearchSteps=SemanticSelector`) -> re-resolve it once from the final description ([§ Validate](#validate)), so its informative screenshot shows the matched element, then validate it once more:

```bash
uip rpa uia target-anchorable resolve-defaults $REMOTE \
  --window-definition-file-path "$WINDOW_DEFINITION" \
  --window-ref "$WREF" \
  --refs "[{'definitionFilePath':'$DEF_FILE','activityType':'$ACTIVITY_TYPE','semanticDescription':'$NEW_DESCRIPTION','name':'$ELEMENT_NAME','description':'$ELEMENT_DESCRIPTION'}]" \
  --output markdown
```

Skip the re-resolve for a definition carrying other settings to keep (wait settings, click offset), and for a semantic step beside a selector, whose selector and anchors it would drop. Skipped, or the entry failed (`IsSuccess` false) -> keep the updated definition and report its informative screenshot as stale.

# Recover Selector Guide

Repairing a target definition whose selector no longer finds its element — element not found, several matches, selector stopped working, runtime failure. It has to be re-derived against the current tree.

Recovery repairs an **existing** definition in place: staged from its source and written back to it ([target-definition.md § Update](target-definition.md#update)).

**`$REMOTE`** in a command is a placeholder you replace in the text before running it, never a shell variable: an unset shell variable expands to nothing and silently runs the command on this machine. When the target lives on a remote machine (robot) reached through a remote session, write `--remote` in its place ([ui-automation-guide.md § Live authoring on a remote machine](../ui-automation-guide.md#live-authoring-on-a-remote-machine---remote)); otherwise delete it.

## RECOVER-1: Stage the definition from its source

Start from an empty folder. Never reuse artifacts from a create target run or an earlier recovery; they may reference another window or app state:

```bash
rm -rf "<PROJECT_DIR>/.local/.uia/.recover-target" && mkdir -p "<PROJECT_DIR>/.local/.uia/.recover-target"
```

`<PROJECT_DIR>` is `$PROJECT_DIR`, or the current directory without it, as an absolute native-host path. Set `$FOLDER` to that folder's path. Several broken targets of one window share one pass: stage each as `$FOLDER/target-<N>.json`, and capture and repair their window once (RECOVER-2, RECOVER-3), writing its selector into each. The rest runs per target, with `target.json` standing for its `target-<N>.json`.

Stage the definition from where it lives, an Object Repository reference or a XAML activity ([target-definition.md § Get from activity / Object Repository](target-definition.md#get-from-activity--object-repository)), so RECOVER-5 writes the repaired selector back to the same place.

```bash
uip rpa uia object-repository get-element-definition \
  --definition-file-path "$FOLDER/target.json" \
  --reference-id "$OR_REF"
```

```bash
uip rpa uia target-anchorable get-definition \
  --definition-file-path "$FOLDER/target.json" \
  --activity-id "$ACT_REF" \
  --workflow-file-path "$XAML_REL_PATH"
```

A `TargetApp` stages with `object-repository get-screen-definition` or `target-app get-definition`, per the same table.

An activity whose target references an Object Repository entry takes the OR form. When the staged `activityType` is `None` and every activity that uses the entry has the same type, set that type with `target-anchorable update-definition --activity-type` before RECOVER-4, so the [reliability criteria](uia-improve-target-guide.md#reliability-criteria) match the activity (`GetText` avoids content-reflecting attributes, `Check` avoids state attributes). An entry that activities of different types use keeps `None`.

## RECOVER-2: Choose the snapshot source

The tree everything resolves against comes from one of two places, depending on whether the application is reachable.

| Situation | Source |
|---|---|
| App not reachable — runtime data or a failure dump shipped from elsewhere | Copy the as-received files into `$FOLDER`, then `snapshot load $REMOTE --folder-path "$FOLDER"` |
| App reachable | `snapshot capture $REMOTE` for the desktop tree, then `snapshot capture $REMOTE "$WREF"` for that window's element tree |

```bash
uip rpa uia snapshot capture $REMOTE --folder-path "$FOLDER" && cat "$FOLDER/window-tree.yml"
uip rpa uia snapshot capture $REMOTE "$WREF" --folder-path "$FOLDER"
```

Take `$WREF` from `window-tree.yml`: match the definition's window selector ([target-definition.md § Contents](target-definition.md#contents)) against it when that selector still works, otherwise pick the window by its listed name/app. The desktop capture takes no definition, so a broken window selector does not affect it. Already holding the window's `wN`/`bN`? Run the second command only.

Capturing here is safe — recovery owns the session. A `TargetApp` definition needs the desktop tree only; skip the app-level capture.

## RECOVER-3: Repair the window selector when the window itself is gone

Only when the definition's window selector matches nothing: a `TargetApp`'s `Selector`, or a `TargetAnchorable`'s scope. A `TargetApp` is fully repaired here and skips RECOVER-4. A `TargetAnchorable` gets its window fixed first, so element recovery sees a resolvable scope; only the scope is written, which leaves the element selector intact as reference material. For an Object Repository element, repair its screen too: stage it as `$FOLDER/screen.json`, set the repaired `$NEW_WINDOW_SELECTOR` as its `Selector`, and write it back with its elements' scopes ([object-repository-guide.md § Update an existing screen](object-repository-guide.md#update-an-existing-screen)).

Identify the target window in `window-tree.yml`: the `$WREF` node if you resolved one, otherwise by name/app, saving its ref as `$WREF`. Then repair its selector:

- **App reachable.** Resolve a fresh window selector for the window into a scratch definition, never into the staged one, which would lose its metadata and launch settings. `$TARGET_NAME` is the staged definition's name; the scratch file is never published:

  ```bash
  uip rpa uia target-app resolve-defaults $REMOTE \
    --refs "[{'ref':'$WREF','definitionFilePath':'$FOLDER/window.json','name':'$TARGET_NAME'}]" \
    --output table
  ```

  Stabilize the printed `Selector` per [uia-improve-target-guide.md § Stabilize a window selector](uia-improve-target-guide.md#stabilize-a-window-selector) with `$DEF_FILE=$FOLDER/window.json`, so the scratch that RECOVER-4 copies the scope from holds the result. Then write its `$NEW_WINDOW_SELECTOR` into the staged definition whatever the outcome, as the `Selector` of a `TargetApp` or the scope of a `TargetAnchorable`:

  ```bash
  uip rpa uia target-app update-definition \
    --definition-file-path "$FOLDER/target.json" \
    --selector "$NEW_WINDOW_SELECTOR"
  ```

  ```bash
  uip rpa uia target-anchorable update-definition \
    --definition-file-path "$FOLDER/target.json" \
    --scope-selector "$NEW_WINDOW_SELECTOR"
  ```

- **App not reachable.** `resolve-defaults` cannot run: it needs the live window. Seed the window selector from the `$WREF` node instead: `$WINDOW_SEED` keeps the dead selector's tag and attribute names, each value taken from `selector-intelligence get-selector-attributes "$WREF" $REMOTE`. An attribute the node no longer reports is dropped, and a dead wildcarded value that still matches the new one is kept. Evaluate it with `selector-intelligence evaluate $REMOTE --selector "$WINDOW_SEED" --refs "['$WREF']"` and accept it when the command succeeds and **Matching candidates** lists `$WREF`. Otherwise revise it once from the printed attributes; rejected again, report the dead window selector and stop. `$CURRENT_WINDOW_SELECTOR` is the accepted **Evaluation** selector. Stabilize it per [uia-improve-target-guide.md § Stabilize a window selector](uia-improve-target-guide.md#stabilize-a-window-selector) with `$DEF_FILE=$FOLDER/target.json`, so its step 3 writes the staged definition.

Unstabilized, either way: report the volatile title along with the repair.

Target window absent from `window-tree.yml` entirely: report the dead scope selector and stop — the application is not running the window this definition targets. Window found but no app-level tree staged: apply the repaired scope, report that element recovery needs a capture at that window, stop.

## RECOVER-4: Re-identify the target, then rebuild its selector

The broken selector no longer finds the element, so the element has to be found again before any selector can be authored. This is the step recovery owns — [selector improvement](uia-improve-target-guide.md#improve-a-selector) hardens a selector that already matches and will not search for a target.

Locate the element in the captured tree from what the definition still tells you: its metadata `name`, `description` and `activityType`, and the attribute values in the stale selector as search hints. Correlate against `application-screenshot.png` when the tree alone is inconclusive. Follow [TARGET-6](uia-create-target-guide.md#target-6-identify-element-reference) for the search and disambiguation rules; save the resulting `eN` as `$EREF`.

With `$EREF` known, rebuild the selector as the create target procedure does, but in a scratch definition: re-resolving replaces the file it writes, and the staged target must keep everything besides its selector (click offset, wait settings, other targeting methods, anchors). Only the rebuilt selector is copied back:

1. **Default selector.**

   - **App reachable.** Run [TARGET-7.1](uia-create-target-guide.md#71-get-the-default-selector)'s `target-anchorable resolve-defaults` against `$EREF` with the staged `activityType`, writing the scratch `$FOLDER/element.json`. Its `--window-definition-file-path` is RECOVER-3's `$FOLDER/window.json`; when RECOVER-3 did not run, create that file first with RECOVER-3's `target-app resolve-defaults` command. A scratch on `FuzzySelector` (anchors added by the project settings) is made strict, converted without a live search:

     ```bash
     uip rpa uia target-anchorable enable-steps $REMOTE \
       --definition-file-path "$FOLDER/element.json" \
       --search-steps "{'strictSelector':{}}"
     ```

   - **App not reachable.** `resolve-defaults` cannot run, so seed the selector instead: `$SEED` is the last tag of the stale `FullSelectorArgument` with its attribute names, each value taken from `selector-intelligence get-selector-attributes "$EREF" $REMOTE`. Evaluate it with `selector-intelligence evaluate $REMOTE --selector "$SEED" --refs "['$EREF']"` and accept it when the command succeeds and **Matching candidates** lists `$EREF`; other candidates are left for step 2 to rule out. Otherwise revise it once from the printed attributes; rejected again, report that the selector could not be rebuilt and stop. `$EVALUATED_SEED` is the accepted **Evaluation** selector with every apostrophe written as `\'`, set with `--search-steps "{'strictSelector':{'value':'$EVALUATED_SEED'}}"`. A strict `Selector` target needs no scratch: set it in `$FOLDER/target.json` with `update-definition`, improve it there, and skip step 3. A `FuzzySelector` target needs one: `enable-steps` turns its fuzzy selector off, which on the staged target would remove the anchors no other step uses ([Target.md § When anchors apply](../activities/common/Target.md#when-anchors-apply)), and step 3's `fuzzify` does not bring them back. `cp "$FOLDER/target.json" "$FOLDER/element.json"`, then set it in the copy with `enable-steps $REMOTE`.

2. **Improve.** [uia-improve-target-guide.md § Improve a selector](uia-improve-target-guide.md#improve-a-selector) with `$DEF_FILE` the definition step 1 wrote and `$CURRENT_SELECTOR` its `FullSelectorArgument`, to discover attributes and ancestor tags, evaluate a candidate, and write the accepted selector. Unimproved: it keeps the selector step 1 gave it; carry on all the same and report it unreliable along with the repair.

3. **Copy into the staged definition**, by its `SearchSteps`. A strict `Selector` takes the scratch's `FullSelectorArgument` as `strictSelector`. A `FuzzySelector` keeps its anchors: fuzzify the scratch, then copy the scratch's `FuzzySelectorArgument` as `fuzzySelector`:

   ```bash
   uip rpa uia target-anchorable fuzzify --definition-file-paths "['$FOLDER/element.json']" --output table
   ```

   `$REBUILT_SELECTOR` is the copied selector, unescaped, with every apostrophe written as `\'`; for a `FuzzySelector`, write `fuzzySelector` in place of `strictSelector`:

   ```bash
   uip rpa uia target-anchorable update-definition \
     --definition-file-path "$FOLDER/target.json" \
     --search-steps "{'strictSelector':{'value':'$REBUILT_SELECTOR'}}"
   ```

No usable element in the tree: report that the target is not present in the captured state and stop. Do not author a selector from a guess.

## RECOVER-5: Validate, then write back

With the app not reachable, nothing can be validated: write the definition back and report it unvalidated ([target-definition.md § Validate](target-definition.md#validate)).

Otherwise validate `$FOLDER/target.json`. A `TargetApp` validates as a whole with `target-app validate $REMOTE`. A `TargetAnchorable` validates its anchors before its selector, since a fuzzy selector is searched together with its anchors:

1. **Anchors.** Each anchor with `validate-anchor $REMOTE --index`. Only an anchor that is not found is broken; several matches are no failure, since an anchor needs to be unique only beside its target. Replace a broken anchor per [uia-create-target-guide.md § 8.3-8.4](uia-create-target-guide.md#83-find-anchor-candidates). Remove it first, as a target holds at most four anchors ([cli-reference.md § Add Anchor](cli-reference.md#add-anchor)), unless it is the target's only anchor: then add the new one first, since removing a fuzzy target's last anchor converts it to strict. Replace broken anchors from the highest index down: `remove-anchor` shifts the anchors after it down one index and `add-anchor` appends, so the lower indexes `validate-anchor` reported stay valid. After the swaps, a target that was strict is fuzzy, since `add-anchor` converts it: restore its selector with `enable-steps $REMOTE --search-steps "{'strictSelector':{'value':'$REBUILT_SELECTOR'}}"`, which keeps the anchors that CV or Image uses ([Target.md § When anchors apply](../activities/common/Target.md#when-anchors-apply)).
2. **Selector.** The rebuilt selector on its own, so another targeting method cannot mask it: the command and results of [uia-improve-target-guide.md § Validate](uia-improve-target-guide.md#validate), with `$DEF_FILE=$FOLDER/target.json` and `$STEP` `Strict` or `Fuzzy`, per its `SearchSteps`. Failing, go back to RECOVER-4 once to re-identify the element; that is the only retry, not § Validate's refinements.
3. **Whole definition**, with `target-anchorable validate $REMOTE`.

A check that still fails leaves the target unresolved: report it and stop, without writing back. Otherwise write it back to its RECOVER-1 source ([target-definition.md § Update](target-definition.md#update)). For a XAML activity:

```bash
uip rpa uia target-anchorable link \
  --targets "[{'workflowFilePath':'$XAML_REL_PATH','activityId':'$ACT_REF','definitionFilePath':'$FOLDER/target.json'}]" \
  --output table
```

For an Object Repository element, replace it under the same reference ID:

```bash
uip rpa uia object-repository replace-elements \
  --elements "[{'referenceId':'$OR_REF','definitionFilePath':'$FOLDER/target.json'}]" \
  --output table
```

A `TargetApp` goes back with `target-app link` or `replace-screens`, per the same table. Activities linked to a replaced entry need no relink ([object-repository-guide.md § Reference ID](object-repository-guide.md#reference-id)).

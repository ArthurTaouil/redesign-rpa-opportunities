# Edit Target Guide

Editing changes an existing target in place: an Object Repository screen or element, or an activity's inline target. The target is staged, changed, validated and written back to its source ([target-definition.md § Update](target-definition.md#update)), so its reference ID and every link to it survive. Never delete and re-create a target to change it: the new reference ID breaks every link and coded descriptor that used the old one.

**`$REMOTE`** in a command is a placeholder you replace in the text before running it, never a shell variable: an unset shell variable expands to nothing and silently runs the command on this machine. When the target lives on a remote machine (robot) reached through a remote session, write `--remote` in its place ([ui-automation-guide.md § Live authoring on a remote machine](../ui-automation-guide.md#live-authoring-on-a-remote-machine---remote)); otherwise delete it. A definition storing `{{variable}}` tokens needs `--variables` on every command that searches the live app ([cli-reference.md § Variables](cli-reference.md#variables)).

## 1. Find the source

- **Reference ID:** confirm it with `object-repository get-element` / `get-screen`.
- **Activity:** no command reports its reference. In the workflow `.xaml`, find the activity by `sap2010:WorkflowViewState.IdRef`, then its target property element (`<uix:NClick.Target>`, `<uix:NApplicationCard.TargetApp>`, nested ones such as `SearchedElement.Target`). If the activity has several target properties and the request names none, ask. Read `Reference` on the `TargetAnchorable` / `TargetApp` directly under it; anchors never carry one.
  - **Present:** confirm it with `get-element` / `get-screen` and edit that Object Repository entry ([object-repository-guide.md § Reference ID](object-repository-guide.md#reference-id)).
  - **Absent:** the target is inline.
  - **Orphaned link:** the entry no longer exists (`get-element` exits `1` with `No matching elements were found in the Object Repository.`), so only the activity's copy is left. Stage it from the activity (`target-anchorable get-definition` / `target-app get-definition`) and ask whether to re-register it in the Object Repository or keep it inline ([§ 6](#6-write-back)).
- **Description:** list `get-screens`, then `get-elements --parent-reference-id --recursive`, and match by `Name` and description. If several match, ask: a wrong match edits the wrong entry.

## 2. Stage

Edit one window's targets per pass: they share one capture and one write-back.

```bash
rm -rf "<PROJECT_DIR>/.local/.uia/.edit-target" && mkdir -p "<PROJECT_DIR>/.local/.uia/.edit-target"
```

`<PROJECT_DIR>` is `$PROJECT_DIR`, or the current directory without it, as an absolute native-host path. Set `$FOLDER` to that folder's path. Stage each target per [target-definition.md § Get from activity / Object Repository](target-definition.md#get-from-activity--object-repository): `$FOLDER/target-<N>.json` per element, `$FOLDER/window.json` for a screen. Re-pointing an element also needs its window as `$FOLDER/window.json`: its screen (`get-element` prints `ScreenReferenceId`) or its Application Card. For Object Repository entries:

```bash
uip rpa uia object-repository get-element-definition \
  --definition-file-path "$FOLDER/target-1.json" \
  --reference-id "<ELEMENT_REFERENCE_ID_1>"
uip rpa uia object-repository get-screen-definition \
  --definition-file-path "$FOLDER/window.json" \
  --reference-id "<SCREEN_REFERENCE_ID>"
```

For an inline target or an orphaned link ([§ 1](#1-find-the-source)), from the activity:

```bash
uip rpa uia target-anchorable get-definition \
  --definition-file-path "$FOLDER/target-1.json" \
  --workflow-file-path "<WORKFLOW_XAML_PATH>" \
  --activity-id "<ACTIVITY_REF_ID_1>" \
  --target-property "Target"
uip rpa uia target-app get-definition \
  --definition-file-path "$FOLDER/window.json" \
  --workflow-file-path "<WORKFLOW_XAML_PATH>" \
  --activity-id "<ACTIVITY_REF_ID>"
```

After recovery ([§ 3](#3-capture-and-baseline)), set `$FOLDER` back to this pass's folder and restage with `--overwrite`; never rerun the `rm -rf` above: it deletes the other staged targets and the captures.

Definitions staged from the Object Repository usually have `activityType` `None`. Keep it unless the task needs a type: before hardening, re-pointing or changing targeting methods, set it to the type of the activity that uses the target, with `target-anchorable update-definition --activity-type`, but only when every activity that uses the element has that type. An element that activities of different types use (a Click and a Hover) keeps `None` ([target-definition.md § Get from activity / Object Repository](target-definition.md#get-from-activity--object-repository)). The workflow names that activity by its class (`NClick`, `NTypeInto`); [selection-activity-types.md § From the activity class](selection-activity-types.md#from-the-activity-class) lists the value for each.

## 3. Capture and baseline

Name and description edits need no application: skip this section and § 5. Everything else runs against the live app. Capture the open windows:

```bash
uip rpa uia snapshot capture $REMOTE --folder-path "$FOLDER"
```

Take `$WREF` (for a browser, the `bN` tab) from `window-tree.yml` by the definition's window selector, then capture that window:

```bash
uip rpa uia snapshot capture $REMOTE "$WREF" --folder-path "$FOLDER"
```

If several windows match, `$WREF` does not choose between them: commands that search with the definition pick a window by its window selector. Close the duplicates you opened, or recapture after the first `validate` and take the tab it left visible.

Then `validate $REMOTE` each staged definition before changing it and read the result as in [§ 5](#5-validate); it is the baseline.

- **Not found:** the selector is broken; recover it ([uia-recover-selector-guide.md](uia-recover-selector-guide.md)) before any other change, then stage again what recovery wrote back ([§ 2](#2-stage)): the staged copy still holds the broken selector. A re-point skips this while the window is still found, since it replaces the broken selector ([§ Re-point](#re-point)).
- **Several matches, or the wrong element:** validate each method alone (`validate $REMOTE --step`) to find the one responsible, and fix it first: a selector per [RECOVER-4](uia-recover-selector-guide.md#recover-4-re-identify-the-target-then-rebuild-its-selector) and [RECOVER-5](uia-recover-selector-guide.md#recover-5-validate-then-write-back), CV or semantic per [uia-improve-target-guide.md](uia-improve-target-guide.md), without re-resolving ([§ 4](#4-change)). There, `target.json` is the target's `target-<N>.json`, RECOVER-4's window definition is the staged `window.json` when there is one, never created over it, and RECOVER-5 stops before its write-back: [§ 6](#6-write-back) writes back.
- **The right element:** find it in `tree.yml`; its ref is `$EREF`, where the search for anchor candidates starts ([§ Anchors](#anchors)). Before adding or changing a method or anchor, also validate each existing one alone (`validate $REMOTE --step`, `validate-anchor $REMOTE`), so § 5 can tell a method your change broke from one that was already broken.

## 4. Change

Apply only what was asked. Re-point first, since it rewrites the definition; parametrize last. Where [uia-improve-target-guide.md](uia-improve-target-guide.md) re-resolves a definition (`resolve-defaults`), refine it in place instead and report what that cannot fix: re-resolving is a re-point ([§ Re-point](#re-point)).

| Change | How |
|---|---|
| Name, description | `update-definition --name` / `--description` (`target-anchorable` or `target-app`). Pass only what changes: an empty `--description` clears it; a name cannot be emptied. |
| Screen input mode, URL, launch path | `target-app update-definition --input-mode` / `--url` / `--file-path` |
| Harden, or make resilient to changes | [uia-improve-target-guide.md](uia-improve-target-guide.md), in the section for the definition's `SearchSteps`; a screen through [§ Stabilize a window selector](uia-improve-target-guide.md#stabilize-a-window-selector) |
| Parametrize | Replace the varying value in the enabled `strictSelector` or `fuzzySelector` with a `{{variable}}`. Replace any other value that changes with it but can't be written with the variable with `*`, such as `name='Seven'` beside `automationid='num{{digit}}Button'` ([target-definition.md § Update](target-definition.md#update), [selector-variables.md § In definition files](selector-variables.md#in-definition-files)). Every workflow that uses the target then needs the variable ([§ 6](#6-write-back)) |
| Add, remove or retune anchor | [§ Anchors](#anchors) |
| Add, remove or switch targeting method | [§ Fallback methods](#fallback-methods) |
| Re-point at another element | [§ Re-point](#re-point) |
| Point a screen at another window | Not an edit: configure a new screen ([uia-create-target-guide.md](uia-create-target-guide.md)) |

### Anchors

- **Add:** follow [uia-create-target-guide.md § 8.3–8.4](uia-create-target-guide.md#83-find-anchor-candidates), and only those sections. There, `$ELEMENTS_TO_ANCHOR` is the targets the request anchors, `$EREF_${INDEX}` each one's `$EREF`, and `$WORK_FOLDER` is `$FOLDER`. For a CV anchor, see [uia-improve-target-guide.md § CV](uia-improve-target-guide.md#cv).
- **Add to a strict target:** `add-anchor` turns it fuzzy. If the anchor is meant for one of its other methods, not the selector ([Target.md § When anchors apply](../activities/common/Target.md#when-anchors-apply)), restore the strict selector afterwards with `enable-steps $REMOTE`, as [RECOVER-5](uia-recover-selector-guide.md#recover-5-validate-then-write-back) does.
- **No candidate qualifies:** say so. If an anchor is still wanted, use an element that stays at a fixed position relative to the target, and report that the target now depends on it.
- **Remove:** `remove-anchor --index`. Later indices shift down, and removing the last anchor turns a fuzzy target back to strict.
- **Retune:** `update-anchor-definition`, `enable-anchor-steps $REMOTE`, `disable-anchor-steps` or `fuzzify-anchors`; the anchor keeps its slot.

### Fallback methods

How the runtime ranks and runs the methods: [Target.md § How target search works](../activities/common/Target.md#how-target-search-works). A request to make a target resilient to changes is hardening ([§ 4](#4-change)): add a fallback only when the request asks for one, or when hardening cannot achieve it within the refinements [uia-improve-target-guide.md § Validate](uia-improve-target-guide.md#validate) allows. Report which of the two applied. With **Wait for primary targeting method until timeout** on, a target only a fallback finds waits the full timeout first ([Target.md § When fallbacks start](../activities/common/Target.md#when-fallbacks-start)).

Before adding CV, `image`, or semantic with the `Image` find method, scroll the element into view: CV is not generated out of view (`The 'Computer Vision' targeting method could not be generated for the element.`), and at runtime the activity does not scroll to it. `interact scroll-into-view $REMOTE` takes the element's `eN`: `$EREF` from [§ 3](#3-capture-and-baseline), or `$EREF_${INDEX}` when the create guide runs this section. A target with no `eN`, such as one created from a CV ref or a semantic description, is scrolled with `interact wheel $REMOTE` on a ref of the area that scrolls.

- **Which:** the methods the request names for this target. When it names none, choose them from [Target.md § How target search works](../activities/common/Target.md#how-target-search-works): methods ranked below the target's enabled ones, so they stay fallbacks, that would still find the element when those miss. Skip those already in `SearchSteps`. `image` needs a Windows project, a selector or image-based target, and an activity that can search by image. A target created from a CV ref or a semantic description (`TargetType="ComputerVisionBased"` in its `content`) takes neither a selector nor `image`; to give it a selector, re-point it at the same element's `eN` ([§ Re-point](#re-point)), then add its methods back.
- **Add:** one `enable-steps $REMOTE` call per method, without values. A failed call changes nothing: report the method as not added. Values are generated from the element the definition finds now, so add methods before removing an anchor that finding relies on. Check a generated CV `text` or semantic description against [uia-improve-target-guide.md § Stable CV text](uia-improve-target-guide.md#stable-cv-text) / [§ Stable description](uia-improve-target-guide.md#stable-description) and **Update** what does not hold.
- **Variables:** generated values are fixed text from the element on screen now. When the target's other methods carry a `{{variable}}`, or this pass adds one, put it in the added method's CV `text` or semantic description too, with `update-definition --search-steps` ([selector-variables.md § Element selector](selector-variables.md#element-selector-target-anchorable)).
- **Validate** each method you add or change alone, with two values of any variable it carries ([uia-improve-target-guide.md § Validate](uia-improve-target-guide.md#validate)), and refine it in its section of that guide, in place ([§ 4](#4-change)). Several matches on a target with anchors: try enabling the same method on its anchors (`enable-anchor-steps $REMOTE`). An added method still not on the intended element: `disable-steps` it and report it as not added.
- **Update:** `update-definition --search-steps` with the method's new values.
- **Regenerate** a method from the element as it looks now: `disable-steps` it, then `enable-steps $REMOTE` it again. Only while another method that finds the element alone stays enabled, and, on a target with anchors, one that uses them (**Remove**); otherwise update it. Disabling discards the method's values ([cli-reference.md § Disable Steps](cli-reference.md#disable-steps)): note the tuned ones first, pass those that still hold to `enable-steps`, and put a variable back as in **Variables**.
- **Remove:** `disable-steps`; at least one method must remain, and a target left with no method that uses anchors loses them ([Target.md § When anchors apply](../activities/common/Target.md#when-anchors-apply)).
- **Switch:** add the new method, then remove the old one.

### Re-point

Re-pointing builds a fresh definition over the staged one, scoped by `window.json`. Only the scope is kept: the old anchors and targeting methods were chosen for the old element. When this pass changes the window's selector, the scope is not kept either (step 4).

1. Record the definition's `ScopeSelectorArgument`.
2. Take the new element's ref: an `eN` from `tree.yml`, a `cve*`/`cvw*` from a CV capture of `$WREF` ([uia-create-target-references.md § 9.1](uia-create-target-references.md#91-capture-the-cv-snapshot), where `$WORK_FOLDER` is `$FOLDER`), or, in place of a ref, a `semanticDescription` ([uia-improve-target-guide.md § Stable description](uia-improve-target-guide.md#stable-description)).
3. Run `target-anchorable resolve-defaults $REMOTE` from it into the staged path, with `--overwrite` (the staged definition is there), `--window-definition-file-path "$FOLDER/window.json" --window-ref "$WREF"`, the definition's `activityType`, and a `name` and `description` that fit the new element: the old ones, unless they no longer describe it. A rename is handled at write-back ([§ 6](#6-write-back)).
4. If this pass has not changed `window.json`'s `Selector`, set the recorded scope back with `update-definition --scope-selector`: the element's copy can differ from it ([target-definition.md § Contents](target-definition.md#contents)). If this pass changed it, keep the scope `resolve-defaults` wrote: it is the new selector, which [§ 6](#6-write-back) **Changed screen `Selector`** sets on every element of the window.
5. Improve the new definition where needed, as for any new target: its methods per [uia-improve-target-guide.md](uia-improve-target-guide.md), in the section for its `SearchSteps`; anchors ([§ Anchors](#anchors)) and fallback methods ([§ Fallback methods](#fallback-methods)) only if the new element needs them.

## 5. Validate

Validate each finished definition with `validate $REMOTE` ([target-definition.md § Validate](target-definition.md#validate)) and read the screenshot: the highlighted element must fit the target's name and description (and `Type`, for an Object Repository element); a match can be the wrong sibling. Also check:

- each added or switched method alone, with `validate $REMOTE --step`;
- a parametrized target, with `--variables` for more than one value;
- each changed anchor, with `validate-anchor $REMOTE --index`; several matches alone are no failure ([cli-reference.md § Validate Anchor](cli-reference.md#validate-anchor));
- a text-reading activity's target that the edit re-pointed, changed to fix the text it extracts, or left without a selector (removed, or switched to another targeting method), with `preview-text $REMOTE` ([get-text-usage-guide.md § 4](get-text-usage-guide.md#4-debug-an-existing-definition-with-preview-text)): a target found without a selector is read by OCR, or returns the CV match's text. A fallback added beside the selector needs no preview.

What is written back follows [target-definition.md § Validate](target-definition.md#validate).

## 6. Write back

Write each target back to its source ([target-definition.md § Update](target-definition.md#update)):

| Source | Write back |
|---|---|
| Object Repository elements | One `replace-elements` call for all elements of the pass |
| Object Repository screen | `replace-screens`, only for an edited screen: never for a `window.json` staged only as context for an element |
| Inline target | `target-anchorable link` with the same `targetProperty`, or `target-app link` |

For Object Repository elements:

```bash
uip rpa uia object-repository replace-elements \
  --elements "[{'referenceId':'<ELEMENT_REFERENCE_ID_1>','definitionFilePath':'$FOLDER/target-1.json'},{'referenceId':'<ELEMENT_REFERENCE_ID_2>','definitionFilePath':'$FOLDER/target-2.json'}]" \
  --output table
```

For an edited Object Repository screen:

```bash
uip rpa uia object-repository replace-screens \
  --screens "[{'referenceId':'<SCREEN_REFERENCE_ID>','definitionFilePath':'$FOLDER/window.json'}]" \
  --output table
```

For an inline target, an edited card before its activities:

```bash
uip rpa uia target-app link \
  --definition-file-path "$FOLDER/window.json" \
  --workflow-file-path "<WORKFLOW_XAML_PATH>" \
  --activity-id "<ACTIVITY_REF_ID>"
uip rpa uia target-anchorable link \
  --targets "[{'workflowFilePath':'<WORKFLOW_XAML_PATH>','activityId':'<ACTIVITY_REF_ID_1>','definitionFilePath':'$FOLDER/target-1.json','targetProperty':'Target'}]" \
  --output table
```

- **Changed screen `Selector`:** its elements keep their own copy in `ScopeSelectorArgument` ([target-definition.md § Contents](target-definition.md#contents)). Stage those not already staged in this pass (`get-elements --parent-reference-id --recursive`), set the new selector on all of them with `target-anchorable update-definition --scope-selector`, `validate $REMOTE` them, and replace them in the same pass.
- **Linked activities** need no relink ([object-repository-guide.md § Reference ID](object-repository-guide.md#reference-id)), except after a parametrization (below) or a screen input mode change: `link-screen` applies the new input mode to each Use Application/Browser card linked to the screen ([cli-reference.md § Link Screen](cli-reference.md#link-screen)). Relink per [uia-target-attachment-guide.md](uia-target-attachment-guide.md#fast-path-linking-or-entries-to-activities):

  ```bash
  uip rpa uia object-repository link-screen \
    --workflow-file-path "<WORKFLOW_XAML_PATH>" \
    --activity-id "<ACTIVITY_REF_ID>" \
    --reference-id "<SCREEN_REFERENCE_ID>"
  uip rpa uia object-repository link-elements \
    --elements "[{'workflowFilePath':'<WORKFLOW_XAML_PATH>','activityId':'<ACTIVITY_REF_ID_1>','referenceId':'<ELEMENT_REFERENCE_ID_1>','targetProperty':'Target'},{'workflowFilePath':'<WORKFLOW_XAML_PATH>','activityId':'<ACTIVITY_REF_ID_2>','referenceId':'<ELEMENT_REFERENCE_ID_1>','targetProperty':'VerifyOptions.Target'}]" \
    --output table
  ```

- **Parametrized target:** every workflow that uses it must supply the variable ([selector-variables.md](selector-variables.md)). Find them: the reference ID in the project's `.xaml` files, its descriptor in the `.cs` files (`Descriptors.<App>.<Screen>.<Element>` for an element, `Descriptors.<App>.<Screen>` for a screen), or the inline target's own workflow. For a screen, also its elements' reference IDs, since their window selector copy carries the variable once updated as in **Changed screen `Selector`**; `Descriptors.<App>.<Screen>` finds their coded calls too. Make the variable available to each activity as a workflow argument or a variable of an enclosing activity, then relink linked activities to refresh their copy so it carries the expression, once per target property that carries the entry, such as `VerifyOptions.Target` ([uia-target-attachment-guide.md](uia-target-attachment-guide.md#fast-path-linking-or-entries-to-activities)). A coded call takes the value in its options instead; one left without it still builds, but can fail to match at runtime ([selector-variables.md § In coded workflows](selector-variables.md#in-coded-workflows)). Report which workflows changed.
- **Orphaned link** ([§ 1](#1-find-the-source)): to re-register, create the element under the screen the activity's card links to, then link the activity to its new `ReferenceId` as in **Linked activities**. `create-elements` needs a name, and a definition staged from an activity has one only while the activity's display name has the form generated for its target, as in `Click 'Submit'` ([target-definition.md § Get from activity / Object Repository](target-definition.md#get-from-activity--object-repository)): pass the staged `name` when it has one, otherwise a name that describes the element:

  ```bash
  uip rpa uia object-repository create-elements \
    --parent-reference-id "<SCREEN_REFERENCE_ID>" \
    --elements "[{'definitionFilePath':'$FOLDER/target-1.json','name':'<ELEMENT_NAME>'}]" \
    --output table
  ```

  An orphaned screen, or a card linked to no live screen, is first found or registered from the card ([object-repository-guide.md § Create a new screen](object-repository-guide.md#create-a-new-screen)). To keep it inline, `target-anchorable link` / `target-app link`. Either way the old reference ID is gone: report the new one.
- **Rename:** the coded `Descriptors.<App>.<Screen>.<Element>` member is spelled from the name. Regenerate `ObjectRepository.cs`, then re-read it and every `.cs` using the target ([coded-authoring-guide.md § Step 1](coded-authoring-guide.md#step-1--check-the-projects-object-repository)).

Report per target what changed (before → after), the validation result, and anything not written, with the reason.

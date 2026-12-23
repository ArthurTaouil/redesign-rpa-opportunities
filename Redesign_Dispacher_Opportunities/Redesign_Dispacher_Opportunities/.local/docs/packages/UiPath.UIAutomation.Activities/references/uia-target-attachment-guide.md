# OR Target Attachment

Attach Object Repository screens/elements to XAML activities. CLI invocation, paths and JSON options: [ui-automation-guide.md § Working with UIA CLI](../ui-automation-guide.md#working-with-uia-cli).

## IdRef Contract

The linker addresses `sap2010:WorkflowViewState.IdRef`. Every linked activity needs a file-unique `<ClassName>_<N>` IdRef (`NApplicationCard_1`, `NClick_1`, `NClick_2`, `NTypeInto_1`): numbered per class, continuing from the highest existing `N` at `N+1`. This matches Studio naming and preserves clean reopen.

## Fast Path: Linking OR Entries to Activities

Write activities with unique IdRefs and no `.Target` child (nor a nested target such as `.SearchedElement.Target`), each element activity with `ScopeIdentifier` set ([xaml-authoring-guide.md § Attaching Activities to a Scope](xaml-authoring-guide.md#attaching-activities-to-a-scope)). Then link the screen, then all elements in one `link-elements` call, without opening the file in Studio. Linking the screen sets the card's `InteractionMode` ([input-methods-guide.md § Carry the proven method into the workflow](input-methods-guide.md#carry-the-proven-method-into-the-workflow), "Linked card"). **Never parallelize `link-screen` and `link-elements`:** both mutate the same `.xaml` and corrupt concurrent writes.

```bash
uip rpa uia object-repository link-screen \
  --workflow-file-path "<WORKFLOW_XAML_PATH>" \
  --activity-id "<ACTIVITY_REF_ID>" \
  --reference-id "<SCREEN_REFERENCE_ID>" \
  --project-dir "<PROJECT_DIR>" \
  && uip rpa uia object-repository link-elements \
  --elements "[{'workflowFilePath':'<WORKFLOW_XAML_PATH>','activityId':'<ACTIVITY_REF_ID_1>','referenceId':'<ELEMENT_REFERENCE_ID_1>'},{'workflowFilePath':'<WORKFLOW_XAML_PATH>','activityId':'<ACTIVITY_REF_ID_2>','referenceId':'<ELEMENT_REFERENCE_ID_2>','targetProperty':'SearchedElement.Target'}]" \
  --project-dir "<PROJECT_DIR>" \
  --output table
```

- `--workflow-file-path` / `workflowFilePath`: absolute path of the `.xaml` inside the project directory (`C:/MyProject/Workflows/Main.xaml`). Relative path resolves against working directory, not `--project-dir`.
- `--activity-id` / `activityId`: the activity's IdRef, typically `NApplicationCard_1` for the screen.
- `--elements`: one entry per (activity, element) pair; fields and defaults: [link-elements.schema.json](schemas/link-elements.schema.json). An element used by several activities (the same field clicked then typed into) gets one entry per activity, repeating `referenceId` in each.
- `targetProperty` only when the target is not the default `.Target`: `NClick`, `NTypeInto`, `NGetText` use the default; `NMouseScroll` uses `SearchedElement.Target`.
- Before linking, `Target or Input UI Element must be set.` and `The Use Application/Browser activity is not yet configured.` are the expected validation errors and disappear once you link; do not try to clear them first. Linking also succeeds with unrelated semantic errors outstanding (missing required fields, scope violations, design-time-discovery errors), so there is no ordering deadlock.
- `link-elements` prints one row per entry and exits `1` when any entry failed to link; the linked entries are already in the file: relink only the failed ones.

A link command that fails: read [§ Linking Failed](#linking-failed-check-the-file-deserializes), then, only if it does not apply, [§ Fallback](#fallback-embedding-or-entries-when-linking-fails).

### Linking Rewrites the Whole File

Both commands load the `.xaml` through the workflow designer and serialize it back, so a post-link diff is larger than the injected `.Target` / `.TargetApp`: attributes the designer treats as non-canonical are dropped (an authored `IsDisplayNameAuto="False"` on `NApplicationCard` does not survive), attribute order changes on touched activities, and unused `xmlns` declarations are removed. Linking also renames an activity that still has the default activity name, as Studio does when it sets a target: `Click` or `Click '<old element>'` becomes `Click '<element name>'`, and a card with `IsDisplayNameAuto="True"` is renamed after its application (`Use Application: Calculator`). A display name you wrote is kept. `target-anchorable link` and `target-app link` rename the same way, an element after its definition's `name` (plain `Click` when it has none).

Author the activities, link, then re-check anything cosmetic set by hand. Never re-add a dropped attribute in a loop: the linked file is authoritative.

## Conditional Sections

## Linking Failed: Check the File Deserializes

Both commands load the `.xaml` through the workflow designer, so a file that cannot be deserialized blocks linking: the command prints `The property '<Name>' was not found on the activity.` followed by `This can happen when the workflow contains validation errors that prevent its activities from loading correctly.` A load-blocking error anywhere in the file aborts deserialization of the whole activity tree, so the requested activity resolves without its real properties: the offending XAML is often in an unrelated activity. Causes: malformed XAML, an unescaped `{` starting an attribute value, a missing `x:TypeArguments`, an unknown type or member (including one whose package is missing or version-mismatched), or a property setter that throws. Fix the XAML, then retry.

## Fallback: Embedding OR Entries When Linking Fails

Use only after ruling out the load failure above and `link-screen`/`link-elements` still error for a specific reference ID. Embed OR XAML in the matching activity for the failed reference only, not the whole screen.

`uip rpa uia object-repository get-screen-xaml --reference-id "<SCREEN_REFERENCE_ID>" --project-dir "<PROJECT_DIR>"` returns the screen's `<TargetApp>`; embed it as `<uix:NApplicationCard.TargetApp><uix:TargetApp .../></uix:NApplicationCard.TargetApp>`.

Get the XAML of every element to embed in one call, all their references in the `--reference-ids` JSON array, instead of running the command once per reference:

```bash
uip rpa uia object-repository get-elements-xaml \
  --reference-ids "['<REF_1>','<REF_2>','<REF_3>']" \
  --project-dir "<PROJECT_DIR>" \
  --output markdown
```

The output has one section per reference: its `ReferenceId`, then the `<TargetAnchorable>` element under `XAML` in a code block, or `IsSuccess` false and the error in `Message` for a reference that failed. Embed each `<TargetAnchorable>` in the activity's `.Target` (`<uix:NClick.Target><uix:TargetAnchorable .../></uix:NClick.Target>`), or in a nested target property such as `SearchedElement.Target`. For an element several activities use, place the same `<TargetAnchorable>` in each activity's `.Target`.

# Object Repository

Central store for reusable UI Automation application, screen, and element descriptors.

**IMPORTANT: Use only CLI: `uip rpa uia object-repository` (e.g., `uip rpa uia object-repository get-screens`). Flags and examples: [cli-reference.md § Object Repository](cli-reference.md#object-repository).**

## Key Concepts

### Application

**Application** — top-level screen container representing automated desktop app or browser page.

### Screen

**Screen** — contains **TargetApp** for scope activities such as `Use Application/Browser`.

### Element

**Element** — screen UI element containing **TargetAnchorable** for targeted activities (e.g., `Click`, `Type Into`); always belongs to parent screen, directly or nested under another element, at any depth. An element without target data (a container, listed with an empty `Target`) only holds other elements. Neither a container nor an element whose target has no targeting methods (`SearchSteps: None`, e.g. an imported container) can be linked to an activity.

### Reference ID

Every entry is addressed by its reference ID, `<library ID>/<entry ID>` as the CLI prints it (`xteUQSLEL0W8Gz4trmJAJA/pEuCKMjW3k2IQ_ioxi1aGg`); the entry ID alone matches nothing. An activity linked to an entry holds that ID in the `Reference` attribute of its `TargetApp` / `TargetAnchorable`, beside a copy of the target, and reads the target from the entry at runtime.

## Find an existing screen or element

- `get-screens`: every screen, with `ReferenceId`, `AppReferenceId`, `Name`, `Description`, `HasChildElements` and its window (`Application`). Filter by a window definition (screens whose window selector matches it), by application, or both.
- `get-elements`: the child elements of one screen or element (`--parent-reference-id`), with `ReferenceId`, `ParentReferenceId`, `HasChildElements`, `Name`, `Description`, `Type` and the target (`Target`).
- `get-apps`: every application, with `ReferenceId`, `Name`, `Version`, `Description` and `HasScreens`.

No match prints an empty list and exits `0`.

## Create a new screen

From a live window, run the [create target procedure](uia-create-target-guide.md): it reuses a matching screen or creates one and returns its reference ID. To register a window definition ([target-definition.md § Create](target-definition.md#create)) yourself:

1. Run `get-screens` filtered by the definition. Reuse a matching screen; creating another one leaves two entries for the same window.
2. Pick the application: run `get-screens` unfiltered (the definition filter hides the application's other screens) and reuse the `AppReferenceId` of a screen whose `Application` shows the same executable or URL host. None: run `create-app`, which prints the new `ReferenceId`; when an application already has that name, it fails with that application's reference ID in `Message`: reuse it.
3. Run `create-screen` with the definition and the application's reference ID. Save the printed `ReferenceId` value. When a screen of the application already has the definition's name, it fails with that screen's reference ID in `Message`: reuse the screen, or replace it with the definition ([§ Update an existing screen](#update-an-existing-screen)).

## Create a new element

From a live window, run the [create target procedure](uia-create-target-guide.md). To register element definitions yourself:

1. Create the element definitions against the screen's window definition ([target-definition.md § Create](target-definition.md#create); [§ Get definition file for a screen](#get-definition-file-for-a-screen) when only its reference ID is known).
2. Run `get-elements --recursive` for the screen. Reuse a matching element instead of creating it again.
3. Run `create-elements` once, with the screen's reference ID as `--parent-reference-id` and every definition in `--elements`; pass an element's reference ID instead to nest the new elements under it. Each definition prints its own result, its `ReferenceId` on success or the error in `Message` on failure; match results to definitions by `DefinitionFilePath`, and on exit code `1` retry only the failed ones. An entry whose name an element under the parent already has fails with that element's reference ID in `Message`: reuse the element, or replace it with the definition ([§ Update an existing element](#update-an-existing-element)).

## Get definition file for a screen

Run `get-screen-definition` with the screen's reference ID and the path to write. What the file holds and how to work with it: [target-definition.md](target-definition.md#get-from-activity--object-repository).

## Get definition file for an element

Run `get-element-definition` with the element's reference ID and the path to write. What the file holds and how to work with it: [target-definition.md](target-definition.md#get-from-activity--object-repository).

## Update an existing screen

1. Get its definition file ([§ Get definition file for a screen](#get-definition-file-for-a-screen)).
2. Change and validate it as [target-definition.md § Update](target-definition.md#update) states.
3. Run `replace-screens` with the screen's reference ID and the changed definition; several screens fit in one call. Each screen prints its own result; on exit code `1`, retry only the failed ones.

To change only the name or description, set them in the definition in step 2 (`target-app update-definition --name`, `--description`). A name another screen of the application already has fails the entry with that screen's reference ID in `Message`: pick another name.

Never update with `create-screen`: under another name it adds a second screen and leaves activities linked to the old one.

`replace-screens` changes only the screen. Its elements keep their own copy of the window selector ([target-definition.md § Contents](target-definition.md#contents)): after changing the window selector, run `get-elements --recursive` for the screen and update every element with a target it lists ([§ Update an existing element](#update-an-existing-element)), copying the new window selector unchanged into the element's scope selector (`target-anchorable update-definition --scope-selector`).

## Update an existing element

1. Get its definition file ([§ Get definition file for an element](#get-definition-file-for-an-element)).
2. Change and validate it as [target-definition.md § Update](target-definition.md#update) states. A selector that no longer resolves: [uia-recover-selector-guide.md](uia-recover-selector-guide.md).
3. Run `replace-elements` once, with one reference ID and definition per element. Each element prints its own result; on exit code `1`, retry only the failed ones.

To change only the name or description, set them in the definition in step 2 (`target-anchorable update-definition --name`, `--description`). A name another element under the same parent already has fails the entry with that element's reference ID in `Message`: pick another name.

Never update with `create-elements`: under another name it adds a second element and leaves activities linked to the old one.

## Move elements or screens

Run `move-elements` to put elements under another screen or element, and `move-screens` to put screens in another application; several entries fit in one call. Each entry prints its own result; on exit code `1`, retry only the failed ones. Everything nested under a moved entry moves with it, every entry keeps its reference ID, and linked activities keep working. Never move by deleting and creating again: the new entries get new reference IDs and leave activities linked to the old ones.

An element moved to a screen with another window selector keeps its own copy of the old one as its scope selector: run `get-elements --recursive` for each moved element and update it and every element with a target it lists as [§ Update an existing screen](#update-an-existing-screen) states. A moved screen keeps its window selector, so its elements need no change.

## Link a screen to an activity in XAML

Run `link-screen` with the workflow, the Use Application/Browser activity's `IdRef` and the screen's reference ID. Link the screen before its elements, never at the same time: both rewrite the workflow file. IdRef rules, what linking changes in the file, failures and the embed fallback: [uia-target-attachment-guide.md](uia-target-attachment-guide.md).

## Link an element to an activity in XAML

Run `link-elements` once, with one entry per activity–element pair; name the activity's target property only when it is not `Target`. Each entry prints its own result; on exit code `1`, relink only the failed ones. Details and the embed fallback: [uia-target-attachment-guide.md](uia-target-attachment-guide.md).

## Coded workflows

Coded `ObjectRepository.cs` picks up writes made here on the next per-file `uip rpa validate`: [coded-authoring-guide.md § Step 1](coded-authoring-guide.md#step-1--check-the-projects-object-repository).

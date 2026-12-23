# New Email Received

> **Agent instruction — read all linked docs before proceeding:** Follow and read every hyperlinked reference document on this page in full before generating XAML. XAML structural patterns (BackupSlots, StoredValue, x:Reference, all-null attributes, namespace declarations) are defined in the linked component, type, and filter docs — not repeated here. If those linked docs also contain hyperlinks to other reference docs, follow those too.

`UiPath.GSuite.Activities.Gmail.Triggers.NewEmailReceived`

Trigger that fires when a new email is received in a specified Gmail folder. Used as a trigger in Orchestrator-managed processes.

**Package:** `UiPath.GSuite.Activities`
**Category:** Gmail
**Connector:** `uipath-google-gmail`

## Properties

### Input

| Name | Display Name | Kind | Type | Required | Default | Description |
|------|-------------|------|------|----------|---------|-------------|
| `Folder` | Folder | `Property` | [`TriggerFolderArgument`](components/FolderArgument.md#variant-triggerfolderargument) | No | | The Gmail label/folder to monitor for new incoming emails. Picker-only (`Browse` mode): omit from generated XAML and let the user pick the label in Studio. |
| `WithAttachmentsOnly` | With Attachments Only | `Property` | `bool` | No | `false` | Retrieve only emails with attachments. |
| `IncludeAttachmentsMode` | Include attachments | `InArgument` | `IncludeAttachmentsMode` enum: `None`, `OnlyInline`, `All` | `None` | Which attachments (if any) to fetch along with the email. `None` fetches no attachment content; `OnlyInline` fetches only inline attachments (e.g. images embedded in the HTML body); `All` fetches every attachment. |
| `MarkAsRead` | Mark As Read | `InArgument` | `bool` | No | `false` | Mark the received email as read after retrieval. |
| `ConnectionId` | Connection ID | `InArgument` | `string` | No | | The Google connection to use. |

### Configuration

| Name | Display Name | Type | Default | Description |
|------|-------------|------|---------|-------------|
| `Filter` | Filter | [`TriggerMailFilterCollection`](filtering/TriggerMailFilterCollection.md) | | Condition-based filter for matching received emails. |

### Output

| Name | Display Name | Kind | Type | Description |
|------|-------------|------|------|-------------|
| `Result` | Result | `OutArgument` | [`GmailMessage`](types/GmailMessage.md) | The received email that activated the trigger. |

## Output Model

Returns a [`GmailMessage`](types/GmailMessage.md) with full email details.

## Notes

- This is a trigger activity designed for use with Orchestrator trigger-based processes.
- In debug mode, retrieves a sample email matching the criteria.
- Only supported with Connection Service authentication.
- The folder is selected through the folder picker only (`Browse` mode); `EnterPath` is not available on triggers. Omit `Folder` from generated XAML.
- `IncludeAttachmentsMode` defaults to `None` — no attachment content is fetched unless set to `OnlyInline` or `All`.

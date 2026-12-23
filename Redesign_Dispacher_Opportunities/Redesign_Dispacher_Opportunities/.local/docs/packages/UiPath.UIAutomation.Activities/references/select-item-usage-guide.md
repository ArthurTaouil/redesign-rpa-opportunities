# SelectItem Usage — Deciding and Driving Option-List Controls

Determine whether dropdown/list/combo supports one select action (`SelectItem` or `uip rpa uia interact select`), read options, confirm result.

Technology, tag, and role do **not** determine selectability: native `<select>`, WinForms/WPF combo, Java/SAP list, div/ARIA combobox all qualify. Query control; never infer from selector or snapshot node type.

## 1. Detect — read the `items` attribute

```bash
uip rpa uia interact get <e-ref> items
```

- **`items` lists options** → select-drivable. Pass listed value verbatim to `select` or `SelectItem` activity's `Item`. No list opening or option capture: `items` returns full closed-control list.
- **`items` empty/absent** → try `select` with the wanted value (§ 2) before giving up: a closed WPF combo lists no items until expanded, yet takes select. A not-found error is handled per § 2. Any other error, or `items` still empty once the control is expanded → not option-list control. Use click-to-open + click option, or type into type-ahead/filter combo.

`uip rpa uia interact get-all <e-ref>` returns `items`, `selecteditem`, `selecteditems`, and all attributes; use when other clues matter.

`[items deferred]` snapshot marker means options omitted there but usually available through `get`/`get-all`. If empty, expand control and retry or re-snapshot window.

## 2. Select

```bash
uip rpa uia interact select <e-ref> "<value>"
```

`<value>` matches option text case-sensitively; `*` (any characters) and `?` (one character) make it a pattern over the whole text; a `wpf`-tag target matches exact text only. `Cannot select item. It was not found among existing items` means no matching option, not unsupported control, and leaves the previous selection: re-read `items` (expand a closed combo first); pass one verbatim or a pattern matching it.

## 3. Confirm

```bash
uip rpa uia interact get <e-ref> selecteditem    # single-select
uip rpa uia interact get <e-ref> selecteditems   # multi-select
```

## Full parameter reference

`cli-reference.md` § Interact › Select, Get, Get All in this `references/` folder.

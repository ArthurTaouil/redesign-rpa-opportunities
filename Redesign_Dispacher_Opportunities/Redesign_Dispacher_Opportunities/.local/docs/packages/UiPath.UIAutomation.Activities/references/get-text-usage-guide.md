# GetText Usage — Extracting Information from an Application

Choose between `Get Text` (`NGetText`) and `Get Attribute`, and debug a definition that extracts the wrong text.

## 1. Prefer `Get Text` on a visible element

Information visible on screen is read with `Get Text` on that element: try it first. Use `Get Attribute` only when `Get Text` does not return a clean, complete, or structured enough value (§ 3).

The create target procedure returns the scraping method and option that yield the element's text ([uia-create-target-references.md § Confirm the text a ref extracts](uia-create-target-references.md#confirm-the-text-a-ref-extracts)). Set them on the activity: the method as `ScrapingMethod`, the option as `ScrapingOptions` ([`NScrapingOptions`](../activities/common/NScrapingOptions.md): XAML `ScrapingOptions="IgnoreHiddenText"`, coded `GetTextOptions.ScrapingOptions`). `AllowFormatting` applies with `Native` only, `IgnoreHiddenText` with `Fulltext` only.

## 2. Read an empty instance whenever control flow branches on emptiness

`Get Text` may fall back to the element's **accessible name**, which is identity, not content, so it can return a plausible value for an element with no content. For grid and cell controls that is frequently the cell address: an empty Excel `A10` yields `A10`, not `""`, while `interact get-all` shows an empty `text` attribute. Control flow that stops at the first blank row, cell, or result depends on the empty case, so read that case, with `interact get-text` on an empty instance's ref; a populated instance proves nothing about it. Extracted text equal to the node's accessible name or `automationid` means you are reading identity: read the content attribute (`text` for a grid cell) with `Get Attribute` instead (§ 3), or terminate on a row count or explicit sentinel.

## 3. When the value you want isn't (cleanly) in the text — use `Get Attribute`

A control's attributes often hold a cleaner, structured form of the same data (canonical value, `aria-*`, tooltip, formatted number). List them with `uip rpa uia interact get-all <e-ref>`, or read one with `interact get <e-ref> <attribute>`; full attribute list: [`GetAttribute.md`](../activities/GetAttribute.md). When a better attribute exists, read it with `Get Attribute` instead of `Get Text`.

## 4. Debug an existing definition with `preview-text`

`preview-text` is a debugging tool, for when `Get Text` on a definition that already exists (an Object Repository element, an activity's target) returns empty, partial or otherwise unexpected text. Stage the definition ([target-definition.md § Get from activity / Object Repository](target-definition.md#get-from-activity--object-repository)), then run the scraping logic `Get Text` uses against the live application (in a browser, on the tab [uia-improve-target-guide.md § Validate](uia-improve-target-guide.md#validate) says it searches):

```bash
uip rpa uia target-anchorable preview-text --targets "[{'definitionFilePath':'path/to/target.json'}]"
uip rpa uia target-anchorable preview-text --targets "[{'definitionFilePath':'path/to/target.json','scrapingMethod':'Fulltext'},{'definitionFilePath':'path/to/target.json','scrapingMethod':'Fulltext','ignoreHiddenText':true}]"
```

Retry with an explicit `scrapingMethod` (`TextAttribute`, `Native`, `Fulltext`, `OCR`; [`NScrapingMethod`](../activities/common/NScrapingMethod.md)), then with `allowFormatting` on `Native` and `ignoreHiddenText` on `Fulltext`, to tell a wrong scraping method from a wrong target; one call can try several, one entry each. An element holding no text extracts an empty string, which is a result and not a failure: the command succeeds and prints `"Text": ""` with a `Hint`. An entry with `IsSuccess` false, the reason in `Message`, means the target was not found or the scrape itself failed.

A method, with its option, that yields the expected text goes on the activity (§ 1). When none does, the target is the wrong node for that text: re-point it ([uia-edit-target-guide.md § Re-point](uia-edit-target-guide.md#re-point)), or read an attribute instead (§ 3). Parameters: [cli-reference.md](cli-reference.md) § Preview Text, § Get Text, § Get, § Get All.

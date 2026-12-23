# Selector Variables

Inject variable/argument values into configured selector values: hand-authored XAML, a definition file through the CLI, or a coded call on a parametrized descriptor.

| Location | Authoring form | Result |
|---|---|---|
| Hand-authored XAML `InArgument<string>` | Write `string.Format` | Stored/runtime form |
| [Definition file](target-definition.md) | Pass `{{variableName}}` to CLI `create-definition` or `update-definition` | CLI writes equivalent `string.Format` |

`{{variableName}}` is CLI input only, never stored. In XAML, every referenced variable must be declared as an XAML argument or enclosing activity variable (for example, parent `Sequence`); an undeclared one fails validation. A coded workflow passes the values per call instead ([§ In coded workflows](#in-coded-workflows)).

## In XAML

Variable-capable selector `InArgument<string>` properties: `Selector` on `TargetApp` (Use Application/Browser; the only `TargetApp` property supporting variables), and on `TargetAnchorable` `ScopeSelectorArgument` (window), `FullSelectorArgument` (strict) and `FuzzySelectorArgument` (fuzzy). Positional placeholders `{0}`, `{1}`, … bind in order to the variables listed after the format string; escape literal `{` and `}` as `{{` and `}}`. VB `String.Format("<webctrl id='{0}' tag='{1}' />", elementId, tagName)` and C# `string.Format(...)` alike; an entire selector may be a bare variable (`mySelector`), with no `string.Format`.

```xml
<uix:TargetAnchorable Version="V6">
  <uix:TargetAnchorable.ScopeSelectorArgument>
    <InArgument x:TypeArguments="x:String">[string.Format("&lt;wnd app='chrome.exe' title='{0} - Google Chrome' /&gt;", pageTitle)]</InArgument>
  </uix:TargetAnchorable.ScopeSelectorArgument>
  <uix:TargetAnchorable.FullSelectorArgument>
    <InArgument x:TypeArguments="x:String">[string.Format("&lt;webctrl id='{0}' tag='BUTTON' /&gt;", elementId)]</InArgument>
  </uix:TargetAnchorable.FullSelectorArgument>
</uix:TargetAnchorable>
```

`TargetApp.Selector` takes the same `<InArgument x:TypeArguments="x:String">[string.Format(...)]</InArgument>` child under `<uix:TargetApp.Selector>`.

## In definition files

Pass `{{variableName}}` to `create-definition` or `update-definition` ([target-definition.md](target-definition.md)); never pass handwritten `string.Format`. A token must be a valid identifier, otherwise it stays literal. A repeated variable uses the same placeholder (`{0}`), with one trailing argument per distinct variable. A bare entire-selector variable (`mySelector`) stores a direct variable expression.

### Element selector (`target-anchorable`)

The `strictSelector`, `fuzzySelector`, and `semantic` entries of `--search-steps`, the `text` of its `cv` entry, plus `--scope-selector` (window), accept `{{variable}}`; the strict and fuzzy selectors are mutually exclusive.

```bash
uip rpa uia target-anchorable update-definition \
  --definition-file-path "C:/path/to/target-1.json" \
  --search-steps "{'strictSelector':{'value':'<webctrl data-test=\'{{testName}}\' data-field=\'result\' tag=\'INPUT\' />'}}"
```

The CLI stores `[string.Format("&lt;webctrl data-test='{0}' data-field='result' tag='INPUT' /&gt;", testName)]` in `FullSelectorArgument`.

### Window selector (`target-app`)

`--selector`, `--url` ([Browser URL](#browser-url-target-app)), `--file-path`, `--arguments` and `--working-directory` ([Desktop launch settings](#desktop-launch-settings-target-app)) are the variable-capable `TargetApp` options; for example `--selector "<wnd app='chrome.exe' title='{{pageTitle}} - Google Chrome' />"`.

### Browser URL (`target-app`)

`--url` accepts `{{variable}}` for browser definitions only (`<html>` selector); the CLI rejects it for any other literal selector. The CLI stores the equivalent `string.Format` in `TargetApp.Url`: `--url "https://contoso.com/orders/{{orderId}}"`.

### Desktop launch settings (`target-app`)

`--file-path`, `--arguments` and `--working-directory` accept `{{variable}}`; the CLI rejects `--file-path` when the literal selector targets a browser (`<html>` selector), while `--arguments` and `--working-directory` fit any selector. The CLI stores the equivalent `string.Format` in `TargetApp.FilePath` / `TargetApp.Arguments` / `TargetApp.WorkingDirectory`:

```bash
uip rpa uia target-app update-definition \
  --definition-file-path "C:/path/to/window.json" \
  --file-path "{{installDir}}/Acme/Acme.exe" \
  --arguments "/config {{installDir}}/Acme/acme.ini" \
  --working-directory "{{installDir}}/Acme"
```

### Verifying a parametrized definition

A definition storing `{{variable}}` tokens is validated against the live app with the values its tokens resolve to, via `--variables` (JSON object, variable name -> string value; shape: [`variables.schema.json`](schemas/variables.schema.json); which variables each command requires: [`cli-reference.md`](cli-reference.md)): `target-anchorable validate --definition-file-path "C:/path/to/target-1.json" --variables "{'productName':'Wireless Mouse M185'}"`, or `target-app validate` the same way for a window definition.

## In coded workflows

A coded call on a parametrized Object Repository descriptor takes the values from its options, by variable name: `.WithVariable(name, value)` adds one, the `Variables` dictionary holds them all. `TargetAppOptions` serves `Open`/`Attach` with a screen descriptor, the activity's options (`ClickOptions`, `GetTextOptions`, …) an element. Variables and arguments of the coded workflow itself are not read, nor are the values passed to other calls.

Each call supplies every variable its descriptor uses: for a screen, those in its selector, URL, file path and arguments; for an element, those in its own selectors and in its window selector, the element's own copy of its screen's selector ([target-definition.md § Contents](target-definition.md#contents)). A variable not supplied is replaced by its own name, so the target can fail to match.

```csharp
using var app = uiAutomation.Open(Descriptors.Calculator.Standard,
    new TargetAppOptions().WithVariable("windowTitle", "Calculator"));
app.Click(Descriptors.Calculator.Standard.Digit, new ClickOptions()
    .WithVariable("windowTitle", "Calculator")
    .WithVariable("digit", "7"));
app.Click(Descriptors.Calculator.Standard.Digit, new ClickOptions
{
    Variables = new Dictionary<string, string> { ["windowTitle"] = "Calculator", ["digit"] = "8" },
});
```

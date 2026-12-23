# Extensions Guide

Fixing a UiPath extension that is missing, outdated, disabled or blocked, for a browser (Chrome, Edge, Firefox), a Java application or a remote-desktop client (Citrix, Windows Remote Desktop, VMware Horizon, Amazon WorkSpaces). Each signal maps to an install through `uip rpa uia extensions`, a user action, or a report. Syntax, options, every output text: [cli-reference.md § Extensions](cli-reference.md#extensions).

## When to use this guide

Any of:

- Top-level snapshot: a browser window with no `BrowserTab` child, with or without a `[extension …]` marker.
- A window or tab marker from the table below.
- A CLI command, `validate`, or workflow run fails with a text naming the UiPath extension (table below).
- A Java or remote-desktop application whose window exposes no usable elements and `extensions status` says "not installed" for its technology.

Not for element-not-found, timeouts, or selector failures while the browser tabs are listed: target problem, see [uia-recover-selector-guide.md](uia-recover-selector-guide.md).

## Signal → action

| Signal (marker / message text) | Meaning | Action |
|---|---|---|
| `[extension missing]` · "You need to install/enable the UiPath Extension for {browser}" · "Cannot communicate with the browser extension" · "Could not communicate with the UiPath extension for browser '{browser}'…" | Not installed, or disabled in the browser | [§ Procedure](#procedure-browser-extensions); on a Mac, [§ macOS](#macos). Target inside a remote-desktop client window → out of CLI reach: report that the browser's extension is needed on the remote machine. |
| "Cannot communicate with the browser, please check the UiPath extension. If the UiPath extension for Safari is installed and enabled…" · "The UiPath extension for Safari is not installed correctly…" | macOS: the Safari extension is missing, disabled, or installed from the wrong place | User action: give the user the message, which carries the installation link. |
| `[extension incompatible]` · "The UiPath Web Automation browser extension cannot be used with the {package} {version} package" | Extension/package version mismatch, or browser policy `DeveloperToolsAvailability` ≠ 1 | Procedure: `install` upgrades the extension when the installer ships a newer one. Marker persists after the restart → report the message; policy and package choice are user decisions. |
| `[extension update required]` | Installed extension too old for multi-profile automation | Procedure: `install` upgrades it. |
| `[extension unreachable]` · "Cannot access the indicated browser window. Note: If using Incognito Mode…" | Private/incognito window | Allow the extension in private mode, or use a normal window. |
| `[file URL]` · "…enable 'Allow access to file URLs'" | Tab on `file://` without file access | Enable "Allow access to file URLs" for the UiPath extension. |
| `[requires elevation]` | Browser elevated, automation process not | User action: run the browser non-elevated. |
| `[IE mode blocked]` | Edge tab in Internet Explorer mode while the Edge extension is not installed or not enabled | [§ Procedure](#procedure-browser-extensions) with `--type Edge`. |
| `[IE protected mode]` | Internet Explorer runs in an AppContainer, possibly with Enhanced Protected Mode: UI Automation cannot access it | No extension fixes it: report. |
| Browser window, no `BrowserTab`, no marker | A browser other than Chrome, Edge or Firefox (e.g. Brave): `extensions` has no `--type` for it | Nothing to install through the CLI: report. `wN` still drives it as a desktop application. |
| "Target Java application cannot be accessed. One of the reasons might be that the Java extension is not installed." | Java extension missing, or another access problem | `extensions status --type Java`: "not installed" → Procedure steps 2–3 with `--type Java`, then [§ Non-browser extensions](#non-browser-extensions). "installed" → that section. |
| "UiPath Citrix Extension not installed." · "UiPath Windows Remote Desktop Extension not installed." · "UiPath VMware Horizon Extension not installed." | Client-side remote-desktop extension missing | Procedure steps 2–3 with `--type Citrix` / `Rdp` / `VMwareHorizon`, then [§ Non-browser extensions](#non-browser-extensions). |
| "Could not connect to the remote session. Please verify your network connection, and make sure that the UiPath Remote Runtime is installed and running on the server." · in Studio: "Cannot automate remote app: UiPathRemoteRuntime.exe is not running in the remote session…" | UiPath Remote Runtime missing or not running on the remote machine | Out of CLI reach: report the message; the Studio text carries the installer link. |
| "Cannot automate remote app. You need to install/enable the associated UiPath Extension on the remote machine." | Remote Runtime is running; an extension is missing on the remote machine: the application's browser extension, or the remote-desktop client extension of a nested session | Out of CLI reach: report, naming the extension needed there. |
| "Attaching to Chromium API protocol failed…", alone or with "…please close any extension pop-up using a different input method" | The Chromium debugger could not attach; the second text names an open extension pop-up as the cause | Not fixed by an install: change input method, [input-methods-guide.md](input-methods-guide.md). |

"User action" and "report" rows: name the exact setting or message to the user and stop the extension work.

## Procedure (browser extensions)

1. **Confirm state.** `uip rpa uia extensions status --type <Chrome|Edge|Firefox>`. "not installed" → 2. "installed" with `[extension incompatible]` or `[extension update required]` → 2: the install upgrades the extension. "installed" with `[extension missing]` or `[IE mode blocked]` → the browser started before the install, or has the extension disabled: 4.
2. **Install, after the user agrees.** Ask one question whose recommended answer is the install with `--accept-prompts`, and say what it does: the installer changes the machine, a UAC prompt may appear that only the user can accept, and all open windows of that browser are force closed. Recommend it whatever the number of open windows: the extension works only after the browser restarts, so keeping the browser open only postpones the same close. When saying what closes, count that browser's own windows in the snapshot, not the snapshot's totals. Word the question and its choices by what happens on the user's machine and browser; leave out command lines and flag names. On a yes, `uip rpa uia extensions install --type <type> --accept-prompts`. An install without `--accept-prompts` may be offered as a second choice for a user who wants the browser kept open, never as the recommended one: the installer's dialogs then appear on the host machine and the command waits until the user answers them. Set no short shell timeout, and run no other `uip rpa uia` command for the project until it returns.
3. **Act on the output.**

   | Output | Action |
   |---|---|
   | "The {type} extension is installed." · "…is upgraded." | 4. |
   | "…is installed. You need to enable it manually from {page}, then restart the browser." | User action: name the page, wait until the user has enabled the extension and restarted the browser, then 4. |
   | "…is installed for the current user. To finish, bring the Firefox window… accept its prompt to add the extension." | User action: tell the user to bring that Firefox window to the front and accept the prompt, wait until they have, then 4. No restart. |
   | "…is already installed for the current user…" · "…is already installed machine-wide…" | Nothing was run. 4. |
   | "…permissions are required to install…" · "…to upgrade…", followed by a hint | Host not elevated; nothing was changed. Re-run the same command, `--accept-prompts` included, with what the hint offers. Hint offers `--force` → add `--force` and tell the user to accept the UAC prompt on the host machine. Prefer it over `--scope User`: the machine-wide install comes up enabled in the browser. Hint offers only `--scope User` → add `--scope User`, then the enable-manually row. Hint offers neither → report: an administrator must run the command. |
   | "The installation of the {type} extension failed. …" | Report the output; do not retry in a loop. |
   | "This host has no installer for the UiPath extensions. …" | A Mac: [§ macOS](#macos). Otherwise give the user the link; stop. |

4. **Re-snapshot, restart if needed.** Fresh top-level `snapshot capture`, read the YAML, then go through these in order.
   - **Browser window gone** → the installer closed it: `interact browser open <url> --browser <type>`, snapshot again.
   - **Bring the user's windows back** after that reopen. The browser lists more tabs than the page just opened → it restored its session itself (Firefox does): send nothing. It lists only that one tab → it did not (Chrome and Edge): `snapshot capture <wN>` of the reopened window, then `interact type <eN> "[d(ctrl)d(shift)]t[u(shift)u(ctrl)]"` on its address bar, once per window that browser had before the install. Never more: the next press reopens a tab the user had closed on purpose. Snapshot again.
   - **Marker on a browser not restarted since the install** → it keeps the marker until restarted (Firefox does); `uia reset` changes neither the marker nor the host's elevation. Ask the user first, always, and say that this restart may not bring the windows back. On a yes, close every window of that browser (`interact window close <wN>`) and start it again, or let the user restart it; then snapshot again.
   - **Marker survives a restart**, the reopen above included → `[extension incompatible]` or `[extension update required]`: report it: the install did not clear it, and policy and package choice are user decisions. `[extension missing]` or `[IE mode blocked]`: ask the user to check that the UiPath extension is enabled on the browser's extensions page (`chrome://extensions`, `edge://extensions`, `about:addons`); still there → 5.
   - **Done** when the window lists `BrowserTab` children with no marker and the windows the installer closed are back.
5. **Repair an installed extension that does not connect.** Ask the user once, worded as in 2, for the removal and the reinstall together. Run the install of 2 first: its "already installed" output names the scope (any other output: act on it as in 3). Then `uip rpa uia extensions uninstall --type <type> --accept-prompts` and the install again without asking, with `--scope User` when that output said "for the current user": the CLI's own advice in that output. Removing a machine-wide installation follows the same elevation row as the install. Marker still there afterwards → report.
6. **Re-capture affected targets.** Any target configured against `wN` as a desktop application while tabs were missing is reconfigured through `bN`.

## Non-browser extensions

`--type Java | Citrix | Rdp | VMwareHorizon | AmazonWorkspaces`: same commands and outputs, Windows hosts only. Only steps 2 and 3 of the procedure apply, and the question leaves out the browser close. Where a step 3 row says 4, do the after-install bullet below instead, and a `--scope User` install of these types needs no enabling. `Java` and `Citrix` install machine-wide only, so `--scope User` is never the way out for them. No snapshot marker exists for them: act on an error text from the table or on `status` "not installed" for the technology the target uses, never on an empty tree alone (an empty tree also means wrong framework: [skills/uia-interact/SKILL.md § Error Recovery](../skills/uia-interact/SKILL.md#error-recovery) first).

- Remote-desktop extensions are the client half. The remote machine needs the UiPath Remote Runtime and, for a browser, that browser's extension; the CLI can neither check nor install them: a "Cannot automate remote app…" text after a successful client install → report it (table above).
- `--type Java` takes no JRE path. A Java application that bundles a private JRE and still exposes no elements after the install and an application restart → report with the JRE path.
- After install: restart the Java application, all Citrix applications or the Amazon WorkSpaces client; reconnect Remote Desktop and VMware Horizon connections. Then re-snapshot.

## macOS

A Mac host has no installer: every `extensions` command, `status` included, fails with "This host has no installer for the UiPath extensions. …". The procedure does not apply. Signal: a browser window that lists no `BrowserTab`, with or without a marker.

- **Install from UiPath Assistant.** Ask the user to open UiPath Assistant's UiPath Extensions page and install the extension for that browser from there, with the browser closed, then to accept what the browser asks (Chrome: Enable Extension in its pop-up). When the user says it is done, take a fresh top-level snapshot: done when the window lists `BrowserTab` children.
- **Anything the page does not list** (a browser it lacks, or a non-browser type). No install path on macOS: report.

## Rules

- Install, upgrade and uninstall extensions only through `uip rpa uia extensions`, or by handing the user the exact setting or link. Never download installers, run `SetupExtensions`, or edit policies or the registry.
- Pass `--accept-prompts` once the user has agreed to the install and to having that browser closed, never before asking: it answers the installer's questions for them and force closes all open windows of that browser.
- With `--remote`, the commands act on the remote machine, where nobody answers dialogs: always pass `--accept-prompts`, and tell the user it closes the browser there. Pass `--force` there only when the user confirms that someone at the remote machine will accept the UAC prompt; otherwise report the permissions output.

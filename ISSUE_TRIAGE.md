# ESPUI open issue triage

State: 2026-11-03, checked against master after `8e7dead` + the #242/#248/#328 commits.
41 open issues. Line numbers refer to the code at that point.

Already fixed and closed in this round: #242, #248, #269, #271, #313, #318, #328 (#331 commented).

**Fixed in the working tree, not yet committed / closed:** #84, #181, #183, #210, #267, #282, #297, #303, and both side findings.
Not tested on a device or in a browser yet.

## Summary

| Group | Issues |
|---|---|
| Valid, easy fix | #181, #183 + #303, #210, #267 + #282, #297, #84 |
| Docs-only fixes | #169, #206, #226, #343, #293 |
| Valid, hard / needs repro | #321 + #322, #338 |
| Feature requests | #125, #172, #187, #195, #201, #240, #265, #290, #305, #327 |
| Outdated / answered → close | #130, #150, #156, #157, #164, #175, #179, #186, #202, #205, #209, #219, #263, #340 |
| Unsure (needs device check) | #279 |

Side findings (no issue yet): see the end of this file.

---

## Valid bugs, easy fix

All JS fixes need `cd tools && go run prepare_static_ui_sources.go -a` afterwards.
That also rewrites the other headers with only gzip-timestamp noise, so restore those.

### #181 Console "Unknown type or event" for UPDATE_TAB (111)
- `data/js/controls.js` switch has no `case UPDATE_TAB`. `UPDATE_OPTION`, `UPDATE_MIN`, `UPDATE_MAX`, `UPDATE_STEP` and `UPDATE_SEPARATOR` are missing too, so those messages fall through to `default`.
- Fix: `case UPDATE_TAB: $("#tablink" + data.id).html(data.value); break;` plus empty cases for the others. Label, visibility and style are already handled after the switch.

### #183 + #303 Controls created hidden can never be shown (tab visibility / panel gone after refresh)
- Every add-case renders only `if (data.visible)` (controls.js ~370, 381, 399, 407, 474, 572, tab at ~480). `updateVisibility()` (src/ESPUI.cpp ~982) sends a plain update, and `$("#id"+id).show()` then has no element to show.
- Tabs have no `#id<id>` element at all (`#tablink<id>` / `#tab<id>`), so live visibility never worked for tabs.
- Fix options:
  - Quick: in `updateVisibility()`, send `RebuildNeeded` when visibility goes from false to true.
  - Proper: always `addToHTML`, then `.hide()` when `!data.visible`. Handle tabs in `UPDATE_TAB` by toggling `#tablink<id>`'s `<li>` and `#tab<id>`. If the active tab is hidden, switch to another (`tabs.switchTab`).

### #210 Separator inside a group renders nothing
- A grouped child goes through `elementHTML()`, which has no `UI_SEPARATOR` case and returns `""`.
- Fix: add `case UI_SEPARATOR: return "<div id='id"+id+"' class='sectionbreak'><h5>"+data.label+"</h5><hr/></div>";`. Keeping the `id` lets visibility and label updates work for it too. The `width: 20%` part of the issue could not be reproduced and is probably outdated.

### #267 + #282 Number/Text/Select text turns white after an update
- The first render uses `style='color:black; ' + elementStyle` (controls.js ~1112, ~1115). The update cases do `.attr("style", data.elementStyle)` (~635 number, ~642 text, ~652 select), which drops `color:black`. It only happens when an elementStyle is set.
- Fix: `.attr("style", "color:black; " + data.elementStyle)` in those three update cases. Also, the first render appends the literal `undefined` when no elementStyle is set. Guard it the way `elementStyle` is guarded elsewhere.

### #297 Non-printable characters in text input break the UI
- ArduinoJson only escapes `" \ \b \f \n \r \t`. Other bytes below 0x20 go out raw, which is invalid JSON, so the client's `JSON.parse` throws.
- Fix: in `ESPUIclient::SendJsonDocToWebSocket` (src/ESPUIclient.cpp ~573), after serializing, replace raw bytes `< 0x20` with `\u00XX`. Alternative: sanitize in the text control's value setter.

### #84 Number min/max not enforced when typing
- `numberchange()` (controls.js ~912) sends the raw value, and the server (`ESPUIcontrol.cpp` ~313) doesn't clamp either.
- Fix (client side, ~6 lines): read `min`/`max` attrs, clamp, write back, then send. Labelled "feature request", so it could also just be closed.

---

## Docs-only fixes

- **#169** README ~476: say clearly that the shorthand helpers (`button`, `slider`, `label`, …) take no parent, so their controls always land above the tab bar. Use `addControl(..., parentId, ...)` for tabs and groups.
- **#206** README ~250, 273, 296, 321, 392 say `ESP.updateX()`. Change to `ESPUI.updateX(id, value)` and mention `updateControlValue(id, String)`. Tabs make no difference to updating.
- **#226** Document Min/Max/Step child controls (none in the README). Note that `updateNumber(id, int)` truncates floats; use `updateControlValue(id, String(f, 1))`.
- **#343** README ~79-102 still lists me-no-dev ESPAsyncWebServer/AsyncTCP and `LittleFS_esp32`. Update to esp32async / RPAsyncTCP like `library.json` and `pio_examples/gui/platformio.ini`.
- **#293** (labelled wontfix) All Arduino examples (`gui`, `completeExample`, `completeLambda`, `tabbedGui`, `gui-generic-api`) hard-`#error` on ESP8266 without the OOM debug option. Either make it `#warning`, or make the message say *how* to enable it (Arduino IDE: Tools → Debug level → "OOM"). The reporter's question was never answered.

---

## Valid but hard / needs repro

### #321 + #322 Crashes / blank page with many or large controls on ESP32
- #321: stack canary in async_tcp while updating labels. #322: many selects/options lead to a blank page.
- Likely contributors: `NotifyClients` walks `MapOfClients` and runs the client FSM from the user task, while async_tcp inserts/erases clients and runs the same FSM, with no lock (the semaphore only guards the control list). The ESP32 defaults also send huge frames (`jsonChunkNumberMax = 0`, 8000-byte doc).
- Confirmed workaround from two users: `ESPUI.jsonChunkNumberMax = 4;`.
- Cheap mitigation: change the ESP32 default to chunked. Real fix: guard `MapOfClients` / FSM against concurrent access.

### #338 Site doesn't load on ESP32-S3 + pioarduino 3.3.6
- Static files are served extremely slowly or never finish (zepto). Nothing in ESPUI's handlers explains that. The reporter uses the deprecated mathieucarbou AsyncTCP/ESPAsyncWebServer forks.
- Ask for a retest with current master and the `esp32async` libs from `pio_examples/gui/platformio.ini`.

### #279 Pad centre button stretched on Android (unsure)
- `.control .confirm` (data/css/style.css ~575) sets width but no height, and the height comes from `line-height: 3`. Likely fix: `height: 3em; line-height: 3em; padding: 0;`. Needs checking on an Android phone.

---

## Feature requests

| # | Request | Notes |
|---|---|---|
| #125 | Graph x,y points + basic-auth logout | `clearGraph()` exists now. x is always the client's timestamp. No logout. |
| #172 | Compact responsive layout | Only basic breakpoints. Can be done today with `setCustomCSS()`. |
| #187 | Native ESP-IDF port | Large rewrite. Arduino-as-component already works. |
| #195 | Terminal / append-text element | Nothing like it. Label updates replace content. |
| #201 | Logarithmic slider | Linear `<input type=range>` only. |
| #240 | Server-pushed popup / alert | No message type for it. The owner suggested a simple `alert` push. |
| #265 | Remove a control without a full rebuild | `removeControl` always rebuilds or reloads. Workaround: `updateVisibility(id, false)`. Needs a new message type. |
| #290 | Scoped enums (`None` etc. pollute the global namespace) | Breaking change. The owner asked for a PR. |
| #305 | Custom pad button captions | Hardcoded in `controls.js`. The collaborator's answer "adjustable via API" in the thread is wrong. |
| #327 | Clear all select options | No helper. Today: `removeControl()` each option ID. A `clearChildren(id)` helper would be small. |

---

## Outdated / answered → can be closed

| # | Why |
|---|---|
| #130 | Graph not plotting: stale localStorage. Fixed in 48594de (`restoreGraphData` returns an array). |
| #150 | Embedding an iframe in a label works, since label values are raw HTML. Answered in the thread. |
| #156, #179 | `LITTLEFS.h` not found: ESPUI.h now uses the core `LittleFS.h`, with a fallback only for old cores. |
| #157, #186 | Bootloop/assert in old lorol `esp_littlefs_format`: library no longer used, mount/format order fixed. (#186's "PROGMEM UI not starting" never got logs, so close as needs-info.) |
| #164 | WebSocket drops: the client now auto-reconnects (5 s timer + `onerror`, bce624b). |
| #175 | Custom CSS/JS injection: `setCustomCSS()` / `setCustomJS()` exist and are documented. |
| #202 | Grouped children have no labels by design. The README documents the workaround. |
| #205 | User-code bug (`=` vs `==`, shared global). Answered. |
| #209 | Blank UI with many controls on ESP8266: chunking/fragmentation added, and the reporter confirmed it works (Oct 2024). |
| #219 | Reset loop caused by `LittleFS_esp32` being pulled in. Dependencies have changed since. |
| #263 | Panic + HTML-table labels from the 2023 const-char* label era. Labels are copied now. Medium confidence, the reporter's repo is gone. |
| #340 | Label width: answer is `ESPUI.setElementStyle(labelId, "width: 50%;")`. Question only. |

---

## Side findings (no issue filed)

1. **`SendJsonDocToWebSocket(..., uint16_t clientId)` never targets a single client.** src/ESPUI.cpp ~1086 / ESPUI.h ~305: `if (0 > clientId)` with an unsigned type is always false, so `clearGraph` / `addGraphPoint` with a client ID broadcast to everyone. The test is also inverted. Fix: `int clientId`, `if (clientId >= 0)`.
2. **ESP8266 `prepareFileSystem()` format logic is inverted.** src/ESPUI.cpp ~419: `if (EspuiLittleFS.format())` prints "Format Failed" and returns when the format *succeeds*, and continues with an unmounted FS when it fails. It also never re-mounts after formatting. Fix: `if (!EspuiLittleFS.format() || !EspuiLittleFS.begin())`.
3. **(fixed: clearGraph now sends its own ClearGraph = 22 message) Any update to a graph control clears its data.** The update type for Graph is `9 + 100 = 109`, which is the same number as `CLEAR_GRAPH` in controls.js. So `setElementStyle`, `updateVisibility`, `setPanelStyle` etc. on a graph wipe its points. Fixing it needs a separate message type for clearGraph (a protocol change).

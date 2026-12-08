# Main media input select

Round trip: user (or UI / Google script) picks an activity → `script.main_media_set` switches AVR / TCL / HOT box; `sensor.main_media_detected` best-guesses from live devices → helper **syncs** without re-running the switcher. When the TV changes activity on its own (TV remote, HDMI input), **Main Media - AVR follows TV** moves only the Marantz input.

AVR is **TV Audio** for every activity except **HOT** (MagicHD). TCL HDMI: **Cable** = HDMI 4, **Playstation** = HDMI 1 (HomeKit `media_player.85c855_television` when available).

**Chromecast is obsolete for now:** removed from the helper options, script selector, wrapper script, Google Assistant and customize (commented out with a restore note in each place). The detected sensor follows the helper options, so it no longer detects Chromecast either.

---

## Automations (source: `automations.yaml`)

| Automation `id` | Alias | Mode | Role |
| --------------- | ----- | ---- | ---- |
| `1774986352971` | Main Media - Run script from helper | restart | User/UI helper change → `script.main_media_set` (ignores automation/script writes) |
| `1774988148886` | Main Media - Sync helper from devices | restart | Copy `sensor.main_media_detected` onto the helper |
| `main_media_ensure_options` | Main Media - Ensure helper options | single | HA start / automation reload → `input_select.set_options` |
| `main_media_sync_guard_reset` | Main Media - Reset sync guard | restart | Safety net: guard off when the switcher stops (even after an abort) or after 2 min on |
| `main_media_avr_follow_tv` | Main Media - AVR follows TV | restart | Detected activity changed (held 5s) → Marantz source HOT / TV Audio via `script.main_media_avr_set` |

---

## Run script from helper

**Trigger:** `input_select.main_media` any transition.

**Condition:** `from` and `to` exist and **differ**, `trigger.to_state.context.parent_id` is **none** (user / UI / Google write, not an automation or script), and `input_boolean.main_media_sync_guard` is **off**.

The old **streaming → HOT** block was removed (2026-12-08): sync writes are already excluded by `parent_id` + guard, so it only stopped users from picking HOT in the dropdown after a streaming activity.

**Action:** `script.main_media_set` with `media_activity: '{{ trigger.to_state.state }}'` only. DPAD counts come from the script's `apps` table.

```mermaid
flowchart LR
  U[User changes input_select.main_media] --> S[script.main_media_set]
  S --> D[AVR TCL HOT box]
```

---

## Detected sensor

`sensor.main_media_detected` (`templates/main_media.yaml`) is a **trigger-based** template sensor, so its state is restored after an HA restart (it used to fall back to **Off**). Triggers: HA start, template reload, any state/attribute change of the Marantz, TCL and HomeKit TV, and changes to the helper's `options`.

It **follows the current config**: app activities are the helper options other than Off / HOT / Playstation; the lowercased name is matched in the TCL `app_id` / `app_name`. Removing an option removes its detection; if the helper is unavailable a built-in list is used. Best-guess, **never Unknown**. First match wins:

1. AVR off and TCL off → Off
2. TCL app matches an app activity (plex, jellyfin, stremio, netflix, youtube)
3. HomeKit source Playstation / PS5 → Playstation
4. AVR source HOT → HOT
5. HomeKit **Cable** and (TCL `app_id` is `com.tcl.tv` **or** AVR is not TV Audio) → HOT. HomeKit Cable lingers after leaving the input, so with the AVR on TV Audio it only counts while the TV is really on its HDMI input app.
6. Else previous value (restored across restarts; a previous value that is no longer an option becomes Off)

Do **not** use `media_player.tcl_tv_2` (Jellyfin client session, not a second TV).

---

## Sync helper from devices

**Triggers:** `sensor.main_media_detected` changes, or `script.main_media_set` goes `off`.

**Conditions:** switcher is idle; detected value is a helper option; value differs from the helper.

**Action:** turn on sync guard → `input_select.select_option` → turn off guard.

```mermaid
flowchart TD
  DEV[AVR TCL HomeKit] --> SEN[sensor.main_media_detected]
  SEN --> C{switcher idle and option differs?}
  C -->|yes| SET[input_select.select_option]
  C -->|no| SKIP[keep helper]
```

---

## Reset sync guard

`script.main_media_set` turns `input_boolean.main_media_sync_guard` on first and off last. If the script aborts in between, the guard used to stay on until restart (`initial: false`) and every dropdown change was ignored. The reset automation turns it off 2s after the switcher stops (lets the sync write finish), or after the guard has been on for 2 minutes, as long as the switcher is not running. AVR / TV / HOT box steps are also `continue_on_error` now, so an unavailable device no longer aborts the run.

---

## AVR follows TV

**Trigger:** `sensor.main_media_detected` state change, held **5s**. On power-on the AVR wakes on its last input (HOT), so recorder history (2026-12-02..07) shows a 3–8s **HOT** blip before YouTube / Plex is detected. Second trigger: Marantz turns **on** (held 5s), so an app opened before the receiver was powered still gets TV Audio.

**Conditions:** `input_boolean.main_media_avr_follow` on (`initial: true`, so turning it off pauses until the next restart), sync guard off, `script.main_media_set`, `script.main_media_youtube_michelle` and `script.main_media_avr_set` idle (Michelle is not covered by the sync guard), Marantz **on**, target differs from the current Marantz source.

**Target:** HOT → **HOT**; any app or Playstation → **TV Audio**; Off → nothing.

**Action:** `script.main_media_avr_set` with the source and `power_on: false` (the helper stops if the AVR is off). It never powers the AVR on or off, never changes volume and never relaunches apps. A manual AVR source change (AVR remote) is respected until the TV changes activity again, because the sensor keeps the app activity ahead of AVR HOT.

```mermaid
flowchart LR
  TV[TV remote: app or HDMI input] --> SEN[sensor.main_media_detected]
  SEN -->|5s, scripts idle, AVR on| F[script.main_media_avr_set source]
  SEN --> SYNC[Sync helper - guarded, no switcher run]
```

---

## Scripts (`scripts.yaml`)

`script.main_media_set` is the switcher (`mode: restart`). Wrappers (`script.main_media_hot`, `_plex`, `_jellyfin`, `_stremio`, `_netflix`, `_youtube`, `_playstation`, `_off`) call it with the activity only, for Google Assistant.

**Single launch table:** the `apps` variable in `script.main_media_set` holds the package or URL and Home-grid DPAD counts per app. One branch launches every URL app and one branch every package app (replaces three copied package branches). Optional fields `app_dpad_down` / `app_dpad_right` override the table for calibration. They have **no `default:`** on purpose: HA only uses field defaults to pre-fill the UI, so a default would override the table when the script is run from the UI.

| App | Launch | DPAD fallback (down, right) |
| --- | ------ | --------------------------- |
| Plex | package `com.plexapp.android` | 2, 1 |
| Jellyfin | package `org.jellyfin.androidtv` | 2, 2 |
| Stremio | package `com.stremio.one` | 2, 3 |
| Netflix | URL `https://www.netflix.com/title` | – |
| YouTube | URL `https://www.youtube.com` | – |

**AVR helper:** `script.main_media_avr_set` (fields `source`, optional `volume_pct`) is shared by the switcher, the Michelle script and the follow automation (`mode: queued`, so overlapping callers don't cancel each other's volume step; `power_on: false` = never turn the AVR on). It powers the Marantz on only when needed (waits max **3s** for `on`), selects the source only if it differs, checks it took (2s) and retries once, then waits for the AVR to report on (max 5s) and sets volume (clamped to 70%; Marantz volume is one global level, not per input). An AVR that is already on switches at once. In the switcher the AVR, the HOT box and the TV launch run **in parallel**.

**Per-activity volume:** `input_number.main_media_volume_<activity>` (%, `initial` **50** for hot, plex, jellyfin, stremio, netflix, youtube, playstation). `volume_youtube_michelle` is the quieter override (**35**). Script field `volume` overrides one run. Max 70% as a safety cap (denonavr `volume_level` 0..1 maps to about -80..+18 dB). `initial` means git is the source of truth: UI changes last until the next restart.

**HOT box (SmartIR IR toggle):** `turn_off` only when HA thinks the box is `on`, `turn_on` only when `off` (Off, streaming and Michelle paths).

### YouTube Michelle (standalone)

`script.main_media_youtube_michelle` — **not** routed through `main_media_set`. Marantz TV Audio at `input_number.main_media_volume_youtube_michelle` (default **35**) via `script.main_media_avr_set`, TCL on, HOT box off if on; sends **HOME**, launches YouTube via `https://www.youtube.com`, then DPAD profile selection for **Michelle** (YouTube Kids profile).

| Step | Action |
| ---- | ------ |
| Power | AVR helper + TCL on + HOT box off (if on), in parallel |
| AVR | Source TV Audio; volume from the Michelle helper (35) |
| App | `play_media` URL `https://www.youtube.com` |
| Profile | Best-effort DPAD on **Who's Watching** (`profile_dpad_right`, default **1** = second tile) + ENTER |

**Limitations:** No official deep link for a named YouTube profile. If the picker does not appear (YouTube resumes last profile), open the account menu manually once or increase the post-launch delay. Tune `profile_dpad_right` (0–6) to match Michelle's tile position. Google Assistant: **Script YouTube Michelle** (aliases include *YouTube Kids Michelle*). GA config change needs HA restart to sync.

| Activity | Marantz | TCL | Extra |
| -------- | ------- | --- | ----- |
| HOT | source HOT, volume helper (50) | HomeKit **Cable** if up; else `com.tcl.tv` | `living_room_hot` on if off |
| Plex / Jellyfin / Stremio | TV Audio, volume helper | package launch → DPAD fallback | HOT box off if on |
| Netflix / YouTube | TV Audio, volume helper | URL launch | HOT box off if on |
| Playstation | TV Audio, volume helper | HomeKit **Playstation** if up; else input menu remote (`F3` → HDMI 1) | WoL `78:C8:81:F5:03:6A`; HOT box off if on |
| Off | turn_off | turn_off TCL | HOT box off if on; PS5 left in rest |

HomeKit HDMI select is skipped when `85c855_television` is unavailable (`continue_on_error`). **TCL HomeKit re-paired 2026-08-15** — live entity is `media_player.85c855_television` (port **35483**). Entity registry `_2` suffix removed 2026-08-15. SmartIR Broadlink controller: `remote.rmproplus_42_d7_58` (not raw IP).

### Validation (2026-12-08, config only)

No device was touched. An offline dry run rendered the real YAML templates with stubbed states (jinja2): DPAD plans per app, overrides (including an explicit 0), volume fallback / override / clamp, 15 detected-sensor scenarios (from the 2026-08-15 snapshots) and the follow automation's target and condition. All passed. HA `check_config` (local 2026.12.1, dummy secrets) reported no errors for automation, script, template, input_number or input_boolean. **Live read-only check (long-lived token, GET and `/api/template` only, no service calls):** on HOT the TCL reports `app_id` **com.tcl.tv** and HomeKit **Cable**; Marantz `source_list` has exactly **HOT** / **TV Audio**; the new sensor template rendered on live HA gives **HOT** and the follow automation would not fire (AVR already HOT). Recorder excludes `media_player`, `script`, `input_boolean` and `automation`, so only `sensor.main_media_detected` / `input_select.main_media` history exists (it showed the HOT power-on blip that set the 5s hold). The default dashboard (Home view, 5th card) still lists `script.main_media_chromecast`; remove that row in the UI. **Still pending:** cold-start AVR timing (3s) and the follow automation end to end after deploy.

### Android TV app launch (2026-08-15 evening, DPAD calibration)

Per-app launch in `script.main_media_set` — **no search/text fallback** (removed katniss `SEARCH`, `text:`, `market://`, and cross-app URL retries). TCL Google TV uses **voice search** in katniss; `androidtv_remote` `text:` does not reliably override stale voice queries (e.g. prior **“funny shows”** session — not in repo YAML).

| Activity | Steps (after power + AVR TV Audio + HOME + 800ms) |
| -------- | ---------------------------------------------- |
| YouTube | `play_media` URL `https://www.youtube.com` only |
| Netflix | `play_media` URL `https://www.netflix.com/title` only |
| Plex / Jellyfin / Stremio | `play_media` app package → wait 2s → **one** home-grid DPAD fallback if `app_id` still wrong |

**DPAD fallback (package apps only):** `HOME` → 75ms → `DPAD_DOWN` × `app_dpad_down` (75ms between each) → `DPAD_RIGHT` × `app_dpad_right` (75ms between each) → 75ms → `ENTER`. Runs only when package `play_media` fails after the initial `HOME` + 800ms. Navigates from **Google TV Home grid** (no `ALL_APPS` drawer). Per-app counts now live in the `apps` table (Plex 2/1, Jellyfin 2/2, Stremio 2/3); wrappers pass only the activity.

**HOME in fallback:** One `HOME` before DPAD (not two). Initial script `HOME` exits the foreground app; the fallback `HOME` resets Google TV grid focus when already on the launcher. MCP tests (2026-08-15 ~19:00): zero fallback `HOME` → wrong app or launcher; one fallback `HOME` → Plex reliably; second fallback `HOME` redundant. No native “reset focus” command in `androidtv_remote` (only `HOME`; `MOVE_HOME` not documented and untested as alternative).

**DPAD timing:** TCL Google TV currently uses **75ms** between each remote press. **100ms** and **200ms** also passed Stremio MCP tests; **75ms** passed 2/2 (2026-08-15).

**“Funny shows” root cause:** stale Google TV (katniss) voice search from a prior session. Opening `SEARCH` re-ran the old query; `text:Jellyfin` did not replace voice input. **Fix:** DPAD navigation from Home grid only.

**HOT box re-trigger (sensor fix):** `sensor.main_media_detected` no longer maps HomeKit **Cable** → HOT when AVR source is **TV Audio** (stale HDMI input during streaming). Sync guard + streaming→HOT block in run-script automation unchanged.

**MCP probes (TCL Google TV, 2026-08-15):**

| Method | Jellyfin | Netflix | YouTube |
| ------ | -------- | ------- | ------- |
| `play_media` app package | Silent fail (`app_id` stays launcher) | — | — |
| `play_media` URL | N/A | **Works** | **Works** |
| Home grid DPAD | `HOME`×2 reset + navigate from HOME; defaults per wrapper | — | — |

**HOT box:** `media_player.turn_off` on `living_room_hot` works via MCP. Streaming branch runs it sequentially after TV/AVR power-on and again after AVR source select.

---

## Index

- [Automation suite index](automations-index.md)

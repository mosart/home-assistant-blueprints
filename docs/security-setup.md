# Security setup ("Beveiliging")

The owner's alarm logic lives in Home Assistant (not in this repo). This file
records the design so a later session can maintain it. Edit through the HA MCP
tools.

## Pieces

| Entity | Role |
|---|---|
| `alarm_control_panel.beveiliging` | Template alarm panel (UI helper). State = `input_select.beveiliging_status`. Code format `number`, no code needed to arm. Disarm calls `script.beveiliging_uitschakelen` with the code. |
| `input_select.beveiliging_status` | `disarmed` / `armed_away` / `triggered`. |
| `input_text.alarm_code` | The code (password mode, 4–8 digits). Empty = code disarm impossible. |
| `input_number.alarm_afteltijd` | Countdown minutes before the critical notification (default 10). |
| `input_boolean.oppas_thuis` | Manual "babysitter is home" switch. |
| label `vertrouwd` | On `device_tracker` entities of trusted people (babysitter). Any trusted tracker `home` blocks arming and disarms. |
| `script.beveiliging_inschakelen` | Status → armed_away, arms the UniFi Protect Alarm Manager (Away profile). |
| `script.beveiliging_uitschakelen` | Checks code (or `zonder_code: true` from automations). Wrong code: tablet camera snapshot to `/media/alarm/`, push to Juul and Maurice. Right code: status → disarmed, UniFi disarmed, lights restored from `scene.alarm_lichten_voor`, tablet back to its default dashboard. |
| `automation.beveiliging_aan_als_niemand_thuis_is` | Arms when Juul and Maurice are `not_home` 10 min, no babysitter, no trusted device, and all indoor occupancy sensors off for 10 min. Disarms (no code) when either comes home, the babysitter switch turns on, or a trusted device comes home. |
| `automation.beveiliging_alarm_gaat_af` | Indoor occupancy `on` while armed: status triggered, snapshot lights into `scene.alarm_lichten_voor`, all `verlichting` lights red 100 %, tablet screen on + built-in `security` view, oprit snapshot pushed, then every minute a TTS message on the tablet (Companion app `notify.mobile_app_tablet_woonkamer`, `alarm_stream_max`) counting down. After the countdown: critical push (Android alarm channel, iOS critical sound). `mode: single` on purpose so new motion does not restart the countdown. |
| `automation.melding_bij_persoon_op_de_oprit` | Separate, older automation (blueprint `unifiprotect_person_detection`): person on the oprit camera while Juul and Maurice are away → push with snapshot. Never triggers the alarm; only indoor motion does. Listed under Instellingen on the dashboard. |
| `automation.melding_bij_persoon_op_de_oprit` input `tap_url` | `/dashboard-beveiliging/tijdlijn`: tapping the push opens the timeline instead of the live camera. |
| `script.beveiliging_vastleggen` | The one way to put a photo in the timeline. Fields `titel`, `bericht`, `camera` (default G4 oprit), `soort`, `melden`. Snapshot to `/media/snapshots/<YYYY-MM-DD>/<HHMMSS>_<soort>.jpg`, points `camera.beveiliging_laatste_foto` at it (`local_file.update_file_path`), writes a `logbook.log` entry on that camera (the timeline), and with `melden: true` pushes to both phones with the photo attached and tap → timeline. |
| `camera.beveiliging_laatste_foto` | `local_file` camera (config entry `01M8VNH25H4FHQ6Q9NS07GZJQX`) showing the latest timeline photo; its logbook is the timeline. |
| `automation.melding_bij_beweging_brievenbus` | Mailbox flap opens → photo via `script.beveiliging_vastleggen` (timeline), then its own push to both phones. If `binary_sensor.g4_instant_persoon_gedetecteerd` is on or changed in the last 10 min, it is titled "📬 De postbode is geweest" and sent with tag `persoon_oprit`, replacing the person push; otherwise "📬 Post!" with tag `post`. |
| postman pairing on `automation.melding_bij_persoon_op_de_oprit` | Blueprint inputs `tag: persoon_oprit`, `quiet_after: [binary_sensor.sonoff_brievenbus]`, `quiet_minutes: 5` (no person push in the 5 min after the mailbox). |
| `automation.beveiliging_tijdlijn_oprit_en_alarm` | Timeline only, no push. Person while both are away: logbook line only (the person blueprint already saved `<HHMMSS>_g4_instant_high_resolution_channel.jpg` in the same day folder; taking a second photo made duplicates, fixed 2026-12-12). Person at night with someone home, vehicle at night, every alarm trigger: photo via `script.beveiliging_vastleggen`. |
| `script.ochtendsamenvatting_tekst` | Builds the morning summary text (night counters, weather, rain, warning, waste; LLM via LiteLLM `conversation.greenpt_mistral_medium_3_5_128b` with a fixed-text fallback; the `input_text.jarig_vandaag` birthday goes into the model's data and is only appended when the name is missing from the text) and returns `{tekst}` via `stop` + `response_variable`. |
| `automation.ochtendsamenvatting_woonkamer` | First living-room motion 06:00–10:00 with someone home, once a day: tablet TTS of the script's text. |
| `automation.ochtendsamenvatting_telefoon_maurice` | Every day at 06:30, regardless of presence: the script's text to `notify.mobile_app_fp5` (Maurice only), tap → timeline. Its night counters cover 22:00–06:30. |
| dashboard `dashboard-beveiliging` | Admin only. View `overzicht`: alarm panel, presence, babysitter switch, trusted devices, cameras, motion, settings, and all UniFi Wi-Fi trackers for marking `vertrouwd`. View `tijdlijn`: photo gallery card (tap → full screen, zoomable), per-day media-browser links, logbook of `camera.beveiliging_laatste_foto` for 72 h, link to the media browser, night counters. |

## Pitfalls

- Sonoff SNZB-03P raw motion entities latch `on`; use the `…_bezetting`
  occupancy entities (see `zha-device-notes`).
- A freshly created scene (`scene.create`) has state `unknown`, so do not gate
  its restore on its state.
- HA has no link to an alarm centre; the TTS text must not promise that
  emergency services are called.
- UniFi only creates trackers for clients listed in the integration's
  "client_source" option; it was emptied (= all clients) so Wi-Fi devices can be
  marked trusted.
- Notification images: attach a file snapshot (`/media/local/...`), never
  `/api/camera_proxy/...` — the phone fetches the proxy when it renders the
  notification, often minutes later or from cache, so the person is gone.
- Logbook entries are plain text: a link in `logbook.log`'s message is not
  clickable in the event details. The Tijdlijn view therefore links to the
  media-browser folder per day (markdown card, built from `now()`); a single
  file cannot be deep-linked, and `/media/local/...` URLs need a signed path.
  The media browser shows no thumbnails for these JPEGs, so since 2026-12-03 the
  Tijdlijn view's first card is `custom:camera-gallery-card` (Marketplace,
  TheScubaDiver/camera-gallery-card v3.4.0): `source_mode: media`,
  `media_sources: [media-source://media_source/local/snapshots]`,
  `path_datetime_format: YYYY-MM-DD/HHmmss` (day folder / time prefix of the file
  name). If items show without dates, use the card editor's "Auto-detect path
  datetime format". The Marketplace first-run warning was accepted for the
  MCP user with the owner's consent.
- Everything under `/media/snapshots/` must follow `<YYYY-MM-DD>/<HHMMSS>_<soort>.jpg`
  or the gallery card cannot date it. The person blueprint writes that layout
  since PR #77; files from before (folder `g4_instant_high_resolution_channel`,
  `test_claude.jpg`) belong in `/media/archief/`. No MCP tool can move files:
  the owner does that in the Advanced SSH / Studio Code Server app.
- The timeline dashboard is admin-only; a non-admin phone that taps a push
  gets an empty page.

## Intercom for the children (kiosk tablet)

Children (5 and 7, cannot read yet) contact Maurice and Juul from the kiosk
tablet in the living room. Everything is spoken aloud on the tablet.

| Entity | Role |
|---|---|
| dashboard `dashboard-kinderen` (view `contact`) | Not admin-only. Four big icon buttons (thuis / bellen / wanneer / hulp) → `script.intercom_kind_bericht`; the last reply in large text plus a "Nog een keer horen" button (`script.intercom_antwoord_herhalen`). No confirmation dialogs: the children cannot read them. |
| `script.intercom_kind_bericht` | Field `soort`. Speaks a confirmation on `media_player.kiosk_woonkamer_2`, writes a timeline line (logbook on `camera.beveiliging_laatste_foto`), pushes to both phones with tag `intercom_<soort>` (repeat presses replace the notification) and actions. `hulp` is critical (Android `channel: alarm_stream`, iOS `push.sound.critical`). |
| `automation.intercom_antwoord_naar_de_tablet` | `mobile_app_notification_action` with `INTERCOM_{KOM,BEL,TEKST}_{MAURICE,JUUL}`, or Android `REPLY` with an `intercom…` tag. Works out who and what, then calls `script.intercom_ouder_antwoord` (same tag). |
| dashboard `dashboard-ouders` ("Intercom ouders", view `intercom`) | Not admin-only. Last child message (`input_text.intercom_laatste_bericht_van_de_kinderen`) and last reply; four quick replies; a text field (`input_text.intercom_tekst_voor_de_kinderen`, phone keyboard dictation works) plus "Voorlezen op de tablet"; a 24 h logbook of `camera.beveiliging_laatste_foto`. |
| `script.intercom_ouder_antwoord` | Fields `antwoord` (empty = take and clear the text field), `wie` (empty = person whose `user_id` is `context.user_id`), `tag`. Stores "<naam> zegt: …" in `input_text.intercom_antwoord`, wakes the tablet, shows the kids view, speaks it (Fenna), logs it, tells the other parent. Used by the dashboard and by the reply automation. |
| Kids "Praat met papa en mama" button | `tap_action: assist` with pipeline "Intercom kinderen" (`01mavsk81thg60tqvqw1xmtmwr`, Cloud STT/TTS Fenna, `prefer_local_intents: false` so "doe het licht uit" is not executed locally) → agent `conversation.intercom_kinderen` (LiteLLM subentry `01MAVSJS8RR55PPYVNZAR0FBJD`, Assist API, prompt: only pass messages on, never control devices) → `script.intercom_spraakbericht` (exposed to Assist) → `script.intercom_kind_bericht` with `soort: spraak`, `bericht`. |
| `automation.intercom_kinderscherm_als_ouders_weg_zijn` | Both persons `not_home` 5 min → kiosk default dashboard becomes `dashboard-kinderen/contact` (old value saved in `input_text.kiosk_vorig_standaarddashboard`); first one home → restore it and clear the reply. |

Pitfalls:
- The kiosk app's camera (`switch.kiosk_woonkamer_camera_enabled`) is off and
  returned HTTP 500 even when switched on (2026-12-02), so intercom messages
  carry no photo. The wrong-code snapshot in `script.beveiliging_uitschakelen`
  uses the same camera and is affected too.
- The kiosk app (ESPHome-style "kiosk_satellite") has its own
  `esphome.kiosk_woonkamer_intercom_call/answer/hangup` services and
  `switch.kiosk_woonkamer_intercom_enabled`: a starting point for a real
  voice intercom later, not used yet. Step 2 was built as turn-based
  messages with speech-to-text instead (2026-12-27).
- The kids' agent has the Assist API, so it *could* control exposed devices;
  only its prompt and `prefer_local_intents: false` prevent that.
- Whether the kiosk app's WebView grants the microphone to the Assist dialog
  was not tested yet.
- A half-updated ha_mcp_tools component (`ImportError: async_frontend_build`
  in the log) made every dashboard save fail with "Unknown error"; an HA
  restart fixed it.
- New dashboards show up in `select.kiosk_woonkamer_dashboard_view` /
  `…_default_dashboard` options right away.
- `script.beveiliging_vastleggen` returns `{bestand, afbeelding}`; call it with
  `response_variable` to reuse the photo.

## Dashboard explanations

Since 2026-12-05 both dashboards explain themselves in Dutch: a view `header`
markdown card says who the view is for and what it is for; each section has a
`text_only` markdown card right under its heading listing every tile with
"(tik om te wisselen)" or "(alleen kijken)" and what its states mean. The
Alarm section warns (template) when `input_text.alarm_code` is empty or
`automation.beveiliging_aan_als_niemand_thuis_is` is off. The kids dashboard
keeps its explanation in a "Uitleg voor ouders" section at the bottom, since
the children cannot read. Keep these texts in sync when behaviour changes.

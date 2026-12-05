# Clavio privacy

Clavio needs to be **activated** once per computer (free), and checks the licence online automatically about every
2 days (at least every 3 days) - see *Activation* below. Apart from that, **nothing is sent anywhere unless you agree
to it**, with two separate switches in *Settings > Account and privacy*. Both are **off** until you tick them:

- **Send crash reports** - errors, whether runs end in a crash, and how long a few steps take (Sentry)
- **Send anonymous usage statistics** - counts of screens and features used and how smoothly the app runs (Aptabase)

Turning a switch off stops sending **at once**: events that were waiting are discarded and the crash-report
channel refuses everything from that moment. Setting the environment variable `CLAVIO_NO_TELEMETRY=1` switches
both off for good, whatever the settings say. If a build has no reporting service configured, nothing is sent
whatever you choose.

The lists below are the app's own allowlists (`pianoapp/telemetry_allow.py`): the app refuses to send any other
event name, property or value, and *Settings > Account and privacy > What is sent?* shows the same lists, generated
from that file. *Send a test report* next to each switch sends one test event and shows exactly what was handed
over for sending.

## Who receives the data

| Data | Processor | Where it is stored | Kept for |
|---|---|---|---|
| Crash reports, release health, performance timings | Sentry - Functional Software, Inc. (USA) | European Union (Frankfurt, Germany) | the retention of our Sentry plan: at most 90 days |
| Usage statistics | Aptabase - Technov Solutions SRL (Bucharest, Romania) | European Union (Germany) | up to 5 years (Aptabase's policy); they contain no personal data |
| Activation | the Clavio activation service (Cloudflare Workers) | see *Activation* | while the licence is in use |

Purposes: finding and fixing errors (crash reports), seeing which features are used and how fast the app runs
on real computers so that work goes where it helps (usage statistics and timings). The legal basis is your
consent, which you can withdraw at any time in the app.

## Anonymous usage statistics (if you agree)

Sent to Aptabase, a privacy-friendly analytics service: no cookies, no device identifiers, no user profiles.
Numbers are never sent raw, only as a step ("bucket"), for example `1-2s`.

| Event | What it contains (exact values) |
|---|---|
| `app_started` | `ui`: web; `start` (how long the start took): <1s, 1-2s, 2-4s, 4-8s, 8-16s, 16s+; `theme`: light / dark; `build`: source / packaged; `channel` (how Clavio was installed): source, windows_installer, windows_portable, microsoft_store, macos_dmg, mac_app_store, linux_appimage, linux_deb, linux_tarball, flatpak, snap, unknown |
| `screen_view` | `screen`: home, library, learn (and its path, reading, sight, test, ear, scales, rhythm screens), play (and recordings, tools), practice, devices, welcome, find, settings, other - the screen's name only |
| `feature_used` | `name`: one of the app's feature names (for example `loop`, `hands`, `follow_playback`, `activity_bar`, `volume`, `band`, `recording`, `layers_split`, `rhythm_drill`, `sight_test`, `note_reading`, `ear_training`, `scales`, `learning_path`, `key_lights`, `suggestion_applied`, `tour_finished`, `tour_skipped`), at most once per run each; the full list is in the app. Only the name: never a volume level, a take, a chord, a key or what the activity bar showed |
| `piece_opened` | `type`: midi, musicxml, mscz, other; `parts`: 1, 2, 3-4, 5+ |
| `practice_perf` | `fps`: <20, 20-29, 30-44, 45-54, 55+; `work_p95` (Clavio's own drawing time per frame): <2ms, 2-4ms, 4-8ms, 8-16ms, 16ms+; `renderer`: webgl, canvas, none - at most every two minutes |
| `session_ended` | `ui`: web; `length`: <1m, 1-5m, 5-15m, 15-30m, 30-60m, 1-2h, 2h+ |
| `app_error` | `category`: python, thread, bridge, interface; `kind`: the error's class name (built-in error types only, else `other`) |
| `test_report` | `test`: yes - only when you press *Send a test usage event* |

Every event also carries the time, the app version, the name and version of your operating system, the
language of the app (en / ru) and a random session number made at each start (not saved; it cannot identify
you or your computer). At most 30 events a minute and 400 per run, sent in batches. Aptabase works out the
country from the connection and does not store the IP address (its policy).

## Crash reports (if you agree)

Sent to Sentry when something goes wrong, in the engine or in the interface window:

- the error type and its message, with folders, file names, piece names, user and computer names, e-mail and
  IP addresses and quoted text replaced by placeholders such as `<home>`, `<path>`, `<piece>`, `<user>`;
- the place in Clavio's own code where it happened (file inside the app, line, function) - no variable values,
  no source lines;
- up to 50 of Clavio's own log lines before the error (INFO and above): only the fixed text of each line, never
  the values in it (file, piece or device names);
- the app version, installed or from source and how it was installed (the `channel` above), the name and version
  of the operating system;
- release health: one record per run saying whether it ended normally or in a crash (no identifier of you);
- performance timings for about 1 run in 10 (`CLAVIO_SENTRY_TRACES_RATE` changes the share): start-up
  (`app.startup`), opening a piece with the conversion and engraving times (`piece.load`), loading the sound
  library (`sounds.load`), the update check (`update.check`). Only the durations, the result, the file type and
  the number of parts.

The same error is sent once per ten minutes, at most 20 crash reports (and 10 interface errors) per run.
**Attachment-free**: no screenshots, recordings, log files, settings files, profiles or replays are ever sent.

## Local diagnostics (no consent needed, never sent)

- A **performance log** on your computer, `performance.log` in Clavio's log folder (Windows `%LOCALAPPDATA%\Clavio\logs`, macOS `~/Library/Logs/Clavio`, Linux `~/.local/state/clavio/logs`; next to the data when you use your own data folder; at most about 1 MB,
  older parts are deleted), with the same measurements as above.
- **Copy diagnostics** in *Settings > About* copies a short report - version, system, sound and MIDI state,
  recent measurements and errors, how Clavio was installed - with the same placeholders instead of personal data. Nothing is sent: you can
  read it and, if you want, paste it into an e-mail to support.

- **Send feedback** (*Settings > About*, the *More* menu, the Help menu) opens your own e-mail program with a message
  to support@kaidadrg.xyz that you can read and edit; the diagnostics report is added only if you tick it. Clavio
  sends nothing itself, and nothing goes to the crash-report or statistics services.

## Activation (required)

The app does not run without a licence for the computer it is installed on. To get one (and to check it in,
automatically, about every 2 days and at least every 3 days) it sends the Clavio activation service:

- an anonymous code of the computer: a one-way SHA-256 hash of the operating system's installation id
  (Windows: MachineGuid; macOS: the platform UUID; Linux: machine-id) - the id itself never leaves the
  computer and cannot be worked out from the hash;
- the app version and the name of the operating system (e.g. "Windows 11");
- a random installation number made when Clavio was first started.

The service stores those, the licence number it issues and the dates of the first and last activation. It
does not store your IP address (to stop abuse it counts requests per hour under a salted hash of the IP,
which is deleted after two hours), and it never receives your name, e-mail, files or playing. The licence
itself is kept on your computer and works offline for up to 3 days after the last successful check-in; after
that Clavio asks you to connect to the internet (nothing on your computer is changed or deleted).

## What is never sent

- your pieces, recordings or the notes you play; MIDI or audio data
- file names, folder names, piece titles, your user name or your computer's name
- keyboard input, free text you type, MIDI device names or the values of your settings
- personal data of any kind: no name, e-mail address, licence key or account; no IP address is stored with the data
- attachments of any kind

## Your choices and rights

- *Settings > Account and privacy* turns each kind off immediately; events that were waiting are discarded.
- Because the statistics and reports contain no identifier of you, we cannot find "your" data in them; to ask a
  question or to have crash reports deleted, write to support@kaidadrg.xyz (tell us roughly when it happened).

Personal data is handled in line with the UAE Federal Decree-Law No. 45 of 2021 on the Protection of Personal Data.
Contact: support@kaidadrg.xyz

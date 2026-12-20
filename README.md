# Velunori Clock

> The time, a month calendar and your daily agenda in one panel.

![Calendar panel with today selected](docs/preview.png)

## Features

- Local time in the bar with an optional date.
- A month calendar with colored event markers and a selected-day agenda: browse with the chevrons or Left/Right, pick a day, return with Today or Home. Escape or a click outside closes it.
- Weekday and month names follow the system locale, as does the first day of the week unless you set it.
- Uses the accent and animation setting from Velunori Appearance, including its live preview.

- Create, edit and delete timed or all-day events in local calendars; filter the agenda by calendar.
- Connect Google through browser sign-in or iCloud with an app-specific password for bidirectional event synchronization. Google sign-in requires a release configured with Velunori's OAuth registration. Existing recurring events are expanded into occurrences; editing or deleting one affects that occurrence.
- Sync when opening a new month and every ten minutes while the panel is open, or use Sync manually. Cached events remain available offline; remote conflict checks prevent overwriting changed events.
- Calendar management, account connection and event editing stay inside the panel. The popup fits the monitor and scrolls when necessary; the calendar list, local-calendar creation and account connection have separate views with accessible footer actions.

Google and iCloud sign-in and bidirectional create/edit/delete have been exercised against real accounts through the installed backend. Timed/all-day events, ETag conflicts and preservation of unrelated remote properties passed. Scope and remaining live checks are recorded in [docs/live-calendar-validation.md](docs/live-calendar-validation.md); automated provider tests still use mocks and fixtures. Setup instructions and current limits are in [docs/calendar-sync.md](docs/calendar-sync.md).

## Requirements

[Velunori Library](https://github.com/Velunori/lib) API 1 (version 1.x), installed in the real sibling `lib/` directory. Works with the stock Omarchy bar; Floating Bars is optional. Developed against **Omarchy 4.0.6-1**.

## Install

Install the shared library first, then run from this repository directory:

```bash
bash scripts/install-local.sh
omarchy restart shell
```

The installer checks the library, backs up `shell.json`, links this checkout to `~/.config/omarchy/plugins/velunori.clock` and puts the clock where `omarchy.clock` was. Other widgets stay in place.

Return to the built-in clock:

```bash
omarchy plugin enable omarchy.clock --section center --before velunori.clock
omarchy plugin disable velunori.clock
```

### Update

For copies installed with the Velunori suite installer, run this from an unlocked desktop terminal, without `sudo`:

```bash
curl -fsSL https://velunori.github.io/install.sh | bash -s -- update --components clock
```

The latest installer asks for confirmation, keeps your settings, calendars and connected accounts, backs up the previous plugin files and restarts the shell. Add `--dry-run` to check without applying changes. Existing cloud libraries are retained; if the updater requests new dependencies, repeat with `--cloud`. Use the same `--prefix` if you chose a custom receipt directory.

YAPM/Omarchy's Git updater cannot update these copied files. For a source checkout linked by `scripts/install-local.sh`, update this checkout and its compatible sibling library instead, then run `omarchy restart shell`. The suite updater refuses development links and unrelated installations.

## Configuration

Settings sit on the widget's entry in `bar.layout`:

```json
{
  "id": "velunori.clock",
  "timeFormat": "HH:mm",
  "dateFormat": "ddd, d MMM",
  "showDate": true,
  "weekStartDay": 1
}
```

`weekStartDay` is 0 or 7 for Sunday, 1 for Monday, up to 6 for Saturday; leave it out to follow the locale. Formats are Qt date/time strings; adding seconds to `timeFormat` makes the clock tick every second.

## Development

```bash
bash scripts/check.sh
VELUNORI_TEST_LAYOUT=symlink bash scripts/check.sh
```

Tests cover month grids, daylight saving changes, agenda filtering, local storage, QML-to-Python create/delete round trips, provider pagination/conflicts and iCalendar recurrence overrides. Cloud tests use fixtures, never connected accounts. Set `VELUNORI_LIB_PATH` if the library is checked out elsewhere, and `VELUNORI_TEST_STARTS=3` for repeated cold starts.

`bash scripts/check-session.sh --restart`, run from a desktop terminal, checks the real clock geometry and that the calendar opens and closes, and looks for new crash reports.

`bash scripts/setup-deps.sh` creates a private `.venv` with the libraries used by cloud synchronization. Local calendars work without these dependencies. Cloud connections require them.

## Limits

Live recurrence edits, DST edge cases, offline recovery and long-term token refresh still need verification. iCloud birthdays generated from Contacts are not included; this integration reads CalDAV calendars, not Contacts. New recurrence rules and whole-series editing are not supported; existing occurrences can be edited or removed individually. Account credentials are stored privately on disk without encryption. Popup placement, keyboard focus and scrolling need a real desktop check.

## Velunori plugins

Velunori is a set of independent plugins for the [Omarchy](https://omarchy.org) shell. Install only the ones you want; each lives in its own repository and can be removed without touching the others.

| Plugin | What it is |
| --- | --- |
| [bar](https://github.com/Velunori/bar) | The Island and Orbit bars, the appearance settings and the shared design kit |
| **clock** (this repository) | Clock in the bar with a month calendar |
| [control-center](https://github.com/velunori/control-center) | Sound, displays, network, capture and reminders in one panel |
| [notifications](https://github.com/velunori/notifications) | Notification cards and a session history |
| [menu](https://github.com/velunori/menu) | The Omarchy command menu as a two-pane panel |
| [update](https://github.com/velunori/update) | A window for `omarchy update` with release notes and live progress |
| [weather](https://github.com/velunori/weather) | Weather in the bar with a forecast panel |
| [lockscreen](https://github.com/velunori/lockscreen) | Serene lock screen using Omarchy's session lock and authentication |
| [plugins](https://github.com/Velunori/plugins) | Manage suite modules, installed plugins and the Omarchy Marketplace |

## License

MIT, see [LICENSE](LICENSE). 

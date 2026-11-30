# tempo

tempo is a lightweight command-line time tracker for developers who log or bill hours against projects.

Tempo allows you to start a timer with a project name, stop it when you are done, and ask for a report. When the appraisal season comes, tempo gives you the opportunity to walk up to your boss with your hours in hand and a hopeful look about that promotion.

Tempo is strictly built without telemetry, and we guarantee that your data always stays on your computer, in a folder called `.tempo` in your home directory. If you wish to use another folder, set `TEMPO_HOME` before your first run. If you decide to change it later, tempo will start a new empty database, and your old data stays in the old folder.

## Table of Contents

- [Install](#install)
- [Usage](#usage)
  - [CLI](#cli)
- [Things to Know](#things-to-know)
- [API](#api)
- [Maintainers](#maintainers)
- [Credits](#credits)

## Install

You need Python 3.10 or newer to use the tool. To check your version : 

    python --version
    Python 3.12.1

Then install : 

    pip install tempo-cli

The last line of the output should look similar to : 

    Successfully installed click-8.5.1 tempo-cli-0.4.1

To check if the tool has been installed correctly : 

    tempo --version
    tempo 0.4.1

## Usage

You use tempo from the terminal. Each example below shows the command first, and then followed by its output.

### CLI

Starting a timer with a project name : 

    tempo start thesis
    started thesis at 2026-03-18 09:15

Stopping it when you are done : 

    tempo stop
    stopped thesis after 1h 20m (id 3)

To see the report of your session : 

    tempo report
    2026-03-18
              time  n  share
    ------------------------
    thesis  1h 20m  1   100%
    ------------------------
    total   1h 20m  1

The `n` column represents the number of sessions, which shows today only. If you wish to see a wider view, use `-w` (this week), `-m` (this month) or `--since 7d` (the last seven days) : 

    tempo report -w
    2026-03-16 to 2026-03-22
              time  n  share
    ------------------------
    thesis  1h 20m  1    64%
    taxes      45m  1    36%
    ------------------------
    total   2h 05m  2

If you wish to list every project name you have used along with its total time, number of sessions, and latest start : 

    tempo tags
    website     2h 00m     1  last 2026-03-10 09:00
    thesis      1h 20m     1  last 2026-03-18 09:15
    taxes          45m     1  last 2026-03-16 13:00

If you see "session already running", then it means that an earlier timer was never stopped : 

    tempo start thesis
    tempo: session already running: thesis
    tempo:   it started 2026-03-20 09:15 (71h 15m ago)
    tempo:   `tempo stop` to log it, `tempo abort` to discard it

If you wish to keep its hours, stop it with the real end time : 

    tempo stop --at '5pm friday'
    stopped thesis after 7h 45m (id 4)

Or, to throw it away without logging it : 

    tempo abort
    discarded thesis (71h 15m, not logged)

After either one, you can start a new timer.

## Things to Know

- `tempo report` shows today only, but `tempo tags` covers all time.
- If `--since` cannot read a value (for example `jan4`), it reports **everything** without a warning. Use a date like `2026-01-04` or a duration like `7d`.
- `--round 15` rounds each session up to 15 minutes, not just the total.
- `tempo import` does not remove duplicates.
- Times like 10:15am and day or month names work in English only. Dates like 2026-01-04 and 24-hour times work everywhere.

## API

Most of the time, you will only need `Tempo`. `Store` and the helper functions are also available if you want more control, and everything listed here can be imported from `tempo`. Anything else is internal and may change so we advise against relying on it.

```python
import tempfile
from tempo import Tempo

with tempfile.TemporaryDirectory() as folder:
    with Tempo(home=folder) as t:
        t.start("thesis", at="2026-03-18 09:15")
        s = t.stop(at="2026-03-18 10:35")
        print(s.tag, s.duration())  # thesis 4800.0

        r = t.report(since="2026-03-18")
        print(r.total_seconds)  # 4800.0
        print(len(r.sessions))  # 1
```

### `Tempo(home=None, db=None, create=True)`

Opens your database and applies your saved settings. Use it in a `with` block, or call `close()` yourself.

- `home` : data folder (default: `TEMPO_HOME`, otherwise `~/.tempo`)
- `db` : a specific database file
- `create` : create the database if it is missing
- `home` and `db_path` properties : the folder and file in use

Tempo will raise `StorageError` if the database cannot be used (or is missing when `create=False`), and `SchemaTooOld` for databases from before tempo 0.3.

Times (`at`, `start`, `end`, `since`, `until`) can be a `datetime` or a string such as `"2026-01-04"`, `"9:15am"` or `"7d"` (seven days ago). Unreadable strings raise `TimeParseError`.

| Method | What it does | Other errors |
|---|---|---|
| `start(tag, at=None, note=None)` | Starts a timer | `SessionRunning`; `TempoError` for an empty or multi-line tag |
| `stop(at=None, note=None)` | Stops and saves it | `NoSessionRunning`; `TempoError` if end is before start; `StorageError` if the timer file is unreadable |
| `abort()` | Discards and returns it | `NoSessionRunning` |
| `current()` | Running session or `None` | |
| `add(tag, start, end, note=None)` | Saves a finished session. Does **not** check the tag or time order | `TempoError` if `start` or `end` is `None` |
| `sessions(since=None, until=None, tags=None, limit=None)` | Lists sessions, oldest first (all time) | |
| `get(session_id)` | Finds one session | `SessionNotFound` |
| `delete(*session_ids)` | Returns number deleted; ignores unknown ids | |
| `tags(since=None, until=None)` | Totals per project, busiest first (all time) | |
| `report(since=None, until=None, tags=None, group_by=None, round_to=None, rate=None, limit=None, include_running=True)` | Summarizes time (today). `round_to` is in minutes, `rate` per hour | `TempoError` for bad `group_by` or `until` before `since`; `ValueError` for negative `round_to` |
| `render(rep, fmt=None, **options)` | Formats a report as text | `TempoError` for unknown format |
| `config(key=None)` | Reads one or all settings | `TempoError` for unknown key |
| `set_config(key, value)` | Saves and returns a setting | `TempoError` for unknown key or invalid value |
| `close()` | Closes the database | |

### Custom formats

```python
from tempo import Tempo, register_formatter

def one_line(rep, **options):
    return f"{rep.title()}: {rep.total_seconds / 3600:.2f}h"

register_formatter("oneline", one_line)

with Tempo() as t:
    print(t.render(t.report(since="7d"), "oneline"))
```

Custom formats only exist in the Python program that registers them, so the `tempo` command cannot find them.

### Records

- **`Session`** : `tag`, `start`, `end` (Unix timestamps), `note`, `id`. `end` and `id` are `None` while running. Also has `running`, `started_at`, `ended_at`, `duration(now=None)` (seconds), `overlaps(other)`, `to_dict(now=None)` and `Session.from_dict(data)` (`ValueError` if invalid).
- **`TagSummary`** : `tag`, `count`, `seconds`, `first_seen`, `last_seen`, `first_seen_at`, `last_seen_at`, `to_dict()`
- **`Report`** : `rows`, `total_seconds`, `since`, `until`, `group_by`, `round_to`, `rate`, `currency`, `session_count`, `truncated`, `running`, `sessions`, `total_amount` (shown rows only), `empty`, `title()`, `to_dict()`
- **`ReportRow`** : `key`, `label`, `seconds`, `count`, `tags`, `amount`, `share(total)`, `to_dict(total=0.0)`

### Reporting functions

| Name | Notes |
|---|---|
| `report(store, since=None, until=None, tags=None, group_by="tag", round_to=0, rate=None, currency="USD", limit=None, week_start="monday", include_running=False, now=None)` | Takes a `Store` and `datetime` values; ignores saved settings. Raises `TempoError` (bad `group_by` or window), `ValueError` (negative `round_to`), `TimeParseError` (bad `week_start`) |
| `render(rep, name="table", **options)` | Returns text; `TempoError` for unknown format |
| `register_formatter(name, fn, replace=False)` | `fn(rep, **options)` returns text. Returns `fn`. `ValueError` for empty or taken name; `TypeError` if not callable |
| `unregister_formatter(name)` | Ignores unknown names |
| `get_formatter(name)` | Returns the function; `TempoError` if unknown |
| `available_formatters()` | Sorted list of names |
| `Formatter` | Type of a format function |
| `GROUP_BY_CHOICES` | `("tag", "day", "week", "month", "tag,day", "none")` |

### Storage

`Store(home=None, db=None, env=None, create=True)` is the database without default settings, which we advise using it in a `with` block. It takes `datetime` values rather than strings, and raises the same opening errors as `Tempo`. `env` replaces the environment variables used to find `TEMPO_HOME`, and its `connection` attribute is internal.

- **Same as `Tempo` :** `start`, `stop`, `abort`, `current`, `get`, `tags`, `close`
- **Open :** `open()`
- **Write :** `add(session)`, `add_many(sessions)` (`TempoError` if a session has no end), `update(session_id, tag=None, start=None, end=None, note=None)` (`SessionNotFound`, `TempoError`), `delete(session_ids)`
- **Read :** `query(since=None, until=None, tags=None, limit=None, newest_first=False)`, `iter_all(batch=500)`, `count()`, `span()` (first and last start times, or `None`), `find_overlaps(session)`
- **Settings :** `config_all()`, `config_get(key)`, `config_set(key, value)`, `config_unset(key)` (the last three raise `TempoError`)

### Time helpers

| Function | Notes |
|---|---|
| `parse_moment(text, now=None)` | Date or time to `datetime`; raises `TimeParseError` |
| `parse_since(text, now=None)` | Also accepts durations ago. **Unreadable text gives 1970-01-01** |
| `parse_duration(text)` | `"1h30m"` to seconds; raises `TimeParseError` |
| `format_duration(seconds, style="short")` | Styles: `"short"`, `"clock"`, `"decimal"`, `"long"`; `ValueError` if unknown |

## Maintainers

Special thanks to [Doruk Bilge](https://github.com/doooruk) for maintenance. For questions or feedback, email dbilge@umass.edu. Thanks for reading this README!

## Credits

Special thanks to [Tim Richards](https://github.com/timdrichards) for creating this work.

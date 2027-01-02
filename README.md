# zamaneh

<p align="center">
<img alt="zamaneh: the way you manage your time. A panda works at a laptop, with a cup of tea and a tomato-shaped timer beside it." src=".github/assets/banner.webp" width="100%">
</p>

[![release](https://img.shields.io/github/v/release/1995parham/zamaneh?style=flat-square&logo=github&color=FF6B6B)](https://github.com/1995parham/zamaneh/releases/latest)
[![ci](https://img.shields.io/github/actions/workflow/status/1995parham/zamaneh/go.yaml?branch=main&style=flat-square&logo=githubactions&logoColor=white&label=ci)](https://github.com/1995parham/zamaneh/actions/workflows/go.yaml)
[![Go version](https://img.shields.io/github/go-mod/go-version/1995parham/zamaneh?style=flat-square&logo=go&logoColor=white&color=00ADD8)](go.mod)
[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-F5A8C1?style=flat-square)](LICENSE)

Zamaneh (زمانه, "the times" in Persian) is a pomodoro timer for your terminal. Work for 25 minutes, rest for 5, and after four rounds take a longer break.

<p align="center">
<img alt="Zamaneh in a terminal: the session is called writing zamaneh README, a work interval has 12:30 left, and two of four rounds are marked." src=".github/assets/demo.svg" width="100%">
</p>

- 🍅 **It starts right away.** One command, and the clock is running. The next interval starts by itself.
- ⌨️ **One key for each thing**: pause, skip, start again, or give the session a new name.
- 📒 **It remembers your day.** Every interval goes to a plain text file that you can read or process.
- 📦 **One file.** It runs on Linux, macOS and Windows with nothing else to install.

## Quick start

**1. Install it** with Go, or take the file for your system from the [latest release](https://github.com/1995parham/zamaneh/releases/latest).

```bash
go install github.com/1995parham/zamaneh@latest
```

**2. Say what you work on.**

```bash
zamaneh --title "writing the README"
```

**3. Press `q` when you are done.** It saves the interval and says how many pomodoros you finished.

## Keys

| Key | What it does |
| --- | --- |
| <kbd>space</kbd> or <kbd>p</kbd> | pause, and go on |
| <kbd>s</kbd> | skip to the next interval |
| <kbd>r</kbd> | start this interval again |
| <kbd>t</kbd> | rename the session; <kbd>enter</kbd> saves, <kbd>esc</kbd> cancels |
| <kbd>q</kbd>, <kbd>esc</kbd> or <kbd>ctrl</kbd>+<kbd>c</kbd> | save and quit |

## Your own rhythm

```bash
zamaneh --work 50m --short-break 10m
```

| Flag | Default | What it sets |
| --- | --- | --- |
| `--title` | `-` | the name of the session |
| `--work` | `25m` | the length of a work interval |
| `--short-break` | `5m` | the length of a short break |
| `--long-break` | `15m` | the length of a long break |
| `--long-break-every` | `4` | how many work intervals come before a long break |
| `--verbose` | off | writes more to the log |
| `--version` | | prints the version |

## Where your time went

The intervals are in `zamaneh/sessions.toml`, in the data folder of your system. On Linux that is `~/.local/share`, and `XDG_DATA_HOME` names another one. Zamaneh prints the full path when it ends.

```toml
[[sessions]]
title = 'writing the README'
phase = 'work'
started_at = 2027-01-02T10:30:00+01:00
ended_at = 2027-01-02T10:55:00+01:00
duration = 1500000000000
completed = true
```

`duration` is in nanoseconds, and `completed` is `false` for an interval that you skipped or left.

## Thanks

The screen is built with [Bubble Tea](https://github.com/charmbracelet/bubbletea), [Lip Gloss](https://github.com/charmbracelet/lipgloss) and [Bubbles](https://github.com/charmbracelet/bubbles) from Charm. This is the third life of Zamaneh: it started in Go, lived in Rust for a while, and came back.

## License

[GPL-3.0](LICENSE). The illustration in the banner was made with an image model.

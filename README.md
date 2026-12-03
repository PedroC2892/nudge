# Nudge

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Rust 2024](https://img.shields.io/badge/rust-2024_edition-orange.svg?logo=rust)](https://www.rust-lang.org)
[![GUI: egui](https://img.shields.io/badge/GUI-egui-4B8BBE.svg)](https://github.com/emilk/egui)
[![Platform: Linux](https://img.shields.io/badge/platform-Linux-lightgrey.svg)](#requirements)

A desktop reminder app for Linux, written in Rust. Nudge keeps track of what
you have to do and when, and sends a desktop notification at the right time,
even when the window is closed.

<!--
## Screenshots

![Nudge main window](docs/screenshots/main.png)
-->

## Features

- **Reminders** with title, notes, date and time
- **Repeating reminders** every N minutes, hours, days, weeks, months or
  years, with an optional end date
- **Lists** to group reminders, plus smart views: All, Today, Upcoming,
  Overdue, Important and Completed
- **Search** (`Ctrl+F`) and sorting by time, title or creation date
- **Actionable notifications** with *Mark as done*, *Snooze* and *Open*
  buttons, and an optional sound
- **System tray icon** that stays available when the window is closed
- **Background service** that starts on login and needs no open window
- **iCalendar import and export** (`.ics`)
- **12-hour and 24-hour** time formats

## Requirements

- Rust stable with edition 2024 support
- A Linux desktop with a notification server (KDE Plasma, GNOME and others)
- OpenGL

## Installation

```sh
git clone https://github.com/PedroC2892/nudge.git
cd nudge
./install.sh
```

The script builds a release binary and installs it for the current user,
without root:

| Path                                          | Purpose                            |
|-----------------------------------------------|------------------------------------|
| `~/.local/bin/nudge`                          | The application                    |
| `~/.local/share/applications/nudge.desktop`   | Entry in the application menu      |
| `~/.config/autostart/nudge-service.desktop`   | Notification service on login      |

To remove Nudge, run `./uninstall.sh`. Your reminders are kept.

## How it works

The same binary runs in two modes:

- `nudge` opens the window and makes sure that the background service runs.
- `nudge --daemon` is the background service. It checks for due reminders
  every few seconds and sends the notifications. Only one instance runs per
  user.

Both processes share `~/.local/share/nudge/data.json`. Every write is a locked
read-modify-write, so a change made from a notification (done, snooze) never
overwrites a change made in the window, and the other way around.

## Development

```sh
cargo run                 # open the window
cargo run -- --daemon     # run the background service
cargo test                # run the tests
```

## License

Released under the [MIT License](LICENSE).

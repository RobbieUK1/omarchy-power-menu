# Power Menu

## ⚡ One-line install

```sh
omarchy plugin add https://github.com/RobbieUK1/omarchy-power-menu.git --enable
```

A power button in the Omarchy shell bar that opens a dropdown of session
actions, instead of making you hunt through a menu for Lock or Reboot.

## Actions

| Action              | Notes                                                     |
|---------------------|-----------------------------------------------------------|
| Lock                |                                                            |
| Suspend             | `systemctl suspend`                                        |
| Hibernate           | Only offered when the machine actually supports it        |
| Logout              | Destructive, needs a second click                         |
| Reboot              | Destructive, needs a second click                         |
| Shutdown            | Destructive, needs a second click                         |
| Reboot Timer        | Arms a scheduled reboot with a live countdown             |
| Shutdown Timer      | Arms a scheduled shutdown with a live countdown            |
| Update System       | Opens a terminal running `omarchy-update`                 |
| Restart Shell       | Restarts the status bar                                    |
| System Activity     | `bpytop` or `btop`, whichever is installed                |
| Caffeinate          | Toggle; prevents sleep and screen blanking                |
| Screen Saver        |                                                            |
| Show in Omarchy Menu| Adds this widget and its actions to the launch menu       |

Actions can be hidden and reordered from the panel's settings. Destructive ones
ask for a second click to confirm, and the confirm window is configurable
(`confirmSeconds`, default 5, clamped to 2-30).

## Appearance

The widget carries two states that are meant to be readable across the room,
and it deliberately does not shout when there is nothing wrong:

| State                          | Bar button and rows              |
|--------------------------------|----------------------------------|
| Idle                           | Theme accent, steady             |
| Caffeinate on                  | Steady brown (`#a2734b`)         |
| Reboot/Shutdown Timer armed    | Pulses accent to yellow or red   |

An armed timer flashes for as long as it is armed, not just in its final ten
minutes, and the row label, its countdown and the cancel affordance all pulse
with the bar icon. A pending timer outranks Caffeinate for the bar button's
colour, since that state is both urgent and already moving.

The Power header shows live system uptime as `Uptime`. Settings offers Compact
(`2d 3h 4m`), Clock (`2d 03:04:05`), and Total hours (`51h 04m 05s`).
The choice is saved alongside button preferences. Uptime includes suspend time
and refreshes every second while the menu is open; Compact displays minutes.
Confirmation and timer captions continue to take priority.

## Requirements

- Omarchy shell
- `systemd` with user-level transient timers, for the Reboot/Shutdown Timer rows

## Install

One command. The plugin is self-contained: the session and timer helpers run from
`bin/` inside the plugin directory, so there is nothing to copy out afterwards.

```sh
omarchy plugin add https://github.com/RobbieUK1/omarchy-power-menu.git --enable
```

`--enable` is the whole job. It enables the widget and puts it in the bar's
**right** section immediately, because `barWidget.defaultSection` in
`manifest.json` says `right`; add `--yes` to skip the placement question and
take the default. Nothing needs adding to `shell.json` by hand.

If you ever remove the widget, put it back with:

```sh
omarchy plugin enable robbie.power-menu   # goes to the right section
omarchy bar move robbie.power-menu --section center   # or somewhere else
```

## Update

```sh
omarchy plugin update robbie.power-menu --yes
```

Plugin code hot-reloads after the update. Version 1.3.1 fixes placement on
Omarchy 4.5, whose bar uses a full-screen backing window. Dropdowns use the
painted bar thickness for each display (including notch clearance), with a
fallback for older shells. Cards fit the output's logical size at fractional
scaling; long action, settings and timer lists remain scrollable. Centered
menus keep their existing palette, padding and screen-centered placement.

## How it works

The widget is the source of truth for which actions exist. It exposes them over
`omarchy-shell robbie.power-menu menuItems`, and `add-to-omarchy-menu` reads
that answer to keep `~/.config/omarchy/extensions/omarchy-menu.jsonc` in sync.

That script is deliberately conservative:

- It only ever adds rows the **default** menu does not already define, so
  `system.lock`, `system.suspend` and friends are never rewritten.
- It only ever removes rows **it** added (tracked by key), so hand-written menu
  entries survive.
- Stale pruning only runs when the live widget answered over IPC, so a brief
  IPC hiccup can never delete your menu.
- If the IPC call fails it falls back to a static palette, so the script still
  works standalone.

```sh
./add-to-omarchy-menu          # ensure present (default)
./add-to-omarchy-menu remove   # undo
./add-to-omarchy-menu status   # prints 1 if present, 0 if not
```

Both timer actions schedule the bundled `bin/session-action` helper on transient
user timers with stable unit names, so an armed timer survives a
shell restart and can be cancelled from any later session. They can also be run
by hand:

```sh
./bin/reboot-timer status
./bin/reboot-timer arm 900      # reboot in 15 minutes
./bin/reboot-timer cancel
```

`CenterableKeyboardPanel.qml` is a variant of the stock panel that can be
centred on screen, used where a bottom-anchored dropdown would sit awkwardly.

## Scripting and keybindings

Every action is reachable over IPC, so you can bind keys or drive the widget
from scripts without going through the menu:

```sh
omarchy-shell robbie.power-menu <function> [args]
```

### Panel control

| Function | Effect |
| --- | --- |
| `open` / `show` | Open the dropdown under the bar button |
| `close` / `hide` | Close the dropdown |
| `toggle` | Toggle the dropdown |
| `openCenter` / `openCentered` | Open the dropdown centred on screen |
| `settings` | Toggle the settings view |

### Session actions

Each runs the underlying command immediately and closes the menu.

| Function | Runs |
| --- | --- |
| `lock` | `omarchy-system-lock` |
| `suspend` | `systemctl suspend` |
| `hibernate` | `systemctl hibernate` |
| `logout` | `omarchy-system logout` (legacy fallback on older Omarchy) |
| `reboot` | `omarchy-system reboot` (legacy fallback on older Omarchy) |
| `shutdown` | `omarchy-system shutdown` (legacy fallback on older Omarchy) |
| `caffeinate` | `omarchy-toggle-idle toggle` |
| `screensaver` | `omarchy-launch-screensaver` |
| `btop` | `bpytop` or `btop`, focused or raised |

All three session actions use `bin/session-action`, which prefers Omarchy 4.5’s
`omarchy-system <action>` and falls back to `omarchy-system-<action>` only when
the unified command is absent. A failed unified command is never retried through
the legacy command. Launch-menu entries use the same helper; rerun
`./add-to-omarchy-menu add` to migrate existing extension entries. Only exact
legacy action strings are migrated; custom actions and default menu rows are
preserved. Timers resolve the
command when they fire, using the PATH captured when armed, so an Omarchy upgrade
after arming does not leave them calling a removed command. If neither command
is installed, the helper reports an error and sends a notification when available.

### Timers

`…Timer` opens the centred arming screen. `…TimerArm <seconds>` arms the timer
without any UI, and `…TimerCancel` clears an armed timer.

| Function | Effect |
| --- | --- |
| `rebootTimer` / `openRebootTimer` | Open the reboot arming screen |
| `shutdownTimer` / `openShutdownTimer` | Open the shutdown arming screen |
| `rebootTimerArm <seconds>` | Arm a reboot, e.g. `rebootTimerArm 900` |
| `shutdownTimerArm <seconds>` | Arm a shutdown |
| `rebootTimerCancel` | Cancel an armed reboot |
| `shutdownTimerCancel` | Cancel an armed shutdown |

### Introspection

| Function | Returns |
| --- | --- |
| `menuItems` | JSON array of the live menu rows, including label, icon, hint and command |

### Example keybindings

```conf
bind = SUPER CTRL, P, exec, omarchy-shell robbie.power-menu toggle
bind = SUPER CTRL, L, exec, omarchy-shell robbie.power-menu lock
bind = SUPER CTRL SHIFT, S, exec, omarchy-shell robbie.power-menu rebootTimerArm 900
```

## Verification

Run `python3 -m unittest discover -s tests -v`. Tests use fake Omarchy and systemd
commands; they do not log out, reboot, shut down, or create real timers.
Node.js is required for the QML JavaScript tests. The geometry regression
matrix covers all four bar edges, centered modes, old/new bar APIs, small and
portrait outputs, and multiple logical sizes and UI scales.

For a desktop smoke test, open the bar dropdown, `openCenter`, settings and
both timer views on each output. Resize/change scale and verify the card stays
inside the display, long lists scroll with mouse and keyboard, Escape/outside
click dismiss, and another bar icon still opens its panel. No power action or
timer needs to be armed for this check.

## License

MIT

See [CHANGELOG.md](CHANGELOG.md) for release notes.

# Architecture

```
agent/     C++17, Qt Core and DBus. Owns every device. No windows.
ui/        Electron, vanilla HTML/CSS/JS. Owns no hardware.
packaging/ deb build, desktop entry, AppStream metadata, icons.
docs/      TOUCH.md, PROTOCOL.md.
```

One process owns the panel and everything else asks it to act. That is not
decoration: it keeps agent bugs and interface bugs separable, and it is how
most of this was tested before any interface existed.

## The socket

Newline delimited JSON over `$XDG_RUNTIME_DIR/edgeline.sock`, which means the
whole agent can be driven from a shell:

```sh
printf '{"id":1,"method":"ddc.set","params":{"code":16,"value":40}}\n' \
  | socat - UNIX-CONNECT:$XDG_RUNTIME_DIR/edgeline.sock
```

Requests carry an `id`, replies carry the same `id`, and unsolicited events
(`sensors`, `ddc`, `touch.point`, `device`, `update`) arrive with no `id` at
all. The client keeps an id-keyed pending map with a timeout and reconnects on
its own.

A `QLockFile` beside the socket keeps a second agent from starting, after a
race where an error and a close both triggered a restart and two agents fought
over the panel.

## The methods

| Area | Methods |
| --- | --- |
| Picture | `ddc.get`, `ddc.set`, `ddc.state`, `ddc.restoreDefaults` |
| Touch | `touch.state`, `touch.setMode`, `touch.calibrate`, `touch.setMatrix`, `touch.config`, `touch.setConfig`, `touch.probe`, `touch.stream`, `touch.applyOutputMapping` |
| Sensors | `sensors.stream`, `sensors.gpus`, `sensors.selectGpus`, `sensors.interfaces`, `sensors.selectInterface` |
| Profiles and rules | `profiles.list`, `profiles.save`, `profiles.apply`, `profiles.rename`, `profiles.delete`, `profiles.get`, `rules.get`, `rules.set` |
| Media and notifications | `media.control`, `notifications.clear` |
| Colour | `color.state`, `color.setProfile` |
| System | `state.all`, `system.info`, `device.state`, `settings.set`, `updates.check`, `updates.settings`, `agent.quit` |

## The interface

Electron with `contextIsolation`, no Node integration and the sandbox on. The
renderer reaches exactly one bridge object: a generic `call(method, params)`
plus a short list of named privileged operations (window chrome, the panel
window, autostart, the device label). Adding an agent method needs no change on
that side.

The content security policy allows no remote origins at all. Fonts and icons
are bundled, so the application renders identically offline and on a machine
with none of them installed.

## Windows on the panel

Three, all Electron: the **dashboard** (frameless, always on top), the
**calibration** overlay (fullscreen, five targets) and the **ripple** overlay
(transparent and click-through, fed by the agent's touch stream).

Panel geometry has one trap worth knowing: Electron trims a window that exactly
matches the monitor size, which left a one pixel strip of desktop showing along
two edges. The window therefore asks for one pixel more, but only on sides with
no neighbouring monitor, and the contents scale to fit.

## Sensors

`/proc/stat`, `/proc/meminfo`, `/proc/net/dev`, `/proc/diskstats`, hwmon,
powercap, `nvidia-smi` and `amdgpu` sysfs, plus QtDBus for MPRIS and libdbus
`BecomeMonitor` for notifications.

The notification monitor has two non-obvious requirements, each of which cost a
day: the filter must return `HANDLED`, because returning `NOT_YET_HANDLED`
makes libdbus reply on a connection that is forbidden to send and the bus drops
the monitor; and it must filter on the destination being the notification
daemon, because GNOME Shell re-issues every notification to itself and each one
would otherwise appear twice.

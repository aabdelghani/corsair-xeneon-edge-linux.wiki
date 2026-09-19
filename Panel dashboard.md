# Panel dashboard

A frameless always-on-top window that fills the strip at its native 2560x720
and draws a twelve by three grid of tiles. Turn it on from the Dashboard page
in the application, or from the tray.

## The tiles

| Tile | What it reads |
| --- | --- |
| **Clock** | local time, seconds, date, uptime |
| **CPU** | load with a rolling sparkline, temperature, cores and threads |
| **GPU** | utilisation and temperature per card, with a sparkline each |
| **Memory** | used of total, with a bar |
| **Disk I/O** | whole-device throughput, and how full the root filesystem is |
| **Network** | one interface, in bits, both directions |
| **Now playing** | any MPRIS player, with previous, play and pause, and next |
| **Notifications** | desktop notifications as they arrive |
| **Power draw** | package power from powercap, or the GPU's own measured draw |

Choose which tiles appear on the Dashboard page. Where this machine has no
source for a figure, the tile says so rather than showing a plausible number.

## Two pages

**System** gives every tile a place. **Media** gives now playing and
notifications the room to breathe. Pick the page on the Dashboard page; the
panel itself carries no switcher, because a switcher is a thing to touch by
accident.

## The GPU picker

The GPU tile reads NVIDIA cards through `nvidia-smi` and AMD cards straight
from the `amdgpu` driver's sysfs files, so an AMD machine needs nothing
installed. Both vendors are read on every poll rather than one being a fallback
for the other, so a machine with a discrete card and an integrated one sees
both.

On a machine with more than one GPU the Dashboard page offers the choice: one
card, the other, or both side by side. Left alone it shows the card with the
most VRAM. `edgeline gpus` lists what was found from a terminal.

## The network picker

The tile reads one interface, never a sum: adding bridges and container
interfaces together would show a machine doing twice the network it is doing.

Left alone it takes the busiest physical interface whose link is up. The
Dashboard page lists every interface with its link state, whether it is
wireless, and its lifetime traffic, and pins one. Bridges, containers and
tunnels are folded behind a link but can be chosen, for a machine that routes
everything through a tunnel.

Rates under a megabit per second are shown in kilobits rather than rounded to
zero, and every figure on the panel sits in a fixed width box so units and
sublines do not shift sideways as values change.

## Now playing and notifications

Now playing comes from any MPRIS player on the session bus, including the
transport buttons.

Notifications come from a D-Bus monitor rather than a subscription, because a
notification is a method call addressed to the notification daemon, not a
signal, so subscribing cannot see one. That connection is monitor only: once
the bus grants it, it is forbidden from sending anything at all, so the agent
can watch notifications and nothing else.

## Themes

Five, remembered between runs: Night, Daylight, Porcelain, Sage, and User,
whose background, cards and text you set yourself by colour picker or hex. See
[[Themes]].

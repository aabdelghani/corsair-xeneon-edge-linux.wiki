# Picture control

Brightness, contrast, sharpness, colour presets, per channel RGB gain, input
source, panel blanking, and the panel's own restore-defaults commands. All of
it over DDC/CI through `ddcutil`, which means no kernel module and no root.

## Every control is built from what the panel reports

Not from a fixed list. That matters more than it sounds: on this hardware the
design mock-up and the panel disagreed three times, and the panel won each
time.

| Control | Assumed | This panel actually reports |
| --- | --- | --- |
| Sharpness | 0 to 10 | maximum of 4 |
| Colour presets | four | seven, and gain unlocks on "User 1" |
| Input source | USB-C and HDMI | seven sources, none of them USB-C |

The input list is shown as reported, with a note that the scaler advertises a
generic list and that picking a socket the panel does not have will blank it
until you switch back.

RGB gain follows the panel too. It is editable only under the preset that
accepts it, because every other preset drives the channels itself and a write
would be silently ignored.

## Finding the panel

By the monitor's model string, never by bus number. The I2C bus index moves
between reboots on this hardware: it has been `i2c-12`, `i2c-13` and others on
the same machine. The Settings page shows which bus was matched.

## The DDC log

The Picture page carries a live log of the DDC traffic, so a control that does
nothing can be told apart from a control that was never sent. Failures and
unparsed replies are highlighted.

## Writes are queued and coalesced

One `ddcutil` at a time, and repeated writes to the same VCP code during a
slider drag collapse into one write on release. Dragging brightness does not
queue forty writes for the panel to work through afterwards.

## Verified VCP codes

`10` brightness, `12` contrast, `14` preset, `16`/`18`/`1A` RGB gain,
`87` sharpness, `60` input source, `D6` power, `04`/`05`/`08` restore defaults,
`AC`/`AE` H and V frequency (read only), `CA`/`CC` OSD control.

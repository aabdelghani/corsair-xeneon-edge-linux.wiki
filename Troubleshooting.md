# Troubleshooting

## Picture controls are greyed out, or DDC fails

Two prerequisites, and neither is automatic:

```sh
sudo usermod -aG i2c "$USER"     # then log out and back in
ddcutil detect                   # should list the Xeneon Edge
```

The Settings page shows the `ddcutil` path it found and the I2C bus it matched.
If the bus says "not found", `ddcutil detect` from a terminal will usually say
why in one line.

## The dashboard lost my GPU, or a tile shows old information

Almost always a stale agent: an older `edgeline-agent` left running from before
an upgrade, still holding the socket, serving a newer interface.

Quit EdgeLine from the tray and start it again. Since 0.6.2 the interface
checks the agent's version when it connects and replaces a mismatched one
itself, and Settings shows `interface x.y.z · agent x.y.z` side by side, in
amber when they differ.

## The network tile reads 0

Fixed on master, unreleased at the time of writing. Two causes were behind it:
rates were rounded to whole megabits, so ordinary browsing (tens of kilobits)
read as zero; and the interface was chosen by lifetime bytes, so a wired port
that had been busy earlier and was since unplugged could win and then read zero
forever.

Small rates now show in kilobits, automatic prefers an interface whose link is
up, and the Dashboard page lets you pin the interface yourself.

## The panel window does not appear, or appears on the wrong monitor

EdgeLine finds the Edge by resolution, never by connector name, because the
connector index changes across reboots on this hardware.

An exact 2560x720 display is taken first. Under XWayland, with a fractionally
scaled monitor elsewhere in the session, the Edge is reported slightly off that
size (2555x719 at 145 percent, for instance), so a 32:9 display is accepted as
a fallback, but never the primary display and never anything wider than 4000,
because a 49 inch 5120x1440 monitor is 32:9 as well.

One layout resolution alone cannot resolve: a 3840x1080 monitor set as a
secondary display, with no Edge attached, will be taken for the Edge. If that is
your desk, keep the dashboard switched off.

## Touch does nothing, or the cursor jumps to the panel

Check the mode: `edgeline touch mode`. "Main cursor" moving your pointer to the
panel is the mode working as designed; "Ripple only" is what most people want.

On Wayland none of the touch modes work at all. The whole touch stack is
`xinput` and XInput2. Picture control still works anywhere `ddcutil` does.

## Notifications never appear on the panel

The agent has to be granted monitor status on the session bus. If the bus
refuses, the tile says "not watching" with the reason rather than sitting
empty. A session with no D-Bus session bus at all, which happens in some
minimal window manager setups, cannot feed that tile or Now playing.

## Power draw says the GPU only

`powercap`'s energy counters are readable by root only on many systems. Rather
than asking for root, the tile falls back to the GPU's own measured draw and
labels itself so, which is why it may read "RTX 5090 only".

## The serial number reads as zeros

It zeroes after a warm re-enumeration. A cold power cycle of the panel, power
removed and restored, brings it back.

## Still stuck

[Open an issue](https://github.com/aabdelghani/corsair-xeneon-edge-linux/issues)
with `edgeline status` and `edgeline list` output, your distribution, and
whether you are on X11 or Wayland.

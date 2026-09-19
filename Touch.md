# Touch

The Edge is two USB devices. The Bragi control channel (`1b1c:1d0d`) carries
display and device control. Touch travels on a completely separate device, a
WCH touch controller (`27c0:0859`), with nothing Corsair specific about it.

## Multi-touch works out of the box

No quirk, no udev rule, no mode switch. `hid-multitouch` binds generically. The
panel advertises 15 simultaneous contacts; 10 were measured on hardware, which
is both hands flat on the panel and as far as one person can test. Nothing
degraded on the way to 10.

```sh
edgeline touch            # what the kernel and the X server see
edgeline touch --live 15  # measure real contacts under your fingers
```

The touch controller exposes three HID interfaces and two of them produce evdev
nodes with the same name, `wch.cn TouchScreen`, which is a good way to lose an
afternoon. Only the 704 byte descriptor interface carries contacts; the other
node is absolute-pointer emulation. Full detail is in
[docs/TOUCH.md](https://github.com/aabdelghani/corsair-xeneon-edge-linux/blob/master/docs/TOUCH.md).

## The four modes

| Mode | What happens |
| --- | --- |
| **Off** | the digitizer is disabled and the panel is display only |
| **Main cursor** | the digitizer is mapped to the Edge, so your pointer jumps there on touch |
| **Own pointer** | a second X pointer serves the Edge; your main cursor never moves |
| **Ripple only** | no pointer at all, just a ripple drawn where you touch |

Ripple only is the mode the panel ships in, and the one a dashboard wants: the
strip reacts to touch without stealing the cursor from the game or editor on
your main monitor.

## Calibration

Five points, run on the panel itself, solving an affine transform.

It reports its residual error **before** writing anything, so a bad run can be
redone rather than silently becoming your new calibration. The matrix is stored
with the profile, not just in the X server, so it survives a reboot.

## Gestures and the lock zone: not yet

Swipes, taps, long press and pinch, and a band along an edge where touches are
ignored, are built and tested in the agent, but touches do not reach them on
the real panel yet. The Touch page shows them greyed out rather than pretending
they work, and the tab carries a "soon" badge.

One honest limit even when they land: the agent can only drop a touch it sees
first. That is true in Ripple mode, where the agent owns the digitizer, and
false in the pointer modes, where X has already handed the touch to a pointer
before this application sees it. The lock zone will therefore apply to Ripple
mode and be disabled with that reason elsewhere.

## Hazards worth knowing if you are porting this

* Raw touch selection must use `XIAllDevices`, not `XIAllMasterDevices`. A
  floating device, which is what Ripple mode creates, delivers nothing through
  master selection.
* Master pointers forward a copy of every raw touch with the same detail
  number. Filter on `sourceid` or every contact double counts.
* Qt 6.4 crashed on touch from a floating device and needed `QT_XCB_NO_XI2`.
  Chromium has its own XI2 handling and does not show the same fault.

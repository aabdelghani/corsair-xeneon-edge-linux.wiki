# EdgeLine

Native Linux control for the **Corsair Xeneon Edge**, the 14.5 inch 2560x720
touchscreen strip that Corsair ships with no Linux software. iCUE is Windows
only and does not run under Wine, so on Linux the panel arrives as an expensive
letterbox: no picture control, and a digitizer that maps across the whole
desktop and drags the cursor with it.

EdgeLine fixes both, then puts something worth looking at on the strip.

* **Repository:** https://github.com/aabdelghani/corsair-xeneon-edge-linux
* **Licence:** GPL-3.0. No kernel module, no root daemon.
* **Latest release:** 0.6.3, as a `.deb` and an AppImage.

## Start here

| Page | What is in it |
| --- | --- |
| [[Installation]] | The `.deb`, the AppImage, the one group you must join, building from source |
| [[Picture control]] | Brightness, contrast, presets, RGB gain, input source |
| [[Touch]] | The four touch modes, calibration, what multi-touch really does |
| [[Panel dashboard]] | Tiles, pages, themes, the GPU and network pickers |
| [[Themes]] | Six app themes that follow the distro, five panel themes |
| [[Command line]] | Driving the same agent from a terminal |
| [[Troubleshooting]] | The tile says zero, the panel is not found, DDC refuses |
| [[Architecture]] | Agent and interface, the socket, how to drive it yourself |
| [[Contributing]] | Building, the test suites, how changes get in |
| [[FAQ]] | Black or white, serial numbers, iCUE imports, Wayland |

## How it is put together, in one paragraph

One process owns the hardware. `edgeline-agent` is C++17 with Qt Core only, no
windows, and it holds the DDC queue, the touch devices, the HID channel and the
sensors. Everything else asks it over a Unix socket that speaks newline
delimited JSON. The interface is Electron with a plain HTML, CSS and JavaScript
renderer that owns no hardware at all, and the command line talks to the same
agent, so the two can never fight over the panel.

## What it does not do

Kept here rather than left to discover. Wayland is not supported for touch: the
whole touch stack is `xinput` and XInput2, though picture control works
anywhere `ddcutil` does. There is no iCUE import, because nobody has
contributed a sample export to work from. There is no Flatpak, rpm or AUR
package. Each of these is visible in the interface where it would otherwise be,
marked with the reason, rather than quietly missing.

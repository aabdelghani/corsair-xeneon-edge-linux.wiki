# Installation

## From the .deb

Download it from
[Releases](https://github.com/aabdelghani/corsair-xeneon-edge-linux/releases):

```sh
sudo apt install ./edgeline_0.6.3_amd64.deb
```

Then, once:

```sh
sudo usermod -aG i2c "$USER"
```

and log out and back in. Picture control talks to the panel over I2C, and group
membership is not something a package can grant on your behalf. The package
does install the udev rule for the HID interface, so that part is automatic.

## From the AppImage

Attached to the same release if you would rather install nothing:

```sh
chmod +x EdgeLine-0.6.3-x86_64.AppImage
./EdgeLine-0.6.3-x86_64.AppImage
```

The `i2c` group note above still applies. The AppImage carries no udev rule, so
the HID features (`edgeline probe`, firmware strings) may report no access
until you install the rule yourself.

## What gets installed

| Path | What it is |
| --- | --- |
| `/opt/edgeline/` | the Electron application, unpacked |
| `/usr/bin/edgeline` | the command line |
| `/usr/bin/edgeline-agent` | the headless agent that owns the hardware |
| `/usr/share/applications/edgeline.desktop` | the launcher entry |
| `~/.config/edgeline/` | settings and saved profiles |
| `~/.config/autostart/edgeline.desktop` | written only if you turn on "Start on login" |

## Building from source

Qt6 Core and DBus, CMake, and Node 20 or newer for the interface.

```sh
cmake -S agent -B agent/build -DCMAKE_BUILD_TYPE=Release \
      -DEDGELINE_VERSION_STRING=0.6.3
cmake --build agent/build -j"$(nproc)"
(cd agent/build && ctest)

nvm use 20
(cd ui && npm ci && npm start)

./packaging/deb/build.sh
```

Always pass `-DEDGELINE_VERSION_STRING`. It is a CMake cache variable, so an
existing build directory keeps whatever it was first configured with, and a
release once shipped binaries reporting the previous version because of it.

## Upgrading

Install the new package over the old one, then quit EdgeLine from the tray and
start it again. The interface checks the running agent's version when it
connects and replaces a mismatched one itself, but the tray quit is the
guaranteed way. Settings and profiles are kept.

## Uninstalling

```sh
sudo apt remove edgeline
rm -rf ~/.config/edgeline ~/.local/share/edgeline
rm -f ~/.config/autostart/edgeline.desktop
```

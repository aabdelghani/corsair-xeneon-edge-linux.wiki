# Contributing

Issues and pull requests are welcome, including "this does not work on my
machine" with enough detail to reproduce.

## Building and testing

```sh
cmake -S agent -B agent/build -DCMAKE_BUILD_TYPE=Release \
      -DEDGELINE_VERSION_STRING=0.0.0-dev
cmake --build agent/build -j"$(nproc)"
(cd agent/build && ctest --output-on-failure)

nvm use 20
(cd ui && npm ci && npm test && npm start)
```

The agent suites must pass in the configuration that ships, which is Release.
They use a `CHECK` macro rather than `assert` for exactly that reason: `assert`
compiles out under `NDEBUG`, and a Release run would otherwise report green
having verified nothing. Never reintroduce a bare `assert` in a test.

## House rules that are easy to trip over

* **Nothing hardcodes a bus number, a connector name or a display index.** DDC
  is found by the monitor model string, X11 outputs by resolution, the Electron
  display by size. All three move between reboots on this hardware.
* **Ranges come from the panel**, read at runtime with `getvcp`, never from a
  constant. The panel and the design disagreed three times and the panel was
  right each time.
* **What the hardware cannot do ships visibly disabled with the reason**, on
  the control itself, rather than faked or quietly missing.
* **Always pass `-DEDGELINE_VERSION_STRING`.** It is a cache variable, and a
  release has already shipped binaries reporting the wrong version because of
  it.

## Testing the interface without a panel

The application takes development switches that make it possible to work
without the hardware attached, under `Xvfb` if need be:

```
--edgeline-tab=<page>          open on a page
--edgeline-theme=<id>          start in a theme
--edgeline-height=<px>         window height, for full-page screenshots
--edgeline-panel               open the panel window itself
--edgeline-panel-page=<id>     system | media
--edgeline-panel-theme=<id>    panel theme
```

Give an offscreen run its own `XDG_RUNTIME_DIR`, its own `--user-data-dir` (the
single-instance lock blocks a second copy otherwise) and `--disable-gpu`.

## Pull requests

Branch, then open a pull request against `master`. Say what the change does and
how you checked it; a screenshot helps for anything visible. Keep the commit
message explaining why, not what: the diff already says what.

Contributions so far have been merged the same day.

# Command line

`edgeline` talks to the same agent the window does, so the two cannot fight
over the panel.

```
usage: edgeline <command> [args]

Talking to the agent (edgeline-agent must be running):
  status              panel, DDC and touch state at a glance
  get <property>      read a picture value
  set <property> <n>  write a picture value
  reset <scope>       restore panel defaults
                      factory | brightness | colour
  touch mode [<mode>] show or set the touch mode
                      off | main-cursor | own-pointer | ripple

Direct hardware inspection (no agent needed):
  list          identify the Edge and check hidraw access
  probe         read-only HID reconnaissance (sends nothing)
  touch         report the touch stack; --live measures real contacts
  gpus          every GPU found, and which one the dashboard shows
  update-check  ask GitHub whether a newer release exists

  --version   print the version and exit
  --help      print this message and exit
```

## Examples

```sh
edgeline status
edgeline set brightness 40
edgeline get contrast
edgeline reset colour
edgeline touch mode own-pointer
edgeline touch --live 15
edgeline probe
edgeline update-check          # exits 10 when an update exists
```

Values are checked against the panel's real maximum first, so `set sharpness 9`
is refused with the actual limit rather than failing somewhere inside
`ddcutil`.

The hardware inspection verbs need no agent and no panel of their own:
`edgeline gpus` answers on a machine with no Edge attached and tells you what
the dashboard tile would show and why.

`update-check` exits with status 10 when a newer release exists, which makes it
usable from a script without parsing its output.

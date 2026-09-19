# Themes

Two separate sets: the application window has its own, and the panel dashboard
has its own, because they are looked at in different light and from different
distances.

## The application: six themes that follow the machine

Ubuntu, Fedora and NixOS, each light and dark.

By default EdgeLine matches the machine it is on. The family comes from
`/etc/os-release`: Debian based systems get Ubuntu, RHEL based get Fedora, NixOS
gets NixOS, anything else gets Ubuntu. Light or dark follows the desktop live,
so switching your desktop to dark switches EdgeLine with it.

Pick a theme in Settings to override that, or choose "Match system" to hand it
back. The Settings card names what the match resolved to, so a wrong guess is
visible rather than mysterious.

## The panel: five themes

Picked on the Dashboard page and remembered.

| Theme | Ground |
| --- | --- |
| **Night** | graphite and ember, the default |
| **Daylight** | cream ground, white cards |
| **Porcelain** | deep tan |
| **Sage** | fern green |
| **User** | yours |

**User** takes a background, a card colour and a text colour, each by colour
picker or typed hex, and keeps them. The page shows the measured contrast of
the text against both the ground and the cards while you choose, so a
combination that cannot be read is visible before it reaches the panel.

Every built-in theme's text was checked against WCAG contrast ratios on both
its ground and its cards.

## Where the choice lives

Panel preferences, including the theme, the page and which tiles are on, are
kept by the main process in `panel.json` rather than in browser storage,
because two windows writing the same browser storage raced and lost the theme.

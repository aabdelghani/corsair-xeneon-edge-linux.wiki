# FAQ

**Does it need root, or a kernel module?**
Neither. Picture control goes through `ddcutil`, touch through `xinput`, and
the agent runs as your own user. The only privileged step is joining the `i2c`
group once.

**Does it work on Wayland?**
Picture control does, anywhere `ddcutil` works. Touch does not: the modes, the
transformation matrix and the raw touch reader are X11 and XInput2 throughout.

**How do I tell a black Edge from a white one in software?**
You cannot. The two models share USB ids, product strings, EDID model and
firmware string, and the serial reads as zeros after a warm replug. That is why
the Picture page carries a label field you type yourself, which then shows
beside the model name.

**Can it import my iCUE profiles?**
No. The export format is undocumented and nobody has contributed a sample to
work from. If you have one, open an issue with it and it becomes possible.

**Does multi-touch work?**
Yes, out of the box, with no quirk or udev rule. 15 contacts advertised, 10
measured. See [[Touch]].

**My dashboard shows the wrong GPU, or only one of two.**
The Dashboard page has a GPU picker: one card, the other, or both. Left alone
it shows the card with the most VRAM.

**Does it phone home?**
Once a day it asks GitHub whether a newer release exists, and shows a notice if
there is one. It downloads nothing, installs nothing and runs nothing. There is
no analytics of any kind, the check can be skipped per version or turned off in
Settings, and failures are silent unless you pressed the button yourself.

**Will there be a Flatpak, rpm or AUR package?**
Only the `.deb` and the AppImage are built today. Packaging contributions are
welcome.

**Can I put my own widgets on the panel?**
Not yet. Loading arbitrary HTML into the panel window needs a sandbox story
first, and shipping one without it would be handing every widget the same
privileges as the panel.

**Is this affiliated with Corsair?**
No. Protocol facts are re-implemented from open sources, with no code copied;
the HID work cross-references OpenRGB (GPL-2) and OpenLinkHub (GPL-3), which is
why this project is GPL-3.0.

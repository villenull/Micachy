# Micachy on CachyOS / KDE Plasma

The details behind the install steps in the [main README](../README.md):
what each script in this folder does, and the things worth knowing once it is
running. KDE theme colours for the LEDs are not here yet.

## 1. udev rule (once, needs root)

The same two lines the main README prints — the board's Aura controller and the
cooler display are root-only hidraw nodes until this lands:

```bash
printf '%s\n' \
  'SUBSYSTEM=="hidraw", ATTRS{idVendor}=="5131", ATTRS{idProduct}=="2007", TAG+="uaccess", RUN{builtin}+="uaccess", GROUP="input", MODE="0660"' \
  'SUBSYSTEM=="hidraw", ATTRS{idVendor}=="0b05", ATTRS{idProduct}=="19af", TAG+="uaccess", RUN{builtin}+="uaccess", GROUP="input", MODE="0660"' \
  | sudo tee /etc/udev/rules.d/99-micachy.rules >/dev/null
sudo udevadm control --reload-rules
sudo udevadm trigger --action=add --subsystem-match=hidraw
```

### Optional: join the `input` group

The `uaccess` tag grants the nodes to whoever holds the active login session,
and only while that session lasts. The units therefore belong to
`graphical-session.target` rather than `default.target` — with lingering on,
the latter is reached at boot, long before the grant exists — and retry
without a start limit. Even so, logind can apply the grant a moment after
the session starts, so a service may fail once with "permission denied" and
only stick when `Restart=on-failure` retries it ten seconds later, leaving a
misleading "install the udev rule" line in the journal.

The rule also sets `GROUP="input"`, which is in force from the moment the
node appears, so group membership closes the race:

```bash
sudo usermod -aG input "$USER"   # then log out and back in
```

The cost: `input` also owns `/dev/input/event*`, so every program you run can
then read raw keystrokes. If you would rather not grant that, skip this step —
the retry gets there on its own.

## 2. Configure zones

```bash
/usr/bin/python3 bin/micachy-setup
```

## 3. Daemons as user services

```bash
cachyos/install-units               # lighting starts with the session
cachyos/install-units --display     # lighting and cooler display both do
cachyos/install-units --uninstall
```

The cooler display is off after every login unless you pass `--display`; turn
it on for the session from the applet or with `micachy-ctl display on`.
Re-running the script applies the choice from the next login and does not stop
a display that is already on.

Logs: `journalctl --user -u micachy-lightd -f`.

## 4. Control

```bash
/usr/bin/python3 bin/micachy-ctl status
/usr/bin/python3 bin/micachy-ctl effect rainbow
```

Bind these to KDE global shortcuts (System Settings → Keyboard → Shortcuts →
Add New → Command) for keyboard control.

## 5. Panel applet

```bash
cachyos/install-applet              # install or upgrade
cachyos/install-applet --uninstall
```

Then right-click the panel → Add or Manage Widgets → Micachy. Clicking the
bulb opens the same controls as the Omarchy panel: link, effect, colour and
speed per zone, and the cooler display. The bulb is unlit when the lights are
off or the lighting daemon is stopped; middle-click links and unlinks.

The installer writes this checkout's path into the installed copy, so run it
again if the checkout moves. After an upgrade Plasma keeps showing the old
version until it restarts (`systemctl --user restart plasma-plasmashell`).

The applet polls rather than watches: a change made from a shortcut or a
terminal shows up within two seconds while the popup is open.

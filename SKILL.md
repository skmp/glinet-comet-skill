---
name: glinet-comet
description: Drive a GL.iNet Comet IP-KVM (GLKVM, kvmd API) by host name (e.g. server-kvm, or the machine a KVM is attached to, as listed in its hosts file) - screenshots of the remote screen, keyboard and mouse input, typing text, BIOS/boot-menu keys, ATX power, virtual media (ISO) and Wake-on-LAN. Use whenever a task needs to see or control a machine through its KVM rather than over ssh (it is off, in firmware, PXE/installer, hung, or has no network).
---

# GL.iNet Comet KVM

`scripts/kvm` (Python 3 stdlib only) talks to the Comet's HTTPS API, the PiKVM-style kvmd API
that the GLKVM firmware (4.x) serves. Run it by absolute path:

```sh
K=~/.claude/skills/glinet-comet/scripts/kvm
$K hosts                      # known names + which *_KVM_PWD variables are set
$K server-kvm status          # signal, resolution, keyboard/mouse online, ATX, virtual media
$K server-kvm snapshot ./server.jpg   # then Read the JPEG to see the screen
$K help                       # every command
```

## Hosts and passwords

- A host is a **name**. Its address is the name itself (DNS), or the second column of `hosts` in
  this directory (`name [address|-] [user|-] [ENV_VAR]`). Add a line when a new KVM's name does
  not resolve or uses another user or variable (start from `hosts.example`; `hosts` is gitignored).

## Maintaining the hosts file

`hosts` (next to this file, or `$GLINET_COMET_HOSTS`) is the user's own list of KVMs; it is
gitignored, so it never leaves their machine. Keep it current:

- **Find the KVM first.** When the user names a machine rather than a KVM ("the NAS", "the build
  box"), run `kvm hosts` and match the trailing comments. Do not guess a KVM name.
- **Create it when missing.** If `hosts` does not exist, copy `hosts.example` to `hosts` before
  adding the first line.
- **Add a line** when the user mentions a KVM that is not listed, or when a name only works with
  another address, user or variable. One line per KVM, columns aligned with the existing ones:
  `name  [address|-]  [user|-]  [ENV_VAR]  # what it is attached to, $ENV_VAR`. Use `-` to keep
  a default when a later column is needed. Only list what differs from the defaults: a name
  that resolves, with user `admin` and the default variable, needs just the name and a comment.
- **Say what the KVM controls** in the comment (machine name, model, role), so that later
  requests can be matched to it.
- **Update** an address, user or comment when you learn it changed (e.g. a new IP, the KVM was
  moved to another machine), and **remove** a line only when the user says the KVM is gone.
- **Check after editing**: `kvm hosts` must list the name, and `kvm NAME status` must reach it
  (when its password variable is set).
- **Never write a password** into `hosts` or any other file. The fourth column names an
  environment variable, not a value. If a variable is missing, ask the user to set it.
- Tell the user in one line what you added or changed.
- The password is read **only from the environment**. The variable is the name upper-cased, with
  every non-alphanumeric character turned into `_`, plus `_PWD`:
  `server-kvm` -> `$SERVER_KVM_PWD`, `lab-kvm-2` -> `$LAB_KVM_2_PWD`. The user defaults to `admin`.
- Never print, echo, log or pass the password on a command line. If the variable is missing, ask
  the user to set it (e.g. in their shell profile); do not ask them to paste it.
- The session token is cached in `~/.cache/glinet-comet/NAME.token` (mode 0600) and renewed on a
  401. `kvm NAME logout` drops it.
- A wrong password counts against the KVM's login lockout. Do not try one host's password on
  another device.

## Looking at the screen

- `snapshot FILE` writes a JPEG of the HDMI input and prints its path; Read it to see it. It exits
  with 3 when there is no HDMI signal (machine off, display asleep, or no output yet).
- `wait-signal [SECONDS]` polls until the input has a signal (after power-on or a reboot).
- For a boot sequence, loop: action, `sleep`, snapshot, read, decide. Snapshot often around
  firmware screens: their prompts last only a few seconds.

## Input

- Key names are kvmd's (web `KeyboardEvent.code` names): `KeyA`..`KeyZ`, `Digit0`..`Digit9`,
  `Enter`, `Escape`, `Backspace`, `Tab`, `Space`, `F1`..`F12`, `ArrowUp/Down/Left/Right`,
  `Delete`, `Insert`, `Home`, `End`, `PageUp`, `PageDown`, `ControlLeft`, `ShiftLeft`, `AltLeft`,
  `MetaLeft` (Windows key), `AltRight`. An invalid name fails with a ValidatorError (exit 2) and
  sends nothing.
- `key K1 K2 ...` taps keys in order; `combo ControlLeft,AltLeft,Delete` presses them together;
  `hold F12 5` holds a key (boot menus: hold or tap repeatedly while the logo shows).
- `type "text"` types through the emulated USB keyboard (`hid/print`, keymap `en-us` unless
  `$GLINET_COMET_KEYMAP` is set); use it for consoles, installers and login prompts. It cannot type
  characters the keymap lacks.
- `move X Y` and `click [left|right|middle] [X Y]` use screen pixels of the current resolution
  (they need a signal); `--raw` takes kvmd's absolute units -32768..32767. `wheel DY [DX]` scrolls.
- `status` shows `kbd=False mouse=False` while the target has not enumerated the KVM's USB HID
  (powered off, asleep, early firmware, or the USB cable is not connected); input sent then is
  lost. Check it before typing anything that matters.

## Power, media, network

- `atx` / `power on|off|off_hard|reset_hard` / `button power|power_long|reset` need the Comet's
  ATX board wired to the target; without it the state is meaningless (`power` may always read
  `on`) and the actions do nothing.
- `msd` lists the KVM's storage and the selected image; `msd-upload FILE [NAME]`,
  `msd-insert NAME [cdrom|flash]`, `msd-eject`, `msd-remove NAME` manage virtual media (an ISO
  shows up on the target as a USB CD-ROM or flash drive).
- `wol` lists Wake-on-LAN devices the KVM knows; `wol MAC` wakes one.
- `raw METHOD PATH [k=v ...]` reaches any other endpoint (e.g. `raw GET /api/streamer`).

## Care

- Status, info, snapshot, wait-signal, atx, msd and wol listing only read. Everything else acts on a
  real machine that someone may be using: keystrokes, clicks, power and reset, inserting or
  ejecting media, wake. Before acting, take a snapshot to see what the machine is doing. Unless
  the user has already authorized that kind of action on that host, ask first. Treat
  `power off_hard`, `reset_hard`, `button power_long` and media changes during an install as
  destructive.
- The KVM uses a self-signed certificate; the script does not verify it, so use it only on the
  trusted LAN.
- Screenshots may show private data: keep them in the task's working or scratch directory, and
  do not commit or upload them.

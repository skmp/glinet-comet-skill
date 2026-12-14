# glinet-comet skill

A [Claude Code](https://claude.com/claude-code) skill for driving **GL.iNet Comet** IP-KVMs
(GLKVM firmware 4.x, the PiKVM-style kvmd API) by host name: screenshots of the remote screen,
keyboard and mouse input, typing text, BIOS/boot-menu keys, ATX power, virtual media (ISO) and
Wake-on-LAN. Useful when a machine has to be seen or controlled through its KVM rather than over
ssh: it is off, in firmware, in a PXE boot or installer, hung, or has no network.

`scripts/kvm` is a single Python 3 script with no dependencies beyond the standard library, and
works on its own as a CLI too.

## Install

```sh
git clone https://github.com/skmp/glinet-comet-skill ~/.claude/skills/glinet-comet
cd ~/.claude/skills/glinet-comet
cp hosts.example hosts    # optional: only needed for names that don't resolve or non-default users
```

Set each KVM's password in your environment (e.g. your shell profile). The variable is the host
name upper-cased, non-alphanumerics turned into `_`, plus `_PWD`:

```sh
export SERVER_KVM_PWD='...'   # for host "server-kvm"
```

The password is only ever read from the environment, never printed or passed on a command line.
The user defaults to `admin`.

## Usage

Claude picks the skill up automatically when a task needs a KVM. By hand:

```sh
K=~/.claude/skills/glinet-comet/scripts/kvm
$K hosts                         # known names, and which password variables are set
$K server-kvm status             # signal, resolution, keyboard/mouse, ATX, virtual media
$K server-kvm snapshot ./s.jpg   # JPEG of the screen (exit 3 when there is no HDMI signal)
$K server-kvm key F12            # tap a key (kvmd / KeyboardEvent.code names)
$K server-kvm combo ControlLeft,AltLeft,Delete
$K server-kvm type "root"        # type through the emulated USB keyboard
$K server-kvm power on           # ATX (needs the ATX board wired to the target)
$K server-kvm msd-upload installer.iso
$K help                          # every command
```

See [SKILL.md](SKILL.md) for the full reference and the rules Claude follows.

## Environment

| Variable | Purpose |
| --- | --- |
| `NAME_PWD` | password for host `NAME` (or the variable named in `hosts`) |
| `GLINET_COMET_HOSTS` | path of the hosts file (default: `hosts` next to `SKILL.md`) |
| `GLINET_COMET_CACHE` | session-token cache directory (default `~/.cache/glinet-comet`) |
| `GLINET_COMET_KEYMAP` | keymap for `type` (default `en-us`) |

## Security notes

- The Comet uses a self-signed certificate and the script does not verify it: use it only on a
  trusted LAN.
- Session tokens are cached in `~/.cache/glinet-comet/NAME.token` with mode 0600; `kvm NAME logout`
  drops one.
- A wrong password counts against the KVM's login lockout.

# CORRAL

Limit the blast radius of agents, builds and scripts.

A program sees the host read only, your home is hidden, and it can write
only to a home of its own. With `-p`, the current directory is the project
and is writable too. There is no daemon, no image and no container, and no
root.

Linux only.

## Usage

```
corral                    # a shell in the sandbox home, as the default user
corral -p                 # the current directory is the project, writable
corral -u throwaway       # run as another sandbox user
corral -m ../core         # also mount a sibling, read only, same path inside
corral -m /data:/data:rw  # mount a chosen path, writable
corral -m ./sdk::tmp      # writable, but the writes vanish at exit
corral -p -m .::ro        # the project read only too, for an untrusted checkout
corral -e RUST_LOG=1      # set a variable inside for this run
corral -e GITHUB_TOKEN    # forward the host's value for this run
corral -n host            # share the host's network for this run
corral --vpn ~/wg.conf    # send all traffic through a WireGuard tunnel
corral -w firefox         # give the host's Wayland display to a GUI program
corral --dry-run          # print the bwrap command and exit
corral claude             # run a tool directly instead of the shell
corral list               # the sandbox homes, their size, last start and state
corral remove NAME        # delete one, after a confirmation
corral encrypt NAME       # put one under cryfs, see Encrypted homes
corral check              # report what this host is missing
corral --help
corral --version
```

Only the sandbox user's home, and the project with `-p`, keep changes after
exit.

## Install

corral needs `bubblewrap`, `passt` and `iproute2` for the default network
mode, and Python 3.11 or newer. `:tmp` mounts need `bubblewrap` 0.11.0 or
newer, encrypted homes need `cryfs`, and `--vpn` needs `wireguard-tools`.

```
sudo pacman -S bubblewrap passt          # Arch
sudo apt install bubblewrap passt        # Debian, Ubuntu
```

corral is one file that uses only the standard library. Install it with one
of:

```
install -Dm755 corral ~/.local/bin/corral
pipx install git+https://github.com/davxy/corral
makepkg -si                              # Arch, from the PKGBUILD
```

On a new machine, run `corral check` first:

```
$ corral check
bwrap                                         ok    bubblewrap 0.12.0
user namespace                                ok    bwrap can create one
kernel.apparmor_restrict_unprivileged_userns  ok    absent
kernel.unprivileged_userns_clone              ok    1
user.max_user_namespaces                      ok    2147483647
pasta                                         ok    pasta 2026_07_28.f8df3f1
wg                                            ok    wireguard-tools v1.0.20260223 - https://git.zx2c4.com/wireguard-tools/
cryfs                                         ok    CryFS Version 1.0.3
limits                                        ok    systemd can limit the memory and the processes
```

`user namespace` is the result that matters. When it fails, the sysctl lines
show the usual cause and the fix. Ubuntu 23.10 and later block user
namespaces with AppArmor. The exit status is 1 when a line says `FAIL`.

## Configuration

The config is `~/.config/corral/config.toml`, or the same path under
`$XDG_CONFIG_HOME`. The file and each key are optional.
[`config.example.toml`](config.example.toml) shows every key.

| key | meaning |
|-----|---------|
| `homes` | host directory with one `$HOME` per sandbox user, default `~/.local/share/corral/homes` |
| `default_user` | user when `-u` is not given, default `corral` |
| `project_users` | users that a [project file](#the-project-file) can select, besides `default_user` |
| `network` | `private` (default), `host` or `none`, see [Networking](#networking) |
| `mounts` | mounts for every sandbox, same syntax as `-m` |
| `env` | variables for every sandbox, same syntax as `-e` |
| `hide` | more files and directories to hide, see [Filesystem](#filesystem) |
| `shell` | interactive shell, default `$SHELL`, see [Running a command](#running-a-command) |
| `key_command` | command that prints the passphrase of an encrypted home, see [Encrypted homes](#encrypted-homes) |
| `vpn` | the same as `--vpn`, see [VPN](#vpn) |
| `wayland` | `true` does the same as `-w`, see [GUI programs](#gui-programs) |
| `background` | terminal background while the sandbox runs, as `#rrggbb`, see [Environment variables](#environment-variables) |
| `autostart` | programs that start with the interactive shell, see [Programs in the background](#programs-in-the-background) |
| `memory_limit` | most memory of a sandbox, default `80%`, see [Memory and processes](#memory-and-processes) |
| `process_limit` | most processes and threads of a sandbox, default `16384` |
| `users` | settings of one sandbox user, see [Settings per user](#settings-per-user) |

A value can contain `$(command)`, `$NAME` and `${NAME}`, so the file can name
a secret without the secret in it:

```toml
env = ["GH_TOKEN=$(pass github/token)", "DATA=$HOME/datasets"]
```

The commands run on the host with `sh` at every start, with your terminal as
stdin, so `pass` can ask for the passphrase. They start in `/`, because Python
or git would load code of a repository from the current directory. A failed
command or an unset variable stops the run. `$$` is a literal `$`.

A host path under `mounts` must be absolute or start with `~`, and `--force`
does not apply to it. Every start prints the config mounts, variables, VPN,
`-w` and `autostart` on stderr, as written, not expanded. A literal
`NAME=VALUE` shows its value:

```
$ corral
/home/you/.config/corral/config.toml: -m '~/datasets:/data:ro' -e RUST_LOG=debug
```

## Settings per user

A section `[users.NAME]` of the config, and a file
`~/.config/corral/users/NAME.toml`, apply only when the sandbox user is NAME.
They can set `network`, `vpn`, `shell`, `mounts`, `env`, `hide`, `wayland`,
`background`, `autostart`, `memory_limit` and `process_limit`. For example, a
user that downloads through a VPN:

```toml
[users.torrent]
network = "private"
vpn = "~/.config/wireguard/torrent.conf"
mounts = ["~/Downloads/torrent:~/Downloads:rw"]
```

The order is the config, the section, then the file. `mounts`, `env`, `hide`
and `autostart` add up, and a later entry for the same target or name wins. The
other keys replace the earlier value. The values expand as in the config, but
only the values of the user that starts. `list`, `remove`, `encrypt` and
`check` do not read them. Each source prints its own line:

```
$ corral -u torrent
/home/you/.config/corral/config.toml: -m '~/datasets:/data:ro' -e RUST_LOG=debug
/home/you/.config/corral/config.toml [users.torrent]: -m '~/Downloads/torrent:~/Downloads:rw' --vpn '~/.config/wireguard/torrent.conf'
```

## The project file

With `-p`, a `.corral.toml` in the project directory holds the `-n`, `-u`,
`-m` and `-e` values that the project always needs:

```toml
network = "none"
user = "myproject"
mounts = ["../core", "/data/fixtures:/data:ro"]
env = ["RUST_LOG=debug"]
```

The order is config, then the [settings of the user](#settings-per-user), then
project file, then flags. `-n` and `-u` replace the earlier value. Mounts and
variables add up, and a later entry for the same target or name wins. A mount
inside another one is always on top of it.

The file comes with a repository, so corral trusts it less than the config. It
expands nothing, `--force` does not apply to it, and corral does not look for
it in parent directories. An `env` entry needs a value: only `-e NAME` and the
config forward a host variable. A `user` other than `default_user` must be in
`project_users` of the config, because a user brings its home and the output
of its commands. The `network` cannot be more open than that of the config, in
the order `host`, `private`, `none`. A more open one needs `-n` from you. The
host network has the services on the host loopback and the abstract sockets,
such as the one of an X server, and `private` can send out what the sandbox
reads. Every start prints what it added:

```
$ corral -p
.corral.toml: -n none -u myproject -m ../core -m /data/fixtures:/data:ro -e RUST_LOG=debug
```

Read this line for a repository that you did not write. A project file cannot
mount `/`, a [hidden](#filesystem) directory, `/tmp`, `/var/tmp`, `/proc`,
`/dev`, a path in one of them or a parent of one, except the project and the
paths in it. It cannot mount a hidden file or a directory that holds one, also
in the project. So for a project in your home or in `/tmp`, `../core` needs
`-m ../core`. A `rw` mount in the file must be a path of the project, and not
one that a flag or the config mounts as `ro` or `tmp`. corral refuses a file
with a character that does not print, such as an escape, because it can change
what the line shows. It also refuses a file that is a link out of the project,
or larger than 64 KiB. For a mount through a link, the line shows the directory
that the link leads to.

A mount or a variable of the file can change which program a command runs, for
example with a mount on `~/.local/bin` or with `PATH`. So each command that you
give to `corral -p` can run code of the repository, with the tokens in the
sandbox. Use a sandbox user without tokens for such a repository.

## Sandbox users

`-u NAME` binds `<homes>/NAME` at `/home/NAME`. corral creates a missing home
from `/etc/skel`. A generated `passwd` gives the sandbox user, so `$HOME` and
`getpwuid()` agree. No host account is created.

The sandbox users keep configuration, credentials and agent state apart. They
all run under your uid, so they are not a privilege boundary.

Each start sets the home and its cipher directory to mode 0700, so that other
users of the host cannot read them. corral sets the mode of the `homes` root
only when it creates it.

```
$ corral list
USER     SIZE  LAST USED         STATE     HOME
agent    296M  2026-09-20 10:02  locked    /home/you/.local/share/corral/homes/agent
corral   1.2G  2026-09-19 08:39  plain     /home/you/.local/share/corral/homes/corral
review     0B  never             plain     /home/you/.local/share/corral/homes/review
```

The size is `?` when the count takes more than 10 seconds.

`corral remove NAME` deletes a home after a confirmation. To run a program
called `list`, `remove`, `encrypt` or `check`, put `--` before it.

## Encrypted homes

```
corral encrypt agent
```

`encrypt NAME` puts the home of a sandbox user under [CryFS](https://www.cryfs.org).
The files move into the cipher directory `<homes>/.NAME.cryfs`, and
`<homes>/NAME` becomes its mount point. corral copies the home in, mounts the
copy again and compares it with the original, and only then deletes the plain
files. A home that never started is encrypted empty. It needs `cryfs`.

Every start of the user mounts the cipher directory on the home, and the exit
of the last sandbox of the user unmounts it. A second start waits while the
first one asks for the passphrase. While a sandbox runs, the home is in clear
on the host at `<homes>/NAME`. At rest, the cipher directory gives away the
number of blocks, not the names, the sizes or the contents.

The passphrase is the first line that the `key_command` of the config prints,
else it comes from the terminal. `sh` runs the command, with the sandbox user
as `$1`:

```toml
key_command = "pass show corral/$1"
```

Without a key command, `encrypt` asks twice. There is no recovery: a lost
passphrase is a lost home.

Encrypt a home before you put a token in it. `encrypt` deletes the plain files,
but it cannot erase them: the disk keeps their blocks until something else
uses them, and a snapshot of the filesystem keeps them for good. For a home
that already holds tokens, make new ones after `encrypt`, and delete the
snapshots.

cryfs cannot hold sockets, pipes, devices and hard links. `encrypt` leaves the
first three out and says how many, and a hard link becomes a file of its own.
It refuses a home with a file or a directory that it cannot read, and a home
whose copy does not fit on the disk. A sparse file counts with its full size.

`corral list` shows `locked` or `unlocked` in the STATE column, and the size
of the cipher directory. `corral remove NAME` unmounts and deletes the cipher
directory too. Both `encrypt` and `remove` refuse while a sandbox of the user
runs, and a start waits while one of them works.

corral also locks the home when the terminal closes or when it gets SIGTERM.
After SIGKILL the home stays unlocked until the next start of the user. That
start locks it first and asks for the passphrase, also when you mounted the
home by hand.

A program on the host can still be in the home when the last sandbox exits, for
example a shell. corral then takes `<homes>/NAME` away for all other programs,
and names the ones that still have it open. They keep their access, and cryfs
ends when the last of them ends or leaves the home. A second cryfs on the same
cipher directory would corrupt it, so until then corral refuses to start or to
remove the user.

Do not run `cryfs-unmount` on a home while a sandbox uses it or starts. A
sandbox that starts at that moment writes in clear to the mount point.

corral also refuses to start the user when the cipher directory is gone,
because the sandbox would write in clear. If you decrypted the home by hand,
delete `<homes>/.corral/NAME/encrypted`.

`--dry-run` prints the cryfs command before the bwrap command and mounts
nothing.

## Filesystem

Without `-p`, no host directory is writable and the shell starts in the
sandbox home. With `-p`, the current directory is the project: it is writable,
the shell starts in it, and it has the same path inside as on the host, so
absolute paths in build output, LSP indexes and agent sessions work on both
sides. corral refuses `$HOME` and `/` as the project or as a mount source,
unless you give `--force`.

Writable:

- the project directory with `-p`, unless you give `-m .::ro`;
- `/home/<user>`, which is `<homes>/<user>` on the host;
- `/tmp`, `/var/tmp` and `$XDG_RUNTIME_DIR`, which are empty and go at exit.

A write anywhere else fails with `Read-only file system`.

Hidden:

- `/home`, and your real home where it is not under `/home`. They hold your
  ssh and gpg keys and the tokens of your tools. Read-only is not enough,
  because an agent can read them and send them out. Only the sandbox home and
  the path down to the project are left. Your real home is `$HOME`, and also
  the one in the password database: `sudo -E` makes them differ.
- `$XDG_CONFIG_HOME` where it is not in your home. It holds the corral config,
  whose `$(...)` values run on the host. When the config is a link, such as to
  `~/dotfiles`, corral hides also the file or the directory it leads to.
- The `homes` root where it is not in your home. It holds the credentials of
  the other sandbox users.
- `/var/lib/systemd/coredump`, `/var/lib/apport/coredump` and `/var/crash`,
  which hold the memory of your crashed programs, `/var/log/journal` and the
  logs of syslog in `/var/log`, and `/media`, where removable drives are
  mounted. `coredumpctl` and `journalctl` find nothing inside. To use them,
  pass `-m /var/lib/systemd/coredump -m /var/log/journal`. A log that syslog
  starts while the sandbox runs, as after a rotation, shows.
- Each directory under the `hide` key, in the same way. With
  `hide = ["/mnt/ssd/develop"]`, a project there does not see the projects
  next to it. corral refuses a mount or a project in a parent of a hidden
  directory, because that shows it again. `--force` lifts this for `-m` and
  `-p`.
- What a symbolic link leads to, when a sandbox can have made the link. With
  `-p`, a program can replace a directory of the project with a link to
  `~/.ssh`, and the next start would mount that. So corral refuses such a link
  to a hidden directory, and to any directory outside the project for a `rw`
  mount or for `-p`. A link that is directly in your home is fine. Name the
  target of the link, or pass `--force`.
- corral uses its config and the `homes` root on the host, so it refuses a `rw`
  mount or a project there. The home of the sandbox user itself is fine.
  `--force` lifts this for `-m` and `-p`.
- `$XDG_RUNTIME_DIR`, which holds the sockets of the ssh and gpg agents.
- `/run`, where the system daemons keep their sockets. The sandbox gets an
  empty one with the targets of the links in `/etc`, such as
  `/etc/resolv.conf`, and the links at its top. It also gets the sockets of
  the name resolvers, but not with `none` or `--vpn`. The system D-Bus and
  the Varlink sockets of systemd go with it. polkit takes a process in the
  sandbox for your active session, so logind would power off, reboot or
  suspend the host for it, and UDisks2 would mount a disk. `systemctl`,
  `timedatectl` and `udisksctl` do not work inside.
- The sockets of Docker, containerd, podman, libvirt and pcscd, and the
  files under the `hide` key. corral covers them with `/dev/null`, also where
  a mount shows them again. Access to the Docker socket is root on the host.
  In a writable mount, the sandbox cannot rename a directory on the way to
  such a file, because the next start would not find the file. This is also so
  for a directory on the way to a `ro` or `tmp` mount, such as `.git` with
  `-m ./.git/hooks::ro`. For the same reason corral refuses a `hide` path
  through a symbolic link that the sandbox can write: use the path that the
  link leads to.
- `/var/snap/lxd/common/lxd`, `/var/lib/lxd` and `/var/lib/incus`. LXD and
  Incus keep their sockets there, and a daemon that starts or restarts makes a
  new socket.
- Each of these, and the host `/tmp`, `/var/tmp` and `$XDG_RUNTIME_DIR`,
  where a second mount on the host shows it, such as a btrfs top level
  mounted for backups or a bind of `/run` at `/var/run`. A bind of
  `~/work` at `/srv/work` is hidden too; `-m /srv/work` shows it. corral
  reads the mounts at the start, and does not hide a mount that the host
  makes later. It also does not hide a second mount of a disk that is mounted
  in a hidden directory: with `/data/media` also at `~/media`, only `~/media`
  is hidden. Add such a path to `hide`.
- Your environment variables, except the few that
  [Environment variables](#environment-variables) lists. `PATH` entries under
  your real home.

To give the host ssh agent to the sandbox:

```
corral -m /run/user/1000/gnupg/S.gpg-agent.ssh -e SSH_AUTH_SOCK
```

`PATH` starts with `~/.local/bin` and `~/.cargo/bin` of the sandbox home. All
other software comes from the host.

## Extra mounts

```
corral -m ../core                  # read only, same path inside
corral -m /data/sets:/data:rw      # writable, at a chosen path
corral -m ~/notes:~/notes:rw       # into the sandbox home
corral -p -m ./vendor::ro          # one directory of the project read only
```

The syntax is `HOST[:GUEST[:MODE]]`, and `-m` is repeatable. GUEST is the host
path when not given. MODE is `ro` (default), `rw` or `tmp`. In HOST, `~` is
your home. In GUEST, `~` is the sandbox home, and `..` is not allowed.

A missing mount point is created. In the project and the sandbox home, it stays
on the host after exit. Elsewhere, its parent must exist on the host.

## Tools in your home

Your real home is hidden, so the tools that you installed there are not in a
new sandbox home: rustup, nvm, uv and pipx tools, the native `claude`
installer, and your `~/.gitconfig`. Install them again in the sandbox. The
installers write to `$HOME`, and `PATH` already has `~/.local/bin` and
`~/.cargo/bin`:

```
corral
curl -fsSL https://claude.ai/install.sh | bash
curl -sSf https://sh.rustup.rs | sh
git config --global user.name "Your Name"
```

Each sandbox user keeps its own copy. To use the copy from your real home in
every sandbox, add a read-only mount to the config:

```toml
mounts = [
    "~/.gitconfig:~/.gitconfig",   # git config --global then fails
    "/home/linuxbrew",             # also add 'brew shellenv' to the sandbox .bashrc
]
```

Mount only what the sandbox needs. A mount of `~/.config` or `~/.local` also
gives it the tokens there, and a writable mount lets it change a program that
you later run outside the sandbox. `~/.local` needs `--force`, because it holds
the default `homes` root.

## `:tmp` mounts

```
corral -m ./vendor/sdk::tmp ./configure
corral -p -m .::tmp                # the whole project as a throwaway copy
```

The host path becomes the lower layer of an overlay. The sandbox can write,
the host does not change, and the writes go at exit. They use RAM. Limits from
overlayfs:

- Only your own files can change. `corral -m /usr::tmp make install` fails.
- The source must not contain a mount point, and two sources must not nest.
  corral refuses both.

## GUI programs

```
corral -w firefox
```

`-w` binds the Wayland socket of the host into the sandbox and keeps
`WAYLAND_DISPLAY`. Nothing else comes along: no sound, no session bus and no
GPU, so the program renders in software. For sound, add
`-m "$XDG_RUNTIME_DIR/pipewire-0"`. That socket also gives the microphone.

`wayland = true` in the config, or for a [user](#settings-per-user), does the
same as `-w`. `--no-wayland` turns it off for one start. With the key and no
display on the host, corral stops.

A Wayland client cannot read the input or the windows of other clients, but
niri and the wlroots compositors give every client screen capture and the
clipboard without focus. A program with the socket has them too. It can also
overload the compositor, and with it the desktop, because corral limits only the
sandbox. For these reasons a `.corral.toml` cannot ask for the display.

corral drops `DISPLAY` and does not bind the X11 socket.

## Environment variables

```
corral -e RUST_LOG=debug    # explicit value
corral -e GITHUB_TOKEN      # forward the host's value, an error if unset
```

The sandbox does not get the environment of the host. A host value can name a
file, a socket or a session that the sandbox does not have, such as an
`EDITOR` under your real home, or it can hold a token. From the host, corral
passes on only `TERM`, `COLORTERM`, `LANG`, `LANGUAGE`, `LC_*`, `TZ`,
`XDG_RUNTIME_DIR`, and `PATH` without the entries under your real home. Give
more with `-e`, with the `env` key, or in the login profile of the sandbox
home.

Every user of the host can read the command line of a process in `/proc`, so
corral gives the variables to `bwrap` through a file descriptor. `-e NAME=VALUE`
is on the command line of corral itself, so give a token as `-e NAME`.

corral sets:

| variable | value |
|----------|-------|
| `CORRAL` | `1` |
| `CORRAL_USER` | the sandbox user name |
| `CORRAL_PROJECT` | the project directory, so `cd "$CORRAL_PROJECT"` goes back to it. Unset without `-p`. |
| `SHELL` | the interactive shell |
| `CLAUDE_CODE_DISABLE_ALTERNATE_SCREEN` | `1`, for scrollback. `-e CLAUDE_CODE_DISABLE_ALTERNATE_SCREEN=` removes it. |

Use `CORRAL` to know that you are in a sandbox:

```sh
[ -n "$CORRAL" ] || { echo "refusing to run outside corral" >&2; exit 1; }
PS1="(${CORRAL_USER}) ${PS1}"   # in the sandbox .bashrc
```

To see the sandbox at a glance, give its user a terminal background:

```toml
[users.corral]
background = "#302020"
```

When stderr is a terminal, corral sets this color with the escape sequence
OSC 11 before the sandbox starts. At the exit, OSC 111 gives back the color of
the terminal config, not a color that you set at runtime. In zellij, only the
pane changes. The color is only a hint: a program in the sandbox can change
it, and it stays after a `kill -9` of corral.

Claude Code hides the prompt. To show the sandbox in its status line, put this
in `~/.claude/settings.json` of the sandbox home:

```json
{
  "statusLine": {
    "type": "command",
    "command": "[ -n \"$CORRAL\" ] && echo \"corral: $CORRAL_USER\""
  }
}
```

corral refuses to start inside a sandbox. `env -u CORRAL corral` forces it.

## Networking

| mode | host services | LAN and internet | binds a host port |
|------|---------------|------------------|-------------------|
| `private` | unreachable | reachable | no |
| `host` | reachable | reachable | yes |
| `none` | unreachable | unreachable | no |

`private` gives the sandbox its own network stack with `pasta`. corral turns
off the port forwarding of `pasta` and its map of the host gateway, because
each of them makes the host loopback reachable.

`pasta` connects from the host to the address that the sandbox asks for. So
an address of the host, such as the one of `docker0`, reaches every host
service on `0.0.0.0`, and the network of a bridge reaches its containers and
VMs. corral refuses these addresses in the sandbox, and each network that the
host reaches through a bridge or another Ethernet interface without a default
route. The LAN of an interface with a default route stays reachable, and so do
the networks behind a VPN of the host.

`host` shares the network of the host. Use it to reach a service on the host
loopback, or to let the host reach the sandbox.

`-n` overrides the config and the project file.

## VPN

`--vpn FILE` sends all the traffic of the sandbox through a WireGuard
tunnel, independently from the host and without root. FILE is a wg-quick
config, as a VPN provider gives it. `--vpn` needs the `private` mode.

The `vpn` key of the config, or of a [user](#settings-per-user), does the same,
and `--vpn` replaces it. With the key and another network mode, corral stops:
it does not start without the tunnel. A `.corral.toml` cannot name a VPN,
because its author could then send all your traffic to their own server.

corral makes the WireGuard interface in the network namespace of `pasta`,
so the encrypted packets leave through `pasta`. Then it moves the interface
into a new namespace, where the sandbox starts. There the tunnel and the
loopback are the only interfaces, so a tunnel that is down sends nothing.
The sandbox has no capability to change this.

From `[Interface]`, corral applies `Address`, `DNS` and `MTU`. It ignores
`Table`, `SaveConfig`, and the commands `PreUp`, `PostUp`, `PreDown` and
`PostDown`, and it runs none of them. The rest goes to `wg setconf`.

The resolv.conf of the sandbox names only the `DNS` servers of FILE, so
without `DNS` no name resolves. corral hides the sockets of the host
resolvers: systemd-resolved, nscd and avahi. A lookup through them would
leave by the host network. corral also hides FILE, which holds the private
key.

FILE must be a regular file, not a pipe such as `<(pass show wg)`, because
corral reads it again inside the namespace of `pasta`.

## Running a command

```
corral -p claude
corral -p claude --resume       # --resume goes to claude
corral -u throwaway opencode
corral -- ./-weird-name
```

The command starts at the first argument that is not a corral option. It runs
in `bash -lc`, and its exit status is the exit status of corral.

Without a command, corral starts the `shell` key, else `$SHELL`, else
`/bin/bash`, as a login shell. Your shell setup is in your hidden home, so
mount it, for example `-m ~/.config/fish:~/.config/fish`.

## Programs in the background

```toml
[users.torrent]
wayland = true
autostart = [
    "rqbit server start ~/Downloads",
    ["firefox", "--new-window", "https://example.org/"],
]
```

The programs start with the interactive shell, in the sandbox. A string is a
line for `bash -lc`. A list is a program with its exact arguments. The values
expand on the host, so `$HOME` is the home on the host. In a string, `~` is the
sandbox home. A program gets no terminal and no input, and Ctrl-C does not
reach it. Its output goes to `/tmp/corral-autostart-1.log` in the sandbox, with
the number of the program in the order config, section, file.

At the exit of the shell the kernel kills the programs, so they cannot save
anything. Firefox can offer to restore its session at the next start.

A start with a command, such as `corral -u torrent ls`, does not start them. A
second sandbox of the same user does not either, and says so, because the two
share one home. When the first one exits, the second one does not start them.

A `.corral.toml` cannot set `autostart`. Every user of the host can read a
command line, so give a secret to a program with `env`.

## Uid, capabilities and the terminal

The sandbox runs as your uid and gid, with no capabilities, also when you
start corral as root. Host files that root owns show as `nobody`.

The sandbox has a terminal of its own, and corral copies between it and yours,
as `tmux` does. On a shared terminal, a process in the sandbox could type a
command into the shell that started corral. On x86_64, aarch64 and riscv64, a
seccomp filter also refuses the `TIOCSTI` and `TIOCLINUX` ioctls.

- What you type while the sandbox runs goes to the sandbox. The shell does not
  get the rest of it after the exit.
- The sandbox can write to your clipboard with the escape sequence OSC 52, but
  the answer to a query of the clipboard arrives empty.
- An answer of your terminal that comes after the exit is dropped. corral waits
  for it, until the terminal sends nothing for one second.
- In a pipeline, such as `corral make | less`, the keys are for the other
  programs. The sandbox gets them when it changes the settings of its terminal,
  as a menu or a password prompt does, or when no program takes a line that you
  typed. It loses them when another program changes the settings of your
  terminal, as `ssh` does when it asks for a password. corral does not see a
  program that asks without such a change.
- corral does not see a program that asks at the same time without a pipeline:
  one of `2> >(program)`, or a parallel job of a script. The sandbox then gets
  a part of the answer. Do not type a password for another program there.
- In a pipeline and in the background, corral removes the queries to the
  terminal and the mouse modes from the output, because another program could
  read the answer. A menu such as `fzf` then starts half a second later. The
  same applies to `setsid corral`.
- corral does not start when it cannot open the terminal, as after
  `su USER -c`. Use `su --pty USER -c`.
- When a program of the pipeline asks for a password while the sandbox has the
  keys, and the sandbox ends first, your terminal can keep a wrong setting.
  Type `stty sane`.
- After a `kill -9` of corral, your terminal stays in raw mode. Type `reset`.

## Memory and processes

A sandbox gets at most 80% of the memory, with its `/tmp` and the other
scratch directories included, and no swap. It gets at most 16384 processes and
threads. Without these limits, one program in it can stop the whole host. The
`cryfs` of an [encrypted home](#encrypted-homes) runs outside the sandbox, and
gets at most 5 GiB of its own.

When the CPUs are busy, a sandbox gets half the time of another program of
yours. This does not apply when both limits are `"none"`.

```toml
memory_limit = "16G"    # K, M, G or T, a part such as "50%", or "none"
process_limit = 4096    # or "none"
```

At the memory limit, the kernel ends the largest program in the sandbox, with
status 137, and the others go on. At the process limit, a program cannot start
another one. corral tells the reason when the sandbox exits. Files in `/tmp`
stay in memory after their program ends, so a full `/tmp` can end the whole
sandbox.

A program that crashes in the sandbox leaves no core dump, because the host
would keep its memory on the disk. `coredumpctl` does not list it. To debug a
crash, run the program under `gdb`.

systemd applies the limits, so they need a systemd session of the user, which
a container often does not have. There a sandbox starts without the default
limits, and `corral check` says so. A limit from the config stops the start
where corral cannot apply it.

## Limits

corral limits the filesystem and the host loopback. It is not a security
boundary against hostile code.

- `-p` makes the whole start directory writable. A start in `~/work` with
  `-p` gives all of `~/work`.
- With `-p`, a program in the sandbox can write files that the host runs or
  reads later, such as `.git/hooks`, `.envrc`, a `Makefile`, or a
  `.corral.toml` for the next start.
- corral hides a path under `hide` as it is at the start. If the host
  replaces the file or the directory while the sandbox runs, the new one
  shows. An editor replaces a file when it saves, and `rm -r` with a new
  `git clone` replaces a directory. A path that the host makes after the
  start shows too.
- A filesystem that the host mounts while a sandbox runs, such as a disk under
  `/mnt`, also shows in the sandbox. bwrap makes only the mounts of the start
  read only, so the sandbox can write there what you can write, also below a
  `ro` mount. Put the mount point under `hide`, and the filesystem does not
  show. corral does not cut the sandbox off from the later mounts of the host,
  because then it would not see an unmount either, and would keep the
  filesystem in use until it exits.
- The mount table in the sandbox still shows the path, the type and the source
  of each host mount under a hidden directory, but not its files.
- `private` and `host` have full outbound access, the LAN included.
- Under `private`, an address or a bridge that the host gets after the start,
  such as a new Docker network, stays reachable from the sandbox. So does an
  address that only a NAT rule of the host sends to a guest, such as the one
  of a Kubernetes service: only root can read those rules.
- `-n host` reaches a daemon on a TCP port of the host loopback, for example
  `dockerd -H tcp://127.0.0.1:2375`.
- Anything in a sandbox can use the credentials in its home. After
  `gh auth login`, an agent can push and read private repositories.
- An encrypted home is in clear on the host while a sandbox of the user runs,
  and after that for each program that is still in it.
- A file that you redirect to corral is open in the sandbox, and a program can
  open it again with all the access that you have. It can write to the file of
  `corral < file`, and read that of `corral >> file`. With `cat file | corral`
  it gets only the content.
- A sandbox can fill the disk through its home or a writable mount. Only a
  quota of the filesystem prevents it.
- The [memory limit](#memory-and-processes) is for each sandbox. Two large ones
  together can fill the memory, and so can one with the default of 80% when the
  host uses more than the rest. Set `memory_limit` to what the host has free.
- Some limits of the kernel are for your user and not for the sandbox, such as
  the number of inotify instances. A sandbox can use them all, and then a
  `tail -f` or an editor on the host fails until the sandbox ends.
- A sandbox can break its own home. With a file at `~/.config`, a start with a
  mount in that directory fails. Start without the mount, or delete the file
  in `<homes>/NAME`.
- With each network mode, also `none`, a program can connect to a virtual
  machine of the host through `AF_VSOCK`, or to the host when corral runs in a
  virtual machine. The sysctl `net.vsock.child_ns_mode=local` of new kernels
  closes this for each mode but `host`.
- With `none` or `--vpn`, a host daemon that the sandbox reaches through a
  unix socket outside `/run` can still send traffic by the host network. Add
  its socket under `hide`.
- The sandbox sees changes of the host system. When the host replaces
  `/etc/resolv.conf` with a new file, a running sandbox with `--vpn` loses its
  own one and reads the name servers of the host. It asks them through the
  tunnel. Start the sandbox again after such a change.
- The hostname `corral` does not resolve when `nsswitch.conf` puts `resolve`
  before `files`. Some tools warn.

## License

MIT, see [LICENSE](LICENSE).

# treeloft releases

Builds of **treeloft**, which keeps the secrets you use in development (API
keys, tokens, database URLs) in AWS Systems Manager Parameter Store as a folder
tree. Pick a secret from the menu bar or system tray to copy it, or hand
secrets to a program from the command line without printing them. This
repository holds only the releases.

Download from [Releases](https://github.com/intercarve/treeloft-releases/releases):

| File | For |
| --- | --- |
| `treeloft-<version>-macos.dmg` | macOS 13 or later, Apple Silicon or Intel |
| `treeloft-<version>-linux-x86_64` | Linux on Intel or AMD (x86_64) |
| `treeloft-<version>-linux-aarch64` | Linux on 64-bit ARM (aarch64), such as a Raspberry Pi 4 or 5 with 64-bit Raspberry Pi OS 12 (Bookworm) or later |
| `SHA256SUMS` | Every file's checksum, to check a download |

treeloft needs an AWS profile that can sign in, and
[AWS CLI version 2](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html).
To sign in with `aws login` (what `treeloft login` runs, unless you've set up
another way), it must be 2.32.0 or later: `aws --version` shows yours, and
`which -a aws` lists every copy, in case an old one comes first. Install or
update it with AWS's installer, or with Homebrew on a Mac. Linux
distributions' `awscli` packages are usually too old. Parameter Store's
standard parameters are free.

Each file is one program: the tray app, and the command line when you give it
a command (`treeloft ls`, `treeloft run ...`).

## macOS (`-macos.dmg`)

1. Install or update the AWS CLI: `brew install awscli` (or
   `brew upgrade awscli`), or AWS's macOS installer (see the link above).
2. Open the disk image and drag **treeloft** onto **Applications**.
3. Open treeloft from Applications. It lives in the menu bar, with no Dock
   icon. The first time, macOS asks whether to open an app downloaded from
   the internet: click **Open**. The app is signed and notarized, so
   there's no security block.
4. For the command line, open **Settings** from the menu and tick **treeloft
   command in Terminal**. That links `/usr/local/bin/treeloft` to the app,
   and asks for your password if that folder needs it.
5. To start it when you log in, tick **Start at login** in Settings.

To update, quit treeloft, drag the new version onto Applications to replace
the old one, and open it again. The command and the login item keep working.

## Linux (`-linux-x86_64` or `-linux-aarch64`)

Which file: `uname -m` prints `x86_64` or `aarch64`. On ARM, the OS must be
64-bit too: `getconf LONG_BIT` prints `64`. (A Raspberry Pi with 32-bit
Raspberry Pi OS prints `32`, and can't run treeloft.)

It runs on current distributions: glibc 2.35 or later, as in Ubuntu 22.04,
Debian 12 and Fedora 36 (`ldd --version` shows yours). It needs a desktop:
even its command line needs the OpenGL and Wayland client libraries, which
desktops have. Without them it stops with "error while loading shared
libraries"; install them with `sudo apt install libgl1 libwayland-client0`
(Debian, Ubuntu) or `sudo dnf install libglvnd-glx libwayland-client`
(Fedora).

1. Install AWS CLI version 2 with AWS's installer (see the link above), or
   update it (`sudo ./aws/install --update` from a new download).
2. Install treeloft as `~/.local/bin/treeloft`, from the folder you
   downloaded it to. Put your file's full name in place of
   `treeloft-<version>-linux-<arch>` (an older download may be there too):

   ```sh
   mkdir -p ~/.local/bin
   install -m 0755 treeloft-<version>-linux-<arch> ~/.local/bin/treeloft
   ```
3. Set it to start at login, which also adds it to the app menu, then start
   it from the app menu:

   ```sh
   ~/.local/bin/treeloft autostart on
   ```

Most distributions put `~/.local/bin` on your `PATH` once it exists, from
your next login. Until then, type `~/.local/bin/treeloft` where this page
says `treeloft`. If it's still not found after logging in again, add
`export PATH="$HOME/.local/bin:$PATH"` to your shell's startup file
(`~/.bashrc`, or `~/.zshrc` for zsh).

The tray icon needs a desktop with a system tray (KDE Plasma, Xfce,
Cinnamon, or GNOME with the AppIndicator extension).

To update, install the new file over the old one in the same place, then
quit treeloft from its menu and start it again. Start at login runs the copy
that turned it on, so if you put the new one somewhere else, run
`treeloft autostart on` from it.

## Checking a download

`SHA256SUMS` lists each file's checksum. Download it next to your file, then:

```sh
sha256sum -c --ignore-missing SHA256SUMS              # Linux
shasum -a 256 -c --ignore-missing SHA256SUMS          # macOS
```

Each file you downloaded should show `OK`.

## Getting started

```sh
treeloft config set profile my-profile    # the AWS profile to use
treeloft login                            # sign that profile in, if it isn't
treeloft vault add work /my-secrets       # a vault: a folder in Parameter Store
treeloft --vault work set dev/api-key     # store a secret (you're prompted for it)
treeloft --vault work run -e API_KEY=dev/api-key -- my-program
```

`treeloft --help` lists every command.

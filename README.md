# treeloft releases

**treeloft** keeps the secrets you use in development (API keys, tokens,
database passwords) in AWS Parameter Store. Pick one from the menu bar or
system tray to copy it, or pass secrets to a program from the command line.

Download from [Releases](https://github.com/intercarve/treeloft-releases/releases).
treeloft updates itself on Mac, Linux (the AppImage) and Windows.

## Before you start

You need the [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
and an AWS profile you can sign in with. On a Mac: `brew install awscli`.
On Windows, use AWS's installer.

## Install on a Mac

1. Download `treeloft-<version>-macos.dmg`.
2. Open it and drag **treeloft** to **Applications**.
3. Open treeloft from Applications. It appears in the menu bar.
4. In treeloft's **Settings**, check **Start at login** and **treeloft command
   in Terminal**.

treeloft updates itself.

## Install on Linux

1. Download the AppImage for your computer:
   `treeloft-<version>-linux-x86_64.AppImage` for most PCs, or
   `treeloft-<version>-linux-aarch64.AppImage` for ARM (such as a Raspberry
   Pi).
2. In a terminal, in the folder you downloaded it to, run (with your file's
   name):

   ```sh
   mkdir -p ~/Applications ~/.local/bin
   mv treeloft-<version>-linux-x86_64.AppImage ~/Applications/treeloft.AppImage
   chmod +x ~/Applications/treeloft.AppImage
   ln -sf ~/Applications/treeloft.AppImage ~/.local/bin/treeloft
   ```

3. Set it to start at login. This also adds it to your app menu:

   ```sh
   treeloft autostart on
   ```

4. Open treeloft from your app menu. It appears in the system tray.

treeloft updates itself.

## Install on Windows

1. Download `treeloft-<version>-windows-amd64.zip`.
2. Unzip it into a folder of your own, such as
   `C:\Users\<you>\treeloft`. (Not Program Files: treeloft can't update
   itself there.)
3. Open `treeloft.exe`. It isn't signed, so Windows may say "Windows
   protected your PC": click **More info**, then **Run anyway**. It appears
   in the system tray.
4. In treeloft's **Settings**, check **Start at login**.
5. For the command line, add that folder to your PATH and use
   `treeloft-cli` (for example `treeloft-cli --help`).

treeloft updates itself.

## Getting started

```sh
treeloft config set profile my-profile    # the AWS profile to use
treeloft login                            # sign in
treeloft vault add work /my-secrets       # a folder in Parameter Store
treeloft --vault work set dev/api-key     # save a secret (it asks for the value)
```

`treeloft --help` lists every command. On Windows, type `treeloft-cli`
instead of `treeloft`.

## Updates

treeloft checks for a new version twice a day and installs it. The new
version starts the next time treeloft does, or right away if you pick
**Restart to finish updating** in its menu. You can turn this off in
Settings, or update from a terminal with `treeloft update`.

A copy installed before version v2026.12.08.2 doesn't update itself:
install this version by hand once, as above.

## If something goes wrong

- **"error while loading shared libraries" (Linux):** install the graphics
  libraries: `sudo apt install libgl1 libwayland-client0` (Ubuntu, Debian)
  or `sudo dnf install libglvnd-glx libwayland-client` (Fedora).
- **The AppImage won't start, mentioning FUSE (Linux):** install FUSE:
  `sudo apt install fuse3` (Ubuntu, Debian) or `sudo dnf install fuse3`
  (Fedora).
- **"treeloft: command not found":** on a Mac, check **treeloft command in
  Terminal** in Settings. On Linux, log out and back in, or use
  `~/.local/bin/treeloft`. On Windows, use `treeloft-cli` after adding its
  folder to your PATH.
- **`treeloft login` fails with an "invalid choice" error:** your AWS CLI is
  too old. Update it to 2.32 or later with AWS's installer (Linux) or
  `brew upgrade awscli` (Mac).
- **No tray icon (Linux, GNOME):** install the AppIndicator extension.
- **Raspberry Pi:** treeloft needs a 64-bit OS.
- **For servers:** the `treeloft-<version>-linux-<arch>` files (no
  `.AppImage`) are the same program without updating itself.

To check a download, compare it with `SHA256SUMS`:
`sha256sum -c --ignore-missing SHA256SUMS` (Linux),
`shasum -a 256 -c --ignore-missing SHA256SUMS` (Mac), or
`Get-FileHash <file>` in PowerShell (Windows: compare it by eye).

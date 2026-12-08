# treeloft releases

**treeloft** keeps the secrets you use in development (API keys, tokens,
database passwords) in AWS Parameter Store. Pick one from the menu bar or
system tray to copy it, or pass secrets to a program from the command line.

Download from [Releases](https://github.com/intercarve/treeloft-releases/releases).

## Before you start

You need the [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
and an AWS profile you can sign in with. On a Mac: `brew install awscli`.

## Install on a Mac

1. Download `treeloft-<version>-macos.dmg`.
2. Open it and drag **treeloft** to **Applications**.
3. Open treeloft from Applications. It appears in the menu bar.
4. In treeloft's **Settings**, tick **Start at login** and **treeloft command
   in Terminal**.

To update, quit treeloft, drag the new version to Applications, and open it
again.

## Install on Linux

1. Download the file for your computer: `treeloft-<version>-linux-x86_64`
   for most PCs, or `treeloft-<version>-linux-aarch64` for ARM (such as a
   Raspberry Pi).
2. In a terminal, in the folder you downloaded it to, run (with your file's
   name):

   ```sh
   mkdir -p ~/.local/bin
   install -m 0755 treeloft-<version>-linux-x86_64 ~/.local/bin/treeloft
   ```

3. Set it to start at login. This also adds it to your app menu:

   ```sh
   ~/.local/bin/treeloft autostart on
   ```

4. Open treeloft from your app menu. It appears in the system tray.

To update, repeat step 2 with the new file, then quit and reopen treeloft.

## Getting started

```sh
treeloft config set profile my-profile    # the AWS profile to use
treeloft login                            # sign in
treeloft vault add work /my-secrets       # a folder in Parameter Store
treeloft --vault work set dev/api-key     # save a secret (it asks for the value)
```

`treeloft --help` lists every command.

## If something goes wrong

- **"error while loading shared libraries" (Linux):** install the graphics
  libraries: `sudo apt install libgl1 libwayland-client0` (Ubuntu, Debian)
  or `sudo dnf install libglvnd-glx libwayland-client` (Fedora).
- **"treeloft: command not found":** on a Mac, tick **treeloft command in
  Terminal** in Settings. On Linux, log out and back in, or use
  `~/.local/bin/treeloft`.
- **`treeloft login` fails with an "invalid choice" error:** your AWS CLI is
  too old. Update it to 2.32 or later with AWS's installer (Linux) or
  `brew upgrade awscli` (Mac).
- **No tray icon (Linux, GNOME):** install the AppIndicator extension.
- **Raspberry Pi:** treeloft needs a 64-bit OS.

To check a download, compare it with `SHA256SUMS`:
`sha256sum -c --ignore-missing SHA256SUMS` (Linux) or
`shasum -a 256 -c --ignore-missing SHA256SUMS` (Mac).

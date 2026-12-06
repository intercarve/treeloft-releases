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
| `treeloft-<version>-linux-x86_64` | Linux (x86_64) |

treeloft needs the [AWS CLI](https://aws.amazon.com/cli/) and an AWS profile
that can sign in. Parameter Store's standard parameters are free.

## macOS

Open the disk image and drag **treeloft** onto **Applications**, then open it
from Applications. It lives in the menu bar. To use it from the command line:

```sh
sudo mkdir -p /usr/local/bin
sudo ln -sf /Applications/treeloft.app/Contents/MacOS/treeloft /usr/local/bin/treeloft
```

## Linux

```sh
install -m 0755 treeloft-*-linux-x86_64 ~/.local/bin/treeloft
treeloft                 # the tray app
treeloft autostart on    # start it at login
```

## Getting started

```sh
treeloft config set profile my-profile    # the AWS profile to use
treeloft vault add work /my-secrets       # a vault: a folder in Parameter Store
treeloft --vault work set dev/api-key     # store a secret (you're prompted for it)
treeloft --vault work run -e API_KEY=dev/api-key -- my-program
```

`treeloft --help` lists every command. `SHA256SUMS` in each release lists every
file's checksum.

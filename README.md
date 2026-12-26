<p align="center"><img src="icon.png" width="128" height="128" alt="HexRelic seal"></p>
<p align="center"><a href="https://hexrelic.github.io/">hexrelic.github.io</a></p>

# HexRelic packages

The apt and pacman repository for HexRelic's Linux apps.
Add it once, and the apps update together with the rest of your system.

- 📦 [Packages](#packages)
- 🔑 [The key](#the-key)
- 🌀 [Debian, Ubuntu and Mint](#debian-ubuntu-and-mint)
- 🔷 [Arch](#arch)
- 🧹 [Removing the repository](#removing-the-repository)
- 🔏 [Legal](#legal)

## Packages

| Package | What it is | Source |
|---|---|---|
| `firecracker-manager` | fcmgr, which creates and runs Firecracker microVMs from your terminal | [HexRelic/fcmgr](https://github.com/HexRelic/fcmgr) |
| `linuxricer` | LinuxRicer, which themes your whole Linux desktop from one palette | [HexRelic/LinuxRicer](https://github.com/HexRelic/LinuxRicer) |

These are the same files as on the releases page of each app. Each of them can be rebuilt from its source, and the app's documentation says how.

## The key

HexRelic signs the packages and the package lists with this key. Check the fingerprint before you trust it:

```text
663E B9D6 9838 0871 35FE F46C 646C 7AC1 78EA 6CC4
```

## Debian, Ubuntu and Mint

```bash
sudo curl -fsSLo /usr/share/keyrings/hexrelic-archive-keyring.gpg https://hexrelic.github.io/packages/apt/hexrelic-archive-keyring.gpg
gpg --show-keys /usr/share/keyrings/hexrelic-archive-keyring.gpg
```

If `gpg` prints the fingerprint above, add the repository:

```bash
sudo curl -fsSLo /etc/apt/sources.list.d/hexrelic.sources https://hexrelic.github.io/packages/apt/hexrelic.sources
sudo apt update
```

Then install an app by its package name, for example `sudo apt install firecracker-manager`.

## Arch

```bash
curl -fsSLO https://hexrelic.github.io/packages/hexrelic.asc
gpg --show-keys hexrelic.asc
```

If `gpg` prints the fingerprint above, let pacman trust the key:

```bash
sudo pacman-key --add hexrelic.asc
sudo pacman-key --lsign-key 663EB9D69838087135FEF46C646C7AC178EA6CC4
```

Add this to the end of `/etc/pacman.conf`:

```ini
[hexrelic]
SigLevel = Required DatabaseRequired
Server = https://hexrelic.github.io/packages/arch
```

Then install an app by its package name, for example `sudo pacman -Syu firecracker-manager`.

## Removing the repository

The apps stay installed, but they don't get updates any more.

- **Debian, Ubuntu and Mint:** delete `/etc/apt/sources.list.d/hexrelic.sources` and `/usr/share/keyrings/hexrelic-archive-keyring.gpg`.
- **Arch:** delete the `[hexrelic]` section from `/etc/pacman.conf` and run `sudo pacman-key --delete 663EB9D69838087135FEF46C646C7AC178EA6CC4`.

## Legal

Every package has its own licence, which you find in the package and in the app's repository. [LEGAL.md](LEGAL.md) says who publishes this repository and what happens to your data when you use it, in English and Italian.

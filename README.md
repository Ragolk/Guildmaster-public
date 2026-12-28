# Guildmaster

[Version française](README.fr.md)

**You don't play the hero. You run the guild.**

![The Guildmaster launcher](images/launcher-en.png)

Guildmaster runs a private World of Warcraft 3.3.5a world on your own PC. Bots live in it: they level up, gather, clear dungeons and
sometimes die, even while you sleep. You recruit them into your guild, gear them up and decide who goes where, from an app on your PC
or your phone. You can also log into the game and fight beside them.

**[Download for Windows](https://github.com/Ragolk/Guildmaster-public/releases/latest)** · **[Website](https://guildmaster-game.pages.dev)** · **[Discord](https://discord.gg/tGQMVByaH7)**

> Free, unofficial fan project, not affiliated with or endorsed by Blizzard Entertainment.
> You need your own World of Warcraft 3.3.5a client. None is provided.

**This is a pre-alpha.** It changes almost every day on our side, and things will break. Back up your world, and read the
[known issues](KNOWN-ISSUES.md) first.

## What you do

- **Give orders from an app**, in English or French, on your PC or your phone.
- **Send squads** to level, gather and run dungeons while you are away.
- **Craft and trade.** Everything your guild owns is earned in the world.
- **Follow a campaign**, buy outposts, trade members between taverns.
- **Explore.** Nobody warns you about the elite in that valley.
- **Play your own characters** if you like. When you log off, the AI takes over.

You choose the death mode when you create your world. In hardcore, a fallen member can be rescued for a few minutes. After that,
the death is permanent.

## What you need

| | |
|---|---|
| System | Windows 10 or 11, 64-bit (tried on Windows 11) |
| Game | Your own World of Warcraft 3.3.5a client (build 12340), French or English |
| Disk | 12 GB free, plus room for backups |
| Memory | 16 GB recommended |
| Internet | For the download and the updates. The world itself runs on your PC. |

## Install

1. Download `Guildmaster-Setup-<version>.exe` from the [releases page](https://github.com/Ragolk/Guildmaster-public/releases/latest).
2. Check the file (see below), then run it.
3. In the launcher, choose your WoW folder, your account, your guild's name, your faction and your people.
4. Wait while the world is created. It took 36 minutes on our test PC, and it only happens once.
5. Click **Play**.

A step-by-step guide with pictures is attached to each release.

**Windows warns you?** The installer is not signed, so Windows may show "Windows protected your PC". Check the file first: its SHA-256
is written on the release page, and this command shows yours:

```
certutil -hashfile Guildmaster-Setup-<version>.exe SHA256
```

If the two match, click "More info", then "Run anyway". If they don't, delete the file.

## From your phone, anywhere

On your home Wi-Fi, scan the QR code shown by the launcher. Away from home, [Tailscale](https://tailscale.com) (free for personal use)
connects your phone to your PC, as long as that PC is on. Never open the server directly to the Internet.

## Help us

Bugs and ideas: [Discord](https://discord.gg/tGQMVByaH7) or [Issues](https://github.com/Ragolk/Guildmaster-public/issues). The launcher
has a "Report a bug" button that prepares a file for you. Nothing is sent unless you send it.

## Source code and licences

The game server (AzerothCore, mod-playerbots and other modules, modified for Guildmaster) and Guildmaster's own code are free software. The
complete source of each version is attached to its release. See [LICENSE](LICENSE), [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)
and [DISCLAIMER.md](DISCLAIMER.md).

Thank you to AzerothCore, to mod-playerbots, and to jrad for mod-dungeon-clear. Full list: [CREDITS.md](CREDITS.md).

World of Warcraft, Warcraft and Blizzard Entertainment are trademarks or registered trademarks of Blizzard Entertainment, Inc.

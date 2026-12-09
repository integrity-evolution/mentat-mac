# Mentat for Mac

Mentat for Mac runs in the menu bar. It reads the Claude Code sessions on your Mac, extracts the decisions made in them, and sends them to your team's Mentat workspace.

## Download

[Mentat.dmg](https://github.com/integrity-evolution/mentat-mac/releases/latest/download/Mentat.dmg) always points to the newest release. Open it and drag Mentat into Applications. Mentat needs macOS 14 or later.

## Version and build

Each release is tagged `v<version>-b<build>`, and its title names both, for example "Mentat for Mac 0.1.0 (build 2747)". The app shows the same version and build at the bottom of its menu, so you can match the copy you run to its release.

## Verifying a download

The app and the disk image are signed with the Developer ID of Integrity Evolution Inc. (team 8C7564P2P6) and notarized by Apple. Each release also carries `manifest.json`, which holds the SHA-256 of its `Mentat.dmg`.

```
shasum -a 256 Mentat.dmg
codesign --verify --deep --strict --verbose=2 /Applications/Mentat.app
spctl --assess --type execute --verbose /Applications/Mentat.app
```

## What it sends

After you sign in with your Mentat account, the app reads the session files Claude Code keeps in `~/.claude/projects`. It extracts the decisions in them with your own Claude Code and sends the decisions, the session's steps and its tool results to your Mentat workspace. Pause capture in the menu, and nothing is sent until you resume.

Administrators deploying Mentat through MDM can read [MDM.md](MDM.md).

This repository holds releases only.

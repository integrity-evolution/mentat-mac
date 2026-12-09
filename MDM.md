# Deploying Mentat for Mac through MDM

This note is for administrators who install Mentat for Mac on their team's Macs with a device management service.

## What you deploy

Each release on this repository's Releases page carries `Mentat.dmg`. The disk image holds `Mentat.app`, which is signed with the Developer ID of Integrity Evolution Inc. and notarized by Apple.

| | |
|---|---|
| Bundle identifier | `dev.aimentat.mac` |
| Team identifier | `8C7564P2P6` |
| Minimum macOS | 14.0 |

Deploy `Mentat.app` into `/Applications`. If your MDM service takes only installer packages, build one from the app and sign it with your own installer certificate if your service requires a signed package:

```
pkgbuild --component /Applications/Mentat.app --install-location /Applications Mentat.pkg
```

To deploy a specific version, take the disk image from that release rather than from the latest-release link.

## Starting at login

After a person's first sign-in, Mentat registers itself to start at login. To keep that login item on, add a Managed Login Items payload (`com.apple.servicemanagement`) with one rule:

| Rule type | Rule value |
|---|---|
| Team identifier | `8C7564P2P6` |

## What each person does

Each person signs in from the Mentat menu with their own Mentat account. A deployment cannot sign people in on their behalf.

Capture runs through each person's own Claude Code, so Claude Code has to be installed and signed in for that user. Mentat reads the session files Claude Code keeps in `~/.claude/projects`, which are not in a folder that macOS privacy controls protect, so no privacy payload is needed.

## Network access

Mentat for Mac connects to `mcp.aimentat.dev` over HTTPS, for sign-in tokens and for sending captured decisions. Sign-in opens `app.aimentat.dev` in the person's browser, so the browser needs that host too. Capture runs the person's own Claude Code, which needs its own network access to Anthropic; this note does not cover it.

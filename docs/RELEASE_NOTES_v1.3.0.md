**HeatPilot 1.3.0**: free menu-bar fan control for Apple Silicon Macs.

Signed with Apple Developer ID (AgentC Consulting LLC), notarized by Apple, and stapled.

## What's new

- **See every Mac's heat from one place.** One command now prints this Mac's temperatures, fans and cooling level, ready for your own dashboard that watches several Macs. The command sends nothing off the Mac; your tools read it there. Details for admins: [Fleet status](https://github.com/AgentC-Consulting/heatpilot/blob/main/docs/fleet-status.md).
- **The right version number everywhere.** Autopilot now reports the same version as the app it ships in.

1.1.0 and later update themselves. To get it now, choose Check for Updates… in the menu.

## Install

Download `HeatPilot-Installer.dmg`, open it, and drag HeatPilot onto Applications.

Or with Homebrew:

```
brew install --cask agentc-consulting/tap/heatpilot
```

## Verify

```
shasum -a 256 -c SHA256SUMS
gpg --verify SHA256SUMS.asc SHA256SUMS
spctl -a -t open --context context:primary-signature -vv HeatPilot-Installer.dmg
```

`HeatPilot-Installer.dmg` SHA-256:
`a504c0cd71cb5c8e903b360fb6c1d4dc558576f5fe42e6a3590c8163d68e5b89`

Built from source commit `549285d` (HeatPilot 1.3.0, build 17). This is a customer release: the same build AgentC's managed Macs receive.

`SHA256SUMS` is GPG-signed (`SHA256SUMS.asc`) with the AgentC Consulting release key (`7C7636A83E58439F`).

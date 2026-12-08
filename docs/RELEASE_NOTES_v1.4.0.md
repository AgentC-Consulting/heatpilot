**HeatPilot 1.4.0**: free menu-bar fan control for Apple Silicon Macs.

Signed with Apple Developer ID (AgentC Consulting LLC), notarized by Apple, and stapled.

## What's new

- **See how hot your Mac has been.** The menu now draws the last 10 minutes of temperature as a graph, with the peak, in °F or °C.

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
`a3e2631e1c1a2cf5c9e3c3a4459e0578c188d52edd6f32b62cad711b589d465a`

Built from source commit `6a86c2d` (HeatPilot 1.4.0, build 18). This is a customer release: the same build AgentC's managed Macs receive.

`SHA256SUMS` is GPG-signed (`SHA256SUMS.asc`) with the AgentC Consulting release key (`7C7636A83E58439F`).

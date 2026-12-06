# Fleet status

`heatpilot-autopilot fleet-status` prints one JSON document that describes this
Mac's heat, fans and HeatPilot state. A fleet dashboard, or a script an MDM
runs, reads it from every Mac. It needs no window and no network, and it
changes nothing.

```
/Applications/HeatPilot.app/Contents/MacOS/heatpilot-autopilot fleet-status
```

## Where it reads from

- Temperatures, fans, the applied level and the helper's health come from the
  helper's world-readable status file, `/Library/Application Support/HeatPilot/status.json`.
- The chosen level and the Autopilot rule and lease counts come from a user's
  `~/Library/Application Support/HeatPilot/command.json`. Which user:
  1. the folder given with `--home <dir>`, when it is given;
  2. run as root (as an MDM runs scripts), the user signed in at the screen;
  3. otherwise, the user running the command.

  Run as root at the login window, with nobody signed in, it reads root's own
  home, which holds no HeatPilot settings: `chosenLevel` then reads 0 (Apple
  default) and Autopilot reads off. `appliedLevel` still shows what the helper
  is running, including an MDM-managed setting.

## The document (schema 1)

```json
{
  "schemaVersion": 1,
  "generatedAt": "2026-12-06T12:00:00Z",
  "heatpilotVersion": "1.3.0",
  "mac": { "model": "Mac16,10", "macOSVersion": "26.5" },
  "thermal": {
    "controlTemperatureC": 65.1, "controlTemperatureF": 149.2,
    "cpuAverageC": 54.5, "cpuAverageF": 130.1,
    "hottestSensors": [ { "name": "CPU Tp0c", "group": "CPU", "celsius": 65.1, "fahrenheit": 149.2 } ],
    "fans": [ { "index": 0, "actualRPM": 3619, "targetRPM": 3600, "minRPM": 1499, "maxRPM": 5348 } ],
    "chosenLevel": { "level": 3, "name": "Cooler" },
    "appliedLevel": { "level": 7, "name": "Much cooler" },
    "helper": { "running": true, "fresh": true, "updatedAt": "2026-12-06T11:59:58Z" },
    "autopilotEnabled": true,
    "ruleCount": 0,
    "leaseCount": 1,
    "activeNow": [ { "kind": "lease", "level": 7, "holdsUntil": "2026-12-06T12:05:00Z" } ]
  }
}
```

| Field | Meaning |
|---|---|
| `schemaVersion` | 1. It changes only when a field is renamed or removed; new fields can appear in any release. |
| `generatedAt` | When this document was made (UTC, RFC 3339). |
| `heatpilotVersion` | The installed HeatPilot version. |
| `mac.model` | The Mac's model identifier (`sysctl hw.model`; a virtual Mac reads `VirtualMac2,1`). |
| `mac.macOSVersion` | The macOS version (`sysctl kern.osproductversion`). |
| `thermal.helper.running` | The helper process that last published status is alive. |
| `thermal.helper.fresh` | The helper published status in the last 8 seconds. When it is false, the temperatures and fans are the last values it published, not current ones. |
| `thermal.chosenLevel` | The level the person (or an assistant) chose, 0 to 10. |
| `thermal.appliedLevel` | The level the helper is running now, which Autopilot rules and leases can raise above `chosenLevel`. |
| `thermal.ruleCount`, `thermal.leaseCount` | How many standing Autopilot rules and unexpired leases there are. |
| `thermal.activeNow` | Each rule or lease raising the level right now: its kind (`rule` or `lease`), its level, and when it ends. |

What an assistant writes stays on the Mac: lease ids, reasons, rule names and
the helper's last reason are left out of this document. Autopilot's own
`get_thermal_status` tool and `heatpilot-autopilot status --json` show them
on the Mac itself.

A value HeatPilot does not know is left out rather than written as `null`.
On a Mac where the helper has never published status, `controlTemperatureC`,
`cpuAverageC` and `appliedLevel` are absent and `helper.running` is false.
Read every field as optional.

The command exits 0 with a document whenever it can read the files above,
including on a Mac where the helper has never run. If the user's
`command.json` cannot be parsed it prints the error on stderr and exits 1
with no document.

# MMM-DeepSpaceNetwork

A [MagicMirror²](https://github.com/MagicMirrorOrg/MagicMirror) module by TouaregWarrior bringing a little of NASA's mission control to your mirror. Monitor reported spacecraft communications across the Deep Space Network in near real time, from lunar orbiters to distant interstellar explorers.

No API key or account is required.

## Example

![screenshot](MMM-DeepSpaceNetwork.png)

## Features

- Live reported communications from Goldstone (USA), Madrid (Spain) and Canberra (Australia).
- Three display modes: compact, stations and rotating detailed view.
- Uplink, downlink and two-way communication indicators.
- Spacecraft names, mission descriptions and launch dates for selected known missions.
- Antenna identifiers, dish diameters, distances and signal travel times.
- Separate uplink and downlink sections in detailed mode, with readable bps, kbps and Mbps data rates.
- Favourite spacecraft prioritisation and optional filtering.
- Automatic refresh, last successful retrieval timestamp, persistent cache and stale-data warnings.
- Configurable fields, colours and font size.
- Test, training and maintenance activity excluded by default.

## Requirements

- MagicMirror² with a compatible Node.js version.
- Internet access to the NASA Deep Space Network feed.
- XML parsing dependency (installed using npm below).
- No API key or account required.

## Installation

Run the following commands to install the module:

```shell
cd ~/MagicMirror/modules
git clone https://github.com/TouaregWarrior/MMM-DeepSpaceNetwork.git
cd MMM-DeepSpaceNetwork
npm install --omit=dev
```

Alternatively, download and extract the module into `~/MagicMirror/modules/MMM-DeepSpaceNetwork`. Ensure the module JavaScript file is directly inside that directory, not a second nested folder. Run `npm install --omit=dev` inside the module directory to install the XML parsing dependency locally.

Add the configuration below to the `modules` array in `~/MagicMirror/config/config.js`, then restart MagicMirror². If you use PM2 with a process named `mm`:

```shell
pm2 restart mm
```

## Updating

Run the following commands to update a Git installation:

```shell
cd ~/MagicMirror/modules/MMM-DeepSpaceNetwork
git pull
npm install --omit=dev
```

For ZIP installations, back up the existing module and replace its files with the new release. Run `npm install --omit=dev` again if dependencies have changed.

Restart MagicMirror² after updating.

## Configuration

To use this module, add the following configuration block to the modules array in the `config/config.js` file:

```js
{
    module: "MMM-DeepSpaceNetwork",
    position: "top_right",
    header: "Deep Space Network",
    config: {
        // See below for configurable options
    }
},
```

The default display mode is compact. Restart MagicMirror² after changing the configuration.

### Display Modes

| Mode | Description |
| --- | --- |
| `compact` | A space-efficient list of spacecraft, combining multiple contacts for the same spacecraft code. |
| `stations` | Contact rows grouped by ground station. |
| `detailed` | Rotates through individual contacts, displaying technical information and available mission descriptions. |

### Full Configuration Example

This example enables detailed mode and includes every configuration setting defined in v1.4. Change `displayMode` to `compact` or `stations` for the alternative layouts. The four `null` settings automatically enable technical fields in detailed mode only.

```js
{
    module: "MMM-DeepSpaceNetwork",
    position: "top_right",
    header: "Deep Space Network",
    config: {
        displayMode: "detailed",
        updateInterval: 60000,
        rotationInterval: 15000,
        maxSpacecraft: 20,

        showStation: true,
        showAntenna: false,
        showDirection: true,
        showDistance: null,
        showLightTime: null,
        showDataRate: null,
        showFrequency: null,

        showDescription: true,
        showDiameter: true,
        showActivity: true,
        showAzimuth: false,
        showElevation: false,
        showWind: false,
        showPower: false,
        showLaunchDate: false,

        showInactive: false,
        showUpdateTime: true,
        enableColors: true,
        fontSize: 17,
        showStationTime: false,
        showLegend: true,
        showCount: false,
        includeTestActivity: false,
        favourites: [],
        onlyFavourites: false,
        staleAfter: 180000
    }
},
```

For a minimal installation, only the module name and position are required; the default display mode is compact.

## Configuration Options

All intervals are in milliseconds. Boolean options accept `true` or `false`. For the four mode-dependent technical options, `null` means automatic: enabled in detailed mode and disabled otherwise.

### General settings

| Option | Default | Description |
| --- | --- | --- |
| `displayMode` | `"compact"` | `compact`, `stations` or `detailed`. |
| `updateInterval` | `60000` | Fetch interval; minimum 30,000 ms. |
| `rotationInterval` | `15000` | Detailed contact rotation interval; minimum 5,000 ms. |
| `maxSpacecraft` | `20` | Maximum displayed entries, minimum 1. Compact mode groups by spacecraft; other modes limit contact rows. |
| `staleAfter` | `180000` | Age threshold for stale-data warnings, using the older of source and retrieval timestamps when available. |
| `showUpdateTime` | `true` | Append the last successful retrieval time to the header. |
| `enableColors` | `true` | Enable coloured communication indicators. |
| `fontSize` | `17` | Base font size in pixels. |

### Communication information

| Option | Default | Description |
| --- | --- | --- |
| `showStation` | `true` | Show station names in compact mode. Station headings are always present in stations mode; detailed mode always shows the station. |
| `showAntenna` | `false` | Show antenna identifiers in list modes. Detailed mode always shows the antenna. |
| `showDirection` | `true` | Show direction arrows in list modes. Detailed mode always shows communication status. |
| `showDistance` | `null` | Show reported range or an estimate derived from round-trip light time. |
| `showLightTime` | `null` | Show round-trip light time; detailed mode also shows estimated one-way time. |
| `showDataRate` | `null` | Show positive reported data rates in bps, kbps or Mbps. |
| `showFrequency` | `null` | Show signal bands; detailed mode also shows nonzero frequencies in raw feed units. |
| `showLegend` | `true` | Show the arrow legend in list modes when direction indicators and active entries are present. |
| `showCount` | `false` | Show the unique active spacecraft count and, if fewer are displayed, the listed count. |
| `showStationTime` | `false` | Reserved; not implemented in v1.4. |

### Detailed mode information

| Option | Default | Description |
| --- | --- | --- |
| `showDescription` | `true` | Show available mission subtitle and description. |
| `showDiameter` | `true` | Show known antenna dish diameter in metres. |
| `showActivity` | `true` | Show antenna activity. Non-operational activity is labelled even if this option is disabled. |
| `showAzimuth` | `false` | Show antenna azimuth in degrees when available. |
| `showElevation` | `false` | Show antenna elevation in degrees when available. |
| `showWind` | `false` | Show reported wind speed in raw feed units. |
| `showPower` | `false` | Show reported signal power in raw feed units. |
| `showLaunchDate` | `false` | Show launch date for missions with a local reference entry. |

### Filtering and favourites

| Option | Default | Description |
| --- | --- | --- |
| `showInactive` | `false` | Include inactive antenna/contact entries. |
| `includeTestActivity` | `false` | Include reported non-operational activities such as test, training, maintenance, engineering and calibration. |
| `favourites` | `[]` | Array of spacecraft names or NASA codes, matched without regard to case. Favourites are prioritised and marked with a star in list modes. |
| `onlyFavourites` | `false` | Restrict displayed entries to configured favourites. |

For example:

```js
favourites: ["Voyager 1", "Voyager 2", "JWST"],
onlyFavourites: false,
```

Set `onlyFavourites` to `true` to show only matching contacts. This does not force a spacecraft to appear when no matching contact is reported.

## Understanding the Data

| Indicator | Meaning |
| --- | --- |
| ↑ | Active uplink: transmitting towards the spacecraft. |
| ↓ | Active downlink: receiving from the spacecraft. |
| ↕ | Both uplink and downlink reported active. |

Only active data or carrier signals are counted as contacts. Inactive signals may contain residual data rates; these do not establish an active link. Multiple signal bands may be reported for a single spacecraft. Detailed mode rotates through contact rows, so the counter is labelled Contact when spacecraft codes repeat.

Reported range is displayed in kilometres. Where range is unavailable, distance can be estimated from round-trip light time using the speed of light. Estimated one-way light time is half the reported round-trip value. Nonzero frequency, wind and power values retain raw feed units pending verification.

Spacecraft descriptions, launch dates and dish diameters use a limited local reference catalogue. Unknown spacecraft codes are retained and unavailable reference values are omitted. The absence of a contact does not imply spacecraft failure. Reported activity is not independent proof of successful telemetry; the source may contain testing or misidentified signals.

## Data Sources

Data is provided by NASA's [Deep Space Network Now](https://eyes.nasa.gov/apps/dsn-now/dsn.html) service through its [XML feed](https://eyes.nasa.gov/dsn/data/dsn.xml).

This independent module is not affiliated with or endorsed by NASA. The XML endpoint is unofficial and may change without notice. Feed usage and attribution terms should be verified before public distribution. Spacecraft photographs and ground station clocks are not implemented in v1.4.

Compact and detailed rendering, refresh and rotation have been observed on a Raspberry Pi MagicMirror installation. Signal interpretation has been compared with a partial live XML snapshot; full feed validation, all edge cases and independent mission-status verification remain outstanding.

## Troubleshooting

| Symptom | Suggested action |
| --- | --- |
| Module fails to load | Check the directory name, configuration syntax and whether `npm install --omit=dev` completed. |
| Feed unavailable or source data stale | Check internet connectivity and the NASA feed. The last successful snapshot is retained when available. |
| Fewer spacecraft than expected | Check `maxSpacecraft`, favourites and activity filters. |
| Detailed mode lacks technical fields | Remove explicit `false` overrides or set the relevant technical options to `true`. |
| Unknown spacecraft code | The local name catalogue may not yet include that identifier. |
| No active contacts reported | The current filters or feed may contain no matching active contacts. |

Check logs with `pm2 logs mm --lines 100` if using the PM2 process named `mm`.

## Project Information

- [Changelog](CHANGELOG.md)

## Support Development

If you find this module useful, please consider buying me a coffee to support its continued development.

All my MagicMirror modules are developed and maintained in my spare time. Your support is greatly appreciated.

[![Buy Me a Coffee](https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png)](https://buymeacoffee.com/touaregwarrior)

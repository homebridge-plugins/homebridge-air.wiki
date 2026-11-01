⚠️ It is recommended (and easier) to use the Homebridge UI plugin settings screen to configure the plugin. The settings screen is generated from the same source as this page, and always reflects the full, current set of options.

This page is for reference and for users who edit their configuration JSON manually.

## Required Settings

Add the following to your configuration file inside the `platforms` array.

```json
{
   "name": "Air",
   "devices": [
      {
         "provider": "aqicn",
         "apiKey": "your-api-key",
         "city": "your-city"
      }
   ],
   "platform": "Air"
}
```

- ⚠️ The `"platform": "Air"` line **must not** be changed
- Each entry under `devices` is one air-quality location. Choose `airnow` or `aqicn` as the provider and supply that provider's API key.

## Optional Settings

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `refreshRate` | `number` | - | Indicates the number of seconds between polls of the AirNow or AQICN service. |
| `logging` | `string` | `default` | None turns off all messages from this plugin. Standard shows normal activity, warnings and errors. Debug adds detailed messages, and is what to use when reporting a problem. Default behaves like Standard, and also shows the detailed messages when Homebridge itself is in debug mode. |

## Platform Options (`options`)

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `enableMatter` | `boolean` | `false` | Register Air Quality sensors as Matter accessories. Requires Matter to be enabled in Homebridge settings. Falls back to HAP if Matter is unavailable. |
| `preferMatter` | `boolean` | `false` | Prefer Matter over HAP when Matter is available and enabled in Homebridge. If Matter is unavailable, HAP is used as a fallback. |
| `allowInvalidCharacters` | `boolean` | `false` | Keep accessory names exactly as the provider reports them. Without this, characters HomeKit does not accept are stripped out and the change is reported in the log. |

## Device Settings

These sections are arrays: each entry is an object defining custom options for one device (or one group of settings). In the Homebridge UI these appear as their own sections in the plugin settings.

### devices (`devices`)

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `provider` | `string` | `airnow` | Provider |
| `apiKey` | `string` | - | API Key |
| `configDeviceName` | `string` | - | Name this accessory yourself. Leave empty to be named after the city you enter below, or after the station the provider reports on. |
| `city` | `string` | - | For AirNow: city name. For AQICN: city name, full AQICN URL, or full URL path like '/city/country/cityname', '/station/@stationid', or '/station/station-name/locale'. Explicit AQICN station/city paths are preferred over geo coordinates. |
| `latitude` | `number or string` | - | Decimal degrees. Numbers or numeric strings are both accepted. |
| `longitude` | `number or string` | - | Decimal degrees. Numbers or numeric strings are both accepted. |
| `state` | `string` | - | State |
| `zipCode` | `string` | - | Zip Code |
| `distance` | `string` | - | Distance |
| `firmware` | `string` | - | Firmware Override |
| `refreshRate` | `number` | - | Indicates the number of seconds between polls of the AirNow or AQICN service. |
| `logging` | `string` | `` | Overrides the plugin logging level for this station only. None turns off all messages from this plugin. Standard shows normal activity, warnings and errors. Debug adds detailed messages, and is what to use when reporting a problem. Default behaves the same as Standard. |
| `hide_device` | `boolean` | - | Delete this device from the plugin cache. |

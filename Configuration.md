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
| `logging` | `string` | `` | Plugin Logging Setting |

## Platform Options (`options`)

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `enableMatter` | `boolean` | `false` | Register Air Quality sensors as Matter accessories. Requires Matter to be enabled in Homebridge settings. Falls back to HAP if Matter is unavailable. |
| `preferMatter` | `boolean` | `false` | Prefer Matter over HAP when Matter is available and enabled in Homebridge. If Matter is unavailable, HAP is used as a fallback. |

## Device Settings

These sections are arrays: each entry is an object defining custom options for one device (or one group of settings). In the Homebridge UI these appear as their own sections in the plugin settings.

### devices (`devices`)

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `provider` | `string` | `airnow` | Provider |
| `apiKey` | `string` | - | API Key |
| `city` | `string` | - | For AirNow: city name. For AQICN: city name, full AQICN URL, or full URL path like '/city/country/cityname', '/station/@stationid', or '/station/station-name/locale'. Explicit AQICN station/city paths are preferred over geo coordinates. |
| `latitude` | `string` | - | Latitude |
| `longitude` | `string` | - | Longitude |
| `state` | `string` | - | State |
| `zipCode` | `string` | - | Zip Code |
| `distance` | `string` | - | Distance |
| `firmware` | `string` | - | Firmware Override |
| `refreshRate` | `number` | - | Indicates the number of seconds between polls of the AirNow or AQICN service. |
| `logging` | `string` | `` | Device Logging Override Setting |
| `hide_device` | `boolean` | - | Delete this device from the plugin cache. |

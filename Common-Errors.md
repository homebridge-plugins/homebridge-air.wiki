Here are some of the common problems you may experience with the plugin and how to resolve them.

## Login/Startup Errors

If the plugin cannot start or log in:

- Check the API key for your chosen provider (AirNow or AQICN) is valid, and that the location details identify a real station
- The log usually contains the exact reason. For more detail, set this plugin's **Plugin Logging Level** to **Debug**, or turn on **Homebridge Debug Mode** (Homebridge UI → Settings → Startup & Environment; a child bridge has its own Debug Mode in its child bridge settings), then restart

## Devices Not Appearing or Not Responding

- Restart Homebridge after any configuration change
- Check the station has data on [airnow.gov](https://www.airnow.gov) or [aqicn.org](https://aqicn.org) for your location

## Common Log Messages

- **"AirNow API Error - no air quality data returned for your location"** / **"Empty response body received ... no air quality data is available for your location"** - the provider has no station near the location you entered. Check the zip code or the latitude and longitude. AirNow only looks for stations up to 50 miles away.
- **"API rate limit reached ... Using cached data"** - the plugin makes at most 60 requests an hour for each location, to stay within the provider's limits. Raise the **Refresh Rate** in the settings.
- **"AirNow requires either (zipCode + city) or (latitude + longitude)"** / **"AQICN requires either city/station path/URL or (latitude + longitude)"** - the location is incomplete. Fill in one of the two combinations for your provider.

## Getting More Help

- Search the [existing issues](https://github.com/homebridge-plugins/homebridge-air/issues?q=is%3Aissue) - someone may have had the same problem
- If not, please [open a support request](https://github.com/homebridge-plugins/homebridge-air/issues/new/choose) and include your Homebridge log

Here are some of the common problems you may experience with the plugin and how to resolve them.

## Login/Startup Errors

If the plugin cannot start or log in:

- Check the API key for your chosen provider (AirNow or AQICN) is valid, and that the location details identify a real station
- The log usually contains the exact reason - enable debug mode (Homebridge UI → Settings → Log Settings → debug level) and restart for more detail

## Devices Not Appearing or Not Responding

- Restart Homebridge after any configuration change
- Check the device works in its own manufacturer app first - the plugin can only see what the account sees

## Getting More Help

- Search the [existing issues](https://github.com/homebridge-plugins/homebridge-air/issues?q=is%3Aissue) - someone may have had the same problem
- If not, please [open a support request](https://github.com/homebridge-plugins/homebridge-air/issues/new/choose) and include your Homebridge log

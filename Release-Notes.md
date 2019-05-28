### V1.4 Changes (2019-05-28)
* Better DisplayLine update for multi variable child devices (wind,rain) as some could display previous pull data.
* Added forecast LowTemp and forecast HighTemp.
* Added ReportedUnits variable to show the units used for data.

### V1.3 Changes (2019-05-21)
* Fix in main device Display Line updates for new variables.

### V1.2 Changes (2019-05-21)
* Correction in D_DarkSkyWeather.json for new variables.
* Settings variable type error fix causing updates to fail.

### V1.1 Changes (2019-05-20)
* Not published

### V1.0 Changes (2019-05-17)
* Added support for selectable child devices.
* Minor DarkSky API call optimization suppressing response data we do not process.
* Changed all currently to start with Currently as prefix. This changed variables; `ApparentTemperature`, `Humidity`, `Ozone`, `uvIndex`, `Visibility`, `PrecipIntensity`, `PrecipProbability`, `PrecipType`, `WindBearing`, `WindSpeed` and `WindGust`.
* All variables use the Weather Service ID. This changed the variables; `CurrentPressure`, `CurrentTemperature` and `Humidity`.
* Images are loaded from GitHub no longer from Vera. This means no icons when no Internet, but icons display remotely and in the Vera App. Also saves storage on the Vera.

### V0.9 Changes (2019-05-07)
* There are several selections for the two lines on the main device.
* More values are read for the forecasts.
* You can select up to 7 forecast day to include in the variables.

### V0.8 Changes (2019-04-16)
* Above/below textual corrections in trigger labels.

### V0.7 Changes (2019-04-10)
* Added Vera UI7 support including Scenes and Notifications.
* Added Settings tab to simplify configuration of the plugin.
* Changed API request parameters to greatly reduce the returned data and speed up processing.
* Fix: Initial Icon was not showing after install.
* Fix: Stopped sending API requests before plugin was configured.

### V0.5 Changes (2019-03-23)
* Added WindGust, uvIndex, Visibility parameters

### V0.4 Changes (2016-11-26)
* a few bug fixes and exposes more DarkSky variables - thanks @MikeYeager

### V0.3 Changes (2016-11-19)
* automatic location setup by default - thanks @akbooer
* default icon fix - thanks @NikV
* state icons to reflect current weather - icons from icon8.com



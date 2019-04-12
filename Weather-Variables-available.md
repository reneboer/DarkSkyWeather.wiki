Currently the following weather variables are available for use:
Using ServiceID `urn:upnp-micasaverde-com:serviceId:Weather1`
* ApparentTemperature, degrees
* CurrentCloudCover, percentage
* CurrentDewPoint, degrees
* icon, one of `clear-day`, `clear-night`, `rain`, `snow`, `sleet`, `wind`, `fog`, `cloudy`, `partly-cloudy-day`, or `partly-cloudy-night`
* Ozone, dobson
* uvIndex, 
* Visibility, distance
* PrecipIntensity, 
* PrecipProbability, percent
* PrecipType, string. E.g. `rain`, `snow`, etc.
* CurrentConditions, string
* LastUpdate, time stamp
* WindBearing, direction
* WindSpeed, speed
* WindGust, speed
* TodayPressure, sea-level pressure
* TodayConditions, string
* TodayHighTemp, degrees
* TodayLowTemp, degrees
* TomorrowPressure, sea-level pressure
* TomorrowConditions, string
* TomorrowHighTemp, degrees
* TomorrowLowTemp, degrees
* WeekConditions, string

The variables with ServiceID `urn:micasaverde-com:serviceId:HumiditySensor1`:
* CurrentLevel, percent

The variables with ServiceID `urn:upnp-org:serviceId:BarometerSensor1`:
* CurrentPressure, sea-level pressure

The variables with ServiceID `urn:upnp-org:serviceId:TemperatureSensor1:
* CurrentTemperature, degrees

If you want to do some automation based on weather conditions it is best to use the `icon` variable. The condition strings are free format text and language dependent making them unsuitable for automation. 
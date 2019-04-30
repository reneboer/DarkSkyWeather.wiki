After installation and obtaining the DarkSky API key you should configure the plugin using the Settings tab.

![Settings](https://github.com/reneboer/wikiImages/blob/master/DS_WikiImageSettings.png)

Normally you only need to enter the DarkSky API key in the `DarkSky Provider Key`  field. 

In case you want to report weather from a different location that your Vera you have to provide the `Location Latitude` and `Location Longitude` values of that alternative location. You can install multiple copies of the plugin and use different locations for each.

The update interval determines how often a call to the DarkSky API is made. The current weather data is updated at DarkSky every five minutes, so shorter that that is not useful. 

Language determines the language of the condition messages. It does not change the plugin language.

When the units are set to `auto` the units of your location will be used. You can select an alternative units display.

For more details on these settings and how they impact the units of the reported parameters have a look at the [DarkSky Weather API Documentation](https://darksky.net/dev/docs)

If you change any of the above settings, the plugin will pick up the new values at the next scheduled update. If you want to changes to become effective immediately click the `Luup Reload` button.

In case of issues you can set the Log level to `Debug`. More detailed messages will be written to the Vera log file instantly, no need to click the `Luup Reload` button. You can check the log file by typing http://[your Vera IP]/cgi-bin/cmh/log.sh?Device=LuaUPnP in your browser.

After configuring the weather data will start flowing. The Control tab will show a number of the retrieved parameters.

![Control](https://github.com/reneboer/wikiImages/blob/master/DS_WikiImageControl.png)



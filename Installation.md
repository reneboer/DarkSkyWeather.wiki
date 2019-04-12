## Install from the Vera App Market
Note: expected availability for normal install 15 April 2019. You can already install it by using this url. It will do the images as well (for UI7). Put in your Vera’s IP address, you must be on the local LAN, does not work remotely.
http://VERA_IP/port_3480/data_request?id=action&serviceId=urn:micasaverde-com:serviceId:HomeAutomationGateway1&action=CreatePlugin&PluginNum=9231&Version=37952

With version 0.7 this plug in is supporting Vera UI7 devices and is available on the Vera(MiOS) App market as DarkSky Weather. Use the standard Vera Install Apps option to install. To search, simply enter DarkSky.

In case you have multiple locations you want to monitor the weather of, you have to install multiple instances of this plug-in. Simply go to My Apps. Choose the DarkSky Weather item and click Create another, and put the longitude and latitude of the second location in as explained in the Configuration chapter.

## Install on openLuup

This plugin started as openLuup only. Install from the ALTUI App Store and wait for the download to finish and refresh your browser.

To create a second instance of the plugin, you must create the device manually.

## Next steps

After the initial install the message "DarkSky API key is not yet specified." will be shown. You have to obtain a DarkSky Weather API key and finish the [configuration](https://github.com/reneboer/DarkSkyWeather/wiki/Configuration).

Next to the DarkSky Weather device, the plugin will also create Temperature and Humidity child devices. It will look something like this.

![Devices](https://github.com/reneboer/wikiImages/blob/master/DS_WikiImageDevices.png)
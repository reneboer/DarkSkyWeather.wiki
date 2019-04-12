In LUA you can use the following luup.call_action commands in scenes LUUP code or your own plug ins: `SetUnits`, `SetLocation`, `SetPeriod`, `SetLanguage`, `SetProviderKey`, `SetLogLevel`.

Note that all new values will only take effect at the next scheduled update call or when reloading luup. Exception is `SetLogLevel` which updates instantly.

### luup.call_action command details

**SetUnits**, sets the units to use. Allowed values `auto` (default, units will be based on location), `si`, `us`, `ca` or `uk2`. See DarkSky.net/dev for details.
* Input : newUnits
* Output: None

**SetLocation**, sets the location to use.
* Input : newLatitude, newLongitude
* Output: None

**SetPeriod**, the update period in seconds. Recommended to use one of `300`, `900`, `1800`, `3600`.
* Input : newPeriod
* Output: None

**SetLanguage**, the language for the condition summary messages. See DarkSky.net/dev for details.
* Input : newLanguage
* Output: None

**SetProviderKey**, sets the DarkSky API key. Register on DarkSky.net to obtain a key.
* Input : newKey
* Output: None

**SetLogLevel**, sets the log level to the LuaUPnP.log file. 1 = `Error`, 2 = `Warning`, 8 = `Info`, 11 = `Debug`.
* Input : newLogLevel
* Output: None

### luup.call_action examples

Set the language;
````
rc, rs, jb, rarg = luup.call_action("urn:upnp-micasaverde-com:serviceId:Weather1", "SetLanguage",{newLanguage="nl"},28) 
````

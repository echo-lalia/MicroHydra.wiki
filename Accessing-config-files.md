The user-set settings for the main launcher are stored in /config.json (on the internal flash).

Apps can easily access this configuration for their own use. For example, if you want to write an app that uses WIFI, you'll probably want to access the stored WIFI SSID and password. Here's an example of how you can do that using the json library:

```
import json

with open("config.json", "r") as conf:
    config = json.loads(conf.read())
    wifi_ssid = config["wifi_ssid"]
    wifi_pass = config["wifi_pass"]
```

Other stored values can be read the same way.

**Note:** It's best if apps don't directly modify the config created by the launcher, as if they do, they risk preventing that config from being read by the launcher. If that happens, the launcher will assume the values are missing or corrupted in some way, and reset config.json with the default values.

Apps can create their own config using the same technique used in the launcher, but they should keep a separate file to prevent conflicts between them. 

<br /><br /><br />




For your reference, here's the block of code from the launcher (copied from v0.6) which is responsible for reading or initializing config.json

This code tries to unpack the values from config.json into variables, and if it encounters any issues, simply uses default values and saves a config.json with those values

```
#load config
try:
    with open("config.json", "r") as conf:
        config = json.loads(conf.read())
        ui_color = config["ui_color"]
        bg_color = config["bg_color"]
        ui_sound = config["ui_sound"]
        volume = config["volume"]
        wifi_ssid = config["wifi_ssid"]
        wifi_pass = config["wifi_pass"]
        sync_clock = config["sync_clock"]
        timezone = config["timezone"]
except:
    print("could not load settings from config.json. reloading default values.")
    config_modified = True
    ui_color = default_ui_color
    bg_color = default_bg_color
    ui_sound = default_ui_sound
    volume = default_volume
    wifi_ssid = ''
    wifi_pass = ''
    sync_clock = True
    timezone = 0
    with open("config.json", "w") as conf:
        config = {"ui_color":ui_color, "bg_color":bg_color, "ui_sound":ui_sound, "volume":volume, "wifi_ssid":'', "wifi_pass":'', 'sync_clock':True, 'timezone':0}
        conf.write(json.dumps(config))
```
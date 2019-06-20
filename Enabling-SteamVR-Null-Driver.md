You can find the original tutorial here: [Using HTC Vive Trackers without Headset](https://vvvv.org/blog/using-htc-vive-trackers-without-headset)

-------------------------------

Credit for the following instructions goes to [Kamizohou](https://twitter.com/Kamizhou_UK).
They aim to solve some issues with SUVA and the recent SteamVR updates.

### 1. Navigate to the following file and edit it with for example Notepad++:
C:\Program Files (x86)\Steam\steamapps\common\SteamVR\drivers\null\resources\settings\default.vrsettings

1.1 Change ``` "enable": false, ``` to ``` "enable": true, ```

### 2. Navigate to the following file and edit it with for example Notepad++:
C:\Program Files (x86)\Steam\steamapps\common\SteamVR\resources\settings\default.vrsettings

2.1 Change ``` "forcedDriver": "", ``` to ``` "forcedDriver": "null", ```

2.2 Change ``` "forcedHmd": "", ``` to ``` "forcedHmd": "false",```

2.3 Change ``` "activateMultipleDrivers": false, ``` to ``` "activateMultipleDrivers": true, ```

### 3. Navigate to the the SteamVR app settings and uncheck ``` Use SteamVR Home ```

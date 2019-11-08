### How do I keep the program up to date? Does it automatically update on launch?
For now you can check for a new Update by navigating in SUVA to the **About/Help** section and clicking on the **Check for new version** button. It will tell you if an update is available and will open the webpages where you can download the update from.

To update please follow these instructions: [Click me](https://github.com/Guribo/SUVA/wiki/Installation#updating)

### Why does SUVA not show up in OBS when using Game Capture?
In some cases OBS needs administrator privileges to detect the selected application.

### Can I use my HMD when I use the modified SteamVR settings for No-HMD?
Yes! Usually there is no difference in behaviour of SteamVR when the HMD is plugged in. Just make sure to close SteamVR before plugging the HMD in or unplugging it to switch between No-HMD or with HMD.

### Can I use my webcam to control the avatar?
Not yet. This feature will be added in the future.

### My Trackers keep turning off after a while

This is due to a recent SteamVR update that turns trackers off after 300 seconds of the HMD idling.
A way around this 'feature' is to edit the file `"C:\Program Files (x86)\Steam\steamapps\common\SteamVR\resources\settings\default.vrsettings"`.
In this file locate the following lines:
````
 "power": {
        "powerOffOnExit": true,
        "turnOffScreensTimeout": 5.0,
        "turnOffControllersTimeout": 300.0, 
        "returnToWatchdogTimeout": 0.0,
        "pauseCompositorOnStandby": true,
        "autoLaunchSteamVROnButtonPress": true
    },
````

and change the `turnOffControllersTimeout` value to something larger e.g. 14400.0 (or 4 hours).
Save the file and restart SteamVR for the changes to have an effect.

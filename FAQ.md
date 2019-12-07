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

This is due to an recent SteamVR update that turns trackers off after 5 minutes of the Head Mounted Display idling.

**Update!** If you are able to use the SteamVR VR menu you can go into the options there and you will find an option in 'energy management' to select a time after which controllers should turn off.

Otherwise follow the following instructions.

A way around this 'feature' is to edit the file `"C:\Program Files (x86)\Steam\config\steamvr.vrsettings"` (MAKE A BACKUP FIRST!!!).
Insert the following lines or add the entry `"turnOffControllersTimeout": 0.0` to the `"power": {...}` content.
````
   "power": {        
        "turnOffControllersTimeout": 0.0        
   },
````
Save the file and restart SteamVR for the changes to have an effect.

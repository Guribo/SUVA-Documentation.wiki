## 1. How do I keep the program up to date? Does it automatically update on launch?
For now you can check for a new Update by navigating in SUVA to the **About/Help** section and clicking on the **Check for new version** button. It will tell you if an update is available and will open the webpages where you can download the update from.

To update please follow these instructions: [Click me](https://github.com/Guribo/SUVA/wiki/Installation#updating)

## 2. Why does SUVA not show up in OBS when using Game Capture?
In some cases OBS needs administrator privileges to detect the selected application.

## 3. Can I use my HMD when I use the modified SteamVR settings for No-HMD?
Yes! Usually there is no difference in behaviour of SteamVR when the HMD is plugged in. Just make sure to close SteamVR before plugging the HMD in or unplugging it to switch between No-HMD or with HMD.

## 4. Can I use my webcam to control the avatar?
Not yet. This feature will be added in the future.

## 5. My Trackers keep turning off after a while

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

## 6. Why is my microphone not working in SUVA?

Using the right microphone in the current SUVA version is depending on the setup of SteamVR and Windows.
Selecting the device in SUVA is disabled due to a bug in Unity version 2017.4.15f1.
Future versions will be allow you to easily switch devices.

### 6.1 Using a specific microphone (example procedure)
1. Start SteamVR (it usually changes the microphone to the HMD mic when it starts)
2. Go to the Windows Audio settings
3. Change the default recording device to the device you want to use with SUVA
4. Start SUVA

At this point the selected microphone should be used by SUVA.

#### **IF** it still isn't working:
SUVA tried to select another microphone because it got saved in the configuration file previously.

#### In this case either:
- delete the saved avatar profiles

or

- edit the saved avatar profiles in a text editor (while SUVA is not running)
- search for `SelectedMicrophone` and replace the microphone names for every occurrence

_(avatar profiles filepath: `C:\Users\<UserNameHere>\AppData\LocalLow\GuSo\StreamUrVirtualAvatar\Json\AvatarSettings\AvatarProfiles.json`)_

#### ModificationExample:
    Before modification:
````
{
 "$type": "SUVA_SDK.Scripts.Saving.DTOs.SavableStringDto, Saving",
 "Data": "Microphone XYZ",
 "Identifier": "SelectedMicrophone"
},
````
   * After modification:
````
{
 "$type": "SUVA_SDK.Scripts.Saving.DTOs.SavableStringDto, Saving",
 "Data": "",
 "Identifier": "SelectedMicrophone"
},
````

Now repeat the [instructions](https://github.com/Guribo/SUVA/wiki/FAQ#61-using-a-specific-microphone-example-procedure) again and the microphone should work as intended.

 


## 1. How do I keep the program up to date? Does it automatically update on launch?
For now you can check for a new Update by navigating in SUVA to the **About/Help** section and clicking on the **Check for new version** button. It will tell you if an update is available and will open the webpages where you can download the update from.

To update please follow these instructions: [Click me](https://github.com/Guribo/SUVA/wiki/Installation#updating)

## 2. Why does SUVA not show up in OBS when using Game Capture?
When SUVA is started as administrator (recommended) then OBS needs administrator privileges as well to be able to detect it.

## 3. Can I use my HMD when I use the modified SteamVR settings for No-HMD?
> Using the no-HMD setup is not recommended unless you absolutely have to.

Yes! Usually there is no difference in behaviour of SteamVR when the HMD is plugged in. Just make sure to close SteamVR before plugging the HMD in or unplugging it to switch between No-HMD or with HMD.

## 4. Can I use my webcam to control the avatar?
Not yet. This feature will be added in the future.

## 5. My Trackers keep turning off after a while

![My Trackers keep turning off after a while 01](https://github.com/Guribo/SUVA/blob/master/res/FAQ/My%20Trackers%20keep%20turning%20off%20after%20a%20while/01.png)
![My Trackers keep turning off after a while 02](https://github.com/Guribo/SUVA/blob/master/res/FAQ/My%20Trackers%20keep%20turning%20off%20after%20a%20while/02.png)
![My Trackers keep turning off after a while 03](https://github.com/Guribo/SUVA/blob/master/res/FAQ/My%20Trackers%20keep%20turning%20off%20after%20a%20while/03.png)

## 6. Why is my microphone not working in SUVA?

> This issue can occur when using a version of SUVA that is older then 1.5.6. Versions 1.5.6 and up use Unity 2018 and should no longer be affected.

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

* Before modification:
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

## 7. Tobii eye/head tracking is not working
**SUVA must be started and run on the same monitor the Tobii tracker is attached to.**
- The monitor can be selected in the start-up window, also make sure that you drag the start-up window on the monitor with the Tobii tracker before pressing *Play!*.
- Ideally the SUVA window is centered on the screen
- When using non-fullscreen window sizes the [virtual monitor distance](https://github.com/Guribo/SUVA/wiki/Eye-Tracking-Menu#virtual-monitor-distance) may be increased to reduce the eye movements
- SUVA can run in the background and can also be minimzed (should have no influence on tracking)
- In case it is still not working:
  1. select the default avatar
  2. press Save
  3. restart SUVA
  4. In case the tracking works now on the default avatar please check the avatar eye bone setup (import settings in Unity) and the *Blinking* blendshape name on the avatar descriptor


 


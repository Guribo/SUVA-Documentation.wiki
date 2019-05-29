# What is SUVA?
A Unity Application for Streamers that can be used as an Overlay in streaming applications like OBS to show yourself to your viewers in your virtual avatar.

# Who is it for?
It is designed for streamers, especially for those being active in the VRChat community as it is designed to be compatible with most VRChat avatars and avatars can be exported for SUVA with little effort from within Unity. Most humanoid avatars should be compatible.

# What is required?
Either SteamVR compatible hardware to track at least the avatar's head or a so called Tobii Eye Tracker. Ideally you want to have both.

# Where can I get it?
- [itch.io](https://guribo.itch.io/suva)
- [booth.pm](https://guribosoftware.booth.pm/items/1313475)
- (Steam eventually)

# How do I get started?
1. Please watch the [Youtube Tutorials](https://www.youtube.com/playlist?list=PLv7aei_8F0ygkluCr964BX8FbSXsFbAUL)(!!!)
2. Check out this Wiki if something is unclear
3. Feel free to join the official [Discord](https://discord.gg/bb38zVN) server

# StreamUrVirtualAvatar

Features:
  - controlling a virtual Avatar
    - Tracking of Head and Arms using SteamVR (SteamVR installation requiered for any kind of tracking)
    - does not render to the VR-Headset
    - can be run with just Trackers/Controllers (optional, without HMD, see [Tutorial Article](https://vvvv.org/blog/using-htc-vive-trackers-without-headset))
    - Tobii Head Tracking (optional)
    - Tobii Eye Tracking (optional but recommended)
    - Fake Eye Movement 
  - 10 Emoteslots (using Num 0-9 from anywhere thanks to [Elringus](https://elringus.me/using-windows-rawinput-api-in-unity/))
  - Lipsync using [Oculus Lipsync](https://developer.oculus.com/documentation/audiosdk/latest/concepts/book-audio-ovrlipsync/) (optional)
  - Spatialized Voice Playback using [Resonance Audio](https://resonance-audio.github.io/resonance-audio/) (optional)
  - easy positioning of SteamVR Tracking devices on the avatar inside the Application
  - Avatar profiles
  - Dynamic Bone script support
  - uses Final-IK for avatar movement
  - FPS limiter
  - adjustable background color (Chroma keying/Transparency)
  - low CPU usage (depends mostly on the loaded avatar, whether LipSync is enabled or not and whether the Tobii Eyetracking service is running)
  - Supports 2-PC streaming (Gaming PC sends Eyetracking Data to Streaming PC, Avatar gets tracked on Streaming PC)
  - Avatars can be created easily using [Unity 2017.4.15f1](https://unity3d.com/get-unity/download/archive)  
  - easy export from Unity and import to *SUVA* of Avatars (Assetbundles)
  - created with [VRChat](https://vrchat.com/) players in mind

You can support me and the developement of *SUVA* by donating [here](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=SJFFFCZXTGHAL&source=url).<br/>
To see updates and *wip* features you can also follow me on [Twitter](https://twitter.com/GuriboVR).
### Microphone
The currently active microphone. Can not be changed due to a bug in the used Unity Version (got resolved in Unity 2018.3).

### LipSync
Turns on/off the Lip Synchronisation feature that uses the avatar's shapekeys for mouth movment.

### Voice Playback (!)
Plays your voice back using the system's default Audio playback device. It is spatialized as well so you can talk into a viewers ear if you so desire.

### Voice Gain
Volume of the avatar's voice. Note that the volume depends on the distance the avatar has to the camera. Setting this too high and moving the camera closer to the avatar may result in the audio getting very loud and distorted!!!
 
### Microphone Buffering
Lower values reduce the delay between spoken word and hearable playback and lip movment. Lowering this value comes with a risk of audio breaking up. In that case increasing it again will usually resolve this again. If it still becomes distorted increase the **DSP Buffer Size** to the next higher value.

### Mic/Lip Resync Interval
How often the application will synchronize the microphone input with the playback and processing. Every time it occurs a slight jump is audible in the voice playback. Higher values should be preferred because of that.

### Show LipSync Output
Toggles the debug Output on or off.
# 1-PC Streaming Setup (default)
### Button: Default Start (No Networking)
Starts SUVA in the default mode for receiving eye-tracking data and tracker-data on the local PC. Turns on SteamVR if it is not running. It is recommended to have SteamVR running before you start SUVA if you are going to choose this option.

***
# 2-PC Streaming Setup (optional)
The Streaming PC is running SteamVR + SUVA + OBS while the Gaming PC is running your game + SUVA + Tobii Eyetracking + OBS to send the gameplay, the input for Emotes and the Eye-tracking to the streaming PC.

### Host Address
Address of the Streaming PC SUVA is trying to connect to if the option **Start sending Eyetracking Data and Input** is chosen.

### Port
The Port SUVA will receive Eyetracking data from or send to if either **Start sending Eyetracking Data and Input** or **Start Receiving Eyetracking Data** is chosen. It needs to be the same on both SUVA instances on the gaming/streaming PC for them to connect to each other.

### 1st PC: Start Receiving Eyetracking Data (Streaming PC)
Press this if your are starting SUVA on the streaming PC. This will turn SUVA into the Server/Host. Make sure to have SteamVR running before pressing it. 

### 2nd PC: Start sending Eyetracking Data and Input (Gaming PC)
Press this on the gaming PC after starting SUVA on the streaming PC. This option will automatically reduce the quality settings and change the application to a maximized window. It is recommended to turn SteamVR off if it is running.
SUVA will send the Eyetracking data from a Tobii Eyetracker as well as key commands for Emotes to the streaming PC in the background.


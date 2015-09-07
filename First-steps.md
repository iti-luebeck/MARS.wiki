## The start screen
1. When MARS is started you will see the default starting screen. The default configuration is used so you should see the HANSE AUV in the middle of the screen. You will see several colored arrows which are a debug view for the sensors/actuators.
![](https://github.com/iti-luebeck/MARS/blob/master/Documentation/First%20Steps/img/overview_color.jpg)
2. There are several areas/windows which you can adjust/move.
3. These are the following areas:
 * Green: A Tree View where you can set all parameters of your AUVs. Also a mini-map is included.
 * Purple: Properties Window (for the Tree)
 * Blue: Start Simulation,Pause Simulation,Reset Simulation;Speed UP the Simulation;ROS Connection
 * Red: The Main MARS 3d View. You can see your AUVs here and interact with them. Additional Debug Views appear here.
 * Yellow: File Menues for configuration loading...

## Setting up the ROS Connection
1. We will now set all parameters for the ros communication interface. Go into the MARS Settings. Tools->Options->MarsSettings->Server. Now we need to set the "masterip" and "masterport" entry. See Image below for that. Use ipconfig on Windows or ifconfig on Linux to find out the roscore ip. Or use the localhost ip 127.0.0.1 if you are running the simulator on the same machine as your roscore. Usually the PORT don't need to be changed because we use the default roscore port. Now we save our configuration. Go to File->Save Configuration.
![](https://github.com/iti-luebeck/MARS/blob/master/Documentation/First%20Steps/img/ros_connection.jpg)
2. After that please restart MARS. Now you can connect to the ROSCore through the button in the red square. These are you connection control buttons.
![](https://github.com/iti-luebeck/MARS/blob/master/Documentation/First%20Steps/img/ros_connection2.jpg)


## Controls
1. Click into the MAIN MARS Window (The Window where you see the AUV in 3d).
2. You can now use the mouse and holding the left mouse button to look around.
3. You can now zoom into the scene with the mouse wheel. If it takes too long you can also use the WASD-Keys to "go" around like in a FPS. When you have zoomed in you will see the HANSE AUV.
4. Now you can start the Simulation with the key button X or over start icon in the top toolbar.
5. For more Keys see "Help->Keys".
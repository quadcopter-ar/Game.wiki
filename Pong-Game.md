The Pong game was inspired by the original arcade game Pong created by Atari in 1972. In this game, two players needs to play as they were flying in two cockpits of two planes.

In our Unity game, the main components of the game include:

Two spherical aircrafts, with our cockpit model inside. Two panels are attached in front of two aircrafts. Note that under Unity's network mechanism, these two planes won't appear in the scene in the beginning, but spawned separately after each player joined the game.
The ball. It's the ball that players will be trying to catch. The ball will not spawn in the beginning neither. It will appear in the center of two players' positions after both two players are connected.
The wall. We have four walls, top, down, left and right.
Two finish lines, represented by two invisible planes. Once the ball hits one of the planes, players of the other side will get one score.
Duel camera with a plane which connects to GoPro camera. This set of objects includes two camera objects and a plane. The video captured by GoPro camera will show on the plane, and one of the duel cameras will be looking at the plane. The other camera will be looking at everything else except for the GoPro plane. The previous camera is called the real camera, and the later one is called virtual camera. Here we utilized the depth attribute of Unity camera object. It will be described later in the framework page.
Two minimap planes. There will be one minimap inside each cockpit of two aircrafts. On the minimaps, there will be a blue dot represents the aircraft, and a red dot for the ball. At the same time, there're two planes standing in the far away space. For each plane, there're a red ball and a blue ball which move with the aircraft and the ball. Also there're two cameras floating on the plane, which capture the view of the plane. The view of two cameras will then be transferred into two textures, and the textures will be applied in the material of the minimaps inside cockpits. This is a common method for implementing minimaps in Unity.

# Game Scene
Config object is used for game configuration.
1. If this box is checked, the game will connect with ROS through network. The player object will not move solely based on player’s command, but will move to the waypoint sent from ROS. The player can use keyboard or Oculus controller to move the cockpit. If the box is unchecked, player can only move the cockpit by W, A, S, D.
2. Dynamic Adjust: Useless, leave it unchecked.
3. Minimap On Panel: There are two minimaps inside the drone, one shows the top view of the scene, the other shows the side view of the scene. If this option is checked, the two minimaps will appear on the panel inside the drone cockpit. If it's not checked, the two minimaps will be floating as if it's attached on the screen. There're actually no difference on the minimap content between two displaying methods. This option is just a personal preference.
4. Single Player: If not checked, the scene won't spawn a ball until two players (host and one remote client) joined the game. If checked, the ball will spawn once the host starts the game. Used for testing.
5. Remote IP: The IP address that runs ROS system, which is also the IP address of Ubuntu machine.
6. Width: The length of the scene in X-axis, in meter.
7. Height: The length of the scene in Y-axis, in meter.
8. Depth: The length of the scene in Z-axis, in meter. To config the virtual world scene size, one should measure the real-world scene and input the scene size in three dimensions into these three boxes.

# Network Manager
(Please refer to https://github.com/weidongguo/QuadcopterAR/wiki/Network-Mechanism)
The Pong game used Unity's HLAPI (High Level API) to accomplish network communication. Please go to https://docs.unity3d.com/Manual/UNet.html for detailed introduction.

The set up of network mechanism for our game will be described here. Actually for our game, we only used a fundamental part of Unity's network mechanism.

The network manager only accepts prefabs, thus we need to make our aircrafts and ball into prefabs. These correspond to the paddle.prefab and ball.prefab in Assets/Game/Prefabs/ folder. The paddle.prefab plays as the player object, and the ball.prefab is the other object that will be spawned during the game.

We also need to configure the spawning position of aircrafts. According to the documents, we need to add two components to two empty objects(which only have position and rotation) such that the network manager can recognize these two positions as spawning positions(I forgot the name of the component and I lost connection to Unity documents now, please refer to the objects in the scene!). And the spawning should be chosen as round-robin, not random. Under such configuration, the players who joined the game will spawn in these two positions in turn.

Another tricky point that needs to be mentioned is that, one should NEVER put a camera object into the player prefab. This will cause confusion when two players joined the game, since there will be several cameras at same depth at the same time. Our solution is to maintain one set of dual cameras in the scene only. Then, we maintain a fake camera inside the cockpit in each player prefab. This fake camera marks the position where the camera should be, it can be a useless camera, or simply an empty object with position and rotation only. In every frame of the game, we will move the only set of dual cameras(and the GoPro plane also, please go to framework page) with this fake camera.

# Framework
(Please refer to https://github.com/weidongguo/QuadcopterAR/wiki/Framework)
The two main packages we used here are DirectShow library by Microsoft, and ROSlib for C++. We wrapped up these two libraries and implemented two Unity assets through DLLs. The instructions for using these two assets will be described here.

**DirectShow**

The DirectShow library is under Assets/Framework/Scripts/DirectShow/ folder. Actually, there's no need to touch the scripts and DLLs directly when using the DirectShow library: one just needs to simply import the GoProPrefab.prefab under Assets/Framework/Prefabs/. There might be some difference between the prefab and the final version we used, but the GoPro plane must be included the prefab, the only thing to adjust is the dual camera part.

The AR game elements were superimposed on the camera view using the depth and culling mask attributes of the game's Unity camera objects.

In Unity, a camera's depth decides the order in which it will be rendered into display devices. The culling mask attribute limits the objects to be showed in the camera. For example, if we set some objects in the scene to belong to the "virtual" layer, and configure a camera so that its culling mask only includes the "virtual" layer, then this camera will only show those objects that belong to the "virtual" layer

Using these properties of Unity cameras, we can configure our scene so that the AR game objects will always be rendered "on top" of the real-world view obtained from the GoPro camera. To achieve this, we first create two layers, real and virtual. We then configure two Unity cameras for each player. The video feed from the GoPro is placed in the real world layer, and the rest of the scene (all other in-game objects) are placed in the virtual layer. The "real camera" for each player is given depth -1, and a culling mask which only includes the real world layer. The "virtual camera" is given depth 0, and a culling mask which only includes the virtual layer.

Thus, the real world view will be rendered under our virtual objects. Once we set up the corresponding relationship between the real world and our virtual space through localization approach, we will achieve the augmented reality effect, since we have the real world view, and we also have virtual gaming elements in their right place, on top of the real world plane.

**ROS**

ROS plays an important role in our project. It communicates between the game and our localization system. This communication is a two-way communication: the game sends the controlling information to ROS(already implemented by Naveen, but not tested), and the ROS sends back the location information to the game. For more details of ROS settings, please refer to the ROS side documents. Some of the settings of ROS system are included in the Setup & Configure Instructions page. Here I'll describe the overview of the ROS system and how it's utilized in our games.

The original localization system describes the location of an object with x, y, z in position, and x-rotation, y-rotation, z-rotation in orientation. The origin of such coordinate system is in the position of the object when the system starts. Also, the orientations of the three axis of the coordinate system are slightly difference with the Unity system, that one of the system is left-hand system, and the other is right-hand system. So besides the communication functions, the ROS framework part also includes a general transformation from ROS system to Unity system.

Thus with this ROS framework, we can receive a set of data which can describe the location of our object. And this description is under a coordinate system that can be transformed from Unity's original system by translation and rotation. The next step to do is to determine the actual position and orientation of the object. As mentioned before, the origin of the ROS system is the starting position of the object, and the z-axis of the ROS coordinate system is the direction that the object is facing. Thus we need to describe the starting position in Unity first: the position, and the orientation which is described by three rotation angles. Then we can set up a coordinate system transformation between the ROS system(now it's origin is described in Unity world) and the Unity system. Now every time we receive the localization info(which is described under ROS system, remember?), we need to apply such transformation so that it can be described correctly in Unity.

That's why we also need to provide both position and orientation of two starting positions in the setting page: to achieve transformation such that we can have the right position of the object in Unity space. Such coordinate system transformation is not fully implemented yet, now we can only handle translation and simple rotation, for future work, people need to work on more complex rotation scenarios.

Another thing not mentioned yet is the scaling issue. In Unity space, 1 unit means 1 meter. In our original localization approach, 1 unit also means 1 meter. But in Weidong's ORB2-SLAM approach, 1 unit means 1 centimeter. Thus we also need to do the scaling. Actually the ROS package we created already includes the scaling function, which can be configured in Position Scale in the configuration.

To use the ROS scripts, please go to Paddle.cs script in Assets/Game/Scripts/. The parts wrapped after "if (config.useROS)" are the parts related to ROS. It's very simple and straight-forward.

# Scripts
Based on previous Pong Game (https://github.com/weidongguo/QuadcopterAR/wiki), there are some changes made in Paddle.cs.
This script Paddle.cs is attached with the player prefab and it controls the behavior of player’s movement. If useROS is selected, player first gets its starting position from ROS, and drone model never moves in the game unless ROS send a new location. We calculate the next point (waypoint) which player should move to. Waypoint is calculated by the current position plus the player input from Oculus touch. At this point, the drone will not move to the waypoint – we also have to check if there are any collisions between player and wall. If there is a collision, we recalculate the waypoint (usually it’s the current position without adding joystick input). After double-checking the waypoint, we can send this location to ROS, and move the 3D model position in the scene based on the actual location received from ROS.

One thing to be careful about is that Unity is lefthanded system, and ROS is righthanded system. When we send/receive position from ROS, remember to switch the value of y and z. However, we are not sure if the current coordinate transform in the script is fully correct; please do further testing with a real drone.

**Static objects collision detection algorithm**
We first get the position the player wants to go and then use CalculateCollison() method to check which wall it may collide if drone moves along this direction. Then based on the walls we get, we will add 1 either in x coordinate or y coordinate or z coordinate (please see VerifyTarget() method) and get the test point. After that, we use the test point to check whether there is collision if the drone flies from the current point to the test point. If there does a collision, then we make the drone stay in the current position rather than move. If there is no collision, we will send waypoint to ROS. We are using test point to check collision because the drone in reality is not a point and we have to make sure the edge of drone will not touch the wall.

# System Set Up
(Please refer to https://github.com/weidongguo/QuadcopterAR/wiki/Setup-&-Configure-Instruction)
Set up the system before playing the game, using the following steps:

1. Clone/download the system on 2 Windows computers separately. The system can then be opened in Unity.
2. Put these 2 Windows machines under same network with the Ubuntu machine. To achieve this, users can use a router and make three computers connect to the same router. The point here is that these three computers should have access to each other. For the setup of Ubuntu machine, please refer to the ROS side documents.
3. Set up Oculus VR sets on 2 Windows machines. Download the Oculus app and follow steps in the app to set up VR goggles, sensors, and two touch controllers. Check the devices site in Oculus app and make sure everything is connected.
4. Set up the drone and the camera, make sure video stream can be transferred to SOLO controller. Connect two SOLO controllers to 2 HDMI splitters, and connect 2 HDMI splitters to 2 the PCI-E video capture card in 2 Windows machines. The other HDMI slots in 2 HDMI splitters should be connected to Ubuntu machine through USB video capture cards.
5. Obtain the IP addresses of 3 computers.
6. Config the system before building or running inside Unity editor. For details of configuration, please refer to config object description in game scene section.
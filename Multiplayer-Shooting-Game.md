This is a straightforward multiplayer shooting game. Open the game on two Windows computer, choose one for host (click LAN Host), and the other as client (LAN Client and enter host’s IP address; remember to disable Firewall if not working). After two players are spawned in the bounding box, move cockpit by W, A, S, D, Shift and Ctrl, rotate by Q and E, and shoot the enemy by hitting the Space bar. If using Oculus touch, left joystick is used for changing player position on XZ plane, and the right joystick is for moving up and down, and rotate horizontally. Each player has 100 points health; if hit by a bullet, 10 health point will be deducted. Once a player’s health reaches 0, drone will be landing on the ground, and the game will end.

The Unity version we are currently using is 2018.2.17f1. Remember to download the same version then import the game to make sure no prefabs will be missing.


### Game Scene
**Config**

Config object is used for game configuration. There are some options to adjust settings before game starts.

1. Use ROS: If this box is checked, the game will connect with ROS through network. The player object will not move solely based on player’s command, but will move to the waypoint sent from ROS. The player can use keyboard or Oculus controller to move the cockpit. If the box is unchecked, player can only move the cockpit by W, A, S, D. The data flow between ROS and unity will be further explained in the Script section. 
2. Dynamic Adjust: If checked, the size of the bounding box will be modified by the input for Width, Height, and Depth. (This feature is buggy when using ROS; for temporary testing, adjust wall object size manually.)
3. Remote IP: The IP address that runs ROS system, which is also the IP address of Ubuntu machine.
4. Video Distance: The distance between duel cameras on player prefab and the direct show video plane.
5. Width: The length of the scene in X-axis, in meter.
6. Height: The length of the scene in Y-axis, in meter.
7. Depth: The length of the scene in Z-axis, in meter. To config the virtual world scene size, one should measure the real-world scene and input the scene size in three dimensions into these three boxes.

Other options are from the previous version of the Pong game; they are not working in the current game system, but can be left there for future usage.

**Network Manager**

Network manager is the API that Unity provided for multiplayer network communication. Most options under network manager are pre-defined; there is no need to modify them. Network manager takes player prefab. Under spawn info section, drag the player prefab as player’s model to spawn when game starts. Select round robin as player spawn method, so player 1 will be generated at start point 1, and the next player will appear at the other side of the playground (start point 2). Registered spawnable prefab is bullet, which will be created only if player hits space bar or B on Oculus controller.

**Start Point 1&2**

Start point 1 and start point 2 are two empty objects in the scene. These points indicate the spawn position of both players. They are at each side of the bounding box, facing each other. The starting point may depend on ROS signals settings when Use ROS option is selected.

**Walls**
There are 6 walls to form a bounding box for gaming area. Box colliders are currently disabled for testing, but whether the colliders are enabled is not related to wall collision detection, since this part is written in scripts using math computation.
 
**Gopro Prefab**

GoPro prefab consists of dual cameras with a plane which connects to GoPro camera. Disabled children under this object can be ignored. The video captured by GoPro camera will show on the plane using LoadTextureFromDirectShow.cs. Real camera will be looking at the GoPro plane, and the other camera will be looking at everything else except for the GoPro plane. This is how we realize the AR feature – things that virtual camera captured will be rendered after real camera, which means all virtual elements (cockpits, bullets, bounding box) will show on top of the GoPro plane. We only placed one GoPro prefab at the center of the game scene, but each player will have one GoPro prefab attached to itself when the game starts.

**Player Prefab**

Players should not be enabled in the game scene. It is saved as a prefab under the prefab folder and be called by the Unity Network Manager. But it is convenient to drag it in the game scene for debugging. Besides PlayerController.cs and Health.cs, the player prefab has the following components:

1. Fire: When player’s health reaches 0, the fire effect will be enabled by script. It should always be the first child of player.
2. Camera: This camera does not function as a real camera so it cannot be enabled; instead, it is used as a reference of player’s eye in the cockpit. Dual cameras under GoPro prefab will go to this camera’s position when game starts and move with the player.
3. Alice’s model & Cylinder: Model of aircraft and its gun. 
4. Bullet Spawned: An empty indicates the position to spawn a bullet. It should not overlap with any model, otherwise, bullets will disappear immediately.
5. Canvas: Display “You Died” message.
6. Health Bar: Display player health.
7. Sphere: This sphere model has a larger radius than the aircraft model. This object serves as the collider to detect collision between players. When sphere model touches each other, it is considered as a collision, and player will step back to the previous location. 

### Framework

Framework folder is directed imported from Weidong and Chris’s Pong game. This folder should be always included in the new game and remain untouched. Not all scripts in this folder are used in the game(we are not using ROSlib implemented here; instead, we connect with ROS by TCP/IP to send and receive position and orientation), but future game developers should understand the working mechanism for DirectShow.

Since nothing is modified in this folder, I will quote the documentation written by Weidong and Chris.

“The DirectShow library is under Assets/Framework/Scripts/DirectShow/ folder. Actually, there's no need to touch the scripts and DLLs directly when using the DirectShow library: one just needs to simply import the GoProPrefab.prefab under Assets/Framework/Prefabs/. There might be some difference between the prefab and the final version we used, but the GoPro plane must be included the prefab, the only thing to adjust is the dual camera part.

The AR game elements were superimposed on the camera view using the depth and culling mask attributes of the game's Unity camera objects.

In Unity, a camera's depth decides the order in which it will be rendered into display devices. The culling mask attribute limits the objects to be showed in the camera. For example, if we set some objects in the scene to belong to the "virtual" layer, and configure a camera so that its culling mask only includes the "virtual" layer, then this camera will only show those objects that belong to the "virtual" layer.

Using these properties of Unity cameras, we can configure our scene so that the AR game objects will always be rendered "on top" of the real-world view obtained from the GoPro camera. To achieve this, we first create two layers, real and virtual. We then configure two Unity cameras for each player. The video feed from the GoPro is placed in the real world layer, and the rest of the scene (all other in-game objects) are placed in the virtual layer. The "real camera" for each player is given depth -1, and a culling mask which only includes the real world layer. The "virtual camera" is given depth 0, and a culling mask which only includes the virtual layer.

Thus, the real-world view will be rendered under our virtual objects. Once we set up the corresponding relationship between the real world and our virtual space through localization approach, we will achieve the augmented reality effect, since we have the real world view, and we also have virtual gaming elements in their right place, on top of the real world plane.”

### Scripts

There are four scripts used for this shooting game under /shooting/scripts.

**PlayerController.cs**

PlayerController is the main part of this game. This script is attached with the player prefab and it controls the behavior of player’s movement. If useROS is selected, player first gets its starting position from ROS, and drone model never moves in the game unless ROS send a new location. We calculate the next point (waypoint) which player should move to. Waypoint is calculated by the current position plus the player input from Oculus touch. At this point, the drone will not move to the waypoint – we also have to check if there are any collisions between players or player and wall. If there is a collision, we recalculate the waypoint (usually it’s the current position without adding joystick input). After double-checking the waypoint, we can send this location to ROS, and move the 3D model position in the scene based on the actual location received from ROS. 

One thing to be careful about is that Unity is lefthanded system, and ROS is righthanded system. When we send/receive position from ROS, remember to switch the value of y and z. However, we are not sure if the current coordinate transform in the script is fully correct; please do further testing with a real drone.

A simple algorithm for collision detection between players is also written in this script. The logic is straightforward – we use OnCollisionEnter function to check if two invisible spheres on the drone models touch each other. If there is a collision, we have to reset the waypoint to the previous position. 

Drone and bounding box’s collision detection algorithm will be fully described in the pong game documentation.

**SceneConfiguration.cs**

SceneConfiguration declares and initializes the variable used for config object introduced in the first section. The function to resize the bounding walls is also implemented here.

**Health.cs**

Health is also attached to the player prefab. This script calculates health change, plays the fire effect, and send a message to ROS to land the drone when the player died. 

**Bullets.cs**

Bullets.cs is one of the components of bullet prefab. When a bullet hits the opponent, the bullet game object will be destroyed, and the other player’s health will deduct ten points.

### System Set Up

The system setup process is the same for all games.

Set up the system before playing the game, using the following steps:

1. Clone/download the system on 2 Windows computers separately. The system can then be opened in Unity.
2. Put these 2 Windows machines under same network with the Ubuntu machine. To achieve this, users can use a router and make three computers connect to the same router. The point here is that these three computers should have access to each other. For the setup of Ubuntu machine, please refer to the ROS side documents.
3. Set up Oculus VR sets on 2 Windows machines. Download the Oculus app and follow steps in the app to set up VR goggles, sensors, and two touch controllers. Check the devices site in Oculus app and make sure everything is connected.
4. Set up the drone and the camera, make sure video stream can be transferred to SOLO controller. Connect two SOLO controllers to 2 HDMI splitters, and connect 2 HDMI splitters to 2 the PCI-E video capture card in 2 Windows machines. The other HDMI slots in 2 HDMI splitters should be connected to Ubuntu machine through USB video capture cards.
5. Obtain the IP addresses of 3 computers.
6. Config the system before building or running inside Unity editor. For details of configuration, please refer to config object description in game scene section.


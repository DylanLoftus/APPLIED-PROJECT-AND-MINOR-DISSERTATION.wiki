### 17-11-2019

This week my focus to get door and window sprites into the game, have them open and close and have the temperature of the room(s) go under a basic change when open/closed.

### Problems encountered

* Two door instances being spawned in.
* Box colliders moving with door/window as they open.

### How I solved the problems

* Originally the design of the rooms were made up of cube gameObjects and door and window sprites. Then these room "prefabs" were added to a "House" gameObject. This created the problem of 2 doors being spawned into the game rather than 1 to connect the rooms. To solve this I simply took the door object out of the room "prefab" and added them directly to the "House" gameObject.

* When the player walks towards a window/door they enter a box collider which triggers a method that swings the window/door open. The problem I encountered was that as the Door/Window gameObject swung open the box collider swung with it immediately taking the player outside of the box collider which would trigger the "onExit" method which shut the door/window. In order to fix this a duplicate of the gameObject was made with everything stripped off of it apart from the box collider and the script with the box collider functions. I then took the box collider off of the original object and threw it into the duplicate making it the child of the duplicate. I then changed the methods in the script to work on the child element instead. As a result the door/window would open but the box collider would stay where it was.

### 21-11-2019
Today the goal was to get the doors and windows opening on a mouse click rather than collision detection. This would mean that windows/doors could be left open without supervision.

### Problem encountered

Player was able to move through doors.

### How I solved the problem

Since the Door gameObject was 2D and the Character Controller (Player) was 3D there were some collision issues. I tried adding box colliders and rigid bodies to both gameObjects but this didn't seem to fix the problem. I went with a temporary fix for now by adding an invisible 3D cube object with a rigid body and collider attached which the player can collide with. If the player opens the door the cube object's active state is set to "False" which removes the collisions too allowing the player to move through the doorway.

### 14-1-2020
Today the goal was to get the mini map orientated correctly. Get each rooms individual temperature displayed on the mini map. Have the player's location displayed on the mini map. Show windows/doors opening/closing on the mini map. Show radiators being turned on.

### Problems encountered
* Player mini map symbol being displayed on player view camera.
* Room data not being displayed on the mini map.
* Doors not being shown opening/closing on mini map.

### How I solved the problems
* The first way I went to solve this problem was to put the player mini map symbol on a separate layer called 'minimap' that could only be seen by the mini map camera. I then unpicked the 'minimap' layer in the culling mask setting of the player view camera effectively making it invisible to the player. This led me to my second problem.

* As all the rooms were also on the 'minimap' layer (so that they would be displayed on the minimap) and I had just removed the 'minimap' layer from the player's view all of the rooms appeared to have disappeared. I thought a way around this was to make a duplicate room object inside of the room prefab and have that act as a room object specifically for the mini map. It was only then that I realised that the data for this new duplicate room that I had made temperatures were not being affected (they were stuck at 18 degrees). To overcome this problem I reverted back to the previous way the mini map had been setup and put the player mini map icon above the house so that it would never come into view from the player's perspective but could be seen by the mini map camera.

* As the doors are 2D objects they cannot be seen by the mini map camera. To fix this problem a new door sprite object will have to be added specifically fro the mini map.

### 16-01-2020

Today my focus was to get the project deployed and running on the Oculus Quest.

### Problems encountered

* 2 Android manifest files were colliding with each other.
* Oculus Touch Controllers not visible.

### How I solved the problems

* In order to stop the manifest files colliding I had to add "tools:replace="android:allowBackup"" to the "application" tag in the xml.

* To get the Oculus Touch Controllers visible I had to add Oculus Touch prefab models (provided by the SDK) to the left and right arm anchors.

Overall to get the SDK and implement the correct prefabs and with all the troubleshooting it took roughly 2 hours.

### 30-01-2020

Today the focus was to make the rooms more modular so that the user could add more rooms on the fly. To start this I spent around an hour creating rooms that are modular and a hallway that can be connected to these rooms. No problems were encountered with implementing these GameObjects.

### 31-01-2020

Today the focus was to add the rooms that I made yesterday on the fly through the code as opposed to hard coding the rooms in. I did this using a for loop and a multiplier.

### Problems encountered

* Hallway walls being active/inactive when they shouldn't be.
* Hallway that player was stood in seemed to vanish.

### How I solved the problems

* It took me a while to realize that when creating 5 rooms in an instant that some of the hallways would have no end walls to them as they are in the middle of the house so I had to set both end walls active state to "false" to fix this problem.

* In order for the simulation to know which hallway to attach rooms to I was setting the "currentHallway's" position as the "newHallways" position so instead of the hallway actually vanishing it was just being moved to where the next hallway was being instantiated.

### 11-02-2020

Today the focus was to get input from the Oculus Quest and also to have the user be in control of creating rooms dynamically. This took around 3 hours.

### Problems encountered

* Loss of Oculus Quest controllers in game and no functionality.
* Hallways being created with walls not being destroyed.
* Rooms being instantiated on top of each other.

### How I solved the problems

* While reading the OVRInput documentation I noticed that you needed to have an instance of OVRManager somewhere in your scene. I followed the instructions and attached the OVRManager script to our GameManager script. What I didn't know was that the OVRPlayerController already had an OVRManager script attached to it so to fix this problem all I had to do was remove the OVRManager script I had added to our GameManager.

* I noticed that after the first "player-instantiated" hallway was created that every subsequent one after that was just a copy of the first one which had a end wall included in it. To fix this I set each "new" hallway as the current hallway so Unity knew which walls to destroy.

* This issue was very similar to the previous issue. To fix it I set each "new" room as the current room so Unity knew where to put each new room.

### 18-02-2020

Today I locked the minimap's camera rotation. Orientated the temperature display text correctly and uniformly. I also experimented with giving the user an option as to which type of hallway they would want to create.

### Problems encountered

* Minimap camera wasn't stable.
* Clicking UI buttons locked the cursor.

### How I solved the problems.

* The original way I was going about solving this problem was to lock the camera's rotation with Quaternion.identity and then set it's rotation to turn 90 degrees in an update method. Using this approach I noticed the camera would keep trying to revert to it's original state. I also noticed that the minimap camera was a child of the player GameObject so it's rotation was always relative to the player's rotation. To solve this issue I took the minimap camera object out of the player object and attached a script to it that kept it's position locked to the players position and set the rotation in unity itself for the camera.

* Because the PlayerLook script had a LockCursor() method the click never got a chance to actually hit the buttons that came up on screen. A temporary fix has been implemented that disables the cursor locking feature (for now).

### 21-02-2020

Today I spent around 2-3 hours working on the spawning of rooms/hallways.

### Problems encountered

* Rooms not in the correct position/rotation.
* User getting prompted to make a hallway each time "space was pressed"

### How I solved the problems.

* Made a spawn point for each room and numbered spawn point and set a rotation depending on which number spawn point we are working with. I noticed though that the rotations are off again if you instantiate another L hallway.
* Made a "HallwayFull" bool. If the hallway is full (true) prompt the user to make a new hallway otherwise spawn in a new room.

### 22-02-2020

Today I spent around 2 hours making sure that all the rooms and hallways were the correct rotation when they spawned. Also today the focus was to set a limit on the amount of rooms that can be spawned in. The reason for this is to avoid the possibility of hallways/rooms phasing through previously generated hallways/rooms. The code implemented at the moment is very messy for example there is duplicate code where there could just be a method instead. This will be refactored later on.

### How I implemented these features.

* For the room and hallway orientations I set up a counter that incremented every time a L hallway was spawned in. I also set up a switch statement that focused on that counter and if the user wanted to spawn in a subsequent "regular hallway" the rotation would be set for that hallway depending on how many L hallways had been instantiated. I implemented the same code for the rooms (here is where the duplicate code lies and will be replaced with a method).

* For the room limit I set up a counter that incremented every time a room was spawned in. I thought a reasonable amount of rooms would be around the 8 mark. If the user goes to instantiate another hallway AFTER the counter has hit 8 they will be prompted with "Max amount of rooms created.".

### 23-02-2020

Today I spent about an hour refactoring the code in the Instantiator class to get rid of duplicate code and make it easier to read overall. I removed any duplicate code and put it into its own method for use throughout the class. Also today I made it so that OnAwake the cursor is locked. Earlier on in development I made the cursor unlocked so I could click the "HallwayChoice" buttons after the spacebar was pressed. Now the cursor only unlocks when the "HallwayChoice" buttons are present.

### 24-02-2020

Today I spent about half an hour adding ceilings and lights to all the rooms. I also implemented a day/night cycle to better represent time for the player.

### How I implemented these features.

For the ceilings all I had to do was add another game object and call it "Ceiling". However the colours of the floors would not be visible to the minimap camera. In order to for the minimap camera to be able to see the floor I took the ceiling off of the minimap layer. This allows the player to see the ceiling but not the minimap camera.

For the day/night cycle I renamed the Directional Light in the scene to "Sun", gave it a yellow colour and set it to be up in the sky facing down. I then duplicated the Sun and named it "Moon" and gave it a blueish colour. I set the moon's position to be opposite position of the sun. I then used the RotateAround() method to make both objects rotate around 0,0,0. I also used the LookAt() method to make both lights look at 0,0,0 at all times too. I then messed around with rotation speeds and starting angle to get the timing to be correct with the time of the day featured in the UI.

### 25-02-2020

Yesterday I implemented a day/night cycle feature. I noticed a problem with this day/night feature though. Not only was the sun and moon's positions hard coded to the default data-set's starting time but also the skybox I had implemented was not changing as the day progressed the sky looked like it was daytime all of the time even if it was midnight. Today I spent 4 hours working on getting the sun and moon's starting positions to match any given data-set's start time and also fix the skybox issues.

### How I implemented these features.

#### Sun Moon Rotation

For the sun moon rotation I figured the best way to go about setting their respective starting positions was to get the data-set's initial timestamp.

![](https://github.com/DylanLoftus/APPLIED-PROJECT-AND-MINOR-DISSERTATION/blob/master/Images/getTimeStamp.png)

Then after that I wrote up an algorithm that would break up 360 degrees into hour segments and multiply one broken up segment by the timestamp to get the sun and moon's initial position. I also implemented a WaitForSeconds() to wait 2 seconds to make sure the simulation has enough time to get that timestamp as opposed to just setting it to NaN.

![](https://github.com/DylanLoftus/APPLIED-PROJECT-AND-MINOR-DISSERTATION/blob/master/Images/settingInitialRotation.png)

All I had to do then was figure out how many degrees the sun and moon would have to rotate for each hour and found out that it was 15 degrees which I put into the variable "totalRotation".

![](https://github.com/DylanLoftus/APPLIED-PROJECT-AND-MINOR-DISSERTATION/blob/master/Images/sunMoonRotation.png)

#### Skybox

The skybox was a bit trickier actually. I got a skydome from the asset store that had an offset variable attached to it. 0 represented peak daytime and 0.5 represented peak night time (1 day, 1.5 night and so on). I thought the best way to go about setting this offset would be to go about it the same way as I did the sun and moon's rotation but divide the value I get by 100 to give me a value low enough to work with the offset. It's not perfect but it should do the job as the focus really is on how the temperature works.

### 26-02-2020

Today I spent about 20 minutes changing the way the minimap follows the player. Previously after about 2 minutes of playtime the camera would start to glitch out drastically and it really was an eyesore. I followed a tutorial on smooth camera follow and found out that it is actually better to use a LateUpdate() method rather than an Update() method as the player will have already done the movement before the camera goes to follow them.

### 08-04-2020

Today I spent about 20 minutes polishing the way the user see's certain elements of the simulation. Up until now the player was able to look out of a window up to the sky and see the text representation of temperature of each room (as shown on the minimap). The user should not be able to see these values from their camera these values should only be visible on the minimap.

To fix this I created a new culling mask layer called "PlayerNotSee" and put the text objects on that layer. I then updated the minimap's culling mask to see the "PlayerNotSee" layer. I then updated the player's first person camera's culling mask to not see any objects on the "PlayerNotSee" layer.








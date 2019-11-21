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




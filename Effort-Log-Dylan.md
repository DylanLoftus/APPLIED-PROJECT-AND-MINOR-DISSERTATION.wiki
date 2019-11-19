### 17-11-2019

This week my focus to get door and window sprites into the game, have them open and close and have the temperature of the room(s) go under a basic change when open/closed.

### Problems encountered

* Player object moving through doors.
* Two door instances being spawned in.
* Box colliders moving with door/window as they open.

### How I solved the problems

* To get the player and the door to collide a rigid body and box collider had to be added to both the player and the door. These components added the functionality required for the player to collide with the door.

* Originally the design of the rooms were made up of cube gameObjects and door and window sprites. Then these room "prefabs" were added to a "House" gameObject. This created the problem of 2 doors being spawned into the game rather than 1 to connect the rooms. To solve this I simply took the door object out of the room "prefab" and added them directly to the "House" gameObject.

* When the player walks towards a window/door they enter a box collider which triggers a method that swings the window/door open. The problem I encountered was that as the Door/Window gameObject swung open the box collider swung with it immediately taking the player outside of the box collider which would trigger the "onExit" method which shut the door/window. In order to fix this a duplicate of the gameObject was made with everything stripped off of it apart from the box collider and the script with the box collider functions. I then took the box collider off of the original object and threw it into the duplicate making it the child of the duplicate. I then changed the methods in the script to work on the child element instead. As a result the door/window would open but the box collider would stay where it was. 

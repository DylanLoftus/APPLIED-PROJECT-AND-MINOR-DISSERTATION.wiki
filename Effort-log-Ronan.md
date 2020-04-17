**17-11-2019**
* Tried to host the Flask weather server on my Raspberry Pi as part of one of our goals for this week.
  * Had trouble setting up uWSGI, couldn't figure out how to get it working with a Python module (Swagger codegen for Flask creates a module) instead of just Python files.
  * May have to restructure the code to run without being ran as a module, or try something else.

**20-11-2019**
* After a few more hours of work, finally got the Flask weather server up and running on my Raspberry Pi. Used uWSGI and NGINX.
  * Here is an example of a request you can make for weather data from Met Éireann's weather station in Athenry: https://ronanstuff.strangled.net:53269/Ronan-H/weather-api/1.0.0/historical/athenry/0
* Spent a couple of hours working on a temperature system for the unity part of the project. Each room's temperature now approaches the outside temperature every second, depending on how many walls are exposed to the outside. Opening windows speeds up the temperature exchange for that room. Temperatures should equalize between rooms next.


**21-11-2019**
* Added another resource type to the swagger server: now you can get a specific hour of data from a WeatherHistory set (historical/athenry/0/**0** -> 1st DataPoint from Athenry's 1st set of data, for example). This should be useful later on when we want to stream live weather data from a real temperature sensor into the database, or straight into the game through the server.
 * Ran into a strange issue while doing this: I tried to put the reference to the mongo database outside the resource handling functions (get_weather_history etc) so that Flask would connect to the mongo database only once when it started up, and not on every request. This worked when I ran the server using **python3 app.py**, but did not work when running through **uWSGI/NGINX**. It took me a while to figure out what was going on but I worked around this issue in the end by having a reference *mongo = None* outside the functions, and only initializing it inside the functions if it was None (effectively initializing it only once, on the first request).
 * For future reference, generating new swagger codegen after making changes to the OpenAPI spec and reworking it back into the server code isn't too bad (in this case adding an extra function to user_controllers.py, and overwriting the swagger.yaml file), as long as nothing weird happens like what happened above.

**25-11-2019**
* Got a certificate from LetsEncrypt so that the weather server can run using HTTPS, so that the game works on Android when using Google Cardboard VR. We're still having issues with that though even after enabling HTTPS on the server.
* Added temperature exchange between rooms. Did this by giving doors a reference to the rooms on either side, and then looping through all the doors in the simulation and exchanging the temperature between the two rooms (taking away heat from the warmer room and transferring it into the cooler room). This is similar to how each room's temperature approaches the temperature outside, except the outside temperature did not get affected.
* This means that each room has a reference to all rooms connected to it, and each door has the same. Right now I'm not sure if the side of these connections matters. Should each room have a reference roomNorth, roomSouth, ..., or is an array of rooms OK? For now, the direction isn't needed, but maybe in the future when we might have rooms be modular, we may need the 4 references.
* Similar to rooms transferring heat to the outside based on the number of exposed walls and whether the window is open or not, heat always transfers between rooms, but transfers faster if the door between them is open.
* So now, you can walk around and open some windows and doors, and see the heat transfer around the house.

**28-11-2019**
* Prepared for our demo at DXC by switching to a more interesting weather dataset and adjusting the temperature colour gradient of the floors. (not much work in this)

**1-12-2019**
* [Wrote some user stories](https://github.com/DylanLoftus/APPLIED-PROJECT-AND-MINOR-DISSERTATION/wiki/User-story-ideas) for the project, recommended by Indy (DXC). These may not end up being directly used in the project, but it's a start for figuring out how they're used.
* Created two Github issues. I think Github issues could be a useful part of managing our project.

**3-12-2019**
* Spent some time trying to figure out how to build and run the project on Android.
* Used Android Studio to debug [this issue](https://github.com/DylanLoftus/APPLIED-PROJECT-AND-MINOR-DISSERTATION/issues/7). Discovered that the issue is to do with JSON deserialization rather than the web request part. Should be an easy enough fix.
* Total time spent on those two things was 1-2 hours.

**5-12-2019**
* Fixed the deserialization issue mentioned above by switching from using Newtonsoft's Json.NET to Unity's built in JsonUtility class. It didn't work immediately after switching, I had to adjust the WeatherForecast/DataPoint classes slightly.
* Added radiators. I hadn't created any 3D objects in Unity before, but it wasn't too difficult since I had the objects Dylan made to make up the room prefab as a reference. Can turn these on and off in the same way as opening the doors/windows. Adds heat to the room each update when they're on.
* Added a ceiling to the house as this was joked about at HP when we did our demo last week. Disabled lighting/shadows so the house isn't so dark with the roof. May need to revise this later.
* Added basic movement so we can use the simulation properly using our smartphones and our Google cardboards. You just move in the direction your looking when you press the button (which just touches the screen). Tried to implement collision detection on the player so they cant fly through things but this caused some issues (eg. when you press the button to fly through an open door, you move but then the door closes because you clicked)
* Fixed NaN value in Athenry data set 10, in the repo files and on mLab (took very little time to do this)
* Total time spent on the project today was about 2.5 hours.

**13-01-2020**
* Spent about an hour following [this](https://youtu.be/kWhOMJMihC0) tutorial to create a basic minimap for the simulation. The goal is to show the user the full status of the house (room temps, doors being opened/closed, etc) at all times. There's still more work to be done here, such as rotating the minimap as the player turns, showing actual temperature values on the minimap, and making it look nicer.

**15-01-2020**
* Took some time today, approximately 1-2 hours, to plan out how the real life IoT temperature sensor streaming could work. Wrote out some reasons for why I think gRPC could be a useful framework for this. Wrote out a rough draft of the service definition (.proto file).
* Thought about how making the connection from the unity simulation on a PC or the Oculus quest for example to the sensor on the Raspberry Pi may be troublesome.

**16-01-2020**
* Spent some time, perhaps 1-2 hours again, making improvements to how the door, radiator, and window left click action works. Also increased the ranges that the player can interact with these objects.
* Fixed other small bugs and inconsistencies related to doors/windows/radiators.

**28-01-2020**
* Tried for about an hour and a half to get an IoT, Raspberry Pi fit out with various sensors from the college, up and running. Can't seem to get past the boot screen, seems like the installation of Windows 10 IoT that's already installed on it may be corrupted? May have to get permission to wipe it and reinstall to get it working.

**30-01-2020**
* Spent about 1.5 to 2 hours adding more UI to the game which shows the player what the timestamp of the current weather they're experiencing is, and a progress bar to show how far along in the simulation they are.
* Ran into issues using TextMeshPro, where the style of the text I was working on seemed to effect the style of the text in all the other areas in the game where TextMeshPro was used. Eventually figured it out (by creating separate preset files).
* Ran into even more issues with git, as Dylan happened to be working on the modular rooms part of the project at the same time. Struggled to fix conflicts in the SampleScene.unity file. Also, I think I forgot to save unity after making the progress slider so I had to redo that from scratch. Overall ran into a lot of issues today just trying to do something fairly straightforward.

**3-02-2020**
* Spent about 2-3 hours today working on the UI for the game. Added text overlay to show the outside temperature, which didn't take long at all having done the other UI text already.
* Started working on a way for the user to choose the weather data set to use going into the simulation.
  * Started by adding another resource to the REST API, *GET /historical*, which retrieves a list of all the available historical data sets in the database.
  * The idea is that these can be pulled from the server at the start of the simulation, and the user can pick one (eg. user picks **athenry** data set **12**, because they want the simulation to start on **13-nov-2012 17:00**. In the associated script, the link from that **WeatherHistoryListing** is used to load the weather data (**https://ronanstuff.strangled.net:53269/Ronan-H/weather-api/1.0.0/historical/athenry/12**).
  * Creating a "meta" resource that picks pieces of information from a data set to describe it to the user avoids the alternative of having to send the user all the data form every single data set (which could be huge)
  * This endpoint improves the "RESTfulness" of the API by making use of discoverability and HATEOAS
  * Today, I updated the OpenAPI spec and implemented the get_historical method on the Flask server to provide a listing of weather data sets. The next step is to create the UI in Unity to allow the user to choose a data set.

**4-02-2020**
* Spent a few hours today adding the weather selection scene, as mentioned above.
* Did this using UI elements including ScrollView, ContentSizeFitter and VerticalLayoutGroup. Took a very long time to get the list of button options to display the way I wanted them to (although they still don't look great). It was mainly the fact that the UI content was dynamically added based on content from the Flask server that made it so problematic.
* After a few hours of tinkering though, the user can now choose from a list of weather data sets (based on their description: area, starting timestamp, length, etc), and the data set gets loaded into the simulation.

**9-02-2020**
* Created an abstract class for Door, Window, and Radiator scripts, which had common code for player interactions. This was my first time making use of inheritance and abstract classes in C#, but it's very similar to Java so it only took about 20 minutes to refactor the code.

**15-02-2020**
* Spent a couple of hours working on the temperature simulation (particularly equalisation) for Dylan's modular scene. Turned out to be quite intricate: rooms have an adjacency list of rooms, doors have an adjacency list of rooms, and the game manager has a list of all rooms. These all have to be updated on the fly at runtime for the modular scene. This includes the fact that if room A is north of room B, then room B is south of room A (that's two references for one adjacency, not one).

* Eventually ran into a *NullReferenceException* when a room tried to access it's GameManager instance. After a lot of confusion and searching for answers online, it turned out that the Hallway's Room script had been disabled in the scene. After solving this issue, the temperatures in the rooms seem to be simulated and equalise, so at this point most of the work for this has been done.

**17-02-2020**
* Spent another 3 hours working on the temperature simulation/equalisation for the modular scene. Once again, I found the management of Room/Door adjacency references to be very intricate and messy. Slowly but surely though, I ironed out most of the bugs and issues, and now the modular scene temperature simulation seems to work pretty effectively.

* Interestingly, temperatures do not equalise between solid walls in the modular scene. This is because in the SampleScene, which had fixed rooms, all adjacent rooms were connected by a door, so to simplify the code, equalisation between rooms was done by looping over each door and exchanging the heat between the adjacent rooms. If this project as a whole was planned more carefully, the temperature simulation could have been written in a way that allows it to work exactly the same in the modular scene. Now though, the temperature simulation code will have to be rewritten or at least restructured to allow for this feature. I made a github issue about this, as I have done with other bugs and enhancement ideas, to make it easier to keep the project on track.

**19-02-2020**
* Fixed radiator collision boxes on the modular scene. One of the radiators in each room had a collision box that extended into the room next to it, creating a bug where the player could accidentally turn on the radiator in the adjacent room. Only took a couple of minutes to move the collision box.

* Ended up spending 1-2 hours merging a gitignore file kindly provided to us by Ed from DXC after I asked for help in managing the Unity project on git, with our own gitignore. The reason this took so long was because things got a bit messy while trying to untrack all the newly gitignored files (there weren't too many, actually). I created a new branch to experiment with this and make sure that the project wouldn't break for Dylan whenever he tries to pull these changes. When I was happy enough that everything was OK I merged the branch into master.

**22-02-2020**
* Spent about an hour and a half working on the project. Began working on the gamification aspect of the game, as we discussed in our meetings. After the modular scene is fully working the way it's supposed to after the addition of the L hallways, the gamification part should be the last feature that's added before we start to clean up, refactor, and finalize the project.

* The first step for gamification was to have a way of knowing which room the player is in at all times, so that the player's comfort value can reflect the temperature they're experiencing. This was surprisingly easy, I just added a room sized BoxCollider to every room and looped over the rooms to check which one was colliding with the player.

* The next step was to add the player's comfort value and money to the UI, and to update these values every simulation step inside the GameManager. Then, I implemented a simple formula to change the player's comfort value to reflect the temperature of the room they're in. Essentially, 18 degrees Celsius is the "optimal" temperature. The further away the temperature the player is experiencing is from this value, the more the player's comfort will decrease over time. The player's comfort value also restores itself back up to 100% if the player is experiencing close to optimal temperatures.

* The next step for gamification is to do something with money (eg. radiators cost money to run every hour).

**23-02-2020**
* Spent a huge amount of time working on the project today, at least 5 hours, although I made some mistakes using git so some of the work I put in today was essentially wasted.

* Introduced gamification mechanics on a separate branch, purposely several commits behind master since the modular scene on the latest commit on master was a bit messy and I wanted to avoid making things worse. Added money which depletes over time for each radiator the player is using, with radiators cutting off past a certain temperature (shown by them turning yellow), and player comfort, which reflects the temperature of the room they are currently in. This all went smoothly.

* Decided to try to clean up the Instantiator class and fix some of its issues (the Instantiator class is the logic behind the modular scene). After 2 hours of refactoring and bug fixing, it turned out I was one commit behind master, where Dylan had already fixed a lot of the issues I thought still needed fixing. There were far too many merge conflicts to incorporate my changes, so I decided to forget about that branch and just redo any changes that were still relevant past the head commit on master. Learned a very tough lesson about pulling changes before working on a project!

* At this point, Dylan also helped clean up the Instantiator class. Once most of the bugs were fixed and the class refactored, I began re-implemementing the temperature logic on the modular scene. This time I created functions and a separate class for wiring rooms together to keep things tidy.

* Once the temperature logic was working in the modular scene, finally I merged the gamification branch to another branch, fixed the merge conflicts, integrated the new UI elements into the modular scene UI, and merged that branch into master. Once again, at one point I forgot to pull on master after merging a branch, so again I had to redo some work, but at least this time it wasn't too much. It was a very frustrating day, mostly because of my own mistakes in using version control, but in the end everything is working and there are significantly more features implemented.

**29-02-2020**
* Spent about an hour and a half making the simulation run in real time, instead of updating every second. This involved moving the game logic loop into the Update method, so it's runs every frame. Any method that did things based on one second of time (e.g. player comfort update, temperature exchange, etc) needed to take into account how much time had passed since the last update (*Time.deltaTime*), but for the most part it just involved multiplying something by that number, making sure the time unit is correct (minutes/seconds/hours).

* Spent another 1-2 hours doing a few different jobs: splitting up the weather data sets so that each data set starts at 9am, reworked player comfort, and tried to stop the light and shadows from rending on the minimap using culling masks but I cuoldn't figure out how to do it right.

**05-03-2020**
* Spent about half an hour making it so that radiators have to warm up when they're switched on, and cool down when they're switched off. Moved some of the radiator logic from the GameManager script to the Room and Radiator scripts, which I think is better.

**11-03-2020**
* Spent somewhere between half an hour to an hour adjusting the materials and lighting used to make the house look less reflective, but still be well lit. I think it looks better now.

**06-04-2020**
* Spent about an hour and a half making it so that rooms and hallways reset when they've been cloned. This was slightly trickier than I thought it would be, because various things in the room need to be reset in different ways (e.g. deactivate window, rotate window to 0, deactivate radiator, etc), and there was some trouble in the order that Unity does things. Switching *Start()* to *Awake()* in some scripts like Room fixed the issue, though.
* Also normalized the player movement, so that the player doesn't move faster when moving diagonally, which feels unnatural. A lot of the remaining work we do on the project will probably be things like this, as we polish it up for its due date in just a few days time.

**08-04-2020**
* Spent about half an hour on another branch separating out the layers so that the player can't see text that's supposed to only render on the minimap.
* Started adjusting the L hallway so that the models don't overlap. As I was doing this, I noticed that Dylan also fixed the above issue in more or less the same way on master. We've agreed to discuss what we're going to work on in the future and also just not work on the project at the same time from now on, to avoid doing this again.

**17-04-2020**
* Spent a few hours working on the project today.
* Redid some of the work mentioned above, moving and scaling some of the walls and ceilings so that they don't overlap. Also replaced some walls made up of multiple parts with a single part. Walls broken up like this were left over from the old placements of the side rooms off of the L hallways.
* Experimented with the lighting, and lightmaps. I adjusted the spotlights in the rooms and baked their light, which looks better and I think should make the game run more efficiently. The light is also spread out a lot better, and the dark patches in the house are looking nice and bright now. I also made sure that the light from the sun still runs in realtime, so that the lighting levels change throughout the day, and the light can move and shine through the windows at different angles.
* Figured out that the reason the ceilings in the rooms were tinted blue and seemed to oddly change with the day/night cycle. It's because the blue moonlight was shining up through the floor and onto the ceilings. Just disabled the moon light for now.
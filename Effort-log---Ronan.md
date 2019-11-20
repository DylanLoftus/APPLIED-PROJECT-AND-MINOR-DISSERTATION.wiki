**17-11-2019**
* Tried to host the Flask weather server on my Raspberry Pi as part of one of our goals for this week.
  * Had trouble setting up uWSGI, couldn't figure out how to get it working with a Python module (Swagger codegen for Flask creates a module) instead of just Python files.
  * May have to restructure the code to run without being ran as a module, or try something else.

**20-11-2019**
* After a few more hours of work, finally got the Flask weather server up and running on my Raspberry Pi. Used uWSGI and NGINX.
  * Here is an example of a request you can make for weather data from Met Éireann's weather station in Athenry: http://ronanstuff.strangled.net:53269/Ronan-H/weather-api/1.0.0/historical/athenry/0
* Spent a couple of hours working on a temperature system for the unity part of the project. Each room's temperature now approaches the outside temperature every second, depending on how many walls are exposed to the outside. Opening windows speeds up the temperature exchange for that room. Temperatures should equalize between rooms next.
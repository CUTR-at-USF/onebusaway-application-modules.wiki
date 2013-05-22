The following two sections discuss the details of real-time transit information interfaces provided by  the software behind the [OneBusAway Tampa deployment](https://github.com/CUTR-at-USF/onebusaway-application-modules/wiki).  This documentation would traditionally be hosted in a "Developer Page" for HART when in production use.

**NOTE** - In Tampa we are currently conducting a research experiment to see how real-time transit affects transit riders.  As part of this, 200 riders in the experiment have access to real-time info, and 200 do not.  We will compare the experiences of the riders at the end of the research project.

**Please do NOT launch any public-facing application using these interfaces prior to June 1st, 2013 without contacting Sean Barbeau (barbeau@cutr.usf.edu) first!**  We do not want to affect the experience of riders in the study without access to real-time info before the end of the study.

## GTFS-realtime feed

A GTFS-realtime contains a snapshot of the real-time status of the entire system.  Typically, this interface is used by other servers to retrieve data for all routes and buses.  See the [GTFS-realtime spec](https://developers.google.com/transit/gtfs-realtime/) for more documentation on the GTFS-realtime format.

We offer two types of GTFS-realtime feeds for HART data:

1. **Trip Updates Feed**
  * Applications should access this feed at the URL `http://onebusaway.forest.usf.edu:8088/trip-updates` to retrieve the file in [Protocol Buffer format](https://developers.google.com/protocol-buffers/), which is the default GTFS-realtime format that would be consumed by applications.
  * A plain-text version can be seen at `http://onebusaway.forest.usf.edu:8088/trip-updates?debug`, for debugging purposes only (should NOT be used by apps).
 
2. **Vehicle Positions Feed**
  * Applications should access this feed at the URL `http://onebusaway.forest.usf.edu:8088/vehicle-positions` to retrieve the file in [Protocol Buffer format](https://developers.google.com/protocol-buffers/), which is the default GTFS-realtime format that would be consumed by applications.
  * A plain-text version can be seen at `http://onebusaway.forest.usf.edu:8088/vehicle-positions?debug`, for debugging purposes only (should NOT be used by apps).

See more details on the Tampa GTFS-realtime feed implementation on the [project wiki](https://github.com/CUTR-at-USF/HART-GTFS-realtimeGenerator/wiki).

## OneBusAway REST Application Programming Interface (API)

The OBA REST API is used to retrieve targeted real-time information for a specific bus stop or route.  Typically this interface is used by mobile apps to retrieve information about a specific bus stop or route that the mobile app user has requested.

See the [OBA REST API documentation](http://developer.onebusaway.org/modules/onebusaway-application-modules/current/api/where/index.html) for more information.

Before mobile apps can use this interface, they must request a API key from the Tampa OneBusAway administrators.  See the [OBA Tampa API Service](http://onebusaway.forest.usf.edu/onebusaway-webapp/p/OneBusAwayApiService.action) page for information on how to request an API key.

The base URL for the Tampa REST API is:

`http://onebusaway.forest.usf.edu/api/`

We recommend you use the JSON format for API responses, instead of XML.

An example request to retrieve all transit agencies that this OBA instance covers formatted via JSON is:

`http://onebusaway.forest.usf.edu/api/api/where/agencies-with-coverage.json?key=ADD_YOUR_KEY_HERE`

...where ADD_YOUR_KEY_HERE is replaced by the API key you receive from OBA Tampa administrators.

An example request to retrieve estimated arrival information for bus stop ID 3105 formatted via JSON is:

~~~
http://onebusaway.forest.usf.edu/api/api/where/arrivals-and-departures-for-stop/Hillsborough%20Area%20Regional%20Transit_3105.json?key=ADD_YOUR_KEY_HERE
~~~

...where ADD_YOUR_KEY_HERE is replaced by the API key you receive from OBA Tampa administrators.

## HART GTFS data

All IDs (tripIDs, stopIDs, etc.) for the above real-time data match with HART's static GTFS data.  You can download HART's GTFS data from a link on [HART's Developer Page](http://gohart.org/developers/).  Check out the [GTFS Reference page](https://developers.google.com/transit/gtfs/reference) for more info on GTFS format.
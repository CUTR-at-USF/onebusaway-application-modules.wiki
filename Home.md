This is project is OneBusAway software modified for a Tampa, FL deployment.

If you're looking for the main OneBusAway project, please see the [OneBusAway Application Suite wiki](https://github.com/OneBusAway/onebusaway-application-modules/wiki).

## OneBusAway Tampa Website

You can find the active OneBusAway instance for Tampa, FL at http://www.usf.edu/onebusaway.

## System architecture

<img src="https://github.com/CUTR-at-USF/onebusaway-application-modules/wiki/OBA_Tampa_System_Architecture.png" width="816" height="488" align=center title="OneBusAway Tampa System Architecture"/>

The OBA Tampa deployment consists of the following components:

* OneBusAway (onebusaway-application-modules - this Github project)
* [GTFS-realtime feed software](https://github.com/CUTR-at-USF/HART-GTFS-realtimeGenerator/wiki) - retrieves real-time transit data from HART's AVL system and formats it into GTFS-realtime format
* MySQL Database Server- holds user account information, as well as a cache of transit data
* XWiki Server - contains the text and images used in the OneBusAway desktop web interface

The following sections discuss the specific technical details and instructions for deploying and maintaining the above components of the OBA Tampa software system.  At the bottom of the page, we include details for available third-party application programming interfaces (APIs), and well as details on available third-party apps.

## Deployment Instructions - For the OBA Tampa team

**Note:** if you're testing new OBA webapps on your local PC using the CUTR-at-USF OBA code (i.e., this Github project), you must use the full machine name of your USF computer (e.g., USF111111.cutr.usf.edu), and not localhost, when testing from a browser.  This is because the Google Maps API used in OBA is restricted to servers running in the *.usf.edu domain.  To change the valid domains for the Google Maps API key, have someone with credentials change this in the [Google API console](https://code.google.com/apis/console/).

To deploy new WAR files to OBA Tampa server, use the code in this Github repository and the data-sources.xml files [here](https://docs.google.com/open?id=0B8oU647elPShaU9fSDJmR3U5bmM) (note that you'll need to replace the text `<usernameGoesHere>` and `<passwordGoesHere>` with the actual username/password credentials for MySQL in all 3 files).  You'll need to rename each of the XML files to just `data-sources.xml` and put in the respective project `/src/main/resources folders`.

Then, build the projects using the instructions at the primary [OBA Developer Installation page](https://github.com/OneBusAway/onebusaway-application-modules/wiki/Developer-Guide) (be sure to follow the instructions for building the Google Web Toolkit components).

For the onebusaway-transit-data-federation webapp, onebusaway-api-webapp, and the onebusaway-webapp projects, you'll need to right-click on each and do "Export->WAR file".  Select a place to save the WAR file on your local computer, and select the option to "Optimize for Tomcat v6".

Remote desktop into `onebusaway.forest.usf.edu`.

Stop the Tomcat server by right-clicking on the `OneBusAway - Tomcat port 80` icon in the lower-right hand corner of the screen and then clicking `Stop service`.  Wait for the service to stop.

Delete the current WAR files and folders for onebusaway-transit-data-federation webapp, onebusaway-api-webapp, and the onebusaway-webapp from the server directory `C:\Program Files\Apache Software Foundation\Tomcat 6.0\webapps`.  Place the 3 new WAR files in this directory, and then re-start Tomcat by right-clicking on the `OneBusAway - Tomcat port 80` icon in the lower-right hand corner of the screen and then clicking `Start service`.  This may take several minutes for the server to initialize and the website to come back up.  If 10 minutes or more have passed without a response, please check the Tomcat error log at `C:\Program Files\Apache Software Foundation\Tomcat 6.0\logs`.

### Adding real-time data (GTFS-realtime Feed)

We're using our [HART-GTFS-realtime-Generator software](https://github.com/CUTR-at-USF/HART-GTFS-realtimeGenerator/wiki) to make HART's AVL data available to OBA via a GTFS-realtime feed.  This software also runs on the same server `onebusaway.forest.usf.edu`, but uses an embedded [Jetty](http://jetty.codehaus.org/jetty/) web server running on port 8088.

To deploy a new version of the HART-GTFS-realtime-Generator software, the following two updated files should be placed in the `C:\OneBusAway\GTFS-realtimeGenerator\application` folder on the server:

* [*cutr-gtfs-realtime-hart-1.0.0.jar*](https://github.com/CUTR-at-USF/HART-GTFS-realtimeGenerator/blob/v1.0.0/target/cutr-gtfs-realtime-hart-1.0.0.jar) - Java file that contains the HART-GTFS-realtime-Generator software (file name and link to file on Github will depend on version number)
* *cutr-gtfs-realtime-hart-autorun.bat* - batch file that configures and starts the HART-GTFS-realtime-Generator software (The .bat file executes the cutr-gtfs-realtime-hart-1.0.0.jar file) (note that when a version number changes, you need to update this bat file to point to the new JAR file name).

Currently, `cutr-gtfs-realtime-hart-autorun.bat` is executed on server startup via a Windows Task "GTFS-realtime".

You should be able to see the GTFS-realtime feed in plain text format by visiting the below two links:

* *http://onebusaway.forest.usf.edu:8088/trip-updates?debug* - For estimate arrival time updates
* *http://onebusaway.forest.usf.edu:8088/vehicle-positions?debug* - For vehicle positions

### XWiki Server

All OBA Tampa desktop browser website content (e.g., text, images, etc.) is managed through an XWiki instance ([XWiki Enterprise 4.2](http://enterprise.xwiki.org/xwiki/bin/view/Main/Download)) running on onebusaway.forest.usf.edu on port 8081.  It is installed to the location `C:\OneBusAway\XWiki\XWiki_Enterprise_4.2`, and can be started by double-clicking on the file `start_xwiki.bat`, and can be stopped by double-clicking on the file `stop_xwiki.bat`.  `start_xwiki.bat` can be edited to change the port number if needed.  

Currently, `start_xwiki.bat` is executed on server startup via a Windows Task "XWiki".

NOTE: if the XWiki port number is changed, the OBA-webapp data-sources.xml file will also need to be changed and redeployed to point to the new port number.

### Database Server

We are currently using [MySQL Community Server](http://www.mysql.com/downloads/) (installed via the MySQL Installer for Windows)) as a database server for all user account info and the transit data cache, running on the onebusaway.forest.usf.edu machine on port 3306.  This database server is only accessible locally from software running on onebusaway.forest.usf.edu, as port 3306 is not currently open in the firewall.  The MySQL server is set up to start via a Windows Service `MySQL-OneBusAway` that starts at Windows startup.

### Mobile App Server Configuration

For the OBA mobile apps to work with OneBusAway, the following keys must exist in the data-sources.xml file for the opentripplanner-api-webapp:

* **Android:** `v1_BktoDJ2gJlu6nLM6LsT9H8IUbWc=cGF1bGN3YXR0c0BnbWFpbC5jb20=`
* **iPhone:** `org.onebusaway.iphone`
* **Windows Phone 7:** `v1_C5+aiesgg8DxpmG1yS2F/pj2zHk=c3BoZW5yeUBnbWFpbC5jb20=`

These keys have been added to the OBA Tampa server instance.

Note that we are still working on a permanent solution to provide the Android app to Tampa OBA users (see the entry at the bottom of this page).  iPhone and Windows Phone 7 mobile apps currently aren't available for Tampa OBA users.  See [this page](https://github.com/OneBusAway/onebusaway-application-modules/wiki/Mobile-App-Design-Considerations) for more general mobile app configuration info.

## Maintenance Instructions - For the OBA Tampa team

### Updating OBA with new GTFS data

Every time HART updates their GTFS data, we need to follow the following steps:

1.  Delete any current files in the directory `C:\OneBusAway\bundle`.

2. Build the OBA graph with the new HART data on your computer
   * Put new HART GTFS data in the directory `C:\OneBusAway\HART_GTFS\HART_GTFS_fixed.zip`.
   * Execute `org.onebusaway.transit_data_federation.bundle.FederatedTransitDataBundleCreatorMain` in the OBA project [**onebusaway-transit-data-federation-builder**](https://github.com/CUTR-at-USF/onebusaway-application-modules/tree/master/onebusaway-transit-data-federation-builder) with the Program Arguments of `C:\OneBusAway\HART_GTFS\HART_GTFS_fixed.zip C:\OneBusAway\bundle` and VM arguments of `-Xmx4000m`.  This will produce new bundle files in the directory `C:\OneBusAway\bundle`.

3. Remote Desktop into the server onebusaway.forest.usf.edu

4. Right-click on the "OneBusAway - Tomcat 6 Port 80" icon in the status bar in the lower-right hand corner of the screen, and select "Stop Service."  This will stop the OBA service and the http://www.usf.edu/onebusaway website will not be available until the service is restarted.  You must wait for the service to completely stop, so Tomcat releases the lock on the old transit data files.

4. Copy all files from the directory `C:\OneBusAway\bundle` on your computer and paste them using Remote Desktop into the directory `C:\OneBusAway\bundle` on the server onebusaway.forest.usf.edu, overwriting the current files in that directory with the same file names.

3. In Remote Desktop on onebusaway.forest.usf.edu, right-click on the "OneBusAway - Tomcat 6 Port 80" icon in the status bar again, and select "Start Service."  This will start the OBA service and the http://www.usf.edu/onebusaway website should become available again with the newly loaded bundle data.

As of Nov. 13, 2012, there are errors with HART's public GTFS data ([see Issue #9](https://github.com/CUTR-at-USF/onebusaway-application-modules/issues/9)) which requires HART to send a special post-processed GTFS data file to the USF team before OBA can be updated, so the public GTFS data cannot be used to update OBA.  Therefore, Step #1 currently requires that a GTFS zip file be received from HART and manually placed in a directory so a bundle can be built.

### Creating OBA Service Alerts

If you're an admin user for the Tampa OBA instance, you can create "service alerts" via the OBA admin page that users of the OBA website and mobile apps will see when they access a page related to an affected route/stop.  

To access the OBA admin page Service Alerts management page, click [here](http://onebusaway.forest.usf.edu/onebusaway-webapp/admin/console/service-alerts!agency.action?agencyId=Hillsborough+Area+Regional+Transit).  You'll be prompted to login (use your ADMIN account) if you're not currently logged in.

You should now see options to:

* Create a Service Alert
* Remove ALL Service Alerts

**To create a Service Alert** - Click on "Create a Service Alert", and you'll be shown several fields where you can enter various information about the alerts, such as:

* Summary - (e.g., "Route 5 detour")
* Description - (e.g., "Route 5 is currently being detoured due to emergency construction")
* Reasons - List of a variety of reasons to pick from
* Severity - List of a variety of severity options to pick from

Enter the information you wish, and then click on the "Create" button.

Next, you'll need to specific what is affected by this alert.  OBA Tampa currently supports entering two types of alerts:

 1. System-wide alerts - this will be shown to all users, no matter what route/stop they are searching for transit information for
 2. Stop-specific alerts - this will be shown to users of the affected stop, when they search for information about that stop

To specify what is affected, click on the "Add Affects Clause" link.

* **To specify a system-wide alert** - Enter the text `Hillsborough Area Regional Transit` in the "Agency Id" box, and click the "Update Affects Clause" button.
* **To specify a stop-specific alerts** - Enter the text `Hillsborough Area Regional Transit` in the "Stop Id" box, followed by an underscore (`_`) and the stop ID.  For example, to specify a service alert for stop 3105, enter the text `Hillsborough Area Regional Transit_3105` in the "Stop Id" box.  Then, click the "Update Affects Clause" button.

To remove the alert, click the "Delete" link at the bottom of the service alert page.  To remove all alerts, return to the main Service Alerts management page and click the "Remove ALL Service Alerts" link.

**KNOWN ISSUES** - For some reason, route-specific alerts are not working.  Additionally, if you return to the "Service Alerts" main management page after creating a stop-specific alert, it will not appear in the list of current service alerts.  Also, do not enter text in more than one "Affects Clause" field, or no alert will be created.

## Third party App Interfaces

There are two interfaces provided by the software deployed on the server onebusaway.forest.usf.edu that can be used by 3rd party apps to retrieve real-time transit information:

1. GTFS-realtime feed
2. OneBusAway REST API

The following two sections discuss the details of these interfaces.  This documentation would traditionally be hosted in a "Developer Page" for HART when in production use.

### GTFS-realtime feed

A GTFS-realtime contains a snapshot of the real-time status of the entire system.  Typically, this interface is used by other servers to retrieve data for all routes and buses.  See the [GTFS-realtime spec](https://developers.google.com/transit/gtfs-realtime/) for more documentation on the GTFS-realtime format.

We offer two types of GTFS-realtime feeds for HART data:

1. **Trip Updates Feed**
  * Applications should access this feed at the URL `http://onebusaway.forest.usf.edu:8088/trip-updates` to retrieve the file in [Protocol Buffer format](https://developers.google.com/protocol-buffers/), which is the default GTFS-realtime format that would be consumed by applications.
  * A plain-text version can be seen at `http://onebusaway.forest.usf.edu:8088/trip-updates?debug`, for debugging purposes only (should NOT be used by apps).
 
2. **Vehicle Positions Feed**
  * Applications should access this feed at the URL `http://onebusaway.forest.usf.edu:8088/vehicle-positions` to retrieve the file in [Protocol Buffer format](https://developers.google.com/protocol-buffers/), which is the default GTFS-realtime format that would be consumed by applications.
  * A plain-text version can be seen at `http://onebusaway.forest.usf.edu:8088/vehicle-positions?debug`, for debugging purposes only (should NOT be used by apps).

See more details on the Tampa GTFS-realtime feed implementation on the [project wiki](https://github.com/CUTR-at-USF/HART-GTFS-realtimeGenerator/wiki).

### OneBusAway REST Application Programming Interface (API)

The OBA REST API is used to retrieve targeted real-time information for a specific bus stop or route.  Typically this interface is used by mobile apps to retrieve information about a specific bus stop or route that the mobile app user has requested.

See the [OBA REST API documentation](http://developer.onebusaway.org/modules/onebusaway-application-modules/current/api/where/index.html) for more information.

Before mobile apps can use this interface, they must request a API key from the Tampa OneBusAway administrators.  See the [OBA Tampa API Service](http://onebusaway.forest.usf.edu/onebusaway-webapp/p/OneBusAwayApiService.action) page for information on how to request an API key.

The base URL for the Tampa REST API is:

`http://onebusaway.forest.usf.edu/onebusaway-api-webapp/`

We recommend you use the JSON format for API responses, instead of XML.

An example request to retrieve all transit agencies that this OBA instance covers formatted via JSON is:

`http://onebusaway.forest.usf.edu/onebusaway-api-webapp/api/where/agencies-with-coverage.json?key=ADD_YOUR_KEY_HERE`

...where ADD_YOUR_KEY_HERE is replaced by the API key you receive from OBA Tampa administrators.

An example request to retrieve estimated arrival information for bus stop ID 3105 formatted via JSON is:

~~~
http://onebusaway.forest.usf.edu/onebusaway-api-webapp/api/where/arrivals-and-departures-for-stop/Hillsborough%20Area%20Regional%20Transit_3105.json?key=ADD_YOUR_KEY_HERE
~~~

...where ADD_YOUR_KEY_HERE is replaced by the API key you receive from OBA Tampa administrators.

## Third party Mobile Apps

### OneBusAway Android app for Tampa

<img src="https://github.com/CUTR-at-USF/onebusaway-application-modules/wiki/Setting-OBA-Android-App-Server.png" width="240" height="426" align=right />

We are currently working with the developer of the original OneBusAway Android app in Seattle, WA to make this app available in Tampa by [supporting multiple "regions"](https://github.com/paulcwatts/onebusaway-android/tree/feature/MultiRegion).  However, this app isn't yet available to the public and is still undergoing testing.

In the meantime, Tampa OneBusAway users can follow these steps to get the existing OneBusAway Android app on Google Play to work in Tampa on any Android phone:

1. Download the current OneBusAway app from [Google Play](https://play.google.com/store/apps/details?id=com.joulespersecond.seattlebusbot)
2. Start the app, hit the Menu key, Tap on “Help->Preferences->OneBusAway API Server”
3. In the dialog that pops up, delete the current text, and enter `onebusaway.forest.usf.edu/onebusaway-api-webapp`.  See the screenshot to the right for how this screen should look on your phone.
4. Tap Ok, and then hit the “Back” button to return to the main map screen in OBA app.

This should point the app at our Tampa OBA server.  If you tap on the "My Location" icon, you should see buses on the map in Tampa, and be able to see estimated arrival times when tapping on each bus.
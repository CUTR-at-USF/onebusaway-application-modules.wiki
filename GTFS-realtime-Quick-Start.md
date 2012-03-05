The OneBusAway application suite makes it easy to integrate [GTFS](https://developers.google.com/transit/gtfs/) and [GTFS-realtime](https://developers.google.com/transit/gtfs-realtime/) data into a unified bundle that can power webapps, mobile apps through a REST API, SMS and phone interface, and large displays.  In this tutorial, we'll show you how you can be up and running in five minutes with your data and OneBusAway.

## Getting the Quick-Start Bundle

The first step is to download the latest Quick-Start bundle.  Check out the current Quick-Start Bundle page:

[Quick-Start Bundle](http://developer.onebusaway.org/modules/onebusaway-application-modules/current/guides/quickstart-guide.html)

and download a bundle.  If you are just interested in using the [OneBusAway REST API](http://developer.onebusaway.org/modules/onebusaway-application-modules/current/api/where/index.html) to power a mobile app, download the API-only bundle.  If you are interested in using all the features of OneBusAway, download the full bundle.  In our example, we'll use the API-only webapp.

## Getting the Data

To run the quick-start, you will need both a [GTFS](https://developers.google.com/transit/gtfs/) feed and a [GTFS-realtime](https://developers.google.com/transit/gtfs-realtime/) feed.  For our quick-start, we'll use [BART's GTFS feed](http://www.bart.gov/schedules/developers/gtfs.aspx) and [BART's GTFS-realtime feed](http://www.bart.gov/schedules/developers/gtfs-realtime.aspx).

## Building the Bundle

To build the bundle, run the following:

~~~
java -jar onebusaway-quickstart-assembly.war -build path/to/gtfs.zip path/to/created-transit-bundle
~~~

## Running the Application Suite

To run the application suite:

~~~
java -jar onebusaway-quickstart-assembly.war \
 -webapp \
 -gtfsRealtimeAlertsUrl=http://www.bart.gov/dev/gtrtfs/alerts.aspx \
 -gtfsRealtimeTripUpdatesUrl=http://www.bart.gov/dev/gtrtfs/tripupdate.aspx \
 path/to/created-transit-bundle
~~~

This specifies that GTFS-realtime alerts and trip-updates should be pulled from the BART GTFS-realtime feeds.  If everything goes well, you can now start making calls to the [OneBusAway REST API](http://developer.onebusaway.org/modules/onebusaway-application-modules/current/api/where/index.html).  Here are a few examples:

### Agencies With Coverage

Retrieve the set of agencies and the geographic extents using the [agencies-with-coverage](http://developer.onebusaway.org/modules/onebusaway-application-modules/current/api/where/methods/agencies-with-coverage.html) method:

[http://localhost:8080/api/where/agencies-with-coverage.xml?key=TEST](http://localhost:8080/api/where/agencies-with-coverage.xml?key=TEST)

~~~
<response>
  <version>2</version>
  <code>200</code>
  <currentTime>1330944784228</currentTime>
  <text>OK</text>
  <data class="listWithReferences">
    <references>
      <agencies>
        <agency>
          <id>BART</id>
          <name>Bay Area Rapid Transit</name>
          <url>http://www.bart.gov</url>
          <timezone>America/Los_Angeles</timezone>
          <privateService>false</privateService>
        </agency>
        ...
      </agencies>
    </references>
    <list>
      <agencyWithCoverage>
        <agencyId>BART</agencyId>
        <lat>37.78813431035</lat>
        <lon>-122.1847165965</lon>
        <latSpan>0.46160005649999647</latSpan>
        <lonSpan>0.5687281550000023</lonSpan>
      </agencyWithCoverage>
      ...
    </list>
    <limitExceeded>false</limitExceeded>
  </data>
</response>
~~~

### Routes For Agency

Retrieve the set of routes associated with a particular agency using the [routes-for-agency](http://developer.onebusaway.org/modules/onebusaway-application-modules/current/api/where/methods/routes-for-agency.html) method:

[http://localhost:8080/api/where/routes-for-agency/BART.xml?key=TEST](http://localhost:8080/api/where/routes-for-agency/BART.xml?key=TEST)

~~~
<?xml version="1.0"?>
<response>
  <version>2</version>
  <code>200</code>
  <currentTime>1330944967504</currentTime>
  <text>OK</text>
  <data class="listWithReferences">
    <references>...</references>
    <list>
      <route>
        <id>BART_08</id>
        <longName>MILLBRAE-DALY CITY TO RICHMOND</longName>
        <type>1</type>
        <url>http://www.bart.gov/schedules/bylineresults.aspx?route=8</url>
        <color>ff0000</color>
        <agencyId>BART</agencyId>
      </route>
      <route>
        <id>BART_07</id>
        <longName>RICHMOND TO DALY CITY-MILLBRAE</longName>
        <type>1</type>
        <url>http://www.bart.gov/schedules/bylineresults.aspx?route=7</url>
        <color>ff0000</color>
        <agencyId>BART</agencyId>
      </route>
      ...
    </list>
    <limitExceeded>false</limitExceeded>
  </data>
</response>
~~~

### Stops for Location

Retrieve the set of stops near a location using the [stops-for-location](http://developer.onebusaway.org/modules/onebusaway-application-modules/current/api/where/methods/stops-for-location.html) method:

[http://localhost:8080/api/where/stops-for-location.xml?key=TEST&lat=37.785045&lon=-122.407049](http://localhost:8080/api/where/stops-for-location.xml?key=TEST&lat=37.785045&lon=-122.407049)

~~~

<?xml version="1.0"?>
<response>
  <version>2</version>
  <code>200</code>
  <currentTime>1330945230362</currentTime>
  <text>OK</text>
  <data class="listWithRangeAndReferences">
    <references>...</references>
    <list>
      <stop>
        <id>BART_MONT</id>
        <lat>37.7893359611</lat>
        <lon>-122.401485489</lon>
        <name>Montgomery St. BART</name>
        <code>MONT</code>
        <locationType>0</locationType>
        <routeIds>
          <string>BART_12</string>
          <string>BART_06</string>
          ...
        </routeIds>
      </stop>
      <stop>
        <id>BART_POWL</id>
        <lat>37.7849710021</lat>
        <lon>-122.407012285</lon>
        <name>Powell St. BART</name>
        <code>POWL</code>
        <locationType>0</locationType>
        <routeIds>
          <string>BART_12</string>
          <string>BART_06</string>
          ...
        </routeIds>
      </stop>
    </list>
    <limitExceeded>false</limitExceeded>
    <outOfRange>false</outOfRange>
  </data>
</response>
~~~
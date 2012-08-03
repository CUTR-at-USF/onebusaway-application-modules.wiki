While OneBusAway can work with just static schedule data, all the most interesting features require real-time transit information.  Below is information about the various real-time data formats that OneBusAway supports.

# GTFS-realtime

We support [GTFS-realtime](https://developers.google.com/transit/gtfs-realtime/) out of the box, including support for trip updates, vehicle positions, and alerts. To add support, create a [GtfsRealtimeSource](https://github.com/OneBusAway/onebusaway-application-modules/blob/master/onebusaway-transit-data-federation/src/main/java/org/onebusaway/transit_data_federation/impl/realtime/gtfs_realtime/GtfsRealtimeSource.java) bean in your `data-sources.xml` file. Then specify URLs for the three different types of GTFS-realtime data as properties of the bean. 

Here is a full example:
~~~
<bean class="org.onebusaway.transit_data_federation.impl.realtime.gtfs_realtime.GtfsRealtimeSource">
  <property name="tripUpdatesUrl" value="http://url/to/gtfs-realtime/trip-updates" />
  <property name="vehiclePositionsUrl" value="http://url/to/gtfs-realtime/vehicle-positions" />
  <property name="alertsUrl" value="http://url/to/gtfs-realtime/alerts" />
  <!-- Optionally set the refresh interval - how often we query the URLs, in seconds (default=30) -->
  <property name="refreshInterval" value="30"/>
  <!-- Optionally configure the agency id we use to match incoming data -->
  <property name="agencyId" value="SomeAgencyId" />
  <property name="agencyIds>
    <list>
      <value>SomeAgencyIdA</value>
      <value>SomeAgencyIdB</value>
    </list>
  </property>
</bean>
~~~

You can additionally specify a *refreshInterval* that controls how often we query the URLs, in seconds. If you are deploying a multi-agency instance of OneBusAway, you may also need to specify the *agencyId* or *agencyIds* of the transit agency to associate the incoming GTFS-realtime data with. This allows you to define multiple incoming GTFS-realtime data-sources from different agencies in the same system.
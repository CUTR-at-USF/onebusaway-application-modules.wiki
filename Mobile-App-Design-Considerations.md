Interesting in creating a mobile app that uses [OneBusAway](https://github.com/OneBusAway/onebusaway-application-modules/wiki) for real-time transit data?  You're in the right place.

Before you start your own app, check out the existing open-source OneBusAway (OBA) apps to get ideas, and make sure you're not duplicating features that already exist:
 * [OneBusAway iPhone mobile app](https://github.com/OneBusAway/onebusaway-iphone/wiki)
 * [OneBusAway Android mobile app](https://github.com/paulcwatts/onebusaway-android)
 * [OneBusAway Windows Phone 7 mobile app](https://onebusawaywp7.codeplex.com/)

You might even want to contact the developers and see if you can pitch in to add new features to the existing apps.

## The Anatomy of OBA-related Transit APIs

We will refer to several different types of APIs in context of the OBA project, defined as following:
* [OBA Discovery APIs](http://developer.onebusaway.org/modules/onebusaway-application-modules/current/api/where/index.html) - a set of APIs used to "discover" the type of service available at an agency.  This is static (i.e. not realtime) data such as a list of all bus stops or all bus routes that an agency operates, based on the agency's [General Transit Feed Specification (GTFS)](https://developers.google.com/transit/gtfs/reference) data.  These APIs were first deployed as part of the initial Puget Sound OBA deployment, and are currently used by the above-mentioned open-source mobile OBA apps.  
  
  Here's a list of OBA Discovery APIs (but see the [REST API documentation]((http://developer.onebusaway.org/modules/onebusaway-application-modules/current/api/where/index.html)) for full details):
  * agencies-with-coverage - list all supported agencies along with the center of their coverage area
  * agency - get details for a specific agency
  * plan-trip - plan a trip (BETA - will likely be deprecated in future OBA interfaces.  Check out [OpenTripPlanner](https://github.com/openplans/OpenTripPlanner/wiki/) if you're interested in trip planning).
  * route-ids-for-agency - get a list of all route ids for an agency
  * route - get details for a specific route
  * routes-for-agency - get a list of all routes for an agency
  * routes-for-location - search for routes near a location, optionally by route name
  * schedule-for-stop - get the full schedule for a stop on a particular day
  * shape - get details for a specific shape (polyline drawn on a map)
  * stop-ids-for-agency - get a list of all stops for an agency
  * stop - get details for a specific stop
  * stops-for-location - search for stops near a location, optionally by stop code
  * stops-for-route - get the set of stops and paths of travel for a particular route
  * trip-details - get extended details for a specific trip
  * trip - get details for a specific trip


* [OBA Real-time APIs](http://developer.onebusaway.org/modules/onebusaway-application-modules/current/api/where/index.html) - a set of APIs used to retrieve the real-time state of the transit system (e.g., what time is the bus estimated to arrive at my stop?).  These APIs were first deployed as part of the initial Puget Sound OBA deployment, and are currently used by the above-mentioned open-source OBA apps.
  
  Here's a list of OBA Discovery APIs (but see the [REST API documentation]((http://developer.onebusaway.org/modules/onebusaway-application-modules/current/api/where/index.html)) for full details):
  * arrival-and-departure-for-stop - details about a specific arrival/departure at a stop
  * arrivals-and-departures-for-stop - get current arrivals and departures for a stop
  * cancel-alarm - cancel a registered alarm
  * current-time - retrieve the current system time
  * register-alarm-for-arrival-and-departure-at-stop - register an alarm for an arrival-departure event
  * trip-for-vehicle - get extended trip details for current trip of a specific transit vehicle
  * trips-for-location - get active trips near a location
  * trips-for-route - get active trips for a route

* [Mobile SIRI APIs](http://bustime.mta.info/wiki/Developers/SIRIIntro) - a set of APIs to retrieve real-time transit data (e.g., what time is the bus estimated to arrive at my stop?) that were ratified as an official ["Service Interface for Real Time Information (SIRI)"](http://www.kizoom.com/standards/siri/) standard by the [CEN European Committee for Standardization](http://www.cen.eu/cen/pages/default.aspx).  These APIs differ from the standard SIRI specification since the mobile SIRI API is designed to be REST-ful and supports Javascript Object Notation (JSON) encoding as well as XML encoding.  These APIs were first deployed as part of the MTA Bus Time deployment.

  Here's a list of Mobile SIRI APIs (but see the [MTA documentation](http://bustime.mta.info/wiki/Developers/SIRIIntro) for full details):
  * VehicleMonitoring: real-time information about one, many, or all vehicles tracked by the system.
  * StopMonitoring: real-time information about vehicles serving a particular stop.

Check out the [OneBusAway REST API documentation](http://developer.onebusaway.org/modules/onebusaway-application-modules/current/api/where/index.html) for information about the OBA Discovery APIs and OBA Real-time APIs.  If you're interested in the mobile SIRI API, check out MTA's Bus Time [SIRI API developer site](http://bustime.mta.info/wiki/Developers/SIRIIntro).  Note that the core OneBusAway project doesn't currently support a mobile SIRI interface, but we expect that a mobile SIRI interface will be added to the main OBA project in the future.

## Design Considerations

In general, we suggest using the JSON interfaces for OneBusAway.  JSON is a more compact representation of data than XML, and therefore more efficient.  This means less data sent over the wireless network and better battery life for a mobile phone.

Below are some pointers for developing OneBusAway apps on various mobile platforms.

### Android - Real-time mobile SIRI API - JSON format

While you can use any JSON processor, we suggest that you check out the [Jackson Java JSON-processor](http://jackson.codehaus.org/), or the [Spring for Android](http://www.springsource.org/spring-android) project, which can use Jackson for JSON parsing.

TODO - add info about POJOs and Jackson on Android, lack of support for JAXB, etc.

Note that the mobile SIRI API returns elements in PascalCase (i.e., first letter capitol), not camelCase (i.e., first letter lower-case).  You'll probably need to make adjustments in your JSON processor to take this into account.

In Jackson, you can use the [PropertyNamingStrategy](http://fasterxml.github.com/jackson-databind/javadoc/2.0.5/com/fasterxml/jackson/databind/PropertyNamingStrategy.html) in Jackson to support parsing JSON formatted with the PascalCase convention.

Check out [a simple demo open-source Java desktop project](https://github.com/CUTR-at-USF/SiriParserJacksonExample) that illustrates how to parse SIRI JSON responses using Jackson.

As you can see in the above demo project, you define a class that extends PropertyNamingStrategyBase and does a translation from camelCase to PascalCase:
~~~
public class PascalCaseStrategy extends PropertyNamingStrategyBase  {

    /**
     * Converts camelCase to PascalCase
     * 
     * For example, "responseTimestamp" would be converted to
     * "ResponseTimestamp".
     * 
     * This allows Jackson to expect the PascalCase version of the class
     * field and method names instead of the camelCase version.
     * 
     * @param input formatted as camelCase string
     * @return input converted to PascalCase format
     */
    @Override
    public String translate(String input) {
        // Replace first lower-case letter with upper-case equivalent
        return input.substring(0, 1).toUpperCase() + input.substring(1);
    }    
}
~~~
In your main JSON parsing code, you define an ObjectMapper, set it to use your custom PascalCaseStrategy, and then bind it to your SIRI POJOs.  The following is a Java desktop application showing a demonstration of the JSON parsing from a file (the file path is passed in via argument in main):
~~~
public static void main(String[] args) {

    //Get JSON example from file
    try {                   
        File file = new File(args[0]);

        ObjectMapper mapper = new ObjectMapper();

        mapper.configure(DeserializationFeature.UNWRAP_ROOT_VALUE, true);            
        mapper.configure(DeserializationFeature.ACCEPT_SINGLE_VALUE_AS_ARRAY, true);
        mapper.configure(DeserializationFeature.ACCEPT_EMPTY_STRING_AS_NULL_OBJECT, true);
        mapper.configure(DeserializationFeature.USE_JAVA_ARRAY_FOR_JSON_ARRAY, true);
 
        mapper.setPropertyNamingStrategy(new PascalCaseStrategy());

        Siri siri = mapper.readValue(file, Siri.class);

    } catch (IOException e) {
        System.err.println("Error reading JSON input file" + e);
    }
}
~~~

The above PascalCaseStrategy class has been [added to the official Jackson project](https://github.com/FasterXML/jackson-databind/pull/64), so the next release of Jackson after v2.0.5 should include this class.

Other items of note:
 
1. Jackson package names changed in version 2.0, so if you're using Maven be careful which artifacts you include from the Central Repository.  All packages for v2.0 and higher should be under com.fasterxml.jackson.*.  The above code is for v2.0.5.  

2. The artifacts under the package name org.codehaus.jackson.* are for version 1.9.9 and lower - don't use these.  PropertyNamingStrategy was introduced in 1.8, but apparently there were some issues in the first releases related to this.

3. When using PropertyNamingStrategy, note that in the translate() method you need to convert from camelCase to PascalCase (not the other way around).
Interesting in creating a mobile app that uses [OneBusAway](https://github.com/OneBusAway/onebusaway-application-modules/wiki) for real-time transit data?  You're in the right place.

Before you start your own app, check out the existing open-source OneBusAway (OBA) apps to get ideas, and make sure you're not duplicating features that already exist:
 * [OneBusAway iPhone mobile app](https://github.com/OneBusAway/onebusaway-iphone/wiki)
 * [OneBusAway Android mobile app](https://code.google.com/p/seattle-bus-bot/)
 * [OneBusAway Windows Phone 7 mobile app](https://onebusawaywp7.codeplex.com/)

You might even want to contact the developers and see if you can pitch in to add new features to the existing apps.

## The Anatomy of OBA-related Transit APIs

We will refer to several different types of APIs in context of the OBA project, defined as following:
* [OBA Discovery APIs](http://developer.onebusaway.org/modules/onebusaway-application-modules/current/api/where/index.html) - a set of APIs used to "discover" the type of service available at an agency.  This is static (i.e. not realtime) data such as a list of all bus stops or all bus routes that an agency operates, based on the agency's [General Transit Feed Specification (GTFS)](https://developers.google.com/transit/gtfs/reference) data.  These APIs were first deployed as part of the initial Puget Sound OBA deployment, and are currently used by the above-mentioned open-source OBA apps.
* [OBA Real-time APIs](http://developer.onebusaway.org/modules/onebusaway-application-modules/current/api/where/index.html) - a set of APIs used to retrieve the real-time state of the transit system (e.g., what time is the bus estimated to arrive at my stop?).  These APIs were first deployed as part of the initial Puget Sound OBA deployment, and are currently used by the above-mentioned open-source OBA apps.
* [Mobile SIRI APIs](http://bustime.mta.info/wiki/Developers/SIRIIntro) - a set of APIs to retrieve real-time transit data (e.g., what time is the bus estimated to arrive at my stop?) that were ratified as an official ["Service Interface for Real Time Information (SIRI)"](http://www.kizoom.com/standards/siri/) standard by the [CEN European Committee for Standardization](http://www.cen.eu/cen/pages/default.aspx).  These APIs were first deployed as part of the MTA Bus Time deployment.

Check out the [OneBusAway REST API documentation](http://developer.onebusaway.org/modules/onebusaway-application-modules/current/api/where/index.html) for information about the OBA Discovery APIs and OBA Real-time APIs.  If you're interested in the mobile SIRI API, check out MTA's Bus Time [SIRI API developer site](http://bustime.mta.info/wiki/Developers/SIRIIntro).  Note that the core OneBusAway project doesn't currently support a mobile SIRI interface, but we expect that a mobile SIRI interface will be added to the main OBA project in the future.

## Design Considerations

In general, we suggest using the JSON interfaces for OneBusAway.  JSON is a more compact representation of data than XML, and therefore more efficient.  This means less data sent over the wireless network and better battery life for a mobile phone.

Below are some pointers for developing OneBusAway apps on various mobile platforms:

* Android - Real-time SIRI API

We it looks like you can indeed use the PropertyNamingStrategy in Jackson to support parsing JSON formatted with the PascalCase convention, which should allow Android developers to use this to easily parse the OBA-NY SIRI API JSON responses.

Right now I'm testing this from a Java desktop app.  You basically define a class that extends PropertyNamingStrategyBase and does a translation from camelCase to PascalCase:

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

And my code to parse the JSON from a file (the file path is passed in via argument in main):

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

I've also talked to cowtowncoder at FasterXML that owns the jackson-databind project, and I have submitted a pull request that adds the PascalCaseStrategy to the official Jackson project:
https://github.com/FasterXML/jackson-databind/pull/64

So, PascalCase support should hopefully be included in the next release of Jackson after the current version of 2.0.5.

Some catches, useful for others if they find this while googling:
1) Jackson package names changed in version 2.0, so if you're using Maven be careful which artifacts you include from the Central Repository.  All packages for v2.0 and higher should be under com.fasterxml.jackson.*.  The above code is for v2.0.5.  
2) The artifacts under the package name org.codehaus.jackson.* are for version 1.9.9 and lower - don't use these.  PropertyNamingStrategy was introduced in 1.8, but apparently there were some issues in the first releases related to this.
2) When using PropertyNamingStrategy, note that in the translate() method you need to convert from camelCase to PascalCase (not the other way around).  It took me a while to realize that I was first converting from PascalCase to camelCase in this method, which is incorrect.
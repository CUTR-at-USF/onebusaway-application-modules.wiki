Interesting in creating a mobile app that uses [OneBusAway](https://github.com/OneBusAway/onebusaway-application-modules/wiki) for real-time transit data?  You're in the right place.

Before you start your own app, check out the existing open-source OneBusAway (OBA) apps to get ideas, and make sure you're not duplicating features that already exist:
 * [OneBusAway iPhone mobile app](https://github.com/OneBusAway/onebusaway-iphone/wiki)
 * [OneBusAway Android mobile app](https://github.com/paulcwatts/onebusaway-android)
 * [OneBusAway Windows Phone 7 mobile app](https://onebusawaywp7.codeplex.com/)

You might even want to contact the developers and see if you can pitch in to add new features to the existing apps.

## The Anatomy of OBA-related Transit APIs

Like many open-source projects, OneBusAway is changing quickly.  Check out the [OBA RESTful API Roadmap] (https://github.com/OneBusAway/onebusaway-application-modules/wiki/RESTful-API-Roadmap) for a list of APIs that are currently supported in OneBusAway, as well as the plan for what APIs will be supported in the future.

Also check out the [SIRI Element to UI Mappings](https://github.com/OneBusAway/onebusaway-application-modules/wiki/SIRI-Element-to-UI-mappings) for a description of the SIRI element fields and how they should be shown to transit riders.

## Design Considerations

In general, we suggest using the JSON interfaces for OneBusAway.  JSON is a more compact representation of data than XML, and therefore more efficient.  This means less data sent over the wireless network and better battery life for a mobile phone.

Below are some pointers for developing OneBusAway apps on various mobile platforms.

### Android - Real-time mobile SIRI API - JSON format

TODO - add info about POJOs and Jackson on Android, lack of support for JAXB, etc.

While you can use any JSON processor, we suggest that you check out the [Jackson Java JSON-processor](https://github.com/FasterXML/jackson-core).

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
The above PascalCaseStrategy class has been [added to the official Jackson project](https://github.com/FasterXML/jackson-databind/pull/64), so Jackson v2.1 should include this class.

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

Other items of note:
 
1. Jackson package names changed in version 2.0, so if you're using Maven be careful which artifacts you include from the Central Repository.  All packages for v2.0 and higher should be under com.fasterxml.jackson.*.  The above code is for v2.0.5.  

2. The artifacts under the package name org.codehaus.jackson.* are for version 1.9.9 and lower - don't use these.  PropertyNamingStrategy was introduced in 1.8, but apparently there were some issues in the first releases related to this.

3. When using PropertyNamingStrategy, note that in the translate() method you need to convert from camelCase to PascalCase (not the other way around).
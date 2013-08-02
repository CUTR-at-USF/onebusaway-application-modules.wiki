We're currently working with the developers of the original official OneBusAway apps in Seattle, WA to make them available in Tampa by [supporting multiple "regions"](https://github.com/OneBusAway/onebusaway/wiki/Multi-Region).  However, these apps aren't yet available to the public and are still undergoing testing.  In the mean-time, you can manually configure the existing OBA Android and iPhone apps to work with the OBA Tampa server by following the directions below.

<img src="https://github.com/CUTR-at-USF/onebusaway-application-modules/wiki/Setting-OBA-Android-App-Server-OBATampaAddress.png" width="230" height="410" align=right />


### OneBusAway Android app for Tampa

Tampa OneBusAway users can follow these steps to get the existing OneBusAway Android app on Google Play to work in Tampa on any Android phone:

1. Download the current OneBusAway app from [Google Play](https://play.google.com/store/apps/details?id=com.joulespersecond.seattlebusbot)
2. Start the app, hit the *Menu* key, tap on Help, then Preferences
  *  “Help->Preferences->OneBusAway API Server”
3. In the pop up, delete the current text, and enter `api.tampa.onebusaway.org/api`.      
  *  See the screenshot to the right for how this screen should look on your phone.
  *  Be careful to type the text EXACTLY as it appears (beware of auto-correct!!)
  *  Its case-sensitive!  Make sure you enter it in all lower-case!
4. Tap Ok, and then hit the *Back* button to return to the main map screen in OBA app.
  *  It could take up to 1 minute for the application to begin pulling information about Tampa

This should point the app at our Tampa OBA server.  If you tap on the "My Location" icon, you should see buses on the map in Tampa, and be able to see estimated arrival times when tapping on each bus.  If you don't see any bus icons or get an error message, return to Step 2 and confirm that the correct text was entered in Step 3.

### OneBusAway iPhone app for Tampa

Tampa OneBusAway users can follow these steps to get the existing OneBusAway iPhone app on the AppStore to work in Tampa on any iOS device:

<img src="https://github.com/CUTR-at-USF/onebusaway-application-modules/wiki/Setting-OBA-iPhone-App-Server-OBATampaAddress.jpg" width="244" height="326" align=right />

1.  Download the current OneBusAway app from the [Apple App Store](https://itunes.apple.com/us/app/onebusaway/id329380089?mt=8)
2.  Start the app, hit the More key, tap on Settings, and then OneBusAway API Server
  *  More->Settings->OneBusAway API Server
3.  In the pop up, delete the current text, and enter `api.tampa.onebusaway.org/api`
  *  See the screenshot to the right for how this looks 
  *  Be careful to type the text EXACTLY as it appears (beware of auto-correct!!)
  *  Its case-sensitive!  Make sure you enter it in all lower-case!
4.  Tap More in the upper left corner  to return to the main map screen in OneBusAway app 
  *  Do NOT hit the Done button. This may cause the application to crash. If this happens, start again at Step 2.
  *  It could take up to 1 minute for the application to begin pulling information about Tampa.

This should point the app at our Tampa OBA server.  If you tap on the "My Location" icon, you should see buses on the map in Tampa, and be able to see estimated arrival times when tapping on each bus.  If you don't see any bus icons or get an error message, return to Step 2 and confirm that the correct text was entered in Step 3.
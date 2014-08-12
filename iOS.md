## Push Notifications

We use UrbanAirship, it's cordova plugin, and it's rails gem to send push notifications.

### Development

To do push notifications in development you need to generate the proper certificates. 

**Setup provisioning profile**

1. Log into developer.apple.com
2. Go to Certificates and click the + sign to make a new one. 
3. Select 'Development - Apple Push Notification service SSL (Sandbox)'
4. Click next
5. Select your app and click next
6. Download the certificate and open it to install it in your Keychain

**configure xcode**

1. Open your project
2. Click on project in left menu
3. Go to build settings
4. Under Code Signing, select the 'iOS Team Provisioning Profile' for your app


# TestFlight Builds

To upload an app to TestFlight, you will need to create an archive of the app with Xcode. Here's how you do this in Xcode, 

1. Click `Product > Archive` in the menu. 
2. The Xcode organizer should then open automatically, if it does not, you can open it via `Window > Organizer`. 3. Select your app on the left and highlight the latest build in the right pane
4. Click distribute at the top right and select "Save for Enterprise or Ad Hoc Deployment".
5. Select it's provisioning profile and export it. 
6. Then upload the archive via the [TestFlight dashboard](https://www.testflightapp.com/dashboard/)

That's the manual process, there is an easier way for our apps. First, Download the [TestFlight Desktop App](https://www.testflightapp.com/desktop) and install it. Then to put your archive on TestFlight follow these steps:

1. Run `ember cordova:archive X.X.X` in your ember-cli-cordova project
2. The TestFlight desktop app should pop up a notification with an upload button
3. Click upload and follow the steps it gives you. 

Huzzah! Way easier. It's our preferred method. 

## App icon and splash screens

TODO: Fill in how to add splash screen's and icons

**References**
http://cordova.apache.org/docs/en/3.5.0/config_ref_images.md.html#Icons%20and%20Splash%20Screens
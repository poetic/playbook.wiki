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

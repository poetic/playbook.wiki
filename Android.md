## Developing on a Device

### Installation

Run `cordova run android` in your project's cordova directory which will run it on the android device plugged into your computer. If there isn't one, it will boot up the simulator

### Debugging

To interact with the Javascript part of the app, in chrome go to [chrome://inspect](chrome:///inspect) and inspect your app. 

To view the device logs run `adb logcat` in your terminal. This log is pretty verbose so you can filter it out to a specific activity to clean it up. See [this SO answer](http://stackoverflow.com/a/14607710/1720355) for how to do that. Something like this should be a good start: `adb logcat CordovaActivity:V CordovaWebView:V CordovaLog:V YourAppName:V \*:S`
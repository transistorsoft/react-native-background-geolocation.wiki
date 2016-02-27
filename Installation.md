
1. `npm install react-native-background-geolocation --save`

1. In the XCode's `Project navigator`, right click on project's name ➜ `Add Files to <...>` 
![](https://www.dropbox.com/s/nmih1sc9hgygpvu/react-native-background-geolocation-install-1.png?dl=1)

1. Add `node_modules/react-native-background-geolocation/RNBackgroundGeolocation.xcodeproj` ![](https://www.dropbox.com/s/5rscl79kbrctouq/react-native-background-geolocation-install-2.png?dl=1)

1. Select your project in the `Project navigator`. Click `Build Phases` then `Link Binary With Libraries`. Add `node_modules/react-native-background-geolocation/RNBackgroundGeolocation/libRNBackgroundGeolocation.a` ![](https://www.dropbox.com/s/her9t33sencaca1/react-native-background-geolocation-install-3.png?dl=1)

1. Select your project in the `Project navigator`. Click `General` tab then `node_modules/react-native-background-geolocation/RNBackgroundGeolocation`.  Add `TSLocationManager.framework` to `Embedded Binaries`. :collision: **Important, make sure you're adding it to general -> `Embedded Binaries` :collision:** ![](https://www.dropbox.com/s/momp8ghaotc3x8l/react-native-background-geolocation-install-4.png?dl=1)

1. Add the following Cocoa framework dependencies to your target's `Link Binary With Libraries` build phase:
  * `libsqlite3.tbd`
  * ![](https://www.dropbox.com/s/mysihinrr6c6390/react-native-background-geolocation-install-5.png?dl=1)

1. Edit `Info.plist`.  Add a new key `NSLocationAlwaysUsageDescription`.  The value here will be presented to the user when the app first requests location updates in background (eg: `App requires background location tracking`).![](https://www.dropbox.com/s/1hlneo42ybok0rc/react-native-background-geolocation-install-6.png?dl=1)

1. Select the root of your project.  Select **Capabilities** tab.  Enable **Background Modes** and enable the modes `Location updates` (optionally enable `Audio and AirPlay` when running in debug mode:  the plugin emits sounds during life-cycle events when running on a device).![](https://www.dropbox.com/s/rn045iboqs7pe12/react-native-background-geolocation-install-7.png?dl=1)

![](https://dl.dropboxusercontent.com/u/2319755/react-native-background-geolocation-demo/install-step-header-search-paths.png)


1. You can now `require('react-native-background-geolocation')` and build.
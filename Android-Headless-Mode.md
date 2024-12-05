BackgroundGeolocation implements the React Native [Headless JS](https://facebook.github.io/react-native/docs/headless-js-android.html) mechanism.  With *Headless JS*, you can continue to respond to `BackgroundGeolocation` events after your app has **been terminated** (assuming you've configured `stopOnTerminate: false`).

> [!TIP]
> For more information, see the API docs:
> - [BackgroundGeolocation.registerHeadlessTask](https://transistorsoft.github.io/react-native-background-geolocation/classes/backgroundgeolocation.html#registerheadlesstask)
> - [Config.enableHeadless](https://transistorsoft.github.io/react-native-background-geolocation/interfaces/config.html#enableheadless)

### Step 1:  **`enableHeadless: true`**.

Where you execute `BackgroundGeolocation.ready(config)`, add the following options:

```javascript
export default class App extends Component {
  componentDidMount() {
    
    BackgroundGeolocation.ready({
      enableHeadless: true,
      stopOnTerminate: false,  // <-- required for Headless JS
      .
      .
      .
    }, (state) => {
      console.log('- Configure success');
    });
```

### Step 2:  `BackgroundGeolocation.registerHeadlessTask(task)`

In your application's **`index.js`** file, register your Javascript *Headless Task*:

> [!WARNING]
> __`index.js`__ is the **ONLY** place where you can register your headless-task.

📂 **`index.js`**

```javascript
import { AppRegistry } from 'react-native';
import App from './src/App';

AppRegistry.registerComponent('MyApp', () => App);

////
// Define your Headless task -- simply a javascript async function to receive 
// events from BackgroundGeolocation:
//
const BGHeadlessTask = async (event) => {
  const params = event.params;
  console.log('[BackgroundGeolocation HeadlessTask] -', event.name, params);
  
  switch (event.name) {
    case 'terminate':
      await doCustomWork();
      break;
    case 'heartbeat':
      // Use await for async tasks
      const location = await getCurrentPosition({
        samples: 1,
        extras: {
          headless: true
        },
        persist: true
      });
      console.log('[BackgroundGeolocation HeadlessTask] - getCurrentPosition:', location);
      break;
  }
  // !!! VERY IMPORTANT !!!  You MUST signal completion of your headless-task using the provided event.taskId:
  // This will prevent your app consuming unnecessary resources in the background and being flagged for poor background behaviour.
  BackgroundGeolocation.finishHeadlessTask(event.taskId);
}

////
// You're free to execute any kind of work within your headless-task (eg: HTTP requests), just be sure to wrap in a Promise
// and await the result (
//
const doCustomWork = () => {
  return new Promise((resolve) => {     
    // Simulate a long-running task, such as an HTTP request.
    console.log('[doWork] START');
    setTimeout(() => {
      console.log('[doWork] FINISH');
      resolve();
    }, 10000);
  });
};

////
// Register your HeadlessTask with BackgroundGeolocation plugin.
//
BackgroundGeolocation.registerHeadlessTask(BGHeadlessTask);
```

### Testing

To test HeadlessJS, boot your app and connect the developer console.  Terminate your app and observe `console` messages arriving from your registered `HeadlessTask`:

![](https://dl.dropboxusercontent.com/s/cglw9mwyjubv5in/react-native-headless-js-developer-console.png?dl=1)

In **`$ adb logcat`**, you'll see `HeadlessTask` events prefixed with the "💀" icon (as in *dead / terminated*).  These "💀" events are logged just before being sent to your `HeadlessTask`:

```
$ adb logcat -s TSLocationManager

TSLocationManager: [c.t.r.HeadlessTask <init>] 💀  event: terminate
TSLocationManager: [c.t.l.a.BackgroundGeolocation isMainActivityActive] NO
TSLocationManager: [c.t.r.HeadlessTask onHeadlessJsTaskStart] taskId: 1
TSLocationManager: [c.t.l.BackgroundGeolocationService onActivityRecognitionResult] 
TSLocationManager: [c.t.r.HeadlessTask <init>] 💀  event: activitychange
TSLocationManager: [c.t.l.a.BackgroundGeolocation isMainActivityActive] NO
TSLocationManager: [c.t.r.HeadlessTask onHeadlessJsTaskFinish] taskId: 1
TSLocationManager: [c.t.l.a.BackgroundGeolocation isMainActivityActive] NO
TSLocationManager: [c.t.l.BackgroundGeolocationService onActivityRecognitionResult] 
TSLocationManager: [c.t.r.HeadlessTask <init>] 💀  event: activitychange
TSLocationManager: [c.t.r.HeadlessTask onHeadlessJsTaskStart] taskId: 3
TSLocationManager: [c.t.l.a.BackgroundGeolocation isMainActivityActive] NO
TSLocationManager: [c.t.r.HeadlessTask onHeadlessJsTaskFinish] taskId: 3
TSLocationManager: [c.t.l.LocationService onHeartbeat] ❤️
TSLocationManager: [c.t.l.a.BackgroundGeolocation isMainActivityActive] NO
TSLocationManager: [c.t.r.HeadlessTask <init>] 💀  event: heartbeat

```

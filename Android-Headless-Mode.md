**Android only.** When your app is terminated and `app.stopOnTerminate` is `false`, the SDK keeps running. With `app.enableHeadless: true`, it sends its events to a *headless task*. This is a JavaScript function that you register with `BackgroundGeolocation.registerHeadlessTask`. The SDK runs it with React Native's [headless tasks](https://reactnative.dev/docs/headless-js-android), so your app needs no native (Java or Kotlin) code.

Headless events are delivered only while your app is terminated. While your app is running, in the foreground or the background, events go to your usual listeners (`onLocation`, `onMotionChange`, …) instead.

> [!NOTE]
> iOS has no headless task. Instead, iOS relaunches your terminated app in the background to deliver location events, and your app's own JavaScript and event listeners handle them. `registerHeadlessTask` has no effect on iOS.

> [!TIP]
> For more information, see the API docs:
> - [BackgroundGeolocation.registerHeadlessTask](https://docs.transistorsoft.com/react-native/BackgroundGeolocation/#registerheadlesstask)
> - [AppConfig.enableHeadless](https://docs.transistorsoft.com/react-native/AppConfig/#enableheadless)
> - [AppConfig.stopOnTerminate](https://docs.transistorsoft.com/react-native/AppConfig/#stoponterminate)
> - [HeadlessEvent](https://docs.transistorsoft.com/react-native/HeadlessEvent/)

### Step 1: `app.enableHeadless: true`

Where you call `BackgroundGeolocation.ready(config)`, add these options to the `app` group:

```javascript
import BackgroundGeolocation from 'react-native-background-geolocation';

BackgroundGeolocation.ready({
  app: {
    enableHeadless: true,
    stopOnTerminate: false,  // <-- required: keep running after the app is terminated
    startOnBoot: true        // <-- optional: resume after a device reboot (delivers a 'boot' event)
  }
}).then((state) => {
  console.log('- BackgroundGeolocation is ready. enabled:', state.enabled);
});
```

> ⚠️ **Since version 5, these options live in the `app` group.** In TypeScript, the version 4 top-level keys (`ready({ enableHeadless: true, stopOnTerminate: false })`) fail to type-check.

### Step 2: `BackgroundGeolocation.registerHeadlessTask(task)`

Register your headless task in your application's **`index.js`** file:

> ⚠️ **Call `registerHeadlessTask` at the top level of `index.js`.** A headless launch runs your JavaScript bundle but never renders a component, so a `registerHeadlessTask` call inside a component, a hook or a button handler never runs during a headless launch.

📂 **`index.js`**

```javascript
import { AppRegistry } from 'react-native';
import BackgroundGeolocation from 'react-native-background-geolocation';
import App from './src/App';
import { name as appName } from './app.json';

AppRegistry.registerComponent(appName, () => App);

////
// Define your headless task: an async function that receives events from
// BackgroundGeolocation while your app is terminated.
//
const BGHeadlessTask = async (event) => {
  const params = event.params;
  console.log('[BackgroundGeolocation HeadlessTask] -', event.name, params);

  switch (event.name) {
    case 'terminate':
      await doCustomWork();
      break;
    case 'heartbeat': {  // <-- requires app.heartbeatInterval
      // Use await for async tasks.
      const location = await BackgroundGeolocation.getCurrentPosition({
        samples: 1,
        extras: {
          headless: true
        },
        persist: true
      });
      console.log('[BackgroundGeolocation HeadlessTask] - getCurrentPosition:', location);
      break;
    }
  }
};

////
// You can do any kind of work in your headless task (for example, HTTP requests).
// Wrap it in a Promise and await the result.
//
const doCustomWork = () => {
  return new Promise((resolve) => {
    // Simulate a long-running task, such as an HTTP request.
    console.log('[doCustomWork] START');
    setTimeout(() => {
      console.log('[doCustomWork] FINISH');
      resolve();
    }, 10000);
  });
};

////
// Register your headless task with BackgroundGeolocation.
//
BackgroundGeolocation.registerHeadlessTask(BGHeadlessTask);
```

A few rules apply to your task:

- **Make it `async` and `await` all your work.** The SDK tells React Native that the task is finished as soon as your function's Promise settles. Work you don't `await` may be cut short. The SDK calls `.then()` on whatever your function returns, so your function must return a Promise. A function that returns nothing fails with a `TypeError` after its code has run, and React Native then holds the task open until the 120-second timeout below.
- **Each event gets 120 seconds.** The SDK starts every event's task with a 2-minute timeout. When the timeout expires, React Native marks the task finished whether or not your Promise has settled. Your JavaScript is not interrupted, but you should finish well within the limit.
- **Register one task.** All events go to the same function. Switch on `event.name`.

### What your task receives

Each event is an object with a `name` and `params`. `params` carries the same data that the matching `on*` listener receives:

| `event.name` | `event.params` |
|---|---|
| `terminate`, `boot`, `schedule` | The SDK's current `State` |
| `location` | `Location` |
| `motionchange` | `{ isMoving, location }` |
| `heartbeat` | `{ location }` |
| `http` | `{ status, responseText, success }` |
| `geofence` | `GeofenceEvent` |
| `geofenceschange` | `{ on, off }` |
| `activitychange` | `{ activity, confidence }` |
| `providerchange` | `ProviderChangeEvent` |
| `connectivitychange` | `{ connected }` |
| `powersavechange` | `true` / `false` |
| `enabledchange` | `true` / `false` |
| `notificationaction` | The `android:id` of the notification button that was clicked (see [Android Custom Notification Layout](Android-Custom-Notification-Layout)) |
| `authorization` | `AuthorizationEvent` |
| `locationfilter` | `LocationFilterEvent` |

### Testing

1. Set `logger.logLevel` to `Verbose` so that the SDK logs its headless activity. (The default is `Off`, which silences logcat too.)

   ```javascript
   BackgroundGeolocation.ready({
     app: {
       enableHeadless: true,
       stopOnTerminate: false
     },
     logger: {
       logLevel: BackgroundGeolocation.LogLevel.Verbose
     }
   });
   ```

2. Boot your app, call `BackgroundGeolocation.start()`, then terminate the app by swiping it away in the app switcher.

   > ⚠️ **Don't use *Force stop*** (in Settings, or `adb shell am force-stop`). Android blocks all background work for a force-stopped app until the user opens it again, so the SDK stops too.

3. Watch the SDK and your task in logcat. Your task's `console.log` output appears under the `ReactNativeJS` tag:

   ```
   $ adb logcat -s TSLocationManager:V ReactNativeJS:V
   ```

Headless events are marked with the "💀" icon (as in *dead / terminated*). For each event, the SDK logs two lines just before it runs your task, and one line when the task finishes. The following is a trimmed sample:

```
D TSLocationManager: [HeadlessEventTx fire] 🛜 💀⚡️ terminate
D TSLocationManager: [HeadlessTask onHeadlessEvent] 💀  event: terminate
D TSLocationManager: [HeadlessTaskManager onHeadlessJsTaskFinish] [onHeadlessJsTaskFinish] taskId: 1
D TSLocationManager: [HeadlessEventTx fire] 🛜 💀⚡️ heartbeat
D TSLocationManager: [HeadlessTask onHeadlessEvent] 💀  event: heartbeat
D TSLocationManager: [HeadlessTaskManager onHeadlessJsTaskFinish] [onHeadlessJsTaskFinish] taskId: 2
```

If React Native isn't running yet in your app's process (for example, after Android stopped the process and later restarted it for the SDK), the SDK starts React Native first. It logs this line before it runs the task:

```
D TSLocationManager: [HeadlessTaskManager createReactContextAndScheduleTask] [createReactContextAndScheduleTask] initialize ReactContext
```

#### Troubleshooting

| What you see in logcat | Cause |
|---|---|
| `🛜 💀 ⏭️ skip <event> (enableHeadless=false)` | `app.enableHeadless` is not `true`. |
| `💀  event: <event>`, then `No task registered for key BackgroundGeolocation` (tag `ReactNativeJS`) | `registerHeadlessTask` was not called at the top level of `index.js`. |
| `onHeadlessJsTaskFinish` about 2 minutes after the event, then later `HeadlessTaskManager failed to find task: <n>` | Your task ran past the 120-second limit. |
| No 💀 lines at all | `logger.logLevel` is `Off`, `app.stopOnTerminate` is `true`, or the app was force-stopped. |

The QWASI Android SDK is an _aar_ bundle which contains a binary distribution of the QWASI Android Library.

##	QWASI Android Library

The QWASI Android SDK contains these main components.

[`qwasi.DeviceManager;`](#qwasi.devicemanager)

[`qwasi.DeviceManager.DeviceManagerCallbacks;`](#devicemanager.devicemanagercallbacks)

[`qwasi.push.NotificationManager;`](#notificationmanager)

[`qwasi.push.Notification;`](#notification)

[`qwasi.push.NotificationManager.NotificationManagerCallbacks;`](#notificatinomanager.notificationmanagercallbacks)

[`qwasi.event.EventManager;`](#eventmanager)

[`qwasi.location.LocationManager;`](#locationmanager)

[`qwasi.push.LocationManager.LocationManagerCallbacks;`](#locationmanager.locationmanagercallbacks)

[`qwasi.location.GeoFence;`](#geofence)

### DeviceManager
<a id="device-hash"></a>

The DeviceManager registers the device running the application with the QWASI System.  It also contains an inner class `Device` that contains the specific attributes of the device.  Other than your app's initial registration with `DeviceManager` there is not much interaction you need to have with `DeviceManager`.  In order to get a handle to the DeviceManager singleton, you must call the `getShared(Context context)` method.  The context is typically your MainActivity object, but it can be any other Activity in your Application.

```java
public synchronized static DeviceManager getShared(Context context)
public synchronized Device getDevice();
public synchronized void registerDevice(String userToken, final DeviceManagerCallbacks callbacks);
public synchronized void registerDevice(final DeviceManagerCallbacks callbacks);

```

The user token allows QWASI to associate your application installation with a user/subscriber in the QWASI System.  For instance, if you wish to have a login or registration for your application based off the mobile phone number of the user, after they have logged into your app, you would set that value .

#### DeviceManager.DeviceManagerCallbacks

The DeviceManagerCallbacks are a set of callback functions that will be called after successful or unsuccessful registration and unregistration of your device.  The caller of `DeviceManager.registerDevice` and `DeviceManager.unregisterDevice` should pass in their implementation of these methods.

```java
public static interface DeviceManagerCallbacks {
	abstract void onDeviceRegisterSuccess();
	abstract void onDeviceRegisterError(Exception e);
	abstract void onDeviceUnregisterSuccess();
	abstract void onDeviceUnregisterError(Exception e);
}
```

The Exception passed into the error callbacks will typically be a `qwasi.NotConfiguredException`.  This will contain an error message containing the required configuration option that is not present in the System.  Occasionally as your app development progresses, this will randomly start to begin to get called.  Its not a problem with the SDK, its an Android Problem.  This happens sometimes if the `AndroidManifest.xml` was modified, a Gradle Sync will be required to correct the problem.  If that does not correct it, remove your application from the development device and it magically goes away.


### NotificationManager

The NotificationManager is a singleton class that manages the Device's registration, delivery, and management of Push Notifications.  Please make sure your `DeviceManagerCallbacks.onDeviceRegisterSuccess` has been called before you register the device for Push Notifications with the NotificationManager.  This is typically done right in the `DeviceManagerCallbacks.onDeviceRegisterSuccess` method itself.

```java
public synchronized NotificationManager getShared(Context context);
public void registerForPushNotifications(final NotificationManagerCallbacks callbacks);
public void unsubscribeToChannels(ArrayList<String> channels);
public void pollForMessages();
```

When Push Notification has been delivered, there often is a payload associated with it that needs to be retrieved by the application.  The NotificaionManager allows for the application to retrieve any of the Notifications that have been delivered with the following methods.

```java
public void fetchMessage(Bundle extra, final FetchMessageHandler handler);
public void fetchMessage(final String msgId, String channelId, final FetchMessageHandler handler);
```

If you have a need for your app to retrieve messages in the background, the `pollForNotifications()` method will be what is used to retrieve those from the QWASI back end systems.  This will retrieve messages that were missed when your application was not running - or if Push Notifications was disabled for the application.  When pending messages are retrieved the normal `onPushNotification()` is called.

```java
NotificationManager.getShared(this).pollForNotifications();
```

Finally, if you would like to provide client side subscriptions to specific groups, the `subscribeToChannels` call can be made.  In this example the 49ers channel is subscribed to by the device.  When the `message.send` API is used the `to` field can be configured to send to 49ers and any device subscribed to 49ers will receive the push.

```java
ArrayList<String> channels = new ArrayList<String>();
channels.add("49ers");
NotificationManager.getShared(this).subscribeToChannels(channels);
```

#### Notification

The Notification class contains the information associated with a Push Notification.  The actual Notification itself both the Google Cloud Messaging notification text as well as an associated payload fetched by the application.  In other words, when using QWASI's SDKs there is a Push and Pull.  The Push is the actual notification, the Pull additional content associated with the Push.  It can be an Image, HTML, PDF, JSON, any mime type you want to deliver.

```java
public class Notification {
    public Boolean isRaw();             // If the Notification did not parsed, we the RAW is retained
    public String getText();            // This is the Push Notification Text
    public String getMessageId();       // A unique message id
    public String getChannel();         // Channel it was delivered on
    public String getAppId();           // Application ID of the Notification
    public Date getTimestamp();         // Timestamp
    public ArrayList<String> getTags(); // Tags can be used to route the message in the Application
    public byte[] getPayload();         // Payload of the Notification. The PULL
    public String getPayloadType();     // Mime Type of the Payload
}
```

An example of how to use the Notification in the `onPushNotification` callback is found in [AcmePush](android-acmepush-example.html].  This has a simple `android.webkit.WebView` to render the Notification Payload :

```java
@Override
    public void onPushNotification(NotificationManager nm, final Notification note) {
        Log.d(TAG, note.toString());

        runOnUiThread(new Runnable() {
            public void run() {
                byte[] payload = note.getPayload();
                if (payload != null) {
                    String payloadType = note.getPayloadType();

                    if (payload != null && mPushWebView != null) {
                        if (payloadType.startsWith("text/")) {
                            mPushWebView.loadDataWithBaseURL(
								null,
								new String(payload),
								payloadType, "utf-8", null);
                        } else if (payloadType.startsWith("image/")) {
                            byte[] imageData = (byte[]) payload;
                            String encodedImage = Base64.encodeToString(imageData, Base64.DEFAULT);
                            String imageHtml =
								"<img src=\"data:" + payloadType + ";base64,"+ encodedImage +"\"/>";
                            mPushWebView.loadDataWithBaseURL(null,imageHtml,"text/html","utf-8",null);
                        } else {
                            String message = "You sent " + payloadType +
								"<br><br>Unsupported Content - better fix this in this function!";
                            mPushWebView.loadDataWithBaseURL(null,message,"text/html", "utf-8", null);
                        }
                    }
                }

            }
        });
    }
```

In this example we take a look at the `payloadType` and determine if its text or an image.  If the mime time starts with `text` we generate a String and send the `payload` to the WebView.  If the mime type is an image we create an _img_ tag and send it the Base64 encoded image data.  Try this out for yourself with the **[Acme Push Example](portal#doc?android-acmepush-example)**.


#### NotificationManager.NotificationManagerCallbacks

When using the NotificationManager you must have the `NotificationManagerCallbacks` defined to receive those notifications.  The `onPushNotification` method is the handoff from NotificationManager to your application.  The example above is a good reference for this method.

```java
public static interface NotificationManagerCallbacks {
	abstract void onPushRegistrationSuccess();
	abstract void onPushRegistrationError(Exception e);
	abstract void onPushUnregistrationSuccess();
	abstract void onPushUnregistrationError(Exception e);
	abstract void onPushNotification(Notification note);
}
```

### EventManager

Events are an important part of measuring important aspects of your apps usage, measuring ROI, and triggering engagements in QWASI AIM.
The `EventManager` is an singleton that allows your application to post events anywhere in your application.

To trigger custom events from your application the following events.

```java
public void postEvent(final String event);
public void postEvent(final String event JSONObject eventData);
```

To trigger an event from your Android application:

```java
// If all that is important is that the event occurred.
EventManager.getShared(context).postEvent("FooEvent");

// To add context to the event, pass JSON containing the event data you would like to pass through.
try {
	JSONObject data = new JSONObject();
	data.put("Bar", "100");
	data.put("Baz", "Hello World");
	EventManager.getShared(context).postEvent("foo", data);
} catch (JSONException e) { }
```

Like the other _Manager_ singletons, when registering the `EventManager` the `EventManager.EventManagerCallbacks` must be implemented and provided on registration of the `EventManager`. Please make sure your `DeviceManagerCallbacks.onDeviceRegisterSuccess` has been called before you register the device with the EventManager.  This is typically done right in the `DeviceManagerCallbacks.onDeviceRegisterSuccess` method itself.



```java
public void registerForEventServices(final EventManagerCallbacks callbacks);

public static interface EventManagerCallbacks {
	abstract void onEventRegistrationSuccess();
	abstract void onEventRegistrationError(Exception e);
	abstract void onEventUnregistrationSuccess();
	abstract void onEventUnregistrationError(Exception e);
	abstract void onPostEventSuccess(String event);
	abstract void onPostEventError(String event, Exception e);
}
```

### LocationManager

LocationManager is an encapsulation of the [Google Play Services Location and Geofencing APIs](https://developer.android.com/google/play-services/location.html).  It follows the same pattern as the other QWASI Managers in the SDK. The convenience of LocationManger is with the automatic synchronization and intelligent loading of relevant geofence's that are managed within the QWASI Agile Interaction Management (AIM) Platform.  It will automatically post location events using `EventManager` when the device location has changed and when geofences are entered and exited.

Please make sure your `DeviceManagerCallbacks.onDeviceRegisterSuccess` has been called before you register the device for Location Services with the LocationManager.  This is typically done right in the `DeviceManagerCallbacks.onDeviceRegisterSuccess` method itself.

```java
public synchronized LocationManager getShared(Context context);
public void registerForLocationServices(final LocationManagerCallbacks callbacks);
public void registerForLocationServices(final LocationManagerCallbacks callbacks, boolean geofencesEnabled, boolean locationEventsEnabled);
```

#### LocationManager initialization and customization.

LocationManager requires several settings in the `AndroidManifest.xml` file to manage location updates and battery consumption of your application.  These settings reside in the application element of `AndroidManifest.xml`.

```xml
<meta-data android:name="qwasi.location.priority" android:value="102"/>
<meta-data android:name="qwasi.location.interval" android:value="60000"/>
<meta-data android:name="qwasi.location.fastestinterval" android:value="30000"/>
<meta-data android:name="qwasi.location.displacement" android:value="100"/>
```

*  The `qwasi.location.priority` is the priority to give the `LocationManager`.  The values for this field are the constant values for `setPriority(int)` described in the [Android Documentation](https://developer.android.com/reference/com/google/android/gms/location/LocationRequest.html#PRIORITY_BALANCED_POWER_ACCURACY). Note `PRIORITY_HIGH_ACCURACY` is not supported unless approved by your account representative.
*  `qwasi.location.interval` is the default interval (in milliseconds) your application will receive location updates.  The minimum allowed value for this is 30 seconds.
*  `qwasi.location.fastestinterval` is the fastest interval (in milliseconds) your application will receive location updates.  The minimum allowed value for this is 30 seconds.
*  `qwasi.location.displacement` is the minimum distance travelled (in meters) that will trigger a location update.  The minimum displacement allowed is 100 meters.

#### Enabling/Disabling Location Update Events

LocationManager also allows you to configure if you want to enable the automatic location update events.  This is done with the `setLocationEventsEnabled` method.  It is turned on by default.  Turning this off does not disable location services, it only turns off the events being sent upon location update.

```java
	public boolean isLocationEventsEnabled();
    public void setLocationEventsEnabled(boolean locationEventsEnabled);
```

#### Controlling Client Side Geofencing.

LocationManager also allows you to turn on or off geofencing inside the application.  If you do not intend to use Geofencing within your application, we recommend turning this feature off.  You can also configure your application to turn this on and off at will.

```java
    public boolean isGeoFencingEnabled();
    public void setGeoFencingEnabled(boolean geoFencesEnabled);
```

Finally, if you wish to retrieve the last location detected, call `LocationManager.getShared(context).getLastLocation();`

```java
public android.location.Location getLastLocation();
```

#### LocationManager.LocationManagerCallbacks

The LocationManagerCallbacks are a set of callback functions that are called after successful or unsuccessful registration for Location Services.  It also provides the callback for Location Updates and Geofence Enter and Exit events.  Finally, there is a callback that is provided in the unlikely event that the LocationManager was disconnected from the Google Play Services Location Service.

```java
public static interface LocationManagerCallbacks {
	abstract void onLocationRegistrationSuccess();
	abstract void onLocationRegistrationError(Exception e);
	abstract void onLocationServicesDisconnection();
	abstract void onLocationUnregistrationSuccess();
	abstract void onLocationUnregistrationError(Exception e);
	abstract void onLocationUpdate(android.location.Location location);
	abstract void onLocationEnter(GeoFence geoFence);
	abstract void onLocationExit(GeoFence geoFence);
}
```

#### GeoFence

The GeoFence class contains the specific attributes of the GeoFence that the device enters or exits.  It is passed into the GeoFence related Exit and Enter events of the `LocationManagerCallbacks` class.

```java
public class Geofence {
    public String getId();
    public double getLat();
    public double getLng();
    public int    getRadius();
    public int    getEnterInterval();  // Coming Soon
    public int    getExitInterval();   // Coming Soon
    public int    getTransitionType(); // Enter or Exit
    public long   getEnterTime();
    public long   getDwellTime();      // How long we were in the geofence upon exit
    public long   getExitTime();
    public boolean isInFence();
    public JSONObject getPositionJSON();
}
```

### Maintaining State

These methods should be used in the main Activity class of your app.  This allows the configuration of the app to be persisted whenever the `onCreate(Bundle)` is created.  Android tends to call this function multiple times while the app is running - when the orientation changes from portrait to landscape mode for example.

```java
    public void onSaveInstanceState(Bundle saveState);
    public void onRestoreInstanceState(Bundle saveState);
```
<br><br>

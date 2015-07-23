
###	Requirements

Knowledge of programming languages, the Android SDK and an account with Google developer access is required.

*  [Android SDK](http://developer.android.com/index.html)

*  Android 4.1.2 or greater

*  An Android Project that is configured for Google Cloud Messaging.  See the [Android Getting Started Guide](getting-started)

###	Step 1 - Download the QWASI Android SDK

[Download and Save the SDK](https://github.com/qwasi/android-sdk/releases)
<br><br>
Add **sdk.aar** to the _libs_ directory of your project. There are two ways to do this. The first is to drag and drop the **sdk.aar** to the _libs_ directory. The second is to copy the **sdk.aar** file from where it was downloaded, and paste it into the _libs_ directory of your project (using Explorer or Finder).

### Step 2 - Updating your _app_ _build.gradle_

You will need to add a dependency to your project.  This step is subject to change.  In your _build.gradle_ file, you need to load the libs repository and compile the dependency.  Modify your _build.gradle_ file to include the following lines:

```
repositories{
	flatDir {
		dirs 'libs'
	}
}
dependencies {
    compile 'com.google.android.gms:play-services:4.2.+'
    compile 'com.android.support:appcompat-v7:20.+'
    compile 'com.android.support:support-v4:20.+'
    compile(name:'sdk', ext:'aar')
}
```

### Step 3 - Updating your AndroidManifest.xml

**1.  In the main `manifest` element add the following permissions:**

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.GET_ACCOUNTS" />
<uses-permission android:name="android.permission.WAKE_LOCK" />
<uses-permission android:name="com.google.android.c2dm.permission.RECEIVE" />
<uses-permission android:name="android.permission.GET_TASKS" />
<uses-permission android:name="android.permission.VIBRATE"/>
<uses-permission android:name="android.permission.READ_PHONE_STATE"/>
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/>
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
```

* The GET\_TASK and VIBRATE permission are optional. Enabling GET\_TASKS allows the library to directly deliver messages to your app when it is in the foreground and active, without adding a notification to the main Notification Center.
*  VIBRATE allows the library to slightly vibrate the device, when a message is received in the background.
*  ACCESS_FINE_LOCATION and ACCESS_COURSE_LOCATION are required only if you require location services to be enabled in your application.  You only need one of the two values, COURSE location will give accuracy to about a city block and will not work for geofencing.

**2.  Next, in the application element add the following `meta-data` elements:**

```xml
<meta-data android:name="com.google.android.gms.version"
    android:value="@integer/google_play_services_version" />
<meta-data android:name="qwasi.appId" android:value="user:MYAPPLICATION"/>
<meta-data android:name="qwasi.apiKey" android:value="594fc3fcea3d790885a6c36"/>
<meta-data android:name="qwasi.apiUrl"
    android:value="https://developer.qwasi.com/v1"/>
<meta-data android:name="qwasi.gcm.senderid" android:value="{184681090477}" />
<meta-data android:name="qwasi.noteicon" android:value="ic_launcher" />
<meta-data android:name="qwasi.customIntentClass" 
    android:value="com.acmepush.AcmeIntentService"/>
<!-- The following are for LocationManager -->
<meta-data android:name="qwasi.location.priority" android:value="102"/>
<meta-data android:name="qwasi.location.interval" android:value="30000"/>
<meta-data android:name="qwasi.location.fastestinterval" android:value="10000"/>
<meta-data android:name="qwasi.location.displacement" android:value="100"/>
```

*  Set `qwasi.appId` to the value to the _App Id_ from your QWASI Account Manager.
*  Set `qwasi.apiKey` to the value to the _API Key_ from your QWASI Account Manager.
*  _Optional_ - if you are using a QWASI API Server other than https://api.qwasi.com/v1 add `qwasi.apiUrl`
*  Set `qwasi.gcm.senderid` to the _Project Number_ you received when you created your Project in the [Google Developers Console](https://console.developers.google.com)
*  The `qwasi.customIntentClass` can be used to capture the Push Notifications with a service rather than in the Activity, or when the Activity has not been started.  This must be a subclass of `qwasi.android.IntentService`

*  The `qwasi.location.priority` is the priority to give the `LocationManager`.  The values for this field are the constant values for `setPriority(int)` described in the [Android Documentation](https://developer.android.com/reference/com/google/android/gms/location/LocationRequest.html#PRIORITY_BALANCED_POWER_ACCURACY). Note `PRIORITY_HIGH_ACCURACY` is not supported unless approved by your account representative.
*  `qwasi.location.interval` is the default interval (in milliseconds) your application will receive location updates.  The minimum allowed value for this is 30 seconds.
*  `qwasi.location.fastestinterval` is the fastest interval (in milliseconds) your application will receive location updates.  The minimum allowed value for this is 30 seconds.
*  `qwasi.location.displacement` is the minimum distance travelled (in meters) that will trigger a location update.  The minimum displacement allowed is 100 meters.

**3.  Finally, in the application element, add the receiver and service.**

The `BroadcastReceiver` allows the application to be notified of incoming messages. The `customIntentClass` is the background service you will need to thread that must be running to receive push notifications.  If you do not have your own intent service then you must start the `qwasi.android.IntentService`.

```xml
<receiver android:name="qwasi.android.BroadcastReceiver"
      android:permission="com.google.android.c2dm.permission.SEND" >
    <intent-filter>
        <action android:name="com.google.android.c2dm.intent.RECEIVE" />
        <category android:name="com.example.yourappname" />
    </intent-filter>
    <intent-filter>
       <action android:name="qwasi.location.geofence" />
    </intent-filter>
</receiver>

<!-- One of these two must be started -->
<service android:name="qwasi.android.IntentService" />
<service android:name=".AcmeIntentService" />

```

### Step 4 - Install Google Play Services

1.  Install Google Play Services

    From the ADT SDK Manager, you need to install Google Play Services. This is required for your application to receive messages via the GCM system.  You will also need _Google Repository_ and _Android SDK Build Tools 19.1_ (or greater).

    <br>![SDK Manager](https://raw.githubusercontent.com/qwasi/ios-pushkit/docs/res/AndroidSDK/SDK_9.png)

    <br>![Login Screen](https://raw.githubusercontent.com/qwasi/ios-pushkit/docs/res/AndroidSDK/SDK_10.png)
<br>

2.  Add Library Dependencies

    Open the _Module Settings_ of your application.
    <br>![Login Screen](https://raw.githubusercontent.com/qwasi/ios-pushkit/docs/res/AndroidSDK/SDK_12.png)<br>

    In the _Modules_ _Dependencies_ tab, click the <span class="fa fa-plus"></span> to add a _Library Dependency_. Add three dependencies on the list (as highlighted below)
    * Google Play Services
    * AppCompat
    * Support v4

    <br>![Login Screen](https://raw.githubusercontent.com/qwasi/ios-pushkit/docs/res/AndroidSDK/SDK_11.png)<br>


**_Please Note: Your project is now ready to add the code for QWASI Push_**


###	Step 5 - Integrate the SDK

1.  Import the QWASI features you wish to utilize.

    ```java
    import qwasi.DeviceManager;
    import qwasi.DeviceManagerCallbacks;
    import qwasi.event.*;
    import qwasi.location.*
    import qwasi.push.*;
    ```

2.  Implement the callback methods for each of the features you will be utilizing in your `MainActivity` class.

    ```java
    public class MainActivity extends Activity implements
        DeviceManagerCallbacks,
	NotificationManagerCallbacks,
	EventManagerCallbacks,
	LocationManagerCallbacks {
    ```

3.  Set the User Token for the device.

	To identify device with QWASI Push you must set the user token of the device. The user token allows QWASI to associate your application installation with a user in the QWASI System.  For instance, if you wish to have a login or registration for your application based off the mobile phone number of the user, after they have logged into your app, you would set that value.

	A typical place to add the userToken is in the main Activity `onCreate` method.  In this case the Activity class references the global `DeviceManager` singleton, and sets the user token.  As mentioned earlier, this can also be made after a user has logged in or registered with the application if desired.  The `this` parameter set would be a class that implements `Context` and contains all the callback functions.

    ```java
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        // Setup the device for Push
        DeviceManager deviceManager = DeviceManager.getShared(this);
        // We don't want to re-register the device if the activity is created again
        if (savedInstanceState == null) {
            // Register our device with a user token
            deviceManager.registerDevice("+12223334444", this);
            // Check for a startup notification
            Notification startupNote = getIntent().
			getParcelableExtra(IntentService.STARTUP_NOTIFICATION);
            if (startupNote != null) {
               // display the notification
               onPushNotification(NotificationManager.getShared(this), startupNote);
            }
        }
    }
    ```


4. After device registration occurs, you should start up the other services.  Below is the complete list of methods you can implement for all the services

    ```java
    /* DeviceManager Callbacks.  The first one here activates the other services, NotificationManager, EventManager and LocationManager */
    @Override
    public void onDeviceRegisterSuccess() {
       // Device is ready, register for services
        DeviceManager dm = DeviceManager.getShared(this);
        dm.getNotificationManager().registerForPushNotifications(this);
        dm.getEventManager().registerForEventServices(this);
        dm.getLocationManager().registerForLocationServices(this);
    }
    public void onDeviceRegisterError(Exception e) { }

    public void onDeviceUnregisterSuccess() { }

    public void onDeviceUnregisterError(Exception e) { }

    public void onPushRegistrationSuccess() {
        // poll for any messages we missed notifications for
	NotificationManager.getShared(this).pollForMessages();
    }

    /* Notification Manager Callbacks */
    public void onPushRegistrationError(Exception e) { }

    public void onPushUnregistrationSuccess() { }

    public void onPushUnregistrationError(Exception e) { }

    public void onPushNotification(final Notification note) {  }

    /* EventManager Callbacks */
    public void onEventRegistrationSuccess() { }

    public void onEventRegistrationError(Exception e) { }

    public void onEventUnregistrationSuccess() { }

    public void onEventUnregistrationError(Exception e) { }

    public void onPostEventSuccess(String event) { }

    public void onPostEventError(String event, Exception e) { }

    /* LocationManager Callbacks */
    public void onLocationRegistrationSuccess() { }

    public void onLocationRegistrationError(Exception e) { }

    public void onLocationUnregistrationSuccess() { }

    public void onLocationUnregistrationError(Exception e) {  }

    public void onLocationServicesDisconnection() {  }

    public void onLocationUpdate(final Location location) {  }

    public void onLocationEnter(final GeoFence geoFence) {  }

    public void onLocationExit(final GeoFence geoFence) {  }
    ```

6.	Posting Event Notifications

	If you would like to send application usage or notifications back to your systems, or to your QWASI AIM Account, we suggest using the built in Event Notification Service. Events can be anything you dream up. To post an event, the `EventManager.postEvent` method must be called.  Its important to note, events can only be posted *AFTER* the `EventManager.onEventRegistrationSuccess` call.

    ```java
    JSONObject data = new JSONObject();

    try {
        data.put("Bar", "100");
    } catch (JSONException e) {
    }

    EventManager.getShared(this).postEvent("foo.bar", data);
    ```

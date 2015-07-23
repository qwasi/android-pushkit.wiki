### Introduction to the QWASI Android Push SDK
The QWASI Android SDK provides push messaging through Google Cloud Messaging (GCM) to Android Devices 4.1.2 and greater. There are several steps required prior to coding your application. This document will step you through those steps. It is assumed that all Google Android Developer accounts have been setup and established.  This document will guide you through setting up _Google Cloud Messaging_ for your Application through the Google Developers Console.  The [next guide](configuring-your-application) will help you configure your Android Studio Project.

###	Requirements

Knowledge of programming languages, the Android SDK and an account with Google developer access is required.

*  [Android SDK](http://developer.android.com/index.html)

*  Android 4.1.2 or greater

*  [Google Developer Account](https://console.developers.google.com/project)

> **_Please Note: If you have already provisioned an application for GCM and created the Project ID and API Key you will only need to configure the QWASI IP Addresses (Step 8)._**

###	Google API Key

In order to deliver GCM messages you must have a valid Android project and API key from Google.
<br>

1.  To start your project click _Create Project_
<br>
![Login Screen](https://raw.githubusercontent.com/qwasi/ios-pushkit/docs/res/AndroidSDK/SDK_1.png)

2. Select an appropriate name and project ID for your project
<br>
![Name](https://raw.githubusercontent.com/qwasi/ios-pushkit/docs/res/AndroidSDK/SDK_2.png)

3. After clicking _Create_ you may need to refresh the browser window. Then click on your project title.
Once you are in your project’s console, make note of the Project Number. We will need this later, as you will need to provide this to QWASI as your Android Sender ID.
<br>![ProjectNum](https://raw.githubusercontent.com/qwasi/ios-pushkit/docs/res/AndroidSDK/SDK_3.png)

4. On the left side menu click _APIs & auth_ and then _APIs_. Locate _Google Cloud Messaging for Android_ and click the _Off_ button on the far right to enable GCM.
<br>
![GCM Enable](https://raw.githubusercontent.com/qwasi/ios-pushkit/docs/res/AndroidSDK/SDK_4.png)

5. Now that GCM for Android is enabled, we need to create a GCM API Key, click _Credentials_ on the left, below _APIs & auth_.

6. On the next screen, click the red _Create New Key_ button under _Public API access_.
<br>
![Create New Key](https://raw.githubusercontent.com/qwasi/ios-pushkit/docs/res/AndroidSDK/SDK_5.png)

7. Select _Server key_
<br>
![New Server Key](https://raw.githubusercontent.com/qwasi/ios-pushkit/docs/res/AndroidSDK/SDK_6.png)

8. On the next screen you will need to enter the IP Address for QWASI API Push Services
    *  **72.32.52.12** for the sandbox server
    *  **64.49.209.124,23.253.112.219,98.129.165.169,162.242.134.194,162.242.134.195** for the production servers
<br>
![IP Addresses](https://raw.githubusercontent.com/qwasi/ios-pushkit/docs/res/AndroidSDK/SDK_7.png)

9. Copy the API Key. You will need to provide this to QWASI.
<br>
![API key](https://raw.githubusercontent.com/qwasi/ios-pushkit/docs/res/AndroidSDK/SDK_8.png)


**_You are now ready to begin creating your application. In the next section we will walk you through creating your application and configuring it for Push using the QWASI Push SDK._**
<br><br>
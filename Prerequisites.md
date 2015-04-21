## Steps

#### Install/Configure Android Studio
* [Install Android Studio](http://developer.android.com/sdk/installing/index.html?pkg=studio)

#### Install/Configure Emulators or Android Devices
There's not only one solution to run an Android application. Below you will find 3 different solutions 
* [Create/Configure an emulator](http://developer.android.com/tools/devices/managing-avds.html)
* [Install](https://www.genymotion.com/#!/download) and [Create/Configure](https://www.genymotion.com/#!/developers/user-guide) GenyMotion emulator
* [Configure an Android device](http://developer.android.com/tools/device.html)

#### Fork the application in Github
* [Fork](https://guides.github.com/activities/forking/) the [Alfresco Android project](https://github.com/Alfresco/alfresco-android-app/fork) on GitHub 

#### Import the project into Android Studio
* VCS > Checkout from version control > GitHub
* Repository URL : **https://github.com/Alfresco/alfresco-android-app.git**
* Clone

#### Populate Private keys
The build process uses some private keys which are not present inside the source code. The missing keys contain information about 
* how we sign the application as defined by [Signing Your Application](http://developer.android.com/tools/publishing/app-signing.html)
* private key used for Alfresco Oauth Cloud as explained by [Alfresco Cloud Signup](http://www.alfresco.com/develop/cloud/signup)

We use global gradle.properties file to import those key as defined in [Gradle Build Environment](https://gradle.org/docs/current/userguide/build_environment.html)

Below you will find a sample of our global gradle.properties.

```properties
RELEASE_STORE_FILE=path/to/your/keystore/
RELEASE_STORE_PASSWORD=password
RELEASE_KEY_ALIAS=alias
RELEASE_KEY_PASSWORD=passowrd

## OAUTH KEYS (only if Alfresco Cloud is required)
OAUTH_API_KEY=key
OAUTH_API_SECRET=secret
OAUTH_CALLBACK=http://www.alfresco.com/mobile-auth-callback.html
OAUTH_SCOPE=public_api
```

## More information
* [Android studio overview](https://developer.android.com/tools/studio/index.html)
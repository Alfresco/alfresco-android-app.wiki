Sometimes configuration might not be enough to fulfill your requirement. In this case you have to fork/override to add your own views and business logic.<br/>

Thanks to Android Gradle Build system, it's easier now to customise an Android application with Android Studio.<br/>

The following steps describe how to create a custom application based on the official Application code base. This version can coexists with the Official Alfresco Application available on the Google play store.<br/>

## Prerequisites
* [Install Android Studio](http://developer.android.com/sdk/installing/index.html?pkg=studio)
* Create/Configure an emulator or Create/Configure an Android device
* [Fork](https://guides.github.com/activities/forking/) & Check out [Alfresco Android project](https://github.com/Alfresco/alfresco-android-app) in github 
* Import the project in Android Studio

## Create custom application
Defined in **\alfresco-mobile-android\build.gradle** we provide a **Gradle Build Variant** named **"custom"**. 

NB : For more information on [Gradle Build Variant](http://developer.android.com/tools/building/configuring-gradle.html#workBuildVariants)

#### Change Application properties
Inside project root folder, Open and edit **[gradle.properties](https://github.com/Alfresco/alfresco-android-app/blob/master/alfresco-mobile-android/gradle.properties)**

Rename all following keys
* **APPLICATION_ID** to  *org.custom.app*
* **PROVIDER_AUTHORITY** to  *org.custom.provider*
* **ACCOUNT_ID** to  *org.custom.account*
* **SYNC_ADAPTER** to  *org.custom.provider.sync*

#### Application Name
Inside **alfresco-mobile-android\src\custom\res\values\** folder, Open/create and edit **[string.xml](https://github.com/Alfresco/alfresco-android-app/blob/master/alfresco-mobile-android/src/custom/res/values/string.xml)**

Rename 
* **app_name** to  *Custom*

#### Application Icons
Alfresco Application has 2 different applications icons:
* **ic_application_icon.png** which is the launcher icon used mostly outside the application.
* **ic_application_logo.png** which is the logo used inside the application.

Inside **alfresco-mobile-android\src\custom\res\drawable-xhdpi\** folder, add/replace **[ic_application_icon.png](https://github.com/Alfresco/alfresco-android-app/blob/master/alfresco-mobile-android/src/custom/res/drawable-xhdpi/ic_application_icon.png)** and/or **[ic_application_logo.png](https://github.com/Alfresco/alfresco-android-app/blob/master/alfresco-mobile-android/src/custom/res/drawable-xhdpi/ic_application_logo.png)**

Redo the same for files in folder 
* alfresco-mobile-android\src\custom\res\drawable-hdpi\
* alfresco-mobile-android\src\custom\res\drawable-mdpi\


## Build the application

####In Android Studio
* Open Build Variants View
* Select **release** for **foundation** project
* Select **customRelease** for **alfresco-mobile-android** project
* Wait the end of the automatic build
* Launch the application

####In command line
* Open Command Prompt Variants View


####More informations
* [Building and Running from Android Studio](http://developer.android.com/tools/building/building-studio.html)
* [Building and Running from the Command Line](http://developer.android.com/tools/building/building-cmdline.html)

#### Optional Modification

#### DEBUG Keys

#### Enable Cloud API

### Add New Language
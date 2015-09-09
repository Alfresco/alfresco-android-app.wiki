## Language Support

Alfresco Android provides support for the following languages (these are the languages supported by Alfresco):

* English (en)
* German (de)
* Spanish (es)
* French (fr)
* Italian (it)
* Japanese (jp)
* Simplified Chinese (zh_CN)

If you wish to provide support additional languages to be used in the Application then it will be necessary to add new language resource files.

## Reference Files

Below a list of references files required to localized the application
* [Application Strings](https://github.com/Alfresco/alfresco-android-app/blob/master/alfresco-mobile-android/src/main/res/values/strings.xml)
* [Application Configuration Strings](https://github.com/Alfresco/alfresco-android-app/blob/master/alfresco-mobile-android/src/main/assets/Configuration/Messages/en_embedded_strings.properties)
* [Foundation Module Strings](https://github.com/Alfresco/alfresco-android-app/blob/master/platform/foundation/src/main/res/values/alfresco_strings.xml)
* [ScanSnap Module Strings](https://github.com/Alfresco/alfresco-android-app/blob/master/extensions/scansnap/src/main/res/values/scansnap_strings.xml)
* [Samsung Module Strings](https://github.com/Alfresco/alfresco-android-app/blob/master/extensions/samsung/src/main/res/values/samsung_strings.xml)

## Crowdin
The community has also started **[Crowdin](https://crowdin.com/project/alfresco-mobile)** project. You will be able to find new languages package. 

## Add aditional language

For each reference file, you need to
* Create the localized folder (if necessary). For example French: src/main/res/values/**values-fr**/strings.xml
* Create a localized file with all translation strings from the reference file.
* Save the file & rebuild the project

## More informations
* [Supporting Different Languages](http://developer.android.com/training/basics/supporting-devices/languages.html)
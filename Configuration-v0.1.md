## Overview

Configuration is based on 3 distinct components:
* Configuration file(s)
* In-App Configuration Service
* In-App Configurable User Interface and Behaviour

Since Alfresco Android 1.5 the mobile application has configurable block. A block can be anything : a view, an action, a theme, an url… The main particularity of each block is it can be modified/customized without requiring any code development. 

Configuration is retrieved by the mobile application via its **Configuration Service**. The service will typically retrieve the configuration from the server the app is currently attached to, however, it is also capable of accepting configuration from other sources, for example, a client application may provide user configuration options allow individual users to customise their app. This service is also responsible for localization.

The **configuration file** is responsible for storing configuration information. This file is created by a developer/administrator/integrator and must respect JSON formatting and conventions defined by the next section. Optionally it’s possible to associate a localization file with the configuration file. 


## Installation

The configuration file will be stored at the following location in the repository:

**/Company Home/Data Dictionary/Mobile/configuration.json**

Optionally it’s possible to create a **"Messages"** folder at the following location in the repository:

**/Company Home/Data Dictionary/Mobile/Messages**

It holds all the localised strings referenced in the config file. The messages folder contains a set of **messages.properties** files that follow the Java resource bundle naming convention. 
English localization must be defined inside the file named **strings.properties**

Other localizations file name must respect the following pattern:
**strings_<locale_code>.properties**

where locale_code can be replaced by 
* fr : French
* it : Italian
* es : Spanish
* de : German
* ja : Japanese
or any other local code

## Configuration blocks

Currently the JSON Configuration file supports 4 Configurable blocks
* **Repository**
* **Profiles**
* **View Groups**
* **Views**

Another top level block is available for versioning purpose called "**Info**"

#### Overview
```json
{
   "info": {},
   "repository": {},
   "profiles": {},
   "view-groups": [],
   "views": {}
 }
```
#### Info
The purpose of this block is to assure backwards compatibility and configuration evolution/versioning. 

Info is **mandatory**

```json
"info": {
   "schema-version": 0.1
}
```

#### Repository
```json
"repository":{
   "share-url": "https://hostname:port/share"
}
```

#### Views
```json
"views" : {
   "<view-id>":
   {
      "label-id": "<label-id>",
      "description-id": "<description-id>",
      "type": "<view-type>",
      "params":
      {
         "<param-name>": "<param-value>"
      }
   }
}
```

#### View Groups
```json
  "view-groups": [
    {
      "id": "<view-group-id>",
      "label-id": "<label-id>",
      "description-id": "<description-id>",
      "items": [
        {
          "item-type": "view-id",
          "view-id": "<view-id>"
        },
        {
          "item-type": "view-group-id",
          "view-group-id": "<view-group-id>"
        },
        {
          "item-type": "view",
          "view": {
            "label-id": "<label-id>",
            "description-id": "<description-id>",
            "type": "<view-type>",
            "form-id": "<form-id>",
            "params": {
              "<param-name>": "<param-value>"
            }
          }
        }
      ]
    }
  ]
```
#### Profiles
```json
{
   "<profile-id>":
   {
      "default": true,
      "label-id": "<label-id>",
      "description-id": "<description-id>",
      "root-view-id": "<view-id> or <view-group-id>"
   }
}
```
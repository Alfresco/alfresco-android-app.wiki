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

### Localization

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

#### Samples

**strings.properties**
```properties
profile.default.title=Default
profile.default.summary=Default profile
home.menu.header=Views
view.properties.title=General
view.properties.description=Default Properties
```

**strings_fr.properties**
```properties
profile.default.title=D\u00e9faut
profile.default.summary=Profile par d\u00e9faut
home.menu.header=Vues par d\u00e9faut
view.properties.title=General
view.properties.description=Description
```


## Configuration blocks

Currently the JSON Configuration file supports 5 Configurable blocks
* **Repository**
* **Profiles**
* **Features**
* **View Groups**
* **Views**

Another top level block is available for versioning purpose called "**Info**"

### Overview
```json
{
   "info": {},
   "repository": {},
   "features": [],
   "profiles": {},
   "view-groups": [],
   "views": {}
 }
```

***

### Info
The purpose of this block is to assure backwards compatibility and configuration evolution/versioning. 

Info is **mandatory**

```json
"info": {
   "schema-version": 0.2
}
```

***Important****: 
- Alfresco Android 1.5 supports only schema-version = **0.1**
- Alfresco Android 1.6+ supports schema-version = **0.1** & **0.2**

***

### Repository
It contains configuration information about the repository.


```json
"repository":{
   "share-url": "https://hostname:port/share"
}
```

***

### Features
It contains configuration information about features which can be activated or deactivated on mobile side.

A feature **must have an unique id and a type**. 
Types are predefined by the mobile application and can optionally allows extra parameters.


```json
"features":[
    {
      "id": "<feature-id>",
      "type": "<feature-type>",
      "enable": true|false
    }
  ],
```

#### Feature Types

**Analytics**
<table>
  <tr align="center">
    <th colspan="1">org.alfresco.client.feature.analytics</th>
  </tr>
  <tr>
    <td colspan="1">Enable or disable Analytics.</td>
  </tr>
</table>


***

### Views
Alfresco Mobile applications are based on multiple View Template. Each of them are customizable and can be reused across the application in different ways. Views can also contains other views. This type of views is called View-groups.

To avoid configuration duplication across the configuration file View configuration block is responsible to store all view configuration in one place. The purpose is to create a dictionary of views configuration that can be reused by other configurable blocks. 

A view **must have an unique id and a type**. 

Types are predefined by the mobile application and can optionally allows extra parameters.
Optionally a label-id and description-id can be attached. 
Label-id is used to display a title.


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

***

### View Groups

Views can also contains other views or groups of views. This type of views is called **View-groups**.

View Groups can be
* referenced by their view id 
* referenced by their view group id
* defined inline 

This mechanism avoids configuration duplication.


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

#### View Types

**Activities**
<table>
  <tr align="center">
    <th colspan="5">org.alfresco.client.view.activities</th>
  </tr>
  <tr>
    <td colspan="5">Displays user’s activities.</td>
  </tr>
  <tr align="center">
    <th>param-name</th>
    <th colspan="2">Description</th>
    <th>Type</th>
    <th>Mandatory</th>
  </tr>
  <tr>
    <td>userName</td>
    <td colspan="2">Displays activities stream for a specific user</td>
    <td>String</td>
    <td>No</td>
  </tr>
  <tr>
    <td>siteShortName</td>
    <td colspan="2">Displays activities stream for a specific site.</td>
    <td>String</td>
    <td>No</td>
  </tr>
</table>


***

**Sites**

<table>
  <tr align="center">
    <th colspan="5">org.alfresco.client.view.sites</th>
  </tr>
  <tr>
    <td colspan="5">Displays a list of sites.<br/>
Displays all sites by default (with no parameters)</td>
  </tr>
  <tr align="center">
    <th>param-name</th>
    <th colspan="2">Description</th>
    <th>Type</th>
    <th>Mandatory</th>
  </tr>
  <tr>
    <td>show</td>
    <td colspan="2">values available : favorites|my|all</td>
    <td>String</td>
    <td>No</td>
  </tr>
</table>

***

**Nodes**

<table>
  <tr align="center">
    <th colspan="5">org.alfresco.client.view.repository</th>
  </tr>
  <tr>
    <td colspan="5">Displays a folder from the repository.<br/>
Displays Company Home folder by default (with no parameters)</td>
  </tr>
  <tr align="center">
    <th>param-name</th>
    <th colspan="2">Description</th>
    <th>Type</th>
    <th>Mandatory</th>
  </tr>
  <tr>
    <td>path</td>
    <td colspan="2">Displays a folder defined by its absolute path</td>
    <td>String</td>
    <td>No (exclusive)</td>
  </tr>
  <tr>
    <td>nodeRef</td>
    <td colspan="2">Displays a folder retrieved by its nodeRef </td>
    <td>String</td>
    <td>No (exclusive)</td>
  </tr>
 <tr>
    <td>siteShortName</td>
    <td colspan="2">Displays the document library folder associated to the specified site</td>
    <td>String</td>
    <td>No (exclusive)</td>
  </tr>
 <tr>
    <td>folderTypeId</td>
    <td colspan="2">Displays the system folder shared|userhome</td>
    <td>String</td>
    <td>No (exclusive)</td>
  </tr>
</table>


<table>
  <tr align="center">
    <th colspan="5">org.alfresco.client.view.repository-search</th>
  </tr>
  <tr>
    <td colspan="5">Displays a list of nodes based on a query.<br/>
By default it display a list of Files</td>
  </tr>
  <tr align="center">
    <th>param-name</th>
    <th colspan="2">Description</th>
    <th>Type</th>
    <th>Mandatory</th>
  </tr>
  <tr>
    <td>keywords</td>
    <td colspan="2">keywords to search</td>
    <td>String</td>
    <td>Yes(exclusive)</td>
  </tr>
  <tr>
    <td>isExact</td>
    <td colspan="2">Exact search. Requires : keywords</td>
    <td>String</td>
    <td>No</td>
  </tr>
 <tr>
    <td>fullText</td>
    <td colspan="2">Fulltext search. Requires : keywords</td>
    <td>String</td>
    <td>No</td>
  </tr>
 <tr>
    <td>searchFolderOnly</td>
    <td colspan="2">Display a list of folders. Requires : keywords</td>
    <td>String</td>
    <td>No</td>
  </tr>
  <tr>
    <td>statement</td>
    <td colspan="2">CMIS query</td>
    <td>String</td>
    <td>Yes (exclusive)</td>
  </tr>
</table>

<table>
  <tr align="center">
    <th colspan="5">org.alfresco.client.view.node-details</th>
  </tr>
  <tr>
    <td colspan="5">Displays the details of a repository node.</td>
  </tr>
  <tr align="center">
    <th>param-name</th>
    <th colspan="2">Description</th>
    <th>Type</th>
    <th>Mandatory</th>
  </tr>
  <tr>
    <td>path</td>
    <td colspan="2">Absolute path to the specified folder or document</td>
    <td>String</td>
    <td>Yes (exclusive)</td>
  </tr>
  <tr>
    <td>nodeRef</td>
    <td colspan="2">NodeRef associated to a folder or document</td>
    <td>String</td>
    <td>Yes (exclusive)</td>
  </tr>
</table>


***

**Favorites**

<table>
  <tr align="center">
    <th colspan="5">org.alfresco.client.view.favorites</th>
  </tr>
  <tr>
    <td colspan="5">Displays list of favorite files and folders</td>
  </tr>
  <tr align="center">
    <th>param-name</th>
    <th colspan="2">Description</th>
    <th>Type</th>
    <th>Mandatory</th>
  </tr>
  <tr>
    <td>filters</td>
    <td colspan="2">Enable a filter object</td>
    <td>Object</td>
    <td>No</td>
  </tr>
<tr>
    <td>filters/mode</td>
    <td colspan="2">Values : all|folders|files</td>
    <td>String</td>
    <td>No</td>
  </tr>
<tr>
</table>

***

**Tasks & Workflow**

<table>
  <tr align="center">
    <th colspan="5">org.alfresco.client.view.tasks</th>
  </tr>
  <tr>
    <td colspan="5">Displays tasks. <br/>Display My tasks by default.</td>
  </tr>
  <tr align="center">
    <th>param-name</th>
    <th colspan="2">Description</th>
    <th>Type</th>
    <th>Mandatory</th>
  </tr>
  <tr>
    <td>filters</td>
    <td colspan="2">Enable a filter object</td>
    <td>Object</td>
    <td>No</td>
  </tr>
   <tr>
    <td>filters/status</td>
    <td colspan="2">Values : any|active|complete</td>
    <td>String</td>
    <td>No</td>
  </tr>
<tr>
    <td>filters/due</td>
    <td colspan="2">Values : today|tomorrow|week|overdue|none</td>
    <td>String</td>
    <td>No</td>
  </tr>
<tr>
    <td>filters/priority</td>
    <td colspan="2">Values :  low|medium|high</td>
    <td>String</td>
    <td>No</td>
  </tr>
<tr>
    <td>filters/assignee</td>
    <td colspan="2">Values :  me|unassigned|all|none</td>
    <td>String</td>
    <td>No</td>
  </tr>
</table>

```json
{
  "item-type": "view",
  "view": {
    "id": "view-task-filter",
    "label-id": "Tasks with Filter",
    "type": "org.alfresco.client.view.tasks",
    "params": {
      "filters": {
        "status": "any|active|complete",
        "due": " today|tomorrow|week|overdue|none",
        "priority": "low|medium|high",
        "assignee": "me|unassigned|all|none"
      }
    }
  }
}
```


***

**Users**
<table>
  <tr align="center">
    <th colspan="5">org.alfresco.client.view.people</th>
  </tr>
  <tr>
    <td colspan="5">Displays a list of users.</td>
  </tr>
  <tr align="center">
    <th>param-name</th>
    <th colspan="2">Description</th>
    <th>Type</th>
    <th>Mandatory</th>
  </tr>
  <tr>
    <td>keywords</td>
    <td colspan="2">Displays a search view for users with the matching keywords.<br/>On OnPremise the keywords can be a query like "User jobtitle:admin"</td>
    <td>String</td>
    <td>Yes (exclusive)</td>
  </tr>
  <tr>
    <td>siteShortName</td>
    <td colspan="2">Displays list of members for a specific site.</td>
    <td>String</td>
    <td>Yes (exclusive)</td>
  </tr>
</table>

<table>
  <tr align="center">
    <th colspan="5">org.alfresco.client.view.person-profile</th>
  </tr>
  <tr>
    <td colspan="5">Displays person profile details.<br/> By Default(no parameters) Displays user profile</td>
  </tr>
  <tr align="center">
    <th>param-name</th>
    <th colspan="2">Description</th>
    <th>Type</th>
    <th>Mandatory</th>
  </tr>
  <tr>
    <td>userName</td>
    <td colspan="2">Displays the profile for the specified username.</td>
    <td>String</td>
    <td>No</td>
  </tr>
</table>

***

**Local Files**

<table>
  <tr align="center">
    <th colspan="5">org.alfresco.client.view.local</th>
  </tr>
  <tr>
    <td colspan="5">Displays a list of most important local folder available inside the device</td>
  </tr>
</table>


<table>
  <tr align="center">
    <th colspan="5">org.alfresco.client.view.local-files</th>
  </tr>
  <tr>
    <td colspan="5">Displays files local to the client.<br/>Displays application download folder by default (with no parameters)</td>
  </tr>
  <tr align="center">
    <th>param-name</th>
    <th colspan="2">Description</th>
    <th>Type</th>
    <th>Mandatory</th>
  </tr>
  <tr>
    <td>path</td>
    <td colspan="2">Absolute path to the specified folder.</td>
    <td>String</td>
    <td>No</td>
  </tr>
</table>

***

**Search**

<table>
  <tr align="center">
    <th colspan="5">org.alfresco.client.view.search</th>
  </tr>
  <tr>
    <td colspan="5">Displays a search view.</td>
  </tr>
</table>


<table>
  <tr align="center">
    <th colspan="5">org.alfresco.client.view.search-advanced</th>
  </tr>
  <tr>
    <td colspan="5">Displays an advanced search view.</td>
  </tr>
  <tr align="center">
    <th>param-name</th>
    <th colspan="2">Description</th>
    <th>Type</th>
    <th>Mandatory</th>
  </tr>
  <tr>
    <td>type</td>
    <td colspan="2">values available : person|document|folder</td>
    <td>String</td>
    <td>Yes</td>
  </tr>
</table>

***

**Sync**

<table>
  <tr align="center">
    <th colspan="5">org.alfresco.client.view.sync</th>
  </tr>
  <tr>
    <td colspan="5">Displays list of synced content</td>
  </tr>
</table>

***


### Profiles
A profile is responsible to bind different configuration into a single unique group. With this approach it would be possible to create different configuration for different use case and for different users.

A configuration file **MUST HAVE at least ONE profile**.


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
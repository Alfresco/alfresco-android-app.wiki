## Overview

## Usage

## Configuration blocks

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
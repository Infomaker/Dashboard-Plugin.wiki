# Concept Admin
<img src="https://plugins-prod.s3.amazonaws.com/se-infomaker-dashboard-concept-admin/1-2-0/icon.png" width="100">

>`Version: 1.4.0`

## ❗️Important notice when updating to version `^1.3.0` from prior versions❗
- Added support for channel/section types
```json
    "conceptTypes" : {
        "channel": {
            "id": "channel",
            "type": "channel",
            "icon": "feed"
        },
        "section" : {
            "id": "section",
            "type": "section",
            "icon": "flag"
        }
    }
```
- Added associated with relation (required extra config + OC config)
```json
    "propertyMap": {
        [...]
        "associatedWith": {
                "uuid": "uuid",
                "property": "ConceptAssociateRelations",
                "name": "ConceptName",
                "type": "ConceptImType",
                "typeFull": "ConceptImTypeFull",
                "subtype": "ConceptImSubTypeFull",
                "status": "ConceptStatus",
                "avatar": {
                    "property": "ConceptAvatarRelation",
                    "avatarIdentifier": "uuid",
                    "uuid": "uuid",
                    "filename": "Filename"
                }
        },
    }
```

## Description
Concept admin is a Dashboard-Plugin with the goal to manage Concepts. In order for this plugin to work there are some prerequisites.

## Installation & Configuration
### Install
in your dashboard go to > plugins > install plugin >
- Prod: `https://plugins-prod.s3.amazonaws.com/se-infomaker-dashboard-concept-admin/{{VERSION}}`
- Stage: `https://plugins-stage.s3.amazonaws.com/se-infomaker-dashboard-concept-admin/{{VERSION}}`
- Dev: `https://plugins-dev.s3.amazonaws.com/se-infomaker-dashboard-concept-admin/{{VERSION}}`

### Prerequisites:
- OpenContent >=2.1
- Dashboard version >=1.10.0 
- Dashboard has LCC-plugin (version >= 1.2.1) active with your OC credentials setup as a content provider 
- Dashboard has ICP-plugin (version >= 1.0.0) active and configured in order for images to work
- Dashboard has DNA-plugin (version >= 1.0.1) active and allowing notifications
- OpenContent has a config for the specific content type "Concept" `contact support for more info`
- OpenContent has a user config that allows the mapped content provider in LCC to read/write
- A valid plugin config (see below)

### Required plugins:
##### [LCC Agent](https://github.com/Infomaker/Dashboard-Plugin/wiki/Live-Content-Cloud-Agent-(LCC))

##### [ICP Agent](https://github.com/Infomaker/Dashboard-Plugin/wiki/Image-Content-Provider-Agent-(ICP))

##### [DNA Agent](https://github.com/Infomaker/Dashboard-Plugin/wiki/Dashboard-Notifications-Agent-(DNA))

## [Concept Admin Release Notes](https://github.com/Infomaker/Dashboard-Plugin/wiki/Concept-Admin-Release-Notes)

## What's new:
#### 1.4.0
- Support set default values for `Status, Notes` for created new Concept

#### 1.3.0
- Added performance optimizations to map polygon functionality (Douglas Peucker alogorithm)
- Added associated with functionality
- Updated xml-handler
- Fixed intersection radius scales with zoom
- Fixed multipolygon intersections

![dashboard-concept-admin](https://s3-eu-west-1.amazonaws.com/dashboard-graphics/Concept-Admin.gif)

## Upload custom avatars `V2.0.0 stage`
- Open an existing Concept OR create a new one.
- If you updating a Concept Click on `Edit Concept`
- Click on `Media` tab
- Select `upload` type from the upload icon
- Browse for the image you want to upload
- Click `Save changes` if you updating a concept OR `Create` if you creating a new one

![dashboard-concept-admin](https://s3-eu-west-1.amazonaws.com/dashboard-graphics/concept-admin-upload-avatar.gif)

### Configure
The plugin needs to be configured with LCC, ICP and Writer endpoints, and providers.
- go to Plugins > Concept Admin Plugin > settings
- add your own config inside the configEditor field

### Example config
* [A full config example can be found here](https://github.com/Infomaker/Dashboard-Plugin/wiki/Concept-Admin-Config)
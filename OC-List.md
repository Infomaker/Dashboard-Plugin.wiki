# OC-List
<img src="https://plugins-prod.s3.amazonaws.com/se-infomaker-dashboard-oc-list/2-2-0/icon.png" width="100">

>`Version: 3.0.0 DEV`

>`Version: 2.2.1`

## Description
OC-list is a Dashboard-Plugin with the goal to manage Lists and Packages in OpenContent. In order for this plugin to work there are some prerequisites.

## Installation & Configuration
### Install
in your dashboard go to > plugins > install plugin >
- Prod: `https://plugins-prod.s3.amazonaws.com/se-infomaker-dashboard-oc-list/{{VERSION}}`
- Stage: `https://plugins-stage.s3.amazonaws.com/se-infomaker-dashboard-oc-list/{{VERSION}}`
- Dev: `https://plugins-dev.s3.amazonaws.com/se-infomaker-dashboard-oc-list/{{VERSION}}`

### Prerequisites:
- OpenContent >=2.1
- Dashboard version >1.0.0-rc.0 ( >1.1.0-rc.0 for full language feature support ) 
- Dashboard has LCC-plugin (version >= 1.2.1) active with your OC credentials setup as a content provider 
- Dashboard has ICP-plugin (version >= 1.0.0) active and configured in order for images to work
- OpenContent has a config for the specific content types: "List" & "Package" (see below)
- OpenContent has a user config that allows the mapped content provider in LCC to read/write
- A valid plugin config (see below)

### What's new:
- Reverted functionality for displaying missing articles
- Fixed bug crashing list display in modal

### Required plugins:
##### [LCC Agent](https://github.com/Infomaker/Dashboard-Plugin/wiki/Live-Content-Cloud-Agent-(LCC))

##### [ICP Agent](https://github.com/Infomaker/Dashboard-Plugin/wiki/Image-Content-Provider-Agent-(ICP))

##### [DNA Agent](https://github.com/Infomaker/Dashboard-Plugin/wiki/Dashboard-Notifications-Agent-(DNA))

## [OC-List Release Notes](https://github.com/Infomaker/Dashboard-Plugin/wiki/OC-List-Release-Notes)

![dashboard-oc-list](https://s3-eu-west-1.amazonaws.com/dashboard-graphics/OC-List.gif)

### Configure
The plugin needs to be configured with LCC, ICP providers and DNA.
- go to Plugins > OC-List Plugin > settings
- add your own config inside the configEditor field

#### OC-List template-config
![dashboard-oc-list-template-config](https://s3-eu-west-1.amazonaws.com/dashboard-graphics/oc-list-template-config.png)

### Example config
* [A full config example can be found here](https://github.com/Infomaker/Dashboard-Plugin/wiki/OC-List-Config)
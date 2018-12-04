# Newsday Planner (NPL) Plugin

## Getting started
<img src="https://plugins-prod.s3.amazonaws.com/se-infomaker-dashboardnewsplanner-lcc/1-5-2/icon.png" width="100">

>`Stage-Version: 2.3.1`
>`Prod-Version: 2.2.1`

List and search articles and content based on 'Newsday Planner' configuration using LCC.

![dashboard-newsplanner](https://s3-eu-west-1.amazonaws.com/dashboard-graphics/Newsday+Planner+1.png)

### Installing
in your dashboard go to > plugins > install plugin >

- Stage: `https://plugins-stage.s3.amazonaws.com/se-infomaker-dashboardnewsplanner-lcc/{{VERSION}}`
- Prod: `https://plugins-prod.s3.amazonaws.com/se-infomaker-dashboardnewsplanner-lcc/{{VERSION}}`

#### Required plugins:
##### [LCC Agent](https://github.com/Infomaker/Dashboard-Plugin/wiki/Live-Content-Cloud-Agent-(LCC))

##### [ICP Agent](https://github.com/Infomaker/Dashboard-Plugin/wiki/Image-Content-Provider-Agent-(ICP))

##### [DNA Agent](https://github.com/Infomaker/Dashboard-Plugin/wiki/Dashboard-Notifications-Agent-(DNA))

### [Newsday Planner Release Notes.](https://github.com/Infomaker/Dashboard-Plugin/wiki/Newsday-Planner-Release-Notes)


## What's new `Stage`
- Improve DND functionality.
- Fix updating articles with `Infocaster`.
- Fixed performance issues, More faster App 💪. 

## What's new `Prod`
- Disable drag and drop while still updating a dnd action.

***
**In order to make DND works you should add `articleExtractors` config and must have v1.4.0 or higher of [LCC Agent](https://github.com/Infomaker/Dashboard-Plugin/wiki/Live-Content-Cloud-Agent-(LCC))**
**And add `PubStart, PubStop, WriterHasPublishedVersion` in ocProperties in your config**
***

### Configured with a Newsday Planner Settings
- go to > settings.
- add OpenContent LCC ContentProvider name.
- add QueryStreamer LCC ContentProvider name.
- and add your Newsday Planner config inside the config editor.
- and then click save.

![dashboard-newsplanner-config](https://s3-eu-west-1.amazonaws.com/dashboard-graphics/Newsday+Planner-DND.gif)

## Example config:

* [A full confiig example can be found here. ](https://github.com/Infomaker/Dashboard-Plugin/wiki/Newsday-Planner-Config)
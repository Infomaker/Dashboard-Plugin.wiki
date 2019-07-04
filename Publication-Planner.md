# Publication Planner
**Known as Newsday Planner (NPL)**

## Getting started
<img src="https://plugins-prod.s3.amazonaws.com/se-infomaker-dashboardnewsplanner-lcc/2-3-0/icon.png" width="100">

>`Version: 3.1.0`

>`Version: 4.3.0 (IMID)`

List and search articles using LCC.

⚠️⚠️⚠️

**In order to make DND work you should check following:**
- LCC is of version 1.4.0 or higher
- `articleExtractors` is configured
- `publisherId` is configured
- `PubStart, PubStop, WriterHasPublishedVersion` is configured in ocProperties config

_v4.3.0 (IMID)_

**Using proxy**
- Configure Writer to allow requests from Dashboard IP

**Using fetch**
- Configure Writer to allow Dashboard domain to do CORS requests

⚠️⚠️⚠️

![dashboard-newsplanner](https://s3-eu-west-1.amazonaws.com/dashboard-graphics/Newsday+Planner+1.png)

### Installing
in your dashboard go to > plugins > install plugin >

- Stage: `https://plugins-stage.s3.amazonaws.com/se-infomaker-dashboardnewsplanner-lcc/{{VERSION}}`
- Prod: `https://plugins-prod.s3.amazonaws.com/se-infomaker-dashboardnewsplanner-lcc/{{VERSION}}`
- IMID: `https://plugins-imid-dev.s3.amazonaws.com/se-infomaker-dashboardnewsplanner-lcc/{{VERSION}}`

#### Required plugins:
##### [LCC Agent](https://github.com/Infomaker/Dashboard-Plugin/wiki/Live-Content-Cloud-Agent-(LCC))

##### [ICP Agent](https://github.com/Infomaker/Dashboard-Plugin/wiki/Image-Content-Provider-Agent-(ICP))

##### [DNA Agent](https://github.com/Infomaker/Dashboard-Plugin/wiki/Dashboard-Notifications-Agent-(DNA))

### [Publication Planner Release Notes.](https://github.com/Infomaker/Dashboard-Plugin/wiki/Publication-Planner-Release-Notes)

## What's new
- Display slugline under the headline in article card from config.

### Configured with a Publication Planner Settings
- go to > settings.
- add OpenContent LCC ContentProvider name.
- add QueryStreamer LCC ContentProvider name.
- and add your Newsday Planner config inside the config editor.
- and then click save.

![dashboard-newsplanner-config](https://s3-eu-west-1.amazonaws.com/dashboard-graphics/Newsday+Planner-DND.gif)

## Example config:

* [A full confiig example can be found here. ](https://github.com/Infomaker/Dashboard-Plugin/wiki/Publication-Planner-Config)
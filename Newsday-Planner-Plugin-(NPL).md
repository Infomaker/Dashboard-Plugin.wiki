# Newsday Planner (NPL) Plugin

## Getting started
<img src="https://plugins-prod.s3.amazonaws.com/se-infomaker-dashboardnewsplanner-lcc/1-5-0/icon.png" width="100">

>`Version: 1.5.0`

List and search articles and content based on 'Newsday Planner' configuration using LCC.

![dashboard-newsplanner](https://s3-eu-west-1.amazonaws.com/dashboard-graphics/Newsday+Planner+1.png)

### Installing
in your dashboard go to > plugins > install plugin >

- Stage: `https://plugins-stage.s3.amazonaws.com/se-infomaker-dashboardnewsplanner-lcc/{{VERSION}}`
- Prod: `https://plugins-prod.s3.amazonaws.com/se-infomaker-dashboardnewsplanner-lcc/{{VERSION}}`

#### Required plugins:
##### [LCC Agent](https://github.com/Infomaker/Dashboard-Plugin/wiki/Live-Content-Cloud-Agent-(LCC))
- `https://plugins-prod.s3.amazonaws.com/io-infomaker-lcc/1-2-1`
##### [ICP Agent](https://github.com/Infomaker/Dashboard-Plugin/wiki/Image-Content-Provider-Agent-(ICP))
- `https://plugins-prod.s3-eu-west-1.amazonaws.com/se-infomaker-icp/1-0-0`
##### [DNA Agent](https://github.com/Infomaker/Dashboard-Plugin/wiki/Dashboard-Notifications-Agent-(DNA))
- `https://plugins-stage.s3.amazonaws.com/se-infomaker-dna-agent`
##### [UA-T Agent](https://github.com/Infomaker/Dashboard-Plugin/wiki/Writer-UA-Tracker-(UAT))
- `https://plugins-stage.s3.amazonaws.com/se-infomaker-dashboard-ua-tracker/v1`

### [Newsday Planner Release Notes.](https://github.com/Infomaker/Dashboard-Plugin/wiki/Newsday-Planner-Release-Notes)

## What's new
- More lighter version 💪.
- Fixed overlay icons in article's cards.
- Fetch prudects icons with the new concept-plugin.

## **In order to make DND works you should add "articleExtractors" & "uaTrackerProvider" config**
## **And add `PubStart, PubStop, WriterHasPublishedVersion` in ocProperties in your config**

## Set your new Config Settings
```js
{
    ...
    "ocProperties": {
        ...
        "ConceptRelations.ConceptAvatarRelation.uuid"
    },
    ...
    "propertiesFilter": [
        {
            "property": "ConceptRelations",
            "q": "ConceptImType:channel"
        }
    ],
    ...
    "articleExtractors": {
        "pubStatus": "PUBSTATUS_EXTRACTOR_XPATH",
        "pubStop": "PUBSTOP_EXTRACTOR_XPATH",
        "pubStart": "PUBSTART_EXTRACTOR_XPATH",
        "pubDate": "PUBDATE_EXTRACTOR_XPATH",
        "hasPublishedVersion": "WRITERHASPUBLISHEDVERSION_EXTRACTOR_XPATH"
    },
    ...
    "uaTrackerProvider": "YOUR_UAT_PROVIDER_NAME_FROM_UA-T_PLUGIN_SETTINGS",
    ...
    "configVersion": 3, //Change the value every time you make any changes in config settings, to get the new config and avoid cached config.
    ...
    "maxArticles": 20, //Set a specific articles number to be displayed in all articles slots.
    ...
    "icpProperties": {
        "provider": "YOUR_PROVIDER_NAME_FROM_ICP_PLUGIN_SETTINGS",
		"function": "YOUR_PROVIDER_FUNCTION_FROM_ICP_PLUGIN_SETTINGS"
    },
    ...
    "writer": {
        "url": "YOUR_WRITER_ENDPOINT",
        "tabs": true, //To use tabs in Writer plugin inside Dashboard if editArticleInModal is true.
        "editArticleInModal": true //To edit article inside Dashboard in Modal.
    },
    ...
    "dateSearch": {
        "today": true, //For displaying today button, to get today date.
        "changeWithScroll": true, //To change date search with mouse wheel on hovering date selector and scrolling.
    },
    ...
}
```

### Configured with a Newsday Planner Settings
- go to > settings.
- add OpenContent LCC ContentProvider name.
- add QueryStreamer LCC ContentProvider name.
- and add your Newsday Planner config inside the config editor.
- and then click save.

![dashboard-newsplanner-config](https://s3-eu-west-1.amazonaws.com/dashboard-graphics/Newsday+Planner-DND.gif)

## Example config:

* [A full confiig example can be found here. ](https://github.com/Infomaker/Dashboard-Plugin/wiki/Newsday-Planner-Config)
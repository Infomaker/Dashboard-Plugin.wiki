# Newsday Planner (NPL) Plugin

## Getting started
<img src="https://plugins-stage.s3.amazonaws.com/se-infomaker-dashboardnewsplanner-lcc/v1/icon.png" width="100">

>`Version: 1.1.0`

List and search articles and content based on 'Newsplanner' configuration using LCC.

![dashboard-newsplanner](https://s3-eu-west-1.amazonaws.com/dashboard-graphics/Newsday+Planner+1.png)
### Installing
in your dashboard go to > plugins > install plugin >
- Stage: `https://plugins-stage.s3.amazonaws.com/se-infomaker-dashboardnewsplanner-lcc/v1`
- Prod: `https://plugins-prod.s3.amazonaws.com/se-infomaker-dashboardnewsplanner-lcc/v1`
#### Required plugins:

##### [LCC Agent](https://github.com/Infomaker/Dashboard-Plugin/wiki/Live-Content-Cloud-Agent-(LCC))
- `https://plugins-prod.s3.amazonaws.com/io-infomaker-lcc/1-2-1`
##### [ICP Agent](https://github.com/Infomaker/Dashboard-Plugin/wiki/Image-Content-Provider-Agent-(ICP))
- `https://plugins-prod.s3-eu-west-1.amazonaws.com/se-infomaker-icp/1-0-0`
#### Recommended plugins:

##### [DNA Agent](https://github.com/Infomaker/Dashboard-Plugin/wiki/Dashboard-Notifications-Agent-(DNA))
- `https://plugins-stage.s3.amazonaws.com/se-infomaker-dna-agent`


## What's the new
- Use Dashboard GUI.Card to view articles in more clear way.
- Use `ICP Agent Plugin` to load all articles pictures from `OC`.
- Moved `Secure Imgix Host / Secure Imgix Token` settings to `ICP Plugin`
- Fix swipe articles slots with plannerInterval: `week / day`.
- Fix editing article in Modal issues.
- Fix hide selections buttons.
- Edit article in wide Modal to have more space with editing in Writer Plugin.
- Fix mouseoverProperty in config.
- Added new configurable settings:
    - icpProperties:
        - Set `ICP Plugin` properties to fitch articles picture from `OC`
    - dateSearch:
        - Get today date button.
        - Change date search by scrolling with mouse wheel.
    - maxArticles:
        - Set max articles numbers to be displayed in all articles slot.
    - configVersion:
        - Set config version to avoid cached config.

## TODO:
- Support Drag-Drop articles between slots.
- Support Drag-Drop articles from WriterStartPage Plugin.

## Set your new Config Settings
```js
{
    ...
    "configVersion": 2, //Change the value every time you make any changes in config settings, to get the new config and avoid cached config.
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
        "tabs": true,
        "editArticleInModal": true
    },
    ...
    "dateSearch": {
        "today": true, //For displaying today button, to get today date.
        "changeWithScroll": true, //To change date search with mouse wheel on hovering date selector and scrolling.
    },
    ...
    "selections": {
        ...
        "SELECTION_NAME": [
            ...
            {
                ...
                "checked": true,
                "hidden": true, //Hide selection button with passed default checked "true or false"
                ...
            },
            ....
        ],
        ...
    },
    ...
    "articlePropertyMap": {
        ...
            "MouseoverProperty": "Status", //One of articlePropertyMap properties.
        ...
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

![dashboard-newsplanner-config](https://s3-eu-west-1.amazonaws.com/dashboard-graphics/NewsPlanner-config.gif)

## Example config:

* [A full confiig example can be found here. ](https://github.com/Infomaker/Dashboard-Newsplanner/blob/master/src/js/components/plugin/config.json)
* [An overrides example used in a specific workspace to display a Newsplanner with a full week](https://github.com/Infomaker/Dashboard-Newsplanner/blob/master/src/js/components/plugin/config_week.json)

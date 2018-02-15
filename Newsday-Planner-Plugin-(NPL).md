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


```js
{
    "configVersion": 2,
    "icpProperties": {
        "provider": ICP_PROVIDER_NAME,
        "function": "default"
        "width": 70,
        "height": 40
    },
    "writer": {
        "url": WRITER_ENDPOINT, //"https://writer.demo.imit.infomaker.io"
        "editArticleInModal": true,
        "tabs": true
    },
    "dateSearch": {
        "today": true,
        "changeWithScroll": false
    },
    "maxArticles": 10,
    "plannerInterval": "day",
    "plannerLocale": "sv",
    "articleDateFormat": "LT",
    "ocSort": [],
    "articleContentType": "Article",
    "articleType": "",
    "ocProperties": [
        "uuid",
        "Headline",
        "WriterAuthors",
        "Status",
        "PubStart",
        "PubStop",
        "IsPlus",
        "ImageUuids",
        "Channels",
        "Section",
        "WriterServices",
        "Pubdate",
        "Sections",
        "updated",
        "WriterHasPublishedVersion"
    ],
    "articlePropertyMap": {
        "Uuid": "uuid",
        "ImageURIs": "ImageUuids",
        "Status": "Status",
        "MouseoverProperty": "Status",
        "Premium": "IsPlus",
        "Published": "Pubdate",
        "PubStart": "PubStart",
        "PubStop": "PubStop",
        "Channels": "Sections",
        "ContentProfiles": "",
        "Authors": "WriterAuthors",
        "Headline": "Headline",
        "Products": "WriterServices",
        "HasPublishedVersion": "WriterHasPublishedVersion",
        "Updated": "updated"
    },
    "filter": {
        "placeholder": "Avdelning(ar)",
        "field": "Sections",
        "options": [
            "Nyheter",
            "Affärsliv",
            "Sport",
            "Hockeybloggen",
            "Åsikter",
            "Nöje & Kultur",
            "Familj"
        ]
    },
    "togglers": [
        {
            "label": "TT",
            "checked": false,
            "query": "AND NOT (Authors:TT)",
            "match": { "Authors": "TT" }
        }
    ],
    "selections": {
        "Products": [
            {
                "name": "SDS",
                "value": "sydsvenskan",
                "field": "Products",
                "checked": true,
                "multivalue": true
            },
            {
                "name": "HD",
                "value": "hd",
                "field": "Products",
                "checked": true,
                "multivalue": true
            },
            {
                "name": "8till5",
                "value": "8till5",
                "field": "Products",
                "checked": false,
                "multivalue": true
            }
        ],
        "Nyhetsvärde": [
            {
                "name": 1,
                "value": 1,
                "field": "Newsvalue",
                "checked": false
            },
            {
                "name": 2,
                "value": 2,
                "field": "Newsvalue",
                "checked": true
            },
            {
                "name": 3,
                "value": 3,
                "field": "Newsvalue",
                "checked": true
            },
            {
                "name": 4,
                "value": 4,
                "field": "Newsvalue",
                "checked": true
            },
            {
                "name": 5,
                "value": 5,
                "field": "Newsvalue",
                "checked": true
            },
            {
                "name": 6,
                "value": 6,
                "field": "Newsvalue",
                "checked": true
            }
        ]
    },
    "slots": [
        {
            "name": "Morgon/Förmiddag",
            "description": "",
            "offset": {
                "startDays": 0,
                "endDays": 0,
                "time": {
                    "start": {
                        "hour": 4,
                        "minute": 0,
                        "second": 0
                    },
                    "end": {
                        "hour": 11,
                        "minute": 59,
                        "second": 59
                    }
                }
            }
        },
        {
            "name": "Eftermiddag",
            "description": "",
            "offset": {
                "startDays": 0,
                "endDays": 0,
                "time": {
                    "start": {
                        "hour": 12,
                        "minute": 0,
                        "second": 0
                    },
                    "end": {
                        "hour": 15,
                        "minute": 59,
                        "second": 59
                    }
                }
            }
        },
        {
            "name": "Kväll",
            "description": "",
            "offset": {
                "startDays": 0,
                "endDays": 1,
                "time": {
                    "start": {
                        "hour": 16,
                        "minute": 0,
                        "second": 0
                    },
                    "end": {
                        "hour": 0,
                        "minute": 29,
                        "second": 59
                    }
                }
            }
        },
        {
            "name": "Natt",
            "description": "",
            "offset": {
                "startDays": 1,
                "endDays": 1,
                "time": {
                    "start": {
                        "hour": 0,
                        "minute": 30,
                        "second": 0
                    },
                    "end": {
                        "hour": 3,
                        "minute": 59,
                        "second": 59
                    }
                }
            }
        }
    ],
    "icons": [
        {
            "name": "sydsvenskan",
            "data": "data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iODgiIGhlaWdodD0iOTkiIHZpZXdCb3g9IjAgMCA4OCA5OSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj48dGl0bGU+VW50aXRsZWQgNTwvdGl0bGU+PHBhdGggZD0iTTM1LjQ2NiA0Mi4xMThsLjc0LS4yNDcgNy42NDUtMi45NmguMzdsMS43MjcuNzUyLTIuMzMgMS4xMTUtNC45MjYgMS44NTUtMi45NTguOTktLjI2Ny0xLjUwNWgtLjAwMXptMTQuOTIyLTcuNzdzMS4zNTctLjM3IDcuMzk4LTEuNDhjLjQ2LS42MDUuOTYtMS4xODIgMS40OS0xLjcyNi4wOC41Ny4zNCAxLjA5Ljc0IDEuNDguMzYtLjEyLjczLS4yMSAxLjExLS4yNC4yLjM5LjMzLjgxLjM3IDEuMjQtMi4yOC44OS00LjQ3IDIuMDEtNi41MyAzLjM0LjE3LjE4LjI5LjM5LjM3LjYyLS44Mi4xNC0xLjQ3Ljc4LTEuNiAxLjYxLS43NS4xNi0xLjQ5LjM2LTIuMjEuNjJsLTEuMTEtNC4wNmMtLjEyLS40NC0uMTItLjkxIDAtMS4zNXYtLjAxbC0uMDI4LS4wNDR6TTI5LjQyNCA2Mi4yMzRjLjA2Mi40NS4wNjIuOTA1IDAgMS4zNTRhNi41ODYgNi41ODYgMCAwIDEgMS42MDQtLjEyMmwtMS40OC42MTUuNzQgMS4zNTRhOC41IDguNSAwIDAgMS0xLjExLS44NjVjLS4yNTcuNS0uNTkuOTYtLjk4NiAxLjM2IDAgMCAuMTIyLS41LjM3LTEuNjEtLjMyNi4wNi0uNjU2LjEtLjk4Ny4xMmgtLjQ5bDEuMjQtLjVjLS4yNi0uNTEtLjU1LTEuMDEtLjg3LTEuNDguNS4yNS45OS44NiAxLjM1Ljk5bC42LTEuMjMuMDE5LjAxNHptMjEuNTgtNTMuMjgyYy44MjQtLjA1IDEuNTgzLjQ1IDEuODUgMS4yMy4wMy41OC0uMTQ0IDEuMTUtLjQ4OCAxLjYxLS4yNy4yLS41Ni4zNi0uODYuNS4zOC0uMjQgMC0uNzMtLjQ5LS42MXYtLjQ5YS42NDQuNjQ0IDAgMCAwLS4zNi0uMjRjLS4xOS0uMDgtLjQtLjEzLS42MS0uMTIuMTMtLjM3LS43NC0uMzctLjc0LS4zNy4xNy0uODMuODktMS40NCAxLjczLTEuNDdoLS4wMmwtLjAxMy0uMDRoLjAwMXptLTcuMzc0IDIzLjE4aC4xMjVhMTUuNjAzIDE1LjYwMyAwIDAgMS0zLjMyIDMuNzEgNC42NCA0LjY0IDAgMCAwIDIuNTk0IDEuMzZjLS43NC4xMy0yLjU4MiAxLjI0LTMuNDQ3IDEuMzZhMS43ODYgMS43ODYgMCAwIDAtLjYxNC0uMzdjLS45NTYtLjY3LTEuODYtMS40MS0yLjcwNy0yLjIyLS43NC0uOTgtMy41NzItMy4wOC0zLjA4My02LjI5LjkuNDQgMS45ODQuMTggMi41OTQtLjYxYTQuNDE5IDQuNDE5IDAgMCAxLTIuMDkzLTQuMDdjLjgwOC41NiAxLjc0NC45IDIuNzIuOTkuNzktLjIzIDEuNTEtLjY1IDIuMS0xLjIzLTIuMjE4LTEuNzMtMi4zNDMtMy41OC0yLjIxOC00LjE5IDAgMCAyLjIxOC42MiA0LjMxLTEuOTgtMi40NjMuNjItMi4zNDItMi45Ni0yLjIxNy0yLjQ3IDEuODUuMzcgMy4zMy0xLjYgMy4zMy0xLjYtMy44MjMtLjI1LTMuMjA4LTQuNTYtMy40NTItNS41NSAxLjExNi0xLjExIDIuOTU4LTEuNiA0LjItMi4zNGwuNS0uNWMtMS4yMy0uMDYtMi40NjUtLjA2LTMuNjk3IDBsMi4zNC0xLjk4di0uMTFjLTIuMDEuMi00LjAzLjI4LTYuMDUuMjRhNy40OSA3LjQ5IDAgMCAwLS45My0zLjY3Yy0uMzQtLjMyMi0uNzctLjU0LTEuMjQtLjYxMnYuMjVjLjU4Ljg3Ljc2IDEuOTQ3LjQ5IDIuOTYtLjMzLS42MDUtLjctMS4xOC0xLjExLTEuNzMtLjYyLS40OS0xLjIzLTEuMjMtMi4xLS43NC42Mi45OSAxLjg1IDEuOTc2IDEuNiAzLjIxLTEuOTcuNzQtNC4wNiAwLTUuOTIuMTJsLS4xMSAyLjJjLS43NC0uMTIzLTEuNDgtMS4xMS0yLjIyLTEuMjMzLTEuNTkuNDktMy4wOS45OS00LjggMS40OC0xLjYxIDAtMy41OC0uNjEzLTQuOTMtLjEyMi0uNjIuMTItMS4yMy0uMTMtLjc0IDEuMzUtLjc0LjQ4LTEuMTEtLjc0LTEuODUtLjUxYTguMDU3IDguMDU3IDAgMCAwLTIuODMgMi41OGMtLjIzLjQ2LS4xMyAxLjAxLjI1IDEuMzYgMS40OCAwIDMuMDguMTIgNC40NC4yNC40Ni4wMi45MS4xMDcgMS4zNS4yNS0xLjYuMjQ0LTQuMzEuNDktNS4xOCAyLjM0YTQuNjU4IDQuNjU4IDAgMCAwIDIuOTYgMi43MWMuODY2IDAgMS40OTMtLjk5IDEuOTgtMS40OCAxLjI0LS4zNyAxLjQ4LS43NCA2LjI5MiAxLjQ4IDIuMzQuNDkgNS4wNi0xLjM1NSA2LjI5LTEuNDhsLTQuMTg4IDIuNDdjLTMuMzI0IDIuMjItNi43OCA0LjY4Ny04Ljg3IDcuNjQ1LTEuODUgMi40NjctMy40NTQgNi43OC0xLjczIDEyLjU3NS4xMjUuNzQgMS4xMSAxLjg1IDEuMTEgMi40NjQtMi44My0xLjExLTYuOTAzLTIuNTktOS44Ni0zLjQ1N2ExLjcwNiAxLjcwNiAwIDAgMC0xLjM1NCAwYy0uOTM0LjY2LTEuNzMgMS41LTIuMzQ1IDIuNDY1LjM1IDEuOTQuODg4IDMuODQgMS42MSA1LjY4IDIuMSAzLjQ2IDIuNTkgNy42NCAzLjIxIDExLjcyLjI0NSAxLjQ4IDIuODMgMS4xMSAzLjQ1IDIuMzQuODY1IDMuMDggMi44MyA2LjY1NCA2LjE2NiA2LjkwNXYuMTNjMC0uMTE0LjEyNy0uMTE0LjI0NC0uMTE0di03LjVjLTEuMzA3LjI0LTIuNjQ2LjI0LTMuOTUgMGwuMzc0LTIuMzQ1Yy0uMzYtLjk4LTEuNjEtMS40OC0yLjM0LTIuMDktMS4yMy0yLjk2LTEuMzYtNi42NTYtMS44NS05Ljk5YTQ2LjIyIDQ2LjIyIDAgMCAwIDkuMjUgNi41NGMxLjM1LjM3IDEuODUtLjEzIDIuOTUtLjg3YTM3Ljg1IDM3Ljg1IDAgMCAwIDQuNjkgNS4xOWMtLjYyLjYxLTEuODYgMi4wOS0zLjA5IDEuNi0xLjIzLS4zNy0xLjk3LTEuODUtMi40Ny0yLjk2LS40OS4zNy0uOTg3LjM3LTEuNDguNzQgMCAxLjYgMS4yMzUgMi45NyAxLjczIDQuNDVhNC42NjggNC42NjggMCAwIDAgNC4wNyAxLjk3Yy4yNDMuNzQtLjQ5NyAxLjIzLTEuMTEgMS43My42MS41MiAxLjI3Ljk3IDEuOTcxIDEuMzUgMi43Mi0uNzQgMy4wOC0zLjY5NCA0Ljk0LTUuNDI0IDYuNTM3IDQuNTcgMTAuNDg1IDQuNTcgMTcuMTQzIDQuODE1LS40OTYgNC4xOTUtLjc0IDcuMjc3Ljk4MyA5Ljk5IDIuMjMgMy41NyA0Ljk0IDQuNTYgMTEuMTEgNy4wMy0yIDIuODItNC4xOCA1LjUtNi41NCA4LjAyLTEuMzUgMS40OC0xLjcyIDIuMDktMy40NSAzLjgxOC0uMTIzLjQ5My44NjcgMS4yMzMuNzQgMS42MDRsLTIuNTg1LjM3Yy0yLjA5IDEuMjMtMy40NSAyLjQ3LTMuNDUgNC40NGg4LjI2bC4zOC0uMzc0Yy4yMi0uODQ0LjU5NS0xLjY0IDEuMTE1LTIuMzQgMC0uMzgtMS42MDUtLjk5LTEuMzU0LTEuNDguNDk1LS4xMyAyLjIyLS41IDIuMjItLjUuMzctLjYyLjQ5NC0xLjM2Ljg2NS0xLjg1LjgwNS0xLjQ4IDEuOC0yLjg1IDIuOTYtNC4wN2E1NC40NjEgNTQuNDYxIDAgMCAwIDYuNDItNi42NmMuNzQtLjc0IDEuNzMtMS4zNS45OS0yLjIyLTMuMzMtMS4zNS01LjE4LTQuNTYtNC42OC02LjI4Ljk4NS0zLjA3NSAzLjgyNC0zLjk0IDUuNjctNi4yOCAyLjcxLTMuNyAyLjU4LTcuOS45ODQtMTIuMzM3LjQ5LTEuMjMgMy4wOC0xLjg1IDMuNjkyLTEuNjEgNC4zMSAzLjQ1My4zNyA5LjUuMjQ2IDExLjcyLS42MTMgMy4wOCAxLjExIDkgNS4xNzYgMTAuMjNhMTguOCAxOC44IDAgMCAwIDcuMzkuNDljLjg2NS0uMjUgMy45NS0uODY0IDQuNjktMS42MDNsLTIuODMtLjQ5QTUuNTY2IDUuNTY2IDAgMCAxIDc5LjcgNjguN2MxLjEyIDEuMTA1IDMuMzM1IDIuNzEgNS4xOSAxLjEwNWE5LjQzMSA5LjQzMSAwIDAgMCAyLjA5LTEuODU3Yy0xLjQ3LjI2LTIuOTg4LS4xLTQuMTg4LS45OTQtLjk5LS45OS0yLjIyLTEuNi0yLjcxLTkuNjE1LjEyLjEyIDAtNy44OTgtMi45Ni05LjYyOC0zLjM0LTEuOTgtOC4yNi43NC05LjM4IDEuNDgtLjk5LjYxLTIuMDk3IDIuMzQtMi44MzYgMi40Ny0yLjQ3LTMuMzM3LTUuOTMtMy4zMzctOS4zNzgtNC41NiAyLjk2LS44NyA2LjY1Ny0xLjg2IDkuNDktMi45Ni41LS4yNS42MiAwIC41LS44NjctLjM3NS0xLjQ4LTEuMTE0LTMuMjEtMS40OS00LjgxLjk5LS4yNSAyLjg0LS42MSAyLjg0LTEuOTdhNDQuMzMgNDQuMzMgMCAwIDAtMy40NTUtMTAuMTEyIDExLjE1IDExLjE1IDAgMCAwLTQuMDctMi44M2MtMS44NS0uMTMuMTI1LTEuOTc1LS4yNS0yLjIyLjYxNC0uOTkgMS45Ny0uNzQgMy4wOC0yLjEuNDkuNSAxLjQ4IDEuMzUgMS45Ny45OS4yNDUtLjI1LS4yNS0xLjYwMi0uNzQtMi40NyAxLjA1LS43MSAyLjE3LTEuMzMgMy4zMy0xLjg1LjYyLS4zIDEuMjgtLjUxIDEuOTY1LS42MWE4LjU2IDguNTYgMCAwIDAtMS43Mi00LjA2MmMtLjc0LTEuMTEtMi43Mi0zLjIxLTMuMzM2LTIuNzEtLjM4LjM3LS43MS43OC0uOTkgMS4yM2EyMC42MzcgMjAuNjM3IDAgMCAxLTIuOTYgMy4wOGMtMS44NTgtMS44NC0yLjU5OC0xLjM1LTIuNTk4LTEuMzUtLjQ5LjM4LjUgMS43My44NjUgMi4zNS0uODguNDk3LTEuODQuODMtMi44MzYuOTktLjc0LjI1LS4yNC40OTctLjEyLjk5LS4xMi42Mi0uMzcuMTI2LS42MTIuMzc3LS40OS4zNy41LjEyLS42MS44Ni0uMzcuMTk1LS42Mi41Ni0uNjcuOTgtLjA1LjQxNC4xMS44My40MiAxLjExIDEuMTEuNjIgMS42IDEuMjQuNzQgMi4yMmE1LjMyMiA1LjMyMiAwIDAgMC0yLjIyLS43NGMtMS43My4xMjctMy44Mi4xMjctNS4zLjM3Ljg5LTEuMDE1IDEuNzEtMi4wOSAyLjQ2LTMuMjEtLjA4LS40MjMtLjI5LS44MS0uNjEtMS4xLjQ5LS42NyAxLjI2LTEuMDggMi4wOS0xLjExLS4xMiAwIDEuMjQuNDkgMS40OC0uMjUuNDcuMjUuNzkuNzA3Ljg3IDEuMjMuMzctLjM2LjYxLS43NC45OC0xLjEtLjk5LS4yNS0xLjI0LS45OS0yLjEtMS42YTMuODQ4IDMuODQ4IDAgMCAwIDIuMzQtMi44M2MwLS41OS0uMDgzLTEuMTctLjI0My0xLjczYTIuOTgyIDIuOTgyIDAgMCAwLTIuODMtMS43M2MtMS4xNy4xLTIuMjA3LjgtMi43MzUgMS44NXYtLjc1Yy4xLS45NC41NC0xLjgxNCAxLjIzLTIuNDU4LjkyLS44MjUgMS45MS0xLjU2NyAyLjk2LTIuMjJhMzcuOTM2IDM3LjkzNiAwIDAgMC03LjItMy4yNmMtLjI0LjYyLS40OS44NjUtLjEyIDIuODQuMzYgMS43MjUtLjk5IDYuMDQgMS44NCA4LjUxYTMuMTggMy4xOCAwIDAgMC0uNDkgMS42Yy4zNy42Mi0uMzcuOTktLjYyIDEuNDhsLTEuMTEtLjI1Yy0xLjI0IDEuNzI1LTIuMzQ1IDMuNTc1LTMuNTczIDUuMy0uMzguOTktMS4xMiAyLjk2LS41IDMuNy44NSAxLjQ4IDUuNzkgMS40OCA3LjUyIDEuOTdhNDcuMzQyIDQ3LjM0MiAwIDAgMC00LjgyIDYuMjhsLjA2LS4wMTd6IiBmaWxsLXJ1bGU9Im5vbnplcm8iIGZpbGw9IiNFRDExNjUiLz48L3N2Zz4="
        },
        {
            "name": "hd",
            "data": "data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMTAyIiBoZWlnaHQ9Ijg5IiB2aWV3Qm94PSIwIDAgMTAyIDg5IiB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciPjx0aXRsZT5VbnRpdGxlZCA0PC90aXRsZT48cGF0aCBkPSJNOC4zOTMgMTguOTc4djI0LjQwN2g1LjkxVjE4Ljk3OGg4LjM5M3Y1OC4wOTdoLTguMzkzVjUwLjk0N2gtNS45MXYyNi4xMjhIMFYxOC45NzdoOC4zOTN2LjAwMXpNMCA4Mi44MzJoNzQuNzd2NS42N0gwdi01LjY3em00MC4yNTQtNjMuODU0YzcuMjggMCAxMS42NDggNS4zMyAxMS42NDggMTQuMzUydjMxLjQ1NWMwIDcuODItMy45NCAxMi4yOS0xMC45NjMgMTIuMjlIMjkuMDNWMTguOTc3aDExLjIybC4wMDQuMDAxem0tMi43NCA1MS4wNWgyLjQ4M2EzLjMzMiAzLjMzMiAwIDAgMCAyLjQ1Mi0uOTc4Yy42NC0uNjUgMS0xLjU0Ljk3LTIuNDZWMzAuMDY1YTMuNDAyIDMuNDAyIDAgMCAwLS45My0yLjc4MyAzLjM2NyAzLjM2NyAwIDAgMC0yLjc1LTFoLTIuMjN2NDMuNzQ1bC4wMDUuMDAxek05Mi4zMjggMS41MzNhLjI2My4yNjMgMCAwIDAtLjA4Ny4xN2MwIC4yNi4xOC41MTcuMTguNzc0IDAgLjI1OC0uMzQuNTE2LS4zNC43NzQgMCAuMzQzLjI2LjYuMjYgMS4wMyAwIC4xNzQtLjUxIDEuODA2LS41MSAxLjgwNmwtLjY4Ljk0NmMuNDMuMjk4Ljk0LjQ0OCAxLjQ2LjQzYTIuMTY1IDIuMTY1IDAgMCAwIDEuNjMtMS40NmMuMDItMS41MzItLjUtMy4wMi0xLjQ1LTQuMjEyLjYgMCAuOTQuODYgMS41NC44Ni40My0uMjYtLjA4LTEuMDMzLjY5LTEuMDMzIDAgLjAyMy4wMS4wNDUuMDMuMDYuMDEuMDE3LjA0LjAyNi4wNi4wMjYuMzQgMCAuNDMtLjYxLjQzLTEuMTIuMjMuMDcuMzkuMjcuNDMuNTEtLjAyLjE0LS4wNS4yOS0uMDguNDMtLjAxLjA5LjAyLjE5LjA5LjI2YTQuODcgNC44NyAwIDAgMSAxLjYzLS40MyAyLjE3OCAyLjE3OCAwIDAgMSAyLjE0IDIuMjNjLS4wNi43Mi0uNCAxLjQtLjk0IDEuODkuMDYuNDctLjAzLjk1LS4yNTUgMS4zNy0uMDEzLjA3LjAxLjE0LjA2LjE5LjA1My4wNS4xMjYuMDcuMTk3LjA2LjUxIDAgMS40Ni0uNzggMS44OS0uNzguMjEtLjA0LjQyLjA2LjUxLjI2IDAgLjUxLS42OS41MS0uOTQgMS4yLS45NSAyLjQ5LTMuNTIgMy4xOC01Ljc0IDMuNjktLjAxLjIzLjAyLjQ2LjA4LjY4YTUuNTQzIDUuNTQzIDAgMCAwIDEuODgtLjQzIDcuNDkgNy40OSAwIDAgMSAzLjc3IDYuMDJ2LjUxYy0uNjg0IDEuMi0xLjU0IDMuMDEtMyAzLjE4bC0xLjg4LjI2di4xN2MtLjA4My40NS0uMzcuODMtLjc3IDEuMDMtLjUxNSAwLS4yNiA2LjE5LS44NTcgNi43OWwtLjk0NyAyLjkyYy0uNjgzIDEuMDMtMi4xNC42OS0yLjkxIDEuMjEuMjQuMzYuMzkuNzcuNDMgMS4yIDAgLjYtMi4yMyAyLjA2LTIuNzQgMy41MmExNy44MTQgMTcuODE0IDAgMCAxLTEuMzcgMi45MmMwIDIuNzUtMi4wNTQgNC4wNC0yLjA1NCA1Ljc2LS4wMS4xMi4wMi4yNS4wOS4zNSAxLjY4IDMuMzIgMi42NyA2Ljk0IDIuOTEgMTAuNjYuMDggMS4yLjQzIDEuODkuNDMgMi43NXYuNmMtMi4xIDMuOTQtMy44OCA4LjA1LTUuMzEgMTIuMjl2LjUxYzAgLjY5LjE3IDEuMjAzLjE3IDEuODl2MS4wM2MwIDMuMzUzIDQuNDUgMS44MSA0LjQ1IDYuODhhNC4yNDMgNC4yNDMgMCAwIDEtNC42MyA0LjI5NCA0LjM4IDQuMzggMCAwIDEtNC40NTYtNC4yMSA0LjI5NiA0LjI5NiAwIDAgMSAzLjA4LTQuMjEgMTAuOTEyIDEwLjkxMiAwIDAgMC0xLjExLTMuMDFjLS4zNC0uNjg3LTEuMjgzLTEuMi0xLjI4My0xLjgwNCAwLS4xNy4xNy0uMjYuMTctLjQzbC43Ny0uNzdjLjU2LTEuNTMuOTY3LTMuMTIgMS4yLTQuNzMuMjYtMS42MzQgMC00LjA0Ljg2LTUuNDE0bDEuNjI0LTIuNTh2LS42OWMwLTMuMDk3LTMuNDItNS40MTgtMy44NS05LjQ1Ni0uMjQtLjM3LS42LS42NDUtMS4wMi0uNzctLjk0IDAtMS41NCAxLjI5LTIuNjYgMS4yOS0zLjQyNiAwLTYuNDIzLTEuNTUtOS41MDYtMS41NS0uNzgtLjA1LTEuNTUuMTMtMi4yMy41MWwtMi40ODcuODZjLS4zMjYuMzQtLjc0LjU3Ni0xLjIuNjg1aC0uMjZhLjc1Ni43NTYgMCAwIDEtLjE3LS41MmMuMTUtLjc0LjU0LTEuNDA4IDEuMTEtMS44OWwxLjExNC0xLjAzYy4xMS0uNi40MS0xLjE0Ljg2LTEuNTVoLjI1NWMuODcuMDkyIDEuNzMuMjcgMi41Ny41MWguNTFjMS43MSAwIDMuNDItLjQzIDUuMTM3LS40MyAxLjIgMCAyLjE0LjYgMy4xNy42IDEuOTcgMCAxLjItNS4wNyAzLjY4NC02LjQ1YTYuMTM2IDYuMTM2IDAgMCAwIDIuNTctMi4yM2wuNTEtNC45Yy0uMjYgMC0uNTIuMTctLjc3LjE3YTQuNTg1IDQuNTg1IDAgMCAxLTIuOTE3LTEuMzc3aC0uNmEzLjI3IDMuMjcgMCAwIDEtMy4yNTQtMS40Nkg3M2E0LjU3MiA0LjU3MiAwIDAgMS0yLjc0NC0xLjEyTDcwIDMwLjAzNWEuMjU3LjI1NyAwIDAgMS0uMDg2LS4xN2MuMS0uNDQ2LjQyLS44MDUuODU0LS45NDctLjI2IDAtLjY5LjE3LS45NDYuMTctLjkuMDk1LTEuNy0uNTYtMS44LTEuNDYuMzctLjAzLjcxNS0uMjE1Ljk0LS41MTRsLS4xNy0uMTdjLS4xOC4wNi0uMzU0LjE1LS41MTYuMjUtLjQzIDAtMS45NyAwLTEuOTctMS4wMyAwLS42MS45NC0uMTggMS4yODYtLjc4YS4yOC4yOCAwIDAgMC0uMjYtLjI2Yy0uMjYgMC0uNzczLjE3LTEuMi4xN2ExLjA2NCAxLjA2NCAwIDAgMS0uODU4LS45NWMwLS4yNi4zNC0uNTIuMzQtLjc4aC0uMDg4YS45MjMuOTIzIDAgMCAwLS45NDQuNzdjLS4wNi40Mi4xNDQuODMuNTE0IDEuMDNsLjUxOC40M3YuMzRjMCAuNzcgMi4xNDQgMi42NiAyLjIzIDIuNzUuNDE0LjMzLjkyNy41MSAxLjQ1Ny41MWEuNzEuNzEgMCAwIDAtLjA4LjQzYy0uMDMuMTUgMCAuMy4wOS40My0yLjc0IDAtNS42NS4zNC04LjM5LjM0LTIuMTQgMC00LjAyLjI2LTUuNzQtMS44MDMgMy4yNi40NjcgNi41Ni42NyA5Ljg1LjZsLjA5LS4wOGMtMy4zNC0uNi0xMi4wNy0uNjktMTIuMDctMi40OTMgMy4zNCAwIDYuNjguMzQyIDEwLjAyLjYuMTEtLjA5My4yLS4yMS4yNi0uMzQ2LTEuMTEtMi4wNi0xMS4wNS0uMTctMTEuMDUtMi40MDVhLjY0LjY0IDAgMCAxIC42OS0uMzRjMi45MiAwIDYgLjc3MyA5IC43NzMuMDIgMCAuMDQ4LS4wMS4wNi0uMDMuMDEyLS4wMi4wMjYtLjA0LjAyNi0uMDYgMC0uNzc3LTYuNDI1LTEuMTItOC4zOTYtMS40NjV2LS4yNmMtLjAzLS40LjA5NC0uOC4zNDYtMS4xMTVoMy42ODZsMTYuNjEuNjljLjI4Ny40MDMuNzE3LjY4IDEuMi43NzQuMDIgMCAuMDQ2LS4wMS4wNi0uMDI4YS4wNzcuMDc3IDAgMCAwIC4wMjYtLjA2YzAtMS4xMi0xMy42Mi0xLjk4LTE2LjM2LTIuNDlhMS4yIDEuMiAwIDAgMS0uODYtLjY5bC0uMTctLjY5IDQuMzY3LjQzYy4wODQgMCAuMDg0LS4xNzUuMDg0LS4xNzUgMC0uMDg1LS4wOS0uMjYtMS4wMy0uNTE1bC00LjM3LS43NzZjLS4xOC0uMTktLjMtLjQzLS4zNC0uNjlhMS4xNSAxLjE1IDAgMCAxIDEuMjktMS4wM2MuNDI0IDAgLjY4LjE3IDEuMDI0LjE3bDkuMzM1IDEuOThjMi44NS41NCA1LjYyIDEuNDcgOC4yMiAyLjc1IDIuNjU2IDEuMjkgNS4xNCAzLjEgNy42MiA0LjU2LjE0LjEzLjMzLjE5NS41MTcuMTcuNiAwIDEuMjgtMS44IDEuMjgtMi45MmExLjUyOSAxLjUyOSAwIDAgMC0xLjM3LTEuNDZjLS4yNi4xNS0uNTUuMjQtLjg1LjI2YTEwLjk4NSAxMC45ODUgMCAwIDEtMy43Ny0uNzc1YzAtLjA4NCAwLS4wODQuMTctLjA4NGguMjZjMS4xMSAwIDIuMzEtLjQzIDMuNi0uNDMtLjQ4LS4yNC0xLjAxLS4zNi0xLjU0LS4zNC0uNzguMDMtMS41NS4xMi0yLjMxNy4yNi0xLjExLS4wODctMy42LTEuMi0zLjYtMS43Mi4yOTYtLjE0LjYyLS4yLjk0LS4xNzMgMS4xMTggMCAyLjA2Ljc4IDMuMjYuNzguNjkgMCAxLjItLjUyIDEuOTctLjUyLjYgMCAxLjIuNTEzIDEuODkuNTEzYTIuMzA4IDIuMzA4IDAgMCAwLTIuMTQtLjk0M2MtLjY4NiAwLTEuNDU3LjA4NC0yLjA1Ni4wODQtMi4zMS0uODYtNC40NS0xLjItNC40NS0yLjE1LjEtLjA3LjIyLS4xLjM0LS4wOS42OCAwIDEuNDUuNDMgMi4xNC40My44NTIgMCAxLjcxLS4zNDIgMi43NC0uNDMgMS4yODIgMCAyLjMxLjc3NSAzLjY4Ljc3NS0xLjEtLjgtMi4zNS0xLjM2LTMuNjgtMS42MzMtLjU1LjItMS4xMy4zMTItMS43MTQuMzQyLS40MyAwLS43Ny0uMTctMS4yLS4xNy0uMTEuMDQtLjIyNS4wNy0uMzQuMDgyLS4xNiAwLS4zLS4xMDUtLjM0NC0uMjYuMTctLjUxIDMuMDg0LTEuMDMgNC4wMjUtMS4wMy40Ni4wMS45MS4xNiAxLjI4NS40My43Ny45NDUgMi4yMjYuMzQ0IDMuMDgyLjk0NS40MyAwIC43Ny41MiAxLjIuNTIuNDMgMCAzLTIuNTggNC4xMS0zLjM1YTUuOTQyIDUuOTQyIDAgMCAwLTIuNC0yLjIzNmwtLjY4LS44NmE5LjY4NiA5LjY4NiAwIDAgMS0zLTEuOThjLS4wNy0uODIuMDgtMS42NS40My0yLjQuODkuNiAxLjkzLjk1IDMgMS4wMy40Ni0uMjYuNzMtLjc2LjY4Mi0xLjI5IDAtLjI2LS4xNy0uNzc3LS4xNy0xLjIwNy0uMS0uNDI3LjA3LS44Ny40My0xLjEydi0uNTFjLjEtMS4wNi40ODItMi4wNyAxLjExLTIuOTIuNjguMjUgMS4yMS43OCAxLjQ2IDEuNDZsLS4wNTEuMDczek03NC4wODUgMjguMzQ1YTEuNjg3IDEuNjg3IDAgMCAxLTEuOC0xLjIwM2MwLS44NiAxLjQ1OC0uNjg3IDIuMzE0LTEuMDNoLS45NWMtMS4wMyAwLTIuNTcuMDg2LTIuNTctMS42MzQuMjUtLjEuNDYtLjI4Mi42LS41MTUgMC0uMDg2IDAtLjA4Ni0uMDktLjA4Ni0uMzEtLjA0OC0uNjMuMDM2LS44Ny4yMzJzLS40LjQ4Ni0uNDIuOGExLjkzIDEuOTMgMCAwIDAgMS4zNyAxLjU0NmMtLjIuMjctLjMuNjEtLjI2Ljk0NWEyLjEzIDIuMTMgMCAwIDAgMS45NyAxLjQ2MmMtLjA3LjE2NC0uMS4zNC0uMDkuNTE1IDAgMS4yMDQgMS41NCAxLjQ2IDIuMjIgMS40NmguNmE1LjE1NyA1LjE1NyAwIDAgMCAzLjUxIDEuOTc4aC0uMDljLjctLjA3IDEuMzctLjM3IDEuODgtLjg2LS41Ni4xOTctMS4xMy4zMTItMS43Mi4zNDQtLjE5LS4xMjUtLjM2LS4yNy0uNTItLjQzLjM5LS4xMS43MS0uMzk1Ljg2LS43NzQtLjU0LjI1NC0xLjEzLjM3My0xLjcyLjM0NWgtLjZhMS42NDMgMS42NDMgMCAwIDEtLjc3LS43NzRjLjQyLS4yMi43Ny0uNTQgMS4wMy0uOTQtLjU2LjQ2LTEuMjUuNy0xLjk3LjY5LS44NS4wNy0xLjY0LS40Mi0xLjk3LTEuMiAwLS43NyAxLjU0LS41MSAyLjA2LTEuMjlhOS4xIDkuMSAwIDAgMS0yLjA2LjQzbC4wNTYtLjAxMXptOS4wOCAxLjcyYTEuOTE5IDEuOTE5IDAgMCAxLTEuNjMtLjk0NmMuMTg0LS4yOTQuNDE2LS41NTYuNjg2LS43NzMtLjM4LjE0LS43OS4yMy0xLjIuMjZoLS40MmMtLjM5LS4wNC0uNzUtLjIzLTEuMDItLjUxLjMyLS4zMy41OC0uNy43Ny0xLjExLS4zNC4yMi0uNzIuMzYtMS4xMS40My0uNjUuMDktMS4yNy0uMzEtMS40NS0uOTQgMC0uNTEgMS4wMy0uMDggMS4yLS43Ny0uNDUuMjItLjk2LjMxLTEuNDUuMjZhLjkxMS45MTEgMCAwIDEtLjc3LS42Yy0uMDEtLjMzLjA4LS42Ni4yNi0uOTQtLjI2LjA5LTEuMTEuMDktMS4xMS43OCAwIDEuNTUgMi40OCAyLjc1IDIuODMgMi43NWguMzRsLjE3LjUyYy4zNC40NC44My43MiAxLjM3Ljc4aC42Yy4wMy42Ni40OCAxLjIxIDEuMTEgMS4zOC41Ny0uMTYgMS4xMi0uMzkgMS42My0uNjktLjI1IDAtLjUxLjE3LS43Ny4xN2wtLjAzNi0uMDUxem03LjEwNy00LjIxMmMtMS4wMjggMC0uODU2IDEuOTc3LTEuNjI3IDIuODM2di41MTZhLjY3Ny42NzcgMCAwIDAgLjQyNy40M2MuNTE0IDAgMS41NDItMi43NSAxLjgtMy43ODJoLS42eiIgZmlsbC1ydWxlPSJub256ZXJvIiBmaWxsPSIjMDAyNjU5Ii8+PC9zdmc+"
        },
        {
            "name": "8till5",
            "data": "data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMTgwMCIgaGVpZ2h0PSIxODAwIiB2aWV3Qm94PSIwIDAgMTgwMCAxODAwIiB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciPjx0aXRsZT5sb2dvX3YxPC90aXRsZT48ZyBmaWxsPSJub25lIiBmaWxsLXJ1bGU9ImV2ZW5vZGQiPjxlbGxpcHNlIGZpbGw9IiM5QTIyNUYiIGN4PSI4OTkuMjE3IiBjeT0iODkyLjk1NyIgcng9Ijg4OS4yIiByeT0iODkxLjUyMiIvPjxlbGxpcHNlIGZpbGw9IiMxMzEzMTMiIGN4PSI4OTkuMjE3IiBjeT0iODkyLjk1NyIgcng9IjQzNy40NzgiIHJ5PSI0MzguNjI2Ii8+PHBhdGggZD0iTTEzNTEuNTEzIDE2NjAuNjk2YzI2MS41MjItMTU1LjIxOCA0MzYuOTA0LTQ0MC45NDggNDM2LjkwNC03NjcuNzQgMC00ODguOTQ3LTM5Mi42MDgtODg1Ljk2NS04NzguOTc0LTg5MS40NjlsMy40NyA4OTguOTU2IDQzOC42IDc2MC4yNTN6IiBmaWxsPSIjRTc0NzgwIi8+PC9nPjwvc3ZnPg=="
        }
    ]
}
```
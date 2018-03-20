# Article Search
## (formerly known as Writer Start Page)
<img src="https://plugins-prod.s3.amazonaws.com/se-infomaker-writerstartpage-lcc/2-2-0/icon.png" width="100">

>`Version: 2.2.0`

## Description
Lists articles from OC and live updates using QS (part of LCC)

## Installation & Configuration
### Install
in your dashboard go to > plugins > install plugin >
#### Prod:
>`https://plugins-prod.s3.amazonaws.com/se-infomaker-writerstartpage-lcc/2-2-0`
#### Stage:
>`https://plugins-stage.s3.amazonaws.com/se-infomaker-writerstartpage-lcc/2-2-0`

#### Required plugins
##### [LCC Agent](https://github.com/Infomaker/Dashboard-Plugin/wiki/Live-Content-Cloud-Agent-(LCC))
>install path: `https://plugins-prod.s3.amazonaws.com/io-infomaker-lcc/1-2-1`

##### [ICP Agent](https://github.com/Infomaker/Dashboard-Plugin/wiki/Image-Content-Provider-Agent-(ICP))
>install path: `https://plugins-prod.s3-eu-west-1.amazonaws.com/se-infomaker-icp/1-0-0`

##### [UA-T Agent](https://github.com/Infomaker/Dashboard-Plugin/wiki/Writer-UA-Tracker-(UAT))
>install path: `https://plugins-prod.s3.amazonaws.com/se-infomaker-dashboard-ua-tracker/v1`

##### [DNA Agent](https://github.com/Infomaker/Dashboard-Plugin/wiki/Dashboard-Notifications-Agent-(DNA))
>install path: `https://plugins-stage.s3.amazonaws.com/se-infomaker-dna-agent`

## [Article Search Release Notes](https://github.com/Infomaker/Dashboard-Plugin/wiki/Newspilot-Writer-Startpage-Release-Notes)

## What's the new
- Added autoSearch to to search with default query when Article Search has been loaded.
- Fixed duplicated articles.
- Improve edit articles with Writer plugin.
- Added configured freeText suggest order.

![dashboard-nws-plugin-lcc](https://s3-eu-west-1.amazonaws.com/dashboard-graphics/nws-plugin-lcc.gif)

### Configure
The plugin needs to be configured with LCC, ICP and Writer endpoints, and providers.
- go to Plugins > Article Search Plugin > settings
- add your own config inside the configEditor field



## Sort order for Suggestsearch

In the configuration there is possibility to add a 'weight' on a suggest-property. The list is sorted descending, high -> low

``` json

{
   ...
   "suggestOrder": {
      "Products": 10,
      "Channels": 5,
      "Subjects": 3
    },
  ...
}

``` 

## specify with autoSearch to start searching when the plugin has been loaded

``` json

{
    ...
   "autoSearch": true
    ...
}

```

## Specify which OC property to use for sorting.

``` json

{
    ...
    "sorting": {
        "field": "YOUR_SORT_PROPERTY_FIELD", // or remove sorting object to get the default 'updated'
        "ascending": false
    },
    ...
}

```

## Specify results per page

``` json

{
  ...
  "resultsPerPage": 10,
  ...
}

```

## Specify default query that is set when no active suggestions are present

``` json

{
  ...
  "defaultQuery": "*:*",
  ...
}

```


## Specify filter query that is added onto the suggestions query and final search query

``` json

{
  ...
  "filterQuery": "contenttype:Article",
  ...
}

```

# OC Configuration

Writer Startpage plugin requires that some properties are configured in OpenContent.

*Note: There should also be a property with an `updated` value. We are currently using the default OC property called updated*


### Properties

```yaml

- name: Authors
  type: TEXT
  multivalued: true
  sortable: false
  readonly: false
  suggest: true


- name: Headline
  type: TEXT
  multivalued: false
  sortable: false
  readonly: false
  suggest: false


- name: ImageFilenames
  type: STRING
  multivalued: true
  sortable: false
  readonly: false
  suggest: false
  description: Added to support app config.


- name: ImageUuids
  type: STRING
  multivalued: true
  sortable: false
  readonly: false
  suggest: false


- name: NewsPrio
  type: INTEGER
  multivalued: false
  sortable: true
  readonly: false
  suggest: false


- name: NewsPrioLifetime
  type: STRING
  multivalued: false
  sortable: false
  readonly: false
  suggest: false


- name: PubStart
  type: DATE
  multivalued: false
  sortable: true
  readonly: false
  suggest: false
  description: Added to support app config.


  - name: PubStatus
  type: STRING
  multivalued: false
  sortable: false
  readonly: false
  suggest: true
  description: Added to support app config.


- name: Services
  type: STRING
  multivalued: true
  sortable: false
  readonly: false
  suggest: true
  description: The NewsML "service" element to define for example siteContext or Product


- name: Text
  type: TEXT
  multivalued: true
  sortable: false
  readonly: false
  suggest: false


```

### Sorting

Currently the Startpage uses the updated field to make sorting, so this MUST be present

```yaml
sorting:
    - name: Updated
      indexfields:
          - name: updated
            ascending: false

    - name: Updated
      contenttype: Article

```

### Example config
* [A full config example can be found here](https://github.com/Infomaker/Dashboard-Plugin/wiki/Newspilot-Writer-Startpage-Config)
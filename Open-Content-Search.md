# Open Content Search
<img src="https://plugins-dev.s3.amazonaws.com/se-infomaker-dashboard-plugin-open-content-search/0-0-8/icon.png" width="100">

>`Version: 0.3.0`

## Description
Search for any content from OC.

## Installation & Configuration
### Install
in your dashboard go to > plugins > install plugin >
#### Dev:
>`https://plugins-dev.s3.amazonaws.com/se-infomaker-dashboard-plugin-open-content-search/{{VERSION}}`
#### Stage:
>`https://plugins-stage.s3.amazonaws.com/se-infomaker-dashboard-plugin-open-content-search/{{VERSION}}`
#### Prod:
>`https://plugins-prod.s3.amazonaws.com/se-infomaker-dashboard-plugin-open-content-search/{{VERSION}}`


#### Required plugins
##### [LCC Agent](https://github.com/Infomaker/Dashboard-Plugin/wiki/Live-Content-Cloud-Agent-(LCC))

## [Open Content Search Release Notes](https://github.com/Infomaker/Dashboard-Plugin/wiki/Open-Content-Search-Release-Notes)

## What's the new
- Search for contents from OC.
- Drag content to any Dashboard plugin like `OC-List`.
- Use `Open Content Search` as an Application or a Widget in your Dashboard.

### How to install
![dashboard-xls-plugin](https://s3-eu-west-1.amazonaws.com/dashboard-graphics/xls-plugin.gif)

### Drag content example
![dashboard-xls-plugin](https://s3-eu-west-1.amazonaws.com/dashboard-graphics/xls-dnd-example.gif)

### Configure
The plugin needs to be configured with LCC provider.
- go to Plugins > Open Content Search Plugin > settings
- add your own config inside the configEditor field

## Map deferent contentTypes
```js
{
    "Article": {
        "headline": "ArticleHeadline"
    }
}
```

# OC Configuration
Open Content Search plugin requires that some properties are configured in OpenContent for search response.

### Properties
```yaml
- name: uuid
  type: TEXT
  
- name: contenttype
  type: TEXT
```

### Example config
* [A full config example can be found here](https://github.com/Infomaker/Dashboard-Plugin/wiki/Open-Content-Search-Config)
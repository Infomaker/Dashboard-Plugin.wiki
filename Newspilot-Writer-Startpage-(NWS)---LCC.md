# ⚠️ Under development ⚠️

# Newspilot Writer Startpage (NWS) Agent - (LCC)
<img src="https://plugins-stage.s3.amazonaws.com/se-infomaker-writerstartpage-lcc/2-0-0/icon.png" width="100">

>`Version: 2.0.0`

## Description
Lists articles from OC and live updates using QS (part of LCC)

## Installation & Configuration
### Install
in your dashboard go to > plugins > install plugin >
>`https://plugins-stage.s3.amazonaws.com/se-infomaker-writerstartpage-lcc/2-0-0`

#### Required plugins
##### [LCC Agent](https://github.com/Infomaker/Dashboard-Plugin/wiki/Live-Content-Cloud-Agent-(LCC))
>install path: `https://plugins-prod.s3.amazonaws.com/io-infomaker-lcc/1-2-1`

##### [ICP Agent](https://github.com/Infomaker/Dashboard-Plugin/wiki/Image-Content-Provider-Agent-(ICP))
>install path: `https://plugins-prod.s3-eu-west-1.amazonaws.com/se-infomaker-icp/1-0-0`

![dashboard-nws-plugin-lcc](https://s3-eu-west-1.amazonaws.com/dashboard-graphics/nws-plugin-lcc.gif)

### Configure
The plugin needs to be configured with LCC, ICP and Writer endpoints, and providers.
- go to Plugins > NWS Plugin > settings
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


## Specify which OC property to use for sorting.

__This property must be a date__

``` json

{
  ...
  "sortProperty": "Modified",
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
```json
{
    "writer": {
        "url": "http://url-to-writer"
    },
    "lcc": {
        "ocProvider": "lcc-oc-provider", //see LCC config
        "qsProvider": "lcc-qs-provider" //see LCC config
    },
    "icp": {
        "provider":"icp-provider" //see ICP config
    },
    "resultsPerPage": 10,
    "showUpdated": true,
    "mouseOver": {
        "label": "Status",
        "property": "pubStatus"
    },
    "defaultQuery":"*:*",
    "filterQuery": "contenttype: Article",
    "suggestFields": [
        "Authors",
        "PubStatus",
        "StatusSe",
        "Channels",
        "Section",
        "Services",
        "Tags",
        "MainChannel"
    ],
    "suggestOrder": {
        "Tags": 30,
        "Authors": 10
    },
    "propertiesToFetch": [
        "uuid",
        "Headline",
        "Teaser",
        "ArticleBody",
        "Text",
        "Authors",
        "PubChannels",
        "ImageFilenames",
        "ImageUuid",
        "PubStatus",
        "PubStart",
        "updated",
        "NewsPrio",
        "NewsPrioLifetime",
        "ImageUuids",
        "Services"
    ],
    "propertyMappings": [
    {
      "startpageField": "newsPrio",
      "ocProperty": "NewsPrio"
    },
    {
      "startpageField": "newsPrioLifetime",
      "ocProperty": "NewsPrioLifetime"
    },
    {
      "startpageField": "imageUUIDs",
      "ocProperty": "ImageUuids"
    },
    {
      "startpageField": "headline",
      "ocProperty": "Headline"
    },
    {
      "startpageField": "imageFilenames",
      "ocProperty": "ImageUuid"
    },
    {
      "startpageField": "content",
      "ocProperty": "Text"
    },
    {
      "startpageField": "pubStatus",
      "ocProperty": "PubStatus"
    },
    {
      "startpageField": "services",
      "ocProperty": "PubChannels"
    },
    {
      "startpageField": "pubStart",
      "ocProperty": "PubStart"
    }
  ],
  "translation": [
    {
      "startpageField": "services",
      "values": [
        {
          "key": "infomakerse",
          "value": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAASCAMAAABhEH5lAAAAGXRFWHRTb2Z0d2FyZQBBZG9iZSBJbWFnZVJlYWR5ccllPAAAA3hpVFh0WE1MOmNvbS5hZG9iZS54bXAAAAAAADw/eHBhY2tldCBiZWdpbj0i77u/IiBpZD0iVzVNME1wQ2VoaUh6cmVTek5UY3prYzlkIj8+IDx4OnhtcG1ldGEgeG1sbnM6eD0iYWRvYmU6bnM6bWV0YS8iIHg6eG1wdGs9IkFkb2JlIFhNUCBDb3JlIDUuNi1jMTM4IDc5LjE1OTgyNCwgMjAxNi8wOS8xNC0wMTowOTowMSAgICAgICAgIj4gPHJkZjpSREYgeG1sbnM6cmRmPSJodHRwOi8vd3d3LnczLm9yZy8xOTk5LzAyLzIyLXJkZi1zeW50YXgtbnMjIj4gPHJkZjpEZXNjcmlwdGlvbiByZGY6YWJvdXQ9IiIgeG1sbnM6eG1wTU09Imh0dHA6Ly9ucy5hZG9iZS5jb20veGFwLzEuMC9tbS8iIHhtbG5zOnN0UmVmPSJodHRwOi8vbnMuYWRvYmUuY29tL3hhcC8xLjAvc1R5cGUvUmVzb3VyY2VSZWYjIiB4bWxuczp4bXA9Imh0dHA6Ly9ucy5hZG9iZS5jb20veGFwLzEuMC8iIHhtcE1NOk9yaWdpbmFsRG9jdW1lbnRJRD0ieG1wLmRpZDoyMTJkNTkyNC05NmQ5LTQ1M2ItYjZhZC05MjE0YjdlMmM1MjQiIHhtcE1NOkRvY3VtZW50SUQ9InhtcC5kaWQ6MDQxNDYyN0VFQUFGMTFFNjk5MzBEQUQ1OTdBNjZCNUEiIHhtcE1NOkluc3RhbmNlSUQ9InhtcC5paWQ6MDQxNDYyN0RFQUFGMTFFNjk5MzBEQUQ1OTdBNjZCNUEiIHhtcDpDcmVhdG9yVG9vbD0iQWRvYmUgUGhvdG9zaG9wIENDIDIwMTcgKE1hY2ludG9zaCkiPiA8eG1wTU06RGVyaXZlZEZyb20gc3RSZWY6aW5zdGFuY2VJRD0ieG1wLmlpZDoyMTJkNTkyNC05NmQ5LTQ1M2ItYjZhZC05MjE0YjdlMmM1MjQiIHN0UmVmOmRvY3VtZW50SUQ9InhtcC5kaWQ6MjEyZDU5MjQtOTZkOS00NTNiLWI2YWQtOTIxNGI3ZTJjNTI0Ii8+IDwvcmRmOkRlc2NyaXB0aW9uPiA8L3JkZjpSREY+IDwveDp4bXBtZXRhPiA8P3hwYWNrZXQgZW5kPSJyIj8+aZ3llgAAALpQTFRFKY3A////iMDc1+rzfbrZi8Hdo87kttjqsdXoicDcutrrw9/tzOTwtNfpN5XE2+z0n8zjfrvZU6TN1unzOZXFMpLDTqHLPZjGe7nYjcLd3e31ebjY8Pf7eLfXNpTE5fH3yOHvcrTVrtTnfLrZq9Lmf7vZS5/KxuHu3u71xeDuwN3sQJrHLpDBh7/c6fP5RZzIu9vr7vb67PX5x+HustboY6zRvNvraK/TMJHCx+Hvl8jglsfgdrbX9fr8UZqFqQAAAIpJREFUeNqszEcOwkAQRNFf2IANmJxzzjnH+1+LmQ2WWCJq0+onVcHP8ZPPb5pq/k1p9wpLc9vmKZYsNW5lRns/ptf9lFEzayilCHGFMbRVjpU6i81amcp4Zykhl6iG0NcDkiEdwZPZmVk6m2JEAQSKQVef+Qkc5EHd0sDJ0yu0oOpcoObwz7wFGACldwgniWWs5gAAAABJRU5ErkJggg=="
        },
        {
          "key": "infomakerapp",
          "value": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAASCAMAAABhEH5lAAAAGXRFWHRTb2Z0d2FyZQBBZG9iZSBJbWFnZVJlYWR5ccllPAAAA3hpVFh0WE1MOmNvbS5hZG9iZS54bXAAAAAAADw/eHBhY2tldCBiZWdpbj0i77u/IiBpZD0iVzVNME1wQ2VoaUh6cmVTek5UY3prYzlkIj8+IDx4OnhtcG1ldGEgeG1sbnM6eD0iYWRvYmU6bnM6bWV0YS8iIHg6eG1wdGs9IkFkb2JlIFhNUCBDb3JlIDUuNi1jMTM4IDc5LjE1OTgyNCwgMjAxNi8wOS8xNC0wMTowOTowMSAgICAgICAgIj4gPHJkZjpSREYgeG1sbnM6cmRmPSJodHRwOi8vd3d3LnczLm9yZy8xOTk5LzAyLzIyLXJkZi1zeW50YXgtbnMjIj4gPHJkZjpEZXNjcmlwdGlvbiByZGY6YWJvdXQ9IiIgeG1sbnM6eG1wTU09Imh0dHA6Ly9ucy5hZG9iZS5jb20veGFwLzEuMC9tbS8iIHhtbG5zOnN0UmVmPSJodHRwOi8vbnMuYWRvYmUuY29tL3hhcC8xLjAvc1R5cGUvUmVzb3VyY2VSZWYjIiB4bWxuczp4bXA9Imh0dHA6Ly9ucy5hZG9iZS5jb20veGFwLzEuMC8iIHhtcE1NOk9yaWdpbmFsRG9jdW1lbnRJRD0ieG1wLmRpZDoyMTJkNTkyNC05NmQ5LTQ1M2ItYjZhZC05MjE0YjdlMmM1MjQiIHhtcE1NOkRvY3VtZW50SUQ9InhtcC5kaWQ6ODA3MEQ1QjVFQUIxMTFFNjk5MzBEQUQ1OTdBNjZCNUEiIHhtcE1NOkluc3RhbmNlSUQ9InhtcC5paWQ6ODA3MEQ1QjRFQUIxMTFFNjk5MzBEQUQ1OTdBNjZCNUEiIHhtcDpDcmVhdG9yVG9vbD0iQWRvYmUgUGhvdG9zaG9wIENDIDIwMTcgKE1hY2ludG9zaCkiPiA8eG1wTU06RGVyaXZlZEZyb20gc3RSZWY6aW5zdGFuY2VJRD0ieG1wLmlpZDoyMTJkNTkyNC05NmQ5LTQ1M2ItYjZhZC05MjE0YjdlMmM1MjQiIHN0UmVmOmRvY3VtZW50SUQ9InhtcC5kaWQ6MjEyZDU5MjQtOTZkOS00NTNiLWI2YWQtOTIxNGI3ZTJjNTI0Ii8+IDwvcmRmOkRlc2NyaXB0aW9uPiA8L3JkZjpSREY+IDwveDp4bXBtZXRhPiA8P3hwYWNrZXQgZW5kPSJyIj8+XOKabgAAAHJQTFRF9PT0KI3AkLrWU53HXqjOYqrPqcjdTqDKSJ3I7fDySZ7IbbDSaq7RQJXE7vHytc/gg7PSnsjeXajN6e7xUqLLncHZTaDJ5u3waK3QnsneVqTMZKXLh73Ye7fVbrHStNTk5u3xdKzPhr3YUaLK2ufty9znZclKGAAAAI1JREFUeNp8kOkSgyAMhBOwIipi69W79ej7v2KTdtDM0OkOgeH7sbMbgB/aY9ApoJI+/b2nuwyowDwzrclyLAJKzpVtno2tNq/DMbJPdlBfItRpSLVC50fUry9SSEd5h513WiCAmoZfgdQfRCFStod1PlGHZbAiBBdqb7MsxLWvMMnavBzzMHI5kd4CDACA8wVTUihFpQAAAABJRU5ErkJggg=="
        },
        {
          "key": "epapper",
          "value": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAASCAMAAABhEH5lAAAAGXRFWHRTb2Z0d2FyZQBBZG9iZSBJbWFnZVJlYWR5ccllPAAAAyhpVFh0WE1MOmNvbS5hZG9iZS54bXAAAAAAADw/eHBhY2tldCBiZWdpbj0i77u/IiBpZD0iVzVNME1wQ2VoaUh6cmVTek5UY3prYzlkIj8+IDx4OnhtcG1ldGEgeG1sbnM6eD0iYWRvYmU6bnM6bWV0YS8iIHg6eG1wdGs9IkFkb2JlIFhNUCBDb3JlIDUuNi1jMTM4IDc5LjE1OTgyNCwgMjAxNi8wOS8xNC0wMTowOTowMSAgICAgICAgIj4gPHJkZjpSREYgeG1sbnM6cmRmPSJodHRwOi8vd3d3LnczLm9yZy8xOTk5LzAyLzIyLXJkZi1zeW50YXgtbnMjIj4gPHJkZjpEZXNjcmlwdGlvbiByZGY6YWJvdXQ9IiIgeG1sbnM6eG1wPSJodHRwOi8vbnMuYWRvYmUuY29tL3hhcC8xLjAvIiB4bWxuczp4bXBNTT0iaHR0cDovL25zLmFkb2JlLmNvbS94YXAvMS4wL21tLyIgeG1sbnM6c3RSZWY9Imh0dHA6Ly9ucy5hZG9iZS5jb20veGFwLzEuMC9zVHlwZS9SZXNvdXJjZVJlZiMiIHhtcDpDcmVhdG9yVG9vbD0iQWRvYmUgUGhvdG9zaG9wIENDIDIwMTcgKE1hY2ludG9zaCkiIHhtcE1NOkluc3RhbmNlSUQ9InhtcC5paWQ6NkNGODQ3NDJFQTI0MTFFNjk2OEVDMkQzQUVBMTdCOEQiIHhtcE1NOkRvY3VtZW50SUQ9InhtcC5kaWQ6NkNGODQ3NDNFQTI0MTFFNjk2OEVDMkQzQUVBMTdCOEQiPiA8eG1wTU06RGVyaXZlZEZyb20gc3RSZWY6aW5zdGFuY2VJRD0ieG1wLmlpZDo2Q0Y4NDc0MEVBMjQxMUU2OTY4RUMyRDNBRUExN0I4RCIgc3RSZWY6ZG9jdW1lbnRJRD0ieG1wLmRpZDo2Q0Y4NDc0MUVBMjQxMUU2OTY4RUMyRDNBRUExN0I4RCIvPiA8L3JkZjpEZXNjcmlwdGlvbj4gPC9yZGY6UkRGPiA8L3g6eG1wbWV0YT4gPD94cGFja2V0IGVuZD0iciI/PgH7W0sAAADAUExURT+Zx0GaxyiNwP///6zT563U51uoz/7//5PG3zWUxDqWxY3D3lKjzKvS5rvb6yqOwL3c7IO926TP5H672YW+2+Pw95bI4EqfysHe7Wqw06LO5Hu52Ofy+Onz+ZHE37bZ6lOkzSmNwM/m8fL4+5LF38vj8Lzc6/j7/WCr0Wev047D3kugyjCRwszk8JXH4Pf7/ZjI4Wuw1IzC3W2y1KnR5oG82rbY6ny62Xm42MDd7PH3+y6Qwujz+KHN5JDE3oa/26rr524AAACiSURBVHjaZNDXFoIwEATQwASkg9gr9t4Ldv3/vzLRgAj7kHLPyWYSImeKxCtpkqHWME0USoooQNlU2TQi0gDU9cEFUAVtmWCVZ8MrOsg3KB8AJ+515qTZ6EsRuQVOvofp98aFGYY+p6A0EiFmwJXmGHltImhfc/AhOxGVLKtMxg8rkd7YAevnHYrxe1B3flKtXhM4usmfkGW9UzRv/yTqLcAANFsK2iWL92IAAAAASUVORK5CYII="
        },
        {
          "key": "appplattform",
          "value": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAASCAMAAABhEH5lAAAAGXRFWHRTb2Z0d2FyZQBBZG9iZSBJbWFnZVJlYWR5ccllPAAAAyhpVFh0WE1MOmNvbS5hZG9iZS54bXAAAAAAADw/eHBhY2tldCBiZWdpbj0i77u/IiBpZD0iVzVNME1wQ2VoaUh6cmVTek5UY3prYzlkIj8+IDx4OnhtcG1ldGEgeG1sbnM6eD0iYWRvYmU6bnM6bWV0YS8iIHg6eG1wdGs9IkFkb2JlIFhNUCBDb3JlIDUuNi1jMTM4IDc5LjE1OTgyNCwgMjAxNi8wOS8xNC0wMTowOTowMSAgICAgICAgIj4gPHJkZjpSREYgeG1sbnM6cmRmPSJodHRwOi8vd3d3LnczLm9yZy8xOTk5LzAyLzIyLXJkZi1zeW50YXgtbnMjIj4gPHJkZjpEZXNjcmlwdGlvbiByZGY6YWJvdXQ9IiIgeG1sbnM6eG1wPSJodHRwOi8vbnMuYWRvYmUuY29tL3hhcC8xLjAvIiB4bWxuczp4bXBNTT0iaHR0cDovL25zLmFkb2JlLmNvbS94YXAvMS4wL21tLyIgeG1sbnM6c3RSZWY9Imh0dHA6Ly9ucy5hZG9iZS5jb20veGFwLzEuMC9zVHlwZS9SZXNvdXJjZVJlZiMiIHhtcDpDcmVhdG9yVG9vbD0iQWRvYmUgUGhvdG9zaG9wIENDIDIwMTcgKE1hY2ludG9zaCkiIHhtcE1NOkluc3RhbmNlSUQ9InhtcC5paWQ6NkNGODQ3M0VFQTI0MTFFNjk2OEVDMkQzQUVBMTdCOEQiIHhtcE1NOkRvY3VtZW50SUQ9InhtcC5kaWQ6NkNGODQ3M0ZFQTI0MTFFNjk2OEVDMkQzQUVBMTdCOEQiPiA8eG1wTU06RGVyaXZlZEZyb20gc3RSZWY6aW5zdGFuY2VJRD0ieG1wLmlpZDo0RkMxMDA3NUVBMEExMUU2OTY4RUMyRDNBRUExN0I4RCIgc3RSZWY6ZG9jdW1lbnRJRD0ieG1wLmRpZDo0RkMxMDA3NkVBMEExMUU2OTY4RUMyRDNBRUExN0I4RCIvPiA8L3JkZjpEZXNjcmlwdGlvbj4gPC9yZGY6UkRGPiA8L3g6eG1wbWV0YT4gPD94cGFja2V0IGVuZD0iciI/PoDPaMEAAADAUExURff7/ZTG4OTx92ev04vB3Ya/2+v0+cXg7prJ4S+RwiiNwP///6bQ5VSkzYvC3UCax/r8/nG01d3t9dzt9WKs0YK92vX6/JzL4jiVxTWUxO32+s3l8NPo8kObyNzs9Y3D3vP5/LHW6LbY6rra6/z9/lqoz2Cr0dDm8dXp80qfyqrS5iuOwZ7M4ymNwIjA3Hq42I/E3t7u9efy+HS11qHN46TP5Oz1+u72+svj8DGSw6fR5X+72Uadyfv9/juXxfL4++lNLNwAAACnSURBVHjafJDnDsIwDIQ7aZtLB6tsyip77837vxVJqEilIvznzp8c62KFZEr5hYyKL1vfNhkyER6GHxDvX4gYenYATDmhzDxafJfFHJb6fce1IdZ73CJnHLmoAk0ECvtCXIEWdMt8fcxHr7MkV61EC5tim+pVGdVr9s5Wd6TK9HkktfoiNwA0DRjE8qEKlNmonfq2c4JDAuWSvsRtTsja+HOcTL0FGACKixJM2nn3pwAAAABJRU5ErkJggg=="
        },
        {
          "key": "everyware",
          "value": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAASCAMAAABhEH5lAAAAGXRFWHRTb2Z0d2FyZQBBZG9iZSBJbWFnZVJlYWR5ccllPAAAAyhpVFh0WE1MOmNvbS5hZG9iZS54bXAAAAAAADw/eHBhY2tldCBiZWdpbj0i77u/IiBpZD0iVzVNME1wQ2VoaUh6cmVTek5UY3prYzlkIj8+IDx4OnhtcG1ldGEgeG1sbnM6eD0iYWRvYmU6bnM6bWV0YS8iIHg6eG1wdGs9IkFkb2JlIFhNUCBDb3JlIDUuNi1jMTM4IDc5LjE1OTgyNCwgMjAxNi8wOS8xNC0wMTowOTowMSAgICAgICAgIj4gPHJkZjpSREYgeG1sbnM6cmRmPSJodHRwOi8vd3d3LnczLm9yZy8xOTk5LzAyLzIyLXJkZi1zeW50YXgtbnMjIj4gPHJkZjpEZXNjcmlwdGlvbiByZGY6YWJvdXQ9IiIgeG1sbnM6eG1wPSJodHRwOi8vbnMuYWRvYmUuY29tL3hhcC8xLjAvIiB4bWxuczp4bXBNTT0iaHR0cDovL25zLmFkb2JlLmNvbS94YXAvMS4wL21tLyIgeG1sbnM6c3RSZWY9Imh0dHA6Ly9ucy5hZG9iZS5jb20veGFwLzEuMC9zVHlwZS9SZXNvdXJjZVJlZiMiIHhtcDpDcmVhdG9yVG9vbD0iQWRvYmUgUGhvdG9zaG9wIENDIDIwMTcgKE1hY2ludG9zaCkiIHhtcE1NOkluc3RhbmNlSUQ9InhtcC5paWQ6ODA2OTAwMUZFQTI0MTFFNjk2OEVDMkQzQUVBMTdCOEQiIHhtcE1NOkRvY3VtZW50SUQ9InhtcC5kaWQ6ODA2OTAwMjBFQTI0MTFFNjk2OEVDMkQzQUVBMTdCOEQiPiA8eG1wTU06RGVyaXZlZEZyb20gc3RSZWY6aW5zdGFuY2VJRD0ieG1wLmlpZDo4MDY5MDAxREVBMjQxMUU2OTY4RUMyRDNBRUExN0I4RCIgc3RSZWY6ZG9jdW1lbnRJRD0ieG1wLmRpZDo4MDY5MDAxRUVBMjQxMUU2OTY4RUMyRDNBRUExN0I4RCIvPiA8L3JkZjpEZXNjcmlwdGlvbj4gPC9yZGY6UkRGPiA8L3g6eG1wbWV0YT4gPD94cGFja2V0IGVuZD0iciI/PsDtikoAAADAUExURbDf8uX1+67e8tfv+Or3/ODy+fn9/nzK6fX7/e/4/KTb8Fu95GLA5T2x3mnC5vH5/ZfV7Y3R7InQ63rJ6WTA5f///2vE5qLZ78fp9nbH6PP6/f7//2bB5dzx+d7y+Y7R7JTU7Y7Q64PN6lG54ZDT7JPU7Dmv3u34/H/M6qjc8Lji8/7+/v3+/4nP62zD5t7y+nLG52XB5mfC5bXh8nXI6N7x+aDZ77Dg8qPa74/S7JjV7ZzX7orQ7ITN6obO60u34YYWBfoAAACJSURBVHjaYhDFAAw0F5JlN7KQ5reQEJVTYRVltgIKMRoKMshYawsLiTLxMomq6gGFxI04RBl4OM0NWASUbTjEmIBCitzCkmLs6swmZrqa7MY8rCBVIpxs/JyiHIL2NlJ23BpsYLOUtGwFgBapcYly8TLogGxkteOzZBQV1VdgFjWVZ6G5HwECDAD1DBxuq38DoAAAAABJRU5ErkJggg=="
        },
        {
          "key": "newspilot",
          "value": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAASCAMAAABhEH5lAAAAGXRFWHRTb2Z0d2FyZQBBZG9iZSBJbWFnZVJlYWR5ccllPAAAAyhpVFh0WE1MOmNvbS5hZG9iZS54bXAAAAAAADw/eHBhY2tldCBiZWdpbj0i77u/IiBpZD0iVzVNME1wQ2VoaUh6cmVTek5UY3prYzlkIj8+IDx4OnhtcG1ldGEgeG1sbnM6eD0iYWRvYmU6bnM6bWV0YS8iIHg6eG1wdGs9IkFkb2JlIFhNUCBDb3JlIDUuNi1jMTM4IDc5LjE1OTgyNCwgMjAxNi8wOS8xNC0wMTowOTowMSAgICAgICAgIj4gPHJkZjpSREYgeG1sbnM6cmRmPSJodHRwOi8vd3d3LnczLm9yZy8xOTk5LzAyLzIyLXJkZi1zeW50YXgtbnMjIj4gPHJkZjpEZXNjcmlwdGlvbiByZGY6YWJvdXQ9IiIgeG1sbnM6eG1wPSJodHRwOi8vbnMuYWRvYmUuY29tL3hhcC8xLjAvIiB4bWxuczp4bXBNTT0iaHR0cDovL25zLmFkb2JlLmNvbS94YXAvMS4wL21tLyIgeG1sbnM6c3RSZWY9Imh0dHA6Ly9ucy5hZG9iZS5jb20veGFwLzEuMC9zVHlwZS9SZXNvdXJjZVJlZiMiIHhtcDpDcmVhdG9yVG9vbD0iQWRvYmUgUGhvdG9zaG9wIENDIDIwMTcgKE1hY2ludG9zaCkiIHhtcE1NOkluc3RhbmNlSUQ9InhtcC5paWQ6NkNGODQ3NDZFQTI0MTFFNjk2OEVDMkQzQUVBMTdCOEQiIHhtcE1NOkRvY3VtZW50SUQ9InhtcC5kaWQ6NkNGODQ3NDdFQTI0MTFFNjk2OEVDMkQzQUVBMTdCOEQiPiA8eG1wTU06RGVyaXZlZEZyb20gc3RSZWY6aW5zdGFuY2VJRD0ieG1wLmlpZDo2Q0Y4NDc0NEVBMjQxMUU2OTY4RUMyRDNBRUExN0I4RCIgc3RSZWY6ZG9jdW1lbnRJRD0ieG1wLmRpZDo2Q0Y4NDc0NUVBMjQxMUU2OTY4RUMyRDNBRUExN0I4RCIvPiA8L3JkZjpEZXNjcmlwdGlvbj4gPC9yZGY6UkRGPiA8L3g6eG1wbWV0YT4gPD94cGFja2V0IGVuZD0iciI/Pu0HPJMAAADAUExURTOTw5nJ4VqnzzqWxSiNwP///6zT5+Tx9/7//0Cax1CizEKbyCuOwfD3+/H3+8ni79jq9Ha311+q0EWcyJvK4ozC3Uygy1OkzYrB3bbZ6pfI4Wyx1LTX6T2Yxrvb63W21pbH4JPG3/X6/Gev09fq88Xg7nCz1ZzL4lypz6XP5aDM42Ks0fL4++fy+KrS5oS+24jA3IvC3fr8/rzc6+r0+ez1+uPw9+Hv9o7D3m6y1SqOwCuPwT+Zx9nr9Mrj79zs9T2fIX4AAACcSURBVHjajNDHDsIwEARQk3icBqG3AAm99975/7/CtoJYxAH24MOzxpo141/DfpI3T3wSW1loUroWUwBKb2oMfMzueJxf5AQ7oH70IeLnnYKKjIdb4KTJHU0lYMH2QNtUVIOeLM/Ic6N7eUEXWE94Wl0s46qXKDR4VYldJu1zOn1IEgqtmyRBdnQhzIqNPiGjJSOdXv6/z1HzFGAAcg0MguSWV/IAAAAASUVORK5CYII="
        }
      ]
    }
  ],
  "labels": {
    "Authors": "Författare",
    "PubStatus": "Status",
    "StatusSe": "StatusSe",
    "Channels": "Kanaler",
    "Section": "Sektion",
    "Service": "Service",
    "Tags": "Tagg",
    "MainChannel": "Huvudkanal",
    "_all": "Fritext"
  },
  "suggest": {
    "placeholder": "Alla artiklar",
    "help": "Filtrera flödet"
  }
}
```

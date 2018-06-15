## ❗️version 1 is `Deprecated` use version 2 instead❗️

### -Package
##### Indexfields
Sortable/Suggest are optional and should be mirrored in the OC-list plugin config

| Name | Type | Multivalued | Sortable | Suggest |
| --- | --- | --- | --- | --- |
| `Category` | string |  |  | x |
| `CoverUuid` | string |  |  |  |
| `ListUuid` | string |  |  |  |
| `Name` | string |  | x | x |
| `Products` | string | x |  | x |
| `Published` | Boolean |  |  |  |
| `PubStart` | Date |  |  |  |
| `PubStop` | Date |  |  |  |
| `PubStatus` | string |  |  | x |
| `Type` | string |  |  | x |

##### Content type map
(xxx) == content type relation => xxx = content type

| Property | Type | Multivalued | Indexfield |
| --- | --- | --- | --- |
| `CoverRelation` | (Article) |  |  |
| `ListRelation` | (List) |  |  |
| `Category` | string |  | Category |
| `CoverUuid` | string |  | CoverUuid |
| `ListUuid` | string |  | ListUuid |
| `Name` | string |  | Name |
| `Products` | string | x | Products |
| `Published` | Boolean |  | Published |
| `PubStart` | Date |  | PubStart |
| `PubStop` | Date |  | PubStop |
| `PubStatus` | string |  | PubStatus |
| `Type` | string |  | Type |

##### Extractor
Xpath

| Property | Mimetype | Xpath |
| --- | --- | --- |
| `Category` | infomaker/package-1.0 | /package/category/text() |
| `CoverUuid` | infomaker/package-1.0 | /package/cover/@uuid |
| `ListUuid` | infomaker/package-1.0 | /package/itemList/@uuid |
| `Name` | infomaker/package-1.0 | /package/name/text() |
| `Products` | infomaker/package-1.0 | /package/products//product/text() |
| `PubStart` | infomaker/package-1.0 | /package/pubStart/text() |
| `PubStop` | infomaker/package-1.0 | /package/pubStop/text() |
| `PubStatus` | infomaker/package-1.0 | /package/pubStatus/text() |
| `Type` | infomaker/package-1.0 | /package/type/text() |

##### Relation
| Property | Type | Target content type | Constraints Source Property | Constraints Target Property |
| --- | --- | --- | --- | --- |
| `CoverRelation` | Relation (contenttype) | Article | CoverUuid | uuid |
| `ListRelation` | Relation (contenttype) | List | ListUuid | uuid |

### -List
##### Indexfields
Sortable/Suggest are optional and should be mirrored in the OC-list plugin config

| Name | Type | Multivalued | Sortable | Suggest |
| --- | --- | --- | --- | --- |
| `ArticleUuids` | string | x |  |  |
| `Description` | text |  |  |  |
| `Name` | string |  | x | x |
| `Products` | string | x |  | x |
| `Type` | string |  |  | x |
| `ListItemLimit` | Integer |  |  |  |

##### Content type map
(xxx) == content type relation => xxx = content type

| Property | Type | Multivalued | Indexfield |
| --- | --- | --- | --- |
| `ArticleRelations` | (Article) | x |  |
| `PackageRelations` | (Package) | x |  |
| `ArticleUuids` | string | x | ArticleUuids |
| `Description` | string |  | Description |
| `Name` | string |  | Name |
| `Products` | string | x | Products |
| `Type` | string |  | Type |
| `ListItemLimit` | Integer |  |  | ListItemLimit |

##### Extractor
Xpath

| Property | Mimetype | Xpath |
| --- | --- | --- |
| `ArtilceUuids` | infomaker/list-2.0 | /list/items//item/@uuid |
| `Description` | infomaker/list-2.0 | /list/description/text() |
| `Name` | infomaker/list-2.0 | /list/name/text() |
| `Products` | infomaker/list-2.0 | /list/products//product/text() |
| `Type` | infomaker/list-2.0 | /list/type/text() |
| `ListItemLimit` | infomaker/list-2.0 | /list/items/@limit |

##### Relation
| Property | Type | Target content type | Constraints Source Property | Constraints Target Property |
| --- | --- | --- | --- | --- |
| `ArticleRelations` | Relation (contenttype) | Article | ArticleUuids | uuid |
| `PackageRelations` | Relation (contenttype) | Package | uuid | ListUuid |


## version 2
### Template config
```js
{
    "itemTemplate": {
        "title": [
            {
                "property": "articleHeadline"
            }
        ],
        "body": [
            {
                "property": "uuid"
            }
        ],
        "imageIdentifier": {
                "property": "imageUuid"
        }
    },
    "coverTemplate": {
        "title": [
            {
                "property": "teaserHeadline"
            }
        ],
        "body": [
            {
                "property": "teaserVignette"
            }
        ],
        "imageIdentifier": {
          "property": "teaserImageUuid"
        }
    }
}
```

### OC-list config
(config dependent on OC config above)

```js
{
    "writer": {
      "url": "http://writer.domain"
    },
    "icp": {
        "contentProvider": "CHANGE_ME_TO_ICC_CONTENT_PROVIDER",
        "thumbnail": "default"
    },
    "lcc": {
        "ocProvider": "CHANGE_ME_TO_LCC_OC_PROVIDER",
        "qsProvider": "CHANGE_ME_TO_LCC_QS_PROVIDER"
    },
    "defaultListLimit": 30,
    "displayPublishedFilter": false,
    "products": [
        {
            "name": "Barometern",
            "value": [
                "barometern"
            ]
        },
        {
            "name": "Samtliga",
            "value":[
                "barometern",
                "östran",
                "blt",
                "7ha",
                "bt",
                "ya"
            ]
        }
    ],
    "propertyMapping": [
        {
            "field": "hasBeenPublished",
            "ocProperty": "HasBeenPublished"
        },
        {
            "field": "etag",
            "ocProperty": "checksum"
        },
        {
            "field": "uuid",
            "ocProperty": "uuid"
        },
        {
            "field": "contentType",
            "ocProperty": "contenttype"
        },
        {
            "field": "name",
            "ocProperty": "Name"
        },
        {
            "field": "category",
            "ocProperty": "Category"
        },
        {
            "field": "description",
            "ocProperty": "Description"
        },
        {
            "field": "articleUuids",
            "ocProperty": "ArticleUuids"
        },
        {
            "field": "products",
            "ocProperty": "Products"
        },
        {
            "field": "listUuid",
            "ocProperty": "ListUuid"
        },
        {
            "field": "coverUuid",
            "ocProperty": "CoverUuid"
        },
        {
            "field": "pubStart",
            "ocProperty": "PubStart"
        },
        {
            "field": "pubStop",
            "ocProperty": "PubStop"
        },
        {
            "field": "pubStatus",
            "ocProperty": "PubStatus"
        },
        {
            "field": "cover",
            "ocProperty": "CoverRelation",
            "type": "relation"
        },
        {
            "field": "list",
            "ocProperty": "ListRelation",
            "type": "relation"
        },
        {
            "field": "imageUuid",
            "ocProperty": "ImageUuid"
        },
        {
            "field": "items",
            "ocProperty": "ArticleRelation",
            "type": "relation"
        },
        {
            "field": "itemList",
            "ocProperty": "ListUuid"
        },
        {
            "field": "package",
            "ocProperty": "PackageRelation",
            "type": "relation"
        },
        {
            "field": "headline",
            "ocProperty": "ArticleHeadline"
        },
        {
            "field": "section",
            "ocProperty": "Section"
        },
        {
            "field": "type",
            "ocProperty": "Type"
        }
    ],
    "articleOptions": {
        "propertiesToFetch": [
            "uuid",
            "contenttype",
            "ArticleHeadline",
            "Section",
            "ImageUuid",
            "HasBeenPublished"
        ]
    },
    "packageOptions": {
        "search": {
            "labels": {
                "ProductsSuggest": "Produkt",
                "PubStatus": "Status",
                "TypeSuggest": "Typ",
                "NameSortSuggest": "Namn"
            },
            "suggestQuery": "contenttype: Package",
            "suggestFields": [
                "Products",
                "PubStatus",
                "Type",
                "Name"
            ],
            "propertiesToFetch": [
                "contenttype",
                "uuid",
                "Name",
                "Type",
                "Category",
                "CoverUuid",
                "Products",
                "Published",
                "PubStart",
                "PubStop",
                "PubStatus",
                "ListUuid",
                "CoverRelation.uuid",
                "CoverRelation.ArticleHeadline",
                "CoverRelation.Section",
                "CoverRelation.ImageUuid",
                "ListRelation.uuid",
                "ListRelation.Description",
                "ListRelation.Name",
                "ListRelation.Type",
                "ListRelation.Products",
                "ListRelation.checksum",
                "ListRelation.ArticleUuids",
                "ListRelation.ArticleRelation.uuid",
                "ListRelation.ArticleRelation.ArticleHeadline",
                "ListRelation.ArticleRelation.Section",
                "ListRelation.ArticleRelation.ImageUuid",
                "ListRelation.ArticleRelation.HasBeenPublished"
            ]
        },
        "types": [
            {
                "name": "Utgåva",
                "value": "utgåva",
                "categories": [
                    {
                        "name": "Morgon",
                        "value": "morgon"
                    },
                    {
                        "name": "Kväll",
                        "value": "kväll"
                    },
                    {
                        "name": "Special",
                        "value": "special"
                    }
                ]
            },
            {
                "name": "Nyhetsbrev",
                "value": "nyhetsbrev",
                "categories": []
            }
        ]
    },
    "listOptions": {
        "search": {
            "labels": {
                "ProductsSuggest": "Produkt",
                "PubStatus": "Status",
                "NameSortSuggest": "Listnamn",
                "TypeSuggest": "Typ"
            },
            "sortProperty": "updated",
            "suggestQuery": "contenttype: List",
            "suggestFields": [
                "Products",
                "Name",
                "Type"
            ],
            "filters": {
                "ArticleRelation": {
                    "start": "$start",
                    "limit": "$limit"
                }
            },
            "propertiesToFetch": [
                "uuid",
                "contenttype",
                "Name",
                "Description",
                "Type",
                "ArticleUuids",
                "Products",
                "ArticleRelation.uuid",
                "ArticleRelation.ArticleHeadline",
                "ArticleRelation.Section",
                "ArticleRelation.ImageUuid",
                "ArticleRelation.HasBeenPublished",
                "PackageRelation.uuid",
                "PackageRelation.Name",
                "PackageRelation.Type",
                "PackageRelation.PubStatus",
                "PackageRelation.PubStart"
            ]
        },
        "types": [
            {
                "name": "Lista",
                "value": "list"
            },
            {
                "name": "Just nu",
                "value": "justnu"
            }
        ]
    }
}
```
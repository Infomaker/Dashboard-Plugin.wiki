<!-- ## ❗️version 1 is `Deprecated` use version 2 instead❗️ -->

<details><summary>OC-Config</summary>

### -Package


##### Indexfields
Sortable/Suggest are optional and should be mirrored in the OC-list plugin config

| Name | Type | Multivalued | Sortable | Suggest |
| --- | --- | --- | --- | --- |
| `PackageCategory` | string |  |  | x |
| `PackageCoverArticleUuid` | string |  |  |  |
| `PackageListUuid` | string |  |  |  |
| `Name` | string |  | x | x |
| `PackageProducts` | string | x |  | x |
| `PackagePublished` | Boolean |  |  |  |
| `PackagePubStart` | Date |  |  |  |
| `PackagePubStop` | Date |  |  |  |
| `PackagePubStatus` | string |  |  | x |
| `Type` | string |  |  | x |

##### Content type map
(xxx) == content type relation => xxx = content type

| Property | Type | Multivalued | Indexfield |
| --- | --- | --- | --- |
| `CoverRelation` | (Article) |  |  |
| `ListRelation` | (List) |  |  |
| `PackageCategory` | string |  | PackageCategory |
| `PackageCoverArticleUuid` | string |  | PackageCoverArticleUuid |
| `PackageListUuid` | string |  | PackageListUuid |
| `Name` | string |  | Name |
| `PackageProducts` | string | x | PackageProducts |
| `PackagePublished` | Boolean |  | PackagePublished |
| `PackagePubStart` | Date |  | PackagePubStart |
| `PackagePubStop` | Date |  | PackagePubStop |
| `PackagePubStatus` | string |  | PackagePubStatus |
| `Type` | string |  | Type |

##### Extractor
Xpath

| Property | Mimetype | Xpath |
| --- | --- | --- |
| `PackageCategory` | infomaker/package-1.0 | /package/category/text() |
| `PackageCoverArticleUuid` | infomaker/package-1.0 | /package/cover/@uuid |
| `PackageListUuid` | infomaker/package-1.0 | /package/itemList/@uuid |
| `Name` | infomaker/package-1.0 | /package/name/text() |
| `PackageProducts` | infomaker/package-1.0 | /package/products//product/text() |
| `PackagePubStart` | infomaker/package-1.0 | /package/pubStart/text() |
| `PackagePubStop` | infomaker/package-1.0 | /package/pubStop/text() |
| `PackagePubStatus` | infomaker/package-1.0 | /package/pubStatus/text() |
| `Type` | infomaker/package-1.0 | /package/type/text() |

##### Relation
| Property | Type | Target content type | Constraints Source Property | Constraints Target Property |
| --- | --- | --- | --- | --- |
| `CoverRelation` | Relation (contenttype) | Article | PackageCoverArticleUuid | uuid |
| `ListRelation` | Relation (contenttype) | List | PackageListUuid | uuid |

### -List
##### Indexfields
Sortable/Suggest are optional and should be mirrored in the OC-list plugin config

| Name | Type | Multivalued | Sortable | Suggest |
| --- | --- | --- | --- | --- |
| `ListArticleUuids` | string | x |  |  |
| `Description` | text |  |  |  |
| `Name` | string |  | x | x |
| `ListProducts` | string | x |  | x |
| `Type` | string |  |  | x |
| `ListItemLimit` | integer |  |  |  |
| `ListContentUuids` | string | x |  |  |
| `ListContentListUuids` | string | x |  |  |
| `ListContentPackageUuids` | string | x |  |  |

##### Content type map
(xxx) == content type relation => xxx = content type

| Property | Type | Multivalued | Indexfield |
| --- | --- | --- | --- |
| `ArticleRelations` | (Article) | x |  |
| `ContentPackageRelations` | (Package) | x |  |
| `ContentListRelations` | (List) | x |  |
| `ListArticleUuids` | string | x | ListArticleUuids |
| `Description` | string |  | Description |
| `Name` | string |  | Name |
| `ListProducts` | string | x | ListProducts |
| `Type` | string |  | Type |
| `ListItemLimit` | integer |  |  ListItemLimit |
| `ListContentUuids` | string | x |  ListContentUuids |
| `ListContentListUuids` | string | x |  ListContentListUuids |
| `ListContentPackageUuids` | string | x |  ListContentPackageUuids |

##### Extractor
Xpath

| Property | Mimetype | Xpath |
| --- | --- | --- |
| `ListArticleUuids` | infomaker/list-2.0 | /list/items//item/@uuid |
| `Description` | infomaker/list-2.0 | /list/description/text() |
| `Name` | infomaker/list-2.0 | /list/name/text() |
| `ListProducts` | infomaker/list-2.0 | /list/products//product/text() |
| `Type` | infomaker/list-2.0 | /list/type/text() |
| `ListItemLimit` | infomaker/list-2.0 | /list/items/@limit |
| `ListContentUuids` | infomaker/list-2.0 | /list/items//item[not(@type) or @type="Article"]/@uuid |
| `ListContentListUuids` | infomaker/list-2.0 | /list/items//item[@type="List"]/@uuid |
| `ListContentPackageUuids` | infomaker/list-2.0 | /list/items//item[@type="Package"]/@uuid |

##### Relation
| Property | Type | Target content type | Constraints Source Property | Constraints Target Property |
| --- | --- | --- | --- | --- |
| `ArticleRelations` | Relation (contenttype) | Article | ListArticleUuids | uuid |
| `PackageRelations` | Relation (contenttype) | Package | uuid | PackageListUuid |
| `ContentListRelations` | Relation (contenttype) | List | ListContentListUuids | uuid |
| `ContentPackageRelations` | Relation (contenttype) | Package | ListContentPackageUuids | uuid |
</details>


### v3 config

<details><summary>General config</summary>

```js
{
    "writer": {
        "url": "__INSERT_WRITER_URL__"
    },
    "lcc": {
        "provider": "__INSERT_LCC_PROVIDER__"
    },
    "icp": {
        "provider": "__INSERT_ICP_PROVIDER__",
        "thumbnail": "default"
    },
    "displayPublishedFilter": true,
    "defaultListLimit": 30
}
```
</details>

<details><summary>Property mapper</summary>

#### List property mapper
```js
{
    "checksum": "checksum",
    "uuid": "uuid",
    "limit": "ListItemLimit",
    "updated": "updated",
    "contentType": "contenttype",
    "name": "Name",
    "description": "Description",
    "type": "Type",
    "contentUuids": "ContentUuids",
    "products": "Products",
    "package": {
        "property": "PackageRelation"
    },
    "contentArticles": {
        "property": "ArticleRelations"
    },
    "contentPackages": {
        "property": "ContentPackageRelations"
    },
    "contentLists": {
        "property": "ContentListRelations"
    }
}
```

#### Package property mapper
```js
{
    "checksum": "checksum",
    "uuid": "uuid",
    "contentType": "contenttype",
    "updated": "updated",
    "name": "Name",
    "type": "Type",
    "category": "Category",
    "coverUuid": "CoverUuid",
    "products": "Products",
    "published": "Published",
    "pubStatus": "PubStatus",
    "pubStart": "PubStart",
    "pubStop": "PubStop",
    "listUuid": "ListUuid",
    "cover": {
        "property": "CoverRelation"
    },
    "list": {
        "property": "ListRelation"
    }
}
```

#### Article property mapper
```js
{
    "uuid": "uuid",
    "contentType": "contenttype",
    "headline": "ArticleHeadline",
    "section": "Section",
    "imageIdentifier": "ImageUuid",
    "hasPublishedVersion": "WriterHasPublishedVersion",
    "coverImageIdentifier": "TeaserImageUuid",
    "coverHeadline": "TeaserHeadline",
    "coverBody": "TeaserVignette",
    "tags": "Tags",
    "authors": "Authors",
    "ImageIdentifier": "ImageUuid"
}
```
</details>

<details><summary>Template config</summary>

#### Item template config
```js
{
    "title": [
        {
            "key": "headline"
        }
    ],
    "body": [
        {
            "key": "section"
        }
    ],
    "imageIdentifier": {
        "key": "imageIdentifier"
    }
}
```

#### Cover template config
```js
{
    "title": [
        {
            "key": "coverHeadline"
        }
    ],
    "body": [
        {
            "key": "coverBody"
        }
    ],
    "imageIdentifier": {
        "key": "coverImageIdentifier"
    }
}
```
</details>

<details><summary>Drop config</summary>

```js
[
    {
        "contentType": "List",
        "keysToFetch": [
            "contentType",
            "uuid",
            "name",
            "contentUuids"
        ]
    },
    {
        "contentType": "Package",
        "keysToFetch": [
            "contentType",
            "uuid",
            "type",
            "name",
            "pubStart",
            "pubStatus",
            "published",
            "cover.coverImageIdentifier",
            "category",
            "list.contentUuids",
            "list.uuid"
        ]
    },
    {
        "contentType": "Article",
        "keysToFetch": [
            "contentType",
            "uuid",
            "headline",
            "section",
            "imageIdentifier",
            "coverHeadline",
            "coverBody",
            "coverImageIdentifier",
            "hasPublishedVersion"
        ]
    }
]
```
</details>

<details><summary>Products</summary>

```js
[
    {
        "name": "Example-single-group",
        "value": [
                "esg"
        ]
    },
    {
        "name": "Example-multi-group",
        "value": [
                "emg-1",
                "emg-2"
        ]
    }
]
```
</details>

<details><summary>List options</summary>

```js
{
    "search": {
        "sortProperty": "updated",
        "suggestQuery": "contenttype: List",
        "filterQuery": "metadata_mimetype: infomaker/list-2.0",
        "suggestFields": [
            "Products",
            "Name",
            "Type"
        ],
        "labels": {
            "_all": "Fritext",
            "ListProducts": "Produkt",
            "Name": "Listnamn",
            "Type": "Typ",
            "Products": "Produkt"
        },
        "keysToFetch": [
            "contentArticles.tags",
            "contentArticles.authors"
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
```
</details>

<details><summary>Package options</summary>

```js
{
    "search": {
        "suggestQuery": "contenttype: Package",
        "filterQuery": "contenttype: Package AND metadata_mimetype: infomaker/package-1.0",
        "suggestFields": [
            "Products",
            "PubStatus",
            "Type",
            "Name",
            "Category"
        ],
        "keysToFetch": [
            "list.contentArticles.tags",
            "list.contentArticles.authors"
        ],
        "labels": {
            "_all": "Fritext",
            "PackageProducts": "Produkt",
            "PackagePubStatus": "Status",
            "Type": "Typ",
            "Name": "Namn",
            "PackageCategory": "Kategori",
            "Products": "Produkt",
            "PubStatus": "Status",
            "Category": "Kategori"
        }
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
}
```
</details>

<details><summary>Article options</summary>

```js
{
  "keysToFetch": []
}
```
</details>



### v2 config
<details><summary>Template config</summary>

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
</details>

<details><summary>OC-list config</summary>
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
        },
        {
            "field": "listItemLimit",
            "ocProperty": "ListItemLimit"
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
                "ListRelation.ListItemLimit",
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
            "propertiesToFetch": [
                "uuid",
                "contenttype",
                "Name",
                "Description",
                "Type",
                "ArticleUuids",
                "Products",
                "ListItemLimit",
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
</details>
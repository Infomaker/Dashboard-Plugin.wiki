## Customizations
```
writer endpoint: https://writer.tryout.infomaker.io
Show image: true
Show status: true
Show author: true
Open article in Writer: true
Open article in new window: true
Show icons: true
```
### List items status color mapping
```js
{
    "Article": {
        "draft": {
            "key": "imext:draft",
            "background": "#9d9d9d"
        },
        "withheld": {
            "key": "stat:withheld",
            "background": "#01b9fc",
            "inverted": true
        },
        "done": {
            "key": "stat:done",
            "background": "#31ff1d"
        },
        "usable": {
            "key": "stat:usable",
            "background": "#02ff05"
        }
    },
    "Concept": {
        "draft": {
            "key": "draft",
            "background": "#9d9d9d"
        },
        "withheld": {
            "key": "withheld",
            "background": "#01b9fc",
            "inverted": true
        },
        "done": {
            "key": "done",
            "background": "#18c391"
        },
        "usable": {
            "key": "usable",
            "background": "#01b9fc"
        }
    }
}
```
### List items content types icon mapping
```js
{
	"Article": "article",
	"Concept": "archive",
	"Image": "photo"
}
```

## Open content property mapping
### Properties to fetch
```
[
    "Headline",
    "WriterFileName",
    "ConceptName",
    "ArticleHeadline",
    "ConceptStatus",
    "WriterPubStatus",
    "ConceptAvatarUuid",
    "WriterAuthors",
    "ConceptImType"
]
```
### OC property map
```js
{
	"uuid": "uuid",
	"contentType": "contenttype",
	"headline": "Headline"
}
```
### ContentTypes map
```js
{
    "Article": {
        "headline": "ArticleHeadline",
        "status": "WriterPubStatus",
        "author": "WriterAuthors"
    },
    "Concept": {
        "headline": "ConceptName",
        "status": "ConceptStatus",
        "author": "ConceptImType",
        "imageIdentifier": "ConceptAvatarUuid"
    },
    "Image": {
        "imageIdentifier": "uuid",
        "headline": "WriterFileName"
    }
}
```
### OC search settings
```js
{
    "start": 0,
    "limit": 25
}
```

## ICP and image content provider
```
{
    "provider": "im-tryout",
    "function": "default"
}
```

## LCC and open content queries
```
lcc provider: im-tryout
```
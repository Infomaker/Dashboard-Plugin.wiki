# *** Under development ***

## Get a reference to the ViewUtil object
The Dashboard object exposes a ViewUtil class. You can access it like this:

```js
const ViewUtil = Dashboard.ViewUtil
```

## ViewUtil components


* [EnhanceWithClickOutside](https://github.com/Infomaker/Dashboard-Plugin/wiki/ViewUtil#enhancewithclickoutside)
* [QueryEventWrapper](https://github.com/Infomaker/Dashboard-Plugin/wiki/ViewUtil#queryeventwrapper)

### EnhanceWithClickOutside
```js
<ViewUtil.EnhanceWithClickOutside handleClickOutside={(event) => {}} />
```

| Attr | Type | Default | Description |
| --- | --- | --- | --- |
| `handleClickOutside` | function | null | callback when a click outside is triggered |




### QueryEventWrapper
```js
<ViewUtil.QueryEventWrapper qsInstance={this.qsInstance} search={"query"} onStreamEvent={(event) => {}}>
    <ChildComponent/>
</ViewUtil.QueryEventWrapper>
```
or
```js
<ViewUtil.QueryEventWrapper qsInstance={this.qsInstance} search={"query"}>
    <ChildComponent /> //child component need to implement the onStreamEvent function
</ViewUtil.QueryEventWrapper>
```

| Attr | Type | Default | Description |
| --- | --- | --- | --- |
| `qsInstance` | object | null | a instance of LCC QueryStreamer object |
| `search` | string | null | a valid OC query to listen for events on |
| `onStreamEvent` | function | null | callback when a event has occurred |


# Live Content Cloud Agent Plugin

The LCC Agent Plugin is an easy way to search Open Content and setup/receive notifications from QueryStreamer vid Infocaster.

# Installation & Configuration

## Prerequisites for new customers
* Add customer configuration to QueryStreamer. Also, add a catch-all property-notify rule in OpenContent Notifier that will notify QS. Talk to the backend team about this.
* Configure customer access to Infocaster. Talk to the backend team about this.
* If no auth-config should be stored in Dashboard plugin configs, proxies that add basic auth must be setup (and limited to customer and Infomaker IPs). Talk to the backend team about this.

## Install path

Recommended version: `1-0-3`

* Dev: `https://plugins-dev.s3.amazonaws.com/io-infomaker-lcc/{{VERSION}}`
* Stage: `https://plugins-dev.s3.amazonaws.com/io-infomaker-lcc/{{VERSION}}`
* Prod: `https://plugins-dev.s3.amazonaws.com/io-infomaker-lcc/{{VERSION}}`

## Configuration
The plugin needs to be configured with endpoints and credentials for InfoCaster, Open Content and QueryStreamer.

Example config:
```json
{
  "infocaster" : {
    "host" : "wss://infocaster-ws.lcc.infomaker.io",
    "publisher" : "customer",
    "token" : ""
  },
  "contentProviders" : {
    "im-demo" : {
      "opencontent" : {
        "host" : "http://xlibris.demo.oc.imit.infomaker.io:8080",
        "username" : "username",
        "password" : "password"
      },
      "querystreamer" : {
        "host" : "https://querystreamer-stage.lcc.infomaker.io",
        "username" : "username",
        "password" : "password"
      }
    }
  }
}

```
# Using LCC Agent
## Getting started
The first thing you need to do is to request a helper LCC class to aid you when performing Open Content queries or streaming QueryStreamer events.

Wait for the LCC plugin to be ready and then send the event `io.infomaker.lcc:getLCCLib`. You'll get an `io.infomaker.lcc:LCCLib` event containing the LCC class in reply. Instantiate the new LCC and hit `start()`.
```js
this.ready('io.infomaker.lcc', () =>
    this.on('io.infomaker.lcc:LCCLib', userData => {
       let LCC = userData.LCC;
       this.lcc = new LCC({
           plugin : this,
           onLccReadyStateChange : this.onLccReadyStateChange.bind(this)
        });
        this.lcc.start();
    });
    this.send('io.infomaker.lcc:getLCCLib', {v:1});
});
```

When the state of LCC change the `onLccReadyStateChange()` callback will be called with `true` or `false` as a single argument.

```js
onLccReadyStateChange(lccReady){
    if(lccReady){
        // Here you can restore saved queries etc..
    }
}
```

## Open Content
To access Open Content you call `lcc.opencontent()` with the name of content provider you want to use (from config).
Access to `search` and `suggest` is simplified by two helper functions, but any OC REST API endpoint can be reached using the `request` function.
The functions returns promises.

[Open Content API Documentation](http://xlibris.demo.oc.imit.infomaker.io:8080/opencontent/apidocs/)

### Search
```js
let searchQuery = {
    q: {
        contenttype: 'Article'
    }
};
this.lcc.opencontent('im-demo').search(searchQuery).then(searchResult => {
    console.log(searchResult);
});
```

### Suggest
```js
let suggestQuery = {
    'field': ['Author', 'PubStatus'],
    'incompleteWord': ['John', 'John'],
    'type': 'ngram'
};
this.lcc.opencontent('im-demo').suggest(suggestQuery).then(suggestResult => {
    console.log(suggestResult);
});
```


### Generic OC API request
```js
let params = {
    'endpoint': 'eventlog',
    'method': 'GET',
    'qs': {
      'event' : 12345
    }
};
this.lcc.opencontent('im-demo').request(params).then(eventlogRes => {
    console.log(eventlogRes);
});
```

## QueryStreamer
To handle streams in QueryStreamer you call `lcc.querystreamer()` with the name of content provider you want to use (from config), createStream and deleteStream is enabled on this instance.

[QueryStreamer API Documentation](https://querystreamer.lcc.infomaker.io/documentation)

[ElasticSearch Query Format Documentation](https://www.elastic.co/guide/en/elasticsearch/reference/current/_introducing_the_query_language.html)

### Cleanup
**When a stream is no longer needed, delete it. Please don't forget call `deleteStream(streamId)` in your `componentWillUnmount`.**

### Create stream
When calling create stream, pass a request object and a callback function as parameters. This will return a promise that resolves with a stream ID. New events will land in the callback function you provided.

```js
const BUNDLE = "@plugin_bundle";
const VERSION = "@plugin_version";

const onStreamEvent = (event) => {
    const ocEvent = event.data.payload.result
    const noLongerMatching = event.data.payload.parameters.noLongerMatchingQuery
}

const req = {
    query : {
        match_all: []
    },
    config : {
        'notifyOnNoLongerMatchingQuery' : true
    },
    meta : {
        origin : {  // Add bundle and version to meta.origin. This helps when troubleshooting.
            bundle : BUNDLE,
            version : VERSION
        }
    }
}

const querystreamer = this.lcc.querystreamer('im-demo');
return querystreamer.createStream(req, onStreamEvent).then(res => {
    this.streamId = res.streamId;
});
```

### Delete stream
```js
this.lcc.querystreamer('im-demo').deleteStream(this.streamId);
```

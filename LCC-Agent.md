# Live Content Cloud Agent Plugin

The LCC Agent Plugin is an easy way to search Open Content and setup/receive notifications from QueryStreamer vid Infocaster.

# Installation & Configuration

## Install path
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
The first thing you need to do is to request a helper LCC class to aid you when performing OC queried or streaming QueryStreamer events. 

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

When LCC is ready the `onLccReadyStateChange()` callback will be called with `true` or `false` as a single argument. 

```js
onLccReadyStateChange(lccReady){
    if(lccReady){
        // Here you can restore saved queries etc..
    }
}
```

## Open Content
To query open content you call `lcc.opencontent()` with the name of content provider you want to use (from config), search and suggest is enabled on this instance. The functions returns promises, if you'd rather use callbacks, pass one along as a parameter.

### Search
```js
let searchQuery = {
    q: {
        contenttype: 'Article'
    }
};
lcc.opencontent({{config provider from config}}).search(searchQuery).then(searchResult => {
    console.log(searchResult);
});
```

```js
let searchQuery = {
    q: {
        contenttype: 'Article'
    }
};
lcc.opencontent({{config provider from config}}).search(searchQuery, () => {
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
lcc.opencontent({{config provider from config}}).suggest(suggestQuery).then(suggestResult => {
    console.log(suggestResult);
});
```

```js
let suggestQuery = {
    'field': ['Author', 'PubStatus'],
    'incompleteWord': ['John', 'John'],
    'type': 'ngram'
};
lcc.opencontent({{config provider from config}}).suggest(suggestQuery, () => {
    console.log(suggestResult);
});
```

## Setup stream in QS
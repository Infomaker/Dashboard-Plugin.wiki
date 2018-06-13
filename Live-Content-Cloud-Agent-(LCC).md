# Live Content Cloud Agent Plugin
<img src="https://plugins-prod.s3.amazonaws.com/io-infomaker-lcc/1-2-1/icon.png" width="100">

>`Version: 1.2.1 PROD`
>`Version: 1.3.0 DEV & STAGE`

The LCC Agent Plugin is an easy way to search Open Content and setup/receive notifications from QueryStreamer vid Infocaster.

# Installation & Configuration

## Prerequisites for new customers
* Add customer configuration to QueryStreamer. Also, add a catch-all property-notify rule in OpenContent Notifier that will notify QS. Talk to the backend team about this.
* Configure customer access to Infocaster. Talk to the backend team about this.

## Installing
### LCC Agent plugin urls
* Dev: `https://plugins-dev.s3.amazonaws.com/io-infomaker-lcc/{{VERSION}}`
* Stage: `https://plugins-dev.s3.amazonaws.com/io-infomaker-lcc/{{VERSION}}`
* Prod: `https://plugins-dev.s3.amazonaws.com/io-infomaker-lcc/{{VERSION}}`

in your dashboard go to > plugins > install plugin >
>`https://plugins-prod.s3.amazonaws.com/io-infomaker-lcc/1-2-1`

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
![dashboard-lcc-agent](https://s3-eu-west-1.amazonaws.com/dashboard-graphics/lcc-agent.gif)

## Develop with LCC Agent

## [Use LCC Agent in your Plugin](https://github.com/Infomaker/Dashboard-Plugin/wiki/Develop-with-LCC)
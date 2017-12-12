# Image Content Provider (ICP) Agent
<img src="https://plugins-prod.s3-eu-west-1.amazonaws.com/se-infomaker-icp/1-0-0/icon.png" width="100">

>`Version: 1.0.0`

## Description
ICP containing functionality to create specific image sources

## Installation & Configuration
### Install
in your dashboard go to > plugins > install plugin >
>`https://plugins-prod.s3-eu-west-1.amazonaws.com/se-infomaker-icp/1-0-0`

### Configure
The plugin needs to be configured with endpoints, providers, and functions.
- go to Plugins > ICP Agent > settings
- add your own config inside the configEditor field

Example config:
```js
{
    "contentProviders": {
        "imengine-provider": {
            "type": "imengine",
            "endpoint": "https://domain/imengine/image.php",
            "functions": {
                "default": {
                    "template": "uuid=[identifier]&type=[type:preview]&function=hardcrop&width=[width]&height=[height]&q=80"
                },
                "thumbnail": {
                    "template": "uuid=[identifier]&type=[type:preview]&function=thumbnail&width=[width]&height=[height]&q=80"
                },
                "crop": {
                    "template": "uuid=[identifier]&type=[type:preview]&function=cropresize&width=[width]&height=[height]&x=[x:0.5]&y=[y:0.5]&crop_w=400&crop_h=300&q=80"
                }
            }
        },
        "imgix-with-signature-provider": {
            "type": "imgix",
            "endpoint": "https://domain.imgix.net",
            "token": "TOKEN-GOES-HERE-FOR_SIGNATURE-IMGIX",
            "functions": {
                "default": {
                    "template": "[identifier]?w=[width]&h=[height]&s=[signature]"
                },
                "crop": {
                    "template": "[identifier]?w=[width]&h=[height]&fit=crop&crop=faces&s=[signature]"
                }
            }
        }
    }
}
```

![dashboard-icp-agent](https://s3-eu-west-1.amazonaws.com/dashboard-graphics/icp-agent.gif)

#### Functions
Functions are a way to configure new image functions into the plugin. This can later be used by different plugins. The criteria is that each function at least contains a "default" function as a fallback.

#### Template strings
The strings are built upon known structure for the specific service and should be the query strings of each services without the starting "?".
Each parameter is build with a key=[value] structure where value can be followed by a :optional argument. Example: key[value:optional] where optional is a default value if non is passed to the specific function.


### How to use 
In your plugin you need to send an event to the ICP agent in order the get a handler to get your provider
```js
this.icp = undefined
 
this.ready('se.infomaker.icp', () => {
    this.on('se.infomaker.icp:ICPLib', userData => {
        let ICP = userData.ICP
        let handler = new ICP()                

        this.icp = handler.getImageProvider('name-of-image-provider') // i.e. "imengine-provider" from example config
        
        let imgSrc = this.icp.getImageSrc('crop', {
            identifier: "123e4567-e89b-12d3-a456-426655440000",
            width: 400,
            height: 300,
            x: 20,
            y: 45	
        })
         
        // imgSrc == https://domain/imengine/image.php?uuid=123e4567-e89b-12d3-a456-426655440000&type=preview&function=cropresize&width=400&height=300&x=20&y=45&crop_w=400&crop_h=300&q=80
    })
    
    this.send('se.infomaker.icp:getICPLib') 
})
```

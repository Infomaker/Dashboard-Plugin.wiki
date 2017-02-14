## Plugin icon S3 upload
### Added in Dashboard-Plugin version 1.1.8
From this version it is possible to add an icon.png to the project root directory. Then on script upload:s3 this icon will be uploaded to the plugin S3 destination and the local manifest file will be automatically updated.

## Size
The plugin icon should be 600x600px.

## Good to know
If the icon is uploaded after the plugin has been installed you will need to update your plugin in the Dashboard so that the latest manifest containing the icon url can be fetched.

## Lazy update for plugins < 1.1.8
It is possible to download the updated [s3.js](https://github.com/Infomaker/Dashboard-Plugin/blob/master/s3.js) and replace your previous s3.js file to enable the icon upload.
## s3.js

In the root of the plugin project you will find a script file named s3.js. This script can upload all of the plugin files to a S3 bucket of your choosing. Run the following command to upload you plugin:

```sh
yarn upload:s3 accessKeyId="YOUR_ACCESS_KEY_ID" secretAccessKey="YOUR_SECRET_ACCESS_KEY" bucket="YOUR_BUCKET"
```

This will first execute
```sh
yarn build:prod
```

The plugin path will be formatted as following

[S3_URL_PATH]/[PLUGIN_BUNDLE]/v[VERSION]

⚠️ **_The (major) version property from the manifest file will be used when building the path. So see to that it is correct._**

Example of manifest path
```
https://s3-eu-west-1.amazonaws.com/you-bucket/se-infomaker-dashboard-plugin/v1/manifest.json
```
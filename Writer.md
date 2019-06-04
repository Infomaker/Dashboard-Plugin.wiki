# Writer Plugin
<img src="https://plugins-stage.s3.amazonaws.com/se-infomaker-writer/1-4-0/icon.png" width="100">

>`Version: 1.6.0`

The Writer is not developed by the Dashboard team, so if you have any questions, issues or want to know more about the Writer go to [https://infomaker.github.io/NPWriterDevelopers/](https://infomaker.github.io/NPWriterDevelopers)

## Getting started
Embed the Infomaker Writer directly into your Dashboard.

![dashboard-writer](https://s3-eu-west-1.amazonaws.com/dashboard-graphics/Writer.png)

#### Installing
in your dashboard go to > plugins > install plugin >
- Stage: `https://plugins-stage.s3.amazonaws.com/se-infomaker-writer/{{VERSION}}`
- Prod: `https://plugins-prod.s3.amazonaws.com/se-infomaker-writer/{{VERSION}}`
- IMID: `https://plugins-imid-dev.s3.amazonaws.com/se-infomaker-writer/{{VERSION}}`


## [Writer Release Notes](https://github.com/Infomaker/Dashboard-Plugin/wiki/Writer-Release-Notes)

## what's new
- Fix displaying the full tab title if it's possible.
- Fix mounting integration plugin between Dashboard and Writer when `Meta` tab is not active in Writer.
- Added config to display eathir Article's headline or Article's name as a tab title if Tabs are active.

#### Configured with a Writer endpoint
- in your Dashboard go to > plugins > Writer > settings.
- and add Writer endpoint url, `example: https://writer.demo.imit.infomaker.io`
- and then click save.

![dashboard-writer-endpoint](https://s3-eu-west-1.amazonaws.com/dashboard-graphics/Writer-endpoint.gif)

#### Activate Writer-Tabs
- in your Dashboard after you have installed Writer Plugin go to > Dashboard menu > Application settings.
- in Writer Plugin settigs, click on writer tabs switch button.
- and then click save, to save the changes.

![dashboard-writer-tabs](https://s3-eu-west-1.amazonaws.com/dashboard-graphics/Writer-tabs.gif)

#### Choose Tab title value
Now you can choose between Article's headline and Article's name to be as a Tab title when you have your Tabs active
- in your Dashboard after you have installed Writer Plugin go to > Store > Writer plugin.
- Click on settings button.
- You will See at the bottom of the Settings section two options that you can select from
- Select your option and click on save

![dashboard-writer-tabs](https://s3-eu-west-1.amazonaws.com/dashboard-graphics/Writer-tabs-title.png)
# Dashboard Widget Buttons

## Getting started
<img src="https://plugins-stage.s3.amazonaws.com/se-infomaker-dashboard-widget-buttons/v1/icon.png" width="100">

>`Version: 1.1.0`

> **Version 1.1.0 available only in stage** 

> **Required Dashboard v > v1.7.0**

![dashboard-widget-buttons-1](https://s3-eu-west-1.amazonaws.com/dashboard-graphics/wiki-dwb-1.png)
![dashboard-widget-buttons-2](https://s3-eu-west-1.amazonaws.com/dashboard-graphics/wiki-dwb-2.png)
![dashboard-widget-buttons-3](https://s3-eu-west-1.amazonaws.com/dashboard-graphics/wiki-dwb-3.png)

### Installing
in your dashboard go to > plugins > install plugin >
- Stage: `https://plugins-stage.s3.amazonaws.com/se-infomaker-dashboard-widget-buttons/v1`
- Prod: `https://plugins-prod.s3.amazonaws.com/se-infomaker-dashboard-widget-buttons`

### [Dashboard Widget Buttons Release Notes.](https://github.com/Infomaker/Dashboard-Plugin/wiki/Dashboard-Widget-Buttons-Release-Notes)

## What's new
- Added functionality to open Dashboard Applications in Modal with widget button.
- Added functionality to dispatch Dashboard events.
- Improved Setup/Edit widget button settings.


## Add new widget button to open an url
- In Dashbaord Widget buttons settings click on + Create new button.
- In Text input add your button text.
- In URL input add your url to open on click on your button.

![DWB-url](https://s3-eu-west-1.amazonaws.com/dashboard-graphics/wiki-dwb-url.gif)

## Add new widget button to open an application
- In Dashbaord Widget buttons settings click on + Create new button.
- Click on event code icon.
- In Text input add your button text.
- Select Open an application from the drop down.
- In bundle type your Dashboard application bundle to open
- In title type your Modal title to display when the application has been opened in Modal.

> it's posible to add onApplicationRendered obj as send obj, to dispatch send event when the application has been rendered will be fired on componentDidMount()

![DWB-application](https://s3-eu-west-1.amazonaws.com/dashboard-graphics/wiki-dwb-application.gif)

## Add new widget button to dispatch an event
- In Dashbaord Widget buttons settings click on + Create new button.
- Click on event code icon.
- In Text input add your button text.
- Select Dispatch an event from the drop down.
- Add your send event object to fire on click on the button.

![DWB-dispatch](https://s3-eu-west-1.amazonaws.com/dashboard-graphics/wiki-dwb-dispatch.gif)
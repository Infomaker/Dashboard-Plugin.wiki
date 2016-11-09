# Getting started
This guide will teach you how to build a plugin with an application, agent and widget. Also how to communicate between them and fetching external data.

Before you get started you should read ["The anatomy of a plugin"](https://github.com/Infomaker/Dashboard-Plugin/wiki/The-anatomy-of-a-plugin) and have understanding of a plugins life cycle.

### Introduction
Our scenario is to build a plugin that fetches data from [Krisinformation (SE)](https://www.krisinformation.se/om-krisinformation.se/oppen-data) and displays it in a list with a details view in a modal, we also want to refresh the data on a user selected interval. To let the user know when the latest update was we put that info in a widget. The data should be cached and persisted between users.

### Prerequisites
* Git
* NodeJS

We also need to get the [Dashboard Developer Plugin](https://github.com/Infomaker/Dashboard-Plugin). Follow the install instructions in the `README.md`

## Building the plugin

### Step 1: Configuring the plugin
The information about the plugin is in the `manifest.json` file in the root of the plugin. I will call the plugin Krisinformation, we will also give is a bundle name in reversed domain style.
```json
{
  "bundle": "se.infomaker.Krisinformation",
  "name": "Krisinformation",
  "author": "Infomaker Scandinavia AB",
  "version": "1.0"
}
```

### Step 2: Install the plugin
As the Developer Plugin contains a basic example its now possible to install the plugin. We want to follow the process in the Dashboard so we will start install it before we start the implementation.

First start by [setting up the local development server](https://github.com/Infomaker/Dashboard-Plugin/blob/master/README.md#server) for the plugin. Open your Dashboard and go to the Store, click the "install plugin"-button and enter the URL to your local environment, you get the URL from the console, mine is `http://localhost:7000`.

The plugin will now show up in the list of installed plugins but as "inactive". Click on the plugin and then the "activate"-button.

### Step 3: Creating plugin settings
As we want the user to be able to choose the refresh interval we will create a plugin settings method in the settings object. Open your editor and `Index.jsx` located in `/src/js/components/plugin/`. We will now work with the Settings class. First we remove the `application()` method as we do not need any settings specific to an application instance.

To enable the plugin take settings we will add a `plugin()` method. Using the pre-built settings objects in the GUI-library we can take the refresh interval as an ConfigInput and validate it as required and numerical, we will also give it a reference so we can access it from the config object later on. My Settings class now look like this:

```js
class Settings extends Dashboard.Settings {
	plugin() {
		return <Dashboard.GUI.ConfigInput ref="refreshRate" validation={['required', 'numerical']}
	}
}
```
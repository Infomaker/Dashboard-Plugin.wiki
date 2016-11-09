# Getting started
This guide will teach you how to build a plugin with an application, agent and widget. Also how to communicate between them and fetching external data.

Before you get started you should read ["The anatomy of a plugin"](https://github.com/Infomaker/Dashboard-Plugin/wiki/The-anatomy-of-a-plugin) and have understanding of a plugins life cycle.

### Introduction
Our scenario is to build a plugin that fetches data from X and displays it in a list, we want to refresh the data on a user selected interval. To let the user know when the latest update was we put that info in a widget. The data should be cached and persisted between users.

### Prerequisites
* Git
* NodeJS

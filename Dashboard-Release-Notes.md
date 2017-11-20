## 1.4.0

* Plugin that throw errors will not affect other plugins. Improved plugin error handling and stack trace for plugin developers
* New GUI component SuggestSearch
* Nice new style for workspace settings and other views
* Updated React to version 16 [release notes](https://github.com/facebook/react/blob/master/CHANGELOG.md#1600-september-26-2017)
* Fix for offline mode so that it does not disable any workspaces. It is therefore possible to develop a plugin that works offline. 
* Bug fixes 🐛

## 1.3.0

* Fix for issue that not all plugins were loaded at start 🎉
* Fix for resize bugs of store and plugin view
* First implementation of GUI events
* Popover now uses click as default trigger action
* Possible to click and hold on add workspace icon to import workspaces
* Config editor optimizations
* Added confirm prompt for exiting of plugin config editor
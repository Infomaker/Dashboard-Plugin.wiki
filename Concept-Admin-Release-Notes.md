## 4.1.0 _IMID only_
- Added ability to add own units on to a concept
- Added the new 'Group'-concept
- Updated styles to use styled-components

## 3.2.1
- Fixed issue causing avatars to not show/be unlinked in detail view

## 3.2.0
- Added support for bulk changes `delete, compare&replace and change status` (requires OC config with "full status value" property).
- Used application confirm instead of notification confirm.

## 3.1.0 `Deprecated - use 3.2.1 instead`
- Added support for adding, editing and deleting same as links (requires OC config with "same as" properties)

## 3.0.0
- Added support for changing concept type after creation (requires new field to fully update associated concepts)
- Bugfixes for map when in a type change/compare replace mode.
- Updated GUI in view for specific concept

## 2.1.1
- Display empty section if Concept item have no associatedWith items.

## 2.1.0
- Added support to upload custom avatars for concepts.
- Avoid crashing if Concept Admin missing `associatedWith` config.

## 1.4.0
* Support set default values for `Status, Notes` for created new Concept

## 1.3.0
* Added associated with functionality.
* Improved map functionality to reduce complexity of polygons by using Douglas Peucker algorith.
* Improved map functionality to display self intersections and hence don't let the user save faulty data.

## 1.2.0
* Added functionality to allow custom config types.

## 1.1.0
* Bugfixes 🐛.
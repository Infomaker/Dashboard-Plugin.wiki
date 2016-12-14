## @plugin_bundle
### Added in Dashboard-Plugin version 1.0.3
Will be replaced with the bundle value (unmodified) from manifest.json.

```js
Dashboard.register({
    bundle: "@plugin_bundle",
    application: Application
})
```

## @plugin_bundle_class
### Added in Dashboard-Plugin version 1.1.5
Will be replaced with the bundle value (modified) from manifest.json. All dots will be replaced with dashes so that is can be used as a valid classname.

```scss
.@plugin_bundle_class {
    /* css */
}
```

```jsx
<GUI.Wrapper className="@plugin_bundle_class">
    <GUI.Title text="hello world" />
</GUI.Wrapper>
```
# Dashboard.Settings

Settings component used for your plugin settings config

### Simple Settings
```jsx
class MySettings extends Dashboard.Settings {
    plugin() {
        return(
            <GUI.ConfigInput name={'username'} ref={refs => this.settings['username'] = refs}/>
            <GUI.ConfigPassword name={'password'} ref={refs => this.settings['password'] = refs}/>
        )
    }
}
```

You can access your config from Dashboard components with `props.config.username && props.config.password`
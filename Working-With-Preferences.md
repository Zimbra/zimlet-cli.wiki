Add your own preferences to the Settings Menu by using the `settings` plugin with a settings configuration object:

```js
plugins.register('settings', {
  // A unique ID for this zimlets settings menu.
  id: 'com_zimbra_x_your_zimlet_name',

  // The text in the Settings panel list
  title: 'Apollo Cache Control',

  // The body of the Settings panel
  // props.value           contains all information about the current settings provided by `fields`
  // props.onFieldChange   use this to change the values of a field. changes are not committed until the user presses "Save".
  component: ({ value, onChange ...props }) => 'Settings for Apollo Cache Control Zimlet.',

  // The preference fields that your zimlet will be modifying.
  // TODO: Docs unfinished, refer to https://github.com/ZimbraOS/zm-x-web/blob/develop/src/components/settings/constants.js
  fields: {
    myCoolNewSetting: {
      type: 'userPref',
      key: 'zimbraPrefSomethingRandom',
      defaultValue: 0
    }
  }

  // Optional, hide the settings when this function returns true.
  hide: (props) => false
});


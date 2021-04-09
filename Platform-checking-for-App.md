
## Platform checking 

If there is a requirement to write some platform-specific logic. So that we can do with the `getPlatformType` function which checks for the platform on which the app is running and returns the following value:

`'electron'  // if running on Desktop App`

`'android'   // if running on Android Mobile App `

`'ios'       // if running on iOS Mobile App `

`undefined   // if none of the above. `

There is a constant `PLATFORM_TYPES` that is also available to match the result.

`PLATFORM_TYPES = {`
	`ELECTRON: 'electron',`
	`ANDROID: 'android',`
	`IOS: 'ios'`
`};`

you can import both from `@zimbra-client/platform`.


## See example for use

```js
import { h } from 'preact';
import createApp from './components/app';
import { getPlatformType, PLATFORM_TYPES } from '@zimbra-client/platform';

export default function Zimlet(context) {
const platformType = getPlatformType(); // return 'electron'|'android'|'ios'|undefined

if (platformType === PLATFORM_TYPES.ELECTRON) {
	// Write platform specific logic here...
};

// Rest of the component code...
}
```

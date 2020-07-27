The navigation of the application is updated with a new layout that would comprise of verticals on the top and each of the verticals will have their tab navigation inside the vertical. This change in the core is expected to change the way the zimlets were registering to Menu Item slot and would give developers a new way to register a tab item (menu item) slot to the individual verticals as well.

### New Layout of Verticals
![Page layout](https://i.gyazo.com/612280a622828c11a60648772d472e6d.png)

As you can see, the icons next to the logo represent the new verticals that are added to the app. They are **email, calendar, videoapps, chatapps, cloudapps, contacts, extensions**.

### To add a permanent tab inside the vertical
If you are developing a zimlet which needs to add a tab inside a vertical, this is the change that it would require to register the zimlet as a tab inside a vertical.

**Contents of the main entry to the zimlet which registers a tab under chatapps vertical**

````
import { createElement } from 'preact';
import { Text } from 'preact-i18n';
import { SLUG } from './constants';
import { withIntl } from './enhancers';
import App from './components/app';
import { MenuItem } from '@zimbra-client/components';
import { useClientConfig } from '@zimbra-client/hooks';

export default function Zimlet(context) {
	const { plugins } = context;
	const exports = {};

	exports.init = function init() {
		plugins.register(`slot::chatapps-menu-item`, CustomMenuItem);
	};

	// Create a main nav menu item.
	// withIntl should be used on every component registered via plugins.register(). You will see this in the App index.js file as well
	function CustomMenuItem() {
		return withIntl()(() => {
			const { slugs } = useClientConfig({ slugs: 'routes.slugs' });
			return (
				<MenuItem responsive icon="user" href={`/${slugs.chatapps}/${SLUG}`}>
					<Text id="newtab.menuItem" />
				</MenuItem>
			);
		});
	}

	return exports;
}

````

### To add a closable tab inside the vertical

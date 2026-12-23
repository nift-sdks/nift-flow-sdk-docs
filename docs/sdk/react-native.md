# React Native SDKs

## Requirements
- Node 24 or later to install the package and build your app
- `react-native-svg` 14 or later
- `lottie-react-native` 6.7.2 or later, including 7

## Installation

### 1. Install package
Add a `.npmrc` file and include
```sh
@nift-sdks:registry=https://npm.pkg.github.com
//npm.pkg.github.com/:_authToken={GITHUB_TOKEN}
```
and/or a `.yarnrc.yml` file and include
```sh
npmScopes:
  nift-sdks:
    npmAlwaysAuth: true
    npmRegistryServer: "https://npm.pkg.github.com/nift-sdks/"
    npmAuthToken: "{GITHUB_TOKEN}"
```

Then install version **4.1.0**:
```sh
npm install @nift-sdks/nift-card-flow-react-native@4.1.0
```
or
```sh
yarn add @nift-sdks/nift-card-flow-react-native@4.1.0
```
### 2. Peer Dependencies
Make sure all peer dependencies are installed.

```sh
npm install @react-native-clipboard/clipboard
npm install lottie-react-native
npm install react-native-device-info
npm install react-native-gesture-handler
npm install react-native-reanimated
npm install react-native-svg
```
or
```sh
yarn add @react-native-clipboard/clipboard
yarn add lottie-react-native
yarn add react-native-device-info
yarn add react-native-gesture-handler
yarn add react-native-reanimated
yarn add react-native-svg
```

### 3. Font Assets
To support font assets used, merge the following to your project's `react-native.config.js` file (create the file if it does not exist already).


```js
module.exports = {
    project: {
        ios:{},
        android:{}
    },
    assets:["node_modules/@nift-sdks/nift-card-flow-react-native/src/assets"],
}
```

To sync fonts, call
```sh
npx react-native-asset
```
If the `npx` command isn't available, install as a dev dependency instead and call `yarn react-native-asset`

### 4. Install pods
`cd ios` and `pod install`. Run it again when you update the SDK.

### 5. Add GIF support
React Native has GIF animations off by default for Android. Because many gift images are actually GIFs, it's important to enable GIF support.
In the android, look for `build.gradle` file under app. Under dependencies, add the following:
```kotlin
implementation("com.facebook.fresco:animated-gif:3.6.0")
```
**Note**: Use the same version of Fresco as your version of React Native; 3.6.0 is for React Native 0.78. To find yours, open [this file](https://github.com/facebook/react-native/blob/0.78-stable/packages/react-native/gradle/libs.versions.toml), switch to the branch for your version, and look for `fresco`. Without this, Android shows only the first frame of a GIF.

## Usage
To initialize the service, call `NiftCardFlow.initialize` with the customer info (type shown below), referral code, and your client ID (will be given to you). `initialize` must be called before displaying the view, but can be called multiple times.

```tsx
import { NiftCardFlow } from '@nift-sdks/nift-card-flow-react-native';
import type { NiftCardCustomer } from '@nift-sdks/nift-card-flow-react-native';

const customerInfo: NiftCardCustomer = {
  customer: {
    firstName: 'Person',
    lastName: 'Surname',
    email: 'person@email.com',
    zipcode: '02110',
  },
  countryCode: 'US',
};

NiftCardFlow.initialize(customerInfo, 'referralcode1234', '12345');
```
`initialize` throws an error if the referral code or client ID is blank.

**Note:** Please keep in mind that referral code and client ID are subject to change and should not be hard coded.

The view takes the following optional props:
- `linkHandler`: used when URLs need to be opened in a special way. If set, the SDK no longer opens any URLs itself
- `errorHandler`: used to know what errors may happen (i.e. network errors) especially so that they can be displayed somehow to the user
- `selectionHandler`: if set, this function is called when a user successfully selects a gift
- `toastHandler`: if set, this function is called with a message that is meant to be shown as a toast message, and the SDK no longer shows its own toasts. Allows anyone implementing this to customize how toasts are displayed
- `isDarkTheme`: whether to show the dark or light theme. Defaults to false for the light theme (see [Themes](#themes))
- `fontFamily`: your own fonts to use in the Nift Card flow (see [Custom Fonts](#custom-fonts))

```tsx
import { Linking } from 'react-native';
import Toast from 'react-native-root-toast';
import { NiftCardFlowView } from '@nift-sdks/nift-card-flow-react-native';
import type { NiftErrorCallback, NiftLinkCallback } from '@nift-sdks/nift-card-flow-react-native';

const errorHandler: NiftErrorCallback = (_error) => {
  Toast.show('error', { duration: Toast.durations.SHORT });
};
const linkHandler: NiftLinkCallback = (link) => {
  Linking.openURL(link);
};
const selectionHandler = () => {
  Toast.show('user selected a gift!');
};

// ...

<NiftCardFlowView errorHandler={errorHandler} linkHandler={linkHandler}
                  selectionHandler={selectionHandler}
                  isDarkTheme={false} />
```
**Note:** Because the nift card flow view has fixed elements that should not move, DO NOT PLACE THE NIFT CARD FLOW VIEW IN A SCROLLABLE VIEW. The library itself handles scrolling.

**Error Handling**

The error handler in the react native SDK can receive 2 main errors:
 - `ApiResponseError`: can happen because of a network related issue.
 - `SecurityError`: happens when a user isn't allowed to access our servers. This is usually country related (i.e. trying to access from an unsupported country).

### Tracking Impressions
To record when a customer sees your entry point to the Nift Card flow (such as a banner or a button), call `NiftCardFlow.trackImpression` when it's shown. It doesn't need `initialize` to be called first.

```ts
trackImpression(
  referralCode: string,
  clientID: string,
  customerID: string,
  options?: { countryCode?: NiftCountry; placement?: string }
): Promise<void>
```

| name                  | type        | default      |
|:----------------------|:------------|:-------------|
| `referralCode`        | string      | - (required) |
| `clientID`            | string      | - (required) |
| `customerID`          | string      | - (required) |
| `options.countryCode` | NiftCountry | - (optional) |
| `options.placement`   | string      | - (optional) |

- `customerID`: your own ID for the customer, up to 128 characters.
- `placement`: where the entry point is shown in your app, to tell several entry points apart. Up to 32 characters.

For example:
```tsx
import { useEffect } from 'react';
import { NiftCardFlow } from '@nift-sdks/nift-card-flow-react-native';

function NiftBanner() {
  useEffect(() => {
    NiftCardFlow.trackImpression('referralcode1234', '12345', 'customer-id', {
      placement: 'home_banner',
    }).catch(() => {
      // A required value is blank
    });
  }, []);

  // Your banner
}
```

The promise is rejected only if the referral code, client ID or customer ID is blank. It isn't rejected if the request itself fails, so there's nothing to retry.

### Themes
The SDK comes with a default light theme and a default dark theme. Themes are currently configured by us (Nift), so please contact us to change the colors, fonts or other styles for your app. Anything not customized uses the default for that theme.

The light theme is shown unless you ask for the dark one with `isDarkTheme`. The SDK doesn't follow the device's appearance on its own. To switch themes for a view that's already shown, change the prop.

### Custom Fonts
To use your own fonts, add them to your app and pass their names in `fontFamily`:
```tsx
const fontFamily = {
  regularFont: { name: 'YourFont-Regular' },
  boldFont: { name: 'YourFont-Bold' },
};

<NiftCardFlowView fontFamily={fontFamily} />
```
Each name is for one exact font, not a whole family. On iOS, it's the font's PostScript name. On Android, it's the file's name in `assets/fonts`, without the extension. Give the file the PostScript name so that the same value works on both.

## Types
### NiftCardCustomer
| name            | type         | default           |
|:----------------|:-------------|:------------------|
| `customer`      | Customer     | - (required)      |
| `countryCode`   | NiftCountry  | `'US'`            |
| `language`      | NiftLanguage | `'en'`            |
| `profile`       | object       | - (optional)      |
| `passedMLDA`    | boolean      | - (optional)      |

- `passedMLDA`: whether the user is of minimum legal drinking age or not.
- `countryCode`: ISO 2 letter country code (`US`, not `USA`). Right now only the US, Canada, Australia, and the UK are supported. Defaults to the US.
- `language`: language code. Right now only english, french and spanish are supported. Defaults to english.**\***
- `profile`: any user info you want to attach to the customer in Nift to provide better gifts. If used, this must be a hash.

**Note:** Even if a language is selected, if the gift or your location (based on client ID/referral code) doesn't support the language, a language that is supported will be shown instead (most likely english). i.e. only Canadian locations support french at the moment.

### Customer
| name        | type   | default      |
|:------------|:-------|:-------------|
| `firstName` | string | - (required) |
| `lastName`  | string | - (required) |
| `email`     | string | - (required) |
| `zipcode`   | string | - (optional) |

### NiftCountry
`'US' | 'CA' | 'GB' | 'AU'`

### NiftLanguage
`'en' | 'fr' | 'es'`

### NiftFontFamily
| name           | type            | default                       |
|:---------------|:----------------|:------------------------------|
| `regularFont`  | NiftFontVariant | - (required)                  |
| `boldFont`     | NiftFontVariant | - (required)                  |
| `semiBoldFont` | NiftFontVariant | - (optional) defaults to bold |
| `extraBoldFont`| NiftFontVariant | - (optional) defaults to bold |

### NiftFontVariant
| name   | type   | default      |
|:-------|:-------|:-------------|
| `name` | string | - (required) |

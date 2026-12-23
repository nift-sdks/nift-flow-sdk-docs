# Nift's Android SDK for the Nift Card Flow

## Using the SDK

### Main Use
Our Android SDK gives access to a few classes to support instantiating and using the `NiftCardFlowFragment`(Android View) or `NiftCardFlowScreen` (Jetpack Compose).

```kotlin
val fragment = NiftCardFlowFragment(niftCardFlowConfig)
```
```kotlin
NiftCardFlowScreen(niftCardFlowConfig, modifier = Modifier)
```

To instantiate either view, a `NiftCardFlowConfig` is needed. As named, this class is what configures the nift card flow. 
```kotlin
NiftCardFlowConfig(
    context: Context,
    customerInfo: CustomerInfo,
    referralCode: String,
    clientId: String,
    isDarkTheme: Boolean = false,
    fontFamily: FontFamily? = null
)
```
To create the config, please provide context, customer info, Nift referral code, and the client ID (will be given to you). To show the dark theme, use the optional argument `isDarkTheme` (see [Themes](#themes)). And because fonts in Android require a resource ID that can change any time, we provided an optional argument for configuring the font family (compose).

The `CustomerInfo` type contains the customer (first name, last name, email, and an optional zipcode) and optional fields country code, preferred language, whether the user has passed minimum drinking age or not, and a profile  for any extra info that will help select better gifts for the customer.

**Note:** Detailed type info is listed below.

All together, creating the fragment looks like the following:
```kotlin
val customerInfo = CustomerInfo(customer = Customer(firstName = "Person", lastName = "Surname", email = "person@email.com"))
val context = requireContext()
val config = NiftCardFlowConfig(context, customerInfo, "referralcode1234", "12345")
val fragment =  NiftCardFlowFragment(config)
```
**Note:** Please keep in mind that referral code and client ID are subject to change and should not be hard coded.

And creating the screen looks like the following:
```kotlin
@Composable
fun ComposableView(...) {
  val customerInfo = CustomerInfo(customer = Customer(firstName = "Person", lastName = "Surname", email = "person@email.com"))
  val context = LocalContext.current
  val config = remember { NiftCardFlowConfig(context, customerInfo, "referralcode1234", "12345") }
  NiftCardFlowScreen(config)
}
```
**Note:** Create the config inside `remember` (or in a view model), so that recomposition doesn't create a new one.

**Note:** Because the nift card flow view has fixed elements that should not move, DO NOT PLACE THE NIFT CARD FLOW VIEW IN A SCROLLABLE VIEW. The library itself handles scrolling.

### Tracking Impressions
To record when a customer sees your entry point to the Nift Card flow (such as a banner or a button), call `NiftManager.trackImpression` when it's shown. It doesn't need a `NiftCardFlowConfig`.

```kotlin
suspend fun trackImpression(
    context: Context, referralCode: String, clientId: String, customerId: String,
    countryCode: SupportedCountry? = null, placement: String? = null
)
```

| name           | type             | default      |
|:---------------|:-----------------|:-------------|
| `context`      | Context          | - (required) |
| `referralCode` | String           | - (required) |
| `clientId`     | String           | - (required) |
| `customerId`   | String           | - (required) |
| `countryCode`  | SupportedCountry | - (optional) |
| `placement`    | String           | - (optional) |

- `customerId`: your own ID for the customer, up to 128 characters.
- `placement`: where the entry point is shown in your app, to tell several entry points apart. Up to 32 characters.

For example, in Jetpack Compose:
```kotlin
@Composable
fun NiftBanner() {
  val context = LocalContext.current

  LaunchedEffect(Unit) {
    try {
      NiftManager.trackImpression(
        context = context,
        referralCode = "referralcode1234",
        clientId = "12345",
        customerId = "customer-id",
        placement = "home_banner"
      )
    } catch (e: IllegalArgumentException) {
      // A required value is blank
    }
  }

  // Your banner
}
```

`trackImpression` throws an `IllegalArgumentException` if the referral code, client ID or customer ID is blank. It doesn't throw if the request itself fails, so there's nothing to retry.

### Themes
The SDK comes with a default light theme and a default dark theme. Themes are currently configured by us (Nift), so please contact us to change the colors, fonts or other styles for your app. Anything not customized uses the default for that theme.

The light theme is shown unless you ask for the dark one. The SDK doesn't follow the device's dark theme setting on its own.

To start with the dark theme, set `isDarkTheme` when creating the config:
```kotlin
NiftCardFlowConfig(context, customerInfo, "referralcode1234", "12345", isDarkTheme = true)
```

To switch themes for a view that's already shown, call `setIsDarkTheme` on the config:
```kotlin
suspend fun setIsDarkTheme(value: Boolean)
```

### Additional Functions
In the NiftCardFlowConfig, there are optional functions that can be called, many of which can be used for callbacks (with Kotlin Flow).

To receive errors (such as network errors), `getErrorUpdates` can be called.
```kotlin
fun getErrorUpdates(): Flow<Throwable> 
```

To handle the look and feel of toast messages, call `connectToastHandler`.
```kotlin
suspend fun connectToastHandler(): Flow<String>
```
**Note:** Calling this will disable default toast message handling. To enable the default toast message handling again, please call `disconnectToastHandler`.

To control how URLs are opened/displayed, please call `connectLinkHandler`.
```kotlin
suspend fun connectLinkHandler(): Flow<String>
```
**Note:** Similar to `connectToastHandler`, `connectLinkHandler` will stop the SDK from opening any URLs. Call `disconnectLinkHandler` to enable the default behaviour again.

To receive a callback when the user selects a gift, call `getSelectionUpdates`
```kotlin
fun getSelectionUpdates(): Flow<Unit>
```

## Requirements
- Android 7.1 (API level 25) or later as your app's `minSdk`
- The latest version of Android Studio and Gradle

## How to install
To install for Android development:

1. Add the token we gave you to `gradle.properties` in your Gradle home folder (`~/.gradle/gradle.properties`), not the one in your project, so that it isn't committed:
   ```properties
   NIFT_ANDROID_PACKAGE_TOKEN=your-token
   ```
   On a build server, you can set the environment variable `ORG_GRADLE_PROJECT_NIFT_ANDROID_PACKAGE_TOKEN` instead.
2. In `settings.gradle.kts`, add our repository under `dependencyResolutionManagement`:
   ```kotlin
   dependencyResolutionManagement {
       repositories {
           google()
           mavenCentral()
           maven {
               name = "GitHubPackages"
               url = uri("https://maven.pkg.github.com/nift-sdks/nift-card-flow-android-source")
               credentials {
                   username = "oauth"
                   password = providers.gradleProperty("NIFT_ANDROID_PACKAGE_TOKEN").get()
               }
           }
       }
   }
   ```
   If your project declares its repositories in `build.gradle` files instead, add the `maven` block there.
3. In your app's `build.gradle.kts`, add the package:
   ```kotlin
   dependencies {
       implementation("com.nift:nift-card-flow:3.4.0")
   }
   ```
4. Sync the project in Android Studio

## Types
### CustomerInfo
| name            | type         | default           |
|:----------------|:-------------|:------------------|
| `customer`      | Customer     | - (required)      |
| `countryCode`   | SupportedCountry  | `US`             |
| `language`      | SupportedLanguage | `en`             |
| `profile`       | `Map<String, Any>`       | - (optional)      |
| `passedMLDA`    | Boolean      | - (optional)      |

- `passedMLDA`: whether the user is of minimum legal drinking age or not. Leaving this null uses the default Nift behaviour
- `countryCode`: ISO 2 letter country code. Right now only the US, Canada, Australia, and the UK are supported. Defaults to the US.
- `language`: language code. Right now only english, french and spanish are supported. Defaults to english.**\***
- `profile`: any user info you want to attach to the customer in Nift to provide better gifts. If used, this must be a map with simple values.

**Note:** Even if a language is selected, if the gift or your location (based on client ID/referral code) doesn't support the language, a language that is supported will be shown instead (most likely english). i.e. only Canadian locations support french at the moment.

### Customer
| name        | type   | default      |
|:------------|:-------|:-------------|
| `firstName` | String | - (required) |
| `lastName`  | String | - (required) |
| `email`     | String | - (required) |
| `zipcode`   | String | - (optional) |

### SupportedCountry
`US | CA | GB | AU` 

### SupportedLanguage
`en | fr | es`

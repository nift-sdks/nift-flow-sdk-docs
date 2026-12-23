Nift's iOS SDK for the Nift Card Flow

## Using the SDK
### Main Use

Our iOS SDKs gives access to a few classes and structs to support instantiating and using the nift card flow (Swift UI).

Before anything else is called, Nift modules must first be installed
```swift
import NiftCardFlow

NiftCardFlow.install()
```
This sets up all adapaters and dependencies. The Nift Card flow will not work if this is not called.

To show the view, call `NiftCardFlowView`. 
```swift
import NiftCardFlowSource

NiftCardFlowView(config: niftCardFlowConfig)
```

To use with UIKit, pass the SwiftUI view to a `UIHostingController`.
```swift
import NiftCardFlowSource

let view = NiftCardFlowView(config: niftCardFlowConfig)
UIHostingController(rootView: view)
```
**Note:** Because the nift card flow view has fixed elements that should not move, DO NOT PLACE THE NIFT CARD FLOW VIEW IN A SCROLLABLE VIEW. The library itself handles scrolling.

The `NiftCardFlowConfig` uses a few things for initialization: a `CustomerInfo` instance, `referralCode` (String), `clientID` (String), `isDarkTheme` (optional Bool), and `fontFamily` (optional `NiftFont`) instance for defining a custom font to use in the Nift Card flow.

The `CustomerInfo` type contains the customer (first name, last name, email, and an optional zipcode) and optional fields country code, preferred language, whether the user has passed minimum drinking age or not, and a profile for any extra info that will help us select better gifts for the customer.

```swift
NiftCardFlowConfig(customerInfo: CustomerInfo, referralCode: String, clientId: String, isDarkTheme: Bool = false, fontFamily: NiftFont? = nil)
```

\* Detailed type info is listed below.

All together, creating the view looks like the following:
```swift
import NiftCardFlowSource

struct ContentView: View {
    var config = try? NiftCardFlowConfig(
        customerInfo: CustomerInfo(
            customer: Customer(
                email: "person@email.com",
                firstName: "Person",
                lastName: "Surname"
            )
        ),
        referralCode: "code",
        clientId: "xxxxxxxxxx")

    var body: some View {
        if let config {
            NiftCardFlowView(config: config)
                .frame(maxWidth: .infinity, maxHeight: .infinity)
        }
    }
}
```

`NiftCardFlowConfig` throws a [`ConfigError`](#configerror) if a required value is missing. Use `do`/`catch` instead of `try?` to see which one.

Please keep in mind that referral code and client ID are subject to change and should not be hard coded.

### Tracking Impressions
To record when a customer sees your entry point to the Nift Card flow (such as a banner or a button), call `NiftManager.trackImpression` when it's shown. `NiftCardFlow.install()` must be called first.

```swift
public static func trackImpression(
    referralCode: String, clientId: String, customerId: String,
    countryCode: SupportedCountry? = nil, placement: String? = nil
) async throws
```

| name           | type             | default      |
|:---------------|:-----------------|:-------------|
| `referralCode` | String           | - (required) |
| `clientId`     | String           | - (required) |
| `customerId`   | String           | - (required) |
| `countryCode`  | SupportedCountry | - (optional) |
| `placement`    | String           | - (optional) |

- `customerId`: your own ID for the customer, up to 128 characters.
- `placement`: where the entry point is shown in your app, to tell several entry points apart. Up to 32 characters.

For example, in SwiftUI:
```swift
import NiftCardFlowSource

NiftBanner()
    .task {
        do {
            try await NiftManager.trackImpression(
                referralCode: "code",
                clientId: "xxxxxxxxxx",
                customerId: "customer-id",
                placement: "home_banner"
            )
        } catch {
            // A required value is missing, or NiftCardFlow.install() wasn't called
        }
    }
```

`trackImpression` only throws a [`ConfigError`](#configerror), for setup mistakes. It doesn't throw if the request itself fails, so there's nothing to retry.

### Themes
The SDK comes with a default light theme and a default dark theme. Themes are currently configured by us (Nift), so please contact us to change the colors, fonts or other styles for your app. Anything not customized uses the default for that theme.

The light theme is shown unless you ask for the dark one. The SDK doesn't follow the device's appearance on its own.

To start with the dark theme, set `isDarkTheme` when creating the config:
```swift
try NiftCardFlowConfig(customerInfo: customerInfo, referralCode: "code", clientId: "xxxxxxxxxx", isDarkTheme: true)
```

To switch themes for a view that's already shown, call `setIsDarkTheme` on the config:
```swift
public func setIsDarkTheme(darkTheme: Bool)
```

### Additional Functions
In the `NiftCardFlowConfig`, there are optional functions that can be called, many of which can be used for callbacks (with Combine).

To receive errors (such as network errors), `getErrorUpdates` can be called.
```swift
public func getErrorUpdates() -> AnyPublisher<Error, Never>
```

To handle the look and feel of toast messages, call `connectToastHandler()`.
```swift
public func connectToastHandler() -> AnyPublisher<String, Never>
```
**Note**: Calling this will disable default toast message handling. To enable the default toast message handling again, please call `disconnectToastHandler`.

To control how URLs are opened/displayed, please call `connectLinkHandler`.
```swift
public func connectLinkHandler() -> AnyPublisher<String, Never>
```

**Note**: Similar to `connectToastHandler`, `connectLinkHandler` will stop the SDK from opening any URLs. Call `disconnectLinkHandler` to enabled the default behaviour again.

To receive a callback when the user selects a gift, call `getSelectionUpdates`
```swift
public func getSelectionUpdates() -> AnyPublisher<Void, Never>
```

## Requirements
- iOS 17 or later
- Xcode 26.4 or later, which comes with a built-in Swift Package Manager

For more information on Swift Package Manager, view the [official Swift documentation](https://www.swift.org/package-manager/).

## How to install
To install for iOS development:

via Xcode:
1. Go to File > Add Package Dependencies
2. Enter the package URL with token (https://oauth2:{GITHUB_TOKEN}@github.com/nift-sdks/nift-card-flow-ios.git). This should not require signing in separately with a user.
3. Select your dependency rule (usually Up to Next Major Version)
4. (Optional) To show the confetti animation on the start page, repeat these steps for **one** of our [Lottie](https://github.com/airbnb/lottie-ios) packages, using the same token, and add its `NiftCardFlowLottie` product to your app target:
    - If your app uses `lottie-spm`, or doesn't use Lottie yet: https://oauth2:{GITHUB_TOKEN}@github.com/nift-sdks/nift-card-flow-ios-lottie.git
    - If your app uses `lottie-ios`: https://oauth2:{GITHUB_TOKEN}@github.com/nift-sdks/nift-card-flow-ios-lottie-ios.git

or add the following to the dependencies in your Package.swift
```swift
.package(url: "https://oauth2:{GITHUB_TOKEN}@github.com/nift-sdks/nift-card-flow-ios.git", from: "4.1.0"),
// Optional, for the confetti. Use nift-card-flow-ios-lottie-ios.git instead if your app uses lottie-ios.
.package(url: "https://oauth2:{GITHUB_TOKEN}@github.com/nift-sdks/nift-card-flow-ios-lottie.git", from: "1.0.0")
```

and to your target's dependencies
```swift
.product(name: "NiftCardFlow", package: "nift-card-flow-ios"),
// Optional, for the confetti. The package is nift-card-flow-ios-lottie-ios if your app uses lottie-ios.
.product(name: "NiftCardFlowLottie", package: "nift-card-flow-ios-lottie")
```

No code is needed for the confetti; `NiftCardFlow.install()` finds the package. Without it, the flow works the same with no confetti.

## Types
### CustomerInfo
| name            | type         | default           |
|:----------------|:-------------|:------------------|
| `customer`      | Customer     | - (required)      |
| `countryCode`   | SupportedCountry  | `.US`             |
| `language`      | SupportedLanguage | `.en`             |
| `profile`       | `[String: Any]`       | - (optional)      |
| `passedMLDA`    | Bool      | - (optional)      |

- `passedMLDA`: whether the user is of minimum legal drinking age or not.
- `countryCode`: ISO 2 letter country code. Right now only the US, Canada, Australia, and the UK are supported. Defaults to the US.
- `language`: language code. Right now only english and french are supported. Defaults to english.**\***
- `profile`: any user info you want to attach to the customer in Nift to provide better gifts. If used, this must be a hash.

**Note:** Even if a language is selected, if the gift or your location (based on client ID/referral code) doesn't support the lanugage, a language that is supported will be shown instead (most likely english). i.e. only Canadian locations support french at the moment.

### Customer
| name        | type   | default      |
|:------------|:-------|:-------------|
| `firstName` | string | - (required) |
| `lastName`  | string | - (required) |
| `email`     | string | - (required) |
| `zipcode`   | string | - (optional) |

### NiftCountry
`.US | .CA | .GB | .AU` 

### NiftLanguage
`.en | .fr`

### NiftFont
| name        | type   | default      |
|:------------|:-------|:-------------|
| `regular` | string | - (required) |
| `bold`  | string | - (required) |
| `semiBold`     | string | - (optional) defaults to bold |
| `extraBold`   | string | - (optional) defaults to bold |

### ConfigError
Thrown when the SDK is set up incorrectly.

| case                  | thrown by                               | reason |
|:----------------------|:----------------------------------------|:-------|
| `missingReferralCode` | `NiftCardFlowConfig`, `trackImpression` | The referral code is empty |
| `missingClientId`     | `NiftCardFlowConfig`, `trackImpression` | The client ID is empty |
| `missingEmail`        | `NiftCardFlowConfig`                    | `emailEncrypted` is true, but the customer has no email |
| `missingCustomerId`   | `trackImpression`                       | The customer ID is empty |
| `notInstalled`        | `trackImpression`                       | `NiftCardFlow.install()` wasn't called first |

New cases may be added in later versions, so include `@unknown default` when switching over it.

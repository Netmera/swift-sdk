# Netmera iOS SDK

Netmera iOS SDK lets you understand your app users, send them targeted push notifications, popups and in-app messages, and analyze the results on the [Netmera](https://www.netmera.com) platform.

This README is a quick start and API reference. For panel setup, certificates, REST APIs and other details, see the [Netmera Developer Guide](https://user.netmera.com/netmera-developer-guide/platforms/ios/new-ios-swift).

## Contents

- [Requirements](#requirements)
- [Installation](#installation)
- [Setup](#setup)
- [Push Notifications](#push-notifications)
- [Notification Service Extension](#notification-service-extension)
- [Notification Content Extension](#notification-content-extension)
- [Events](#events)
- [User Management](#user-management)
- [Communication Preferences](#communication-preferences)
- [Deep Linking](#deep-linking)
- [Inbox](#inbox)
- [Geofence & Location](#geofence--location)
- [Advertising ID](#advertising-id)
- [Live Activities](#live-activities)
- [Remote Config](#remote-config)
- [Coupons](#coupons)
- [Data Transfer & SDK Lifecycle](#data-transfer--sdk-lifecycle)
- [SSL Pinning](#ssl-pinning)
- [License](#license)

## Requirements

- Xcode 14 or later
- iOS 12.0 or later
- Live Activities: iOS 16.1 or later (iOS 17.2 or later to start them remotely)

## Installation

> **CocoaPods is no longer supported.** Starting with version 4.32.0, the SDK is distributed only through Swift Package Manager. Versions up to 4.31.0 remain available on CocoaPods, but no new versions will be published there. If you use CocoaPods today, remove the Netmera pods from your Podfile, run `pod install`, and follow the steps below.

1. In Xcode, go to **File > Add Package Dependencies...**
2. Enter `https://github.com/Netmera/swift-sdk.git`.
3. Choose a dependency rule (for example **Up to Next Major Version** from `4.32.0`) and click **Add Package**.
4. Add the products you need to the right targets:

| Product | Add to | Use it for |
| --- | --- | --- |
| `NetmeraAnalytic` | App | Events and user management. Required. |
| `NetmeraAnalyticAutotracking` | App | Automatic screen and action tracking |
| `NetmeraNotification` | App | Push notifications, popups, in-app messages, deep links, category preferences |
| `NetmeraNotificationInbox` | App | Push inbox |
| `NetmeraLocation` | App | Location |
| `NetmeraGeofence` | App | Geofence messages |
| `NetmeraAdvertisingId` | App | Advertising identifier (IDFA) |
| `NetmeraLiveActivity` | App | Live Activities |
| `NetmeraNotificationServiceExtension` | Notification Service Extension | Media and rich push |
| `NetmeraNotificationContentExtension` | Notification Content Extension | Carousel and slider push |

If your project uses a `Package.swift` file:

```swift
dependencies: [
    .package(url: "https://github.com/Netmera/swift-sdk.git", from: "4.32.0")
],
targets: [
    .target(
        name: "YourApp",
        dependencies: [
            .product(name: "NetmeraAnalytic", package: "swift-sdk"),
            .product(name: "NetmeraNotification", package: "swift-sdk"),
        ]
    )
]
```

## Setup

### 1. Push certificate

Create an APNs key or certificate and upload it in the Netmera panel under **Developer > Push Backends > iOS**. A `.p8` key is recommended, and it is required for Live Activities. The bundle ID must match in your project, the certificate and the panel. See [SDK Integration](https://user.netmera.com/netmera-developer-guide/platforms/ios/new-ios-swift/sdk-integration) for step-by-step instructions.

### 2. Configure Netmera

There are two ways to configure the SDK.

#### Option 1: `Netmera-Config.plist` (recommended)

Add a `Netmera-Config.plist` file to your app target and replace `{API_KEY}` with the SDK API key from **Developer > API > SDK API Key** in the panel. Only `api_key` is required.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>sdk_params</key>
	<dict>
		<key>api_key</key>
		<string>{API_KEY}</string>
		<key>app_group_name</key>
		<string>{AppGroupName}</string>
		<key>base_url</key>
		<string>{BaseURL}</string>
	</dict>
	<key>location_max_active_region</key>
	<string></string>
	<key>in_app_message_settings</key>
	<dict>
		<key>TextColor</key>
		<string>{hex color, e.g. 16777215}</string>
		<key>TitleColor</key>
		<string>{hex color, e.g. 16777215}</string>
		<key>BackgroundColor</key>
		<string>{hex color, e.g. 16777215}</string>
		<key>CancelButtonBackgroundColor</key>
		<string>{hex color, e.g. 16777215}</string>
		<key>TitleFont</key>
		<string>{font family name, e.g. Arial}</string>
		<key>TextFont</key>
		<string>{font family name, e.g. Arial}</string>
		<key>CancelButtonRadius</key>
		<string>{radius in points, e.g. 10}</string>
		<key>ShadowOpacity</key>
		<string>{0 - 1}</string>
		<key>BottomPaddingRatio</key>
		<string>{0.01 - 1}</string>
		<key>CancelButtonImage</key>
		<string>{image name}</string>
	</dict>
	<key>in_app_animation_settings</key>
	<dict>
		<key>popup_animation_type</key>
		<string>slide_from_bottom</string>
		<key>banner_animation_type</key>
		<string>slide_from_bottom</string>
	</dict>
	<key>blacklist_screen_names</key>
	<array/>
</dict>
</plist>
```

| Key | Description |
| --- | --- |
| `api_key` | Your SDK API key. Required. |
| `app_group_name` | App Group shared with your notification extensions. Needed for carousel, slider and media push. |
| `base_url` | Only for on-premises installations. Leave it out otherwise. |
| `location_max_active_region` | Maximum number of geofence regions monitored at once. |
| `in_app_message_settings` | Appearance of in-app messages (banners). |
| `in_app_animation_settings` | How popups and banners slide in and out. See below. |
| `blacklist_screen_names` | Screens to exclude from automatic screen tracking. |

#### In-app animations

`in_app_animation_settings` sets the transition for popups and widgets (`popup_animation_type`) and for banners (`banner_animation_type`) separately. Each accepts:

| Value | Transition |
| --- | --- |
| `slide_from_bottom` | Slides up from the bottom, and back down when dismissed. This is the default. |
| `slide_from_top` | Slides down from the top, and back up when dismissed. |
| `slide_from_right` | Slides in from the right, and back out to the right when dismissed. |
| `slide_from_left` | Slides in from the left, and back out to the left when dismissed. |
| `none` | No animation. |

If the key or a value is missing or not recognized, `slide_from_bottom` is used. Requires 4.23.0 or later.

If you use notification extensions, add `Netmera-Config.plist` to the extension targets as well. To use different files for development and production, see [Configuring Multiple Environments](https://user.netmera.com/netmera-developer-guide/platforms/ios/new-ios-swift/sdk-integration).

Then initialize Netmera in `application(_:didFinishLaunchingWithOptions:)`:

```swift
import NetmeraAnalytic

func application(_ application: UIApplication,
                 didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
    Netmera.initialize()
    Netmera.setLogLevel(.debug) // .debug, .info, .error (default) or .fault
    return true
}
```

#### Option 2: Configure in code

```swift
let params = NetmeraParams(
    apiKey: "API_KEY",
    baseUrl: nil,       // Only for on-premises installations
    appGroupName: nil   // App Group shared with your notification extensions
)
Netmera.initialize(params: params, logLevel: .debug)
```

> The `customEvents` parameter of `NetmeraParams` is deprecated and no longer used. Remove it from existing code.

### 3. Observe the SDK (optional)

Use the init session callback to learn when Netmera has started a session and which segments the user is in. It is called after the first session starts and again whenever a new session starts. Register it before or right after `initialize`.

```swift
Netmera.setInitSessionCallback { result in
    switch result {
    case .success(let info):
        print("Session started. Segments: \(info.segments.map(\.name))")
    case .failure(let error):
        print("Session failed: \(error)")
    }
}
```

The network request callback reports the outcome of each request the SDK sends on its own (events, user updates, push opt-in and so on). It runs on a background queue, so switch to the main queue before touching UI. Pass `nil` to remove it.

```swift
Netmera.setNetworkRequestCallback { result in
    switch result.outcome {
    case .success:
        print("\(result.requestType.name) succeeded")
    case .failure(let failure) where failure.willRetry:
        print("\(result.requestType.name) failed, retrying: \(failure.message)")
    case .failure(let failure):
        print("\(result.requestType.name) failed: \(failure.statusCode ?? 0) \(failure.message)")
    }
}
```

Use `[weak self]` in both closures: the SDK keeps them for the lifetime of the process.

To add custom headers to every request the SDK sends:

```swift
Netmera.setAdditionalRequestHeaders(["X-Custom-Header": "custom-value"])
```

## Push Notifications

Add the `NetmeraNotification` product to your app target, then:

1. Enable **Push Notifications** under **Signing & Capabilities** in Xcode.
2. To receive popups and silent pushes in the background, also enable **Background Modes > Remote notifications**.
3. Ask the user for permission at a suitable moment, after explaining how your app uses notifications. The system prompt appears immediately.

```swift
import NetmeraNotification

Netmera.requestPushNotificationAuthorization(for: [.alert, .badge, .sound]) { granted, error in
    print("Push permission granted: \(granted)")
}
```

To check the current permission without prompting:

```swift
Netmera.checkNotificationPermission { permission in
    switch permission {
    case .granted: break
    case .denied, .blocked: break  // Explain how to turn notifications on in Settings
    case .notDetermined: break     // You can still ask
    }
}
```

> If another provider or your own code requests push permission, make sure Netmera's request method is called too. Otherwise interactive push buttons may not be handled correctly.

### Opting in and out

Netmera can stop sending pushes to the device without changing the system permission:

```swift
Netmera.setReceivingPushNotificationsEnabled(false)
Netmera.isReceivingPushNotificationsEnabled { enabled in
    print("Receiving pushes: \(enabled)")
}
```

### Notification center delegate

Netmera handles the `UIApplicationDelegate` and `UNUserNotificationCenterDelegate` methods for remote notifications, so you don't need to implement them. If you implement them for your own logic, Netmera still receives the notifications.

`Netmera.recentPushObject` returns the most recent Netmera push, which you can read inside those delegate methods.

If you implement `application(_:didReceiveRemoteNotification:fetchCompletionHandler:)` yourself, pass Netmera's notifications to it with the completion handler. Netmera then calls the handler once its background work (such as a configuration update) is done. Don't call the handler yourself after passing it.

```swift
func application(_ application: UIApplication,
                 didReceiveRemoteNotification userInfo: [AnyHashable: Any],
                 fetchCompletionHandler completionHandler: @escaping (UIBackgroundFetchResult) -> Void) {
    guard Netmera.isNetmeraRemoteMessage(payload: userInfo) else {
        // Handle your own notification and call completionHandler yourself.
        completionHandler(.noData)
        return
    }
    Netmera.handleRemoteNotification(userInfo, completion: completionHandler)
}
```

### Push lifecycle callbacks

Implement `NetmeraPushLifecycleDelegate` to be told when a push is received, opened, or acted on. All methods are optional.

```swift
final class PushObserver: NetmeraPushLifecycleDelegate {
    func didRegisterDeviceToken(_ deviceToken: String) { }
    func didReceive(_ push: NetmeraBasePush) { }
    func didOpen(_ push: NetmeraBasePush) { }
    func didTakeAction(_ action: NetmeraBaseAction?, from source: NetmeraActionSource, for push: NetmeraBasePush) {
        // source is .interactiveButton or .carouselItem
    }
}

// Keep a strong reference to the observer
Netmera.setPushLifecycleDelegate(pushObserver)
```

`didClickActionButton(_:for:)` and `didClickCarouselItem(_:for:)` still work but will be removed in a future major release. Use `didTakeAction(_:from:for:)` instead.

### Popups, in-app messages and widgets

When a popup or in-app message arrives while the app is in the foreground, Netmera shows it immediately. If the app is in the background, Netmera shows it when the app comes to the foreground. To hold them back, for example during a video or checkout:

```swift
Netmera.setPopupPresentationEnabled(false)      // Popups and widgets
Netmera.setInAppMessagePresentationEnabled(false) // Banners

Netmera.dismissAllPresentations() // Close anything Netmera is showing now
```

`setEnabledPopupPresentation(_:)`, `setEnabledInAppMessagePresentation(_:)`, `setEnabledReceivingPushNotifications(_:)` and `isEnabledReceivingPushNotifications(completion:)` are deprecated. Use the methods above.

To be told when Netmera shows or dismisses content, implement `NetmeraInAppContentDelegate` and register it with `Netmera.setInAppContentDelegate(_:)`.

To show a widget inside your own UI:

```swift
Netmera.displayContent(forWidgetURL: widgetURL, in: myWebView) {
    // The widget asked to close
}
```

> Popups and in-app messages can't be delivered while the app is killed and Low Power Mode is on, because iOS turns off background app refresh in that mode.

### Taking over presentation

`NetmeraPushDelegate` lets your app decide, push by push, whether it or Netmera handles presenting web views, presenting notifications, and opening URLs. Return `.appHandles` from a decision method to handle it yourself. See [Deep Linking](#deep-linking) for an example.

## Notification Service Extension

The service extension downloads media (images, video, GIFs) and attaches it to the notification.

1. In Xcode, go to **File > New > Target**, choose **Notification Service Extension**, and name it (for example `NotificationServiceExtension`).
2. Add the `NetmeraNotificationServiceExtension` product to the extension target (**General > Frameworks and Libraries**).
3. Add the same App Group to the app and the extension, and set it as `app_group_name` in `Netmera-Config.plist`. Add `Netmera-Config.plist` to the extension target.
4. Replace the contents of `NotificationService.swift` with:

```swift
import UserNotifications
import NetmeraNotificationServiceExtension

class NotificationService: NotificationServiceExtension {
    // No additional code needed
}
```

Attachments larger than 10 MB are skipped. If your media is served over plain HTTP, allow it in the extension's `Info.plist`:

```xml
<key>NSAppTransportSecurity</key>
<dict>
    <key>NSAllowsArbitraryLoads</key>
    <true/>
</dict>
```

### Custom push icon

1. Add the **Communication Notifications** capability to your app target.
2. Add the following to the app's `Info.plist`:

```xml
<key>NSUserActivityTypes</key>
<array>
    <string>INSendMessageIntent</string>
</array>
```

3. Add your icon image to the extension's asset catalog.

Netmera shows the icon when the push payload asks for it.

## Notification Content Extension

The content extension shows carousel and slider pushes.

1. In Xcode, go to **File > New > Target**, choose **Notification Content Extension**, and name it (for example `NotificationContentExtension`).
2. Add the `NetmeraNotificationContentExtension` product to the extension target.
3. Add the App Group and `Netmera-Config.plist` to the extension target, as for the service extension.
4. Replace the contents of `NotificationViewController.swift` with:

```swift
import UserNotifications
import UserNotificationsUI
import NetmeraNotificationContentExtension

class NotificationViewController: NotificationContentExtension {
    // No additional code needed
}
```

The extension handles carousel and slider layouts, the next and dismiss actions, and reports push view events.

## Events

### Automatic events

Netmera tracks these without any code:

- App install (first open) and app opens
- Time spent in the app
- Push receipts (if enabled in the panel) and push opens
- Geofence enter and exit, if geofences are set up
- Actions in Netmera web views
- Log events for SDK errors

With `NetmeraAnalyticAutotracking`, screen views and UI actions are tracked too. To give a screen a custom name, conform its view controller to `NetmeraScreenTrackable`:

```swift
import NetmeraAnalyticAutotracking

final class ProductViewController: UIViewController, NetmeraScreenTrackable {
    var netmeraScreenName: String { "Product Detail" }
}
```

To exclude screens, list them under `blacklist_screen_names` in `Netmera-Config.plist`.

### Built-in events

Create an event and send it:

```swift
let event = NetmeraLoginEvent(userId: "user123")
Netmera.send(event)
```

| Category | Events |
| --- | --- |
| Common | `NetmeraScreenViewEvent`, `NetmeraLoginEvent`, `NetmeraRegisterEvent`, `NetmeraSearchEvent`, `NetmeraShareEvent`, `NetmeraBannerClickEvent`, `NetmeraCategoryViewEvent`, `NetmeraBatteryLevelEvent`, `NetmeraLinkClickEvent` |
| Commerce | `NetmeraProductViewEvent`, `NetmeraProductRateEvent`, `NetmeraProductCommentEvent`, `NetmeraCartViewEvent`, `NetmeraCartAddProductEvent`, `NetmeraCartRemoveProductEvent`, `NetmeraWishListEvent`, `NetmeraPurchaseEvent`, `NetmeraOrderCancelEvent`, `NetmeraInAppPurchaseEvent` |
| Media | `NetmeraContentViewEvent`, `NetmeraContentRateEvent`, `NetmeraContentCommentEvent` |

Product and content events take a `NetmeraProduct` or `NetmeraContent`:

```swift
let product = NetmeraProduct(productId: "SKU-1", productName: "Sneakers", price: 89.90)
Netmera.send(NetmeraCartAddProductEvent(product: product, count: 1, basketTotal: 89.90))

let purchase = NetmeraPurchaseEvent(
    subTotal: 89.90,
    grandTotal: 94.90,
    lineItems: [NetmeraLineItem(productId: "SKU-1", productName: "Sneakers", price: 89.90, count: 1)],
    paymentMethod: "card",
    shippingCost: 5.00
)
purchase.revenue = 94.90
Netmera.send(purchase)
```

Set `revenue` on an event to report revenue. It appears in push reports when the user opens the app from a push and makes the purchase in that session.

### Custom events

1. Define the event in the panel under **Developers > Events**.
2. Add the generated source file to your project. It subclasses `NetmeraEvent` or a built-in event.
3. Create and send it like a built-in event. Leaving out a mandatory parameter makes the server reject the event.

### Generic events

If the generic event feature is enabled for your account, you can send an event by key without generated code. If the event doesn't exist it is created; if your custom event limit is reached it is rejected.

```swift
Netmera.send(eventWithKey: "video_watched", attributes: [
    "video_id": "abc123",
    "duration": 42
])
```

## User Management

### Identify the user

Call `identifyUser(user:completion:)` after login, or whenever the user's identity changes. Every user needs a unique `userId`.

```swift
let user = NetmeraUserIdentify()
user.userId = "user123"
user.email = "john.doe@example.com"
user.msisdn = "+905551234567"
user.whatsAppNumber = "+905551234567"

Netmera.identifyUser(user: user) { result in
    if case .success(let info) = result {
        print("User segments: \(info.segments.map(\.name))")
    }
}
```

Setting a field to `nil` clears it on the user's profile. A field you never set is left unchanged. The `userId` can't be removed once set.

`identifyUser(_:completion:)` (without the `user:` label) and `updateUser(user:)` are deprecated.

### Update the profile

Each `NetmeraUserProfile` attribute supports `set(_:)` and `unset()`. Array attributes also support `add(_:)` and `remove(_:)`. Send one update at a time.

```swift
let profile = NetmeraUserProfile()
profile.name.set("John")
profile.surname.set("Doe")
profile.dateOfBirth.set(birthDate)
profile.gender.set(.male)
profile.externalSegments.add(["premium", "beta"])
profile.externalSegments.remove(["trial"])
profile.city.unset()

Netmera.updateUserProfile(userProfile: profile) { success in
    print("Profile updated: \(success)")
}
```

Available attributes: `name`, `surname`, `externalSegments`, `gender`, `dateOfBirth`, `maritalStatus`, `numberOfChildren`, `country`, `state`, `city`, `district`, `occupation`, `industry`, `favoriteTeam`, `language`.

### Custom attributes

Define custom attributes in the panel under **Developers > Profile Attributes**, then add the generated `NetmeraUserProfile` subclass to your project and use it the same way. Mark attributes that hold personal data as **Private Information** in the panel.

### Current user

```swift
let externalId = Netmera.getCurrentExternalId()
```

## Communication Preferences

### Email, SMS and WhatsApp permissions

```swift
Netmera.setEmailPermission(isAllowed: true)
Netmera.setSmsPermission(isAllowed: true)
Netmera.setWhatsAppPermission(isAllowed: true)

Netmera.getEmailPermission { result in
    switch result {
    case .success(let isAllowed): print("Email allowed: \(isAllowed)")
    case .failure(let error): print("Error: \(error)")
    }
}
// getSmsPermission and getWhatsAppPermission work the same way.
```

### Category preferences

Users can opt in or out of message categories, either across all channels or per channel (`.mobile`, `.sms`, `.email`, `.whatsApp`, `.inApp`, `.web`). Requires `NetmeraNotification`.

```swift
import NetmeraNotification

// All categories, or filter by category IDs and/or channels
Netmera.getUserCategoryPreferenceList(categoryIds: [123], channels: [.mobile, .email]) { result in
    switch result {
    case .success(let preferences):
        for preference in preferences {
            print(preference.categoryName ?? "", preference.categoryEnabled ?? false)
            for channel in preference.channelPreferences ?? [] {
                print("  \(channel.channel?.description ?? ""): \(channel.isEnabled ?? false)")
            }
        }
    case .failure(let error):
        print("Error: \(error)")
    }
}

// Leave out channel to update the whole category
Netmera.setUserCategoryPreference(categoryId: 123, categoryEnabled: false, channel: .email) { result in
    print(result)
}
```

## Deep Linking

### Custom URL scheme

1. In your target's **Info > URL Types**, add a URL type with your scheme (for example `myapp`).
2. Handle the URL in your app delegate:

```swift
func application(_ app: UIApplication, open url: URL,
                 options: [UIApplication.OpenURLOptionsKey: Any] = [:]) -> Bool {
    // Route to the right screen
    return true
}
```

You can then use links such as `myapp://product/123` as push action or button URLs.

### Universal links and other URLs from pushes

To handle URLs from push actions yourself (for example universal links like `https://example.com/product/123`), set a push delegate and decide per URL:

```swift
// In didFinishLaunchingWithOptions
Netmera.setPushDelegate(self)
```

```swift
extension AppDelegate: NetmeraPushDelegate {
    func urlOpeningDecision(for url: URL, push: NetmeraBasePush) -> PushDelegateDecision {
        url.host == "example.com" ? .appHandles : .sdkHandles
    }

    func openURL(_ url: URL, for push: NetmeraBasePush) {
        // Route to the right screen
    }
}
```

`openURL(_:for:)` is called only for URLs where you returned `.appHandles`. The older `shouldHandleOpenURL(_:for:)` and `handleOpenURL(_:for:)` pair still works, but prefer the methods above. A push's deep link is also available as `push.deeplinkURL`.

## Inbox

Add the `NetmeraNotificationInbox` product to your app target. The inbox gives you the push notifications previously sent to the device, for example to show them in an in-app inbox.

### Fetch

```swift
import NetmeraNotification
import NetmeraNotificationInbox

var inboxManager: NetmeraInboxManager?

let filter = NetmeraInboxFilter(
    status: .unread,                     // .read, .unread, .deleted, or .all
    pageSize: 20,
    shouldIncludeExpiredObjects: false,
    categories: ["campaigns"]            // Optional
)
inboxManager = Netmera.inboxManager(with: filter)

inboxManager?.inbox { result in
    switch result {
    case .success:
        let pushes = self.inboxManager?.objects ?? []
        // Show pushes. Each has alert?.title, alert?.body, alert?.subtitle and status.
    case .failure(let error):
        print("Inbox error: \(error)")
    }
}
```

### Load more pages

`objects` holds everything fetched so far, so you can use it directly as your table or collection view data source.

```swift
inboxManager?.nextPage { result in
    // On success, objects now also contains the next page.
    // Fails with .hasNoNextItems when there are no more pages.
}
```

### Change status

Messages can be read, unread or deleted, and moved between these states.

```swift
inboxManager?.updateStatus(.read, for: [push]) { result in }
inboxManager?.updateStatusForAllPushObjects(.deleted) { result in }
inboxManager?.updateStatus(.read, for: ["campaigns"]) { result in } // By category
```

### Counts

```swift
// From the fetched data
let unread = inboxManager?.count(for: .unread)

// From the server, without fetching the messages
Netmera.fetchInboxCount(with: NetmeraInboxCountFilter(status: .all)) { result in
    if case .success(let response) = result {
        print("Unread: \(response.count(for: .unread))")
    }
}
```

### By category

To list categories with their message counts and latest message, use the category manager:

```swift
let categoryManager = Netmera.inboxCategoryManager(with: NetmeraInboxCategoryFilter(pageSize: 20))
categoryManager?.inboxCategory { result in
    for category in categoryManager?.categories ?? [] {
        print(category.categoryName ?? "", category.count(for: .unread))
    }
}
```

## Geofence & Location

Netmera doesn't collect location by default. To use geofence messages or location-based targeting:

1. Add the `NetmeraLocation` product (and `NetmeraGeofence` for geofences) to your app target.
2. In the panel, turn on **Developers > App Info > App Config > Location History Enabled**.
3. Add usage descriptions to your app's `Info.plist`:
   - For geofences (region monitoring): `NSLocationAlwaysAndWhenInUseUsageDescription` and `NSLocationWhenInUseUsageDescription`.
   - If you only need the latest location, which is sent once per session: `NSLocationWhenInUseUsageDescription`.
4. Request permission at a suitable moment:

```swift
import NetmeraLocation

if Netmera.shouldRequestLocationAuthorization() {
    Netmera.requestLocationAuthorization()
}
```

To limit how many geofence regions are monitored at once (default 20; values below 0 or above 20 fall back to 20):

```swift
import NetmeraGeofence

Netmera.setNetmeraMaxActiveRegions(count: 15)
```

## Advertising ID

Add the `NetmeraAdvertisingId` product to your app target and add `NSUserTrackingUsageDescription` to your app's `Info.plist`.

```swift
import NetmeraAdvertisingId

// Shows the App Tracking Transparency prompt
Netmera.requestAdvertisingAuthorization()

// Let the user turn tracking on or off inside your app
Netmera.setAuthorizedAdvertisingIdentifier(authorized: true)

Netmera.isAuthorizedAdvertisingIdentifier { authorized in
    print("Tracking authorized: \(authorized)")
}
```

The advertising ID and permission status are shown in the panel under **Settings > User**, and you can target campaigns by them.

## Live Activities

Add the `NetmeraLiveActivity` product to your app target. Live Activities require a `.p8` APNs key.

1. Add `NSSupportsLiveActivities` (and, if you send frequent updates, `NSSupportsLiveActivitiesFrequentUpdates`) to your app's `Info.plist`.
2. Define your attributes, conforming to both `ActivityAttributes` and `NetmeraLiveActivityAttributes`. Add the file to both the app and the widget extension targets.

```swift
import ActivityKit
import NetmeraLiveActivity

struct MatchScoreAttributes: ActivityAttributes, NetmeraLiveActivityAttributes {
    var netmeraGroupId: String?
    var homeTeamName: String
    var awayTeamName: String

    struct ContentState: Codable, Hashable {
        var homeScore: Int
        var awayScore: Int
    }
}
```

3. Register the type at launch so Netmera can start activities remotely (iOS 17.2+), and resume tracking running activities (iOS 16.1+):

```swift
import NetmeraAnalytic
import NetmeraLiveActivity

if #available(iOS 17.2, *) {
    Netmera.register(forType: Activity<MatchScoreAttributes>.self, name: "MatchScoreAttributes")
}
if #available(iOS 16.1, *) {
    Netmera.resumeObservingActivities(ofType: Activity<MatchScoreAttributes>.self)
}
```

4. If you start an activity locally, request it with `pushType: .token` and hand it to Netmera so it can be updated by push:

```swift
if #available(iOS 16.2, *) {
    let attributes = MatchScoreAttributes(netmeraGroupId: "match-42", homeTeamName: "Home", awayTeamName: "Away")
    let content = ActivityContent(state: .init(homeScore: 0, awayScore: 0), staleDate: nil)
    if let activity = try? Activity.request(attributes: attributes, content: content, pushType: .token) {
        Netmera.observeActivity(activity)
    }
}
```

To stop remote starts for a type, call `Netmera.unregister(name:)` with the same name you registered. Activities are updated and ended through the Netmera REST API; see [Live Activities](https://user.netmera.com/netmera-developer-guide/platforms/ios/new-ios-swift/live-activities).

## Remote Config

Remote Config lets you change values in your app from the panel without releasing an update. Requires 4.31.0 or later.

```swift
let config = Netmera.getRemoteConfig() // Cached config, or nil before the first fetch

let title = config?.stringProperty(key: "home_title") ?? "Welcome"
let maxItems = config?.intProperty(key: "max_items") ?? 10
let showBanner = config?.boolProperty(key: "show_banner") ?? false
```

Typed getters (`stringProperty`, `intProperty`, `doubleProperty`, `boolProperty`, `dictionaryProperty`, `arrayProperty`) return `nil` if the key is missing or the value has a different type, so always provide a default. You can also decode a value into your own type:

```swift
struct Paywall: Decodable {
    let title: String
    let price: Double
}

let paywall = try? config?.decodedProperty(key: "paywall", asType: Paywall.self)
```

To pass the whole config to a web view or a cross-platform layer, use `config.jsonString` or `config.dictionaryRepresentation`.

To react when a new version arrives (the listener runs on the main queue; register it after `initialize`, and again after re-initializing):

```swift
Netmera.setRemoteConfigUpdateListener { config in
    // Re-read the values you use
}
```

To fetch on demand:

```swift
Netmera.fetchRemoteConfig { result in
    switch result {
    case .success(let config): print("Version \(config.version)")
    case .failure(let error): print("Fetch failed: \(error)")
    }
}
```

Config updates arrive as silent pushes. If you handle silent pushes in `didReceive(_:)` of `NetmeraPushLifecycleDelegate`, skip these:

```swift
func didReceive(_ push: NetmeraBasePush) {
    if let silent = push as? NetmeraSilentPush, silent.kind == .remoteConfig { return }
    // Your handling
}
```

## Coupons

```swift
Netmera.fetchCoupons(using: NetmeraCouponFilter(page: 0, max: 20)) { result in
    switch result {
    case .success(let coupons):
        coupons.forEach { print($0.name, $0.code, $0.expireDate as Any) }
    case .failure(let error):
        print("Error: \(error)")
    }
}
```

## Data Transfer & SDK Lifecycle

### Data transfer

Pause or resume sending events and user updates, for example until the user gives consent:

```swift
Netmera.setDataTransferEnabled(false)
let isEnabled = Netmera.isDataTransferEnabled()
```

### Holding operations

Advanced: these methods change when the SDK runs at all. Contact Netmera support if you think you need them.

```swift
Netmera.initializeWithHoldingOperations() // Initialize, but don't start until startOperation()
Netmera.startOperation()                  // Start, or resume after holdOperation()
Netmera.holdOperation()                   // Pause; pending requests finish first
Netmera.kill()                            // Shut Netmera down completely
let running = Netmera.isOperating
```

Callback-based APIs return a `.notOperating` error while the SDK isn't running.

## SSL Pinning

Use one of these methods, not both. Update the certificate or hash whenever the server certificate changes.

**Certificate file (iOS 12+):** Add your server's public certificate in DER format as `netmera.com.cer` to your app target. Netmera detects it automatically; if the file isn't there, requests are sent without pinning. On-premises customers keep the same file name and use their own domain's certificate.

**Info.plist (iOS 14+):** Pin the public key hash of `sdkapi.netmera.com` (or your own domain) using `NSAppTransportSecurity > NSPinnedDomains`. See [SSL Pinning](https://user.netmera.com/netmera-developer-guide/platforms/ios/new-ios-swift/ssl-pinning) for how to generate the hash.

## License

This software is licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).

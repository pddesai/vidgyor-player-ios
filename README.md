# 🎬 VidgyorPlayer SDK Integration Guide
Integrate the VidgyorPlayer SDK to enable both VOD (Video-On-Demand) and Live TV playback with ad support and analytics callbacks.

Supported platforms: **tvOS 15+** and **iOS 16+**

## Vidgyor SDK - Installation Guide

### Installation via Swift Package Manager (SPM)

The **Vidgyor SDK** can be easily integrated using Swift Package Manager.

#### Step 1: Add Vidgyor SDK

1. Open your Xcode project.
2. Navigate to **File → Add Packages...**
3. In the search bar, enter the SDK's repository URL:
```
   https://github.com/pddesai/vidgyor-player-ios.git
```
4. Select the latest version of the package and click **Add Package**.
5. Import the SDK in your Swift files where needed:
```swift
   import Vidgyor
```

> **Moving from the previous repository?** Versions up to 1.6.x were distributed from a
> different, private repository. Remove that package from your project, then add this one —
> the product and the module are unchanged (`import Vidgyor`), so no code changes are needed.

#### Step 2: Add Google IMA SDK (Required Dependency)

Vidgyor SDK depends on the **Google IMA SDK** for ad playback functionality. You must add it separately via SPM. Add the version matching your target platform.

**For tvOS targets:**
1. In Xcode, navigate to **File → Add Packages...**
2. Enter the Google IMA SDK URL for tvOS:
```
   https://github.com/googleads/swift-package-manager-google-interactive-media-ads-tvos
```
3. Select the latest version of the package and click **Add Package**.

**For iOS targets:**
1. In Xcode, navigate to **File → Add Packages...**
2. Enter the Google IMA SDK URL for iOS:
```
   https://github.com/googleads/swift-package-manager-google-interactive-media-ads-ios
```
3. Select the latest version of the package and click **Add Package**.

If your project targets **both tvOS and iOS**, add both packages.

#### Important Notes

- **Google IMA SDK is required** for Vidgyor SDK to function properly. The SDK will not work without it.
- Make sure the correct IMA package(s) for your platform are successfully added before using Vidgyor SDK.
- Recommended Google IMA SDK versions: **iOS 3.33.0**, **tvOS 4.17.0** (the versions this SDK release is built and tested with).

#### Verification

After installation, verify both packages are added:
1. In Xcode, select your project in the navigator.
2. Go to your app target → **General** tab.
3. Scroll to **Frameworks, Libraries, and Embedded Content**.
4. Confirm both **Vidgyor** and **GoogleInteractiveMediaAds** are listed.

#### Optional: Google Cast (Chromecast, iOS)

Only for Chromecast: add Google's package `https://github.com/googlecast/google-cast-ios-sdk`, product **`GoogleCastDynamic`**, to your iOS app target. See section 15 for the whole setup. Without it the SDK works as before.

---

### Installation via CocoaPods

The SDK is also available as the binary pod **`Vidgyor-Player`**, installed straight from this repository. **Google IMA is resolved automatically** — you do not add it yourself.

> **⚠️ CocoaPods trunk: 1.8.3 was the last version there.** CocoaPods' central repository (the
> trunk) has been read-only since **2 December 2026** and accepts no new versions
> ([announcement](https://blog.cocoapods.org/CocoaPods-Specs-Repo/)). **1.8.3, on the trunk since
> 20 November 2026, was the last version published there**, so `pod 'Vidgyor-Player', '~> 1.8'`
> from the trunk gets no updates after it, and the trunk pod is marked deprecated. Every release,
> including 1.8.4 and all later ones, is published in this repository: install with Swift Package
> Manager (recommended), or point your `Podfile` at this repository and a release tag, as below
> (each release's tag is listed under **Releases**).
>
> 1.8.4 starts the first player faster (section 16), plays a slow pre-roll instead of dropping it
> (section 17), lets swipes on the Apple TV remote move the player's controls (section 4) and lets
> iPhone and iPad apps cast to a receiver of their own (section 15). See
> [Updating from 1.8.3](#updating-from-183).
> Updating from 1.8.1 or earlier? 1.8.2 changed some defaults and the meaning of `false` on the ad
> switches: read its [CHANGELOG](CHANGELOG.md) entry first, or pin `pod 'Vidgyor-Player', '1.8.1'`
> to stay on 1.8.1 for now.

#### Step 1: Add the pod

Add the SDK to your `Podfile`:

```ruby
platform :ios, '16.0'      # or: platform :tvos, '15.0'
use_frameworks!

target 'YourApp' do
  pod 'Vidgyor-Player', :git => 'https://github.com/pddesai/vidgyor-player-ios.git', :tag => 'v1.8.4'
end
```

If your project has **both iOS and tvOS targets**, declare the platform per target:

```ruby
use_frameworks!

target 'YourApp-iOS' do
  platform :ios, '16.0'
  pod 'Vidgyor-Player', :git => 'https://github.com/pddesai/vidgyor-player-ios.git', :tag => 'v1.8.4'
end

target 'YourApp-tvOS' do
  platform :tvos, '15.0'
  pod 'Vidgyor-Player', :git => 'https://github.com/pddesai/vidgyor-player-ios.git', :tag => 'v1.8.4'
end
```

Then install:

```bash
pod install
```

From now on, open the generated **`.xcworkspace`**, not the `.xcodeproj`. To upgrade later, change the `:tag` to the new release and run `pod install` again.

#### Step 2: Import the SDK

```swift
import Vidgyor
```

> **The pod is `Vidgyor-Player`, but the module is `Vidgyor`.** You install `pod 'Vidgyor-Player'` and import `Vidgyor` — the framework inside the pod keeps its original name. This is normal for CocoaPods; the pod `GoogleAds-IMA-iOS-SDK` likewise vends the module `GoogleInteractiveMediaAds`. `import Vidgyor-Player` is not valid Swift and will not compile.

#### Important Notes

- **Chromecast (iOS): add Google Cast with Swift Package Manager** (`GoogleCastDynamic`), in the same project (section 15): the setup the SDK is tested with, rather than Google's pod `google-cast-sdk`.
- **`use_frameworks!` is required.** Vidgyor ships as a dynamic framework, so a static-linkage Podfile (`use_frameworks! :linkage => :static`) is not supported.
- **Do not add Google IMA manually.** The pod declares it per platform — `GoogleAds-IMA-iOS-SDK` on iOS, `GoogleAds-IMA-tvOS-SDK` on tvOS. Adding it again produces a `Multiple commands produce .../GoogleInteractiveMediaAds.framework` build error. If you are migrating from SPM, remove the Google IMA package from your project first.
- **Set `ENABLE_USER_SCRIPT_SANDBOXING = NO`** on your app target. Xcode enables it by default for new projects, and it makes CocoaPods' "[CP] Embed Pods Frameworks" phase fail with `Sandbox: rsync(...) deny(1) file-write-create`. This affects every CocoaPods project that embeds frameworks, not just Vidgyor. You can also set it from the Podfile:

  ```ruby
  post_install do |installer|
    installer.generated_projects.each do |project|
      project.targets.each do |target|
        target.build_configurations.each do |config|
          config.build_settings['ENABLE_USER_SCRIPT_SANDBOXING'] = 'NO'
        end
      end
    end
  end
  ```
- Minimum deployment targets: **iOS 16.0**, **tvOS 15.0**. `pod install` fails if your target is lower.

#### Verification

1. The `pod install` summary should list **Vidgyor-Player** and the matching **GoogleAds-IMA-…-SDK** for your platform.
2. In Xcode, app target → **General** → **Frameworks, Libraries, and Embedded Content** shows `Pods_YourApp.framework`.
3. At runtime, `print(VidgyorPlayer.sdkVersion)` prints the installed version.


### Updating from 1.8.3

Most apps need no change: build with 1.8.4 and run.

- **Casting:** apps that cast need no change. With no receiver app ID, casts still go to Google's
  Default Media Receiver. Your own receiver is optional (section 15).
- **A `switch` over `CastReceiverType`** that lists every case needs `.tvApp` or a `default`. This is
  the only change that can stop an app from compiling.
- **Launch work (new):** after your app's own launch code, the SDK now prepares the system video
  player, refreshes the saved channel configurations and, only if a player asked for a pre-roll in the
  last 7 days, starts Google IMA. It does this by itself. `VidgyorPlayer.launchPrewarm = []` in
  `application(_:didFinishLaunchingWithOptions:)` turns it off, `[.player, .channelConfig]` leaves
  Google out, and `VidgyorPlayer.startsFromSavedConfig = false` makes every player wait for its
  download. See section 16.
- **Account ID and channel ID** must not be empty (section 2, step 3).
- **tvOS remote:** a swipe on the touch surface now moves the player's controls like an arrow press, and
  `didRequestFocusMove` comes only for Up before the first control or Down past the last (section 4).
- **Ads:** a slow pre-roll now gets up to about 6 s for the ad server's answer and 10 s for its first
  frame, and the last ad frame stays on screen between ads and content instead of black (section 17).


## 🧩 Table of Contents

* Global Player Instance
* VOD Player Integration
    * Create VOD Items
    * Create VOD Configuration
    * Initialize Player
    * Add Player View & Attach
    * Implement Delegate
* Live Player Integration
    * Create Live Configuration
    * Initialize Player
    * Add Player View & Attach
    * Implement Delegate
* Focus Management (tvOS)
    * Overview
    * Transferring Focus to Client App
    * Restoring Focus to Player
    * Use Cases & Examples
* Gesture-based Input (iOS)
    * Overview
    * Handling Focus Move Callbacks
* Player Lifecycle
* Best Practices
* Complete Examples
* Player Customization (SpPlayerConfig)
* Repeat and Replay (VOD)
* Error Screen
* Diagnostic Logging
* Full-Screen Playback (iOS)
* Protected Streams (FairPlay DRM)
* Chromecast (iPhone and iPad)
* Faster First Start
* Pre-roll Timing and Ad Transitions


## 1. Global Player Instance

Declare the VidgyorPlayer instance at the view-controller level.
Using an optional is recommended for safety and cleanup.
```swift
private var vidgyorPlayer: VidgyorPlayer?
```

## 2. VOD Player Integration
### Step 1: Create VOD Items
Each video is represented by a VODItem.
```swift
let vodItem = VODItem(
    videoUrl: "https://example.com/video1.mp4",
    thumbnailUrl: "https://example.com/thumb1.jpg",
    title: "Episode 1",
    videoId: "VODItem-1"
)

let vodItems = [vodItem]
```


**VODItem Properties**

| Property      | Type     | Required | Description                          |
|----------------|----------|-----------|--------------------------------------|
| `url`          | `String` | ✅        | The video URL.                       |
| `thumbnailUrl` | `String?`| ❌        | Thumbnail image URL.                 |
| `title`        | `String?`| ❌        | Video title.                         |
| `videoId`      | `String?`| ❌        | Unique identifier for analytics.     |
| `drmConfig`    | `DRMConfig?` | ❌    | FairPlay settings for a protected video. `nil` uses the channel's `vod_drm` configuration, if any. See [Protected Streams](#14-protected-streams-fairplay-drm). |


### Step 2: Create VOD Configuration
Define how your VOD playlist and ads behave.

```swift
let vodConfig = PlayerConfig.VODConfig(
    vodList: vodItems,
    vodPrerollAdTag: "https://adserver.com/vast/preroll.xml",
    delegate: self // must conform to VidgyorVODPlayerDelegate
)
```


**VODConfig Properties**
| Property                  | Type          | Required | Description                              |
|----------------------------|---------------|----------|------------------------------------------|
| `vodList`                 | `[VODItem]`   | ✅       | Array of VOD items.                       |
| `vodPrerollAdTag`         | `String?`     | ❌       | URL of preroll VAST ad tag.               |
| `disableVodPrerollAdTags` | `Bool?`       | ❌       | Your app's pre-roll switch. `true` turns the pre-roll off; `false` turns it on even when the channel's configuration turns it off; `nil` (the default) lets the channel's configuration decide. With no setting in either place, the pre-roll plays whenever there is a tag. Before 1.8.2 this was a `Bool`, and `false` left the decision to the channel. |
| `delegate` | `VidgyorVODPlayerDelegate` | ✅ | Delegate for player callbacks. |

### Step 3: Initialize VidgyorPlayer Instance
```swift
vidgyorPlayer = VidgyorPlayer(
    accountId: "ACCOUNT_ID",
    channelId: "CHANNEL_ID",
    config: .vod(vodConfig)
)
```

| Parameter   | Type          | Description                               |
|------------|---------------|-------------------------------------------|
| `accountId` | `String`      | Your Vidgyor account ID. **Required:** the player downloads its channel configuration with it. |
| `channelId` | `String`      | The channel to play, as your account's configuration lists it. **Required.** |
| `config`    | `PlayerConfig`| Player configuration (`.vod` or `.live`).|

Spaces and line breaks around either ID are ignored. A player created with an empty ID, or one of only spaces, never starts and sends no request: once attached, it shows the "Account ID missing", "Channel ID missing" or "Account ID and channel ID missing" card (unless `ErrorConfig.enabled` is `false`) and calls `didFailToLoadConfiguration(error:)` with the card's message. **Retry** shows the card again, because the IDs are fixed when the player is created: create a new player with the right ones. The types are unchanged (`String`).

> **Optional — customize the player.** The initializer also accepts a `playerConfig: SpPlayerConfig`, letting you tune video behavior (`VideoConfig`), on-screen controls (`OverlayConfig`), a channel logo (`LogoConfig`), the error screen (`ErrorConfig`) and analytics (`AnalyticsConfig`). Every option is listed in [Player Customization](#9-player-customization-spplayerconfig).
> ```swift
> var overlay = OverlayConfig()
> overlay.speedControl = true
> overlay.seekForwardIncrement = 15
>
> vidgyorPlayer = VidgyorPlayer(
>     accountId: "ACCOUNT_ID",
>     channelId: "CHANNEL_ID",
>     config: .vod(vodConfig),
>     playerConfig: SpPlayerConfig(overlayConfig: overlay)
> )
> ```

### Step 4: Add a Player View and Attach

Create an `SpPlayerView`, add it to your view hierarchy and give it a size (Auto Layout or a frame), then attach the player with `attach(to:)`. This is the **preferred integration API**: your app owns the view and its layout, and the SDK drives playback and overlays inside it — so the player can be full-screen, a 16:9 card, split-view, or any size you choose.

```swift
private let playerView = SpPlayerView()

override func viewDidLoad() {
    super.viewDidLoad()

    // 1. Add the player view to your layout and give it a determinate size.
    playerView.translatesAutoresizingMaskIntoConstraints = false
    view.addSubview(playerView)
    NSLayoutConstraint.activate([
        playerView.topAnchor.constraint(equalTo: view.safeAreaLayoutGuide.topAnchor),
        playerView.leadingAnchor.constraint(equalTo: view.leadingAnchor),
        playerView.trailingAnchor.constraint(equalTo: view.trailingAnchor),
        playerView.heightAnchor.constraint(equalTo: playerView.widthAnchor, multiplier: 9.0 / 16.0)
    ])

    // 2. Attach the player to the view you just added.
    vidgyorPlayer?.attach(to: playerView)
}
```

* The `SpPlayerView` **must already be in a view-controller hierarchy** when you call `attach(to:)` — the SDK finds the owning view controller from the responder chain.
* Attaching automatically starts playback for VOD content.
* With `attach(to:)` the SDK shows **no dismiss button** — your app owns the layout, so add your own close
  control and call `vidgyorPlayer?.dismiss()` from it.

> **Migrating from `embed(in:)`?** `embed(in:)` and `embed(into:in:)` are **deprecated**: they still work, with a compiler warning, and will be removed in a future release. They create an `SpPlayerView` for you, and on iOS `embed(in:)` also shows the SDK's own dismiss button in the top-left corner. Move to `attach(to:)`.

### Step 5: Conform to VidgyorVODPlayerDelegate

Implement delegate methods to handle player events, errors, and analytics.
```swift
extension MyViewController: VidgyorVODPlayerDelegate {

    // MARK: - Required

    // Triggered when SDK fails to initialize
    func didFailToLoadConfiguration(error: String) {
        presentAlert(title: "Error", message: error)
    }

    // Called at the end of the VOD list when `VideoConfig.repeatMode` is `.off`. The SDK
    // is showing its Replay screen at this point; dismissing here closes the player
    // instead. With the default, `.one`, the video loops and this is never called.
    func didFinishPlayingAllVideos() {
        vidgyorPlayer?.dismiss()
    }


    // MARK: - Optional Callbacks (both platforms)

    // Called when the viewer swipes up or down (iOS), or, on tvOS, moves Up before the player's first control or Down past its last one
    // direction is .up or .down
    func didRequestFocusMove(_ direction: PlayerFocusDirection) {}

    // Current playback position in seconds
    func onCurrentPlaybackTime(seconds: Int) {}

    // Current playback position in milliseconds
    func onTimeUpdate(currentPosition: Int64) {}

    // Renders the total video duration in milliseconds
    func onDuration(duration: Int64) {}

    // Called when video playback completes
    func onVideoComplete() {}

    // Called when player errors occur
    func onPlayerError(error: String) {}

    // The same failure as a typed error: category (.drm, .network, .source, .unknown), code and message
    func onPlaybackError(_ error: VidgyorPlaybackError) {}

    // Called when content starts playing
    func notifyPlay() {}

    // Called when content is paused
    func notifyPause() {}

    // Called when video buffering starts; value is current system time
    func notifyBufferStart(value: Int64) {}

    // Called when user initiates seeking; value is current system time
    func notifySeekStart(value: Int64) {}

    // Called when the content video starts
    func contentStart() {}

    // Called when video is watched 25%, 50%, 75%, 90%; value is percent number
    func videoWatchPercent(value: Int) {}

    // Called when an ad starts playing
    func isAdStart(value: Bool) {}

    // Called when an ad finishes playing
    func isAdEnd(value: Bool) {}

    // Called when the user skips an ad
    func isAdSkip(value: Bool) {}

    // Called when there is an error during ad playback
    func adError() {}


    // MARK: - Optional Callbacks (tvOS only)

    // Called when player controls are shown (transport bar visible)
    func showOverlay(isVisible: Bool) {}

    // Called when player controls are hidden (transport bar hidden)
    func hideOverlay(isVisible: Bool) {}
}
```

#### Required Delegates
| Method               | Description         |
|-------------------------|--------------|
| `didFailToLoadConfiguration(error:)` | Triggered when SDK fails to initialize. |
| `didFinishPlayingAllVideos()` | Called at the end of the VOD list when `VideoConfig.repeatMode` is `.off`. The SDK shows a Replay screen at the same time; call `vidgyorPlayer?.dismiss()` here if you'd rather close the player. Never called with `.one` (the default) or `.all`; see [Repeat and Replay](#10-repeat-and-replay-vod). |


## 3. Live Player Integration
The setup for Live content is similar but uses LiveConfig.

### Step 1: Create Live Configuration
```swift
let liveConfig = PlayerConfig.LiveConfig(
    title: "Sports Channel",
    livetvUrl: "https://example.com/live/stream.m3u8",
    prerollAdTag: "https://adserver.com/vast/livepreroll.xml",
    midrollAdTags: ["https://adserver.com/vast/midroll1.xml"],
    delegate: self
)
```

#### LiveConfig Properties
| Property               | Type         | Required | Description                                      |
|-------------------------|--------------|-----------|--------------------------------------------------|
| `title`                 | `String?`    | ❌        | Title shown at the top of the controls; `nil` uses the channel name. (Was `channelName`.) |
| `livetvUrl`             | `String?`    | ❌        | Custom live stream URL (optional).               |
| `drmConfig`             | `DRMConfig?` | ❌        | FairPlay settings for a protected stream. `nil` uses the channel's `live_drm` configuration, if any. See [Protected Streams](#14-protected-streams-fairplay-drm). |
| `prerollAdTag`          | `String?`    | ❌        | Override preroll ad tag URL.                     |
| `disablePrerollAdTags`  | `Bool?`      | ❌        | Your app's live pre-roll switch: `true` turns pre-rolls off, `false` turns them on, `nil` (the default) lets the channel's configuration decide. See below. |
| `disableMidrollAdTags`  | `Bool?`      | ❌        | Your app's live mid-roll switch: `true` turns mid-rolls off, `false` turns them on, `nil` (the default) lets the channel's configuration decide. See below. |
| `midrollAdTags`         | `[String]`   | ❌        | Array of midroll ad tag URLs.                    |
| `delegate` | `VidgyorLivePlayerDelegate` | ✅ | Delegate for playback and analytics events.

> **How live ads are switched on and off.** As in the Android SDK, your app's setting wins, and the channel's configuration decides when your app doesn't set one: `true` turns the ads off, `false` turns them on, and `nil` (the default) leaves it to the channel. With no setting in either place, live ads stay off. Ads also need a tag, from your app (`prerollAdTag`, `midrollAdTags`) or from the channel. If live ads don't appear, leave both switches out and ask Vidgyor support to check the channel's configuration.
>
> **Changed in 1.8.2:** these switches were `Bool`, defaulting to `false`, and `false` left the decision to the channel. An explicit `false` now forces the ads on even when the channel turns them off, so remove the argument unless that is what you want.

**Mid-roll breaks.** When a break starts (from the channel's ad-break signal, or from SCTE-35 `#EXT-X-CUE-OUT` / `#EXT-X-CUE-IN` tags in the stream), live keeps playing while the first ad loads in the background, and the picture switches at the ad's first frame; no loading screen is shown. Between two ads the last ad frame stays on screen, and an ad that fails is skipped without anything on screen. With SCTE-35 tags the break starts and ends when the viewer reaches the cues, and live then resumes where the break ended, at the viewer's distance from the live edge.

### Step 2: Initialize Player for Live Content
```swift
vidgyorPlayer = VidgyorPlayer(
    accountId: "ACCOUNT_ID",
    channelId: "CHANNEL_ID",
    config: .live(liveConfig)
)
```

`accountId` and `channelId` are required here too, with the same rules as for VOD (see [VOD, step 3](#step-3-initialize-vidgyorplayer-instance)): they are trimmed, and an empty (or only spaces) ID gives a player that never starts, shows "Account ID missing", "Channel ID missing" or "Account ID and channel ID missing", sends no request and calls `didFailToLoadConfiguration(error:)`. **Retry** shows the card again.

### Step 3: Add a Player View and Attach

Exactly like VOD — create an `SpPlayerView`, add it to your layout and size it, then attach:

```swift
private let playerView = SpPlayerView()

override func viewDidLoad() {
    super.viewDidLoad()

    playerView.translatesAutoresizingMaskIntoConstraints = false
    view.addSubview(playerView)
    NSLayoutConstraint.activate([
        playerView.topAnchor.constraint(equalTo: view.topAnchor),
        playerView.leadingAnchor.constraint(equalTo: view.leadingAnchor),
        playerView.trailingAnchor.constraint(equalTo: view.trailingAnchor),
        playerView.bottomAnchor.constraint(equalTo: view.bottomAnchor)
    ])

    vidgyorPlayer?.attach(to: playerView)
}
```

* Attaching automatically starts the live stream playback.
* With `attach(to:)` the SDK shows **no dismiss button** — your app owns the layout, so add your own close
  control and call `vidgyorPlayer?.dismiss()` from it.
* `embed(in:)` still works but is deprecated (see [Player Lifecycle](#6-player-lifecycle)).

### Step 4: Implement VidgyorLivePlayerDelegate
```swift
extension MyViewController: VidgyorLivePlayerDelegate {

    // MARK: - Required

    // Triggered when SDK fails to initialize
    func didFailToLoadConfiguration(error: String) {
        presentAlert(title: "Error", message: error)
    }


    // MARK: - Optional Callbacks (both platforms)

    // Called when the viewer swipes up or down (iOS), or, on tvOS, moves Up before the player's first control or Down past its last one
    // direction is .up or .down
    func didRequestFocusMove(_ direction: PlayerFocusDirection) {}

    // Called when content starts playing
    func notifyPlay() {}

    // Called when content is paused
    func notifyPause() {}

    // Called with True when ad is playing; with False when ad is completed or skipped
    func isAdPlayingCallback(isPlaying: Bool) {}

    // Called when the live content video starts
    func contentStart() {}

    // Called every 10 seconds during live video stream play
    func videoLiveWatchDuration(value: Int) {}

    // Called when the live stream URL is retrieved
    func getLiveUrl(str: String) {}

    // Called when playback fails after the SDK's automatic recovery, as a typed error:
    // category (.drm, .network, .source, .unknown), code and message
    func onPlaybackError(_ error: VidgyorPlaybackError) {}

    // Called when an ad starts playing
    func isAdStart(value: Bool) {}

    // Called when an ad is completed
    func isAdEnd(value: Bool) {}

    // Called when the user skips an ad
    func isAdSkip(value: Bool) {}

    // Called when there is an error during ad playback
    func adError() {}


    // MARK: - Optional Callbacks (tvOS only)

    // Called when player controls are shown (transport bar visible)
    func showOverlay(isVisible: Bool) {}

    // Called when player controls are hidden (transport bar hidden)
    func hideOverlay(isVisible: Bool) {}
}
```

#### Required Delegates
| Method               | Description         |
|-------------------------|--------------|
| `didFailToLoadConfiguration(error:)` | Triggered when SDK fails to initialize. |

---

## 4. Focus Management (tvOS)

> **tvOS only.** These APIs and behaviors do not apply to iOS. For iOS gesture-based input, see [Section 5: Gesture-based Input (iOS)](#5-gesture-based-input-ios).

### Overview

The VidgyorPlayer SDK provides focus management capabilities for Apple TV apps, allowing you to transfer focus between the video player and your custom UI elements. This enables interactive experiences such as:

- Displaying related content recommendations
- Showing channel guides or program information
- Creating custom navigation menus
- Building interactive overlays during playback

### How It Works

The player's controls on tvOS have a selection that moves along the control bar. It moves with the Apple TV remote's arrow buttons and with a swipe on the remote's touch surface. The SDK notifies your app through the `didRequestFocusMove(_ direction: PlayerFocusDirection)` delegate callback only where the controls end: **Up before the first control** or **Down past the last control**. Your app can then:

1. Show custom UI (overlays, menus, content grids, etc.)
2. Transfer focus from the player to your UI
3. Handle user interactions in your custom UI
4. Restore focus back to the player when done

---

### Transferring Focus to Client App

#### Step 1: Implement the Delegate Callback

When the viewer moves Up before the player's first control, or Down past its last one (with an arrow press or a swipe), the SDK calls the `didRequestFocusMove` delegate method with `.up` or `.down`. The callback is the same on VOD and on Live, but the player acts differently first. On VOD, Down past the last control also hides the controls and releases the player's focus, so your UI can take it. On Live, and for Up on both, the controls stay visible and focused and your app is only told: disable the player's focus (step 2) before you show your own UI.

```swift
extension MyViewController: VidgyorVODPlayerDelegate {
    
    func didRequestFocusMove(_ direction: PlayerFocusDirection) {
        if direction == .up {
            // The viewer moved up out of the player - show your custom UI
            showCustomOverlay()
        }
    }
}
```

#### Step 2: Disable Player Focus

Before showing your custom UI, disable the player's focus capability to prevent it from stealing focus back:

```swift
private func showCustomOverlay() {
    // Disable player focus
    vidgyorPlayer?.setPlayerFocusEnabled(false)
    
    // Show your custom UI
    // ... your overlay code here ...
    
    // Update focus environment
    setNeedsFocusUpdate()
    updateFocusIfNeeded()
}
```

#### Step 3: Direct Focus to Your UI

Override `preferredFocusEnvironments` in your view controller to direct focus to your custom UI:

```swift
override var preferredFocusEnvironments: [UIFocusEnvironment] {
    if isCustomOverlayVisible {
        return [customOverlayView] // Your custom UI element
    }
    return super.preferredFocusEnvironments
}
```

---

### Restoring Focus to Player

When the user is done interacting with your custom UI (e.g., dismissing the overlay), restore focus back to the player:

#### Step 1: Hide Your Custom UI

```swift
private func hideCustomOverlay() {
    // Hide your overlay with animation
    UIView.animate(withDuration: 0.3) {
        self.customOverlayView.alpha = 0
    } completion: { _ in
        self.customOverlayView.removeFromSuperview()
        
        // Restore focus to player
        self.vidgyorPlayer?.restoreFocusToPlayer()
    }
}
```

#### Step 2: Call `restoreFocusToPlayer()`

The `restoreFocusToPlayer()` method re-enables the player's focus capability and requests focus:

```swift
vidgyorPlayer?.restoreFocusToPlayer()
```

---

### Focus Management API (tvOS only)

The VidgyorPlayer provides two public methods for focus control on tvOS:

| Method | Description |
|--------|-------------|
| `setPlayerFocusEnabled(_ enabled: Bool)` | Enable or disable the player's ability to receive focus. Set to `false` when showing custom UI, `true` to allow player focus. |
| `restoreFocusToPlayer()` | Re-enables player focus and requests focus back to the player. Call this when dismissing custom UI. |

#### Swipes on the remote's touch surface

A swipe on the remote's touch surface moves the player's selection one step, like the matching arrow press, and your app is called (`didRequestFocusMove(_:)`) only where an arrow press would call it: Up before the first control, Down past the last. With the control bar hidden, a swipe only shows it. A swipe is ignored while an ad, the error card, the Replay screen or the settings popup is on screen (those are focusable views and tvOS moves between them itself), after `setPlayerFocusEnabled(false)`, while the app is in the background, and when it comes straight after a click or arrow press that has already acted. Nothing to set up.

---

### Use Cases & Examples

#### Example 1: Showing a Horizontal Content Grid

Display a horizontally scrolling collection of related videos when the viewer moves Up out of the player's controls:

```swift
final class VideoPlayerViewController: UIViewController {
    
    private var vidgyorPlayer: VidgyorPlayer?
    private var relatedVideosView: UIView?
    private var isOverlayVisible = false
    
    // MARK: - Setup
    
    override func viewDidLoad() {
        super.viewDidLoad()
        setupVODPlayer()
        setupDownGestureForOverlay()
    }
    
    private func setupVODPlayer() {
        let vodItem = VODItem(videoUrl: "https://example.com/video.mp4")
        let config = PlayerConfig.VODConfig(vodList: [vodItem], delegate: self)
        
        vidgyorPlayer = VidgyorPlayer(
            accountId: "123", 
            channelId: "456", 
            config: .vod(config)
        )

        let playerView = SpPlayerView()
        playerView.frame = view.bounds
        playerView.autoresizingMask = [.flexibleWidth, .flexibleHeight]
        view.addSubview(playerView)
        vidgyorPlayer?.attach(to: playerView)
    }
    
    // MARK: - DOWN Gesture Setup (for dismissing overlay)
    
    private func setupDownGestureForOverlay() {
        // DOWN swipe gesture
        let swipeDown = UISwipeGestureRecognizer(
            target: self, 
            action: #selector(handleDownSwipe)
        )
        swipeDown.direction = .down
        view.addGestureRecognizer(swipeDown)
    }
    
    @objc private func handleDownSwipe(_ gesture: UISwipeGestureRecognizer) {
        if isOverlayVisible {
            hideRelatedVideos()
        }
    }
    
    // Also handle DOWN button press
    override func pressesBegan(_ presses: Set<UIPress>, with event: UIPressesEvent?) {
        var handled = false
        
        for press in presses {
            if press.type == .downArrow && isOverlayVisible {
                hideRelatedVideos()
                handled = true
                break
            }
        }
        
        if !handled {
            super.pressesBegan(presses, with: event)
        }
    }
    
    // MARK: - Show Related Videos
    
    private func showRelatedVideos() {
        guard !isOverlayVisible else { return }
        isOverlayVisible = true
        
        // Create your custom overlay view (collection view, grid, etc.)
        let overlay = createRelatedVideosOverlay()
        view.addSubview(overlay)
        relatedVideosView = overlay
        
        // Disable player focus
        vidgyorPlayer?.setPlayerFocusEnabled(false)
        
        // Animate in and update focus
        UIView.animate(withDuration: 0.3) {
            overlay.alpha = 1
        } completion: { _ in
            self.setNeedsFocusUpdate()
            self.updateFocusIfNeeded()
        }
    }
    
    private func hideRelatedVideos() {
        guard isOverlayVisible, let overlay = relatedVideosView else { return }
        isOverlayVisible = false
        
        // Animate out
        UIView.animate(withDuration: 0.3) {
            overlay.alpha = 0
        } completion: { _ in
            overlay.removeFromSuperview()
            self.relatedVideosView = nil
            
            // Restore focus to player
            self.vidgyorPlayer?.restoreFocusToPlayer()
        }
    }
    
    // MARK: - Focus Management
    
    override var preferredFocusEnvironments: [UIFocusEnvironment] {
        if isOverlayVisible, let overlay = relatedVideosView {
            return [overlay]
        }
        return super.preferredFocusEnvironments
    }
    
    // MARK: - Helper
    
    private func createRelatedVideosOverlay() -> UIView {
        // Create your custom UI here
        // This could be a UICollectionView, custom container, etc.
        let overlay = UIView(frame: view.bounds)
        overlay.backgroundColor = UIColor.black.withAlphaComponent(0.7)
        overlay.alpha = 0
        
        // Add your collection view, labels, buttons, etc.
        // ...
        
        return overlay
    }
}

// MARK: - VidgyorVODPlayerDelegate

extension VideoPlayerViewController: VidgyorVODPlayerDelegate {
    
    func didRequestFocusMove(_ direction: PlayerFocusDirection) {
        if direction == .up {
            // The viewer moved up out of the player's controls - show related content
            showRelatedVideos()
        }
    }
    
    func didFailToLoadConfiguration(error: String) {
        presentAlert(title: "Error", message: error)
    }
    
    func didFinishPlayingAllVideos() {
        vidgyorPlayer?.dismiss()
    }
}
```

#### Example 2: Channel Guide or Menu

```swift
func didRequestFocusMove(_ direction: PlayerFocusDirection) {
    if direction == .up {
        showChannelGuide()
    }
}

private func showChannelGuide() {
    vidgyorPlayer?.setPlayerFocusEnabled(false)
    
    // Display your channel guide UI
    channelGuideView.isHidden = false
    
    setNeedsFocusUpdate()
    updateFocusIfNeeded()
}

private func dismissChannelGuide() {
    channelGuideView.isHidden = true
    vidgyorPlayer?.restoreFocusToPlayer()
}
```

---

### Best Practices for Focus Management (tvOS)

1. **Always disable player focus before showing custom UI**
   ```swift
   vidgyorPlayer?.setPlayerFocusEnabled(false)
   ```

2. **Always restore focus when dismissing custom UI**
   ```swift
   vidgyorPlayer?.restoreFocusToPlayer()
   ```

3. **Implement `preferredFocusEnvironments`** to direct focus properly
   ```swift
   override var preferredFocusEnvironments: [UIFocusEnvironment] {
       if customUIVisible {
           return [customView]
       }
       return super.preferredFocusEnvironments
   }
   ```

4. **Handle DOWN gesture in your view controller** to dismiss overlays
   - Use both `pressesBegan` for DOWN button
   - Use `UISwipeGestureRecognizer` for DOWN swipe

5. **Update focus after UI changes**
   ```swift
   setNeedsFocusUpdate()
   updateFocusIfNeeded()
   ```

---

## 5. Gesture-based Input (iOS)

> **iOS only.** On tvOS, directional input is handled via the Siri Remote — see [Section 4: Focus Management (tvOS)](#4-focus-management-tvos).

### Overview

On iOS, the player responds to touch gestures automatically. No additional setup is required on your part:

- **Swipe up / Swipe down** — triggers the `didRequestFocusMove` delegate callback with `.up` or `.down` direction
- **Rotate to landscape / full-screen button** — plays full screen in landscape. Your app must allow landscape; see [Full-Screen Playback (iOS)](#13-full-screen-playback-ios)
- **Tap** — shows or hides the player controls; play and pause with the center button. While an ad is playing, touches go to the ad (for example its Skip button)
- **Dismiss button** — shown in the top-left corner only with the deprecated `embed(in:)`, where it calls `vidgyorPlayer?.dismiss()`. With `attach(to:)`, add your own close control

### Handling Focus Move Callbacks

When the user swipes up or down on the player, the SDK calls `didRequestFocusMove`. Use this to show or hide any custom UI in your app:

```swift
extension MyViewController: VidgyorVODPlayerDelegate {
    
    func didRequestFocusMove(_ direction: PlayerFocusDirection) {
        switch direction {
        case .up:
            showRelatedContent()
        case .down:
            hideRelatedContent()
        }
    }
}
```

Unlike tvOS, there is no need to call `setPlayerFocusEnabled` or `restoreFocusToPlayer` on iOS — those APIs are not available on iOS.

---

## 6. Player Lifecycle
| Action               | Method         |  Description                                      | Platform |
|-------------------------|--------------|-----------|---|
| Attach player | `vidgyorPlayer?.attach(to: playerView)` | Attaches the player to an `SpPlayerView` you created and starts playback. **Preferred.** | Both |
| Embed player (deprecated) | `vidgyorPlayer?.embed(in: parentVC)` / `embed(into:in:)` | Backward-compatible shim; the SDK creates the `SpPlayerView` for you. Deprecated: use `attach(to:)`. | Both |
| Dismiss player | `vidgyorPlayer?.dismiss()` | Removes player and frees resources. | Both |
| Replay (VOD) | `vidgyorPlayer?.replay()` | Restarts from the first video, including its pre-roll. No effect for live. See [Repeat and Replay](#10-repeat-and-replay-vod). | Both |
| Diagnostic logging | `VidgyorPlayer.setDiagnosticLogging(enabled:mirrorToSyslog:)` | The SDK logs in every build by default; `enabled: false` turns it off, `mirrorToSyslog: true` copies lines to the system log. Call before creating a player. See [Diagnostic Logging](#12-diagnostic-logging). | Both |
| Disable player focus | `vidgyorPlayer?.setPlayerFocusEnabled(false)` | Prevents player from receiving focus (for custom overlays). | tvOS only |
| Restore player focus | `vidgyorPlayer?.restoreFocusToPlayer()` | Re-enables focus and returns focus to player. | tvOS only |
| Handle load errors | `didFailToLoadConfiguration(error:)` | The player couldn't load (for example, a configuration or network failure). | Both |
| Handle playback errors | `onPlayerError(error:)` | Playback failed after the SDK's automatic recovery gave up. | Both |
| Handle typed playback errors | `onPlaybackError(_:)` | The same failure as a `VidgyorPlaybackError` (`category`, `code`, `message`), for example DRM code 6004. Optional. | Both |
| Track ads | `isAdStart(value:), isAdEnd(value:), adError()` | Use for ad analytics and tracking. | Both |

## 7. Best Practices

* Always declare VidgyorPlayer as optional and clean up with dismiss().
* Implement `didFailToLoadConfiguration` and `didFinishPlayingAllVideos`.
* Avoid multiple player instances at once.
* Use delegate methods for tracking ads, buffering, and playback.
* Always dismiss player before switching between VOD and Live modes.
* `repeatMode` is `.one` by default, so a VOD loops until the viewer leaves. Pass `.off` to play the list once and get the Replay screen and `didFinishPlayingAllVideos()` at its end, or `.all` to loop the whole list. See [Repeat and Replay](#10-repeat-and-replay-vod).
* The SDK logs in every build, as the Android SDK does. To keep its lines out of your app's logs, call `VidgyorPlayer.setDiagnosticLogging(enabled: false)` before creating a player. See [Diagnostic Logging](#12-diagnostic-logging).
* **On iOS, allow a landscape orientation.** Full screen is landscape-only, and an app that doesn't permit landscape crashes when it starts. See [Full-Screen Playback (iOS)](#13-full-screen-playback-ios).
* **For custom overlays on tvOS:**
  * Disable player focus with `setPlayerFocusEnabled(false)` before showing UI
  * Restore focus with `restoreFocusToPlayer()` when dismissing UI
  * Handle DOWN gesture in your view controller to dismiss overlays
* **For custom UI on iOS:**
  * Use `didRequestFocusMove(_ direction:)` to detect swipe up/down gestures
  * No focus management APIs needed — the player handles touch input automatically

## 8. Complete Examples
### 🎞 VOD Example
```swift
final class PlayerViewController: UIViewController, VidgyorVODPlayerDelegate {

    private var vidgyorPlayer: VidgyorPlayer?

    override func viewDidLoad() {
        super.viewDidLoad()
        setupVODPlayer()
    }

    private func setupVODPlayer() {
        let vodItem = VODItem(videoUrl: "https://example.com/video.mp4")
        let config = PlayerConfig.VODConfig(vodList: [vodItem], delegate: self)

        let playerView = SpPlayerView()
        playerView.frame = view.bounds
        playerView.autoresizingMask = [.flexibleWidth, .flexibleHeight]
        view.addSubview(playerView)

        // Play the list once (the default, .one, loops the video) so the player can close at the end.
        let playerConfig = SpPlayerConfig(videoConfig: VideoConfig(repeatMode: .off))

        vidgyorPlayer = VidgyorPlayer(accountId: "123", channelId: "456", config: .vod(config), playerConfig: playerConfig)
        vidgyorPlayer?.attach(to: playerView)
    }

    func didFailToLoadConfiguration(error: String) {
        presentAlert(title: "Error", message: error)
    }

    // Called at the end of the list because repeatMode is .off.
    func didFinishPlayingAllVideos() {
        vidgyorPlayer?.dismiss()
    }
}
```

### 📡 Live Example
```swift
final class LiveViewController: UIViewController, VidgyorLivePlayerDelegate {

    private var vidgyorPlayer: VidgyorPlayer?

    override func viewDidLoad() {
        super.viewDidLoad()
        setupLivePlayer()
    }

    private func setupLivePlayer() {
        let liveConfig = PlayerConfig.LiveConfig(
            title: "Vidgyor News",
            delegate: self
        )

        let playerView = SpPlayerView()
        playerView.frame = view.bounds
        playerView.autoresizingMask = [.flexibleWidth, .flexibleHeight]
        view.addSubview(playerView)

        vidgyorPlayer = VidgyorPlayer(accountId: "123", channelId: "LIVE001", config: .live(liveConfig))
        vidgyorPlayer?.attach(to: playerView)
    }

    func didFailToLoadConfiguration(error: String) {
        presentAlert(title: "Error", message: error)
    }
}
```

## 9. Player Customization (SpPlayerConfig)

Pass an optional `SpPlayerConfig` to the `VidgyorPlayer` initializer to customize video behavior, the on-screen controls, the logo, the error screen and analytics. Every field is optional: a value you set wins, and a field you leave `nil` falls back to the channel's configuration (where one exists) and then to the default listed below. Leaving out `playerConfig` keeps every default.

```swift
let playerConfig = SpPlayerConfig(
    videoConfig: VideoConfig(autoPlay: true, repeatMode: .off),
    overlayConfig: OverlayConfig(seekForwardIncrement: 15, showTitle: true),
    logoConfig: LogoConfig(enable: true, logoUrl: "https://example.com/logo.png"),
    errorConfig: ErrorConfig(retryTitle: "Try again")
)

vidgyorPlayer = VidgyorPlayer(
    accountId: "ACCOUNT_ID",
    channelId: "CHANNEL_ID",
    config: .vod(vodConfig),
    playerConfig: playerConfig
)
```

**SpPlayerConfig**

| Property | Type | Description |
|---|---|---|
| `videoConfig` | `VideoConfig` | Video behavior: scaling, autoplay, start position, rotation and repeat. |
| `overlayConfig` | `OverlayConfig` | The on-screen controls. |
| `logoConfig` | `LogoConfig` | A channel logo over live content. |
| `analyticsConfig` | `AnalyticsConfig` | Analytics reporting. |
| `errorConfig` | `ErrorConfig` | The error screen. |

**VideoConfig**

| Property | Type | Default | Description |
|---|---|---|---|
| `resizeMode` | `VideoResizeMode?` | `.fit` | How the video fills the player: `.fit` (letterboxed), `.zoom` (fills and crops) or `.fill` (stretches). iOS only. |
| `autoPlay` | `Bool?` | `true` | Start playback as soon as the video is ready. |
| `startPositionMs` | `Int?` | `0` | Start position for the first VOD video, in milliseconds. Applies once, to the first video only; ignored for live. Use it to resume where a viewer left off: the SDK doesn't save positions, so store one yourself (for example from `onTimeUpdate`). |
| `autoRotate` | `Bool?` | `true` | Enter full screen when the device rotates to landscape. iOS only. See [Full-Screen Playback](#13-full-screen-playback-ios). |
| `repeatMode` | `RepeatMode?` | `.one` | What happens when a video ends: `.one` loops it, `.off` plays the list once and shows a Replay screen, `.all` loops the list. VOD only. The default was `.off` before 1.8.2. See [Repeat and Replay](#10-repeat-and-replay-vod). |

**OverlayConfig**

| Property | Type | Default | Description |
|---|---|---|---|
| `autoHideDelay` | `TimeInterval?` | `3.0` | Seconds the controls stay visible before hiding. |
| `qualityControl` | `Bool?` | `true` | Show the Quality row in Settings. |
| `audioControl` | `Bool?` | `true` | Show the Audio row in Settings. |
| `captionControl` | `Bool?` | `false` | Show the Subtitles row in Settings. |
| `speedControl` | `Bool?` | `true` | Show the Speed row in Settings (VOD only). |
| `showLiveBadge` | `Bool?` | `true` | Show the LIVE / GO LIVE badge on live streams. |
| `fullScreenControl` | `Bool?` | `true` | Show the full-screen button. iOS only; tvOS is always full screen. |
| `seekForwardIncrement` | `TimeInterval?` | `10` | Skip-forward step, in seconds (VOD). It was 15 before 1.8.2. |
| `seekBackIncrement` | `TimeInterval?` | `10` | Skip-back step, in seconds (VOD). It was 5 before 1.8.2. |
| `liveEdgeThreshold` | `TimeInterval?` | `30` | Seconds behind the live edge before the badge changes to GO LIVE. |
| `backgroundAlpha` | `CGFloat?` | `0.8` | Strength of the dim behind the controls, 0–1, as on Android: the dim is 40% black over the whole player, drawn at this opacity (the default gives a 32% dim). Before 1.8.0 this was the dim's own opacity, with a default of 0.25. |
| `enableSettings` | `Bool?` | `true` | Master switch for Settings. `false` hides the Quality, Audio and Speed rows. |
| `showTitle` | `Bool?` | `true` | Show the content title at the top of the controls: `LiveConfig.title` for live, or the playing `VODItem`'s `title` for VOD, falling back to the channel's name. Hidden when blank and during ads. |

**LogoConfig**

| Property | Type | Default | Description |
|---|---|---|---|
| `enable` | `Bool?` | `false` | Show the logo. |
| `logoUrl` | `String?` | — | URL of the logo image. |
| `contentMode` | `UIView.ContentMode` | `.scaleAspectFit` | How the image scales within its box. |
| `widthPercentage` | `CGFloat?` | `0.25` | Logo width as a fraction of the player's width, 0–1. |
| `heightPercentage` | `CGFloat?` | `0.12` | Logo height as a fraction of the player's height, 0–1. |
| `horizontalBias` | `CGFloat?` | `1.0` | Horizontal position: 0 = left, 0.5 = center, 1 = right. |
| `verticalBias` | `CGFloat?` | `0.0` | Vertical position: 0 = top, 0.5 = center, 1 = bottom. |

The logo appears only on live content. It sits beneath the player controls and stays hidden for the whole of an ad break. Configure it here: since 1.7.0, `PlayerConfig.LiveConfig` no longer takes a `logoConfig`.

**AnalyticsConfig**

| Property | Type | Default | Description |
|---|---|---|---|
| `customEnabled` | `Bool?` | `true` | Send playback analytics to Vidgyor. |
| `firebaseEnabled` | `Bool?` | `true` | Present for parity with the Android SDK; has no effect on iOS or tvOS. |

**ErrorConfig**

| Property | Type | Default | Description |
|---|---|---|---|
| `enabled` | `Bool?` | `true` | Show the SDK's error screen. See [Error Screen](#11-error-screen). |
| `title` | `String?` | `"Something went wrong"` | Title for playback failures. |
| `message` | `String?` | `"We couldn't play this video. Please try again."` | Message for playback failures. |
| `retryTitle` | `String?` | `"Retry"` | Retry button label. |
| `drmTitle` | `String?` | depends on the failure | Title for DRM failures, except a lost connection (which shows the No Internet screen). See [Protected Streams](#14-protected-streams-fairplay-drm). |
| `drmMessage` | `String?` | depends on the failure | Message for those DRM failures. |

## 10. Repeat and Replay (VOD)

`VideoConfig.repeatMode` sets what happens when a video ends. It applies to VOD only.

| Mode | Behavior | `didFinishPlayingAllVideos()` |
|---|---|---|
| `.one` (default) | Loops the current video until the viewer leaves; a list never advances. | Never called |
| `.off` | The list plays through once. At the end, the player shows a Replay screen. | Called at the end of the list |
| `.all` | Loops the whole list; a single-video list loops that video. | Never called |

The pre-roll ad plays at every content start in all three modes, including each loop.

> **Changed in 1.8.2:** the default was `.off`, and is now `.one`, as in the Android SDK. If your app relies on the Replay screen, on `didFinishPlayingAllVideos()` or on a playlist advancing, pass `.off` or `.all`.

```swift
let playerConfig = SpPlayerConfig(videoConfig: VideoConfig(repeatMode: .all))
```

To offer your own replay button, call `vidgyorPlayer?.replay()`. It restarts from the first video, including its pre-roll, and does nothing for live.

## 11. Error Screen

When the player can't load (for example, with no network or a configuration failure), or playback fails after the SDK's automatic recovery, the SDK shows an error screen with a title, a message and a Retry button. Ad failures never show it: the player continues with the content.

```swift
let playerConfig = SpPlayerConfig(
    errorConfig: ErrorConfig(
        title: "Playback problem",
        message: "Please check your connection and try again.",
        retryTitle: "Try again"
    )
)
```

Your title and message apply to playback failures; load failures use a specific title, such as "No Internet". DRM failures have their own titles and messages, which `ErrorConfig.drmTitle` / `drmMessage` replace (see [Protected Streams](#14-protected-streams-fairplay-drm)). To show your own error UI instead, pass `ErrorConfig(enabled: false)` and handle `didFailToLoadConfiguration(error:)` and `onPlayerError(error:)` — or the typed `onPlaybackError(_:)` — which are called either way.

## 12. Diagnostic Logging

As in the Android SDK, the SDK logs in every build, release included, one line per event:

```
[Component] message
```

Lines go to Apple's unified log under the subsystem **`SP-Player`**, with the component as the category. Read them in Console.app (filter on the subsystem) or from the terminal; `--level debug` is needed to see the debug and info lines:

```bash
# Simulator
xcrun simctl spawn booted log stream --level debug --style compact --predicate 'subsystem == "SP-Player"'
# One component
xcrun simctl spawn booted log stream --level debug --predicate 'subsystem == "SP-Player" && category == "Ads"'
```

| Component | What it logs |
|---|---|
| `Player` | The SDK version, device and channel at start, the channel's settings in one line, app background / foreground, and `Session ended → …` when the player closes |
| `Playback` | Item load, `Player ready`, `First frame`, play / pause / buffering changes, seeks, quality and audio changes, errors and recovery |
| `Ads` | `Requesting ad → <tag>`, every IMA event (`onAdEvent → type=…`, with the ad and creative IDs when an ad loads), `onAdError → code=…`, ads that IMA drops or that stall |
| `Midroll` | The content warm-up, `Break #n started` / `→ tag k of N` / `ended → N ad(s) played, M failed, Ns` |
| `Polling` | The poller's start and stop, each signal change (`Signal received: Ad break start (s=ad_s)`), unexpected replies, failures |
| `SCTE` | `#EXT-X-CUE-OUT` / `#EXT-X-CUE-IN` and when a break starts |
| `DRM` | Certificate, token and license requests, and one `DRM failure …` line per failure. URLs are logged as `scheme://host/path?<n params>`, never with tokens. |
| `Analytics` | Each event beacon; the per-second watch-time heartbeats are not logged |
| `Network` | `Network available → type=wifi` / `Network lost`, configuration retries, link quality |
| `UI` | Swipes, full screen, tvOS menu handling |
| `Perf` | Load-time marks and `Load complete → N ms` |
| `Cast` | Chromecast (iOS): the Cast setup, the device search, sessions, what the TV does, and why the Cast button may not show |

Work that repeats on a timer (polling, ad progress, analytics heartbeats) logs only when something changes: the start, each new state, the first failure and the recovery, and the stop.

Call these before creating a player:

```swift
// Turn the SDK's logs off
VidgyorPlayer.setDiagnosticLogging(enabled: false)

// Device farms capture the system log, where unified-log debug and info lines don't appear: mirror every line there
VidgyorPlayer.setDiagnosticLogging(enabled: true, mirrorToSyslog: true)
```

Mirrored lines read `SP-Player I [Ads] onAdEvent → type=Started, ad 1 of 2`, with the level letter (`D`, `I`, `W`, `E`). They are skipped while a debugger is attached, so Xcode's console shows each line once.

> **Changed in 1.8.0:** the subsystem was `Sp-Player`, and release builds logged nothing unless you turned logging on. Update any Console filters you saved.

## 13. Full-Screen Playback (iOS)

On iOS the player goes full screen, in landscape, when:

- the device rotates to landscape (turn this off with `VideoConfig(autoRotate: false)`), or
- the viewer taps the full-screen button (hide it with `OverlayConfig(fullScreenControl: false)`).

Playback continues across the transition. To leave full screen, the viewer taps the full-screen button again or, if full screen began by rotating the device, rotates back to portrait. On tvOS the player is always full screen.

> **Your app must allow landscape, or it crashes.** The SDK presents full screen in a landscape-only view controller. If your app doesn't support a landscape orientation, iOS throws `UIApplicationInvalidInterfaceOrientationException` when full screen starts. The simplest fix, which the sample apps use: in your app target's **General → Deployment Info**, tick **Landscape Left** and **Landscape Right** for iPhone (the `UISupportedInterfaceOrientations` key in Info.plist).

If the rest of your app is portrait-only, you can instead allow landscape only while the player is full screen: return a landscape-capable mask from `application(_:supportedInterfaceOrientationsFor:)` after `playerWillEnterFullScreen()` is called, and restore your normal mask in `playerWillExitFullScreen()`.

### Full-Screen Callbacks (iOS only)

Both are optional methods on `VidgyorVODPlayerDelegate` and `VidgyorLivePlayerDelegate`, with default empty implementations.

```swift
func playerWillEnterFullScreen() {
    // Called just before the player goes full screen.
}

func playerWillExitFullScreen() {
    // Called when the player leaves full screen, however the viewer left it.
}
```

| Method | Description |
|---|---|
| `playerWillEnterFullScreen()` | Called just before the player goes full screen. Allow landscape here if your app doesn't already. |
| `playerWillExitFullScreen()` | Called once each time the player leaves full screen, whichever way the viewer left it. Restore your orientation policy here. |

## 14. Protected Streams (FairPlay DRM)

The player plays FairPlay-protected HLS streams (key URIs with the `skd://` scheme), live and VOD, on iPhone, iPad and Apple TV. DASH is not supported. Pass a `DRMConfig` as `LiveConfig.drmConfig` or `VODItem.drmConfig`, or leave it out and let the channel configuration supply it:

```swift
// The license URL is minted per request: the player GETs this URL before every license
// request and uses the plain-text URL it returns.
let drm = DRMConfig.fairPlay(
    certificate: .url(URL(string: "https://cdn.example.com/certs/fairplay.cer")!),
    licenseTokenURL: URL(string: "https://drm.example.com/fp/license/token?kid=…")!,
    tokenRequestHeaders: ["Authorization": "Bearer \(userToken)"]
)

let liveConfig = PlayerConfig.LiveConfig(
    livetvUrl: "https://example.com/live/protected.m3u8",
    drmConfig: drm,
    delegate: self
)

let vodItem = VODItem(videoUrl: "https://example.com/vod/protected.m3u8", drmConfig: drm)
```

Two ways to reach the license server:

| Factory | When to use |
|---|---|
| `DRMConfig.fairPlay(certificate:licenseURL:licenseRequestHeaders:)` | A fixed license URL. The player POSTs the SPC there and expects the CKC back. |
| `DRMConfig.fairPlay(certificate:licenseTokenURL:tokenRequestHeaders:licenseRequestHeaders:)` | A token URL that returns the license URL as plain text (quotes and whitespace are tolerated). Called before **every** license request — the first, retries, renewals and every Retry or recovery — so each request carries a fresh token. |

Every URL must be absolute `http(s)`. Anything else is logged as `Invalid DRMConfig`, and playback fails with error 6004. Blank header names are dropped.

`certificate` — the FairPlay application certificate:

| Value | Meaning |
|---|---|
| `.url(URL)` | Downloaded from this URL once per app session. The response can be the DER bytes, base64 or PEM text, or JSON with a `certificate` or `cert` field. |
| `.data(Data)` | The certificate bytes (DER). |
| `.licenseServer` | Downloaded from the license server: the license URL with its last path component `rights` replaced by `certificate`. The response formats are those of `.url`. |

Two settings cover differences between license servers: `licenseRequestFormat` (`.rawSPC`, the default, sends the SPC as `application/octet-stream`; `.base64Form` sends `spc=…&assetId=…`; `.json` sends `{"spc", "assetId"}`) and `contentIdentifier` (`.afterScheme`, the default, uses what follows `skd://`; `.fullURI` uses the whole key URI). The response may be the CKC itself, base64, `<ckc>…</ckc>` or JSON (`ckc`, `CkcMessage` or `License`).

**From the channel configuration.** Without an app-set `drmConfig`, the player uses the channel's `live_drm` block for live and its `vod_drm` block for VOD items, the same keys as the Android SDK. A VOD never uses `live_drm`. An app-set `drmConfig` replaces the channel's block as a whole; fields are never mixed.

```json
"live_drm": {
  "scheme": "fairplay",
  "license_token_url": "https://drm.example.com/fp/license/token?kid=…",
  "certificate_url": "https://cdn.example.com/certs/fairplay.cer",
  "token_request_headers": { }
}
```

| Key | Meaning |
|---|---|
| `license_token_url` / `license_url` | The token URL, or a fixed license URL. If both are usable, the token URL is used. |
| `token_request_headers` / `license_request_headers` | Headers for each request. |
| `scheme` | Absent, `fairplay`, `fps`, `com.apple.fps` or `com.apple.streamingkeydelivery`. Any other system (Widevine, PlayReady, …) can't play on iOS, so the block is ignored. |
| `certificate_url` | iOS only. Without it the certificate comes from the license server. |
| `license_request_format`, `content_id_format` | iOS only: `raw` / `base64_form` / `json`, and `after_scheme` / `full_uri`. |

The block is read leniently, so a bad block can never break the channel configuration: a block that isn't an object, a key of the wrong type, `null`, blank or `"null"` counts as unset; a URL that isn't absolute `http(s)` is skipped (the other one can still be used); header entries with a blank name or a missing or blank value are dropped. The channel configuration is a public file: never put credentials in it — pass per-user tokens from the app in `tokenRequestHeaders` / `licenseRequestHeaders`.

**Errors.** DRM failures reach `onPlaybackError(_:)` as a `VidgyorPlaybackError` with `category == .drm` and the Android SDK's codes, and the error screen shows:

| Situation | Code | Error screen |
|---|---|---|
| A token, license or certificate request failed without a connection | 6004 | No Internet / Please check your network connection |
| The token or license server answered 401 or 403 | 6004 | Playback restricted / You are not authorised to watch this video |
| Any other token, license or certificate failure | 6004 | Playback restricted / Unable to acquire playback rights |
| The stream is FairPlay-encrypted but no DRM settings were given | 6003 | Playback restricted / Unable to acquire playback rights |
| The device's key system refused the key | 6006 | Playback restricted / Protected playback could not be set up on this device. Please try again |
| FairPlay isn't available (the Simulator) | 6001 | Protected playback not supported / This device cannot play protected videos |

`ErrorConfig.drmTitle` / `drmMessage` replace the text of every DRM error screen except No Internet. Retry requests a fresh key and token. A refused key, a 4xx answer or missing settings show the error screen at once; a network or server error gets one silent retry first.

> **Note:** FairPlay content plays on physical devices only. In the Simulator a protected stream always ends on the "Protected playback not supported" screen (code `6001`).

## 15. Chromecast (iPhone and iPad)

Since 1.8.3 a player on iPhone or iPad can cast its content to a Chromecast, or to a TV with Chromecast built in (Google TV and Android TV, among others). The TV plays the stream itself, and the phone becomes its remote: the player shows a casting card in place of the video, its controls drive the TV, and it plays on here when the cast ends. Casting is opt-in, and Apple TV has no Chromecast.

**Updating from 1.8.3:** nothing to change for casting. With no receiver app ID, casts go to Google's Default Media Receiver, as before. 1.8.4 adds an optional custom cast with a receiver of your own (15.3), and a message for content that can't be cast (15.7).

### 15.1 What the TV plays

There are two ways to cast. Both play the same content and differ in the receiver that runs on the TV:

- **Default cast (no setup).** Casts go to Google's **Default Media Receiver**, which needs no registration with Google and runs on every Cast device. This is what happens when your app names no receiver.
- **Custom cast.** Casts go to a receiver of your own: a **Custom Receiver** that you register in your own Google Cast SDK Developer Console with the Vidgyor web receiver URL that Silverpush provides, and publish. You tell the SDK its app ID (15.3).

On either receiver:

- **The content only, with its title.** No ads, slates, channel logo, video thumbnail or player controls are shown on the TV, and the phone plays no ads while it casts.
- **Clear https streams:** HLS, DASH or MP4 over https, without DRM. A player whose content can't play there (DRM VOD, a FairPlay channel without a clear `cast_url`, plain http, a channel that blocks casting, a VOD with `sendVodUrl` off) shows no Cast button (15.7).
- **Live:** the channel's `cast_url` when it has one (15.4), else the URL the player plays: your `LiveConfig.livetvUrl` when you set it, else the channel's stream. The TV starts at the live edge.
- **VOD:** the video's URL, from the position the phone was at.
- **Cross-origin requests:** the receiver is a web page, so the stream's servers must allow cross-origin requests: playlists, segments and keys need an `Access-Control-Allow-Origin` header (for example `*`). Without it the cast starts, but the TV doesn't play.
- **Visible to the room:** what a cast sends to the TV (the stream URL, the title, and the account, channel and video IDs) can be read by every phone connected to that TV. Give channels whose stream URLs are signed or carry a token a clear `cast_url`.
- **Back on the phone:** when the cast ends, a VOD continues from where the TV was and live from the live edge, without a pre-roll the viewer already saw. After a lost connection the player comes back paused, as the TV may still be playing.

### 15.2 Set up your app

**Step 1: add Google Cast** with Swift Package Manager, in the same Xcode project as Vidgyor (also in a CocoaPods project: SPM packages and pods work side by side):

1. **File → Add Packages...**, enter `https://github.com/googlecast/google-cast-ios-sdk`, version **4.8.6** or newer.
2. Add the product **`GoogleCastDynamic`** to your iOS app target (the product the SDK is tested with).

The SDK doesn't link Google Cast: it finds it at runtime in apps that add it. Apps that don't add Google Cast are not affected in any way: the SDK builds, launches and plays without it, and the app contains no reference to Google Cast.

**Step 2: let your app find Cast devices.** iOS asks the viewer for local-network access the first time a player with Cast turned on opens. Add these to your app's `Info.plist`:

```xml
<key>NSLocalNetworkUsageDescription</key>
<string>${PRODUCT_NAME} uses the local network to find Chromecast devices on your Wi-Fi network.</string>
<key>NSBonjourServices</key>
<array>
    <string>_googlecast._tcp</string>
    <string>_CC1AD845._googlecast._tcp</string>
</array>
```

That is all the default cast needs. With a custom cast, also add `_<YOUR_APP_ID>._googlecast._tcp` to `NSBonjourServices`, and the key `VidgyorCastReceiverAppID` (15.3).

**Step 3: start Cast once, early**, in your app delegate:

```swift
import Vidgyor

func application(_ application: UIApplication,
                 didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
    SpCast.start()
    return true
}
```

`SpCast.start()` returns `false`, and logs why, when Cast stays off (Google Cast missing, or older than the SDK needs). To name a receiver in code, use `SpCast.start(options:)` (15.3).

**Step 4: turn Cast on**, for a channel with `"enable_cast": true` in its configuration, or for a player in code, which wins over the channel:

```swift
var playerConfig = SpPlayerConfig()
playerConfig.castConfig = CastConfig(enable: true)
// or: SpPlayerConfig(castConfig: CastConfig(enable: true))
```

Each player whose content can be cast then shows a Cast button at the top right of its controls while a Cast device is on the network. It is hidden during the player's own ads. The phone and the TV must be on the same Wi-Fi network.

### 15.3 Your own receiver (custom cast)

Register the receiver once, as your own app, in the Google Cast SDK Developer Console:

1. Open https://cast.google.com/publish and sign in. Google charges a one-time developer registration fee of US$5 (non-refundable).
2. Choose **Add New Application**, then **Custom Receiver**. Give it a name, and as the **Receiver Application URL** the Vidgyor web receiver URL that Silverpush provides. Save, and note the **application ID** the console shows. A published receiver must be served over HTTPS; the URL Silverpush provides is.
3. To test before you publish, register your Cast devices in the console (**Add New Device**, by serial number). An Android TV or Google TV device has more than one serial number: use its software (Cast) serial number. Google's [registration page](https://developers.google.com/cast/docs/registration) says where the TV shows it. After about 15 minutes the device shows "Ready for Testing"; restart it. Until the app is published, only registered devices can find it.
4. When it works, **Publish** the app (the console asks for its details first). Published, every Cast device can run it.

Then tell the SDK the application ID, in the app's `Info.plist` as a String:

```xml
<key>VidgyorCastReceiverAppID</key>
<string>YOUR_APP_ID</string>
```

or in code, which wins over the `Info.plist`:

```swift
SpCast.start(options: SpCastOptions(receiverAppID: "YOUR_APP_ID"))
```

Either way, `NSBonjourServices` must list `_YOUR_APP_ID._googlecast._tcp` (15.2). A missing or empty `VidgyorCastReceiverAppID` means the default cast. When the key holds anything other than a String, the SDK logs a warning and ignores it. `SpCast.start()` without options is unchanged and reads the `Info.plist`.

| `SpCastOptions` | Type | Meaning |
|---|---|---|
| `receiverAppID` | `String?` | The application ID of your own receiver. `nil` (the default) uses the `Info.plist` key, and without that Google's Default Media Receiver (`CC1AD845`). |
| `launchCredentials` | `String?` | Opaque data sent to your receiver when it launches, for a launch check of your own. Sent only with your own receiver ID, never to Google's receiver, and never part of the media information other phones can read. It can be set only in code; with an `Info.plist` ID, use `SpCast.start(options: SpCastOptions(launchCredentials: "..."))`. |

### 15.4 Channel configuration

| Key | Meaning |
|---|---|
| `enable_cast` | `true` turns Cast on for the channel's players, `false` off (the legacy `enable_cast_player` also works). `CastConfig.enable` in code wins. Off when neither says. |
| `cast_url` | A clear https live stream the TV plays instead of the URL the phone plays. Use it when the phone's stream is signed, DRM-protected or doesn't allow cross-origin requests. |
| `cast_fallback` | `block` keeps the channel's content off the TV: no Cast button. Absent or `content` allows it; any other value blocks. |
| `cast_mime_type` | The stream type the TV is told (`application/x-mpegURL`, `application/dash+xml` or `video/mp4`), for URLs that don't show it. |
| `cast_title` | The title the TV shows (the legacy `chromecast_title` also works); else the media title, else the channel name. |

The keys are read leniently: a value of the wrong type counts as unset and never breaks the channel configuration.

### 15.5 `CastConfig`

Per player, in `SpPlayerConfig`: `castConfig = CastConfig(…)`.

| Field | Default | Meaning |
|---|---|---|
| `enable` | `nil` | `true` / `false` turn Cast on or off for this player; `nil` follows the channel's `enable_cast`. |
| `showCastButton` | `true` | Show the Cast button in the player's controls. It is hidden during the player's own ads either way. |
| `resumeLocallyOnEnd` | `true` | When a cast ends, play on here if the TV was playing and the app is in front. `false` brings the player back paused. |
| `sendVodUrl` | `true` | Send the VOD URL to the TV. Set `false` for VOD URLs that must stay private; that VOD then can't be cast. |

### 15.6 While a player casts

- **Casting card:** the player shows the TV's state ("Playing on Living Room TV", "Paused on …", "Reconnecting to …", "Stopped on …") instead of the video. Its controls (play / pause, seek on VOD, GO LIVE on live) drive the TV, and its buttons (**Play here**, **Play on TV**, **Replay**, **Cast this**) appear when they apply. **Play here** ends the cast and plays on the phone. The phone's volume buttons set the TV's volume, and the Cast button opens Google's Cast dialog, where the viewer can also stop casting.
- **A player opened while a cast is running** goes straight to the TV, unless its content can't be cast (15.7).
- **`VidgyorPlayer`:** `isCasting` and `castDeviceName` tell you the state; `stopCasting()` ends the cast and brings the player back here.
- **`SpCast`:** `SpCast.isAvailable` is `true` once Cast is set up; `SpCast.stopCasting()` ends the current cast.
- **Events:** optional methods on `VidgyorVODPlayerDelegate` and `VidgyorLivePlayerDelegate`, with default empty implementations:

```swift
func onCastAvailabilityChanged(available: Bool) {
    // A Cast device appeared on the network, or the last one went away.
}

func onCastSessionStarted(deviceName: String, receiver: CastReceiverType) {
    // This player now plays on the TV.
}

func onCastSessionEnded(reason: CastEndReason) {
    // The cast ended and the player is back on the phone.
}

func onCastError(_ error: CastError) {
    // Casting failed. Never reported as a player error: the player itself can play here.
}
```

| Type | Values |
|---|---|
| `CastReceiverType` | `webReceiver` (the receiver that plays the content: Google's Default Media Receiver, or your own); `tvApp` (see below) |
| `CastEndReason` | `stoppedByUser`, `stoppedOnTV`, `connectionLost`, `error`, `other` |
| `CastErrorType` | `loadRejected`, `loadFailed`, `fallbackBlocked`, `receiverError` |
| `CastBlockReason` | `drm`, `policy`, `noStream` |
| `CastErrorStage` | `config`, `player`, `drm`, `ads`, `unknown` |
| `CastError` | `type`, `message`, `isRetryable`, and, when set, `stage`, `receiverCode`, `blockReason` |

**For the publisher's Android TV app.** `CastReceiverType.tvApp`, `VidgyorPlayerDelegate.onRemoteAdBreak(started:info:)`, `CastAdBreakInfo` and `CastAdBreakType` are for casting to the publisher's own Android TV app (Cast Connect), which this version doesn't open. Sessions report `.webReceiver`, and `onRemoteAdBreak` is never called. A `switch` over `CastReceiverType` that lists every case needs `.tvApp` or a `default`.

**Analytics.** The SDK sends the cast events `castStart`, `castEnd` (with the whole seconds the TV played) and `castBlocked` with the player's other analytics events. They never carry a device name, URL or app ID.

### 15.7 DRM and blocked casts

No Cast device plays FairPlay. A DRM (FairPlay) channel can therefore be cast only through its clear `cast_url`, and a DRM VOD can't be cast. The phone's FairPlay settings are never sent to a Cast device.

- **The Cast button** shows only for content the receiver can play: a clear https stream that `cast_fallback` allows. Content that can't be cast shows no button.
- **A blocked cast** can still happen when the player joins a cast that is already running (started from another player, or from Google's Cast dialog) with content that can't be cast. Nothing is sent to the TV; the player shows a short message and plays on here, and your app gets `onCastError` with a `CastError` of type `.fallbackBlocked` and a `blockReason`: `.drm` (DRM content with no clear `cast_url`), `.policy` (`cast_fallback` keeps the channel off Cast devices, or Cast is off for it) or `.noStream` (no https stream the receiver can play).
- **`CastError.stage`, `.receiverCode` and `.blockReason`** say what failed: `stage` and `receiverCode` for an error the receiver reported, `blockReason` for a blocked cast. They are `nil` when not set, and `CastError.description` adds them when they are.
- **The texts** ("This video is protected and can't play on this Cast device", "This video can't be cast to this device", and the casting card's) are English by default and can be changed or translated: add the `sp_cast_*` keys to a `Vidgyor.strings` table in your app, for example `sp_cast_blocked_drm` and `sp_cast_blocked_policy` for the two messages above, `sp_cast_playing` ("Playing on %1$@"), `sp_cast_play_here`, `sp_cast_play_on_tv`, `sp_cast_replay` and `sp_cast_cast_this`. Keep the placeholders of the English text (`%@` / `%1$@` for text, `%d` / `%1$d` for numbers); a text whose placeholders don't match is ignored, with a log line.

### 15.8 Troubleshooting

| Symptom | Cause / fix |
|---|---|
| No Cast button | Check, in this order: Cast is on (`enable_cast` or `CastConfig.enable`); `SpCast.start()` ran and the log has no `[Cast] Cast off: …` line; the content can play on the receiver (https, no DRM unless `cast_url`, `cast_fallback` not `block`, VOD with `sendVodUrl` on); the `Info.plist` entries of 15.2, including `_<ID>._googlecast._tcp` for the receiver app ID in use; the phone and the TV are on the same Wi-Fi network (not a guest network, no VPN); local-network access is allowed for your app in **Settings → Privacy & Security → Local Network**. When no device is found 15 seconds after the search starts, the SDK logs one `[Cast]` line naming the likely cause. |
| `[Cast] Info.plist lacks …` | The log names what is missing: `NSLocalNetworkUsageDescription`, or an `NSBonjourServices: _<ID>._googlecast._tcp` entry, where `<ID>` is the receiver app ID in use: `_googlecast._tcp` and `_CC1AD845._googlecast._tcp` for the default cast, and `_<YOUR_APP_ID>._googlecast._tcp` for your own receiver. Add it (15.2). |
| `[Cast] Cast off: Google's Cast library is not in the app` | Add `GoogleCastDynamic` (15.2). |
| `[Cast] Cast off: … older than the SDK needs` | Update Google Cast to 4.8.6 or newer. |
| The cast starts, but the TV doesn't play | The stream's servers don't allow cross-origin requests: add `Access-Control-Allow-Origin` to the playlists, segments and keys, or give the channel a `cast_url` that has it. Also check that the stream is https and has no DRM. |
| Your own receiver doesn't show on a test device | The device isn't registered by its software (Cast) serial number, isn't "Ready for Testing" yet (about 15 minutes, then restart it), or the app isn't published and the device isn't registered. |

The SDK's Chromecast log lines use the category `Cast` (section 12).

## 16. Faster First Start

The first player an app opens waits for three things that a later player doesn't: the account's channel configuration, the system's video player, and, when the channel shows ads, Google's IMA SDK. Since 1.8.4 the SDK takes care of all three by itself. **There is nothing to call and nothing to add to the app.** This section says what it does, and how to turn parts of it off.

### 16.1 The saved channel configuration

The SDK keeps the channel configuration it last downloaded for each account: one small file per account in the app's `Caches` folder, used for up to 7 days. A player starts from that copy as soon as it is on screen, and the configuration is still downloaded every time a player opens:

- **The download matches the copy:** nothing changes.
- **The download differs and the player hasn't shown a picture yet:** it restarts with the downloaded configuration.
- **The download differs and the player is already playing:** it keeps playing. The downloaded configuration is used if that playback fails, on Retry, and by every player opened afterwards.

A playback failure on a copy the download hasn't confirmed yet isn't shown straight away: the player waits for the download for up to 4 seconds, with its loading spinner on screen. If the download brings a different configuration, the player restarts with it, with no error callback and no error card. If the download confirms the copy, fails or takes longer, the failure is reported as usual. An ad that is on screen is never cut short: the player restarts, or reports the failure, when the ad has ended.

On iPhone and iPad, a player opened while a Chromecast session is connected (or reconnecting) waits for the download, as every player did before.

### 16.2 What the SDK does at launch

After your app's own launch code has returned, the SDK prepares ahead of time what the first player would otherwise wait for, going by what players on the device used in the last 7 days:

| Prepared at launch | When |
|---|---|
| The system's video player | A player was opened in the last 7 days; also on the first three launches after an install. |
| The saved channel configurations, downloaded again | A player was opened in the last 7 days. One small request per account used (two accounts at most). |
| Google's IMA SDK | A player asked for a pre-roll in the last 7 days, and your app hasn't turned the pre-roll off for a player since. |

It plays nothing, shows nothing and doesn't touch the audio session. Nothing is downloaded at launch while the device is offline or in Low Data Mode: the first player does it then, as it would without this. Where no player was opened in the last 7 days, nothing is prepared at all, except the system's video player on the first three launches after an install. An app launched in the background is prepared when it comes to the front.

**Google is contacted at launch only after a player that asked for a pre-roll.** An app that never shows a pre-roll never has the SDK contact Google at launch. Apps that may contact Google only once the viewer has agreed can leave Google out.

Set `VidgyorPlayer.launchPrewarm` in `application(_:didFinishLaunchingWithOptions:)`:

```swift
// Not Google's IMA SDK: for an app that may contact Google only once the viewer has agreed.
VidgyorPlayer.launchPrewarm = [.player, .channelConfig]

// Nothing at launch.
VidgyorPlayer.launchPrewarm = []
```

### 16.3 An account no player has used yet

The SDK can't know an account that no player has used on the device. An app that wants the first launch after an install prepared as well can name the account, from `application(_:didFinishLaunchingWithOptions:)` or when its channel list appears:

```swift
// The channel configuration and the system's video player.
VidgyorPlayer.prewarm(accountId: "ACCOUNT_ID")

// An app that shows ads: Google's IMA SDK as well.
VidgyorPlayer.prewarm(accountId: "ACCOUNT_ID", .all)
```

| `VidgyorPlayer.PrewarmOptions` | Prepares |
|---|---|
| `.channelConfig` | Downloads the channel configuration and saves it. One small request. |
| `.player` | Loads the system's video player. |
| `.ads` | Starts Google's IMA SDK. It contacts Google's servers before any player exists, so use it only if the app shows ads. |
| `.standard` (the default) | `.channelConfig` and `.player`. |
| `.all` | Everything: `.channelConfig`, `.player` and `.ads`. |

The call returns at once and can be made from any thread. Work already done isn't repeated, so calling it again is harmless. `.ads` runs only while the device is online.

### 16.4 Turning the saved configuration off

- **For the whole app:** `VidgyorPlayer.startsFromSavedConfig = false`, before you create a player. Every player then waits for its download. The saved copies are deleted.
- **For one channel:** the channel configuration key `disable_config_cache: true`. That channel's configuration isn't saved.

### 16.5 What is stored, and what is sent

- **A copy of the channel configuration** per account, in the app's `Caches` folder.
- **Three numbers in `UserDefaults`:** when a player was last opened, when one last asked for a pre-roll, and a count of launches.

They never leave the device. No new data is sent anywhere, and the privacy manifest is unchanged.

## 17. Pre-roll Timing and Ad Transitions

**Nothing to configure.** This section describes how a pre-roll is timed and how the player moves between ads and content.

### 17.1 A slow pre-roll

Counted from the ad request:

- the ad server must answer within about **6 seconds**;
- the first ad frame must be on screen within about **10 seconds**.

When a limit passes, content starts as soon as it is ready; a pre-roll is not given up before content can play. A pre-roll video that hasn't arrived after about **3 seconds** is asked for once more, if enough of the 10 seconds is left. Time the app spends in the background isn't counted, and a pre-roll that ends while the app is in the background doesn't start content until the viewer comes back.

### 17.2 No black screen between ads

The last ad frame stays on screen between the ads of a pre-roll, after a pre-roll, and around VOD ads, instead of a black screen. If the next picture is late, a spinner shows after about 1 second.

## 🧾 Summary
| Player Type               | Config Type         |  Delegate                                      |
|-------------------------|--------------|-----------|
| `VOD` | `PlayerConfig.VODConfig` | `VidgyorVODPlayerDelegate` |
| `Live` | `PlayerConfig.LiveConfig` | `VidgyorLivePlayerDelegate` |

Both configurations share the same `attach(to:)` workflow but differ in ad handling and playback source.

Both player types work on **tvOS** and **iOS** with the same public API. Platform differences are limited to focus/gesture input handling, the `showOverlay`/`hideOverlay` delegate callbacks (tvOS only), the `playerWillEnterFullScreen`/`playerWillExitFullScreen` callbacks (iOS only) and Chromecast (iOS only, section 15).

# CLAUDE.md

Guidance for working in this repository.

> ## ⛔ NEVER MAKE CHANGES WITHOUT APPROVAL
> Show the plan / diff first and wait for an explicit OK. Read-only investigation is fine.

## What this repo is

A **DIO (display.io / Brandio) mediation adapter for AppLovin MAX**, iOS, Objective-C, plus a
test app. Remote: `displayio/AppLovinMediation_iOS`.

- `DIOAdapterAppLovin/DisplayIOMediationAdapter.{h,m}` — **the deliverable**. MAX custom network
  adapter (`ALMediationAdapter` + interstitial / rewarded / ad view protocols). `SDKVersion` and
  `adapterVersion` both return `[DIOController sharedInstance].getSDKVersion`.
  Placement type is checked before the request: ad views accept banner / infeed / interscroller /
  inline (interswipe excluded, as on Android), interstitial and rewarded accept
  `DIOInterstitialPlacement`; a mismatch is `MAAdapterError.invalidConfiguration`. Medium Rectangle
  is unsupported since 4.8.3. Interstitial: only `OnClosed` hides — `OnAdCompleted` fires for display
  interstitials when the close countdown ends (DIOSDK 4.8.3). Rewarded: reward on `OnAdCompleted`.
- `AppLovinMediation/` — test app only (not shipped). SDK key in `AppDelegate.m`, ad unit IDs at the
  top of `ViewController.m`: banner, infeed (`IF`), interstitial, interscroller (`IS`), inline
  (`IL`), rewarded. Feed formats open `InlineViewController`. UIScene life cycle (`SceneDelegate`).
- The published copy of the adapter lives in `~/Desktop/iOSWork/iOSMediationAdapters/AppLovin`
  (SPM product `AppLovin-DIO-Adapter`, with and without Meta). Keep it in sync on release.

## Dependencies & build

- Swift Package Manager only (CocoaPods removed in 4.8.3): `AppLovin-MAX-Swift-Package` 13.7.1
  (product `AppLovinSDK`) and `displayio/DIOSDK` 4.8.3. App target: iOS 15.2.
- Two app targets/schemes with the same sources, so both published variants get tested:

| Scheme | DIOSDK product | Bundle id |
|---|---|---|
| `AppLovinMediation` | `DIOSDK` (brings `FBAudienceNetwork`) | `com.DisplayIO.AppLovinMediation` |
| `AppLovinMediation-NoFAN` | `DIOSDK-WithoutFBAudienceNetwork` | `com.DisplayIO.AppLovinMediation.nofan` |

  A source file added to the app must go into both targets.

```bash
xcodebuild -project AppLovinMediation.xcodeproj -scheme AppLovinMediation \
  -sdk iphonesimulator -configuration Debug -destination 'generic/platform=iOS Simulator' build
xcodebuild -project AppLovinMediation.xcodeproj -scheme AppLovinMediation-NoFAN \
  -sdk iphonesimulator -configuration Debug -destination 'generic/platform=iOS Simulator' build
```

Meta check for the NoFAN build: the `.app` has no `FBAudienceNetwork.framework` and
`otool -L AppLovinMediation-NoFAN.app/AppLovinMediation-NoFAN.debug.dylib` does not list it.

## Things to know

- The test SDK key is rejected by AppLovin (account / app likely suspended), so ad loading through
  MAX cannot be verified at runtime — only that the SDK initializes and the adapter compiles against
  the current MAX API. 4.8.3 was verified by build only: both schemes build for device, the adapter
  class is in both apps, `FBAudienceNetwork` only in the Meta variant.
- The Android counterpart is `~/Desktop/AndroidWork/AppLovinAndroid` — keep event mapping in parity.

## Versions & docs (rules)

- Adapter version is three-part and **always equals the DIO SDK version** it ships with (e.g.
  `4.8.3`); the adapter reports the SDK version, so it follows automatically. It is published from
  `iOSMediationAdapters` (SPM only) together with the other adapters, under one tag.
- On **every** update (SDK bump, fix, feature) update both files in the same change:
  [`CHANGELOG.md`](./CHANGELOG.md) (new section for the version) and this `CLAUDE.md` (versions,
  rules, structure). There is no handoff file: `HANDOFF.md` is gitignored, do not create it.
- Commits: Conventional Commits; **do not add a Co-Authored-By trailer and do not mention Claude
  in commit messages.**

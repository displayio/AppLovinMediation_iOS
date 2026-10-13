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
- `AppLovinMediation/` — test app only (not shipped). SDK key in `AppDelegate.m`, ad unit IDs at the
  top of `ViewController.m`: banner, MREC, infeed (`IF`), interstitial, interscroller (`IS`), inline
  (`IL`), rewarded. Feed formats open `InlineViewController`.
- The published copy of the adapter lives in `~/Desktop/iOSWork/iOSMediationAdapters/AppLovin`
  (`AppLovin-DIO-Adapter.podspec`). Keep it in sync on release.

## Dependencies & build

- CocoaPods: `DIOSDK` 4.8.1 (pulls `FBAudienceNetwork` 6.22.0), `AppLovinSDK` 13.6.4.
- `platform :ios, '15.0'`; the Podfile `post_install` raises every pod target to 15.0 (Xcode 27
  rejects anything lower). App target: iOS 15.2.

```bash
pod install
xcodebuild -workspace AppLovinMediation.xcworkspace -scheme AppLovinMediation \
  -sdk iphonesimulator -configuration Debug -destination 'generic/platform=iOS Simulator' build
```

## Things to know

- The test SDK key is rejected by AppLovin (account / app likely suspended), so ad loading through
  MAX cannot be verified at runtime — only that the SDK initializes and the adapter compiles against
  the current MAX API. See [`HANDOFF.md`](./HANDOFF.md).
- The Android counterpart is `~/Desktop/AndroidWork/AppLovinAndroid` — keep event mapping in parity.

## Versions & docs (rules)

- Adapter version is three-part and **always equals the DIO SDK version** it ships with (e.g.
  `4.8.1`); the adapter reports the SDK version, so it follows automatically. Bump the podspec in
  `iOSMediationAdapters` to the same version on release.
- On **every** update (SDK bump, fix, feature) update all three files in the same change:
  [`CHANGELOG.md`](./CHANGELOG.md) (new section for the version), [`HANDOFF.md`](./HANDOFF.md)
  (current state, open problems, next steps) and this `CLAUDE.md` (versions, rules, structure).
- Commits: Conventional Commits; **do not add a Co-Authored-By trailer and do not mention Claude
  in commit messages.**

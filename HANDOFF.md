# Handoff — Display.io AppLovin MAX adapter, iOS 4.8.1

Status as of 2026-10-13. **Committed, not released.** The publishing copy in
`~/Desktop/iOSWork/iOSMediationAdapters` is synced and prepared for 4.8.1 (podspec, `DIOSDK >= 4.8.1`,
iOS 15.0; lint and SPM build pass) — only the tag and `pod trunk push` remain, see
`iOSMediationAdapters/HANDOFF.md`. Android counterpart:
`~/Desktop/AndroidWork/AppLovinAndroid/HANDOFF.md`.

## What was done

- DIOSDK 4.7.1 → **4.8.1**, AppLovinSDK 12.3.1 → **13.6.4** (Podfile, `pod install`).
- Podfile pinned to iOS 15.0 with a `post_install` hook raising every pod target to 15.0 — Xcode 27
  fails the build on lower targets.
- Adapter code unchanged; it reports the DIO SDK version as its own version, so it is `4.8.1`.

## Verified

- Builds for the simulator against AppLovinSDK 13.6.4 (no API breaks in the adapter).
- Test app launches on the iPhone 17 Pro simulator, "AppLovin SDK Initialized".

## Open problems

- **Ads through MAX cannot be verified.** The test SDK key is rejected by AppLovin (same as on
  Android) — the app / account is likely suspended. A working MAX account with DisplayIO set up as
  a custom network is needed to test load / show / click.

## Next steps

1. Get a working AppLovin test account / SDK key and run all formats.
2. Release (when instructed): tag `4.8.1` in `iOSMediationAdapters` and `pod trunk push` — the
   publishing copy is already synced and bumped.

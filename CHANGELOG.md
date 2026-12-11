# Changelog

## 4.8.3

- DIOSDK 4.8.1 → 4.8.3, AppLovin MAX 13.6.4 → 13.7.1.
- Interstitial: only the close button hides the ad. DIOSDK 4.8.3 reports completion for display interstitials when the close button countdown ends; the adapter used to hide the ad on completion.
- Rewarded grants the reward on completion, display creatives included.
- Ad view formats check the Display.io placement type before the request: banner, infeed, interscroller or inline. Interstitial and rewarded need an interstitial placement. A mismatch fails the load with `invalidConfiguration` (was `internalError` for interstitial and rewarded, and no check at all for ad views).
- Medium Rectangle placements are no longer supported; a MAX MREC uses an infeed placement.
- Test app: CocoaPods removed, dependencies come from Swift Package Manager. Two schemes: `AppLovinMediation` (DIOSDK with Meta Audience Network) and `AppLovinMediation-NoFAN` (DIOSDK-WithoutFBAudienceNetwork). Medium Rect button removed.

## 4.8.1

- DIOSDK 4.7.1 → 4.8.1.
- AppLovinSDK 12.3.1 → 13.6.4, now pinned in the Podfile (was unpinned).
- Pods built for iOS 15.0 (Xcode 27 no longer accepts lower deployment targets).

## 4.7.1

- DIOSDK 4.7.1.

## Earlier

- 4.4.4, 4.4.0, 4.3.4, 4.3.3 — DIOSDK updates; rewarded fix ("fix getting reward").

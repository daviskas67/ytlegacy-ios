# ytlegacy-ios

Objective-C YouTube-style client targeting **iOS 3.0 / ARMv7** with manual reference counting and old UIKit/Foundation APIs. It uses yt2009's default GData V2 Atom XML responses.

## Source

The complete source project is available in the attached ChatGPT file ytlegacy-ios-source.tar.gz. It has not yet been committed into this repository.

## Target

- Minimum OS: iOS 3.0
- Architecture: armv7 only
- Memory management: MRC (ARC disabled)
- Bundle ID: com.daviskas.youtube.ios

Features in the current source: popular feed, Atom XML parsing, search, video details, thumbnails, favorites, and history. GData device authorization, pagination, subscriptions, comments, playlists, and live testing against the server are not implemented. Playback opens the returned stream URL with the system.

**Compatibility note:** Apple's archived iOS code-signing note says targets at iOS 4.2 or lower should include ARMv6 as well as ARMv7. This project intentionally builds ARMv7 only, as requested, so ARMv6-only devices (for example iPhone 2G/3G) are not supported.

## Build toolchain

The build script expects **Xcode 4.2 / 4.2.1 with the iOS 5.0 SDK** and sets IPHONEOS_DEPLOYMENT_TARGET=3.0. Current GitHub-hosted macOS images provide modern Xcode versions rather than Xcode 4.2. The IPA job is therefore opt-in and requires a self-hosted Intel Mac with Xcode 4.2 / 4.2.1, labelled self-hosted, macOS, X64, xcode-4.2.

An old Intel Mac capable of running Xcode 4.2 may be too old for the current GitHub Actions runner agent. This compatibility is not verified. Set repository Actions variable ENABLE_LEGACY_MAC_BUILD=true to enable the job. Manual runs upload an unsigned IPA artifact; a pushed v* tag also creates a Release and attaches the IPA. Until a compatible runner is registered and a build succeeds, there is no IPA or Release asset.

## Status

This is a new classic UIKit implementation, not a byte-for-byte reconstruction of Google's encrypted app. The source passes static plist/project checks but has **not yet been compiled or run on iOS 3 hardware**.

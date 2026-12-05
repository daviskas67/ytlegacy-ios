# ytlegacy-ios

Objective-C YouTube-style client targeting **iOS 3.0 / ARMv7** with manual reference counting and old UIKit/Foundation APIs. It uses yt2009's default GData V2 Atom XML responses.

## Source

The corrected source bundle is provided separately as `ytlegacy-ios-source.tar.gz`. Upload it to the repository root as the same filename to let GitHub Actions inspect and package it. The source archive is not yet committed here.

## Target

- Minimum OS: iOS 3.0
- Architecture: armv7 only
- Memory management: MRC
- Bundle ID: `com.daviskas.youtube.ios`

Features in the current source: popular feed, Atom XML parsing, search, video details, thumbnails, favorites, and history. GData device authorization, pagination, subscriptions, comments, playlists, and live testing against the server are not implemented. Playback opens the returned stream URL with the system.

## Build toolchain

The source build script requires **Xcode 3.2.6 + iOS SDK 4.3**. Xcode 4.2 is not suitable for this target: Apple's Xcode 4 release notes specify a minimum deployment target of iOS 4.3 for that later release. The Xcode 3.2.6 release notes document the older Intel Mac / OS X 10.6.6 environment and the independent deployment-target setting.

Current GitHub-hosted macOS images do not contain this toolchain. The Actions build job is therefore opt-in and requires a self-hosted Intel Mac with Xcode 3.2.6 and the iOS 4.3 SDK, labelled `self-hosted`, `macOS`, `X64`, `xcode-3.2.6`. Compatibility between this vintage OS/toolchain and the current GitHub Actions runner agent is **not verified**.

Set repository Actions variable `ENABLE_LEGACY_MAC_BUILD=true` to enable that job. Manual runs upload an unsigned IPA artifact; a pushed `v*` tag also creates a Release and attaches the IPA. Until a compatible runner is registered and a build succeeds, **there is no IPA or Release asset**.

## Status

This is a new classic UIKit implementation, not a byte-for-byte reconstruction of Google's encrypted app. The source passes static plist/project checks but has **not been compiled or run on iOS 3 hardware**.

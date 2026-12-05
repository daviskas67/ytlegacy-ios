# ytlegacy-ios

Classic Objective-C YouTube-style client for **iOS 3.0 / ARMv7 only**. Manual reference counting is used; ARC is disabled. The network layer uses NSURLConnection and the feed parser consumes yt2009's default GData V2 Atom XML responses.

## Target configuration

- Minimum OS: iOS 3.0
- CPU architecture: armv7 only; no armv6, armv7s, or arm64
- UIRequiredDeviceCapabilities: armv7
- Bundle ID: com.daviskas.youtube.ios
- Memory management: MRC

## Build

The project is built with the same method as Tap-iOS3: Theos + the iPhoneOS 3.1.3 SDK on a modern GitHub Actions macOS runner. The workflow pins Xcode 16.4, Theos, and the SDK source, then creates an **unsigned ARMv7-only IPA**.

A successful build is available under the Actions workflow artifacts as `YouTubeClassic-iOS3-ARMv7-unsigned`. The current verified IPA targets iOS 3.0, contains one thin ARMv7 Mach-O slice, and does not contain ARMv6.

The workflow applies one source compatibility replacement for the older CoreGraphics SDK before compilation. To reproduce the build, use the repository workflow at .github/workflows/build-ipa.yml.

## Current functionality and limits

The app currently provides a popular feed, GData V2 Atom parsing, search, video details, thumbnail loading, favorites, and history. GData device authorization is not implemented, so servers requiring that flow may reject requests. Stream playback is handed to the system.

This is a new classic UIKit implementation, not a byte-for-byte reconstruction of Google's encrypted app. It has not yet been run on physical iOS 3 hardware. Pagination, subscriptions, comments, playlists, and live testing against the configured yt2009 instance remain outstanding.

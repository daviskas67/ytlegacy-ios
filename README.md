# ytlegacy-ios

Classic Objective-C YouTube-style client for **iOS 3.0 / ARMv7 only**. Manual reference counting is used; ARC is disabled. The network layer uses NSURLConnection and the feed parser consumes yt2009's default GData V2 Atom XML responses.

## Target configuration

- Minimum OS: iOS 3.0
- CPU architecture: armv7 only; no armv6, armv7s, or arm64
- UIRequiredDeviceCapabilities: armv7
- Bundle ID: com.daviskas.youtube.ios
- Memory management: MRC

The app currently provides a popular feed, GData V2 Atom parsing, search, video details, thumbnail loading, favorites, and history. GData device authorization is not implemented, so servers requiring that flow may reject requests. Stream playback is handed to the system.

## Source

The complete Xcode project and build scripts are committed in ytlegacy-ios-source.tar.xz at the repository root.

## Build

The project is configured for **Xcode 4.2 / 4.2.1 with the iOS 5.0 SDK**, deployment target 3.0, and armv7 only. On a compatible Intel Mac:

```sh
tar -xJf ytlegacy-ios-source.tar.xz
cd ytlegacy-ios-source
./scripts/check-legacy-config.sh
./build-unsigned-ipa.sh
```

The build script verifies Xcode, builds an unsigned device app, checks that the executable contains armv7 and not armv6, then packages Payload/YouTube.app into YouTube-Classic-unsigned.ipa.

GitHub Actions has passed the source/configuration check for this archive. The actual IPA job is opt-in and requires a self-hosted Intel Mac runner labelled self-hosted, macOS, X64, xcode-4.2, with the old toolchain installed. Compatibility of the current Actions runner agent with such an old macOS host is not verified. Set the repository Actions variable ENABLE_LEGACY_MAC_BUILD=true to enable that job. No IPA has been built yet.

## Limitations

This is a new classic UIKit implementation, not a byte-for-byte reconstruction of Google's encrypted app. GData device authorization, pagination, subscriptions, comments, playlists, and live testing against the configured yt2009 instance remain outstanding. The code has not been run on iOS 3 hardware.

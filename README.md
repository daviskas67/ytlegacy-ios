# ytlegacy-ios

An Objective-C YouTube-style client targeting **iOS 3.0 / ARMv7**. The project uses manual reference counting and older UIKit/Foundation APIs. It speaks the default **yt2009 GData V2 Atom XML** endpoints (not JSON).

## Source

The complete Xcode project and build scripts are in [`ytlegacy-ios-source.tar.gz`](ytlegacy-ios-source.tar.gz). Extract it to inspect the project. Its internal `README.md` documents the API routes, current feature scope, and local build command.

## Build target

- Minimum OS: iOS 3.0
- Architecture: armv7 only (ARMv6 devices are not supported)
- Objective-C memory management: MRC; ARC disabled
- Bundle ID: `com.daviskas.youtube.ios`

The app currently includes a popular feed, GData V2 Atom parser, search, video details, thumbnail loading, favorites, and history. GData device authorization is not implemented yet, so instances that enforce mobile-client authorization may reject feed requests. Playback opens the returned `media:content` URL through the OS; the app does not embed a modern AVPlayer.

## GitHub Actions

The workflow always runs a source/configuration check on a hosted Ubuntu runner. An actual IPA build is **opt-in**: set the repository Actions variable `ENABLE_LEGACY_MAC_BUILD` to `true` and register a compatible self-hosted Intel Mac runner with labels `self-hosted`, `macOS`, `X64`, and `xcode-4.2`.

The build script requires Xcode 4.2 or 4.2.1 to preserve the iOS 3.0 deployment target and 32-bit ARMv7 output. Current GitHub-hosted macOS images do not provide this legacy toolchain. A self-hosted runner must contain that Xcode version and must also be able to run the current GitHub Actions runner agent; a stock Snow Leopard/Lion machine may not satisfy the latter requirement. This runner setup is **not verified**. Until it is configured and an Actions build succeeds, no IPA or Release asset exists.

When enabled, manual workflow runs upload an unsigned IPA as an Actions artifact. Pushing a `v*` tag also creates a GitHub Release and attaches the unsigned IPA. The IPA is not signed for installation on a stock device.

## Important limitations

This is a new classic UIKit implementation, not a byte-for-byte reconstruction of Google's encrypted original client. The source has passed static project/plist checks, but has **not yet been compiled or run on iOS 3 hardware**. Full GData device authorization, pagination, subscriptions, comments, playlists, and live testing against the configured yt2009 instance remain outstanding.

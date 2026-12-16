# truevariant-ios-sdk (binary distribution)

This repo exists only to host `TrueVariantSDK.xcframework.zip` release assets
for `Package.swift`'s `binaryTarget` in
[`truevarient/truevariant`](https://github.com/truevarient/truevariant)'s
`packages/truevariant-ios-sdk`.

The real source lives in that monorepo (`packages/truevariant-ios-sdk/TrueVariantSDK`);
this repo is not itself a source checkout. The CocoaPods distribution
(`TrueVariant-iOS-SDK.podspec`) already compiles that source directly and
does not depend on anything here — this repo is needed only because SPM's
`binaryTarget` requires a URL to download from, and the SDK's local source
can't be used as an SPM source target (mixed Objective-C/Swift target with
a hand-written framework module map built for binary/CocoaPods distribution,
plus per-platform file selection SPM's target model doesn't support
directly).

## Releasing a new version

From `packages/truevariant-ios-sdk/Example` in the monorepo (CocoaPods
already set up there with `use_frameworks!`):

```sh
xcodebuild build -workspace TrueVariantExample.xcworkspace -scheme "TrueVariant-iOS-SDK" \
  -sdk iphonesimulator -configuration Release -derivedDataPath /tmp/build \
  CODE_SIGNING_ALLOWED=NO BUILD_LIBRARY_FOR_DISTRIBUTION=YES

xcodebuild build -workspace TrueVariantExample.xcworkspace -scheme "TrueVariant-iOS-SDK" \
  -sdk iphoneos -configuration Release -derivedDataPath /tmp/build \
  CODE_SIGNING_ALLOWED=NO BUILD_LIBRARY_FOR_DISTRIBUTION=YES

xcodebuild -create-xcframework \
  -framework /tmp/build/Build/Products/Release-iphoneos/TrueVariant-iOS-SDK/TrueVariantSDK.framework \
  -debug-symbols /tmp/build/Build/Products/Release-iphoneos/TrueVariant-iOS-SDK/TrueVariantSDK.framework.dSYM \
  -framework /tmp/build/Build/Products/Release-iphonesimulator/TrueVariant-iOS-SDK/TrueVariantSDK.framework \
  -debug-symbols /tmp/build/Build/Products/Release-iphonesimulator/TrueVariant-iOS-SDK/TrueVariantSDK.framework.dSYM \
  -output TrueVariantSDK.xcframework

ditto -c -k --sequesterRsrc --keepParent TrueVariantSDK.xcframework TrueVariantSDK.xcframework.zip
swift package compute-checksum TrueVariantSDK.xcframework.zip
```

Then publish a GitHub release here with `TrueVariantSDK.xcframework.zip` as
an asset, and update the `url`/`checksum` in the monorepo's `Package.swift`
to point at it.

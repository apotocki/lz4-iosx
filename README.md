
## LZ4 1.12.0 for Apple Platforms

> **LZ4 is now available through [otok](https://otok-dev.github.io/)**, which builds it from source on your machine for the platforms of your app: see [Using otok](https://github.com/apotocki/lz4-iosx/blob/master/README.md#using-otok-recommended) in the `master` branch. otok provides the current versions of LZ4; this branch keeps the build scripts of LZ4 1.12.0.

This branch contains build scripts for producing the liblz4 static library packaged as an XCFramework for Apple platforms, based on the **upstream LZ4 1.12.0 release**.

The LZ4 source code is fetched from the official upstream repository:

[https://github.com/lz4/lz4](https://github.com/lz4/lz4)

using the corresponding upstream tag `v1.12.0`.

---

## Supported Platforms

liblz4 is built for:

* iOS / iOS Simulator
* watchOS / watchOS Simulator
* tvOS / tvOS Simulator
* visionOS / visionOS Simulator
* macOS
* Mac Catalyst

Both Intel (`x86_64`) and Apple Silicon (`arm64`) architectures are supported where applicable.

---

## Prerequisites

1. **Install Xcode**
   Xcode is required because `xcodebuild` is used to create XCFrameworks.

2. **Verify Xcode Developer Directory**
   The `xcode-select -p` command must point to the Xcode developer directory (for example `/Applications/Xcode.app/Contents/Developer`).
   If it points to the Command Line Tools directory, reset it using one of the following commands:

   ```bash
   sudo xcode-select --reset
   ```
   or

   ```bash
   sudo xcode-select -s /Applications/Xcode.app/Contents/Developer
   ```

3. **Install CMake**
   CMake 3.20 or newer is required (for example `brew install cmake`).

4. **Install Required SDKs**
   To build for tvOS, watchOS, visionOS, and their simulators, make sure the corresponding SDKs are installed in:

   ```
   /Applications/Xcode.app/Contents/Developer/Platforms
   ```

---

## Build Manually

```bash
# clone the repository at the required LZ4 version
git clone -b 1.12.0 https://github.com/apotocki/lz4-iosx

# build libraries
cd lz4-iosx
scripts/build.sh

# build artifacts will be located in the `frameworks` directory
```

---

## Selecting Platforms and Architectures

Running `build.sh` without arguments builds the XCFramework for iOS, macOS, and Catalyst. If the corresponding SDKs are installed, it also builds for watchOS, tvOS, visionOS, and all available simulators.

The simulator architecture (`arm64` or `x86_64`) is selected automatically based on the host system.

To build a specific set of platforms and architectures, use the `-p` option. For example:

```bash
scripts/build.sh -p=ios,iossim-x86_64
# builds the XCFramework only for iOS devices and iOS Simulator (x86_64)
```

Supported values for the `-p` option:

```text
macosx,macosx-arm64,macosx-x86_64,macosx-both,
ios,iossim,iossim-arm64,iossim-x86_64,iossim-both,
catalyst,catalyst-arm64,catalyst-x86_64,catalyst-both,
xros,xrossim,xrossim-arm64,xrossim-x86_64,xrossim-both,
tvos,tvossim,tvossim-arm64,tvossim-x86_64,tvossim-both,
watchos,watchossim,watchossim-arm64,watchossim-x86_64,watchossim-both
```

The `-both` suffix builds for both `arm64` and `x86_64` architectures. Platform names without an architecture suffix (for example `macosx`, `iossim`) build only for the current host architecture.

---

## Rebuild Option

To force a clean rebuild without reusing artifacts from previous builds, use the `--rebuild` option:

```bash
scripts/build.sh -p=ios,iossim-x86_64 --rebuild
```

---

## Build Using CocoaPods

Add the following to your `Podfile`:

```ruby
use_frameworks!
pod 'lz4-iosx', '~> 1.12.0', :source => 'https://github.com/apotocki/cocoapods-specs.git'
# or pin to a specific tag
# tags are formatted as <lz4_version>.<package_patch>, e.g. 1.12.0.0
# pod 'lz4-iosx', :git => 'https://github.com/apotocki/lz4-iosx', :tag => '1.12.0.0'
```

New versions are published to the [apotocki/cocoapods-specs](https://github.com/apotocki/cocoapods-specs) spec repo, because CocoaPods Trunk becomes read-only on December 2, 2026; `:source` makes CocoaPods take the pod from there.

Then install the dependency:

```bash
pod install --verbose
```

---

## Support

Support is provided via **GitHub Issues**.

When reporting a problem, please include:

* LZ4 version: 1.12.0
* Target platform(s)
* Build command and environment details

---

## License

This repository contains build scripts for LZ4.

Precompiled artifacts published via GitHub Releases are subject to the upstream LZ4 license terms: the LZ4 library is distributed under the BSD 2-Clause license.

---

## As an advertisement…

Please check out my applications:

<table align="center" border="0" cellspacing="0" cellpadding="0">
  <tr>
    <td>
      <a href="https://apps.apple.com/us/app/otok-hex-hex-editor/id1620963302">
        <img src="https://is1-ssl.mzstatic.com/image/thumb/Purple221/v4/6a/93/54/6a9354b8-3046-8e7c-7459-ba0a27920013/AppIcon-0-0-1x_U007epad-0-1-0-85-220.png/140x140bb.png" width="70" />
      </a>
    </td>
    <td>
      <b>Otok Hex</b> &mdash; Hex Editor<br />
      <a href="https://apps.apple.com/us/app/otok-hex-hex-editor/id1620963302">App Store</a> (iPhone, iPad) &middot; <a href="https://play.google.com/store/apps/details?id=com.potohex">Google Play</a> (Android)
    </td>
  </tr>
</table>

Otok Hex (formerly PotoHEX) is a hex editor for iPhone and iPad: view and edit any file byte by byte next to its text in the encoding you choose, and run checksums, hashes, encoders, ciphers and compressors on any part of it. On Android it lets you inspect any file's bytes in hex and text, with Wi-Fi access to the files from your PC.

If you find this project useful, you can support my open-source work by trying Otok Hex on the [App Store](https://apps.apple.com/us/app/otok-hex-hex-editor/id1620963302) or [Google Play](https://play.google.com/store/apps/details?id=com.potohex).

---

Feedback is welcome!

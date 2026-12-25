# lz4-iosx

> **Now available through [otok](https://otok-dev.github.io/).** otok builds liblz4 from source on your machine, for the platforms of your app, and hands the result to Xcode as a local Swift package: see [Using otok](#using-otok-recommended). The build scripts and the CocoaPods pod described below remain available.

## Overview

`lz4-iosx` is a build and distribution project that produces the **liblz4 static library packaged as an XCFramework** for Apple platforms.

This repository **does not contain LZ4 source code**. The source code is fetched from the official upstream repository:

[https://github.com/lz4/lz4](https://github.com/lz4/lz4)

using the corresponding upstream tag (for example `v1.12.0`).

---

## Supported LZ4 Versions

Supported LZ4 1.12.x upstream versions: [1.12.0](https://github.com/apotocki/lz4-iosx/tree/1.12.0)

Supported LZ4 1.11.x upstream versions: [1.11.1](https://github.com/apotocki/lz4-iosx/tree/1.11.1), [1.11.0](https://github.com/apotocki/lz4-iosx/tree/1.11.0)

Supported LZ4 1.10.x upstream versions: [1.10.0](https://github.com/apotocki/lz4-iosx/tree/1.10.0)

Supported LZ4 1.9.x upstream versions: [1.9.4](https://github.com/apotocki/lz4-iosx/tree/1.9.4)


Use the appropriate **Git tag or branch** to select the desired LZ4 version.

### Versioning Policy

Branches correspond to official LZ4 versions.
Tags use the format `<lz4_version>.<package_patch>` (e.g. `1.12.0.0`), where `package_patch` is this repository’s packaging/build revision for that upstream version.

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

## Using otok (recommended)

[otok](https://otok-dev.github.io/) builds liblz4 from source on your machine, with your Xcode, for the platforms and deployment versions of your app, and gives the result to Xcode as a local Swift package of XCFrameworks. Install it (`brew install otok-dev/tap/otok`) and put an `otok.toml` next to your Xcode project:

```toml
[otok]
format = 1

[apple]
platforms = ["ios", "iossim", "macosx"]
deployment = { ios = "16.0", macos = "13.0" }

[deps.lz4]
recipe = "apotocki/lz4"
version = "~> 1.11"
```

```bash
otok install
```

Then add the `Otok` directory to your app in Xcode (**File → Add Package Dependencies… → Add Local…**) and add the product `LZ4` to your target.

- The privacy manifest of liblz4 comes with the product.
- `platforms` takes `ios`, `iossim`, `macosx`, `catalyst`, `tvos`, `tvossim`, `watchos`, `watchossim`, `xros`, `xrossim`; `deployment` gives the minimum OS versions (`ios`, `macos`, `catalyst`, `tvos`, `watchos`, `visionos`) and is required for every platform built.
- `otok.lock` pins the versions, the recipes and the sources by their hashes: commit it with `otok.toml`. `Otok/` is generated: add it to `.gitignore`.
- The same recipe builds LZ4 for Android, Windows and Linux too. Its versions and options are in the [catalog](https://otok-dev.github.io/index/recipes/apotocki/lz4/) (or `otok info apotocki/lz4`); moving from the pod is described in [Coming from CocoaPods](https://otok-dev.github.io/start/from-cocoapods/).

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
# clone the repository
git clone https://github.com/apotocki/lz4-iosx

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
# pod 'lz4-iosx', :git => 'https://github.com/apotocki/lz4-iosx', :tag => '1.12.0.0'
```

New versions are published to the [apotocki/cocoapods-specs](https://github.com/apotocki/cocoapods-specs) spec repo, because CocoaPods Trunk becomes read-only on December 2, 2026; `:source` makes CocoaPods take the pod from there.

Then install the dependency:

```bash
pod install --verbose
```

---

## Contributions

Build outputs in this repository are generated from internal templates, so pull requests that directly modify generated files cannot be accepted. Please use **GitHub Issues** to report build problems or discuss changes, and include the LZ4 version, target platform(s), and build command.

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

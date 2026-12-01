![Swift Package Manager](https://img.shields.io/badge/Swift_Package_Manager-compatible-orange)

# Anyline (Swift Package)

Swift Package for the [Anyline SDK for iOS](https://documentation.anyline.com/ios-sdk-component/latest/): scanning and OCR for iOS apps.

You can add the Anyline iOS SDK to your project with Swift Package Manager or a [local copy](https://documentation.anyline.com/ios-sdk-component/latest/getting-started.html#local-copy). Swift Package Manager is the recommended method.

## Getting Started

In Xcode, choose **File → Add Package Dependencies…**, enter the package URL, and pick a version:

```
https://github.com/Anyline/anyline-ocr-spm-module.git
```

If you are a framework author depending on the Anyline SDK, add it to your `Package.swift`:

```swift
dependencies: [
    .package(url: "https://github.com/Anyline/anyline-ocr-spm-module.git", from: "57.0.0")
]
```

Each SDK release is published here as a Git tag, so you can pin an exact version or use a range. See Apple's guide to [adding package dependencies](https://developer.apple.com/documentation/xcode/adding-package-dependencies-to-your-app) for the general workflow.

Full integration instructions, configuration reference and release notes are in the [Anyline iOS SDK documentation](https://documentation.anyline.com/ios-sdk-component/latest/getting-started.html).

## Requirements

- iOS 15.0 or later.
- The iOS Simulator requires a Mac with Apple silicon. The binary ships an `ios-arm64` (device) and an `ios-arm64-simulator` slice; there is no x86_64 simulator slice.
- A valid Anyline license key. See [Getting Started](https://documentation.anyline.com/ios-sdk-component/latest/getting-started.html) for how to obtain and install one.

## Get Help

We don't actively monitor GitHub Issues. If something is missing, you need support, or you'd like to give feedback, please reach out via [support.anyline.com](https://support.anyline.com). You may find what you need in the Knowledge Base, or you can open a Support Ticket for more specific enquiries.

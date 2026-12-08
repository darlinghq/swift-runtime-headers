# swift-runtime-headers

The C and C++ headers of the Swift runtime that Darling needs to build OpenAttributeGraph and
OpenRenderBox (the support libraries of SwiftUI.framework, see `overlays/OpenSwiftUI` in
darling-swift). The Swift toolchain that builds Darling runs on Linux and does not ship them in the
form the macOS libraries need.

This is a subset of the `swiftlang/swift` repository, unmodified, with the same paths:

- Source: <https://github.com/swiftlang/swift>, tag `swift-6.3.3-RELEASE`, commit
  `064859e41d68596f486c5d724401cb370f260409`.
- Directories: `include/swift/{ABI,Basic,Demangling,RemoteInspection,Runtime,Threading}`,
  `include/swift/Strings.h`, `include/swift/AST/{Ownership.h,ReferenceStorage.def}`,
  `stdlib/include`, `stdlib/public/SwiftShims`, and `stdlib/public/runtime/MetadataAllocatorTags.def`.
  `CMakeLists.txt` files were left out.
- Licence: Apache License 2.0 with the Runtime Library Exception, `LICENSE.txt` (the file of the
  Swift repository at that tag).

A header is in the subset because a compile of the SwiftUI support libraries includes it; to move to
another Swift release, copy the same paths from that tag, build, and add what the compiler reports
missing.

---
name: spm-bundle-module-fix
description: >
  Fixes the missing Bundle.module synthesization in Swift Package Manager targets.
  Use this skill whenever: a Swift file uses `bundle: .module` and the build fails
  with an error like "type 'Bundle' has no member 'module'", or a user says SPM
  is not generating Bundle.module, or a target uses NSLocalizedString/Image/Color
  with bundle: .module but no resources are declared. This is a very common SPM
  gotcha and you should use this skill proactively when you see it.
---

# Fix: SPM not synthesizing Bundle.module

## Why this happens

SPM only generates the `Bundle.module` accessor (in a synthesized `resource_bundle_accessor.swift`) when at least one resource is declared for the target. If a Swift file uses `bundle: .module` — typically via `NSLocalizedString`, `Image`, or `Color` init — but `Package.swift` has no `resources:` entry, the build fails with:

```
error: type 'Bundle' has no member 'module'
```

## Fix

Two changes are needed:

### 1. Find the target's source directory

Read `Package.swift` and locate the target that owns the failing file. The source directory is either:
- Explicit: the `path:` parameter on the target
- Implicit: `Sources/{TargetName}/` — or, if that doesn't exist and there's only one directory under `Sources/`, SPM uses that directory

### 2. Create `Localizable.strings` inside a new `en.lproj`

```
{SourceDir}/Resources/en.lproj/Localizable.strings
```

SPM requires at least one actual file — an empty directory alone is not enough. Create the file with this exact content:

```
/* Currently empty to make SPM synthesize Bundle.module for use in NSLocalizedString(:bundle:comment:) */

```

(One comment line, followed by one blank line.)

### 3. Add `resources:` to the target in `Package.swift`

```swift
.target(
    name: "YourTarget",
    dependencies: [...],
    resources: [
        .process("Resources")
    ]
),
```

Use `.process("Resources")` (not `.copy`). `.process` lets SPM handle localization correctly.

## Checklist

- [ ] `Package.swift` has `defaultLocalization:` set (e.g. `defaultLocalization: "en"`) — if missing, add it to the `Package(...)` init alongside the platforms
- [ ] `resources: [.process("Resources")]` added to the correct target
- [ ] `Sources/{TargetDir}/Resources/en.lproj/Localizable.strings` exists with the comment content
- [ ] No existing `Resources` folder conflict with other targets in the same package

## Example

```
Packages/MyFeature/
├── Package.swift          ← add resources: [.process("Resources")] to target
└── Sources/
    └── MyFeature/
        └── Resources/
            └── en.lproj/
                └── Localizable.strings   ← comment-only file
```

When you later want to add actual localized strings, drop a `Localizable.strings` with content into each `{locale}.lproj/` folder — no Package.swift change needed.

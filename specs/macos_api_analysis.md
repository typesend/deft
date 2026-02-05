# macOS Launch Services API Analysis

Based on analysis of SwiftDefaultApps source code.

## Key APIs Used

### Private/Undocumented APIs (via `@_silgen_name`)

```swift
@_silgen_name("_LSCopySchemesAndHandlerURLs")
func LSCopySchemesAndHandlerURLs(_: UnsafeMutablePointer<NSArray?>, _: UnsafeMutablePointer<NSMutableArray?>) -> OSStatus

@_silgen_name("_LSCopyAllApplicationURLs")
func LSCopyAllApplicationURLs(_: UnsafeMutablePointer<NSMutableArray?>) -> OSStatus

@_silgen_name("_UTCopyDeclaredTypeIdentifiers")
func UTCopyDeclaredTypeIdentifiers() -> NSArray
```

These are private C functions in the LaunchServices framework accessed via symbol name.

### Public Launch Services APIs

**For UTIs (Uniform Type Identifiers):**
```swift
// Get default handler for a UTI
LSCopyDefaultRoleHandlerForContentType(uti as CFString, LSRolesMask) -> CFString?

// Get ALL handlers registered for a UTI
LSCopyAllRoleHandlersForContentType(uti as CFString, LSRolesMask) -> CFArray?

// Set default handler for a UTI
LSSetDefaultRoleHandlerForContentType(uti as CFString, LSRolesMask, bundleID as CFString) -> OSStatus
```

**For URL Schemes:**
```swift
// Get default handler for URL scheme
LSCopyDefaultHandlerForURLScheme(scheme as CFString) -> CFString?

// Get all handlers for URL scheme
LSCopyAllHandlersForURLScheme(scheme as CFString) -> CFArray?

// Set default handler for URL scheme
LSSetDefaultHandlerForURLScheme(scheme as CFString, bundleID as CFString) -> OSStatus
```

**For UTI utilities:**
```swift
// Get file extensions for a UTI
UTTypeCopyAllTagsWithClass(uti as CFString, kUTTagClassFilenameExtension) -> CFArray?

// Check if UTI conforms to another
UTTypeConformsTo(uti as CFString, conformsTo as CFString) -> Bool

// Create UTI from file extension
UTTypeCreatePreferredIdentifierForTag(kUTTagClassFilenameExtension, ext as CFString, conformingTo) -> CFString?

// Check if UTI is dynamic (system-generated, not declared)
UTTypeIsDynamic(uti as CFString) -> Bool
```

**For app lookups:**
```swift
// Get app URLs for bundle ID
LSCopyApplicationURLsForBundleIdentifier(bundleID as CFString, nil) -> CFArray?

// NSWorkspace helpers
NSWorkspace.shared.urlForApplication(withBundleIdentifier:) -> URL?
NSWorkspace.shared.absolutePathForApplication(withBundleIdentifier:) -> String?
NSWorkspace.shared.fullPath(forApplication:) -> String?  // by name
```

## LSRolesMask

Roles define how an app interacts with a file type:
- `.viewer` - can view/open
- `.editor` - can edit
- `.shell` - shell handler
- `.all` - all roles

## Error Codes

```swift
kLSApplicationNotFoundErr = -10814
kLSNotAnApplicationErr = -10811
kLSUnknownErr = -10810
kLSApplicationDeletedErr = -10660
kLSIncompatibleSystemVersionErr = -10825
kLSServerCommunicationErr = -10822
errSecInvalidBundleInfo = -67857
kURLUnsupportedSchemeError = -30774
```

## Implementation Flow

### Getting all UTIs and handlers
1. Call private `_UTCopyDeclaredTypeIdentifiers()` to get all known UTIs
2. Filter to only `public.item` or `public.content` conforming types
3. For each, call `LSCopyDefaultRoleHandlerForContentType()` to get handler

### Setting a handler
1. Validate app exists via `LSCopyApplicationURLsForBundleIdentifier()`
2. Accept bundle ID, path, URL, or app name as input
3. Resolve to bundle ID
4. Call `LSSetDefaultRoleHandlerForContentType()` or `LSSetDefaultHandlerForURLScheme()`

## Rust FFI Implications

For Rust, we need to:
1. Link against `CoreServices.framework`
2. Use `core-foundation` crate for CF types
3. Declare the C functions with proper signatures
4. Handle `CFString` ↔ Rust `String` conversion
5. Handle `OSStatus` error codes

Private symbols (`_LS*`, `_UT*`) can be accessed via:
- `dlsym()` at runtime
- Direct linking (may break across macOS versions)

The public `LS*` and `UT*` functions are stable API.

## File Locations

App bundle info comes from:
- `Info.plist` → `CFBundleURLTypes` (URL schemes)
- `Info.plist` → `CFBundleDocumentTypes` (UTIs/extensions)
- `CFBundlePackageType` must be `"APPL"`

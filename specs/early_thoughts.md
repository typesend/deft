# Early Research

## macOS: How File Associations Work

### Storage Mechanism
macOS uses **Launch Services** (`lsd` daemon) to manage file type → app associations. The database is stored in an opaque binary format at:
```
/var/folders/.../com.apple.LaunchServices-*.csstore
```

The old readable plists (`~/Library/Preferences/LSApplications`) are gone. Apple now hides the database intentionally.

### CLI Tools Available

| Tool | Status | Purpose |
|------|--------|---------|
| `lsregister` | Built-in (undocumented) | Dump/rebuild the LS database |
| `duti` | Unsupported since 2012 | Read/write associations |
| `swda` (SwiftDefaultApps) | Active | Modern replacement, full-featured |
| `lsappinfo` | Built-in (documented) | Query running apps |

**swda** is currently the best option. It provides:
```bash
swda getUTIs                    # List all UTIs and handlers
swda getHandler --UTI public.html
swda setHandler --UTI public.html --app com.google.Chrome
```

The `lsregister` path on modern macOS:
```
/System/Library/Frameworks/CoreServices.framework/Versions/A/Frameworks/LaunchServices.framework/Versions/A/Support/lsregister
```

### Reading Current Associations
You can use the Launch Services C API from Swift/ObjC:
- `LSCopyDefaultHandlerForURLScheme()` - deprecated but may still work
- `NSWorkspace.shared.urlForApplication(toOpen:)` - the surviving AppKit API

Or shell out to `swda getUTIs` / `swda getHandler`.

## Detecting App Install / Association Changes

**Bad news**: There's no official notification API for "file handler changed" events.

### Workarounds:
1. **Watch `/Applications`** with FSEvents for app installs/removals
2. **Poll the Launch Services database** periodically using `swda getUTIs` and diff against a baseline
3. **Watch the csstore file** - but its location is dynamic per-user and not stable

The FSEvents API or tools like `fswatch` can monitor directories, but you won't get a direct "association changed" event—you'll need to detect app changes and re-query.

## Cross-Platform Reality Check

| Platform | Mechanism | CLI Tool |
|----------|-----------|----------|
| **macOS** | Launch Services + UTIs | `swda`, `lsregister` |
| **Linux** | XDG MIME + `.desktop` files | `xdg-mime`, `xdg-open` |
| **Windows** | Registry (`HKEY_CLASSES_ROOT`) | `assoc`, `ftype`, PowerShell |

### The Hard Truth
**There is no unified cross-platform abstraction** for file associations. Each OS has fundamentally different:
- Storage formats (binary DB vs text files vs registry)
- Concepts (UTIs vs MIME types vs extensions)
- APIs (completely different)

### Cross-Platform Strategy

Platform-abstraction layer:

```
┌─────────────────────────────────────┐
│     deft CLI                        │
├─────────────────────────────────────┤
│    Unified Interface                │
│  - list_associations()              │
│  - get_handler(file_type)           │
│  - set_handler(file_type, app)      │
│  - watch_changes() -> events        │
├───────────┬───────────┬─────────────┤
│  macOS    │  Linux    │  Windows    │
│  backend  │  backend  │  backend    │
│  (swda/   │  (xdg-    │  (registry) │
│   LS API) │   mime)   │             │
└───────────┴───────────┴─────────────┘
```

## Recommendations

1. **Start macOS-only** with `swda` as your backend—it's well-maintained and full-featured
2. **For change detection**: Use FSEvents to watch `/Applications` + periodic polling of `swda getUTIs`
3. **For cross-platform**: Plan for 3 separate backends behind a common interface—there's no shortcut
4. **Language choice**: Rust or Go both work well; Rust has good FFI for calling macOS APIs directly if needed

## Sources

- https://eclecticlight.co/2025/03/27/controlling-launchservices-in-macos-sequoia/
- https://eclecticlight.co/2024/04/10/how-macos-opens-a-file-in-the-correct-app/
- https://github.com/Lord-Kamina/SwiftDefaultApps
- https://eclecticlight.co/2017/08/11/launch-services-database-problems-correcting-and-rebuilding/
- https://github.com/emcrisostomo/fswatch
- https://developer.apple.com/documentation/coreservices/file_system_events
- https://rderik.com/blog/managing-uti-and-url-schemes-via-launch-services-api-from-swift/

# UTI - Uniform Type Identifier

Apple's system for identifying file/data types. It's a reverse-DNS string like:

```
public.plain-text
public.html
public.jpeg
com.adobe.pdf
com.microsoft.word.doc
org.gnu.gnu-zip-archive
```

## Why not just file extensions?

| Extension | Problem |
|-----------|---------|
| `.txt` | Could be plain text, could be markdown, could be CSV |
| `.doc` | Old Word format vs just "document" |
| (none) | Unix executables have no extension |

UTIs solve this with a **hierarchy**:

```
public.data
└── public.content
    └── public.text
        └── public.plain-text
            └── public.utf8-plain-text
        └── public.html
        └── public.xml
            └── com.apple.property-list
```

A handler for `public.text` can open anything that *conforms to* text.

## UTI → Extension mapping

One UTI can map to multiple extensions:
- `public.jpeg` → `.jpg`, `.jpeg`
- `public.html` → `.html`, `.htm`

And an extension can sometimes map to multiple UTIs (ambiguity).

## Where they're declared

1. **System UTIs** - built into macOS (`public.*`)
2. **App-declared UTIs** - in app's `Info.plist` under `UTExportedTypeDeclarations` or `UTImportedTypeDeclarations`

## The System UTI Catalog

The private API `_UTCopyDeclaredTypeIdentifiers()` returns all UTIs the system knows about.

**What it includes:**
- System UTIs (`public.*`, `com.apple.*`)
- UTIs declared by installed apps in their `Info.plist`

**What it's NOT:**
- It's not a list of "associations" - just type declarations
- You query handlers separately per-UTI

**The flow to get all associations:**
```swift
// 1. Get all known UTIs
let UTIs = UTCopyDeclaredTypeIdentifiers() as! [String]

// 2. Filter to file/content types (ignore devices, etc.)
let filtered = UTIs.filter {
    UTTypeConformsTo($0, "public.item") || UTTypeConformsTo($0, "public.content")
}

// 3. For each, look up handler
for uti in filtered {
    let handler = LSCopyDefaultRoleHandlerForContentType(uti, roles)
    // handler is nil if nothing registered
}
```

**So the "index" is really two things:**
1. UTI declarations (from system + all installed apps)
2. Handler registrations (queried separately per-UTI)

When you install an app that declares new UTIs in its `Info.plist`, those get added to the system catalog after Launch Services scans the app.

## References

**Official Apple docs:**
- [System-Declared Uniform Type Identifiers](https://developer.apple.com/documentation/uniformtypeidentifiers/system-declared-uniform-type-identifiers) - complete list of built-in UTIs
- [Uniform Type Identifiers Framework](https://developer.apple.com/documentation/uniformtypeidentifiers) - modern Swift/ObjC API
- [UTI Concepts (Archive)](https://developer.apple.com/library/archive/documentation/FileManagement/Conceptual/understanding_utis/understand_utis_conc/understand_utis_conc.html) - explains hierarchy/conformance

**Inspect UTIs locally:**
```bash
mdls -name kMDItemContentType /path/to/file      # Get file's UTI
mdls -name kMDItemContentTypeTree /path/to/file  # Get full conformance hierarchy
```

Example:
```bash
$ mdls -name kMDItemContentTypeTree ~/some.pdf
kMDItemContentTypeTree = (
    "com.adobe.pdf",
    "public.data",
    "public.item",
    "public.composite-content",
    "public.content"
)
```

## For deft

We care about UTIs because that's what Launch Services actually uses internally. File extensions get converted to UTIs, then the handler lookup happens on the UTI.

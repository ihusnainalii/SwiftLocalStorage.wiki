**SwiftLocalStorage** persists your existing `Codable` DTOs through SwiftData, with no `@Model` classes.
Your API models stay the single source of truth: no mirrored entity layer, no mapping code, and no
SwiftData types in your domain.

Zero dependencies • Swift 6 strict concurrency • iOS 17+, macOS 14+, tvOS 17+, watchOS 10+, visionOS 1+

## Install

```swift
dependencies: [
    .package(url: "https://github.com/ihusnainalii/SwiftLocalStorage.git", from: "1.1.0"),
]
```

In Xcode: **File ▸ Add Package Dependencies…**, paste the repository URL and choose **Up to Next Major Version**.

## Thirty-second tour

```swift
import SwiftLocalStorage

struct User: Codable, Identifiable, Sendable {
    let id: Int
    var name: String
    var role: String
}

let storage = try LocalStorage()

try await storage.save(User(id: 1, name: "Ada", role: "admin"), expiration: .hours(1))
let ada   = try await storage.fetch(User.self, id: 1)
let users = try await storage.fetch(User.self, options: FetchOptions(sort: .newestFirst, limit: 20))

for try await users in storage.updates(of: User.self) {     // live query for SwiftUI
    print(users.count)
}
```

## What you get

| Feature | Page |
|---|---|
| Entity CRUD, key-value entries, cache expiration, metadata, repositories | [Getting Started](Getting-Started) |
| Sorting, paging, closure filters, batched iteration | [Querying](Querying) |
| Up to three indexed fields per type, in-store filters (`equals`, ranges, `hasPrefix`, `oneOf`), ordering, counts, pages, live indexed queries | [Indexed Fields](Indexed-Fields) |
| Typed change feeds and coalescing live queries | [Observing Changes](Observing-Changes) |
| Versioned DTOs with typed or raw-JSON migration steps | [Migrating Stored DTOs](Migrating-Stored-DTOs) |
| In-memory stores and clock injection for tests and previews | [Testing](Testing) |
| What 1.x promises | [API Stability](API-Stability) |
| Timings on real hardware | [Benchmarks](Benchmarks) |
| Moving between versions | [Upgrading](Upgrading) |
| Questions and known limitations | [FAQ](FAQ) |

## More

- [README](https://github.com/ihusnainalii/SwiftLocalStorage#readme): the full guide, including a complete worked example.
- [Releases](https://github.com/ihusnainalii/SwiftLocalStorage/releases) and [CHANGELOG](https://github.com/ihusnainalii/SwiftLocalStorage/blob/main/CHANGELOG.md).
- DocC: each release attaches a static documentation archive.
- [Contributing](https://github.com/ihusnainalii/SwiftLocalStorage/blob/main/CONTRIBUTING.md) • [Security policy](https://github.com/ihusnainalii/SwiftLocalStorage/blob/main/SECURITY.md) • [Discussions](https://github.com/ihusnainalii/SwiftLocalStorage/discussions)

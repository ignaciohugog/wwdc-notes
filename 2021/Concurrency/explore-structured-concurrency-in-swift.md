WWDC 21  Explore structured concurrency in Swift  
  
URL:  [https://developer.apple.com/videos/play/wwdc2021/10134/](https://developer.apple.com/videos/play/wwdc2021/10134/)  
  
## The problem: sequential vs concurrent  
  
Without structured concurrency, fetching two resources sequentially wastes time. Both requests are independent — they should run at the same time.  
```
// ❌ Sequential — second fetch waits for first
func fetchUserAndPosts() async throws {
    let user  = try await fetchUser()    // waits…
    let posts = try await fetchPosts()   // then waits again
    display(user, posts)
}

```
  
## async let — static concurrent bindings  
`async let` starts a child task immediately in the background. The value is only awaited when you actually use it. Both fetches now run in parallel.  
```
// ✅ Concurrent — both start immediately
func fetchUserAndPosts() async throws {
    async let user  = fetchUser()    // starts now
    async let posts = fetchPosts()   // starts now

    // await both together — whichever finishes last unblocks this line
    let (u, p) = try await (user, posts)
    display(u, p)
}

```
  
## Task groups — dynamic concurrency  
## When the number of concurrent operations isn't known at compile time (e.g. fetching N thumbnails), use `withTaskGroup`. Child tasks are structured: the group waits for all of them before returning.  
```
func fetchThumbnails(for ids: [String]) async throws -> [String: UIImage] {
    var thumbnails: [String: UIImage] = [:]

    try await withThrowingTaskGroup(of: (String, UIImage).self) { group in
        for id in ids {
            group.addTask {
                let image = try await downloadThumbnail(id: id)
                return (id, image)
            }
        }
        // collect results as each child task completes
        for try await (id, image) in group {
            thumbnails[id] = image
        }
    }
    return thumbnails
}

```
  
## Task tree & cancellation  
Child tasks inherit priority and cancellation from their parent. Cancelling a parent automatically propagates down the entire task tree — no manual tracking needed.  
```
func loadContent() async throws -> Content {
    async let header = fetchHeader()
    async let body   = fetchBody()

    // If the parent task is cancelled here,
    // both header and body child tasks are cancelled too.
    return try await Content(header: header, body: body)
}

// Check cancellation inside long-running work:
func processItems(_ items: [Item]) async throws {
    for item in items {
        try Task.checkCancellation()  // throws if cancelled
        await process(item)
    }
}

```
  
##   
## Unstructured tasks — when you need to escape  
Sometimes structured concurrency doesn't fit (e.g. launching work from a non-async context like a button tap). `Task {}` creates an unstructured task that inherits actor context but is not tied to the caller's lifetime.  
```
// From a synchronous context (e.g. a UIKit delegate method):
func buttonTapped() {
    Task {
        do {
            let data = try await loadData()
            updateUI(with: data)
        } catch {
            showError(error)
        }
    }
    // buttonTapped() returns immediately; Task runs independently
}

// Detached tasks — no inheritance of actor or priority:
Task.detached(priority: .background) {
    await expensiveBackgroundWork()
}

```
With unstructured tasks you lose the automatic cancellation propagation that structured concurrency gives you for free. You have to manage it manually.  
##   
## Actors — safe shared state  
Actors protect mutable state from data races. Only one task can execute inside an actor at a time. Accessing actor state from outside requires `await`.  
```
actor ImageCache {
    private var cache: [String: UIImage] = [:]

    func image(for key: String) -> UIImage? {
        return cache[key]          // no await needed inside
    }

    func store(_ image: UIImage, for key: String) {
        cache[key] = image
    }
}

let cache = ImageCache()

// From outside — must await to enter the actor:
let img = await cache.image(for: "avatar")
await cache.store(downloaded, for: "avatar")

```
##   

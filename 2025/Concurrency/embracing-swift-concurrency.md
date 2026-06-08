# WWDC25 Embracing Swift Concurrency  
URL: https://developer.apple.com/videos/play/wwdc2025/268/  
  
## TL;DR  
This session walks you through the full journey from single-threaded code to a concurrent Swift app, explaining when and how to use async/await, @concurrent, nonisolated, and actors at each step.  
  
## Key Takeaways  
* **Start single-threaded**: All code begins on the main thread (main actor); only introduce concurrency when you actually need it.  
* **Main actor by default**: New Xcode 26 app projects enable "main actor mode," making @MainActor the implicit default for all code in your app module.  
* **async/await for latency**: Mark functions async and use await for high-latency operations (networking, file I/O) to keep the UI responsive without adding real concurrency.  
* **@concurrent to go background**: Applying @concurrent to a function tells Swift to run it on the background thread pool, and the compiler enforces safe data access across the boundary.  
* **nonisolated for flexible libraries**: Library code should be nonisolated so callers decide whether to run it on the main thread or a background thread.  
* **Sendable governs sharing**: Value types (structs, enums, basic Swift types) are Sendable and safe to copy across threads; non-Sendable classes and closures must not be used concurrently.  
* **Actors for hot main-actor data**: When too much state lives on the main actor and causes UI contention, migrate non-UI subsystems (e.g. a NetworkManager) into their own actor.  
  
## When to Use  
* **Async/await only**: Fetching data over the network, reading files, or calling any high-latency API — this alone is often enough for most apps.  
* **@concurrent / background threads**: When profiling (Instruments) shows a specific function (e.g. image decoding) is blocking the main thread and slowing the UI.  
* **nonisolated**: When writing reusable library code that should remain caller-agnostic about which thread it runs on.  
* **Custom actors**: When a background subsystem (networking, database, caching) accumulates enough state that it forces too many main-thread hops in your async tasks, causing UI glitches.  
* **Skip concurrency entirely**: Many apps — especially simple or data-light ones — don't need anything beyond async/await or even that.  
  
## Code-Level Details  
* @MainActor isolates code to the single main thread; no concurrency within that isolation domain.  
* New **Approachable Concurrency** build setting (Xcode 26) enables a suite of upcoming Swift features for easier concurrency adoption.  
* **Default actor isolation = main actor** build setting makes all module code @MainActor by default; remove with nonisolated or @concurrent explicitly.  
* @concurrent func foo() async — new WWDC25 attribute that always switches off any actor to run on the concurrent thread pool.  
* The compiler surfaces main-actor data access violations inside @concurrent functions, preventing accidental data races at compile time.  
* Move cache lookups and other synchronous, main-actor work *before* the first await so they run synchronously without suspension.  
* Sendable conformances: URL, Data, String, Int, Date, arrays/dicts of Sendable elements, structs with Sendable stored properties, and @MainActor classes are all Sendable.  
* Non-Sendable classes can still be transferred between tasks — just finish *all* mutations before sending them across an actor boundary.  
* actor types are implicitly Sendable and can have multiple instances, unlike the single global main actor.  
* Related session: **"Beyond the basics of structured concurrency"** (WWDC23) for structured concurrency deeper dives.  
* Migration resource: **Swift Migration Guide** at swift.org/migration.  
  
## Swift Code Snippets  
## 1. Making a Function Async  
Network access must be asynchronous to avoid blocking the main thread. Mark the function async and use await on the URLSession call.  
```
final class ImageModel {
    var imageCache: [URL: Image] = [:]
    let view = View()

    // 'async throws' lets this function suspend at await points
    func fetchAndDisplayImage(url: URL) async throws {
        // 'await' marks a suspension point — other work can run here
        let (data, _) = try await URLSession.shared.data(from: url)
        let image = decodeImage(data)
        view.displayImage(image)
    }

    func decodeImage(_ data: Data) -> Image { Image() }
}

```
## 2. Creating a Task in Response to a UI Event  
An async function must be called from within a Task. Create one in response to events like button taps.  
```
final class ImageModel {
    var url: URL = URL("https://swift.org")!

    func onTapEvent() {
        // Task kicks off concurrent work from synchronous context
        Task {
            do {
                try await fetchAndDisplayImage(url: url)
            } catch {
                displayError(error)
            }
        }
    }

    func fetchAndDisplayImage(url: URL) async throws { }
    func displayError(_ error: any Error) { }
}

```
## 3. Using @concurrent to Move Work to the Background  
Apply @concurrent to a function to have Swift run it on the background thread pool, freeing the main thread.  
```
final class ImageModel {
    var cachedImage: [URL: Image] = [:]
    let view = View()

    func fetchAndDisplayImage(url: URL) async throws {
        // Cache check happens synchronously on the main actor
        if let image = cachedImage[url] {
            view.displayImage(image)
            return
        }

        let (data, _) = try await URLSession.shared.data(from: url)
        // decodeImage runs on the concurrent thread pool
        let image = await decodeImage(data)
        view.displayImage(image)
    }

    // @concurrent always switches off the current actor
    @concurrent
    func decodeImage(_ data: Data) async -> Image {
        // Safe: no main-actor state accessed here
        Image()
    }
}

```
## 4. nonisolated for Flexible Library Code  
Library functions should be nonisolated so callers choose the execution context — main thread or background.  
```
// Foundation-style: callers decide whether to offload this
nonisolated
public class JSONDecoder {
    // Runs on whatever actor/thread the caller is on
    public func decode<T: Decodable>(_ type: T.Type, from data: Data) -> T {
        fatalError("not implemented")
    }
}

```
## 5. Sendable Value Types vs. Non-Sendable Classes  
Value types are safe to copy across threads; classes require care to avoid data races.  
```
import Foundation

// ✅ Struct with Sendable stored properties is Sendable
struct ImageRequest: Sendable {
    var url: URL       // URL is Sendable
    var size: CGSize   // CGSize is Sendable
}

// ⚠️ Class is a reference type — shared mutations can data-race
nonisolated class MyImage {
    var width: Int
    var height: Int
    var pixels: [Color]

    func scale(by factor: Double) { /* mutates self */ }
}

// ✅ Safe: finish ALL mutations before crossing actor boundary
@concurrent
func scaleAndDisplay(imageName: String) async {
    let image = loadImage(imageName)
    image.scale(by: 0.5)         // mutate on background
    image.applyEffect()           // all done before sending
    await view.displayImage(image) // now send to main actor
}

```
## 6. Defining a Custom Actor  
Replace a main-actor class that manages non-UI state with an actor to reduce main-thread contention.  
```
// Before: NetworkManager on the main actor caused frequent hops
// After: its own actor, runs on background threads
actor NetworkManager {
    var openConnections: [URL: Connection] = [:]

    func openConnection(for url: URL) async -> Connection {
        if let existing = openConnections[url] { return existing }
        let connection = Connection()
        openConnections[url] = connection
        return connection
    }

    func closeConnection(_ connection: Connection, for url: URL) {
        openConnections.removeValue(forKey: url)
    }
}

// Caller uses 'await' to cross into the actor's isolation domain
final class ImageModel {
    let networkManager = NetworkManager()

    func fetchAndDisplayImage(url: URL) async throws {
        let connection = await networkManager.openConnection(for: url)
        let data = try await connection.data(from: url)
        await networkManager.closeConnection(connection, for: url)
        // decode & display ...
    }
}

```
## 7. Recommended Build Settings (Xcode 26)  
Enable these two settings for the smoothest path to safe concurrency:  
```
// In your Xcode project build settings:
//
// 1. "Approachable Concurrency" = Enabled
//    Turns on a suite of upcoming Swift concurrency features.
//
// 2. "Default Actor Isolation" = MainActor
//    Implicitly marks all code in the module @MainActor.
//    Apply this to your main app module and UI-focused modules.
//
// Effect in code: everything below is automatically @MainActor
// unless you opt out with 'nonisolated' or '@concurrent'.

final class ViewController {
    // Implicitly @MainActor — safe to touch UIKit here
    func updateUI() { }
}

nonisolated func pureMath() -> Int {
    // Explicitly removed from the main actor
    return 42
}

```

# WWDC22 Visualize and optimize Swift concurrency  
  
URL: https://developer.apple.com/videos/play/wwdc2022/110350/  
  
## TL;DR  
Use the new Swift Concurrency instrument in Instruments 14 to find and fix the three most common async performance problems: Main Actor blocking, actor contention, and thread pool exhaustion.  
  
## Key Takeaways  
* **Instruments 14 ships a new Swift Concurrency template** with Swift Tasks and Swift Actors instruments, giving you visual timelines of task states, actor queues, and structured concurrency trees  
* **Main Actor blocking** freezes your UI — any long-running work on @MainActor must be moved to a background actor or detached task  
* **Actor contention** kills parallelism — tasks pile up waiting for one actor; fix by making functions nonisolated and only hopping onto the actor when strictly needed  
* **Thread pool exhaustion** can deadlock the app — never block a Swift Concurrency thread with synchronous I/O, semaphores, or long-held locks  
* **Continuation misuse** causes leaks or crashes — always resume a CheckedContinuation exactly once  
* The **Task Forest** view shows parent-child task relationships; **Task Summary** shows time spent per state (running, enqueued, suspended, waiting on continuation)  
* You can **pin any task or actor** to the timeline to drill into its narrative, creation backtrace, and relationship with other concurrency primitives  
  
## When to Use  
* **Profile with the Swift Concurrency template** whenever your UI hangs, feels sluggish, or you suspect you're not using all CPU cores  
* **Split @MainActor classes** into two actors (one for UI state, one for background work) when you have mixed published/non-published mutable state  
* **Mark functions nonisolated** when they don't need the actor's shared state for most of their work — let them float freely on the thread pool  
* **Use Task.detached** when you explicitly don't want a task to inherit the actor context of its creation site  
* **Use withCheckedContinuation** (not withUnsafeContinuation) whenever bridging callback-based APIs to Swift Concurrency during development  
  
## Code-Level Details  
* @MainActor on a whole class forces every function in it onto the main thread — annotate only the properties/functions that truly need it, or split the class  
* nonisolated func on an actor method opts out of actor isolation; the compiler will then flag any access to isolated state, forcing you to await it explicitly  
* Task.detached { } does **not** inherit actor context from the enclosing scope; you must capture self explicitly  
* Task { } created inside an @MainActor context **inherits** that context — this is a common footgun that causes accidental main thread work  
* withCheckedContinuation traps on double-resume and logs a warning on leaked continuations; withUnsafeContinuation does neither — prefer checked during development  
* Blocking calls inside tasks (sync file I/O, DispatchSemaphore.wait(), long locks) tie up a thread without suspending, starving the cooperative thread pool  
  
## Swift Code Snippets  
## 1. The problematic pattern — entire class on @MainActor  
All compression work runs on the main thread because the whole class is @MainActor, freezing the UI.  
```
@MainActor
class CompressionState: ObservableObject {
    @Published var files: [FileStatus] = []
    var logs: [String] = []

    func compressAllFiles() {
        for file in files {
            Task {
                // ⚠️ This Task inherits @MainActor context —
                // heavy work runs on the main thread!
                let compressedData = compressFile(url: file.url)
                await save(compressedData, to: file.url)
            }
        }
    }

    func compressFile(url: URL) -> Data {
        log(update: "Starting for \(url)")
        // Long-running compression blocks the main thread
        let data = CompressionUtils.compressDataInFile(at: url) { ... }
        log(update: "Ending for \(url)")
        return data
    }
}

```
  
-> also here we can use Task.detached since is **simpler** but the actor approach is **safer** when you have state to protect (like those logs). If compressDataInFile is purely functional with no shared state, Task.detached is totally reasonable and less overhead.  
  
## 2. Fix step 1 — split state into two actors  
Move background-safe state into its own actor so heavy work leaves the main thread.  
```
// Owns log state; can run on any thread
actor ParallelCompressor {
    var logs: [String] = []
    unowned let status: CompressionState

    init(status: CompressionState) {
        self.status = status
    }

    func compressFile(url: URL) -> Data {
        log(update: "Starting for \(url)")
        let data = CompressionUtils.compressDataInFile(at: url) { uncompressedSize in
            // Hop to MainActor only to update UI
            Task { @MainActor in
                status.update(url: url, uncompressedSize: uncompressedSize)
            }
        }
        log(update: "Ending for \(url)")
        return data
    }

    func log(update: String) { logs.append(update) }
}

@MainActor
class CompressionState: ObservableObject {
    @Published var files: [FileStatus] = []
    var compressor: ParallelCompressor!

    func compressAllFiles() {
        for file in files {
            Task {
                // Work now runs on ParallelCompressor, not main thread ✓
                let data = await compressor.compressFile(url: file.url)
                await save(data, to: file.url)
            }
        }
    }
}

```
  
## 3. Fix step 2 — eliminate actor contention with nonisolated + detached tasks  
compressFile is now nonisolated, so it runs freely on the thread pool and only hops onto an actor when touching shared state.  
```
actor ParallelCompressor {
    var logs: [String] = []
    unowned let status: CompressionState

    // nonisolated = runs on the thread pool, not serialised through the actor
    nonisolated func compressFile(url: URL) async -> Data {
        await log(update: "Starting for \(url)")          // await to access actor state
        let data = CompressionUtils.compressDataInFile(at: url) { uncompressedSize in
            Task { @MainActor in
                status.update(url: url, uncompressedSize: uncompressedSize)
            }
        }
        await log(update: "Ending for \(url)")            // await again
        return data
    }

    func log(update: String) { logs.append(update) }      // still actor-isolated
}

@MainActor
class CompressionState: ObservableObject {
    @Published var files: [FileStatus] = []
    var compressor: ParallelCompressor!

    func compressAllFiles() {
        for file in files {
            // detached = doesn't inherit @MainActor context
            Task.detached {
                let data = await self.compressor.compressFile(url: file.url)
                await save(data, to: file.url)
            }
        }
    }
}

```
  
## 4. Safe continuation bridging  
Always use withCheckedContinuation when wrapping callback APIs. Resume exactly once.  
```
func fetchData(from url: URL) async -> Data {
    await withCheckedContinuation { continuation in
        legacyFetch(url: url) { result in
            // ✅ Resume exactly once — checked version will trap on double-resume
            // and warn in console if continuation leaks
            continuation.resume(returning: result)
        }
    }
}

// ❌ Bug: continuation never resumed on failure → task leaks forever
func badBridge(url: URL) async -> Data {
    await withCheckedContinuation { continuation in
        legacyFetch(url: url) { result, error in
            if error == nil {
                continuation.resume(returning: result!) // only resumes on success!
            }
        }
    }
}

```
  
## 5. Avoiding thread pool exhaustion  
Never block a Swift Concurrency thread. Bridge blocking work to a Dispatch queue instead.  
```
// ❌ Blocks the cooperative thread pool thread — can cause starvation/deadlock
func badBlockingRead(url: URL) async -> Data {
    let data = try! Data(contentsOf: url)  // synchronous, blocking!
    return data
}

// ✅ Bridge blocking work off the thread pool via a Dispatch queue
func safeBlockingRead(url: URL) async -> Data {
    await withCheckedContinuation { continuation in
        DispatchQueue.global().async {
            let data = try! Data(contentsOf: url)
            continuation.resume(returning: data)
        }
    }
}

// ✅ Even better: use async APIs directly
func bestRead(url: URL) async throws -> Data {
    try await URLSession.shared.data(from: url).0
}

```

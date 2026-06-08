  
WWDC 21 Protect mutable state with Swift actors  
  
URL:  [https://developer.apple.com/videos/play/wwdc2021/10133/](https://developer.apple.com/videos/play/wwdc2021/10133/)  
  
  
**1 · THE PROBLEM — DATA RACE WITH A CLASS unsafe — data race**  
```
class Counter {
    var value = 0

    func increment() -> Int {
        value = value + 1
        return value
    }
}

let counter = Counter()

Task.detached { print(counter.increment()) } // data race
Task.detached { print(counter.increment()) } // data race

```
  
**2 · VALUE SEMANTICS — STRUCTS COPY INDEPENDENTLY** safe — value type  
```
var array1 = [1, 2]
var array2 = array1

array1.append(3)
array2.append(4)

print(array1) // [1, 2, 3]
print(array2) // [1, 2, 4]

```
  
**3 · ACTOR — SAFE SHARED MUTABLE STATE** safe — actor isolation  
```
actor Counter {
    var value = 0

    func increment() -> Int {
        value = value + 1
        return value
    }
}

let counter = Counter()

Task.detached { print(await counter.increment()) }
Task.detached { print(await counter.increment()) }
// always 1 and 2 (in any order) — never (1,1) or (2,2)

```
  
**4 · SYNCHRONOUS CODE INSIDE AN ACTOR RUNS UNINTERRUPTED**  
```
extension Counter {
    func resetSlowly(to newValue: Int) {
        value = 0
        for _ in 0..<newValue {
            increment() // no await needed — already on actor
        }
        assert(value == newValue)
    }
}

```
  
**5 · ACTOR REENTRANCY — THE BUG** bug — stale cache assumption after await  
```
actor ImageDownloader {
    private var cache: [URL: Image] = [:]

    func image(from url: URL) async throws -> Image? {
        if let cached = cache[url] { return cached }

        let image = try await downloadImage(from: url)
        // ⚠️ another task may have written cache[url] while suspended
        cache[url] = image
        return image
    }
}

```
  
**5B · ACTOR REENTRANCY — SIMPLE FIX fixed — re-check after await**  
```
cache[url] = cache[url, default: image]
return cache[url]

```
  
**5C · ACTOR REENTRANCY — BEST FIX (AVOID DUPLICATE DOWNLOADS)** best — task-based deduplication  
```
actor ImageDownloader {
    private enum CacheEntry {
        case inProgress(Task<Image, Error>)
        case ready(Image)
    }
    private var cache: [URL: CacheEntry] = [:]

    func image(from url: URL) async throws -> Image? {
        if let cached = cache[url] {
            switch cached {
            case .ready(let image):   return image
            case .inProgress(let task): return try await task.value
            }
        }
        let task = Task { try await downloadImage(from: url) }
        cache[url] = .inProgress(task)
        do {
            let image = try await task.value
            cache[url] = .ready(image)
            return image
        } catch {
            cache[url] = nil
            throw error
        }
    }
}

```
  
**6 · PROTOCOL CONFORMANCE — NONISOLATED**  
```
actor LibraryAccount {
    let idNumber: Int
    var booksOnLoan: [Book] = []
}

extension LibraryAccount: Hashable {
    nonisolated func hash(into hasher: inout Hasher) {
        hasher.combine(idNumber) // immutable — safe outside actor
    }
}

```
  
**7 · SENDABLE — MARK TYPES SAFE TO SHARE ACROSS ACTORS**  
```
struct Book: Sendable {
    var title: String
    var authors: [Author]  // Author must also be Sendable
}

// Conditional conformance for generics:
struct Pair<T, U> { var first: T; var second: U }
extension Pair: Sendable where T: Sendable, U: Sendable {}

```
  
**8 · @MAINACTOR — REPLACING DISPATCHQUEUE.MAIN**   
  
before  
```
func checkedOut(_ booksOnLoan: [Book]) {
    booksView.checkedOutBooks = booksOnLoan
}
DispatchQueue.main.async { checkedOut(booksOnLoan) }

```
  
after  
```
@MainActor func checkedOut(_ booksOnLoan: [Book]) {
    booksView.checkedOutBooks = booksOnLoan
}
await checkedOut(booksOnLoan) // Swift guarantees main thread

```
  
**9 · @MAINACTOR ON A WHOLE TYPE**  
```
@MainActor class MyViewController: UIViewController {
    func onPress(...) { ... }  // implicitly @MainActor

    nonisolated func fetchLatestAndDisplay() async { ... }
    // ↑ opted out — can run off main thread
}

```
  
  
Dealing with classes in an Actor:  
  
The core insight is: **the actor protects its own state, but if it hands out a class reference, that reference escapes the actor's protection bubble** — now two threads can reach the same object without any synchronization.  
  
  
**OPTION 1 — MAKE THE CLASS SENDABLE (IF YOU OWN IT) best when: you own the class and it's truly safe**  
```
// If all stored properties are immutable or Sendable:
final class NetworkSession: Sendable {
    let timeout: TimeInterval = 30  // let, not var
}

// If the class manages its own synchronization internally:
final class NetworkSession: @unchecked Sendable {
    private let lock = NSLock()
    private var _timeout: TimeInterval = 30
    var timeout: TimeInterval {
        lock.withLock { _timeout }
    }
}

```
**OPTION 2 — NEVER EXPOSE THE CLASS OUTSIDE THE ACTOR best when: callers don't need direct access to the object**  
```
actor APIClient {
    private let session = NetworkSession() // private!

    // expose only Sendable values, not the class itself
    func fetchData(from url: URL) async throws -> Data {
        return try await session.data(from: url)
    }

    func getTimeout() -> TimeInterval {  // return a value type
        return session.timeout
    }
}

```
  
**OPTION 3 — CONVERT THE CLASS TO AN ACTOR best when: the class itself has shared mutable state**  
```
actor NetworkSession {       // actors ARE Sendable
    var timeout: TimeInterval = 30
}

actor APIClient {
    let session = NetworkSession()

    func getSession() -> NetworkSession {
        return session  // ✓ actors are Sendable — safe to pass out
    }
}

```
  
**OPTION 4 — @UNCHECKED SENDABLE AS A LAST RESORT use only: for third-party classes you can't modify**  
```
// e.g. URLSession from Foundation — you know it's thread-safe
// but it doesn't conform to Sendable officially yet

actor APIClient {
    let session: URLSession

    func getSession() -> URLSession {
        return session
    }
}

// Or wrap the third-party class:
struct SessionWrapper: @unchecked Sendable {
    let underlying: SomeThirdPartyClass
    // you promise it's safe — compiler trusts you
}

```

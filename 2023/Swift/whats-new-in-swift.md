# WWDC23 What's New in Swift  
URL: https://developer.apple.com/videos/play/wwdc2023/10164/  
  
## TL;DR  
Swift 5.9 introduces macros, type parameter packs, non-copyable types, and direct C++ interoperability — making Swift more expressive, safer, and applicable to low-level and cross-platform systems programming.  
  
## Key Takeaways  
* **if/switch as expressions**: if and switch can now be used as expressions for cleaner variable initialization, replacing verbose ternaries or immediately-invoked closures.  
* **Result builder improvements**: Faster type-checking for invalid code and more accurate compiler diagnostics (fixed in Swift 5.8/5.9).  
* **Type parameter packs**: Generic abstraction over the *number* of arguments — collapse dozens of overloads into a single function with each and repeat.  
* **Swift Macros**: A new @freestanding and @attached macro system lets library authors generate boilerplate code at compile time, fully type-checked and inspectable in Xcode.  
* **Foundation rewrite in Swift**: Core types like Date, Calendar, Locale, and JSONDecoder/JSONEncoder are now Swift-backed — yielding 20–150%+ performance improvements.  
* **Non-copyable types (~Copyable)**: Opt out of implicit copying for structs/enums; enables resource management with deinit and consuming methods without heap allocation.  
* **C++ interoperability**: Use C++ types and functions directly from Swift, and expose Swift APIs to C++ — no bridging layer required.  
* **Custom actor executors**: Actors can now specify their own synchronization mechanism (e.g., a DispatchSerialQueue), enabling interop with pre-actor code.  
  
## When to Use  
* **if expressions**: Any time you need conditional initialization of a let/var, especially with multiple branches.  
* **Parameter packs**: When writing variadic-generic APIs (e.g., zip, evaluate, tuple-returning functions) to avoid writing N overloads.  
* **Macros**: When building frameworks or libraries that require boilerplate generation — observation, predicates, testing assertions, case detection.  
* **Non-copyable types**: Low-level resource wrappers (file descriptors, sockets, GPU buffers) where accidental copies would cause bugs or leaks.  
* **C++ interop**: Incrementally adopting Swift in existing C++ codebases, one file/module at a time, without a full rewrite.  
* **Custom actor executors**: Actors that must share a dispatch queue with legacy Objective-C or C++ code that isn't yet using Swift Concurrency.  
  
## Code-Level Details  
* **if as expression**: Works for let/var initialization and stored properties. All branches must produce the same type.  
* **Parameter packs**: Declared as <each T>, used as repeat each T. Call sites look identical to fixed-arity overloads — type inference handles everything.  
* **Macro roles**: @freestanding(expression), @freestanding(declaration), @attached(member), @attached(memberAttribute), @attached(peer), @attached(accessor), @attached(conformance).  
* **@Observable macro**: Combines three macro roles (member, memberAttribute, conformance) to replace ObservableObject + @Published + @ObservedObject entirely.  
* **~Copyable**: Suppresses the Copyable protocol conformance. Enables deinit on structs. Methods can be borrowing (default) or consuming.  
* **consuming methods**: Transfer ownership to the method; the value cannot be used after the call — enforced at compile time.  
* **C++ value types**: Must define the five special member functions (copy/move constructors, assignment operators, destructor) to be treated as Swift value types.  
* **Generated C++ header**: Swift compiler produces a <ModuleName>-Swift.h for C++ consumption; works with most Swift types without @objc annotations.  
* **SerialExecutor protocol**: Requires enqueue(_:), asUnownedSerialExecutor(), and isSameExclusiveExecutionContext(other:). DispatchSerialQueue now conforms out of the box.  
* **Foundation performance** (macOS Sonoma / iOS 17): Calendar date calculation +20%, date formatting with FormatStyle +150%, JSON decoding 2–5× faster.  
  
## Swift Code Snippets  
## if/else as an Expression  
Instead of a nested ternary, you can now use a readable if chain to initialize a constant.  
```
let bullet =
    if isRoot && (count == 0 || !willExpand) { "" }
    else if count == 0 { "- " }
    else if maxDepth <= 0 { "▹ " }
    else { "▿ " }

```
## if Expression for Stored Properties  
Previously required an immediately-invoked closure; now a plain if expression works.  
```
let attributedName =
    if let displayName, !displayName.isEmpty {
        AttributedString(markdown: displayName)
    } else {
        "Untitled"
    }

```
## Type Parameter Packs  
Collapse multiple fixed-arity overloads into one generic function that handles any argument count.  
```
struct Request<Result> { /* ... */ }

struct RequestEvaluator {
    // Single function replaces 6+ overloads
    func evaluate<each Result>(
        _ request: repeat Request<each Result>
    ) -> (repeat each Result)
}

// Call site looks the same as before — type inference does the work
let (x, y, z) = RequestEvaluator().evaluate(r1, r2, r3)

```
## Freestanding Expression Macro (Foundation Predicate)  
The #Predicate macro produces a type-safe, composable predicate value at compile time.  
```
import Foundation

let pred = #Predicate<Person> {
    $0.favoriteColor == .blue
}

let blueLovers = people.filter(pred)

```
## Attached Macro — @Observable  
Replaces ObservableObject + @Published + @ObservedObject with a single macro.  
```
// Before (Swift 5.8)
final class Person: ObservableObject {
    @Published var name: String
    @Published var age: Int
    @Published var isFavorite: Bool
}

struct ContentView: View {
    @ObservedObject var person: Person
    var body: some View { Text("Hello, \(person.name)") }
}

// After (Swift 5.9)
@Observable final class Person {
    var name: String
    var age: Int
    var isFavorite: Bool
}

struct ContentView: View {
    var person: Person   // No property wrapper needed
    var body: some View { Text("Hello, \(person.name)") }
}

```
## Non-Copyable Type with deinit and consuming  
A file descriptor wrapper that prevents accidental copies and enforces explicit closing.  
```
struct FileDescriptor: ~Copyable {
    private var fd: CInt

    init(descriptor: CInt) { self.fd = descriptor }

    func write(buffer: [UInt8]) throws {
        // borrowing by default — safe to call multiple times
        buffer.withUnsafeBufferPointer {
            Darwin.write(fd, $0.baseAddress, $0.count)
        }
    }

    consuming func close() {
        // Transferring ownership — this must be the last use
        Darwin.close(fd)
    }

    deinit {
        Darwin.close(fd) // Auto-closed if never explicitly closed
    }
}

// Compile-time enforcement:
let file = FileDescriptor(descriptor: someDescriptor)
file.close()
file.write(buffer: data) // ❌ Error: 'file' used after consuming

```
## Custom Actor Executor with DispatchSerialQueue  
Run an actor's synchronization through a specific dispatch queue, enabling interop with non-actor code.  
```
actor MyConnection {
    private var database: UnsafeMutablePointer<sqlite3>
    private let queue: DispatchSerialQueue

    // Wire the actor to our queue
    nonisolated var unownedExecutor: UnownedSerialExecutor {
        queue.asUnownedSerialExecutor()
    }

    init(filename: String, queue: DispatchSerialQueue) throws { /* ... */ }

    func pruneOldEntries() { /* ... */ }
    func fetchEntry<Entry>(named: String, type: Entry.Type) -> Entry? { /* ... */ }
}

// Awaiting this now dispatches async to the queue
await connection.pruneOldEntries()

```
## C++ Interoperability — Using C++ from Swift  
C++ value types and standard containers are usable directly, with no bridging layer.  
```
// Person is defined in C++ with the 5 special member functions
// std::vector<Person> everyone() is a C++ free function

func greetAdults() {
    for person in everyone().filter({ $0.getAge() >= 18 }) {
        print("Hello, \(person.name)!")
    }
}

```

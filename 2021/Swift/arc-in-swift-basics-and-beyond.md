  
# WWDC21 ARC in Swift: Basics and beyond  
URL: https://developer.apple.com/videos/play/wwdc2021/10216/  
  
## TL;DR  
Understanding Swift's use-based ARC object lifetimes — and avoiding reliance on *observed* lifetimes — is essential to preventing subtle, hard-to-reproduce memory bugs that only surface when compiler optimizations change.  
  
## Key Takeaways  
* **Object lifetimes are use-based in Swift**: an object's guaranteed lifetime ends at its *last use*, not at a closing brace (unlike C++).  
* **ARC is compiler-driven**: retain/release calls are inserted by the Swift compiler; ARC optimizations can cause observed lifetimes to differ from the guaranteed minimum.  
* **Relying on observed object lifetimes is unsafe**: bugs may be hidden for a long time and only surface when compiler optimizations improve or unrelated source changes occur.  
* **Weak/unowned references make lifetimes observable**: they don't participate in reference counting and are the primary tool for breaking reference cycles — but they introduce lifetime-sensitivity bugs if misused.  
* **Deinitializer side effects are another source of bugs**: if external program logic is sequenced around deinit side effects, changes in observed lifetime can break that logic silently.  
* **Three safe fix strategies exist**: withExtendedLifetime() (quick but fragile), class redesign to enforce strong-reference-only access (principled), and eliminating cycles/deinit side effects entirely (best).  
* **Xcode 13 introduced "Optimize Object Lifetimes"**: an experimental build setting that applies aggressive ARC optimizations, bringing observed lifetimes much closer to the guaranteed minimum — a useful tool to surface hidden lifetime bugs.  
  
## When to Use  
* **Any app using classes (reference types)** should understand ARC basics to avoid memory leaks from retain cycles.  
* **Delegate patterns, parent-child relationships, closures capturing self**: prime candidates for weak/unowned references and the lifetime pitfalls described here.  
* **Apps with complex object graphs** (e.g. bidirectional class relationships) should consider redesigning to tree structures to avoid cycles altogether.  
* **Use withExtendedLifetime()** as a short-term fix when you've identified a weak-reference lifetime bug and need a targeted patch without a full redesign.  
* **Turn on "Optimize Object Lifetimes"** in Xcode 13+ during development to proactively surface hidden lifetime bugs before shipping.  
  
## Code-Level Details  
* withExtendedLifetime(_:_:) — extends an object's lifetime for the duration of a closure; an empty trailing closure withExtendedLifetime(obj) {} extends to that line.  
* defer { withExtendedLifetime(obj) {} } — extends lifetime to end of the enclosing scope; useful for complex functions.  
* weak var — turns the reference into Optional; the runtime sets it to nil when the referent deallocates.  
* unowned var — non-optional; traps at runtime if accessed after the referent deallocates.  
* Deinit (deinit {}) — runs just before deallocation; its side effects are observable and should not be sequenced with external logic.  
* New in Xcode 13: **Swift compiler build setting Optimize Object Lifetimes** (experimental) — enables aggressive lifetime-shortening optimizations.  
* Moving logic from deinit into an explicit method called via defer is the preferred way to eliminate deinit-side-effect bugs.  
* Making travelMetrics (or any internal state) private prevents external code from sequencing against internal object state, removing the bug class entirely.  
  
## Swift Code Snippets  
## 1. Basic ARC — Retain/Release Lifecycle  
The Swift compiler inserts retain when a new reference begins and release after the last use. The object is deallocated when its reference count drops to zero.  
```
class Traveler {
    var name: String
    var destination: String?
}

func test() {
    let traveler1 = Traveler(name: "Lily")
    let traveler2 = traveler1          // retain: refcount → 2
    traveler2.destination = "Big Sur"  // last use of traveler2
    // release traveler2: refcount → 0 → deallocated
    print("Done traveling")
}

```
  
## 2. Reference Cycle Causing a Memory Leak  
When two objects hold strong references to each other, their reference counts never reach zero — even after all external references are gone — causing a leak.  
```
class Traveler {
    var name: String
    var account: Account?
    func printSummary() {
        if let account = account {
            print("\(name) has \(account.points) points")
        }
    }
}

class Account {
    var traveler: Traveler  // strong → creates cycle
    var points: Int
}

func test() {
    let traveler = Traveler(name: "Lily")
    let account = Account(traveler: traveler, points: 1000)
    traveler.account = account   // cycle: Traveler ↔ Account
    traveler.printSummary()
    // Neither object is ever deallocated → memory leak
}

```
  
## 3. Breaking the Cycle with a Weak Reference  
Marking one side of the cycle as weak prevents it from contributing to the reference count, allowing both objects to deallocate normally.  
```
class Account {
    weak var traveler: Traveler?  // does not participate in refcount
    var points: Int
}

```
  
## 4. Unsafe Access via Weak Reference (the Lifetime Bug)  
If the last use of an object occurs *before* a call that accesses it via a weak reference, the object may already be deallocated — causing a crash or silent bug.  
```
class Account {
    weak var traveler: Traveler?
    var points: Int
    func printSummary() {
        // traveler may already be nil here if its lifetime ended earlier!
        print("\(traveler!.name) has \(points) points")  // ← potential trap
    }
}

func test() {
    let traveler = Traveler(name: "Lily")
    let account = Account(traveler: traveler, points: 1000)
    traveler.account = account
    account.printSummary()  // traveler's last use was above — may be gone
}

```
  
## 5. Fix: withExtendedLifetime() to Safely Extend Lifetime  
withExtendedLifetime explicitly keeps an object alive for the duration of a closure, preventing premature deallocation. Use defer for scope-wide extension.  
```
func test() {
    let traveler = Traveler(name: "Lily")
    let account = Account(traveler: traveler, points: 1000)
    traveler.account = account

    // Option A: wrap the at-risk call
    withExtendedLifetime(traveler) {
        account.printSummary()
    }

    // Option B: extend to end of scope using defer
    defer { withExtendedLifetime(traveler) {} }
    account.printSummary()
}

```
  
## 6. Fix: Redesign to Avoid the Cycle Entirely (Best Practice)  
Extracting shared data into a third class (PersonalInfo) allows both Traveler and Account to hold strong references to it without forming a cycle.  
```
class PersonalInfo {
    var name: String
}

class Traveler {
    var info: PersonalInfo
    var account: Account?
}

class Account {
    var info: PersonalInfo  // strong reference to shared data, no cycle
    var points: Int
}

```
  
## 7. Fix: Replace deinit Side Effects with Explicit defer  
Using defer instead of deinit to publish metrics removes the dependency on observed object lifetime, making the sequencing deterministic and bug-free.  
```
class Traveler {
    private var travelMetrics: TravelMetrics

    func publishAllMetrics() {
        travelMetrics.computeTravelInterest()
        travelMetrics.publish()
    }

    deinit {
        // Only verification, no observable side effects
        assert(travelMetrics.published)
    }
}

func test() {
    let traveler = Traveler(name: "Lily", id: 1)
    defer { traveler.publishAllMetrics() }  // guaranteed to run at scope exit
    traveler.updateDestination("Big Sur")
    traveler.updateDestination("Catalina")
    // metrics.computeTravelInterest() now called inside publishAllMetrics()
}

```

# WWDC19 Data Flow Through SwiftUI  
URL: https://developer.apple.com/videos/play/wwdc2019/226/  
  
## TL;DR  
SwiftUI introduces a declarative, unidirectional data flow model built around a small set of property wrappers (@State, @Binding, @ObjectBinding, @EnvironmentObject) that eliminate manual view synchronization and guarantee a consistent, single source of truth.  
  
## Key Takeaways  
* **Every data read is a dependency.** When a view reads a piece of data, SwiftUI automatically tracks that as a dependency and re-renders the view whenever the data changes — no manual invalidation needed.  
* **Single source of truth.** Duplicated state leads to bugs; data should live in one place and be referenced everywhere else via bindings or environment objects.  
* **Views are a function of state, not a sequence of events.** You describe the UI given the current state; you never mutate the view hierarchy directly.  
* **@State** is for view-local, value-type data owned and persisted by the framework. Always mark it private.  
* **@Binding** creates a reference to an external source of truth, letting a child view read and write a value without owning it.  
* **@ObjectBinding** connects a view to a reference-type model that conforms to BindableObject, enabling automatic updates when that model publishes changes via Combine.  
* **@EnvironmentObject** lets you inject a BindableObject into the environment so any descendant view can depend on it without passing it hop-by-hop through initializers.  
* **Publishers (Combine) are the single abstraction for external events** — timers, notifications, network — and onReceive wires them directly into SwiftUI's update cycle.  
  
## When to Use  

| Tool
 | Use when… |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Swift property | View receives read-only data from its parent; no mutation needed. |
| @State | Data is truly owned by this view (e.g., highlight state of a button), value type, and must not be shared. Start here for prototyping, but reconsider before shipping. |
| @Binding
 | A child needs to read and mutate a value owned by an ancestor. Perfect for reusable components (toggles, text fields, sliders). |
| @ObjectBinding | You have an existing reference-type model (database, network layer) and want SwiftUI to react to its changes. Requires explicit passing at initialization. |
| @EnvironmentObject | The same model needs to be available throughout a deep hierarchy without threading it through every intermediate initializer. |
| onReceive | A view needs to react to a Combine publisher (timer, notification, async stream). |
  
## Code-Level Details  
* **@State** allocates persistent storage on the framework side; you must always provide an initial value. Views may be recreated frequently — the framework preserves state storage across those recreations.  
* **$ prefix** (dollar sign) on a @State or @ObjectBinding property produces a Binding<T> that can be passed to child views or SwiftUI components.  
* **BindableObject protocol** (WWDC19 / Swift 5.1 era — later renamed ObservableObject in iOS 13.1+) requires a didChange publisher (PassthroughSubject). Call .send() on it whenever the model mutates.  
* **withAnimation {}** wraps a state mutation to automatically animate the resulting view changes; SwiftUI figures out the correct transition to the new state.  
* Framework components like Toggle, TextField, and Slider all accept Binding — they never own the data themselves.  
* EnvironmentObject is injected via the .environmentObject(_:) modifier on an ancestor view; failure to provide it at runtime causes a crash, so inject at the root or in previews.  
* Publishers passed to onReceive **must emit on the main thread** — use Combine's .receive(on: RunLoop.main) operator.  
  
## Swift Code Snippets  
## 1. Basic @State — Play/Pause Toggle  
@State allocates persistent storage for a value and marks the owning view as a dependency. When the value changes, SwiftUI recomputes the view's body.  
```
struct PlayerView: View {
    let episode: Episode

    @State private var isPlaying: Bool = false   // Source of truth, owned by this view

    var body: some View {
        VStack {
            Text(episode.showTitle)
            Text(episode.episodeTitle)

            Button(action: { self.isPlaying.toggle() }) {
                Image(systemName: isPlaying ? "pause.circle" : "play.circle")
            }
        }
    }
}

```
## 2. @Binding — Reusable PlayButton Component  
@Binding lets a child view read and mutate a value without owning it. Pass the binding using the $ prefix on the parent's @State property.  
```
// Child: does NOT own the value
struct PlayButton: View {
    @Binding var isPlaying: Bool   // Reference, no initial value

    var body: some View {
        Button(action: { self.isPlaying.toggle() }) {
            Image(systemName: isPlaying ? "pause.circle" : "play.circle")
        }
    }
}

// Parent: owns the state, passes a binding with $
struct PlayerView: View {
    let episode: Episode
    @State private var isPlaying: Bool = false

    var body: some View {
        VStack {
            Text(episode.showTitle)
            PlayButton(isPlaying: $isPlaying)   // $ derives a Binding<Bool>
        }
    }
}

```
## 3. Animating State Changes with withAnimation  
Wrap any state mutation in withAnimation to let SwiftUI produce smooth, correct transitions automatically.  
```
Button(action: {
    withAnimation {
        self.isPlaying.toggle()
    }
}) {
    Image(systemName: isPlaying ? "pause.circle" : "play.circle")
}

```
## 4. BindableObject — External Reference-Type Model  
Conform your existing model to BindableObject by providing a PassthroughSubject publisher and calling .send() on every mutation. (Note: In iOS 13.1+ this protocol was renamed to ObservableObject with @Published.)  
```
import Combine

class PodcastPlayerStore: BindableObject {
    // SwiftUI subscribes to this publisher to detect changes
    var didChange = PassthroughSubject<Void, Never>()

    var currentEpisode: Episode? {
        didSet { didChange.send() }
    }

    var episodes: [Episode] = [] {
        didSet { didChange.send() }
    }

    func advance() {
        // ... update currentEpisode
        didChange.send()
    }
}

```
## 5. @ObjectBinding — Connecting a View to the Model  
Add @ObjectBinding to a view property to create an explicit dependency. Pass the model at the call site.  
```
struct PlayerView: View {
    @ObjectBinding var store: PodcastPlayerStore   // Explicit dependency at init

    var body: some View {
        VStack {
            Text(store.currentEpisode?.title ?? "Nothing playing")
            Button("Next") { self.store.advance() }
        }
    }
}

// Usage:
let store = PodcastPlayerStore()
PlayerView(store: store)

```
## 6. @EnvironmentObject — Implicit Injection Through the Hierarchy  
Inject the model once at a root view; any descendant can pull it out without needing it passed through every intermediate initializer.  
```
// Root / scene entry point
ContentView()
    .environmentObject(PodcastPlayerStore())

// Any descendant — no need to pass through intermediate views
struct NowPlayingBar: View {
    @EnvironmentObject var store: PodcastPlayerStore

    var body: some View {
        Text(store.currentEpisode?.title ?? "—")
    }
}

```
## 7. onReceive — Reacting to a Combine Publisher  
Use onReceive to subscribe a view to any Combine publisher (timer, notification, etc.). The closure runs on publisher emissions and can mutate @State.  
```
struct PlayerView: View {
    @State private var currentTime: TimeInterval = 0
    let timer = Timer.publish(every: 1, on: .main, in: .common).autoconnect()

    var body: some View {
        VStack {
            Text(formattedTime(currentTime))
        }
        .onReceive(timer) { _ in
            self.currentTime += 1   // Mutate state; SwiftUI re-renders the label
        }
    }
}

```
  
#   
## Evolution of the APIs (WWDC19 → Today)  
Each tool introduced in this session has evolved significantly. Here is the full lineage:  
  
## BindableObject + @ObjectBinding → ObservableObject + @ObservedObject → @Observable  
This is the biggest transformation across SwiftUI's history.  
**WWDC19 (iOS 13.0 beta)** — BindableObject You manually conformed to the protocol, declared a PassthroughSubject publisher named didChange, and called .send() on every mutation yourself. The view side used @ObjectBinding.  
```
// iOS 13.0 beta — verbose, error-prone
class Store: BindableObject {
    var didChange = PassthroughSubject<Void, Never>()
    var title: String = "" { didSet { didChange.send() } }
}

struct MyView: View {
    @ObjectBinding var store: Store
}

```
**iOS 13.1 / Xcode 11.1** — ObservableObject + @ObservedObject + @Published Apple renamed everything and introduced the @Published property wrapper, which synthesises the Combine publisher automatically. You no longer needed didChange or manual .send() calls. objectWillChange is now the publisher name, emitting *before* a change.  
```
// iOS 13.1+ — much cleaner
class Store: ObservableObject {
    @Published var title: String = ""   // publisher synthesized automatically
}

struct MyView: View {
    @ObservedObject var store: Store
}

```
**iOS 17 / Swift 5.9 (WWDC23)** — @Observable macro The Combine dependency was removed entirely. @Observable is a Swift macro that instruments the class at compile time for fine-grained, per-property observation. Views now only re-render when a property they *actually read* changes — not when any property on the object changes. No more @Published, no more Combine import. On the view side, @ObservedObject is replaced by plain @State or let/var for passed instances, and @EnvironmentObject is replaced by @Environment.  
```
// iOS 17+ — minimal, no Combine
@Observable
class Store {
    var title: String = ""   // automatically observed
    var isPlaying: Bool = false
}

struct MyView: View {
    // Just use @State for instances owned here, or receive via init
    @State private var store = Store()

    var body: some View {
        Text(store.title)   // only re-renders when `title` changes
    }
}

```
**iOS 14 (WWDC20)** — @StateObject closes the ownership gap @ObservedObject had a critical flaw: if the *view itself* was the one creating the model instance, SwiftUI could recreate the view struct at any time and silently throw away the old object, creating a new one. @StateObject was introduced to fix this — it gives a view *owned, persistent* storage for a reference-type ObservableObject, just like @State does for value types.  
```
// ❌ Dangerous with @ObservedObject — the Store can be re-created unexpectedly
struct PlayerView: View {
    @ObservedObject var store = PodcastPlayerStore()  // recreated if view is recreated
}

// ✅ Correct — @StateObject owns and persists the instance for the view's lifetime
struct PlayerView: View {
    @StateObject private var store = PodcastPlayerStore()  // created once, stable
}

```
The rule of thumb that emerged: **use @StateObject when the view creates the object; use @ObservedObject when the object is passed in from outside.**  
```
// Parent creates and owns it
struct RootView: View {
    @StateObject private var store = PodcastPlayerStore()

    var body: some View {
        PlayerView(store: store)
    }
}

// Child receives it — does NOT own it
struct PlayerView: View {
    @ObservedObject var store: PodcastPlayerStore
}

```
@State is for **value types** (structs, enums, Bool, Int, String…). When SwiftUI recreates the view struct, it copies the value — the storage lives on the framework side and is stable.  
@ObservedObject is for **reference types** (classes). The problem is that when SwiftUI recreates the view struct, if the class instance was created *inside* the view, that initialization runs again and you get a **brand new object** — all previous state in it is gone.  
  

|                       | Value type     | Reference type  |
| --------------------- | -------------- | --------------- |
| View owns it          | @State         | @StateObject    |
| Passed in from parent | let / @Binding | @ObservedObject |
  
@StateObject essentially says *"treat this class instance the way you treat @State — create it once and keep it stable."* Without it, SwiftUI had no way to know whether you wanted a stable instance or a fresh one on each recreation.  
  
  
**Summary timeline:**  

| Era | Protocol/Wrapper | View wrapper | Publisher |
| ------------- | ----------------- | ------------------------------------------------ | ------------------------- |
| iOS 13.0 beta | BindableObject | @ObjectBinding | Manual PassthroughSubject |
| iOS 13.1+ | ObservableObject | @ObservedObject | @Published (Combine) |
| iOS 14+ | ObservableObject | @StateObject (owns) / @ObservedObject (receives) | @Published (Combine) |
| iOS 17+ | @Observable macro | @State (owns) / plain property (receives) | None (Swift observation) |
  
## @EnvironmentObject → @Environment (with @Observable)  
**WWDC19** — @EnvironmentObject injected a BindableObject/ObservableObject into the environment using a type-keyed slot.  
```
// Old
ContentView().environmentObject(Store())

struct Child: View {
    @EnvironmentObject var store: Store
}

```
**iOS 17+** — With @Observable, use the standard @Environment property wrapper with a key path instead. @EnvironmentObject still exists for ObservableObject compatibility, but the modern pattern avoids it.  
```
// Modern
ContentView().environment(Store())   // no "Object" suffix

struct Child: View {
    @Environment(Store.self) var store   // type-safe key path lookup
}

```
  
## @State — Largely unchanged, but scope expanded  
@State remains the tool for view-local source of truth. The key change in the @Observable era is that ****@State can now hold a reference-type @Observable model**** — the framework tracks which properties are read and only re-renders when those specific ones change.  
```
// iOS 17+ — @State holding an @Observable class
@Observable class Counter { var count = 0 }

struct MyView: View {
    @State private var counter = Counter()   // works; fine-grained tracking
}

```
  
## @Binding — Unchanged in concept, extended in reach  
@Binding has remained stable. The $ prefix projection still derives a binding. With @Observable, you can also use @Bindable to get bindings into the properties of an observable object.  
```
// iOS 17+ — @Bindable for observable models
struct EditView: View {
    @Bindable var store: Store   // new in iOS 17

    var body: some View {
        TextField("Title", text: $store.title)   // binding into @Observable property
    }
}

```
  
## onReceive + Combine publishers — Still valid, less often needed  
onReceive and Combine remain fully supported. However, with @Observable and Swift Concurrency (async/await), many use cases (timers, notifications, model updates) are handled through task {} modifiers and AsyncSequence instead, making raw Combine usage less common in new code.  
```
// Modern alternative to onReceive for a timer
.task {
    for await _ in AsyncStream(...)  { ... }
}

```
  
## Key Takeaways  
* **Every data read is a dependency.** When a view reads a piece of data, SwiftUI automatically tracks that as a dependency and re-renders the view whenever the data changes — no manual invalidation needed.  
* **Single source of truth.** Duplicated state leads to bugs; data should live in one place and be referenced everywhere else via bindings or environment objects.  
* **Views are a function of state, not a sequence of events.** You describe the UI given the current state; you never mutate the view hierarchy directly.  
* **@State** is for view-local, value-type data owned and persisted by the framework. Always mark it private.  
* **@Binding** creates a reference to an external source of truth, letting a child view read and write a value without owning it.  
* **@ObjectBinding** connects a view to a reference-type model that conforms to BindableObject, enabling automatic updates when that model publishes changes via Combine.  
* **@EnvironmentObject** lets you inject a BindableObject into the environment so any descendant view can depend on it without passing it hop-by-hop through initializers.  
* **Publishers (Combine) are the single abstraction for external events** — timers, notifications, network — and onReceive wires them directly into SwiftUI's update cycle.  
  
## When to Use  

| Tool | Use when… |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Swift property | View receives read-only data from its parent; no mutation needed. |
| @State | Data is truly owned by this view (e.g., highlight state of a button), value type, and must not be shared. Start here for prototyping, but reconsider before shipping. |
| @Binding | A child needs to read and mutate a value owned by an ancestor. Perfect for reusable components (toggles, text fields, sliders). |
| @ObjectBinding | You have an existing reference-type model (database, network layer) and want SwiftUI to react to its changes. Requires explicit passing at initialization. |
| @EnvironmentObject | The same model needs to be available throughout a deep hierarchy without threading it through every intermediate initializer. |
| onReceive | A view needs to react to a Combine publisher (timer, notification, async stream). |
  
## Code-Level Details  
* **@State** allocates persistent storage on the framework side; you must always provide an initial value. Views may be recreated frequently — the framework preserves state storage across those recreations.  
* **$ prefix** (dollar sign) on a @State or @ObjectBinding property produces a Binding<T> that can be passed to child views or SwiftUI components.  
* **BindableObject protocol** (WWDC19 / Swift 5.1 era — later renamed ObservableObject in iOS 13.1+) requires a didChange publisher (PassthroughSubject). Call .send() on it whenever the model mutates.  
* **withAnimation {}** wraps a state mutation to automatically animate the resulting view changes; SwiftUI figures out the correct transition to the new state.  
* Framework components like Toggle, TextField, and Slider all accept Binding — they never own the data themselves.  
* EnvironmentObject is injected via the .environmentObject(_:) modifier on an ancestor view; failure to provide it at runtime causes a crash, so inject at the root or in previews.  
* Publishers passed to onReceive **must emit on the main thread** — use Combine's .receive(on: RunLoop.main) operator.  
  
## Swift Code Snippets  
## 1. Basic @State — Play/Pause Toggle  
@State allocates persistent storage for a value and marks the owning view as a dependency. When the value changes, SwiftUI recomputes the view's body.  
```
struct PlayerView: View {
    let episode: Episode

    @State private var isPlaying: Bool = false   // Source of truth, owned by this view

    var body: some View {
        VStack {
            Text(episode.showTitle)
            Text(episode.episodeTitle)

            Button(action: { self.isPlaying.toggle() }) {
                Image(systemName: isPlaying ? "pause.circle" : "play.circle")
            }
        }
    }
}

```
## 2. @Binding — Reusable PlayButton Component  
@Binding lets a child view read and mutate a value without owning it. Pass the binding using the $ prefix on the parent's @State property.  
```
// Child: does NOT own the value
struct PlayButton: View {
    @Binding var isPlaying: Bool   // Reference, no initial value

    var body: some View {
        Button(action: { self.isPlaying.toggle() }) {
            Image(systemName: isPlaying ? "pause.circle" : "play.circle")
        }
    }
}

// Parent: owns the state, passes a binding with $
struct PlayerView: View {
    let episode: Episode
    @State private var isPlaying: Bool = false

    var body: some View {
        VStack {
            Text(episode.showTitle)
            PlayButton(isPlaying: $isPlaying)   // $ derives a Binding<Bool>
        }
    }
}

```
## 3. Animating State Changes with withAnimation  
Wrap any state mutation in withAnimation to let SwiftUI produce smooth, correct transitions automatically.  
```
Button(action: {
    withAnimation {
        self.isPlaying.toggle()
    }
}) {
    Image(systemName: isPlaying ? "pause.circle" : "play.circle")
}

```
## 4. BindableObject — External Reference-Type Model  
Conform your existing model to BindableObject by providing a PassthroughSubject publisher and calling .send() on every mutation. (Note: In iOS 13.1+ this protocol was renamed to ObservableObject with @Published.)  
```
import Combine

class PodcastPlayerStore: BindableObject {
    // SwiftUI subscribes to this publisher to detect changes
    var didChange = PassthroughSubject<Void, Never>()

    var currentEpisode: Episode? {
        didSet { didChange.send() }
    }

    var episodes: [Episode] = [] {
        didSet { didChange.send() }
    }

    func advance() {
        // ... update currentEpisode
        didChange.send()
    }
}

```
## 5. @ObjectBinding — Connecting a View to the Model  
Add @ObjectBinding to a view property to create an explicit dependency. Pass the model at the call site.  
```
struct PlayerView: View {
    @ObjectBinding var store: PodcastPlayerStore   // Explicit dependency at init

    var body: some View {
        VStack {
            Text(store.currentEpisode?.title ?? "Nothing playing")
            Button("Next") { self.store.advance() }
        }
    }
}

// Usage:
let store = PodcastPlayerStore()
PlayerView(store: store)

```
## 6. @EnvironmentObject — Implicit Injection Through the Hierarchy  
Inject the model once at a root view; any descendant can pull it out without needing it passed through every intermediate initializer.  
```
// Root / scene entry point
ContentView()
    .environmentObject(PodcastPlayerStore())

// Any descendant — no need to pass through intermediate views
struct NowPlayingBar: View {
    @EnvironmentObject var store: PodcastPlayerStore

    var body: some View {
        Text(store.currentEpisode?.title ?? "—")
    }
}

```
## 7. onReceive — Reacting to a Combine Publisher  
Use onReceive to subscribe a view to any Combine publisher (timer, notification, etc.). The closure runs on publisher emissions and can mutate @State.  
```
struct PlayerView: View {
    @State private var currentTime: TimeInterval = 0
    let timer = Timer.publish(every: 1, on: .main, in: .common).autoconnect()

    var body: some View {
        VStack {
            Text(formattedTime(currentTime))
        }
        .onReceive(timer) { _ in
            self.currentTime += 1   // Mutate state; SwiftUI re-renders the label
        }
    }
}

```
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  

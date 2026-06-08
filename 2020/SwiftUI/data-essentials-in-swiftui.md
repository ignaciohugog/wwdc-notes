# WWDC2020 — Data Essentials in SwiftUI

**URL:** https://developer.apple.com/videos/play/wwdc2020/10040/
**Topic:** SwiftUI

---

## TL;DR
Choose the right property wrapper (@State, @Binding, @StateObject, @ObservedObject, @EnvironmentObject) by asking three questions for every view: what data it needs, how it manipulates it, and who owns it.

---

## Key Takeaways
- **@State** is for transient UI state local to a view — SwiftUI owns and manages its storage
- **@Binding** passes a read-write reference to state owned elsewhere, no ownership transfer
- **@StateObject** ties an ObservableObject's lifecycle to the view — use this when the view creates the object
- **@ObservedObject** creates a dependency on an ObservableObject without owning its lifecycle
- **@EnvironmentObject** propagates a shared object through the hierarchy without explicit passing
- **@SceneStorage** persists per-scene UI state (e.g. selected tab) across launches
- **@AppStorage** wraps UserDefaults for app-wide persistent settings
- View `body` must be a pure function — no side effects, no allocations inside it

---

## When to Use
- Use `@State` for simple, local UI state (expanded/collapsed, text field contents)
- Use `@Binding` when a child view needs to mutate state owned by a parent
- Use `@StateObject` when a view creates and owns a reference-type model — never use `@ObservedObject` for objects you instantiate inline (they'll be re-created on every render)
- Use `@ObservedObject` when the model is injected from outside (parent passes it in)
- Use `@EnvironmentObject` to avoid threading a model through many intermediate views
- Use `@SceneStorage` for navigation selection or editor state that should survive backgrounding
- Use `@AppStorage` for user preferences that apply across the whole app

---

## Code-Level Details
- `ObservableObject` + `@Published` is the foundation for reference-type models
- `@StateObject` was introduced in iOS 14 / macOS 11 specifically to fix the lifecycle bug of `@ObservedObject` with inline init
- `@AppStorage` key is a string matching a UserDefaults key; supports Bool, Int, Double, String, URL, Data
- `@SceneStorage` key is per-scene — multiple windows get independent values
- Wrap multi-property UI state in a `struct` with `mutating` methods, stored as `@State` — mutations are atomic and trigger a single re-render
- `@EnvironmentObject` crashes at runtime if the object isn't injected with `.environmentObject(_:)` — no compile-time check

---

## Swift Code Snippets

### @State with a Struct — Grouping Related UI State
Instead of multiple `@State` booleans, group related UI state into a struct for atomic mutations.

```swift
struct EditorConfig {
    var isPresented = false
    var note = ""
    var progress: Double = 0

    mutating func present(initialProgress: Double) {
        progress = initialProgress
        note = ""
        isPresented = true
    }
}

struct BookView: View {
    @State private var editorConfig = EditorConfig()

    var body: some View {
        Button("Edit") { editorConfig.present(initialProgress: 0.5) }
    }
}
```

### @Binding — Passing Write Access to a Child View
`@Binding` lets a child view mutate state without owning it; use `$` prefix to pass the binding.

```swift
struct ProgressEditor: View {
    @Binding var editorConfig: EditorConfig

    var body: some View {
        TextEditor(text: $editorConfig.note)
    }
}

// Parent passes binding with $
ProgressEditor(editorConfig: $editorConfig)
```

### @StateObject vs @ObservedObject — The Critical Difference
Use `@StateObject` when the view creates the object; `@ObservedObject` creates a new instance on every render.

```swift
// BAD: store is re-created every time body is called
struct ReadingList: View {
    @ObservedObject var store = ReadingListStore()
}

// GOOD: store is created once and kept alive for the view's lifetime
struct ReadingList: View {
    @StateObject var store = ReadingListStore()
}
```

### ObservableObject Model
Define your model as a class conforming to `ObservableObject`; mark mutable properties with `@Published`.

```swift
class CurrentlyReading: ObservableObject {
    let book: Book
    @Published var progress = ReadingProgress()
    @Published var isFinished = false

    var currentProgress: Double {
        isFinished ? 1.0 : progress.currentValue
    }
}
```

### App-Level @StateObject — Single Source of Truth
Place the root model in the `App` struct using `@StateObject` and inject it into the scene.

```swift
@main
struct BookClubApp: App {
    @StateObject private var store = ReadingListStore()

    var body: some Scene {
        WindowGroup {
            ReadingListViewer(store: store)
        }
    }
}
```

### @SceneStorage — Restoring Per-Scene UI State
`@SceneStorage` persists lightweight UI state (like selected item ID) per scene, surviving backgrounding.

```swift
struct ReadingListViewer: View {
    @SceneStorage("selection") var selection: String?

    var body: some View {
        NavigationView {
            ReadingList(selection: $selection)
        }
    }
}
```

### @AppStorage — Persistent User Preferences
`@AppStorage` wraps a UserDefaults key and triggers view updates when the value changes.

```swift
struct BookClubSettings: View {
    @AppStorage("updateArtwork") private var updateArtwork = true
    @AppStorage("syncProgress") private var syncProgress = true

    var body: some View {
        Form {
            Toggle("Update Artwork", isOn: $updateArtwork)
            Toggle("Sync Progress", isOn: $syncProgress)
        }
    }
}
```

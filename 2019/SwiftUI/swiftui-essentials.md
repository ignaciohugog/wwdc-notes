# WWDC19 SwiftUI Essentials  
URL: https://developer.apple.com/videos/play/wwdc2019/216/  
  
## TL;DR  
SwiftUI introduces a declarative, composable UI framework that lets you build fully-featured, accessible, cross-platform interfaces with significantly less code than UIKit or AppKit.  
  
## Key Takeaways  
* **Declarative over imperative**: You describe *what* you want (like ordering from a menu) rather than issuing step-by-step instructions. SwiftUI handles the rendering.  
* **Views are lightweight structs**, not heavyweight classes — storage for appearance is distributed across modifier views rather than inherited by every view.  
* **Modifiers are chainable and order-dependent**: Each modifier wraps the previous view in a new view, making visual effect ordering explicit and predictable.  
* **@State and Binding** are the core data primitives: @State creates managed persistent storage; $binding exposes a read/write reference to another view's state.  
* **Controls are purpose-defined, not appearance-defined**: Button, Toggle, Picker, and Stepper adapt their look automatically to context (form, watchOS, macOS, accessibility, etc.).  
* **The Environment** propagates shared context (layout direction, enabled state, color scheme) down the hierarchy automatically; views can read it with @Environment.  
* **Navigation** is declarative: NavigationView + NavigationButton on iPhone becomes a master-detail SplitView on iPad/macOS automatically.  
* **ForEach** enables data-driven view generation without any visual decoration of its own — it just adds its content into the parent container.  
  
## When to Use  
* **New apps**: SwiftUI is the shortest path to a complete, accessible, cross-platform app — start here unless you have specific UIKit dependencies.  
* **Existing apps**: SwiftUI integrates alongside UIKit/AppKit (see the "Integrating SwiftUI" session), so you can adopt it incrementally in new screens or components.  
* **Data-driven lists**: List + ForEach automatically handles insertions, deletions, and default animations when underlying data changes.  
* **Multi-platform targets**: Use the same Form, Toggle, Picker, and NavigationView code for iOS, iPadOS, macOS, and watchOS — the framework adapts the look and feel.  
* **Accessibility-first design**: Controls that include a label automatically work with VoiceOver and Voice Control with no extra code.  
  
## Code-Level Details  
* **View protocol** requires only one property: var body: some View. The some keyword uses Swift's opaque return types to infer the concrete return type.  
* **@ViewBuilder** is a function builder attribute on closure parameters (e.g., VStack's content) that lets you list views declaratively with if/else inside.  
* **@State** on a property tells SwiftUI to create and manage backing storage; changes to it trigger a body re-evaluation.  
* **Binding<T>** (accessed via $propertyName) is a read/write reference — pass it to controls like Toggle(isOn:) or Stepper(value:).  
* **@Environment(\\.isEnabled)** lets custom views read the ambient disabled state and react accordingly (e.g., reduce saturation).  
* **.environment(_:_:)** modifier overrides an environment value for a subtree.  
* **NavigationBarTitle modifier** sends information *upward* to a NavigationView ancestor using the **Preferences** system (information flowing up vs. Environment flowing down).  
* **TabbedView** (WWDC19 name; later renamed TabView) wraps multiple root views with a .tabItemLabel modifier to populate the tab bar.  
* **Picker styles**: .radioGroup forces a radio-button layout on macOS; on iOS inside a Form, the default style becomes a navigation-push row automatically.  
* **Conditionalizing modifiers vs. conditionalizing views**: Putting a condition *inside* a modifier (e.g., .rotationEffect(flipped ? .degrees(180) : .zero)) gives SwiftUI enough information to animate the transition smoothly. Switching between two structurally different views with an if/else produces a crossfade by default.  
  
## Swift Code Snippets  
## Defining a Custom View  
Every custom view is a struct conforming to View. The body property returns the view's content using some View for type inference.  
```
struct OrderHistory: View {
    var previousOrders: [Order]

    var body: some View {
        List(previousOrders) { order in
            OrderCell(order: order)
        }
    }
}

```
  
## Using @State and Binding  
@State declares managed storage. Prefix with $ to pass a Binding to a child control so it can read and write the value directly.  
```
struct OrderForm: View {
    @State private var order = Order()

    var body: some View {
        VStack {
            // Read-only access
            Text("Quantity: \(order.quantity)")

            // Pass a Binding — stepper can mutate order.quantity directly
            Stepper("Quantity", value: $order.quantity, in: 1...10)

            // Toggle with binding to a Bool on the model
            Toggle("Include Salt", isOn: $order.includeSalt)
        }
    }
}

```
  
## Chaining Modifiers (Order Matters)  
Modifiers wrap the previous view. Background is applied *before* padding here — padding falls outside the colored area. Swap the order to fix it.  
```
// ❌ Padding is outside the background
Text("Avocado Toast")
    .background(Color.green)
    .padding()

// ✅ Padding is inside the background
Text("Avocado Toast")
    .padding()
    .background(Color.green)

```
  
## Conditionalizing a Modifier vs. a View  
Conditionalizing a modifier argument enables smooth animation. Conditionalizing the entire view produces a crossfade.  
```
struct AppIconView: View {
    var flipped: Bool

    var body: some View {
        // ✅ Single view, animated rotation
        Image("AppIcon")
            .rotationEffect(flipped ? .degrees(180) : .zero)

        // ❌ Two different views — SwiftUI fades between them
        // if flipped {
        //     Image("AppIcon").rotationEffect(.degrees(180))
        // } else {
        //     Image("AppIcon")
        // }
    }
}

```
  
## Data-Driven Views with ForEach  
ForEach maps a collection to views without adding visual chrome. Here it generates Picker options from an enum's allCases.  
```
enum Spread: String, CaseIterable, Identifiable {
    case none, butter, creamCheese, hummus
    var id: Self { self }
}

struct SpreadPicker: View {
    @Binding var selection: Spread

    var body: some View {
        Picker("Spread", selection: $selection) {
            ForEach(Spread.allCases) { spread in
                Text(spread.rawValue.capitalized)
                    .tag(spread)
            }
        }
    }
}

```
  
## Reading the Environment in a Custom View  
@Environment reads ambient values injected by ancestor views or the system. Here it dims a custom view when it's been disabled via .disabled().  
```
struct EggLocationPicker: View {
    @Environment(\.isEnabled) private var isEnabled
    @State private var location = CGPoint(x: 100, y: 100)

    var body: some View {
        ZStack {
            Image("Toast")
            Image("Egg")
                .position(location)
                .gesture(
                    DragGesture().onChanged { value in
                        location = value.location
                    }
                )
        }
        .saturation(isEnabled ? 1 : 0)   // grey-out when disabled
    }
}

```
  
## Navigation: iPhone Stack → iPad SplitView  
Providing two root views to NavigationView automatically produces a master-detail split on iPad/macOS and a push stack on iPhone.  
```
struct ContentView: View {
    var body: some View {
        NavigationView {
            // Master
            OrderHistoryList()

            // Detail placeholder (shown when nothing is selected on iPad)
            Text("Select an order to see details")
        }
    }
}

struct OrderHistoryList: View {
    var orders: [Order] = []

    var body: some View {
        List(orders) { order in
            NavigationLink(destination: OrderDetailView(order: order)) {
                OrderCell(order: order)
            }
        }
        .navigationBarTitle("Order History")
    }
}

```
  
## Wrapping Screens in Tabs  
TabView (called TabbedView in WWDC19) groups top-level screens. Each child declares its tab item with .tabItem.  
```
struct RootView: View {
    var body: some View {
        TabView {
            NavigationView {
                OrderForm()
                    .navigationBarTitle("New Order")
            }
            .tabItem {
                Label("Order", systemImage: "cart")
            }

            OrderHistory()
                .tabItem {
                    Label("History", systemImage: "clock")
                }
        }
    }
}

```

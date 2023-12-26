**What is the structure of a SwiftUI app and how does it differ from a UIKit app?**
> In a `SwiftUI` app, the main entry point is the `SceneDelegate`, which sets up the initial `UI` of the app and manages the lifecycle of the app’s scenes. The main difference between `SwiftUI and UIKit` is that `SwiftUI` uses a `declarative` syntax, meaning that you describe the desired state of the UI rather than manually updating it through code.

**@AppStorage**
> reads and writes values from NSUserDefaults, which will automatically reinvoke your view’s body property when the value changes and will refresh your UI if that key changes.

**@Binding**
> refers to value type data owned by a different view. Changing the binding locally changes the remote data too, a connection between 2 things

**@Environment**
> lets us read data from the system, such as `color scheme`, `accessibility` options, and `trait collections`, but you can add your own keys here if you want.

**@EnvironmentObject**
> shared with many views in your app automatically stay updated when that data changes, reads a shared object that we placed into the environment.

~~**@FetchRequest**~~ @Model
> starts a Core Data fetch request for a particular entity.


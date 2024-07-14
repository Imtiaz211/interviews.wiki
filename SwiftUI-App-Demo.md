# SwiftUI Demo
```swift
struct ContentView: View {
    var myText: String
    
    init() {
        // Perform setup or initialization here
        myText = "Welcome to SwiftUI!"
    }
    
    var body: some View {
        Text(myText)
    }
}
```
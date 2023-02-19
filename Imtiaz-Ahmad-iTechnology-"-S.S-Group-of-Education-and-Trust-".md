# Learning Organization Concepts.

# Classes have designed initializer but Struct has inbuilt designed initilizer
```swift
class Person {
    var name: String
    var age: String
    init(name: String) { // Explicitely designated initilizeer
        self.name = name
        self.age = "20"
    }
    convenience init (age: String) {
        self.init(name: "Imtiaz") // Designated initializer mandatory for conveniance
        self.age = age
    }
    required init?() {
        self.name = "Imtiaz Ahmad"
        self.age = "20"
        return nil
    }
}
struct Employee {
    var name: String // Inbuild designated initilizer
}

```
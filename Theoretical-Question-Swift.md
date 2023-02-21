# Tight Coupling

```swift
Tight coupling is almost always inappropriate for RESTful API design
Tight coupling is when a group of classes are highly dependent on one another.

This scenario arises when a class assumes too many responsibilities, or when one concern is spread over many classes rather than having its own class.

Loose coupling is achieved by means of a design that promotes single-responsibility and separation of concerns.

A loosely-coupled class can be consumed and tested independently of other (concrete) classes.
Interfaces are a powerful tool to use for decoupling. Classes can communicate through interfaces rather than other concrete classes, and any class can be on the other end of that communication simply by implementing the interface.

#### Example of tight coupling:
```

# How to do App Thinning? Show me the real stuff!
* There are three ways to do App Thinning. All are independent and have specific purpose.

[*]Slicing
[*]Bitcode
[*]On-Demand Resources
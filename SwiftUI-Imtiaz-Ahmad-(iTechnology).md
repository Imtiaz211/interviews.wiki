# How can you use the reduce operator in Combine
```swift
let numbers = [1, 2, 3, 4, 5]
@State private var cancellable = Set<AnyCancellable>()
let publisher = numbers.publisher

publisher
    .reduce(0, +)
    .sink(receiveValue: { sum in
        print("The sum is: \(sum)")
    })
    .store(in: &cancellables)
```
# How can you use the scan operator in Combine?
```swift
let numbers = [1, 2, 3, 4, 5]
@State private var cancellable = Set<AnyCancellable>()
let publisher = numbers.publisher

publisher
    .scan(0, +)
    .sink(receiveValue: { total in
        print("The running total is: \(total)")
    })
    .store(in: &cancellables)
```
# How can you use the debounce operator in Combine?
```swift 
private var bag = Set<AnyCancellable>()

let future = Future<Int, Never> { promise in
    promise(.success(1))
}

future
.debounce(for: .seconds(0.5), scheduler: DispatchQueue.main)
.sink(
    receiveCompletion: { 
         print($0) // Called
    },
    receiveValue: { 
        print($0)  // Not called
    }
)
.store(in: &bag)
```
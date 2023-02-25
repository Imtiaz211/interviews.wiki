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
# How can you use the map operator in Combine?
```swift
let numbers = [1, 2, 3, 4, 5]
@State private var cancellable = Set<AnyCancellable>()
let publisher = numbers.publisher

publisher
    .map { $0 * $0 }
    .sink(receiveValue: { value in
        print("The squared value is: \(value)")
    })
    .store(in: &cancellables)
```
# How can you use the zip operator in Combine?
```swift
let namePublisher = user.namePublisher
let agePublisher = user.agePublisher
@State private var cancellable = Set<AnyCancellable>()
Publishers.Zip(namePublisher, agePublisher)
    .sink(receiveValue: { name, age in
        print("Name: \(name), Age: \(age)")
    })
    .store(in: &cancellables)
```
# How can you use the flatMap operator in Combine?
```swift

let publisher = URLSession.shared.dataTaskPublisher(for: url)
    .map { $0.data }
    .decode(type: User.self, decoder: JSONDecoder())
    .flatMap { user in
        user.fetchAvatar()
    }
    .sink(receiveCompletion: { completion in
        switch completion {
        case .failure(let error):
            print(error)
        case .finished:
            break
        }
    }, receiveValue: { avatar in
        // update UI with avatar
    })
```
# How can you use the compactMap operator in Combine?
```swift
@State private var cancellable = Set<AnyCancellable>()
let publisher = emailTextField.publisher(for: .editingChanged)
    .map { $0.text }
    .compactMap { email in
        guard email.isValidEmail() else { return nil }
        return email
    }
    .sink(receiveValue: { email in
        print("Valid email: \(email)")
    })
    .store(in: &cancellables)
```
# How can you use the throttle operator in Combine?
```swift
let publisher = searchTextField.publisher(for: .editingChanged)
    .map { $0.text }
    .throttle(for: .seconds(1), scheduler: DispatchQueue.main, latest: true)
```
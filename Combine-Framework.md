**What is the Combine framework?**
> The `Combine` framework is a reactive programming framework introduced by Apple in WWDC 2019. It enables developers to manage and respond to asynchronous events and data streams in a declarative and functional way.

**What are the main components of the Combine framework?**
> The main components of the `Combine framework` are `Publishers`, `Subscribers`, and `Operators`. `Publishers` emit values, `Subscribers` receive and process those values, and `Operators transform` the values emitted by `Publishers`.

**What is PassthroughSubject**
> it confirm `Subject protocol`, it doesn't occupy any state,and drop any value or pass, it will initialized without anyvalue
><br>`var` subject = `PassThroughSubject`<String, Error>()<br>

**What is CurrentValueSubject**
> It confirm `Subject protocol`, wraps a single value and publishes a new element whenever the value changes. 
><br>`let subject` = CurrentValueSubject<State, Error>(.pending)<br>

**How does Combine differ from ReactiveCocoa or RxSwift?**
> `Combine` is a native framework for iOS, whereas `ReactiveCocoa` and `RxSwift` are `third-party` libraries. `Combine` also has a simpler API and a more `Swift-like syntax`, making it easier for developers to learn and use.

**How do you create a publisher in Combine?**
> To create a `publisher` in Combine, you can use the `Publishers` factory class or create your own custom `publisher` by conforming to the `Publisher protocol`.
> <br>`class` TimerPublisher: Publisher {<br>
>     typealias Output = Date
><br>    typealias Failure = Never<br>

> func receive(S)(Subscriber : S) where S : Subscriber, TimerPublisher.Failure = S.Failure, TimerPublisher.Output = S.Ouput {
> <br>   let subscription = TimerSubscription(subscriber: subscriber)<br>
>        subscriber.receive(subscription: subscription)
> <br> }<br>
> }

**How do you create a subscriber in Combine?**
>To create a `subscriber` in Combine, you can use the Subscribers factory class or create your own custom subscriber by conforming to the `Subscriber protocol`.

**What are the two ways to cancel a subscription in Combine?**
> The two ways to cancel a `subscription` in Combine are to call the `cancel()` method on the subscriber or to call the `subscription.cancel()` method on the returned Subscription object.

**What is a subject in Combine?**
> A `subject` in Combine is a special kind of publisher that can also receive values and pass them on to its subscribers.

**How can you merge two publishers in Combine?**
>To merge two publishers in Combine, you can use the `merge() operator`.

**How can you filter the values emitted by a publisher in Combine?**
> To filter the values emitted by a publisher in Combine, you can use the `filter() operator`.

**How can you handle errors in Combine?**
> To handle errors in `Combine`, you can use the `catch() operator`, which allows you to specify a closure that will be called when an error occurs. You can also use `tryCatch operator` to handle errors in a more elegant way.

**How can you use the reduce operator in Combine?**
> The `reduce operator` allows you to accumulate the values emitted by a publisher and return the final result.
><br>let numbers = [1, 2, 3, 4, 5]<br>
>`@State private` var cancellables = Set<AnyCancellable>()
><br>`let publisher` = numbers.publisher<br>

>publisher
><br>    .reduce(0, +)<br>
>    .sink(receiveValue: { sum in
><br>       print("The sum is: \(sum)")<br>
>    })
 ><br>   .store(in: &cancellables)<br>


**How can you use the scan operator in Combine?**
> The `scan operator` is similar to reduce, but it emits the intermediate results as well as the final result.
><br>let numbers = [1, 2, 3, 4, 5]<br>
>`@State private` var cancellables = Set<AnyCancellable>()
><br>let publisher = numbers.publisher<br>

>publisher
><br>    .scan(0, +)<br>
>    .sink(receiveValue: { total in
><br>        print("The running total is: \(total)")<br>
>    })
><br>    .store(in: &cancellables)<br>
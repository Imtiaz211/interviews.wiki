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

> `func` receive<S>(subscriber: S) where S : Subscriber, 
><br>                                         TimerPublisher.Failure == S.Failure, <br>
>                                         TimerPublisher.Output == S.Ouput {
> <br>   let subscription = TimerSubscription(subscriber: subscriber)<br>
>        subscriber.receive(subscription: subscription)
>  <br>}<br>
> }
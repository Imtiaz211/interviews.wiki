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


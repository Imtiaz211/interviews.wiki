**What is PassthroughSubject**
> it confirm `Subject protocol`, it doesn't occupy any state,and drop any value or pass, it will initialized without anyvalue
><br>`var` subject = `PassThroughSubject`<String, Error>()<br>

**What is CurrentValueSubject**
> It confirm `Subject protocol`, wraps a single value and publishes a new element whenever the value changes. 
><br>`let subject` = CurrentValueSubject<State, Error>(.pending)<br>
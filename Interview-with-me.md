**@autoclosure?**
> The @autoclosure attribute can be applied to a closure parameter for a function, and automatically creates a closure from an expression you pass in.
1. Parameter in a function can be replaced with a closure that takes no parameter and returns back a value of the same type as the parameter.
2. Such closure parameters can be marked with an @autoclosure attribute.
3. No need to put braces around such @autoclosure-d parameters. Value, another function or an expression passed is wrapped with braces automatically.
4. Another function used as that marked closure parameter is not executed until it will be called explicitly from the function body.

**@nonescapting?**
>When passing a closure as a function argument, the closure gets executed with the function’s body and returns the compiler back. As the execution ends, the passed closure goes out of scope and has no more existence in memory.

**@escaping?**
>When passing a closure as a function argument, the closure is being preserved to be executed later and the function's body gets executed, returning the compiler back as the execution ends, the scope of the passed closure exists and has existence in memory, till the closure gets executed.
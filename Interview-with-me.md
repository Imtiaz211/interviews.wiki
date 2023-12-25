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

**Difference between closure & Blocks?**
>The main difference is that a block simply groups instructions together (for example the body of a while statement), while a closure is a variable that contains some code that can be executed. If you have a closure usually you can pass it as a parameter to functions

**Difference between closure & Callback?**
>A closure is a function that captures local variables to be used in a scope outside of the local scope. A callback is a hook for a function to be attached to so that when an action is needed the function can be called to provide a result or affect. 

**Design Pattern?**
>1. Creational: Singleton.
2. Structural: Decorator, Adapter, Facade.
3. Behavioral: Observer, and, Memento
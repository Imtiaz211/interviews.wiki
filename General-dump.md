**Big O Notation**
> `Big O` Notation is a way to represent how long an algorithm will take to execute.
**Constant time – O (1)**
> Constant time algorithms will always take same amount of time to be executed.
> <br>`var` arr = [ 1,2,3,4,5];<br>
>arr[2]; // => 3
><br>Other examples include: push() and pop() operations on an array.<br>

**Linear time – O (n)**
> An algorithm has a linear time complexity if the time to execute the algorithm is directly proportional to the input size `n`.
><br>`var` arr2 = [apple, htc,samsung, sony, motorola]; //=> 5 steps"<br>

**Logarithmic time – O (log n)**

**Quadratic time – O (n^2)**

**Cubic time – O (n^3)**

**Set a target launch duration or App Launch Time**
> 1. Write a test to create consistent monitoring and prevent regressions.
> 2. Removing 3rd party `dependency` could also be an option.
> 3. Some frameworks can be replaced by system libraries which will result in better app launch performance.
> 4. Stop converting unnecessary objects to `AnyHashable`.
> 5. Changing `String(describing:)` to `ObjectIdentifier()`.
> 6. Use `autorelease` pools.
> 7. Use `weak` references to avoid memory leaks.
> 8. Use caching.
> 9. Minimize the number of `network requests`.

>XCTApplicationLaunchMetric
><br>import XCTest<br>

>`final` class AppLaunchTimeTests: XCTestCase {

> <br>    /// Measure warm launch over 5 iterations (after one throw-away launch)<br>
>    func testLaunchPerformance() throws {
> <br>        // This measures how long it takes to launch your application.<br>
>        measure(metrics: [XCTApplicationLaunchMetric(waitUntilResponsive: true)]) {
>    <br>        XCUIApplication().launch()<br>
>        }
><br>    }<br>
>}

**UI logic and business logic what is the difference, you ask?**
> Business logic is the programming that manages communication between an end user interface and databases.

**What is semaphore**
> `Semaphores` give us the ability to control access to a shared resource by multiple threads. A `semaphore` consists of a threads queue and a counter value (type Int).

> [!IMPORTANT]
> `Socket.IO` is a JavaScript library for real-time web applications(Instant messengers, Push Notifications, Online Gaming).
> <br> providing a bi-directional communication channel between a client and a server. <br>
> The `socket communication` relies on the client-server logic, where a persistent connection between a server and a client always exists.



**Explain View Controller Lifecycle events order**
> `LoadView` - Creates the view that the controller manages. It’s only called when the view controller is created and only when done programmatically.
> <br>`viewDidLoad` - Called after the controller’s view is loaded into memory. It’s only once called when the view is created.<br>
> `viewDidAppear` - Notifies the view controller that its view was added to a view hierarchy.
> <br>`viewWillAppear` - it’s called whenever the view is presented on the screen. In this step the view has bounds defined but the orientation is not applied.<br>
> `viewWillLayoutSubviews` - Called to notify the view controller that its view is about to layout its subview. This method is called every time the frame changes.
> <br>`viewDidLayoutSubviews` - Called to notify the view controller that its view has just laid out its subviews. Make additional changes here after the view lays out its subviews.<br>
> `viewWillDisappear` - Before the transition to the next view controller happens and the origin view controller gets removed from screen, this method gets called.
> <br>`viewDidDisappear` - After a view controller gets removed from the screen, this method gets called. You usually override this method to stop tasks that should not run while a view controller is not on screen.<br>

**What are the most important application delegate methods a developer should handle**
> 1. application: willFinishLaunchingWithOptions.
> 2. applicationDidBecomeActive
> 3. applicationWillResignActive
> 4. applicationDidEnterBackground
> 5. applicationWillEnterForeground
> 6. applicationWillTerminate
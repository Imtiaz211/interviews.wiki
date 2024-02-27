**Flutter Interview Questions and Answers**
1. Why is Flutter preferred over other mobile app developing tools?
> `Flutter` is a free and open-source mobile UI framework, introduced by Google in `May 2017`. Flutter enables you to develop a native mobile app using only `one codebase`. This implies you may design two separate apps using the same programming language and codebase (for iOS and Android). Flutter is preferred over other mobile app development tools like Java and React Native due to a myriad(ˈमिरिअड्)बहुत बड़ी संख्या,अनगिनत of reasons. A few of them are: Flutter supports cross-platform development Programming in Flutter is extremely easy and flexible The building process in Flutter is much faster than that in all its competitors.
2. What are packages and plugins in Flutter?
> A `package` is a set of `classes`, `interfaces`, and `sub-packages` that allow users to create modular code that can be shared easily. Instead of starting from scratch, using packages can help construct applications fast. In Flutter, you may use a package to add new widgets or functionality to an app. On the other hand, a plugin is a piece of software that enhances your app's functionality. Plugins play a crucial role in the Flutter ecosystem.
3. What are the limitations of Flutter?
> Since Flutter is still a relatively new tool, it has some limitations. They are as follows:
  - The number of third-party libraries is very small
  - The release size of Flutter is larger than expected
  - Flutter requires to be used along with another OOP language, Dart which cannot compete with other OOP languages such as Java, C#
  - Due to Flutter’s limited complexity, mobile ad platforms do not support it
  - Flutter is still not used by a wide audience
4. Why does it generally take a long time to develop a Flutter app?
> Because Flutter generates a device-specific IPA or APK file, building a Flutter application takes substantially longer the first time. This method, which normally takes a long time, uses Xcode and Gradle to build a file.
5. What are keys and how do you use them?
> A set of `IDs` for Widgets, Elements and SemanticsNodes make up the key class. Keys are responsible for preserving the state of widgets when they are updated inside the widget tree. Keys may also be used to modify and rearrange collections of widgets of the same type and defined states. Otherwise, keys may be superfluous to the code, even if they aren't harmful in any manner. Keys are useful when you need to edit a widget tree with stateful widgets, but not when the tree is entirely made up of stateless widgets.

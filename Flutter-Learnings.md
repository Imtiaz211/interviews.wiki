**Learning Flutter**
# 26.10.2024
> Tag, Drag and enter text
  - Widgert Tester Library
    - enterText()
    - tap()
    - drag()
  -  In the test environment, Flutter doesn't automatically rebuild widgets when the state changes.
  - 


## State Management in Flutter
   - Provider 
   - Getx
   - block
     - These statemanagement can work on StatelessWidget without using statefullwidgets.
> The provider package is a popular state management solution for Flutter applications. It offers a flexible and efficient way to manage and share state across your app's components.
  - Provider
  - ChangeNotifier
  - ValueNotifier
  - StreamProvider
## API Call Methods in Dart
   - HTTP
   - Dio
   - chopper
> The flutter popular database package
  - Firebase
  - sqlite
# What is mixin:-> Multiple inheritances are not supported in Dart. Hence, you would need mixins to use multiple inheritance in Flutter,

# Flutter architecture
  - Flutter framework layer
  - Engine Layer
  - Playform Layer
# Constructor in Flutter
  - Named Constructor
  - Standard Constructor
  - factory Constructor.
    - Widgets listing
      - ListView Widget
      - Container Widget
      - MediaQuery Widget
      - SizedBox widget
      - 
    - Lifecycle of StatefullWidget.
      - createState
      - initState
      - didChangeDependencies
      - build
      - didUpdateWidget
      - setState
      - deactivete
      - dispose
# Flutter and Dart Version
  - Flutter 3.24
  - Dart 3.5
- Choose your development platform to get started
  - Windows
  - macOS
  - Linux
  - ChromeOS
> Flutter is an open-source UI software development kit developed by Google, widely popular among companies and developers.

1. Flutter compiles the code to the native language.
2. Startups can easily adopt Flutter and create MVP.
3. Wide platform supports (Android, iOS, Windows, macOS, Linux, Embedded, more coming soon!)
4. Great documentation and ample resources available to learn
5. Large and supportive community!
6. OpenSource!

## Few concepts that you should learn
1. Lists
2. Map
3. Lambda Function
4. mixins =>  it offers similar functionality through extension and mixins in Dart.
5. await and async

## Once you complete the basic dart concepts, feel free to explore Flutter.
   - API calls can be done using different packages available like [http](https://pub.dev/packages/http), [dio](https://pub.dev/packages/dio), [retrofit](https://pub.dev/packages/retrofit), [chopper](https://pub.dev/packages/chopper), etc.
   - Databases are an integral part of any app
     - [Firebase](https://firebase.flutter.dev/docs/overview/)
     - [Supabase](https://supabase.io/)
     - [SQFLite](https://pub.dev/packages/sqflite) (Local database)
     - [Hive](https://pub.dev/packages/hive) (Local database)
     - [Moor](https://pub.dev/packages/moor) (Local database)
> An AnimatedList needs a GlobalKey that keeps track of the widgets while they are being animated. Every time you make a change to the list, you need to update both the backing data list and the global key.

> In Flutter, navigation from one screen to another is possible because of [Navigators](https://docs.flutter.io/flutter/widgets/Navigator-class.html), a simple widget that maintains a stack of Routes, or in simpler terms, a history of visited screens/pages.

**What is a singleton?**
> 1. The `singleton` is a software design pattern that `restricts the instantiation` of a `class to one object`. This is useful when exactly one object is needed to coordinate actions across the system. 
> 2. A `singleton` class returns the `same instance` no matter how many times an application requests it.
> 3. It usually uses lazy loading to create the single instance when it’s needed the first time.

> 1. Singleton Objects stored on heap while static class stored in stack.
> 2. Singleton Objects can have constructor while Static Class cannot.
> 3. Singleton Objects can dispose but not static classes.
> 4. Singleton Objects can clone but not with static class.

      Disadvantage of Singleton
> 1. Unit testing is more difficult (because it introduces a global state into an application).
> 2. This pattern reduces the potential for parallelism within a program, because to access the singleton in a multi-threaded system, an object must be serialized (by locking)

**What is the difference between strut and classes?**
> 1. Classes
     - classes are reference types, 
     - they increase their reference count when passed to a function or assigned to a variable or constant.
     - They also have some extra stuff like inheritance from a superclass, type casting, and deinitializers.
> 2. Structs
     - Structs are called value types. 
     - That means when a struct is assigned to a variable or constant or passed to a function its value is copied instead of increasing its reference count.

**What fast enumeration?**
> `Fast enumeration` is a language feature that allows you to `enumerate over the contents of a collection.`

**What is Struct and enum?**
> `struct & enum` value types. By default, the properties of a value type `cannot be modified` from within its instance methods. However, if you need to modify the properties of your struct or enum within a particular method, you can opt in to `mutating` behavior for that method. `Mutating` is a keyword which enables a function parameter to modify their parameters. But in function it is not required.

**Static function?**
> `Static` functions are invoked by the `class itself`, not by an instance. `Static` functions can not be `overridden.`

**Class Functions?**
> `Class functions` (not instance methods) are also `static` functions but they are `dynamic dispatched` and can be `overridden` by subclasses unlike `static` functions.

**Global Functions?**
> in `Swift` which is `not within a class and access` it anywhere in the project. Example `MyAppName.appUtility()`

**Classes have additional capabilities that structures don’t have?**
> 1. `Inheritance` enables one class to inherit the characteristics of another. `Struct` or `enum` cannot do `inheritance`. But they can confirm protocols.
> 2. Type casting enables you to check and interpret the type of a class instance at runtime.
> 3. `Deinitializers` enable an instance of a `class` to free up any resources it has assigned.
> 4. `Reference` counting allows more than one reference to a class instance.
> 5. Unlike `structures`, `class` instances don’t receive a default memberwise initializer.

> Note: If a `struct variable is private`, `memberwise initializers will` become `private`. we need to provide a public memberwise initializer in that case.
> <br>`Structs` are much safer and bug-free, especially in a multithreaded environment. <br>
> `Swift` value types are kept in the stack.
><br> Even though `struct` and `enum` don’t support inheritance, they are great for `protocol-oriented` programming.<br>
> `Class` is a reference type and is stored in the `heap` part of memory which makes a class comparatively slower than a struct in terms of performance.
><br> A `struct` is created on the stack. So, it is faster to instantiate (and destroy) a struct than a class. <br>

**What is the difference between struct and Enum?**
> 1. Struct cannot have a parameterless constructor
> 2. Struct do not support inheritance.
> 3. Struct can contain enum
> 4. Struct can contain stored property
> 5. struct alwase use computer and store property. stored property must be initialized in struct.

> 1. Enums are a set of integer values.
> 2. Enums define constants.
> 3. Enum cannot contain Struct.

# ENUMERATION STUFF
> Enums in Swift have a few more features like you can add an initializer method or custom methods to extend the functionality.  when creating an instance then you can provide an init method which defaults to one of the member values.

> enum Type {
><br>    case Friend<br>
>    case Family
><br>    case Coworker<br>
>    case Other
>    init() {
><br>        self = .Friend<br>
>    }
><br>}<br>

**Note**
> 1. We can also define functions , properties , extensions and protocols in Enumeration.
> 2. Swift enumeration cases don’t have an integer value set by default, unlike languages like C and Objective-C.
> 3. Enum can hold computerd property but not stored property"

**What is the difference between static and singleton?**
> `Singleton class` can have value when class objects are instantiated between server and client, such a way if three clients want to have a shared data between them singleton can be used. Singleton is not thread safe.

> Static are always just shared and have no instance but multiple references. 


```swift
# You introduce enumerations with the <enum> keyword and place their entire definition within a pair of braces.
enum APIErrorMessage {
    case movieGenerEM
    case searchMovieEM
    case MovieDetailsEM
    
    var test: String {
        return "Enum computed propery"
    }
    init() {
        self = .searchMovieEM
    }
    func getErrorMessage() -> String {
        switch self {
            case .MovieDetailsEM :return "Unable to fetch generes"
            case .searchMovieEM:return "No result found for searched movie"
            case .movieGenerEM:return "Unable to fetch movie detail"
            default: return "We are facing some technical issue. Be right back"
        }
    }
}
## print(APIErrorMessage.MovieDetailsEM.getErrorMessage())

enum APIErrorMessageTwo {
    case movieGenerEM, searchMovieEM, MovieDetailsEM
}
## When it isn’t appropriate to provide a case for every enumeration case, you can provide a default case to cover any cases that aren’t addressed explicitly

# Iterating over Enumeration Cases
enum MovieSections : CaseIterable {
    case nowPlaying
    case upcoming
    case popular
    case topRated
}
## Swift exposes a collection of all the cases as an allCases property of the enumeration type.

  let numberOfSection = MovieSections.allCases.count
  print("\(numberOfSection) movie section available")
  // prints: 4 movie section available
  for section in MovieSections.allCases {
    print(section)
 }
# Associated Values
## It’s sometimes useful to be able to store values of other types alongside these case values. This additional information is called an associated value.

enum URLEndpoints{
    case fetchMovieGenere(String)
    case searchMovie([String])
    case fetchMovieDetail(Int)
    
    // Computed variable
    var urlEndpoint : String{
        
        get{
            switch self {
            case .fetchMovieGenere(let genere):
                return "https://www.URL.com/api/movieGenere/genere/" + genere
            case .searchMovie(let queryArray):
                return "https://www.URL.com/api/searchMovie/search/" + queryArray[0] + "/genere/" + queryArray[1]
            case .fetchMovieDetail(let movieID):
                return "https://www.URL.com/api/fetchMovie/movieId/" + String(describing: movieID)
            }
        }
    }
}

print(URLEndpoints.fetchMovieGenere("Action").urlEndpoint)
// print: https://www.URL.com/api/movieGenere/genere/Action
print(URLEndpoints.searchMovie(["Fight", "Action"]).urlEndpoint)
// print: https://www.URL.com/api/searchMovie/search/Fight/genere/Action
print(URLEndpoints.fetchMovieDetail(9).urlEndpoint)
// print: https://www.URL.com/api/fetchMovie/movieId/9


## In the above example genre, queryArray and movieID are the associated value of the URLEndpoints enum
# Raw Values
enum APIErrorCodes : Int {
    
    //Where EC means Error Code
    case movieGenereEC = 400
    case searchMovieEC = 401
    case movieDetailEC = 402
}
## Here, the raw values for an enumeration called APIErrorCodes are defined to be of a type Int, and are set to some of the more common API error codes.

enum StaticEnum {
static let name = "Imtiaz"
static let name1 = "Imtiaz 1"
static let name2 = "Imtiaz 2"
}
```

# STRUCT STUFF
```swift
```
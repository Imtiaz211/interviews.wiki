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
```
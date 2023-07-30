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
        }
    }
}
# print(APIErrorMessage.MovieDetailsEM.getErrorMessage())

enum APIErrorMessageTwo {
    case movieGenerEM, searchMovieEM, MovieDetailsEM
}
```
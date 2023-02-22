# NSURLSession Task
```swift
  * NSURLSessionDataTask: Use this task for HTTP GET requests to retrieve data from servers to memory.
  * NSURLSessionUploadTask: Use this task to upload a file from disk to a web service, typically via a HTTP POST or PUT method.
  * NSURLSessionDownloadTask: Use this task to download a file from a remote service to a temporary file location.
  * NSURLSessionTask: is an abstract class that denotes a task object. A session creates a task, which does the actual work of fetching data
   and downloading or uploading files."
```
# What is the difference between NSURLConnection and NSURLSession
```swift
  * The entire model is different. NSURLSession is designed around the assumption that you'll have a lot of requests that need similar 
    configuration (standard sets of headers, etc.), and makes life much easier if you do. 
  * NSURLConnection if you suddenly realized you needed to do those things, you had to refactor your code to not use block-based callbacks."
```
# NSURLSession
```swift
```
## About  
Elmslie provides a mechanism to report errors and events which happen while running it. This article explains how to handle them.

## Log levels 
All events and errors are separated into three log levels:
- **Fatal**
For cases when it's guaranteed that something is definately wrong with client's code. For example, it could be a NPE inside a **StateReducer**
- **NonFatal**
For cases for which there's no guarantee that there's an error in the code, but it's a possibility
- **Debug**
For all the other cases, like logging **Events** inside **StateReducer**

## Default behavior
If you're using `elmslie-android` a default logging behavior is already provided for you. **Fatal** errors will crash the app, and on debug build the rest will be printed to logcat.

## Configuring
If you want to customize this behavior, you can configure it by setting it in `ElmslieConfig`:
```
class MyApp : Application() {
  
  override fun onCreate() {
    ElmslieConfig.logger {
      if (BuildConfig.DEBUG) {
        fatal(Crash)
        nonfatal { _, _, e -> /* Log to firebase crashlytics */ }
        debug(Ignore)
      } else {
        always(AndroiLog.E)
      }
    }
  }
}
```

For each of log level you can specify a handler. There are already some built in handlers:
- `Ignore` (Does nothing)
- `Crash` (elmslie-android only, crashes the app with the error that happened)
- `AndroidLog` (elmslie-android only, prints to the logcat)

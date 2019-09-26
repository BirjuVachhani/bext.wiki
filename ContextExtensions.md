##  Examples

### Get Service

```kotlin
val inputManager = getService<InputMethodManager>(Context.INPUT_METHOD_SERVICE)
```
All the casting is done implicitly for you in a safe way. Returns the service or null if the name does not exist.

If your app's minSDK is 23, then you can use this:

```kotlin
val activityManager: ActivityManager? = context.getServiceOrNull() // returns service instance or null
val notificationManger: NotificationManager = context.getService() // returns non-null service instance, throws exception if not found
```

### Get casted Application class
```kotlin
application<MyApp>()
```

If you'll not behave then you'll get an exception thrown right into your face. (ClassCastException)

### Internet Check
```kotlin
hasInternet() // returns Boolean
```

### Get LayoutInflater right away!
```kotlin
layoutInflater // yes, it's a property!
```

### Get Quality of the Internet Service.
This extension can be used to know which type of internet connectivity is being used.

Possible types are **Not Connected, WIFI, 2G, 3G, 4G and 5G**.

```kotlin
context.getQualityOfService() // requires Android Lollipop or higher
```


For more information, look at the [ContextExtensions.kt](https://github.com/BirjuVachhani/bext/blob/master/bext/src/main/java/com/bext/ContextExtensions.kt) file.
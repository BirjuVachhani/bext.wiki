##  Examples

### Get Service

```kotlin
    val inputManager = getService<InputMethodManager>(Context.INPUT_METHOD_SERVICE)
```
All the casting is done implicitly for you in a safe way. Returns the service or null if the name does not exist.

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

For more information, look at the [ContextExtensions.kt](https://github.com/BirjuVachhani/bext/blob/master/bext/src/main/java/com/bext/ContextExtensions.kt) file.
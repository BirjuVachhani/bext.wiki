##  Examples

### Observe

```kotlin
   liveData.watch {
       // All you do in your code is observe
   }
```

### Immutability
```kotlin
    liveData.immutable() // converts a MutableLiveData to LiveData
    // Throws an exception if it is not convertible
```

### Initialization
```kotlin
    val liveData = MutableLiveData<String>().initWith("Default_text")
```

### Notify Observers
```kotlin
    userListLiveData.value?.add(User("Birju"))
    userListLiveData.notify()
```

Helpful when you're not changing the value of it but just updating some values in it. e.g. adding an item into list.


For more information, look at the [LiveDataExtensions.kt](https://github.com/BirjuVachhani/bext/blob/master/bext/src/main/java/com/bext/LiveDataExtensions.kt) file.
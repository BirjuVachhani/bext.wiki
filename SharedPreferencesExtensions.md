Note that these `SharedPreferences` extensions only supports primitive types.

### Write

```kotlin
    // write async
    pref.write(KEY,"text")
    pref.write(KEY,15)
    pref.write(KEY,30L)
    pref.write(KEY,2.5F)
    pref.write(KEY,true)
```

```kotlin
    pref.writeSync(KEY,VALUE)
```

### Another Way

```kotlin
    // set async
    pref[KEY] = "text"
    pref[KEY] = 15
    pref[KEY] = 2.8F
    pref[KEY] = 38L
    pref[KEY] = true
```

### Clear SharedPreferences
```kotlin
    pref.clear()
```

### Remove <Key,Value>
```kotlin
    pref.remove(KEY)
```


For more information, look at the [SharedPreferencesExtensions.kt](https://github.com/BirjuVachhani/bext/blob/master/bext/src/main/java/com/bext/SharedPreferencesExtensions.kt) file.

#### Put Extras into `Intent`

```kotlin
intent.put {
    "name" to "Birju"
    "age" to 23
}
```

#### Check/Uncheck a `Checkable` view

```kotlin
// checkBox.isChecked = true
checkBox.check()

// checkBox.isChecked = false
checkBox.uncheck()
```

For more information, look at the [Utils.kt](https://github.com/BirjuVachhani/bext/blob/master/bext-core/src/main/java/com/bext/core/Utils.kt) file.
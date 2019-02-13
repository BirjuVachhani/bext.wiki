
## Examples

All the log methods take **Any** type of object as perameter and invokes **.toString()** on it to print on logcat.

These extensions can be called from any kotlin class. It uses **ClassName** as **TAG**.

```kotlin
log(5)
log(2.5)
log(true)
log(arrayListOf(7, 8, 9, 2, 4))
log("This is a simple log.")
log(customObject)
logV("This a log of type Verbose.")
logD("This is a log of type Debug.")
logI("This is a log of type Info.")
logW("This is a log of type Warning.")
logE("This is a log of type Error.")
```

For more information, look at the [LogExtensions.kt](https://github.com/BirjuVachhani/bext/blob/master/bext/src/main/java/com/bext/LogExtensions.kt) file.
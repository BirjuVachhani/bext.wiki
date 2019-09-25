##  Examples

### Clone Any object right away
Gson uses **serialization** and **deserialization** to clone objects. So Any property that can't be serialized or outside of gson's scope won't be cloned.

```kotlin
    val car = Car()
    val car2 = car.createClone()
```

### Clone ArrayList

```kotlin
    val list = ArrayList<Car>()
    val newList = list.createClone()
```

For more information, look at the [GsonExtensions.kt](https://github.com/BirjuVachhani/bext/blob/master/bext-common/src/main/java/com/bext/common/GsonExtensions.kt) file.
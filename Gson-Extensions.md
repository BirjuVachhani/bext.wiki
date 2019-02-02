##  Examples

### Clone Any object right away

```kotlin
    val car = Car()
    val car2 = car.createClone()
```

### Clone ArrayList

```kotlin
    val list = ArrayList<Car>()
    val newList = list.createClone()
```

For more information, look at the [GsonExtensions.kt](https://github.com/BirjuVachhani/bext/blob/master/bext/src/main/java/com/bext/GsonExtensions.kt) file.
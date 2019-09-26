## Examples

### Visibility Extensions

Visibility Control
```kotlin
//visibility = View.GONE
view.hide()

//visibility = View.INVISIBLE
view.invisible()

//visibility = View.VISIBLE
view.visible()
```

Visibility Check

```kotlin
//visibility == View.GONE
view.isHidden()

//visibility == View.VISIBLE
view.isVisible()

//visibility == View.INVISIBLE
view.isInvisible()
```

### Hide Keyboard Easily

```kotlin
view.hideKeyboard()
```

### Enable/Disable a view

```kotlin
// view.isEnabled = true
view.enable()

// view.isEnabled = false
view.disable()
```

For more information, look at the [ViewExtensions.kt](https://github.com/BirjuVachhani/bext/blob/master/bext/src/main/java/com/bext/ViewExtensions.kt) file.
##  Examples

### Hide Keyboard

```kotlin
    hideKeyboard() //see, isn't that simple?
```

### Start Activity
```kotlin
    navigateTo<MainActivity>()
```

I know you want more. You also wanna configure your intent and pass some data also. don't you?

```kotlin
navigateTo<MainActivity>(){
    // Intent
    putExtra("sdk_ink",28)
}
```

Now, you'll say that you want to start activity for result!

```kotlin
// no Intent
navigateForResultTo<MainActivity>(RESULT_CODE)

// with Intent
navigateForResultTo<MainActivity>(RESULT_CODE){
    putExtra("sdk_ink",28)
}
```

### Fragment Transaction
```kotlin
transact{
    // FragmentTransaction, auto committed
}
```

For more information, look at the [ActivityExtensions.kt](https://github.com/BirjuVachhani/bext/blob/master/bext/src/main/java/com/bext/ActivityExtensions.kt) file.

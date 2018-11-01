##  Examples

### Dialog with two action buttons

```kotlin
alertDialog{
    title = "Dialog Title"
    message = "This is dialog message content. Isn't it cool?"
    positiveButtonText = "Yeah"
    positiveButtonClick = {
        // do positive stuff here
    }
    negativeButtonText = "Nah"
    negativeButtonClick = {
        //do negative stuff here
    }
}
```

#### Using String resource

```kotlin
alertDialog {
    titleId = R.string.dialog_title
    messageId = R.string.dialog_message
    positiveButtonId = R.string.yes
    negativeButtonId = R.string.no
    positiveButtonClick = {
        //do positive stuff here
    }
    negativeButtonClick = {
        // do negative stuff here
    }
}
```

### Dialog with only one action button

Don't want negative button? then just don't set it. It's as simple as that!

```kotlin
alertDialog {
    titleId = R.string.dialog_title
    messageId = R.string.dialog_message
    positiveButtonId = R.string.ok
    positiveButtonClick = {
        //do positive stuff here
    }
}
```

For more information, look at the [AlertDialogExtensions.kt](https://github.com/BirjuVachhani/bext/blob/master/bext/src/main/java/com/bext/AlertDialogExtensions.kt) file.
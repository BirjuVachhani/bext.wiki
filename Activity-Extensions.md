## Examples


### Hide keyboard

An activity extension to hide android soft keyboard with a single function call

```kotlin
hideKeyboard()
```

### Fragment Transaction

This extension provides a fragment transaction block to easily do fragment transaction

```kotlin
transact {
    replace(R.id.container, fragment, TAG)
}
```

### Navigation

This extension provides easy way to start an activity.

```kotlin
//simply navigate to an activity without passing any data
navigateTo<DetailedActivity>()

//navigate to an activity with some data. The block provides intent to which will be used to start activity
navigateTo<DetailedActivity>{
    putExtra("sample","this is sample data")
}
```
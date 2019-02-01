##  Examples

### Page Change Listener

```kotlin
pager.pageChangeListener {
    // optional
    onScrollStateChanged { state ->
        // when state changed
    }
    // optional
    onSelected { position ->
        // when selected
    }
    // optional
    onScrolled { position, positionOffset,positionOffsetPixels ->
        // when scrolled
    }
}
```

For more information, look at the [ViewPagerExtensions.kt](https://github.com/BirjuVachhani/bext/blob/master/bext/src/main/java/com/bext/ViewPagerExtensions.kt) file.
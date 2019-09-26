##  Examples

#### Get View as Bitmap

```kotlin
someView.asBitmap()
```

#### Get Bitmap of View's Background only

```kotlin
someView.backgroundAsBitmap()
```

#### Get Bitmap of View's foreground only

```kotlin
someView.foregroundAsBitmap() // require Android Marsh-mellow or higher
```

#### Get Image Bitmap from ImageView

```kotlin
imageView.imageAsBitmap()
```

#### Use `CopyPixels` api to get Bitmap of a View.

```kotlin
someView.copyPixels() // requires Android Oreo or higher
```

For more information, look at the [BitmapExtensions.kt](https://github.com/BirjuVachhani/bext/blob/master/bext-core/src/main/java/com/bext/core/BitmapExtensions.kt) file.
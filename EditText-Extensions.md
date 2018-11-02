## Basics

```kotlin
editText.textString()
editText.toInt()
editText.toFloat()
editText.toLong()
editText.toDouble()

editText.isValidEmail()
```

<br/>

## TextChangedListener

### Traditional Way
```kotlin
editText.addTextChangedListener(object : TextWatcher {
        override fun afterTextChanged(e: Editable?) {
            // do something here
        }

        override fun beforeTextChanged(text: CharSequence?, start: Int, count: Int, after: Int) {
            // do something here
        }

        override fun onTextChanged(text: CharSequence?, start: Int, before: Int, count: Int) {
            // do something here
        }
    })
```

### Extension
```kotlin
editText.textWatcher {
    //Optional
    before = { text, start, count, after ->
        log(text)
    }

    //Optional
    onChanged = { text: CharSequence?, start: Int, before: Int, count: Int ->
        log(text)
    }

    //Optional
    after = { editable ->
        // Don't know what to do here!
    }
}
```

<br/>

## EditorActionListener

### Traditional Way

```kotlin
editText.setOnEditorActionListener { v, actionId, event ->
        if (actionId == EditorInfo.IME_ACTION_DONE) {
            func(this.textString())
        }
        return@setOnEditorActionListener consume
    }
```

### Extension

```kotlin
editText.imeActionListener(EditorInfo.IME_ACTION_DONE, true) {
    text ->
    log(text)
}
```
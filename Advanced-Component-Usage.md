### Make Component Shareable

Previously we made a great job making our app's initializer code non-blocking, but what about our [requirement](https://github.com/Xlopec/Tea-bag/wiki/TEA-Bag-Usage-Sample#tea-implementation) to make ```counter```'s state changes visible across the app?

To do so, all we need to do is save reference to our Component instance and provide it to our subscribers, no magic here:

```kotlin
fun main() = runBlocking {
    val component = Component(
        initializer = ::initializer,
        resolver = ::track,
        updater = ::add,
        scope = this,
    )

    launch {
      // subscriber 1
      component(+1, +2, -3).collect(::display)
    }

    launch {
      // subscriber 2
      component(+1).collect(::display)
    }
}
```

If we need to intercept snapshots, we can attach Interceptor to Component instance using [with](https://github.com/Xlopec/Tea-bag/blob/master/tea-core/src/commonMain/kotlin/io/github/xlopec/tea/core/Component.kt#L182) extension:

```kotlin
fun main() = runBlocking {
    val component = Component(
        initializer = ::initializer,
        resolver = ::track,
        updater = ::add,
        scope = this,
    ) with { snapshot ->
        // we can log snapshots, invoke suspendable functions, etc.
    }
    component(+1, +2, -3).collect(::display)
}
```

There is often the case when subscriber doesn't need the whole Snapshot, all he needs is to receive, let's say, state updates. In such situations ```toStatesFlow``` extension might help. There are more ```to***Flow``` [extensions](https://github.com/Xlopec/Tea-bag/blob/master/tea-core/src/commonMain/kotlin/io/github/xlopec/tea/core/Component.kt#L95) that might be handy.

### Cold Component

Always remember that computations made inside the Component are "cold"! It means that no computations will be made unless there is at least one subscriber present. This sample won't output anything to console:

```kotlin
fun main() {
    runBlocking {
        val component = Component(
            initializer = ::initializer,
            resolver = ::track,
            updater = ::add,
            scope = this,
        )
        component(+1, +2, -3)
    }
}
```

### Sharing Options

Component's sharing can be adjusted by providing custom [ShareOptions](https://github.com/Xlopec/Tea-bag/blob/master/tea-core/src/commonMain/kotlin/io/github/xlopec/tea/core/Component.kt#L78) instance to Component builder:

```kotlin
fun main() = runBlocking {
    val component = Component(
        initializer = ::initializer,
        resolver = ::track,
        updater = ::add,
        scope = this,
        // share Component using Eagerly strategy
        shareOptions = ShareOptions(started = SharingStarted.Eagerly, replay = 1U),
    )

    launch {
      // subscriber 1
      component(+1, +2, -3).collect(::display)
    }

    launch {
      // subscriber 2
      component(+1).collect(::display)
    }
}
```


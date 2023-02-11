Previously we made a great job making our app's initializer code non-blocking, but what about our [requirement](https://github.com/Xlopec/Tea-bag/wiki/TEA-Bag-Usage-Sample#tea-implementation) to make ```counter```'s state changes visible across the app?

Here is the app code we implemented in the [TEA Bag Usage Sample](https://github.com/Xlopec/Tea-bag/wiki/TEA-Bag-Usage-Sample) chapter:

```kotlin
fun main() = runBlocking {
    // Somewhere at the application level
    val component = Component(
        initializer = ::initializer,
        resolver = ::track,
        updater = ::add,
        scope = this,
    )
    // UI = component([message1, message2, ..., message N])
    component(+1, +2, -3).collect(::display)
}
```

To share our Component all we need to do is save reference to our Component and provide it to our subscribers:

```kotlin
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.MainScope

class AndroidApp : Application() {
    val component by lazy {
        Component(initializer = Initializer<Int, Int>(0), resolver = ::track, updater = ::add, scope = CoroutineScope(Job()))
    }
}

class MainActivity : ComponentActivity(), CoroutineScope by MainScope() {
   private val component = Component(
            initializer = ::initializer,
            resolver = ::track,
            updater = ::add,
            scope = this
   )

}

```
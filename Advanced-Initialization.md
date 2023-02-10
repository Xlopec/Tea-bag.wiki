Let's recall the initialization [requirement](https://github.com/Xlopec/Tea-bag/wiki/TEA-Bag-Usage-Sample#tea-implementation) we had previously. It says we must be able to initialize our application without blocking the UI (main) thread. 

Say we can access our DB using the following DAO class: 

```kotlin
class CounterDao {
  // blocking call
  fun queryInitialCounter(): Int
}
```

TEA-Bag has [list](https://github.com/Xlopec/Tea-bag/blob/master/tea-core/src/commonMain/kotlin/io/github/xlopec/tea/core/Initializer.kt) of already implemented initializers. You can implement and use a custom initializer, just make it conform to Initializer's signature.

So, our Initializer implementation that suits our needs might look like the following:

```kotlin
fun AppInitializer(
    dao: CounterDao
): Initializer<Int, Int> = Initializer(IO) {
   Initial(dao.queryInitialCounter())
}
```
Exceptions that might occur inside Initializer will be delivered to a Component's coroutine scope.

Here is a more sophisticated [KMM sample](https://github.com/Xlopec/Tea-bag/blob/master/samples/shared-app-lib/src/commonMain/kotlin/io/github/xlopec/reader/app/AppInitializer.kt) that reads application preferences and based on this calculates initial screen state

```kotlin
fun AppInitializer(
    systemDarkModeEnabled: Boolean,
    environment: Environment
): Initializer<AppState, Command> = Initializer(IO) {

    val filter = environment.findFilter(Regular)
    val (screen, commands) = ArticlesInitialUpdate(NavigateToFeed.id, filter)

    val settings = Settings(
        syncWithSystemDarkModeEnabled = environment.isSyncWithSystemDarkModeEnabled(),
        systemDarkModeEnabled = systemDarkModeEnabled,
        userDarkModeEnabled = environment.isDarkModeEnabled()
    )

    Initial(AppState(screen, settings), commands)
}
```

What is an Updater?

In the Tea Core Updater is nothing but a regular **pure** function that accepts a message and current state and produces updated state with set of commands to be executed later. Updater and Update declared as the following:

```kotlin
package io.github.xlopec.tea.core

public typealias Updater<M, S, C> = (message: M, state: S) -> Update<S, C>

public typealias Update<S, C> = Pair<S, Set<C>>
``` 

Any top-level function or member function might serve as Updater. Consider the following example:

```kotlin
fun updater(delta: Int, counter: Int): Update<Int, Nothing> = (delta + counter) to setOf()
```

or a bit more realistic sample

```kotlin
package io.github.xlopec.reader.app.feature.filter

fun FiltersState.toFiltersUpdate(
    message: FilterMessage,
): Update<FiltersState, FilterCommand> =
    when (message) {
        is SuggestionsLoaded -> onLoaded(message.suggestions)
        is LoadSources -> onLoad(message.id)
        is SourcesLoadResult -> onSourcesLoadResult(message)
        is ToggleSourceSelection -> onToggleSelection(message.sourceId)
        is ClearSelection -> onClearSelection()
    }
```

Both aforementioned functions might be used as updaters since function signatures match the Updater definition and they are both `pure`. Being pure is an important characteristic of Updater since it allows us to parallelize them, memoize computations and so on. We'll see how to achieve to parallelize them a bit later.

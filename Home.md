This library was inspired by [ELM](https://guide.elm-lang.org/architecture/) architecture and is fully written in Kotlin.

### Main Components
It consists of three main functions - initializer, updater, and resolver. Together with environment (container with dependencies), they form component. Component binds all these functions together and it is responsible for state management. The component can be considered as a function with the following signature:

```kotlin
(messages: Flow<M>) -> Flow<Snapshot<M, S, C>>
``` 

which means it accepts messages and returns immutable snapshots. Snapshots describe the app's state at a particular moment of time. 

Data flow can be described as a sequence using the following pseudo-code notation:

```() -> Initial State + Initial Messages => updater(Initial State, Initial Messages) -> State + Commands => Resolver(Commands) -> Messages => updater(State, Messages) -> State + Commands => ...```


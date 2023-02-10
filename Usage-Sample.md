# Usage Sample

We'll start from something simple, for example, our [sample](https://github.com/Xlopec/Tea-bag#quick-sample) from README. Let's say we want to implement application that adds two numbers ¯\_(ツ)_/¯, displays the result and sends it to some analytic service. 

Okay, with all these inputs in place now we're ready to implement our application. Let's begin implementation from domain. After hours of trials we've got the following function that calculates the sum of two numbers:

```kotlin
fun add(
    delta: Int,
    counter: Int,
): Int = counter + delta
```

Cool, but what about initial inputs? We must have initial ```counter``` value to start with. Our domain expert says that it's going to be 0 for now. Also, he says that both analytics and output data can be written to console. Let's do it!

```kotlin
// provides initial counter value
fun initializer(): Int = 0

// tracker implementation
fun track(
    delta: Int,
    counter: Int,
) {
    println("Track: delta $delta, counter $counter")
}

fun display(
    delta: Int,
    counter: Int,
) {
    println("Display: delta $delta, counter $counte")
}
```



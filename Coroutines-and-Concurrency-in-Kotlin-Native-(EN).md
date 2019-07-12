You should be aware of [Kotlin/Native](https://kotlinlang.org/docs/reference/native-overview.html)'s concurrency model when working with coroutines in [Kotlin/Native](https://kotlinlang.org/docs/reference/native-overview.html).

Kotlin/Native's concurrency model is quite different from the JVM one. In Kotlin/Native, when you share an object between threads, it becomes frozen. This means that the object can be read, but not modified. If you try to modify it, an [InvalidMutabilityException](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.native.concurrent/-invalid-mutability-exception/index.html) will be thrown. Moreover, references will also be frozen. The freezing process makes an objects subgraph and recursively apply [freeze](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.native.concurrent/freeze.html) to everything referenced.

For more information, check out the following document and talk:
* [Concurrency in Kotlin/Native](https://github.com/JetBrains/kotlin-native/blob/master/CONCURRENCY.md) - A document from the Kotlin/Native GitHub repo
* https://www.youtube.com/watch?v=nw6YTfEyfO0 - A talk by Nikolay Igotti during KotlinConf 2018

As a result, in [Kotlin/Native](https://kotlinlang.org/docs/reference/native-overview.html), coroutines are, currently, [only supported on the main thread](https://github.com/Kotlin/kotlinx.coroutines/issues/462).

## Dispatcher

Each coroutine is executed in a context that includes a [CoroutineDispatcher](https://kotlin.github.io/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/-coroutine-dispatcher/index.html) that determines what thread or thread pool it uses for its execution. The library offers several [Dispatchers](https://kotlin.github.io/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/-dispatchers/index.html). However, the IO dispatcher is only available for the JVM.

In this project, three [CoroutineDispatcher](https://kotlin.github.io/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/-coroutine-dispatcher/index.html)  are expected from each platform.

```kotlin
expect object EtsMobileDispatchers {
    val Default: CoroutineDispatcher
    val IO: CoroutineDispatcher
    val Main: CoroutineDispatcher
}
```

In order to be able to run asynchronous code on iOS side using the IO dispatcher, you will need to provide an `actual` implementation of a `Dispatcher`. At the moment, this hasn't be done yet in this project, but here is an example of implementation that I found [here](https://www.infoq.com/articles/kotlin-multiplatform-ios-developers/).

```kotlin
internal actual val dispatcher: CoroutineDispatcher = NsQueueDispatcher(dispatch_get_main_queue())

internal class NsQueueDispatcher(private val dispatchQueue: dispatch_queue_t) : CoroutineDispatcher() {
   override fun dispatch(context: CoroutineContext, block: Runnable) {
       dispatch_async(dispatchQueue.freeze()) {
           block.run()
       }
   }
}
```

This makes use of the main queue to run your code.

## References
* [Concurrency in Kotlin/Native (JetBrains/kotlin-native)](https://github.com/JetBrains/kotlin-native/blob/master/CONCURRENCY.md)
* [KotlinConf 2018 - Kotlin/Native Concurrency Model (Nikolay Igotti)](https://www.youtube.com/watch?v=nw6YTfEyfO0)
* [Kotlin Multiplatform for iOS Developers (Ben Whitley)](https://www.infoq.com/articles/kotlin-multiplatform-ios-developers/)
* [Kotlin Multiplatform Projectで考えることいろいろ (Yasuhiro Shimizu)](https://www.yslibrary.net/2019/04/16/thoughts-on-kotlin-mpp/)
* [Kotlin/Native (Stranger) Threads -  (Kevin Galligan)](https://medium.com/@kpgalligan/kotlin-native-stranger-threads-ep-2-208523d63c8f)
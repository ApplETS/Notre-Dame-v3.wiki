You should be aware of [Kotlin/Native](https://kotlinlang.org/docs/reference/native-overview.html)'s concurrency model when working with coroutines in [Kotlin/Native](https://kotlinlang.org/docs/reference/native-overview.html).

Kotlin/Native's concurrency model is quite different from the JVM one. In Kotlin/Native, when you share an object between threads, it becomes frozen. This means that the object can be read, but not modified. If you try to modify it, an [InvalidMutabilityException](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.native.concurrent/-invalid-mutability-exception/index.html) will be thrown. Moreover, references will also be frozen. The freezing process makes an objects subgraph and recursively apply [freeze](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.native.concurrent/freeze.html) to everything referenced.

As a result, in [Kotlin/Native](https://kotlinlang.org/docs/reference/native-overview.html), coroutines are, currently, [only supported on the main thread](https://github.com/Kotlin/kotlinx.coroutines/issues/462).

## Global Variables

- Unmarked global variables can be only accessed from the main thread (the thread *Kotlin/Native* runtime was first initialized), if other thread access such a global, [IncorrectDereferenceException](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.native/-incorrect-dereference-exception/index.html) is thrown. 
- A global variable marked with the [ThreadLocal](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.native.concurrent/-thread-local/index.html) annotation make it remains mutable, but every thread will have its own copy of the object, so changes in one thread are not reflected in another.
- A global variable marked with [SharedImmutable](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.native.concurrent/-shared-immutable/index.html) is sharable between threads, but it becomes frozen.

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

This makes use of the main queue to run your code. This could cause some jank in your UI. For example, as mentioned in this [Stack Overflow post](https://stackoverflow.com/questions/55550113/json-serialization-freezes-the-ui), fetching some data from a webservice could freeze your UI because, even though the network call is done on a background thread by the network library, the JSON parsing would be performed on the main thread.

## Worker

Kotlin/Native offers the concept of [Worker](https://github.com/JetBrains/kotlin-native/blob/master/runtime/src/main/kotlin/kotlin/native/concurrent/Worker.kt) that let you submit jobs to a queue that will be performed on threads. Each [Worker](https://github.com/JetBrains/kotlin-native/blob/master/runtime/src/main/kotlin/kotlin/native/concurrent/Worker.kt) has its own state, but can share immutable data. An object belonging to a worker can be disconnected and connected to another worker. In other words, a worker can transfer the ownership of a mutable Kotlin object to another worker. 

It might be worth to take a look at [coroutineworker](https://github.com/Autodesk/coroutineworker), a library made by Autodesk which offers Kotlin Coroutine-based worker for native.

## Addendum
For more information about the concurrency native in Kotlin/Native, check out the following document: 
* [Concurrency in Kotlin/Native from JetBrains/kotlin-native](https://github.com/JetBrains/kotlin-native/blob/master/CONCURRENCY.md)

You can also watch the following video where Nikolay Ignotti presented on the subject during KotlinConf 2018.
<div align="center">
  <a href="https://www.youtube.com/watch?v=nw6YTfEyfO0"><img src="https://img.youtube.com/vi/nw6YTfEyfO0/0.jpg" alt="Talk by Nikolay Igotti during KotlinConf 2018"></a>
</div>

## References
* [Concurrency in Kotlin/Native (JetBrains/kotlin-native)](https://github.com/JetBrains/kotlin-native/blob/master/CONCURRENCY.md)
* [coroutineworker (Autodesk)](https://github.com/Autodesk/coroutineworker)
* [DroidconKotlin (touchlab)](https://github.com/touchlab/DroidconKotlin)
* [KotlinConf 2018 - Kotlin/Native Concurrency Model (Nikolay Igotti)](https://www.youtube.com/watch?v=nw6YTfEyfO0)
* [Kotlin Multiplatform for iOS Developers (Ben Whitley)](https://www.infoq.com/articles/kotlin-multiplatform-ios-developers/)
* [Kotlin Multiplatform Projectで考えることいろいろ (Yasuhiro Shimizu)](https://www.yslibrary.net/2019/04/16/thoughts-on-kotlin-mpp/)
* [Kotlin/Native (Stranger) Threads (Kevin Galligan)](https://medium.com/@kpgalligan/kotlin-native-stranger-threads-ep-2-208523d63c8f)
* [Workers (Sample) (JetBrains/kotlin-native)](https://github.com/JetBrains/kotlin-native/tree/master/samples/workers)
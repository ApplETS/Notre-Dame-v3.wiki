### This document is a WIP.

## Introduction
The app was initially planned to have two different code base: one for Android and one for iOS. However, the Android app progressed much faster than the iOS app. As a result, we have already released a beta version of the Android app. You can [download it from the Play Store](https://play.google.com/store/apps/details?id=ca.etsmtl.applets.etsmobile.beta). Most of the code is based on Android specific components and libraries. If you are interested, you can check out the architecture [here](https://github.com/ApplETS/Notre-Dame/wiki/Architecture-(EN)) for more information. 

It has then be decided to migrate the project to [Kotlin Multiplatform](https://kotlinlang.org/docs/reference/multiplatform.html), so that code can shared between the two platforms and help the iOS app progress at a much faster rate. The goal is to be able to share code between the two platforms and replace most of the initial Android source code (except the UI stuff) with the new shared code, so that less code have to be maintained. 

## The Modules
The project has three main modules: 

| Module                                                       | Description                                                  |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| [android](https://github.com/ApplETS/Notre-Dame/tree/master/android) | The [android](https://github.com/ApplETS/Notre-Dame/tree/master/android) module contains code used for the Android app. |
| [ios](https://github.com/ApplETS/Notre-Dame/tree/master/ios) | The [ios](https://github.com/ApplETS/Notre-Dame/tree/master/ios) module contains code used for the iOS app. |
| [shared](https://github.com/ApplETS/Notre-Dame/tree/master/shared) | The [shared](https://github.com/ApplETS/Notre-Dame/tree/master/shared) module contains common code used by the [android](https://github.com/ApplETS/Notre-Dame/tree/master/android) module and the [ios](https://github.com/ApplETS/Notre-Dame/tree/master/ios) module. To access platform APIs, the code in this module make use of the [expect/actual mechanism](https://kotlinlang.org/docs/reference/platform-specific-declarations.html) provided by Kotlin. The code in this module also rely on multiplatform libraries such as [Ktor](https://ktor.io/) and [Kotlin Coroutines](https://kotlinlang.org/docs/reference/coroutines-overview.html). |

## Architecture Diagram</summary>
![](https://github.com/ApplETS/Notre-Dame/blob/master/docs/images/architecture_multiplatform.png?raw=true)

## ViewModel
`ViewModel`s retrieve the necessary data, applies the UI logic and then exposes relevant data for the view to consume. `ViewModel`s expose streams of events to which the Views can bind to. The views also notify the `ViewModels` about different actions. In this project, `ViewModel`s expose [Coroutines Channels](https://kotlinlang.org/docs/reference/coroutines/channels.html) to the View.

The view has a reference to its `ViewModel` but the `ViewModel` has no information about the `View`. A `ViewModel` must never reference a view. 

### [CoroutineScope](https://kotlin.github.io/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/-coroutine-scope/)
The base class `ViewModel` expects an actual [CoroutineScope](https://kotlin.github.io/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/-coroutine-scope/) from each platform.
```kotlin
expect open class ViewModel() {
    val scope: CoroutineScope
}
```
<details><summary>Android</summary>

A [viewModelScope](https://android.googlesource.com/platform/frameworks/support/+/androidx-master-dev/lifecycle/viewmodel/ktx/src/main/java/androidx/lifecycle/ViewModel.kt#34) extension is available for the [ViewModel](https://developer.android.com/topic/libraries/architecture/viewmodel) class. We can use it to launch coroutines inside our `ViewModel`s.

</details>
<details><summary>iOS</summary>

TBD

</details>

### How can we consume `Channel`s?
<details><summary>Android</summary>

We convert the `Channel` by calling `toLiveData`. Check out the implementation [here](https://github.com/ApplETS/Notre-Dame/blob/master/android/app/src/main/kotlin/ca/etsmtl/applets/etsmobile/extension/ReceiveChannelExt.kt).

</details>

<details><summary>iOS</summary>

You can't consume them from Swift. In order to be able to consume `Channel`s, an idea would be to convert them into [callbacks](https://en.wikipedia.org/wiki/Callback_(computer_programming)). Consume each value emitted by the `Channel` by calling the callback with it.

</details>

## UseCase
Use cases define the operations that the app needs. Each use case has a single task responsability and should expose a single method that, when called, retrieve data from Repository modules and/or other use cases, process it and return it to the `ViewModel`s. Use cases implement the [invoke operator](https://kotlinlang.org/docs/reference/operator-overloading.html#invoke), so that the classes can be called as functions. Use cases avoid God `ViewModel`s, since `ViewModel`s will only execute use cases. 

Finally, the name should be meaningful and starts with an action verb. For example, an use case that fetches the current session should have a name like the following:  `FetchCurrentSessionUseCase`. 

Here is video that talks a little bit about use cases: https://youtu.be/Sy6ZdgqrQp0?t=1102

## Repository
The repository module implements the [repository pattern](https://commonsware.com/AndroidArch/previews/the-repository-pattern). The repository module serves as a clean API so that that the rest of the app can retrieve data easily. It acts as a mediator for between the `DB` and the `API` modules. The module handle data operations by using [Coroutines Suspend Functions](https://kotlinlang.org/docs/reference/coroutines/composing-suspending-functions.html).

The repository creates and returns a [Coroutine Channel](https://kotlinlang.org/docs/reference/coroutines/channels.html) that the app "subscribes" to in order to be notified of further updates. The `Channel` will be updated with relevant data and a status (loading, success or failure). The status allows the UI to update its state accordingly. For example, for the loading status, the UI can display a loading bar. 

Here are the operations that are generally done by the repository module:
1. The process starts when the rest of the app calls-in the repository.
2. The repository starts by calling the DB module which will fetch the data stored in the DB.
3. The DB module exposes suspend functions. Each function used to query data returns a `ReceiveChannel` so that it can be observed. This allows the `ReceiveChannel` to be updated automatically whenever the related data change in the database.
4. The query finishes and the channel is updated with cached data and a "loading" status. The app should have displayed a loading state by now.
5. The repository calls the API module to start fetching data from the webservice.
6. The webservice returns a response. If the call succeeded, the repository updates the DB with the new data. The `Channel` is also updated with a "success status" and new data coming from the DB. If the call failed, the `Channel` is updated with a "failure" status.

### How to deliver the data and its status?
To do so, use the `Resource` class. It encapsulates both the data and its state.
``` kotlin
class Resource<T> private constructor(val status: Status, val data: T?, val message: String?) {
    enum class Status {
        SUCCESS,
        ERROR,
        LOADING
    }

    companion object {
        fun <T> success(data: T): Resource<T> = Resource(Status.SUCCESS, data, null)
        fun <T> error(msg: String, data: T?): Resource<T> = Resource(Status.ERROR, data, msg)
        fun <T> loading(data: T?): Resource<T> = Resource(Status.LOADING, data, null)
    }

    ...
}
```
Use one of the static methods to create a `Resource` instance. For example, to encapsulate a data called "myData" and a loading status, you can do like so:
``` kotlin
Resource.loading(myData)
```

## DB
The shared module has interfaces that contains suspend functions. Here is an example of an interface:
```kotlin
interface DashboardCardDatabase {
    suspend fun dashboardCards(): ReceiveChannel<List<DashboardCard>>
    ...
}
```

An instance can then be passed to the repository's constructor like so:
```kotlin
class DashboardCardRepository @Inject constructor(private val database: DashboardCardDatabase) {
    suspend fun dashboardCards(): ReceiveChannel<List<DashboardCard>> {
        return withContext(EtsMobileDispatchers.IO) {
            database.dashboardCards()
        }
    }

    ...
}
```
Each platform needs to implement the interface. For example, Android makes use of [Room](https://developer.android.com/topic/libraries/architecture/room) to implement the methods.
```kotlin
class DashboardCardDatabaseImpl @Inject constructor(
    private val dao: DashboardCardDao
) : DashboardCardDatabase {
    override suspend fun dashboardCards(): ReceiveChannel<List<DashboardCard>> {
        return dao.getAll().map {
            it.toDashboardCards()
        }.openSubscription()
    }

    ...
}
```
For reference, here it's the DAO for the actual Room database:
```kotlin
@Dao
interface DashboardCardDao {
    @Query("SELECT * FROM dashboardcardentity ORDER BY position")
    fun getAll(): Flowable<List<DashboardCardEntity>>

    ...
}
```
Take note that the method `getAll` returns a `Flowable` which is part of [RxJava](https://github.com/ReactiveX/RxJava). We need to return a `Flowable` because Room can't return a `Channel` at the moment. The `Flowable` is simply converted to a `Channel` afterwards by calling `openSubscription()`.

## API
This projects uses [Ktor](https://ktor.io/) to make API calls. The HTTP Client supports several platforms using the experimental multiplatform support of Kotlin.

## Addendum
### Coroutines in Kotlin/Native
You should be aware of [Kotlin/Native](https://kotlinlang.org/docs/reference/native-overview.html)'s concurrency model when working with coroutines in [Kotlin/Native](https://kotlinlang.org/docs/reference/native-overview.html).

Kotlin/Native's concurrency model is quite different from the JVM one. In Kotlin/Native, when you share an object between threads, it becomes frozen. This means that the object can be read, but not modified. If you try to modify it, an [InvalidMutabilityException](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.native.concurrent/-invalid-mutability-exception/index.html) will be thrown. Moreover, references will also be frozen. The freezing process makes an objects subgraph and recursively apply [freeze](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.native.concurrent/freeze.html) to everything referenced.

For more information, check out the following document and talk:
* [Concurrency in Kotlin/Native](https://github.com/JetBrains/kotlin-native/blob/master/CONCURRENCY.md) - A document from the Kotlin/Native GitHub repo
* https://www.youtube.com/watch?v=nw6YTfEyfO0 - A talk by Nikolay Igotti during KotlinConf 2018

As result, in [Kotlin/Native](https://kotlinlang.org/docs/reference/native-overview.html), coroutines are [only supported on the main thread](https://github.com/Kotlin/kotlinx.coroutines/issues/462).

In order to be able to run asynchronous code on iOS side, you will need to provide an `actual` implementation of a `Dispatcher`. At the moment, this hasn't be done yet in this project, but here is an example of implementation that I found [here](https://www.infoq.com/articles/kotlin-multiplatform-ios-developers/).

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


# Functional Programming
At the beginning of this his talk [Functional architecture - The pits of success](https://www.youtube.com/watch?v=US8QG9I1XW0), Mark Seemann describes a common problem in software development, maintaining clean architecture is like balancing a rock on the peak of a steep hill; only constant vigilance will maintain stability. He, as developer lead, is not able to go on an extended vacation and come back to find that all the Object-Oriented Programming principles have been maintained. He believes that functional programming solves the problem, and creates a "valley" effect, where the rock will roll and remain at the bottom, a positive feedback loop rather than a negative one.

A veteran of the field of computer science and engineering, and one of the authors of the [Agile Manifesto](https://en.wikipedia.org/wiki/Agile_software_development#The_Agile_Manifesto), Robert C. Martin (or "Uncle Bob") codified a few different approaches to functional programming into a few key principles he calls [Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html).

We have taken these principles and have applied Clean Architecture into our Khatm's Android Framework.

# Khatm Android Framework
![](https://res.cloudinary.com/khatm/image/upload/v1608097478/Android_Architecture_zttnq8.jpg)
The translation between Uncle Bob's concentric circles in his [Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) to our cirlces is as follows:
- Outer blue ring = The Android SDK and libraries. This is all given to us by Android and other libraries like Retrofit.
- Green ring (Controllers, Presenters, Gateways) = Top Layer. These contain the Activities and 3rd party libraries.
- Red ring (Use Cases) = Application. This includes ViewModels which contain the methods that definitely result in some form of side-effect.
- Yellow center (Entities) = Domain. This includes the Interactors, which does the actual work necessary like DB writes and reads and API calls.

To maintain the dependency rule of the architecture, the Khatm Android framework relies on delegates and promises for asynchronous callbacks from the layers below. Examples of the "Dependency Inversion Principle" are the Proxy class pairs: the abstract `Proxy` classes defined in the application layer, and the `ProxyInstance` class defined in the top layer. Another example of dependency inversion are the Repository class pairs: the abstract `Repository` classes defined in the domain layer, and the `RepositoryInstance` classes in the top layer.

These few additional abstractions and boilerplate brings forth the advantage shown in the Interactor tests. By using a few DDD and functional principles and pushing the business logic down into the Interactors, we can test everything in the Domain layer without any dependency/binding to the application or framework-specific modules. This means we don't have to set up a local test database and create proxies for Room or figure out how to mock API responses for Retrofit just to be able to test that syncing data from the API does end up updating the database. 

Because of dependency inversion, we can create instances of the Repository classes within the test function, inject those instances into the Interactor and black-box unit test Interactor's methods to see if the results were as expected or the local instances of the Repository class changed in an expected way.

## Kotlin
[Andrey Breslav, Kotlin Architect](https://www.youtube.com/watch?v=6P20npkvcb8) implemented a lot of the common modern functional methods such as lambdas. We think Kotlin really shines with their [nice utility functions.](https://kotlinlang.org/docs/tutorials/kotlin-for-py/functional-programming.html#nice-utility-functions)

## Coroutines, Async Await
One of the biggest challenges of software development is managing asynchronous requests and all the resource contention issues that arise. At the core of [Android Coroutines](https://developer.android.com/kotlin/coroutines), are an implementation of "simple" threads. But the full library offers the ability to not just create a Promise/Future feature, but also the async/await ability.

Here's [an example](https://medium.com/@airtdave/streamlining-intents-with-kotlin-coroutines-33190a56c869) of how we used Coroutines to streamline our code. You can find us using that code in the `BaseActivity.kt` file. It helps us manage the response from Google authentication in the app.

Before the use of Async Awaits, the code to authenticate looked something like:
```
fun googleLoginClicked() {
  Launch intent to bring up google auth dialog
}
fun intentResponseCallback(result) {
  if (result.isAllGood) {
    login()
  } else {
    fail
  }
}
```
With Async Awaits, that same code turned it into
```
fun googleLoginClicked() {
  result = (Launch intent to bring up google auth dialog).await()
  if (result.isAllGood) {
    login()
  } else {
    fail
  }
}
```
Where the code will "wait" at `result =...` until all that asynchronous stuff is done. But, the key is that the "wait" is not blocking the main thread. Blocking the main thread, the drawing thread, is what causes apps to behave slow, glitchy, and crash.

## The Base Activity
At Khatm, we try to use `composition over inheritance` whenever we can. In fact, one of the [common Android Design Patterns](https://www.raywenderlich.com/470-common-design-patterns-for-android-with-kotlin) include a `Builder`, which is essentially "composing" the kind of object you want with chaining `.add().set()`s. Interface classes are also a way to compose an object, especially since Kotlin allows multiple interfaces.

But inheritance has its place too. For example, in the `BaseActivity.kt` you'll see the need to keep state during the actions of `launchIntentAsync`. This is possible by having a concrete instance that inherits from this base activity class.

Having a "Base" class for your main view component (Android Activities or iOS ViewControllers) allows you to simplify and contain global view states such as:
- Full-screen loading indicators
- Custom modals or alerts
- Switch root-level view, ie. for authenticated vs un-authenticated flows

## Network

We stick with frameworks and libraries that are tested, backed by a trusted source, and used widely by the community. So [Square's Retrofit 2](https://square.github.io/retrofit/) made the best sense to help make network calls to a Rest API backend. We did opt for using Moshi over Gson because the creators of Gson created Moshi, so it's from a trusted source: [Why use Moshi over Gson](https://www.reddit.com/r/androiddev/comments/684flw/why_use_moshi_over_gson/).

Honestly, it doesn't matter what network libraries you use, as long as you stick to conventions. If the backend API returns standard JSON, then any of the popular libraries will have little problem in helping you make the API call, and return back a nice POJO (Plain Old Java Object). Then make changes to the object and give it to the network library to convert it to JSON, handle the API calls, and return back another POJO with status attached.

Where things often break down:
- During the JSON <-> POJO conversion. It will help to understand Moshi and all the interfaces and convertors it offers.
- Preventing callback hell and spaghetti code. Often one screen might have multiple different data to display, requiring multiple network calls, some of dependent on others occurring first. Make sure to wrap every Retrofit API call around a coroutine and use async/await patterns.
- Error handling. There are no standards around where and how to handle errors. 
  - You want to be able to navigate your user to the login screen on any 401 error responses, from any context. 
  - You want to hide some errors from bothering the user, 
  - while others you want to show something on the UI, 
  - and others you want to display an alert and interrupt the user's flow.

Error messages are also troublesome. Some may opt to display the error shown from the server, while others define the error message at the client layer. Ideally, the best way to handle them would be to have a set of error codes provided by the server that can be interpreted by the client.

Sometimes a single API has multiple reasons why it failed, the server should return an array of error codes for each reason. Then the client developer and designers can determine how to interpret those codes and notify the user what to do.

## Persistence

All apps need some form of persistence. Unless you plan on forcing the user to login every time the open your app, you need to store their state somewhere. Trust us that you will need SOME form of persistence, but do you need a full database? 

You'd be surprised to find out that you often don't need a database for your client app. Often a combination of the following is enough:
- Local key-value storage for things like authorization information and user settings. Each mobile platform offers developers a simple (nonsecure) method of storing long-term information in a key-value format.
- Local memory to hold the POJOs you need for only the current views
- Some caching mechanism so that your network calls first check if the data is already loaded onto memory.

And then if you want to get sophisticated, you can serialize the cache and store it as a file when the user backgrounds the app, and restore it when the user comes back.

Here are the cons to using the local SQL database that come with mobile platforms:
- Boilerplate code when adding models
- Managing versions and migrations as the schema changes. Unless you're using some external NoSQL store.
- Managing completion handlers for the asynchronous reads and writes to a database.

### So why is Khatm using Room?

We opted to use the SQL database that comes standard on mobile devices because Khatm is a learning platform. It's ok for us to take that additional cost in maintaining SQL versions, migrations, and boilerplate code if it will help people learn a bit about using relational databases.

It's also part of our ethos of staying scrappy. It's a little extra work to understand how to use [Room](https://developer.android.com/topic/libraries/architecture/room), but it's a standard library with standard patterns and provides all the caching mechanisms we'll need without us having to build it from scratch.

As for managing asynchronous calls, again coroutines and async/awaits will save the day. Not only will network calls have dependencies between one another but so will database reads and writes, and dependencies between each other. But with async/awaits, you can write code in the linear way you want it to behave, while knowing that all the asynchronous execution is hidden behind an abstraction.

## ViewModels

ViewModels are a design pattern, as well as an Android Jetpack Library. In the application development industry, the fundamental design pattern is MVC (Model-View-Controller). Application developers have found a long time ago that organizing their code into one of these three helps them reduce bloat as they scale their application. This is also called the "single responsibility" principle of programming design.

But MVC isn't perfect since there are many cases where only three "players" can't be singly responsible for everything a modern app needs to do. Often the Controller ends up becoming the candidate to take on all the bloat. There are lots of different flavors of the MVC pattern to solve for this, but one of them has started to become almost as standard as MVC itself, the MVVMC. This is essentially MVC+VM, which stands for ViewModels.

ViewModels help the Controller offload all the data work. Often there isn't just a single model, but multiple models that a single screen needs. And these models might not have been hydrated yet (network call to update the data). Or the models need to be interpreted or modified, like dates converted to local timezone, etc. 

The ViewModel is in charge of making sure the data is ready for the controller when it needs it. This leaves the Controller free to manage the Views, which is a tough enough job.
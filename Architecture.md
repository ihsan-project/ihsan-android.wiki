# Functional Programming
At the beginning of this great talk, [Functional architecture - The pits of success](https://www.youtube.com/watch?v=US8QG9I1XW0), Mark Seemann describes a very common problem in software development, that maintaining clean architecture is like keeping a rolling rock at the peak of a steep hill; only constant vigilance will maintain stability. He, as developer lead, is not able to go on an extended vacation and come back to find that all the Object-Oriented Programming principles have been maintained.

Mark believes that functional programming solves the problem, and creates a "valley" effect, where the rock will roll and remain at the bottom, a positive feedback loop rather than a negative one. How functional programming does this, and just what it is, I invite you to watch [his video](https://www.youtube.com/watch?v=US8QG9I1XW0). He does an exceptional job explaining functional programming.

We here at Khatm agree with Mark's problem, and we would like to implement as many of the functional paradigms into our applications as possible.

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

# Components
## Extensions
### Base Activity
At Khatm, we try to use `composition over inheritance` whenever we can. In fact, one of the [common Android Design Patterns](https://www.raywenderlich.com/470-common-design-patterns-for-android-with-kotlin) include a `Builder`, which is essentially "composing" the kind of object you want with chaining `.add().set()`s. Interface classes are also a way to compose an object, especially since Kotlin allows multiple interfaces.

But inheritance has its place too. In the case of the `BaseActivity.kt` the need to keep state during the actions of `launchIntentAsync` is helped by having a concrete instance.

Having a "Base" class for your main view component (Android Activities or iOS ViewControllers) allows you to simplify and contain global view states such as:
- Full-screen loading indicators
- Custom modals or alerts
- Switch root-level view, ie. for authenticated vs un-authenticated flows

### Data Extensions

### View Extensions
## Factories
## View Models


## Network and Modeling
Using retrofit
- https://android.jlelse.eu/android-networking-in-2019-retrofit-with-kotlins-coroutines-aefe82c4d777


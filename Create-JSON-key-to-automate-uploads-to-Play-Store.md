The basic setup for creating production facing builds will have you relying on Android Studio to produce a Signed APK, then login to Google Play Console, and then manually drag and drop the APK into the appropriate place.

There's a lot going on there, which would be nice to reduce to a command line that automates all that for you. This also sets you up to use cloud servers to produce builds automatically for you, this is known as Continous Deployment (CD).

One of the most popular tools to automate mobile builds is Fastlane. Fastlane is a ruby application that provides lots of useful libraries that takes away all the boilerplate code for building and uploading Android builds.

Regardless of what tool you use to automate uploads, you will need a secret key (playstore_key.json file) from the Google Play Store to upload an APK through the command line. The Fastlane Supply library documentation has steps on how to get this secret key.
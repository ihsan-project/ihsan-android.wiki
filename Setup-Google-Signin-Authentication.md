These are the steps to producing the **google-services.json** file you will need to place in `/app/google-services.json` of your Android project. This JSON file will contain the information your app needs to use Google Authentication for your users, as well as other Google services.

Khatm is designed to use only Platform SSO, meaning relying on Google and Apple for authenticating the user, and the Khatm Software System is responsible only for maintaining expirable tokens for authorization for Khatm API services. This reduces the amount of PII that the system is responsible for.

A lot of the steps online will have you use the [Google API Console](https://console.cloud.google.com) to create service accounts and API keys. But we're going to sidestep all that and rely on [Google Firebase Console](https://console.firebase.google.com) to do all that heavy lifting. Google's API Console is the original dashboard for managing all of Google's API services. The Firebase Console is a newer dashboard and helps integrate and automate some things on the API Console on your behalf.

1. Login to [Google Firebase Console](https://console.firebase.google.com)
1. Add a new project. Name it the name of your app

Another output of following these steps is **fingerprints** in the form of SHA-1 strings. These are generated from the `keystore` file created from [creating a Google Play signed APK for release](https://github.com/khatm-org/khatm-android/wiki/Create-Google-Play-signed-APK-for-release). The fingerprints are used to verify that the user attempting to authenticate is authorized to your Android app only. Otherwise, it would be easy for hackers to use some other app's authentication information to pretend like they should be authorized into your systems.

You will need to create a one-time production fingerprint setup for production builds. And help each of your developers create a debug fingerprint on their development computer. Each of the debug fingerprints needs to be added to a development version of a Google Firebase/API Console app.

If you are opting in to using Googles App Signing (which we recommend), you need two production fingerprints from the App Signing Certificate and the Upload Certificate. Normally, you sign the app with one key, and the same key is also used to certify the app being downloaded by a user. But when using Google App Signing, you sign the app with an "upload" key (the keystore file) when uploading the APK to Google Play Console, Then when a user is about to download the app, Google signs it with the Signing Certificate.

1. Take the [keystore file](https://github.com/khatm-org/khatm-android/wiki/Create-Google-Play-signed-APK-for-release) and [create the fingerprints](https://developers.google.com/android/guides/client-auth).
1. To generate **Production Fingerprint**
    1. keytool -exportcert -list -v -alias -keystore
    1. Keep the console open, will need info from the output for the firebase console.
    1. NOTE: If you have opted into Google App Signing:
        - Please make sure to get the App Signing Certificate SHA-1 fingerprint. Details are in the last step
        - You can skip this step, the place where you get the App Signing Certificate SHA-1 is also where you can find the Upload Certificate SHA-1
1. To generate **Debug Fingerprint**
    1. You can use the [command line](https://developers.google.com/android/guides/client-auth), or you can use the [Gradle task](https://stackoverflow.com/a/36257777) android:signingReport in Android Studio.
1. Go to [Firebase Console](https://console.firebase.google.com/)
    1. Go to your project, or create a new project
        - If creating a new project, suggest creating two, one for development and one for production
    1. Go to settings
    1. Make sure that there is a value for the support email. Or you will get 12500 error during SSO
    1. Scroll down and add an Android App
        1. Fill in all the information from your android project and the **Debug signing certificate SHA-1** from the production keystore file generated
        1. Download the `google-services.json`. You can recover this file if you need anytime from Firebase Console Settings
    1. On the dashboard, go to Authentication -> Sign-in method. Enable Google Authentication here
1. If using Google App Signing, you also need to add the App Signing Certificate SHA-1 fingerprint to the Firebase app.
    1. Login to [Play Console](https://developer.android.com/)
    1. Navigate to Release management -> App signing
    1. You’ll find the SHA-1 there
    1. Navigate back to Firebase settings and you can add this fingerprint to the already existing Android app created.


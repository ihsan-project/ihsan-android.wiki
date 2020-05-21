We suggest that you use [Google Play's Google App Signing](https://developer.android.com/studio/publish/app-signing).

These instructions assume that's how you will be signing your APK.

1. Open a private browser to register for a [Google Play Console Account](https://play.google.com/apps/publish/signup). It would be ideal to use an account that isn't your personal account (hence the private browser) but it isn't absolutely necessary if you can't.
1. The Play Console allows you to add other users with different access roles.
1. [Generate the keystore file](https://developer.android.com/studio/publish/app-signing#generate-key). This is also the `upload key`.
1. **VERY IMPORTANT**. Save all the information (keystore password, key alias, key password) somewhere safe. This is the file that will be used to sign the production builds of your app. If you lose this, you won't be able to update the app anymore on the Play Store.
1. [Optin to Google App Signing](https://developer.android.com/studio/publish/app-signing#enroll). Here you'll upload the keystore file created
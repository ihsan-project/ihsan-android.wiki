The basic setup for creating production facing builds will have you relying on Android Studio to produce a Signed APK, then login to [Google Play Console](https://console.cloud.google.com/), and then manually drag and drop the APK into the appropriate place.

There's a lot going on there, which would be nice to reduce to a command line that automates all that for you. This also sets you up to use cloud servers to produce builds automatically for you, this is known as Continous Deployment (CD).

One of the most popular tools to automate mobile builds is [Fastlane](https://fastlane.tools/). Fastlane is a ruby application that provides lots of useful libraries that takes away all the boilerplate code for building and uploading Android builds.

Regardless of what tool you use to automate uploads, you will need a secret key (playstore_key.json file) from the Google Play Store to upload an APK through the command line. The [Fastlane Supply library documentation](https://docs.fastlane.tools/actions/supply) has steps on how to get this secret key.

The following is lifted from [Supply](https://docs.fastlane.tools/actions/supply/#setup)
1. Open a private browser
1. Login to [Google Play Console](Google Play Console)
1. Navigate to Setup -> API Access
1. Under Service Accounts, create **Create new service account**
1. Click the link to **Google Cloud Platform**
1. Create a new Service Account
    1. Something like 'fastlane' for the service name. This will automatically fill in the `Service Account Id`, something prefixing the @firebaseapp.iam.gserviceaccount.com
1. When at the role screen, [add an owner role](https://stackoverflow.com/a/54717925)
    1. The use of `Service Account User` was enough
1. Click into the newly created service. Create a key:
    1. Go to `Keys` section
    1. Click `Add Key`, then `Create New Key`
    1. Then choose `json` type
1. This JSON key file created is the `playstore_key.json`

## Old steps
1. Login to [Google Cloud Console](https://console.cloud.google.com/iam-admin/serviceaccounts). Here you will see the apps you created in Firebase if you've followed the steps in [Setup Google Signin Authentication](https://github.com/ihsan-project/ihsan-android/wiki/Setup-Google-Signin-Authentication/), along with a `Google Play Android Developer` app
  - If you don't see it, Check the organization dialog box (drop down on the top nav bar) for an `all` filter.
1. Click into `Google Play Android Developer` app
1. Create a new Service Account
    1. Something like 'fastlane' for the service name. This will automatically fill in the `Service Account Id`, something prefixing the @firebaseapp.iam.gserviceaccount.com
1. When at the role screen, [add an owner role](https://stackoverflow.com/a/54717925)
    1. The use of `Service Account User` was enough
1. Click into the newly created service. Create a key:
    1. Go to `Keys` section
    1. Click `Add Key`, then `Create New Key`
    1. Then choose `json` type
1. This JSON key file created is the `playstore_key.json`

To see how the Ihsan Software System uses the playstore_key.json file, refer to [Ihsan Android Fastlane Fastfile](https://github.com/ihsan-project/ihsan-android/blob/master/fastlane/Fastfile).
## Keys

**- App signing key:** The key used to sign the APK that's on a user's device. You currently hold the app signing key and use it to sign your APKs. When you complete the program sign-up flow you will upload this key to Google.

**- Upload key (optional for existing apps):** A new key you generate during your enrollment in the program. You should use the upload key to sign all future APKs prior to uploading them to the Play Console.

> Source: [Manage your app signing keys](https://support.google.com/googleplay/android-developer/answer/7384423)

The **upload key is not valid** for StringCare.

## Option A: Using the signing key
Due to StringCare needs the final fingerprint, you must **sign your APK with the signing key**, not the upload key, which is more commonly used.

<p align="center"><img width="80%" vspace="10" src="https://developer.android.com/studio/images/publish/appsigning_selfmanagediagram_2x.png"></p>

When the upload key is used, Google resigns the APK with the signing key before publishing it and StringCare won't be able to reveal the strings.

<p align="center"><img width="80%" vspace="10" src="https://developer.android.com/studio/images/publish/appsigning_googleplayappsigningdiagram_2x.png"></p>

More information can be found in the Android Developers section [Manage your own key and keystore](https://developer.android.com/studio/publish/app-signing#opt-out).

## Option B: Defining the signing key
You can define the SHA1 fingerprint used by Google for resigning your APK.
```groovy
apply plugin: StringCare
stringcare {
    variants {
        prodRelease {
            applicationId = "com.watermelon.app.release"
            mockedFingerprint = "A0:EA:C0:43:23:66:9B:C9:6B:A8:50:47:F5:18:B3:A3:52:C9:A4:3E"
        }
    }
}
```

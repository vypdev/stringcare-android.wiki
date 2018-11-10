Due to StringCare needs the final fingerprint, you must **sign your APK with the signing key**, not the upload key, which is more commonly used.

<p align="center"><img width="80%" vspace="10" src="https://developer.android.com/studio/images/publish/appsigning_selfmanagediagram_2x.png"></p>

When the upload key is used, Google resigns the APK with the signing key before publishing it and StringCare won't be able to de-obfuscate the strings.

<p align="center"><img width="80%" vspace="10" src="https://developer.android.com/studio/images/publish/appsigning_googleplayappsigningdiagram_2x.png"></p>

More information can be found in the Android Developers section [Manage your own key and keystore](https://developer.android.com/studio/publish/app-signing#self-manage).
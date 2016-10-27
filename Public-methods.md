Welcome to the AndroidStringObfuscator wiki!

### getString (Context, int)
Returns the decrypted string from the given String reference
```java
String decrypted = AndroidStringObfuscator.getString(context, R.string.app_name);
```

### simulateString (Context, String)
Simulates the obfuscation from the given string
```java
String encrypted = AndroidStringObfuscator.simulateString(context, R.string.app_name);
```

### getCertificateSHA1Fingerprint(Context)
Returns the SHA1 fingerprint of your current **Build Variant** config (debug or release). You'll need that string to setup the **build.gradle** file on your app module.
```java
String SHA1 = AndroidStringObfuscator.getCertificateSHA1Fingerprint(context);
```
Please, be careful using a valid SHA1. Most common errors came from wrong fingerprints.



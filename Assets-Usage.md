Obfuscate any asset file you want.

Before start, you'll need to configure the extensions not to be compressed:
```groovy
android {
  aaptOptions {
    noCompress "json"
  }
}
```

Select the files:
```groovy
apply plugin: 'com.android.application'
apply plugin: StringCare

stringcare {
    assetsFiles = ["test_a.json", "raw/cipher.txt"]
}
```
Or select a group of files:
```groovy
apply plugin: 'com.android.application'
apply plugin: StringCare

stringcare {
    assetsFiles = ["*.json"]
}
```
### App Usage
SC is designed to retrieve JSON objects, but you can use retrieve any file you want as `ByteArray`.

#### JSON Object
Java:
```java
JSONObject json = SC.asset().json("config.json");
```
Kotlin:
```kotlin
val json = "config.json".json()
```

#### JSON Array
Java:
```java
JSONArray json = SC.asset().jsonArray("configArray.json");
```
Kotlin:
```kotlin
val json = "configArray.json".jsonArray()
```

#### ByteArray
Java:
```java
byte[] bytes = SC.asset().bytes("config.json");
```
Kotlin:
```kotlin
val bytes = "config.json".bytes()
```

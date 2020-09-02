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

// async
SC.asset().asyncJson("config.json", json -> {
   // json
});

```
Kotlin:
```kotlin
val json = "config.json".json()

// async
"config.json".asyncJson { json ->
   // json
}
```

#### JSON Array
Java:
```java
JSONArray json = SC.asset().jsonArray("configArray.json");

// async
SC.asset().asyncJsonArray("configArray.json", json -> {
   // json
});

```
Kotlin:
```kotlin
val json = "configArray.json".jsonArray()

// async
"configArray.json".asyncJsonArray { json ->
   // json
}
```

#### ByteArray
Java:
```java
byte[] bytes = SC.asset().bytes("config.json");

// async
SC.asset().asyncBytes("config.json", byteArray -> {
    // byteArray            
});

```
Kotlin:
```kotlin
val bytes = "config.json".bytes()

// async
"config.json".asyncBytes { bytes ->
    val value = String(bytes)
}
```

### Retrieve Any File
You can use SC for retrive non-obfuscated files:

Java:
```java
JSONObject json = SC.asset().json("config.json", false);
JSONArray json = SC.asset().jsonArray("configArray.json", false);
byte[] bytes = SC.asset().bytes("config.json", false);
```

Kotlin:
```kotlin
val json = "config.json".json { false }
val jsonArray = "configArray.json".jsonArray { false }
val bytes = "config.json".bytes { false }
```

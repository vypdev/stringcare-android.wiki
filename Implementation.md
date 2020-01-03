### v4.x
Plugin for Android Studio which looks for string resources for obfuscating at compilation time. Works globally in the project.

In the project's root-level:
```groovy
buildscript {

    ext.stringcare_version = '4.0.0'

    repositories {
        jcenter()
        google()
        mavenCentral()
        maven {
            url "https://plugins.gradle.org/m2/"
        }
    }

    dependencies {
        classpath "com.stringcare:plugin:$stringcare_version"
        classpath 'com.android.tools.build:gradle:3.5.3'
    }
}
```
```groovy
apply plugin: 'com.android.application'
apply plugin: StringCare

// default config
stringcare {
    debug false
    assetsFiles = ["*.json"]
    stringFiles = ['strings.xml']
    srcFolders = ['src/main']
}

android {
    // any config

    compileOptions {
        sourceCompatibility 1.8
        targetCompatibility 1.8
    }
} 

dependencies {

    // The library reveals the obfuscated string resources generated
    // by the plugin and obfuscates and reveals strings at runtime:
    implementation "com.stringcare:library:$stringcare_version"
}

```

> The plugin must work with the same version of the library.

#### Setup in code

The library needs the global application's `context`:
```java
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    SC.init(getApplicationContext());
}
```
```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    SC.init { applicationContext }
}
```

#### Additional tips
Android Studio can produce some compile errors If your release `keystore` is not defined. Run this on the Android Studio terminal:
```bash
Windows
gradlew.bat clean buildDebug -i
```
```bash
macOS
./gradlew clean buildDebug -i
```
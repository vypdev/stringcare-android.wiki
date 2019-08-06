### Plugin
Plugin for Android Studio which looks for string resources for obfuscating at compilation time. Works globally in the project.

If you are using variants, It's recommended to check out the [configuration page](https://github.com/StringCare/GradlePlugin/wiki/Plugin-Obfuscation) for reading multiple directories or using different `applicationIds`, default configuration could be insufficient.

Add these lines in the build file in the project's root-level:
```groovy
buildscript {
    ext.stringcare_version = '3.2'
    repositories {
        jcenter()
    }
    dependencies {
        classpath "com.stringcare:plugin:$stringcare_version"
        classpath "com.android.tools.build:gradle:3.4.1"
    }
}

apply plugin: StringCare
```
### Library
The library reveals the obfuscated string resources previously by the plugin. Add this line in the build file of any module where you want to reveal obfuscated strings:
```groovy
android {
    compileOptions {
        sourceCompatibility 1.8
        targetCompatibility 1.8
    }
} 
 
dependencies {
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
Kotlin implementation allows not to have a `Context` instance, avoiding possible `memory leaks`:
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
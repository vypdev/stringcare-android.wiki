### Plugin
Plugin for Android Studio which looks for string resources for obfuscate at compilation time. If you are using variants, It's recommended to check out the [configuration page](https://github.com/StringCare/GradlePlugin/wiki/Plugin-Obfuscation) for reading multiple directories, default configuration could be insufficient.

Add these lines in the `build.gradle` file located in your project's root-level:
```groovy
buildscript {
    ext.stringcare_version = '1.5'
    repositories {
        jcenter()
    }
    dependencies {
        classpath "com.stringcare:plugin:$stringcare_version"
        classpath "com.android.tools.build:gradle:3.4.0"
    }
}

apply plugin: StringCare
```
In any module where you want to work with obfuscated strings, edit the `build.gradle` file:
```groovy
repositories {
    jcenter()
} 
 
dependencies {
    implementation "com.stringcare:library:$stringcare_version"
}
```
The plugin must work with the same version of the library.

#### Setup in code

StringCare library needs the global application's `context`:
```java
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    SC.init(getApplicationContext());
}
```

And that's all folks.
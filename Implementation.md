### Plugin
Plugin for Android Studio which looks for string resources for obfuscate at compilation time. Works globally in the project.

If you are using variants, It's recommended to check out the [configuration page](https://github.com/StringCare/GradlePlugin/wiki/Plugin-Obfuscation) for reading multiple directories, default configuration could be insufficient.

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
### Library
The library reveals the obfuscated string resources previously by the plugin. Add this line in the build file of any module where you want to reveal obfuscated strings:
```groovy
repositories {
    jcenter()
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

And that's all folks.
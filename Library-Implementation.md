In any module where you want to work with obfuscated strings, add this lines to the `build.gradle` file:
```groovy
// root_level/your_module/build.gradle

ext {
    stringcare_version = '0.9'
}

repositories {
    jcenter()
} 
 
dependencies {
    implementation "com.stringcare:library:$stringcare_version"
}
```

#### Setup in code

StringCare library needs the global application's `context`:
```java
SC.init(getApplicationContext());
```

And that's all folks.
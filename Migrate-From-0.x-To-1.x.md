> You don't need to read this page if you don't store obfuscated data

Due to a change on the StringCare logic, the plugin and the library don't work in the same way from 1.x versions than 0.x versions.

### What is affected?
This change only affects those apps obfuscating and storing data. You can use the deprecated method `SC.decryptString(String value)` for revealing the original data and obfuscate it again with the new method.

```java
String original = SC.decryptString(v0_obfuscated_string); // v0.x methods are deprecated
String v1_obfuscated_string = SC.obfuscate(original)
```
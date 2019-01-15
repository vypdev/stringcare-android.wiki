Due to a vital logic change on the StringCare workflow, strings and resources don't work in the same way.

No matters with string resources because they are processed at compilation time before creating a new version but if your app uses StringCare for obfuscating data, you will have to migrate it to the new SC's logic.

```java
String original = SC.decryptString(v0_obfuscated_string); // v0.x methods are deprecated
String v1_obfuscated_string = SC.obfuscate(original)
```
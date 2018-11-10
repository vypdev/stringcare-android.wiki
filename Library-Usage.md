
#### APK Obfuscation
Supposing this XML file:
```xml
<resources>
    <string name="app_name">StringObfuscator</string>
    <string name="hello" hidden="true">hello world!</string>
    <string name="test_a" hidden="true">%1$s (%2$d)</string>
</resources>
```
> More information in the plugin Wiki

Use the `getString(int id)` static method for de-obfuscate the strings on code:
```java
String decrypted = SC.getString(R.string.hello); // hello world!
String decrypted = SC.getString(R.string.test_a, "hi", 3); // hi (3) 
```

#### Library obfuscation
StringCare can be used for obfuscating data programmatically:
```java
String encryptedValue = SC.encryptString(string_var);
```
And read the original string where you want:
```java
String value = SC.decryptString(encryptedValue);
```

Sample
------

```java
SC.init(getApplicationContext());

// getting encrypted string resources
int stringId = R.string.hello;

String message = getString(stringId);
message += " is ";
message += SC.getString(stringId);

// and secret
String mySecret = "lalilulelo";

message += "\n\nFor Metal Gear lovers:\n\n\"Snake, the password is " +
    SC.encryptString(mySecret) +
    "\n\n.. or " +
    SC.decryptString(SC.encryptString(mySecret)) +
    "\"";

((TextView) findViewById(R.id.example)).setText(message);
```

<p align="center"><img width="40%" vspace="20" src="https://raw.githubusercontent.com/efraespada/AndroidStringObfuscator/master/sample.png"></p>

#### Obfuscating Resources
The plugin will obfuscate all string tags with `hidden="true"` as attribute.
```xml
<resources>
    <string name="app_name">String Obfuscator Sample</string>
    <string name="hello" hidden="true">
        <br><b>Hello <i>Mr O'Callaghan</i></b>
        <br>No, I'm talking with my father.
        <br>Yes yes, but <strong>take it easy</strong>.<br>
    </string>
    <string name="pattern" hidden="true">%1$s (%2$d)</string>
</resources>
```
Use the `reveal(int id)` static method to expose obfuscated strings on code:
```java
String hello = SC.reveal(R.string.hello); // Hello Mr O'Callaghan..
String pattern = SC.reveal(R.string.pattern, "hi", 3); // hi (3) 
```
You can also expose strings directly on layout:
 ```xml
<com.stringcare.library.SCTextView
     android:text="@string/hello"
     app:html="true"
     app:visible="true"/>
```
> Credits to [@Narvelan](https://github.com/Narvelan)
#### Programmatically Obfuscation
StringCare can be used for obfuscating data programmatically:
```java
String obfuscated = SC.obfuscate(string_var);
```
And read the original string where you want:
```java
String original = SC.reveal(obfuscated);
```

Sample
------

```java
SC.init(getApplicationContext());

// obfuscated resource
int stringId = R.string.hello;

String message = getString(stringId);
message += " is ";
message += SC.reveal(stringId);

// programmatically obfuscation
String mySecret = "lalilulelo";

message += "\n\nFor Metal Gear lovers:\n\n\"Snake, the password is " +
    SC.obfuscate(mySecret) +
    "\n\n.. or " +
    SC.reveal(SC.obfuscate(mySecret)) +
    "\"";

((TextView) findViewById(R.id.example)).setText(message);
```

<p align="center"><img width="40%" vspace="20" src="https://raw.githubusercontent.com/efraespada/AndroidStringObfuscator/master/sample.png"></p>

#### Obfuscating Resources
The plugin will obfuscate all string tags with `hidden="true"` as attribute.
```xml
<resources>
    <string name="app_name">String Obfuscator Sample</string>
    <string name="hello" hidden="true">
        <br><i>Hello there</i>
        <br>General <strong>Kenobi</strong>.<br>
    </string>
    <string name="test_a" hidden="true">%1$s (%2$d)</string>
    <string name="snake" hidden="true">\n\nla-li-lu-le-lo\n\n🐍😄🍉</string>
    <string name="snake2">\n\nla-li-lu-le-lo\n\n🐍😄🍉</string>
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

String hidden = getString(R.string.snake);
String original = getString(R.string.snake2);
String message = hidden;
message += "\n\n";
message += original;
message += "\n\n ";
message += (SC.reveal(R.string.snake).equals(original) ?
   "are the same 👍 " : "not the same 👎 ");


((TextView) findViewById(R.id.example)).setText(message);
```

<p align="center"><img width="40%" vspace="20" src="https://raw.githubusercontent.com/efraespada/AndroidStringObfuscator/develop/sample.png"></p>

### New Line
Use `\n` char for adding new lines. Android converts `enter` keys to a simple white space.
```xml
<resources>
    <string name="obfuscated" hidden="true">Hello there. 
        General Kenobi!
    </string>
    <string name="normal">Hello there. 
        General Kenobi!
    </string>
</resources>
```
- After the reveal process, the `obfuscated` string key will return `Hello there.[original tab space]General Kenobi![original tab space]`.

- The `normal` string key will return `Hello there. General Kenobi!`.

With the new-line char, `obfuscated` and `normal` string keys return the same:
```xml
<resources>
    <string name="obfuscated" hidden="true">Hello there.\nGeneral Kenobi!</string>
    <string name="normal">Hello there.\nGeneral Kenobi!</string>
</resources>
```

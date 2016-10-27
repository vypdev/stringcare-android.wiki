Every time you'll need to obfuscate strings in some app module, you'll have to setup its **build.gradle** file.

Obviously you'll need the library:

```groovy
repositories {
    jcenter()
}

dependencies {
    compile 'efraespada:androidstringobfuscator:0.2'
}
``` 

Now you can get encrypted strings by calling `AndroidStringObfuscator.simulateString(context, R.string.hello_world)`, but we don't want to encrypt every string one by one, we want to speed up that task. So let's add these lines to our gradle file:

```groovy
android.applicationVariants.all{ variant ->
    variant.mergeResources.doLast{
        println  ":" + project.name + ":stringObfuscation"
        def sha1 = ""
        if (variant.dirName == "release")       sha1 = "SHA1_fingerprint_RELEASE"
        else                                    sha1 = "SHA1_fingerprint_DEBUG"
        def sha1_ = sha1.replaceAll(":","")
        def path = "build" + File.separator + "intermediates" + File.separator + "res" + File.separator + "merged" + File.separator +  "${variant.dirName}" + File.separator + "values" + File.separator + "values.xml"
        def stringsFile = file(path)
        if (stringsFile.isFile()) {
            javaexec {
                main = "-jar";
                args = [
                        "AndroidStringObfuscator.jar",
                        path,
                        sha1
                ]
            }
            def stringsFileObfus = file(sha1_ + "/strings.xml")
            stringsFile.write(stringsFileObfus.getText('UTF-8'))
            stringsFileObfus.delete()
        } else logger.error("strings.xml file couldn't be found: " + path)
    }
}
```
At this point, you have to add [AndroidStringObfuscator.jar](https://github.com/efraespada/AndroidStringObfuscator/raw/master/sample/AndroidStringObfuscator.jar) to the app module.


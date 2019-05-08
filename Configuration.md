By default, the plugin will encrypt every `strings.xml` file inside `src/main` folder but you can choose a different configuration.

Let's suppose we have this application project (`app` and `library`).
<p align="center"><img width="100%" vspace="20" src="https://github.com/StringCare/AndroidPlugin/raw/master/images/schema.png"></p>

With this schema and no configuration defined, only two files will be encrypted at compilation time.
<p align="center"><img width="70%" vspace="20" src="https://github.com/StringCare/AndroidPlugin/raw/master/images/no_config.png"></p>

StringCare allows adding more resource folders and string file names to find strings to hide.
```groovy
apply plugin: StringCare
stringcare {
    modules {
        app {
            stringFiles = ['strings.xml',"more_strings.xml"]
            srcFolders = ['src/main', "src/other_variant_source"]
        }
        library {
            srcFolders = ['src/other_folder/main']
        }
    }
}
```
Enable debug logs if needed:
```groovy
apply plugin: StringCare
stringcare {
    debug true
}
```
By default, the plugin will encrypt every `strings.xml` file inside `src/main` folder but you can choose a different configuration.

Let's suppose we have this application project (`app` and `library`).
<p align="center"><img width="100%" vspace="20" src="https://github.com/StringCare/AndroidPlugin/raw/master/images/schema.png"></p>

With this schema and no configuration defined, only two files will be encrypted at compilation time.
<p align="center"><img width="70%" vspace="20" src="https://github.com/StringCare/AndroidPlugin/raw/master/images/no_config.png"></p>

StringCare allows adding more resource folders and string file names to find strings to hide.

### Additional Resource Folders
On root-level `build.gradle` file: 
```groovy
apply plugin: StringCare
stringcare {
    modules {
        app {
            stringFiles = ["strings.xml","more_strings.xml"]
            srcFolders = ["src${File.separator}main", "src${File.separator}other_variant_source"]
        }
        library {
            srcFolders = ['src${File.separator}other_folder${File.separator}main']
        }
    }
}
```
Module `build.gradle` files:
```groovy
// app build.gradle
android {
    sourceSets {
        main.res.srcDirs = ['src/main/res', 'src/other_variant_source/res']
    }
}
```
```groovy
// library build.gradle
android {
    sourceSets {
        main.res.srcDirs = ['src/other_folder/res']
    }
}
```
### Main Module
On root-level `build.gradle` file: 
> The default value is `app`
```groovy
apply plugin: StringCare
stringcare {
    main_module "base"
}
```
### Debug Logs
On root-level `build.gradle` file: 
```groovy
apply plugin: StringCare
stringcare {
    debug true
}
```
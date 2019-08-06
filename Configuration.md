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
            srcFolders = ["src/main", "src/other_variant_source"]
        }
        library {
            srcFolders = ['src/other_folder/main']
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
### Dynamic Application Ids
By default, it uses the default `applicationId` defined in the main module; any other `applicationId` configuration must be defined in SC.

#### BuildVariant Usage
```groovy
android {
    defaultConfig {
        applicationId "com.watermelon.app"
    }
    flavorDimensions "type"
    buildTypes {
        release {
            applicationIdSuffix ".release"
        }
        debug {
            applicationIdSuffix ".debug"
        }
    }
    productFlavors {
        prod {
            dimension "type"
        }
        dev {
            dimension "type"
            applicationIdSuffix ".dev"
        }
    }
}
```
```groovy
apply plugin: StringCare
stringcare {
    variants {
        prodDebug {
            applicationId = "com.watermelon.app.debug"
        }
        prodRelease {
            applicationId = "com.watermelon.app.release"
        }
        devDebug {
            applicationId = "com.watermelon.app.dev.debug"
        }
        devRelease {
            applicationId = "com.watermelon.app.dev.release"
        }
    }
}
```
#### Flavor Usage
```groovy
android {
    defaultConfig {
        applicationId "com.watermelon.app"
    }
    flavorDimensions "type"
    productFlavors {
        prod {
            dimension "type"
        }
        dev {
            dimension "type"
            applicationIdSuffix ".dev"
        }
    }
}
```
```groovy
apply plugin: StringCare
stringcare {
    variants {
        prod {
            applicationId = "com.watermelon.app"
        }
        dev {
            applicationId = "com.watermelon.app.dev"
        }
    }
}
```
#### BuildType Usage
```groovy
android {
    defaultConfig {
        applicationId "com.watermelon.app"
    }
    buildTypes {
        release {
            applicationIdSuffix ".release"
        }
        debug {
            applicationIdSuffix ".debug"
        }
    }
}
```
```groovy
apply plugin: StringCare
stringcare {
    variants {
        debug {
            applicationId = "com.watermelon.app.debug"
        }
        release {
            applicationId = "com.watermelon.app.release"
        }
    }
}
```
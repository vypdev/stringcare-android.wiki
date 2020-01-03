### Additional Resource Folders
```groovy
apply plugin: 'com.android.application'
apply plugin: StringCare

stringcare {
    debug false
    assetsFiles = ["*.json"]
    stringFiles = ['strings.xml']
    srcFolders = ['src/main']
}

android {
    sourceSets {
        main.res.srcDirs = ['src/main/res', 'src/other_variant_source/res']
    }
}
```

### Debug Logs
```groovy
apply plugin: 'com.android.application'
apply plugin: StringCare

stringcare {
    debug true
}
```
* config snapshots
```
    maven {
        url "https://oss.sonatype.org/content/repositories/snapshots/"
        mavenContent {
            snapshotsOnly()
        }
    }

```

* refresh-dependencies
```
./gradlew build --refresh-dependencies
```

* JVM Args
```
-Dfastjson2.features=disableReferenceDetect,disableArrayMapping,disableJSONB,disableAutoType
```
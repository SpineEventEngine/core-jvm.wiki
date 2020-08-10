Spine uses Gradle as the project build system.

## Gradle Configuration

1. Check out and open the project.
2. Sync Gradle. 
Wait for Maven repositories to be updated and indexes downloaded and built.
3. Build the project.

Use Gradle wrapper instead of local Gradle distrubution. To do so, use `gradlew clean` instead of `gradle clean` and so on.

> ***Note:*** Before configuring Gradle, make sure you have granted execution rights to Gradle wrapper on Unix-based systems
 using the `chmod +x ./gradlew` command.

## Working with snapshots
By default, Gradle build does not support snapshots. If you want to use a snapshot Spine build, your build scripts need to have the setup described below. 

#### Zero amount of seconds for caching
```        
    configurations.all { 
        resolutionStrategy.cacheChangingModulesFor 0, 'seconds' 
    }
```

#### `Changing` property for dependency set to `true`
Set up your snapshot dependencies to have `changing` property. For example:
```
   compile group: 'org.spine3', name: 'core-java', version: '0.1-SNAPSHOT', changing:true
```

#### Repeating for `buildscript`
Do the same for `buildscript` dependencies: repeat `configurations` section and apply `changing` attribute to `classpath` and other dependencies.


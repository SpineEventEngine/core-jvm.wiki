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
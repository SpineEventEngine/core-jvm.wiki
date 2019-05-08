### General Information
Spine uses Gradle project build system.

### Gradle Configuration

1. Check out and open the project.
2. Sync Gradle. 
Wait for Maven repositories to be updated and indexes downloaded and built.
3. Build the project.

Use Gradle wrapper instead of local Gradle distrubution. To do so, use `gradlew clean` instead of `gradle clean` and so on.

### Note
Before configuring Gradle, make sure you have granted execution rights to Gradle wrapper on Unix-based systems using the `chmod +x ./gradlew` command.


### IntelliJ IDEA Configuration and Dependencies

We store IntelliJ IDEA configuration and dependencies in a separate configuration Git repository. It's plugged in as a Git sub-module.

Refer to the [`config` repository](https://github.com/SpineEventEngine/config) and its `README` file for installation instructions.

### Development

Refer the [Development Process page](https://github.com/SpineEventEngine/core-java/wiki/Development-Process) for details.
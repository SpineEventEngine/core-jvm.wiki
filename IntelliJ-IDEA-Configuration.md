## Configure `.proto` File Type

You can create custom file types to enable parsing these files in the editor by defining highlighting schemes for keywords, comments, numbers, etc.  
To enable IntelliJ IDEA to decide how to treat a `.proto` file, you need to:  

1. Download a [configuration file](https://github.com/SpineEventEngine/core-java/blob/master/.idea/filetypes/Google%20Protobuf.xml).  
2. Move it to IntelliJ IDEA [config directory](https://www.jetbrains.com/idea/help/directories-used-by-intellij-idea-to-store-settings-caches-plugins-and-logs.html) and restart the IDE.

###### For Windows:
````
<SYSTEM DRIVE>\Users\<USER ACCOUNT NAME>\.<PRODUCT><VERSION>\config\filetypes
````

###### For Mac OS X:
````
~/Library/Preferences/<PRODUCT><VERSION>/filetypes
````

###### For Linux and the Other UNIX Systems:
````
~/.<PRODUCT><VERSION>/config/filetypes
````

Where `PRODUCT` is `IntelliJIdea` or `IdeaIC`, `VERSION` is IntelliJ IDEA version (14, 15, etc).


## Live Templates

The templates are available for the repeated patterns. To install the template group please use the provided [`spine.xml`](https://drive.google.com/a/teamdev.com/file/d/0B562RqcmJm7OeEl6ZnAzZmRuaVk/view?usp=sharing) file. It should be copied to the IDEA settings folder (more on that [here](https://www.jetbrains.com/help/idea/sharing-live-templates.html)).

After the installation the IDEA should be restarted. The settings screen will then look like this:
![IDEA `spine` group](https://docs.google.com/uc?id=0B562RqcmJm7OdlFwV19uNFJMMHc)

## Automatic configuration updates

All Spine projects use the same code style settings, inspection profiles etc. The manual updating of these files after a change in a project is time consuming. There is the script, `core-java/config/update-spine-config`, which solves the problem and updates required files automatically.

### The script usage
E.g. you want to update configuration for `SpineEventEngine/tools`:

1. Copy the `core-java/config/update-spine-config.sh` or `*.bat` to `.../IdeaProjects/tools/config`.
2. (Optional): change the list of files, which you want to update. By default it updates `.idea/` configuration and the contents of `scripts/` folder.
3. Execute the script, which does the following:
    1. Replaces files by the corresponding ones from `core-java`.
    2. If there are differences after the replacement, executes the following steps.
    3. Creates a new branch.
    4. Creates a commit with the updated files.
    5. Pushes the commit.
4. Manually create a pull request for the changes.

## Enable Error Prone

### Installing Plug-in
1. Start IDEA and open the Plugins dialog.
2. Click the button “Browse repositories”, choose the category `Build`.
3. Find the “Error-prone Compiler Integration” plugin.
4. Right-click and choose “Download and install”.

The IDE will restart after you close the dialogs.

### Selecting Compiler

1. Open Settings (if under macOS, Preferences) dialog. 
2. Select Compiler | Java Compiler | Use compiler: Javac with error-prone.
3. Make sure that Compiler | Use external build is NOT selected.

### Exclude `generated` files

Add the following option to the “Additional command line parameters” field of the Compiler | Java Compiler dialog:

```bash
-XepExcludedPaths:.*/generated/.*
```
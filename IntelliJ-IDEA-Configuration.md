### Automatic configuration updates

All Spine projects use the same code style settings, inspection profiles etc. The manual updating of these files after a change in a project is time consuming. There is the script `core-java/config/update-spine-config`, which solves the problem and updates required files automatically.

#### What the script actually does:
1. Takes files from `core-java` and updates them in a project, where it is located.
2. If there are differences between local versions and downloaded ones, executes the following steps.
3. Creates a new branch.
4. Pushes a commit with the updated files.

#### The script usage
E.g. you want to update configuration for `core-java/tools`:

1. Copy the `core-java/config/update-spine-config.sh` or `*.bat` to `.../IdeaProjects/tools/foo`. Where `foo` is a sub folder in `tools` project directory (the script assumes, that it is located in a project sub folder).
2. Change the list of files, which you want to update, if there specific requirements.
3. Execute the script.
4. Manually create a pull request for the changes.

### Configure `.proto` File Type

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


### Live Templates

The templates are available for the repeated patterns. To install the template group please use the provided [`spine.xml`](https://drive.google.com/a/teamdev.com/file/d/0B562RqcmJm7OeEl6ZnAzZmRuaVk/view?usp=sharing) file. It should be copied to the IDEA settings folder (more on that [here](https://www.jetbrains.com/help/idea/sharing-live-templates.html)).

After the installation the IDEA should be restarted. The settings screen will then look like this:
![IDEA `spine` group](https://docs.google.com/uc?id=0B562RqcmJm7OdlFwV19uNFJMMHc)
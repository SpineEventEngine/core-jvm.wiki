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
![IDEA `spine` group](https://lh3.googleusercontent.com/uYL0qbZ5JRdAKCMllJzLT62IPLV9e1YBwLKpuV8X8B0a75RTHsxcBI7qkdABegCJMBxzYMAF0fE-BW4=w1596-h659-rw)
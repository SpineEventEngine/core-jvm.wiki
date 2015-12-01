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
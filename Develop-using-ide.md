# 1.2 Using the IDE  [Mod Development]
### PLEASE NOTE: This tutorial is based on IDE version 0.4 and above, if you have an older version you can download it (all existing mods will open but delete 'bin' folder and create 'res' folder)

The IDE can be found on the [downloads page](http://simon816.hostzi.com/dev/ComcraftML/downloads/) and is recommended for developing Comcraft Mods.  
I should point out it is WIP (Work In Progress) and more features will be added as well as less bugs.  
It is _slightly_ similar to Eclipse IDE as I have based it around that but lacks many features.

Hopefully most functionally will be self-explanatory but I'll run through a list of features.

### Making a Hello World mod with custom language
Open the IDE, it will prompt for a workspace directory - press OK when ready  
You will see the welcome screen  
Follow this image to create a new mod project:
![New Project](http://simon816.hostzi.com/dev/ComcraftML/screens/screen1.jpg)
File names should follow [Java package conventions](http://docs.oracle.com/javase/tutorial/java/package/namingpkgs.html)

This creates a set of files/folders and adds it to the mod list.  
The main class is created and the Mod Descriptor is automatically opened  
![Project Created](http://simon816.hostzi.com/dev/ComcraftML/screens/screen2.jpg)

Open the main 'class' (double click) and type code
![Code Editor](http://simon816.hostzi.com/dev/ComcraftML/screens/screen3.jpg)  
See [[View the API docs|develop-apidocs]] for all supported objects  
**Note:** Press Save File. (It will also ask for saving when closing the IDE and when closing the file tab)

Now Lets create the file /lang/custom.lng  
Right click on res, choose New Folder and type lang in the prompt  
![New Folder](http://simon816.hostzi.com/dev/ComcraftML/screens/screen4.jpg)

Then do the same but choosing New File and enter custom.lng  
![New File](http://simon816.hostzi.com/dev/ComcraftML/screens/screen5.jpg)  
Because we are editing a file to load as a language, enter language syntax, see templates etc [here](http://www.getlocalization.com/comcraft/)  

Type what you want to put in the file, for languages - any missing translations default to English.
![Edit Language File](http://simon816.hostzi.com/dev/ComcraftML/screens/screen6.jpg)
Press Save File again for this file

Some features are not covered here, but right click on various elements on the navigation pane on the left to discover easy to use options.

To package your mod into a .mod file click the Package Mod button (All files must be saved beforehand)
![Package Mod](http://simon816.hostzi.com/dev/ComcraftML/screens/screen7.jpg)
(Bug: the deployed directory is not added to the file list (it is there though), restart IDE to fix)

Now your mod is packaged you can review the metadata for the .mod file by clicking on it.
![Mod File](http://simon816.hostzi.com/dev/ComcraftML/screens/screen8.jpg)


***
**Mod Development Trail**  
**[[Home|Home]] -> [[Getting Started|develop-get-started]] -> Using The IDE -> [[View the API docs|develop-apidocs]]**
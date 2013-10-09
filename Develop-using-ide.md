# 1.2 Using the IDE  [Mod Development]
## PLEASE NOTE: IDE is going to change to become much better, but you can still get a feel for it now
The IDE can be found on the [downloads page](http://simon816.hostzi.com/dev/ComcraftML/downloads/) and is recommended for developing Comcraft Mods.  
I should point out it is WIP (Work In Progress) and more features will be added as well as less bugs.  
It is _slightly_ similar to Eclipse IDE as I have based it around that but lacks many features.

Hopefully most functionally will be self-explanatory but I'll run through a list of features.

### Making a Hello World mod
Open the IDE, it will prompt for a workspace directory - press OK when ready  
Follow this image to create a new mod project:
![New Project](http://simon816.hostzi.com/images/screenshots/comcraftML/screen1.png)

This then creates a set of files/folders and adds it to the mod list.
![Project Created](http://simon816.hostzi.com/images/screenshots/comcraftML/screen2.png)

In the ccmod.info file, Type 3 lines:
 1. Friendly mod name
 2. Sub text (Short description)
 3. path to the file to execute in format `package.name.modfile`

![Mod Info](http://simon816.hostzi.com/images/screenshots/comcraftML/screen3.png)

Create a new package, use [Java package conventions](http://docs.oracle.com/javase/tutorial/java/package/namingpkgs.html)
![Mod Info](http://simon816.hostzi.com/images/screenshots/comcraftML/screen4.png)

Create a mod file (don't specify extension, .cmod is added automatically)
![Mod Info](http://simon816.hostzi.com/images/screenshots/comcraftML/screen5.png)

Click on the file to open it and start typing Javascript
![Mod Info](http://simon816.hostzi.com/images/screenshots/comcraftML/screen6.png)

See [[View the API docs|develop-apidocs]] for all supported objects

***
**Mod Development Trail**  
**[[Home|Home]] -> [[Getting Started|develop-get-started]] -> Using The IDE -> [[View the API docs|develop-apidocs]]**
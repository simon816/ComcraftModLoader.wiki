# 2.2 Test on your phone  [Mod Testing]
After compiling you mod files, you can now package the application for running on your phone, this process will become automated in future versions of the IDE, i may even use a compression algorithm (.zip or .gz maybe).  
On your phone, you must have running Comcraft with Mod Loader 0.1 or higher and ran the app at least once to generate the comcraft directory (where texturepacks, world saves etc. go).  
In the comcraft directory, there is a mods folder, open it and create a folder where your mod will go so the resulting structure should look similar to this:
```
<comcraft root>
    /mods
      /HelloWorld (your mod)
    /music
    /saves
    /screenshots
    /texturepacks
```
From your workspace, copy everything **within** the `bin` folder to your mod directory (`HelloWorld` for example). Then copy the ccmod.info file into the directory too.
Your mod folder should be like this:
```
/mods
  /HelloWorld (your mod)
    / (com, net, org etc.) (whatever in the bin folder on the workspace)
    /ccmod.info
```
Now run Comcraft as normal (close and reopen if running already) and you mod should appear in the mods menu option. Here's a screenshot of the HelloWorld mod made earlier appearing in the mods menu:

![Mod Screenshot](http://simon816.hostzi.com/images/screenshots/comcraftML/mobile1.jpg)

***
**Mod Testing Trail**  
**[[Home|Home]] -> [[Compile your mod|test-compile]] -> Test on your phone -> [[Test on the Oracle Java(TM) Platform Micro Edition SDK|test-on-sdk]]**
# 4.1 Setup [Contributing]
In order to help develop Comcraft Mod Loader, you need to setup a development environment.

In this tutorial I will be using Eclipse IDE because that is what I use, if you use Netbeans for example then you will have to work it out manually.

You will need
* [Eclipse Indigo or better](http://eclipse.org/)
* [MTJ (Mobile Tools for Java) 1.1.2 or better](http://www.eclipse.org/mtj/)
* [Java ME SDK 3.2 or better](http://www.oracle.com/technetwork/java/javame/javamobile/download/sdk/index.html)

I will not cover how to setup these software, there is [help available](http://docs.oracle.com/javame/dev-tools/jme-sdk-3.3/ecl/html/toc.htm).

Begin by opening a workspace or creating a new one then at the top right of the screen click Open Perspective  
![Open Perspective](http://www.simon816.com/project/comcraftml/wiki/eclipse/open_perspective.png)

Select Java ME from the choices.  
![Java ME Choice](http://www.simon816.com/project/comcraftml/wiki/eclipse/j2me_perspective.png)

On the menu bar at the top click Window then Preferences. On the dialog window navigate to Java Me -> Device Management  
![Device Management](http://www.simon816.com/project/comcraftml/wiki/eclipse/device_management.png)

Click Manual Install, browse to the installation directory of the SDK an allow it to search for devices
![Device Search](http://www.simon816.com/project/comcraftml/wiki/eclipse/device_search.png)

Press Finish to close dialog an return to Device Management where you can select default device and press OK.  
![Confirm](http://www.simon816.com/project/comcraftml/wiki/eclipse/confim_device_mgmnt.png)

Now Click File->Import  
![Import](http://www.simon816.com/project/comcraftml/wiki/eclipse/import.png)

And select Existing Projects into Workspace  
![Select Type](http://www.simon816.com/project/comcraftml/wiki/eclipse/select_project_type.png)

Browse to project files, you can obtain the files by cloning the repository or using Download Zip button on GitHub.
![Browse to files](http://www.simon816.com/project/comcraftml/wiki/eclipse/import_browse.png)  
I recommend you tick Copy projects into workspace so you have a backup of the original files.

Now you have everything to start developing, but first test running by opening Application Descriptor and click on Launch as emulated Java ME JAD  
![Test](http://www.simon816.com/project/comcraftml/wiki/eclipse/launch_test.png)


***
**Contributing**  
**[[Home|Home]] -> Setup, Requirements -> [[Using MINIJOE|contribute-minijoe]]** 
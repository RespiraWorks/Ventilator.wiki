## Installing Inventor

* get credentials to our google suite and configure your @respira.works email
* use this email to register with Autodesk
* ask Curtis to get you a license
* install using the Autodesk Desktop App
* install Inventor Professional 2021, keep it updated

## Using Content Center parts in Inventor

Some of the hardware in our CAD comes from the Inventor Content Center. If you try to load our assemblies and it is asking for part files for nuts and bolts that don't seem to be anywhere in our repo, stop and read this first.

It appears that Inventor needs to "load into cache" those specific parts from its libraries at least once, and after that they are available. I.e. they get "unzipped" or whatever and the files are placed in your local Inventor directories where it can henceforth find them. This is how we get them to open correctly:
* open assembly, skipping the parts that it does not find
* take just one(!) instance of the unfound part, right click and pick something that looks like "Replace from Content center"
* the name of the part in the assembly should tell you what to search for, and once you select the "family" of parts, you will also need to select the size, which is labeled in assembly;
* do this for one of each of the part types that are not being found
* now close the assembly WITHOUT saving; all those components will already be cached up on your PC
* open the same assembly again, and parts should load without complaint

If you are not finding the parts in the Content Center, it maybe that your Inventor is out of date. Also, there is an [article](https://knowledge.autodesk.com/support/inventor/troubleshooting/caas/sfdcarticles/sfdcarticles/Inventor-Content-Center-libraries-are-empty.html) explaining some possible solutions.

## Making real threads in Inventor

When you make threads in a hole, Inventor by default just makes a stand-in object that may be rendered as threads. This is fine for modeling existing parts, but if the intention is to make a 3d-printable object that has actual threads for inserting a bolt, a pneumatic fitting or a sensor, this will not produce the physical threads.

You need to install the following plugin: [coolOrange threadModeler](https://apps.autodesk.com/INVNTOR/en/Detail/Index?id=2540506896683021779&appLang=en&os=Win64&autostart=true).

Please not that it may not have yet been ported to the newest version of Inventor. You will need to "hack" this plugin to get it working. The solution is posted in the comments section by a user Alicia Clark. Making a copy here just in case:

Open 
`c:\ProgramData\Autodesk\ApplicationPlugins\coolOrange_threadModeler.bundle\Contents\coolOrange.ThreadModeler.Inventor.addin`
and find a line that contains `<SupportedSoftwareVersionLessThan>`.

Change this:
```
<SupportedSoftwareVersionGreaterThan>21..</SupportedSoftwareVersionGreaterThan>
```
to this:
```
<SupportedSoftwareVersionLessThan>26..</SupportedSoftwareVersionLessThan>
```

Restart the program and should load!

If you cannot see the `c:\ProgramData` folder, go to `Control Panel`, then `Appearance & Personalization`, then `Folder Options`.
Click the `View` tab and make sure the bullet that says `Show Hidden Files & Folders` is selected. After you click Apply it will show up.

Additional note: It might still not appear in the navigation panel, therefore one has to go to `Tools->Add-Ins` and manually change the default mark `Blocked` to `Load Automatically`.


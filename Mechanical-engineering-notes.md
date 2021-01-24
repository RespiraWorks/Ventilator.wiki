## Installing Inventor

* get credentials to our google suite and configure your @respira.works email
* use this email to register with Autodesk
* ask Curtis to get you a license
* install using the Autodesk Desktop App
* install Inventor Professional 2021, keep it updated

## Using Content Center parts in Inventor

Some of the hardware in our CAD comes from the Inventor Content Center. If you try to load our assemblies and it is asking for part files for nuts and bolts that don't seem to be anywhere in our repo, you may have failed to install this feature.

There is an [article](https://knowledge.autodesk.com/support/inventor/troubleshooting/caas/sfdcarticles/sfdcarticles/Inventor-Content-Center-libraries-are-empty.html) explaining some possible solutions.

## Making real threads in Inventor

When you make threads in a hole, Inventor by default just makes a stand-in object that may be rendered as threads. This is fine for modeling existing parts, but if the intention is to make a 3d-printable object that has actual threads for inserting a bolt, a pneumatic fitting or a sensor, this will not produce the physical threads.

You need to install the following plugin: [coolOrange threadModeler](https://apps.autodesk.com/INVNTOR/en/Detail/Index?id=2540506896683021779&appLang=en&os=Win64&autostart=true).

Please not that it may not have yet been ported to the newest version of Inventor. You will need to "hack" this plugin to get it working. The solution is posted in the comments section by a user Alicia Clark. Making a copy here just in case:

```
As others have said, to get it to work with 2021 simply navigate to this file:  open c:\ProgramData\Autodesk\ApplicationPlugins\coolOrange_threadModeler.bundle\Contents\coolOrange.ThreadModeler.Inventor.addin and edit <SupportedSoftwareVersionLessThan> (you can use notepad) and change the line <SupportedSoftwareVersionGreaterThan>21..</SupportedSoftwareVersionGreaterThan>

  <SupportedSoftwareVersionLessThan>26..</SupportedSoftwareVersionLessThan>

Restart the program and it'll load in!

If you cannot see the c:\ProgramData folder, go to Control Panel, then Appearance & Personalization, then Folder Options. Click the "View" tab and make sure the bullet that says "Show Hidden Files & Folders" is selected. After you click Apply it will show up.

 A small additional note: It might still not appear in the navigation panel, therefore one has to go to "Tools->Add-Ins" and manually change the default mark "Blocked" to "Load Automatically".
```


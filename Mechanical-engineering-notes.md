## What should a (sub-)assembly page contain?

Whenever you update a part or sub-assembly, you should also update the most proximate documentation. The original CAD file and all exported views, drawings and step files should be updated and linked from the nearest `README.md`. All content should be discoverable via links and not only by
crawling the repository directories.

A sub-assembly page should contain the following:
* the reasoning for the design - the fundamental reasons for why a design is the way it is
* summary of design history, of significant changes
* files or links to original CAD, derived step files and possibly 3d-printer files with scaffolding
* a bill of materials needed to produce the component, with links, prices and descriptions
* a list of specialized tools that may be needed in the production process
* fabrication process and common problems to watch out for
* tentative plans or implications for fabrication at scale
* link to characterization tests and data
* link to software that interfaces with component
* link to any validation tests that are available to evaluate individual assemblies

Please become familiar with existing pages to pick up examples of what it should contain and how it should look.

Some of the above may not be done for each component. Please help us fill this information out.

## Installing Inventor

* get credentials to our google suite and configure your @respira.works email
* use this email to register with Autodesk
* ask Curtis to get you a license
* install using the Autodesk Desktop App
* install Inventor Professional 2021, keep it updated

## Configuring inventor defaults

Please configure your inventor to use metric (mm) by default. You might be creating tubing and other sketch-based parts, which may get generated
in imperial, which is not what we want.

For how to configure the default template to use mm, read [this article](https://knowledge.autodesk.com/support/inventor/learn-explore/caas/sfdcarticles/sfdcarticles/How-to-switch-the-default-units-from-imperial-to-metric-in-Inventor.html).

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

### Installing threadModeler

To generate real threads in your models you need to install the following plugin: [coolOrange threadModeler](https://apps.autodesk.com/INVNTOR/en/Detail/Index?id=2540506896683021779&appLang=en&os=Win64&autostart=true).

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

### Using threadModeler

You will find tutorials on how to use theadModeler on Youtube. The general gist is that you must model a hole using the **MAJOR** radius of the threads you intend to have. This is because threadModeler always builds threads out from the edges, rather than cutting them into the solid. If you use a smaller radius, you will have inadvertently "clogged up" the threads that will be generated. Inventor's "Hole" tool is notorious for doing whatever it wants to do. It is always safer to make your own sketch and extrude the hole to precisely the radius you need.

#### Modeling tapered threads

A special case of this is modeling tapered threads, such as NPT. You should create your own tapered hole using an initial diameter and pitch angle. You may want to look up thread definitions in the Inventor-supplied `threads.xls` or consult something like [this page](https://amesweb.info/Screws/NPT-Thread-Chart.aspx), which also links to a [calculator tool](https://amesweb.info/Screws/npt-thread-calculator.aspx) that provides more of the parameters defined in the drawing.

Note that "external threads" refers to those on the male interface, while the "hand-tight" and "wrench makeup" parameters refer to dimensions that apply to the female interface.

Check your thread fit by attempting to interface the components in assembly with cross-section view.

## Custom parts and file exports

If a custom part is meant for manufacturing, it will have a number of exported files, such as drawings, step files for 3d printing, for laser cutting and possibly renderings and illustrations of final product. If a custom part has any of these "outputs" it is probably a good idea to put this part in its own directory. In case of tightly related components that form a self-contained sub-assembly, it might make sense to keep 2 or 3 parts together in the same folder.

* Keep custom-manufactured parts in separate folders
* Keep the file **names** the same, have them differ only by **extension** (type), except:
  * Have an appended `_rendering.jpg` for renderings
  * Have an appended `_printed.jpg` for photo of manufactured item
* Prefer `jpg` over `png`. Smaller files.
* Don't forget to resize the graphics according to recommendations in the [Documentation style guide](Documentation-style-guide).
* If you ever modify the CAD model, make sure to update all the "exports".
* Keep a `README.md` file in this directory, which should document:
  * Links to all CAD files and their "outputs", to make sure all content is easily discoverable
  * Any nuances in constraint/parameter manipulation for customizing the part
  * Any 3d printing advice, such as required tapping of threads
  * Any change history, motivations for changes in design
  * Tentative plans or implications for fabrication at scale
  * Notes on problems and/or planned improvements, links to tickets

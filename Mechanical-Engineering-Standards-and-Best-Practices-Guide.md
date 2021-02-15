## 1. Purpose and Scope
This wiki serves to provide guidelines and standards for and is applicable to:
* All mechanical engineering drawings at RespiraWorks.
* All 3D CAD models at RespiraWorks.
* General guidelines related to the mechanical engineering workflow.
## 2. Policy
All mechanical engineering drawings and models are created with a Computer Aided Design (CAD) system. The software used at Respiraworks for these purposes belong to  the Autodesk Suite. We mainly work in [Autodesk Inventor&reg;](https://en.wikipedia.org/wiki/Autodesk_Inventor). However, at the time of writing this wiki, not all content resides in Autodesk Inventor&reg;. We are currently in the process of migrating all models. See [Section 4](#installing-inventor) below for details on how to get access to these software so you can begin working.
## 3. Responsibilities
Mechanical engineers are responsible for:
1. Assuring that they are aware of and understand the procedures described in this document.
2. Assuring that these design standards are implemented in their work to the best of their ability.
## 4. Installing Inventor&reg;
To begin working on any of the Autodesk software, you will need to:
1. Obtain credentials to our Google Suite and configure your *@respira.works* e-mail.
2. Contact Curtis to help you set up your license to use Autodesk software.
3. Upon receiving instructions, use your  *@respira.works* e-mail to register with Autodesk.
4. Install Inventor 2021.
5. Install the Autodesk  use this email to register with Autodesk Desktop App. This will help you keep all your Autodesk software updated.
## 5. Standards and formats
We work in metric. All our parts, custom components, drawings etc. must be created in/updated to metric units. If you find non-compliant files, please do your best to update them. 
All drawings shall be made on one of the following International Organization for Standardization (ISO) standard sizes: 
*  Horizontal
    - A0 (1188 x 840 mm)
    - A1 (840 x 594 mm) 
    - A2 (594 x 420 mm) 
    - A3 (420 x 297 mm) 
* Vertical
    - A4 (297 x 210 mm)

### 5.1 Drawing Templates
You can find these templates for these sheets in the [RespiraWorks Engineering Knowledge Hub](https://github.com/RespiraWorks/Engineering-Knowledge-Hub) inside the CAD templates directory. Install these templates so that you can use them in your drawings easily, instead of having to copy paste this document whenever your create a drawing. To do so, follow these steps:
1. Open Inventor&reg;
2. Click on the 'new' icon (shown by a blank sheet) or press `Ctrl+N`
3. A new window will pop up. Note the path to your templates folder below the just below the window's title bar. It should be something like:  
`C:\Users\Public\Documents\Autodesk\Inventor 2021\Templates\en-US`
4. Download all the files, except the README, in the CAD templates directory into the folder above.
5. Done. These templates will now show up in the dialog box when you click the 'new' icon. Now whenever you create a new drawing, simply select the template to start with.
6. You will need to edit the title block when you are creating your drawings to reflect your name, the part title and other such details.
    *  Select your current document in the model tree on the left-hand pane (the highest item in the tree) and right click.
    * Select `iProperties` from the contextual menu
    * You will find the different elements under the different tabs - `Summary`, `Project` etc.
    * You can even navigate to the folder above and open the template that you want to edit. Make changes in that file (e.g. your name), to see these reflected across all your drawings.

### 5.2 Information in Title Block and Revision History
Some other points to be noted for drawings:
1. The 'Revision History' table reflects the latest changes and edits to the document. Keep this updated so that the individuals working on that file next can get a quick idea about the latest updates and the state of the document. Revision histories are order alphabetically - with '0' being the creation and '1', '2'... being the subsequent edits.
2. In the Title block, the 'TITLE' only reflects the name of the part and must not be confused with the 'DWG. NO.' which automatically references the name of the file.   
3. Label your 'Base View' at the minimum. 
4. Include assembled and exploded views in your assembly drawings along with a parts list.
5. Ensure that you are working in metric by going under the 'Tools' tab to the 'Document Settings'. In the dialog box, under the 'Standard' tab, select 'ASME mm' for the active standards.  
![](https://raw.githubusercontent.com/RespiraWorks/Engineering-Knowledge-Hub/main/wiki-screenshots/12.jpg)  
Also ensure that you are in metric units under the 'Units' tab. 
![](https://raw.githubusercontent.com/RespiraWorks/Engineering-Knowledge-Hub/main/wiki-screenshots/13.jpg)  
## 6. 3D Model Standards
We parameterize all our models as a good design practice. While direct modeling may be quick and easy, parametric modeling will allow multiple users working on the same files to easily keep track of changes. This is also in keeping with our philosophy of being open-source. We want anybody to be able to freely access our models and easily edit them. Parameterizing all the different models not only frees up time by reducing effort spent updating all instances of changed parameters, but also allows for superior control throughout the different levels of product families. 
### 6.1 Variable naming practices
When creating any part file, name your variables in the 'Parameters' dialog box of the Quick Access Toolbar (QAT).
![](https://raw.githubusercontent.com/RespiraWorks/Engineering-Knowledge-Hub/main/wiki-screenshots/14.jpg)  
Name variables such that they are easy to understand for a person looking at the model for the first time. A good idea is to name them *partname_featurename* as in the screenshots below.  
![](https://raw.githubusercontent.com/RespiraWorks/Engineering-Knowledge-Hub/main/wiki-screenshots/2.jpg)  
### 6.2 Parameterizing across parts
Mark variables for export so they can be used across different part files.
![](https://raw.githubusercontent.com/RespiraWorks/Engineering-Knowledge-Hub/main/wiki-screenshots/3.jpg)  
Now we can use the display dimensions to create the cutout. To do so, go to 'Link' in the parameters box and open your part. Select all the variables necessary for import  
![](https://raw.githubusercontent.com/RespiraWorks/Engineering-Knowledge-Hub/main/wiki-screenshots/4.jpg)  
Use these imported variables to drive the corresponding features in your sketch by selecting the arrow next to the parameter value and clicking on list parameters  
![](https://raw.githubusercontent.com/RespiraWorks/Engineering-Knowledge-Hub/main/wiki-screenshots/5.jpg)  
and selecting the correct option.  
![](https://raw.githubusercontent.com/RespiraWorks/Engineering-Knowledge-Hub/main/wiki-screenshots/6.jpg)  
So if we update the display, we need only go to the 'Manage' tab and 'Update' the model to reflect the changes.  
This was the original width:  
![](https://raw.githubusercontent.com/RespiraWorks/Engineering-Knowledge-Hub/main/wiki-screenshots/7.jpg)  
The width was changed in the LCD panel part file:  
![](https://raw.githubusercontent.com/RespiraWorks/Engineering-Knowledge-Hub/main/wiki-screenshots/8.jpg)  
Click Update:  
![](https://raw.githubusercontent.com/RespiraWorks/Engineering-Knowledge-Hub/main/wiki-screenshots/9.jpg)  
The change was automatically brought over:  
![](https://raw.githubusercontent.com/RespiraWorks/Engineering-Knowledge-Hub/main/wiki-screenshots/10.jpg)  
### 6.3 Tips on creating Holes, Fillets and other features  
Wherever possible, use the 'Hole' tool under the '3D Model' tab to create your hole cutouts. It will *greatly* simplify the documentation process when creating the 2D drawings by giving you a quick way of creating a 'Hole Table' which gives locations, sizes, depth (and more!) of all holes in the part. This only works with holes created by the 'Hole' tool. The same goes for other features like fillets, chamfers etc.  
![](https://raw.githubusercontent.com/RespiraWorks/Engineering-Knowledge-Hub/main/wiki-screenshots/11.jpg)  
### 6.4 Materials and appearances  
Assign correct material properties in the Quick Access Toolbar to allow for renderings to be displayed faithfully.
### 6.5 Assembly part naming guidelines
Keep short and easily understandable names for nuts, washers, screws etc. that are part of the assemblies. Do not include too many technical specifications in the assembly model tree like `PHILLIPS PAN HEAD SCREW_M2 x 0.4 x 12mm LONG_AISI 18-8 SS v4.ipt`. Use a simple name like `m2_panelmountingscrew.ipt` instead. Supply all such technical information in the file name of the CAD model and BOMs which should be part of the READMEs. Also be sure to update READMEs whenever you add/change parts.
### 6.5 Modeling real threads in Inventor
When you make threads in a hole, Inventor by default just makes a stand-in object that may be rendered as threads. This is fine for modeling existing parts, but if the intention is to make a 3d-printable object that has actual threads for inserting a bolt, a pneumatic fitting or a sensor, this will not produce the physical threads.

#### Installing threadModeler

To generate real threads in your models you need to install the following plugin: [coolOrange threadModeler](https://apps.autodesk.com/INVNTOR/en/Detail/Index?id=2540506896683021779&appLang=en&os=Win64&autostart=true).

Please note that it may not have yet been ported to the newest version of Inventor. You will need to "hack" this plugin to get it working. The solution is posted in the comments section by a user Alicia Clark. Making a copy here just in case:

Open 
`c:\ProgramData\Autodesk\ApplicationPlugins\coolOrange_threadModeler.bundle\Contents\coolOrange.ThreadModeler.Inventor.addin`  
and find a line that contains   `<SupportedSoftwareVersionLessThan>`.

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

#### Using threadModeler

You will find tutorials on how to use theadModeler on Youtube. The general gist is that you must model a hole using the **MINOR** radius (i.e. root of the thread) of the threads you intend to have. This is because threadModeler always builds threads out from the edges, rather than cutting them into the solid. If you use a smaller radius, you will have inadvertently "clogged up" the threads that will be generated. Inventor's "Hole" tool is notorious for doing whatever it wants to do. It is always safer to make your own sketch and extrude the hole to precisely the radius you need.

##### Modeling tapered threads

A special case of this is modeling tapered threads, such as NPT. You should create your own tapered hole using an initial diameter and pitch angle. You may want to look up thread definitions in the Inventor-supplied `threads.xls` or consult something like [this page](https://amesweb.info/Screws/NPT-Thread-Chart.aspx), which also links to a [calculator tool](https://amesweb.info/Screws/npt-thread-calculator.aspx) that provides more of the parameters defined in the drawing.

Note that "external threads" refers to those on the male interface, while the "hand-tight" and "wrench makeup" parameters refer to dimensions that apply to the female interface.

Check your thread fit by attempting to interface the components in assembly with cross-section view.
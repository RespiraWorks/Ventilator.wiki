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
## 5. Standards and formats
We work in metric. All our parts, custom components, drawings etc. must be created in/updated to metric units. If you find non-compliant files, please do your best to update them. 
All drawings shall be made on one of the following International Organization for Standardization (ISO) standard sizes: 
*  Horizontal
    - A1 (840 x 594 mm) 
    - A2 (594 x 420 mm) 
    - A3 (420 x 297 mm) 
    - A4 (297 x 210 mm)
* Vertical
    - A4 (210 x 297 mm)

### 5.1 Drawing Templates
You can find these templates for these sheets in the [RespiraWorks inventor-config repository](https://github.com/RespiraWorks/inventor-config). Install these templates so that you can use them in your drawings easily, instead of having to copy paste this document whenever your create a drawing. To do so, follow these steps:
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
![](https://raw.githubusercontent.com/RespiraWorks/inventor-config/main/wiki-screenshots/12.jpg)  
Also ensure that you are in metric units under the 'Units' tab. 
![](https://raw.githubusercontent.com/RespiraWorks/inventor-config/main/wiki-screenshots/13.jpg)  
## 6. 3D Model Standards
We parameterize all our models as a good design practice. While direct modeling may be quick and easy, parametric modeling will allow multiple users working on the same files to easily keep track of changes. This is also in keeping with our philosophy of being open-source. We want anybody to be able to freely access our models and easily edit them. Parameterizing all the different models not only frees up time by reducing effort spent updating all instances of changed parameters, but also allows for superior control throughout the different levels of product families. 
### 6.1 Variable naming practices
When creating any part file, name your variables in the 'Parameters' dialog box of the Quick Access Toolbar (QAT).
![](https://raw.githubusercontent.com/RespiraWorks/inventor-config/main/wiki-screenshots/14.jpg)  
Name variables such that they are easy to understand for a person looking at the model for the first time. A good idea is to name them *partname_featurename* as in the screenshots below.  
![](https://raw.githubusercontent.com/RespiraWorks/inventor-config/main/wiki-screenshots/2.jpg)  
### 6.2 Parameterizing across parts
Mark variables for export so they can be used across different part files.
![](https://raw.githubusercontent.com/RespiraWorks/inventor-config/main/wiki-screenshots/3.jpg)  
Now we can use the display dimensions to create the cutout. To do so, go to 'Link' in the parameters box and open your part. Select all the variables necessary for import  
![](https://raw.githubusercontent.com/RespiraWorks/inventor-config/main/wiki-screenshots/4.jpg)  
Use these imported variables to drive the corresponding features in your sketch by selecting the arrow next to the parameter value and clicking on list parameters  
![](https://raw.githubusercontent.com/RespiraWorks/inventor-config/main/wiki-screenshots/5.jpg)  
and selecting the correct option.  
![](https://raw.githubusercontent.com/RespiraWorks/inventor-config/main/wiki-screenshots/6.jpg)  
So if we update the display, we need only go to the 'Manage' tab and 'Update' the model to reflect the changes.  
This was the original width:  
![](https://raw.githubusercontent.com/RespiraWorks/inventor-config/main/wiki-screenshots/7.jpg)  
The width was changed in the LCD panel part file:  
![](https://raw.githubusercontent.com/RespiraWorks/inventor-config/main/wiki-screenshots/8.jpg)  
Click Update:  
![](https://raw.githubusercontent.com/RespiraWorks/inventor-config/main/wiki-screenshots/9.jpg)  
The change was automatically brought over:  
![](https://raw.githubusercontent.com/RespiraWorks/inventor-config/main/wiki-screenshots/10.jpg)  
### 6.3 Tips on creating Holes, Fillets and other features  
Wherever possible, use the 'Hole' tool under the '3D Model' tab to create your hole cutouts. It will *greatly* simplify the documentation process when creating the 2D drawings by giving you a quick way of creating a 'Hole Table' which gives locations, sizes, depth (and more!) of all holes in the part. This only works with holes created by the 'Hole' tool. The same goes for other features like fillets, chamfers etc.  
![](https://raw.githubusercontent.com/RespiraWorks/inventor-config/main/wiki-screenshots/11.jpg)  
### 6.4 Materials and appearances  
Assign correct material properties in the Quick Access Toolbar to allow for renderings to be displayed faithfully.
### 6.5 Assembly part naming guidelines
Keep short and easily understandable names for nuts, washers, screws etc. that are part of the assemblies. Do not include too many technical specifications in the assembly model tree like `PHILLIPS BUTTON HEAD SCREW_M2 x 0.4 x 12mm LONG_AISI 18-8 SS v4.ipt`. Use just enough information to differentiate the part from similar ones that would be found in this project, not in the entire universe. For example, since all our screws are likely hex-drive, a simple name like `m2_12mm_button.ipt` would suffice. Also, please follow the file naming guidelines outlined in the [general documentation guidelines](Documentation-style-guide.md). Supply any further technical information in the iProperties metadata of the part file. Also be sure to update READMEs whenever you add/change parts.

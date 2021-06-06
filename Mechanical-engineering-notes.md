## What should a (sub-)assembly page contain?

Whenever you update a part or sub-assembly, you should also update the most proximate documentation. The original CAD file and all exported views, drawings and step files should be updated and linked from the nearest `README.md`. All content should be discoverable via links and not only by
crawling the repository directories.

A sub-assembly page should contain the following:
* the reasoning for the design - the fundamental reasons and motivations for why a design is the way it is
* summary of design history, of significant changes
* files or links to original CAD, derived step files and possibly 3d-printer files with scaffolding
* a bill of materials needed to produce the component, with links, prices and descriptions
* a list of specialized tools that may be needed in the production process
* fabrication process and common problems to watch out for
* any 3d printing advice, such as required tapping/chasing of threads
* tentative plans or implications for fabrication at scale
* link to characterization tests and data
* link to software that interfaces with component
* link to any validation tests that are available to evaluate individual assemblies
* notes on problems and/or planned improvements, links to tickets

Please become familiar with existing pages to pick up examples of what it should contain and how it should look.

Some of the above may not be done for each component. Please help us fill this information out.

## Custom parts and file exports

If a custom part is meant for manufacturing, it will have a number of exported files, such as drawings, step files for 3d printing, for laser cutting and possibly renderings and illustrations of final product. If a custom part has any of these "outputs" it is probably a good idea to put this part in its own directory. In case of tightly related components that form a self-contained sub-assembly, it might make sense to keep 2 or 3 parts together in the same folder.

* Keep custom-manufactured parts in separate folders
* Keep the file **names** the same, have them differ only by **extension** (type), except:
  * Have an appended `_rendering.jpg` for renderings
  * Have an appended `_printed.jpg` for photo of manufactured item
* Prefer `jpg` over `png`. Smaller files.
* Don't forget to resize the graphics according to recommendations in the [Documentation style guide](Documentation-style-guide).
* If you ever modify the CAD model, make sure to update all the "exports".
* Keep a `README.md` file in this directory (following the advice [above](#what-should-a-sub-assembly-page-contain), where you should update with:
  * Links to all CAD files and their "outputs", to make sure all content is easily discoverable
  * Any nuances in constraint/parameter manipulation for customizing the part

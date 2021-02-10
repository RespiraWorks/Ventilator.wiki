# File naming

Please follow these rules when naming files and directories:
* all lower case for file name and extension
* use underscore `_` instead of space as word separator
* exceptions for upper case are allowed, e.g. acronyms, manufacturer part codes
* `README.md` generally appears as such in github. This is ok. Also helps grab your attention.

These rules are in effect because we have people working on different platforms and operating systems. For example:
* Linux and macOS are case-sensitive, Windows is generally not
* spaces in file names are more of a hassle to deal with in command-line tools and in markdown/HTML, where it must be substituted with either `\ ` or `%20`. Not using it in the first place helps avoid this ugliness.

Following the above rules helps avoid frustrations for various users.

If you are using Windows, you might want to configure your file browser to explicitly show file extensions.

**BAD** examples
* Pneumatics Diagram.jpg
* CONTROLLER.CPP
* ImportedModel H5784X.ipt
* OxygenInput_BrassPipeFitting_Adapter.ipt

**GOOD** examples
* pneumatics_diagram.jpg
* PCB_integration.md
* oxygen_sensor_H578X2.ipt
* README.md

# Date format

Dates, wherever they appear, should follow the `YYYY-MM-DD` format, i.e.:

`2020-05-04` for May the 4th of 2020

Separation with period is also ok, but may be problematic in filenames for some operating systems. Prefer dashes.

# Currency

If prices are mentioned, the currency should be identified.

Do not assume dollars are always US. Say `US$`.

# Measurement units

Prefer metric over "imperial". When providing length of wiring or physical dimensions of custom objects, describe in `mm` or `cm`. The exception
is components that are nominally identified by their US standard designations, such as `1/4 NPT` for a tapered thread.

# Graphics sizing

When uploading a picture of any sort (photo, rendering, illustration), mind whether it will be embedded in a markdown page. If so, you should downsize it to something "reasonable" (more on this below). If you think users and contributors would benefit from a very high resolution image, upload two version of the picture, one for embedding in the page, and the other -- full sized -- can be linked to explicitly.

Pictures embedded in a markdown page should be resized according to their **VERTICAL** dimension, which should ideally be **800 pixels**. In particular, if you intend to put pictures into a table, you want them to be identical in their **VERTICAL** dimension for them to display correctly. With most monitors, you will not gain any benefit from resolutions that exceed 800 in the vertical when browsing something like github. Besides, after proper cropping, even that may not be achievable, in which case you may have to go for something like **600** or even **400** (I go for multiples of 200 for simplicity's sake). If you have to default to a lower pixel count, be mindful of other pictures in that same table row, which you must all resize to have identical vertical resolution.


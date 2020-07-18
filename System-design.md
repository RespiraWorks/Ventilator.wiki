# Maintaining and Updating Repository Documentation

## Overview 

[**Overview screencast**](https://www.dropbox.com/s/8l98n8822l3pidf/RespiraWorks-GitHub-Editing_SystemDesign_Content.mov?dl=0)

*(screencast - total time: 32:37)*

**NOTE:** Any portions of the video referring to Workast are out of date. We no longer use Workast.

**Screencast contents:**

* 0:00 - Repository architecture
* 12:11 - Editing files
* 20:35 - Committing changes, creating a branch, and issuing a pull request (PR) via the GitHub web interface

In order to edit documentation in GitHub, you'll need to use [Markdown](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet), a simple and easy-to-learn formatting language.

*Note: This screencast does not cover getting the repo running on your local machine. If you’d prefer to do that, talk to @gracecanfield and she can help. If you don't know what that means, you probably don't need to worry about it and can just edit files from GitHub's web interface.*


## Communication

Communication about updating the repository happens in the following RespiraWorks Slack channels:
* `#repo-documentation` - Used for all communication between humans about status, process, and updates to the repository documentation.
* `#repo-notifications` - This channel's sole purpose is for "bot" notifications about GitHub and Workast activity. (We separated this into its own channel to avoid unnecessary "noise" being added to the main repo channel listed above.)

## Tracking Documentation Updates Needed

We use GitHub issues to organize and delegate the updates that need to be made to the repository documentation.

* [**Documentation updates project board**](https://github.com/RespiraWorks/Ventilator/projects/3) 
* If you know of an update that should be made to the repo documentation, make it yourself if you can and submit a Pull Request (see below). If you are unable to make an update yourself, add the details so someone else can make the update [*here*](https://tinyurl.com/rw-doc-issue).

### Pull Requests

* For change-makers: If you are the author of a branch and a reviewer has made comments, don't resolve those comments yourself. Comment on comments to note that you've made updates accordingly and then let the reviewer resolve comments as they're confirming the updates.
* For reviewers: If you notice nitpicky fixes, just edit the files yourself rather than asking the change-maker to make a bunch of fixes. This will save time.

### Using Markdown

We use a simple formatting language called Markdown to efficiently edit and format documentation files.

**Learning Markdown:**
* [Markdown cheat sheet 1](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)
* [Markdown cheat sheet 2](https://www.markdownguide.org/cheat-sheet/)

**Linking to other files in GitHub:**
* Any time we have a link to a file or directory in GitHub, we should use [relative links](https://www.webstix.com/knowledgebase/general/relative-links-vs-absolute-links/). 
* If the file or directory you're linking to lives in the same directory as the file you're currently editing, you can strip out everything except for the directory or file name. 
  * Example: If we were editing a document inside the `ventilator-design` directory in the repository and wanted to add a link to a file in that same directory, we would do `[read more here](conop.md)` instead of `[read more here](https://github.com/RespiraWorks/SystemDesign/blob/master/ventilator-design/conop.md` .
* If you need to link to a file or directory in a different parent directory than the one you're currently in, you can use `..` to tell GitHub to "go up one directory" and then use a relative path to the directory or file you're trying to link to. 
  * Example: If you were editing a document inside of the `ventilator-design` folder and wanted to add a link to a directory that lives in a different parent directory, we'd do `see [here](../research-development/project-pinch-valve) instead of `see [here](https://github.com/RespiraWorks/SystemDesign/tree/master/research-development/project-pinch-valve)`. This tells GitHub, "go up one level to the root directory, then go to to the research-development folder and link to the project-pinch-valve folder."
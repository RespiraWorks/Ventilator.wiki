# Maintaining and Updating the Repository

## Overview 

[**Overview screencast**](https://www.dropbox.com/s/8l98n8822l3pidf/RespiraWorks-GitHub-Editing_SystemDesign_Content.mov?dl=0)

*(screencast - total time: 32:37)*

**Screencast contents:**

* 0:00 - Repository architecture
* 12:11 - Editing files
* 20:35 - Committing changes, creating a branch, and issuing a pull request (PR) via the GitHub web interface

In order to edit documentation in GitHub, you'll need to use [Markdown](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet), a simple and easy-to-learn formatting language.

*Note: This screencast does not cover getting the repo running on your local machine. If you’d prefer to do that, talk to @gracecanfield and she can help. If you don't know what that means, you probably don't need to worry about it and can just edit files from GitHub's web interface.*

## Tracking Documentation Updates Needed

We use Workast, a task-tracking tool, to organize and delegate the updates that need to be made to the repository documentation.

[**Workast board**](https://respiraworks.workast.io/list/5ec1ec3d3425e910786b4ab2?board) 

### Guidelines for Using Workast


* Task cards are assigned to no one by default. **Assign yourself to a card when you start working on it so others know not to work on it, and move it into the `In Progress` column.**
* Focus on tasks in the `#ToDo: Short-term` list first. Within that, prioritize tasks with the "High Priority" tag (red bar on the task card) first. These are likely tasks that are blocking others' work. 
* If there are no tasks in the `#ToDo: Short-term` list, work on tasks in the `#ToDo: Long-term` list.
* After you finish working on a task, submit a PR (be sure to assign a reviewer—Grace or Martin—or no one will be notified!), and link to the Workast task from the description of your PR. *(More details on how to edit and submit PRs are found in the overview screencast linked above.)*
* Move the task in Workast to the `In Review` column. Link to your GitHub PR as a comment on the Workast task.
* Only mark a task completed after you receive approval on a PR and your change has been merged to master.


### Guidelines for Pull Requests

* For change-makers: If you are the author of a branch and a reviewer has made comments, don't resolve those comments yourself. Comment on comments to note that you've made updates accordingly and then let the reviewer resolve comments as they're confirming the updates.
* For reviewers: If you notice nitpicky fixes, just edit the files yourself rather than asking the change-maker to make a bunch of fixes. This will save time.
## Overview 

[**Overview screencast**](https://www.dropbox.com/s/8l98n8822l3pidf/RespiraWorks-GitHub-Editing_SystemDesign_Content.mov?dl=0)

*(screencast - total time: 32:37)*

**NOTE:** Any portions of the video referring to Workast are out of date. We no longer use Workast.

**Screencast contents:**

* 0:00 - Repository architecture
* 12:11 - Editing files
* 20:35 - Committing changes, creating a branch, and issuing a pull request (PR) via the GitHub web interface

In order to edit documentation in GitHub, you'll need to use [Markdown](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet),
a simple and easy-to-learn formatting language.

*Note: This screencast does not cover getting the repo running on your local machine. If you’d prefer to do that,
talk to @gracecanfield and she can help. If you don't know what that means, you probably don't need to worry about it
and can just edit files from GitHub's web interface.*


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

## ssh credentials fatigue in Windows

If you are authenticating using ssh in Windows, you may find that git bash asks for your password multiple times every time you pick your nose. This is understandably annoying. If your ssh credentials do not unlock nuclear launch codes and/or you are otherwise not overly paranoid, you can make it so that you only authenticate once every time you open the git bash terminal. The solution is a script you can add to your `.bashrc` file, about two posts down in this forum thread:

https://superuser.com/questions/1010542/how-to-make-git-not-prompt-for-passphrase-for-ssh-key-on-windows

## Changing editor in git bash for Windows

If you are using git in windows, eventually you might need to do an interactive rebase. This might throw you into `vim` text editor, which is an acquired taste to say the least... You can change the default editor that git will call using this command:

```
git config --global core.editor "'C:/Program Files/Notepad++/notepad++.exe' -multiInst -notabbar -nosession -noPlugin"
```

where you can substitute the notepad++ executable with a path to whatever your editor of choice may be. Though Notepad++ is certainly not a bad choice.

## Rebasing a branch

If you're new to git, the concept of rebasing your branch may be foreign to you.  Rebasing basically means pulling your
branch forward in time so it looks like a branch off the current master.  Doing this makes the git history much neater
and makes it easier to tell where a problem occurred later.

Say you've got a git branch that you're working on which fixes some issue.  Before that branch can get merged into the
master some time will pass.  Design reviews have to occur, changes made based on that feedback, etc.  During that time
other changes will have been made to the master, so you want to rebase before the final commit.

Before you do your rebase you'll want to perform a fetch.  `git fetch origin`.  Fetch gets the latest content from
origin and updates the origin/foo pointers ("branches").  Without that, the next command will rebase to whatever was the
last-known state of origin, which might be old.

Once that's done you can rebase using `git rebase origin/master`.  This command will make sure that you're rebasing
against an up-to-date version of the master branch.

There may be conflicts caused by this, so you may have to go through a few cycles of fixing conflicts and then
continuing the merge.  Check the git documentation for all the details, but you basically edit the file that's got the
conflicts and correct them, `git add` the updated file, then continue the rebase using
```git rebase --continue```

Once the rebase is done you'll want to make sure you code still builds and fix any problems caused by the rebase.
Then, force push your new branch:
```git push -f```

Note that if you forget the ```-f``` modifier, git will suggest that you pull first.  Don't do it.  (See also, below: don't do it):

After the rebase if you check the `git status` git may helpfully suggest that you pull in the latest changes from your
branch.  For example:
```
--->git status   
On branch issue_215_stm32hal   
Your branch and 'origin/issue_215_stm32hal' have diverged,   
and have 91 and 16 different commits each, respectively.  
  (use "git pull" to merge the remote branch into yours)   
nothing to commit, working tree clean
```

You may be tempted to `git pull` like the comment suggests.

**Don't do it, it's a trap!**

Git is helpfully suggesting how you can merge back into the branch that you're working on, but you don't want to do
that.  Think of your remote branch as a write only backup of your work.  You don't want to pull changes from it, you
want to push your new rebased version onto it.  That's why you want to `git push -f`.  You need to force the push
(hence the -f) because you're overwriting the previous remote version.


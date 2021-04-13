# Overview

In order to contribute to the technical side of this project, you will need to track and save all progress using git. This page explains how to set up and configure git on your machine.

Important concepts to differentiate:
* `git` is a version control system. It is a protocol and set of software tools for tracking and merging changes among many collaborators. It is a general tool used by many projects.
* `git repository` is a specific project, containing multiple files/folders/directories of tracked content, different versions thereof. The repository can be hosted on a server and all contributors can have copies ("clones") of it on their individual machines. `RespiraWorks/Ventilator` is a repository. In short parlance a repository is often referred to as "repo".
* `GitHub` is a web service that hosts many repositories. It happens to be free, and it provides a number of services on top of acting as a server for our repository - it provides a system of tickets/issues to track our tasks and it displays the contents of our repository in a fairly reader-friendly way in your web browser. It also hosts this wiki you are reading. These are all functionalities on top of an separate from `git` as the version control system.

## Installing git locally

In order to work with the repository, you will need to install the `git` tool on your machine. How you do this will depend on the type of operating system you are using.

| Operating system | Installation method            |
|------------------|--------------------------------|
| Linux            | `sudo apt install git git-lfs` |
| macOS            | `brew install git git-lfs`     |
| Windows          | [Git for Windows](https://gitforwindows.org/) |

### Default editor in Windows

Git for Windows will by default use `vim` as default text editor. If you ever do a rebase or end up having to resolve merge conflicts, it will make you
use it. A lot of human beings don't feel that `vim` is made for them. Unless you already know what `vim` is, it is highly advised you change your default editor to something like [Notepad++](https://notepad-plus-plus.org/downloads/).

Git `git bash` terminal, run the following command:

```
git config --global core.editor "'C:/Program Files/Notepad++/notepad++.exe' -multiInst -notabbar -nosession -noPlugin"
```

where you can substitute the notepad++ executable with a path to whatever your editor of choice may be.

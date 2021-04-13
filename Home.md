Thank you for taking an interest in contributing to our project.

**Please read this whole page before you begin working on something.**

**Please read at least halfway down before even cloning the repository!**

We realize this is a lot of material. Follow the relevant links, but make time to come back and read more when possible.

# Join our team

Firstly, you should join us on our [Slack](https://slack.com/) channels, where we conduct most of our day-to-day
communication. Please mail us at  [join-us@respira.works](mailto:join-us@respira.works?subject=[GitHub]%20Join%20request)
to receive an invitation.

Please:
* include your github username so we can add you to our organization
* tell us something about your background and area of interest so we can ping the right people to get you up to speed

Furthermore:
* subscribe to our [google calendar](https://calendar.google.com/calendar/b/6?cid=cGFuZGVtaWN2ZW50aWxhdG9yLmNvbV80c201MWM5MmYzajYwY3I1ZThiMXQ0OWthNEBncm91cC5jYWxlbmRhci5nb29nbGUuY29t) to see regular meeting times
* bookmark our [google drive](http://bit.ly/39U2toy) - files can be viewed by all with a link, but edited only by members of organization

For more details you can review our general [onboarding guide](https://www.notion.so/RespiraWorks-Pandemic-Ventilator-4f79e20b0f0a49d09ed76c335937c753).

Once you receive an invitation to our Google Suite, please accept it and reconfigure your email address as described [here](https://docs.google.com/document/d/1z49daVwK5BODKR17yKRd85mAhRE2YoR_AhgDTajkC7Q/edit).

# Transparency and action

* Bias towards action. If you think something can be improved, do not ask for permission. Just do it! We can discuss
  any objections at a later meeting. Git keeps a history of everything, so it is literally impossible to make an irreversible mistake.
* If you think we are doing something wrong, don't be afraid to say it!
* If you think you are sitting around with nothing to do and your talent is going to waste, say something. Or just take charge :)
* Communicate ideas, obejctions and observations publicly -- whether in a slack channel (rather than private message), or in github [tickets](https://github.com/RespiraWorks/Ventilator/issues). This is so that ideas can easily be found by other contributors in the future.
* Stay hydrated and try to have fun!

# Purpose of this wiki

The purpose of this wiki is to define the best practices for collaborating on the repository.

The wiki should contain no technical content, such as requirements, design or engineering decisions,
because we want to explicitly track all of this with full version control in the main repository.

Otherwise, please feel free to add any helpful information to this guide. Changes to this page do not require review and approval.

# Purpose of repository

The repository tracks the entirety of the ventilator design - hardware, software, requirements, testing. The goal is to make it possible for someone to build the ventilator based on the information provided in the repository. Until the design is "complete", the repository must represent whatever is the latest state of our prototype design.

Somewhat uniquely, we track a lot of non-software content in the repository, including a lot of "readme's" and other documents that might seem to be better candidates for the wiki. However, tracking this documentation in the repository is better because it ensures:
* superior version control
* strict procedures for peer review
* automated scripts that periodically check the validity of all links

There is no expectation that the information in this repository reflect a final unalterable design. If there is anything
potentially helpful to building or testing a prototype or any of its components, please add this information to the
repository (how to do this is explained below).

The goal is maximum visibility and and discoverability by all possible collaborators, including ones from
**outside of our team**. If you add any content, link it from somewhere obvious. If there is not one obvious
place to link from, link from all potentially related pages. Cross-link as much as needed.

# Git and markdown

If you do not have experience in open source software projects, you may not be familiar with git and markdown.

Git is a system for versioning code and documentation, and is particularly powerful for collaborating on complex 
technical projects in distributed teams.

Markdown is a simple HTML-like language for drafting documentation, such as this page.

If any of this is new to you, please start with our [git basics guide](Git-Basics).

# Cloning (with Large File Storage)

Before you clone the repository to your local machine, you **must** install `git-lfs`. We have many large binary files related to CAD and PCB design which are tracked using the Git Large File Storage extension (henceforth **LFS**). If you do not have LFS installed, those files will not be cloned to your local file system correctly. You will also be unable to commit similar files correctly.

You can install `git-lfs` with either `apt` or `brew` depending on your system.

After this, you can clone the repository as usual and the LFS-tracked files will be downloaded correctly

```
git clone git@github.com:RespiraWorks/Ventilator.git
```

For special cases when you do want to clone only the (mostly) text-based parts of the repository, ignoring the LFS content, this can still be done using

```
GIT_LFS_SKIP_SMUDGE=1 git clone git@github.com:RespiraWorks/Ventilator.git
```

## Already cloned?

If you are new to the project **and** you jumped the gun and cloned the repo without LFS, you can still correct this. Install `git-lfs` as above and now in your repo directory run the following to bring in the missing files:

```
git lfs pull
```

## LFS migration fallout

If you are already a contributor, our recent migration to LFS may have invalidated your local copy. Should you discover yourself unable to pull master, try

```
 git reset --hard origin
```

For more details on the LFS migration, check out [issue #863](https://github.com/RespiraWorks/Ventilator/issues/863).

## Adding new binary files

If you are adding any binary (non-text) files to the repository you **must** use LFS. File types that are by default added to LFS are listed in `.gitattributes`. Check that all your binary files are covered by this. If you are introducing a new file type that is not already covered, you should first add this filter by running something like:

```
git lfs track "*.psd"
```

# Precommit hooks

If you intend to check out and edit the repository locally, you should install 
[pre-commit](http://pre-commit.com) and activate it for this
repository.  We use pre-commit to autoformat code and documentation pages. 

## Windows only

If you are using Windows, there is some extra work.

You should check that both `python` and `pip` run in `git bash`. If not, make sure you have a recent version of python and pip installed and your `path` variable points to your python and python script directories. 

1. _How to check if pip is installed?_\
   Type in the following command at the command prompt:\
   `pip help`\
   If `pip responds, then `pip` is installed. Otherwise, there will be an error saying the program could not be found.\
   `pip` is automatically installed with Python 2.7.9+ and Python 3.4+.
2. _How to check if Python is installed?_\
   Type in the following command at the command prompt:\
   `python`\
   If this command is not unrecognized, you need to install Python before you can install `pip`.\
   If the command is recognized, Python responds with its version and a list of commands.

If they are not installed, you can visit [python.org](https://www.python.org) to get the latest version of Python`, which will also install pip. Installing Python from the Windows app store may cause some issues with the 'Path' variable later. So, it is recommended that you install it from the website itself. Once you have downloaded the installer from the website, run it. In the first prompt, please check the box next to the 'Add Python _version_number_ to PATH'.\
If you have installed Python already beforehand, or if you forgot to check that box, you may have to add the path to the folders containing the .exe files for both Python and pip in the 'Path' system variable. To do this:
1. Search 'system env' in your Start Menu.
2. Click 'Environment Variables'
3. Edit the 'Path' variable
4. Add 2 new paths which might look something like this, depending on where you installed the programs
   'C:\Users\username\AppData\Local\Programs\Python\Python39'\
   'C:\Users\username\AppData\Local\Programs\Python\Python39\Scripts'\
   These MUST contain the .exe files of `python` and `pip` respectively.
5. Open Command Prompt again and type 
   'python'
   And you should get the interactive prompt with >>> showing that python is running.

There are some notes on this [here](https://pip.pypa.io/en/stable/installing/#do-i-need-to-install-pip), [here](https://stackoverflow.com/questions/13596505/python-not-working-in-command-prompt) and [here](https://stackoverflow.com/questions/32597209/python-not-working-in-the-command-line-of-git-bash).

You will also likely have to install Visual Studio, in particular, the "Desktop development with C++" package, otherwise the steps below may fail. You can download it [here](https://code.visualstudio.com/download). You are now ready to install the pre-commit.

## Installing pre-commit

On Debian/Ubuntu or Windows:

```
(sudo) pip install pre-commit
``` 

or (macOS):

```
brew install pre-commit
```

Then activate pre-commit in this repository, by running the following in the repository path:

```
pre-commit install
```

Now, every time you commit, this utility will check your changed files for formatting issues. If it reports any problems, it will also fix those files. So all you have to do is add and commit again.

Consequently, if you need to trigger pre-commit to check specific files, just edit those files by adding some whitespace, and make a commit.

If at any point you want to run pre-commit over all the changes in your branch (e.g. to reformat things), try

```
pre-commit run --from-ref $(git merge-base origin/master HEAD) --to-ref HEAD
```

If you fail to do this, automatic checks will fail and **you will not be allowed to merge your changes**.

# Code Review

We are creating a life-critical medical device. Rigorous code review is essential for quality assurance. Each pull
request (henceforth: **PR**) must be reviewed by at least one other person. When you create a PR, it is
posted automatically to `#repo-notifications` channel. To find a reviewer, either see who authored or reviewed recent
changes to this file, or ask around on Slack.

If a reviewer makes a comment or request for changes, do not close this comment yourself. It is for your reviewer to
decide that they are satisfied with your changes and/or explanation of that particular issue.

You can merge only if all CI checks have passed, and after all reviewers have either approved the full contents of
the PR or indicated that you don't need to wait for their approval.

After "approval with comments", it's fine to address the comments and merge the PR if the changes are trivial.
Beware: some changes are less trivial than they seem, we've had bugs introduced post-approval. When in doubt, ask for
another review round.

While documentation is not as fragile as software, it is also harder to error-check in automated ways. Therefore, we
require peer review for all changes, not just for code.

For more on how PR's work in github, read [this](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/about-pull-requests).

# Continuous integration

We run continuous integration services for this repository. This includes:
* proken link checks for all markdown pages
* builds and unit tests of controller and GUI code
* publishing of test coverage reports at [codecov.io](https://codecov.io/gh/RespiraWorks/Ventilator).
* Integration tests with hardware -- **coming soon**

Currently, CI jobs are run in [circle.ci](https://app.circleci.com/pipelines/github/RespiraWorks/Ventilator).
Please make sure you can log in and view the test logs. You can authenticate in CircleCi using your github credentials.

When any checks fail for your PR's, there will be direct links to the failing CI jobs from the PR panel.

Occasionally, the `dead-link-test` will fail for completely valid links in the documentation. This is because some websites
quite understandably block crawler bots like our link checker. In such cases, you will need to whitelist that link's domain
by modifying the CI script at
[.circleci/config.yml](https://github.com/RespiraWorks/Ventilator/blob/master/.circleci/config.yml#L38).

# Workflow

We follow trunk workflow. You cannot commit to master. Focus on one feature and keep your branch short.
1. branch out from master
2. implement one thing
3. if needed, periodically sync your branch with master using **rebase** onto master (**do not merge** - this produces very tangled Git history). See [Git basics](Git-Basics) about rebasing.
4. make pull request
5. once your code is approved, merge (using the Github Merge button with creation of a merge commit). Ideally, rebase one last time before merging to produce a [bow-shaped branch](https://pdh11.blogspot.com/2013/06/bow-shaped-branches-git-workflow.html).

...rinse and repeat.

We have Github events (PRs open/close, issues) connected to `#repo-notifications` on Slack.

# Squash before merge

Before merging your branch, it is advisable that you squash your commits into one, as described
[here](http://gitready.com/advanced/2009/02/10/squashing-commits-with-rebase.html).

You can do so after peer review.

# Using GitHub Issues

Please use the provided templates and fill out your tickets thoughtfully. The main goal is to provide enough information
for a complete stranger to be able to begin work on an issue without much personal consultation with other team members.
This is especially important in a distributed, volunteer project such as ours.

* **Documentation & decision-making:** We use GitHub Issues and comments within specific issues to track specifications and decisions related to functionality. If a decision related to a specific piece of functionality is originally decided in Slack or in a meeting, please document that outcome in the related issue for permanence and discoverability. Once a technical decision is finalized, the outcome should be committed as changes to the repository itself - either as code in case of software, or as mechanical design specification documents. Only then is an issue considered closed.
* **[Milestones](https://github.com/RespiraWorks/Ventilator/milestones):** We use milestones to organize and easily filter high-level categories of work by area of functionality (equivalent to epics, for those familiar). We try to keep separate milestones for each team. Milestones help us prioritize features for the upcoming prototype version. Here is our tentative [versioning schema](https://github.com/RespiraWorks/Ventilator/wiki/Versioning-schema).
* **[Labels](https://github.com/RespiraWorks/Ventilator/labels):** We use labels to categorize tasks thematically but not chronologically. Green labels identify which team the issue belongs to. **Needs help** indicates good first issues for newcomers to pick up. **Needs detail** indicates inadequate definition of the problem. As a newcomer with unique experience and specialization, you may also be able to fill out some of those missing details.

Issues are also prioritized using Project boards, of which we currently have 4:
* [General documentation (non-engineering)](https://github.com/RespiraWorks/Ventilator/projects/3)
* [Mechanical, pneumatics and manufacturing](https://github.com/RespiraWorks/Ventilator/projects/6)
* [Electrical and circuit design](https://github.com/RespiraWorks/Ventilator/projects/7)
* [Software](https://github.com/RespiraWorks/Ventilator/projects/5)

If you see duplicated issues, obsolete issues, or issue dependencies or any other problems, please update them
accordingly. Inform the team but do not hesitate to act. For more details see the
[project management guidelines](https://github.com/RespiraWorks/Ventilator/wiki/Project-management)

## Starting work on an issue

Issues marked with the yellow
[**Needs help**](https://github.com/RespiraWorks/Ventilator/issues?q=is%3Aopen+is%3Aissue+label%3A%22Needs+help%22) 
label are good first issues that you can jump in on as a newcomer.

Please assign yourself to an issue when you begin actual work on it. If you do not have time to work on it, do not assign yourself
so that others know it is free for the taking.

# Branch naming

It is advisable that you name your branch after the issue that it addresses, for example, it could be named:

```issue_123_implement_motor_interface```

This helps other team members understand the context for what you are working on without necessarily getting in touch with you.

You may also start working on things that are not defined in tickets, in which case keep your branch short but descriptive.
However, carefully consider if it is not best to first define your problem in a ticket and document how it relates to
existing issues, requirements or risks. It may be good to inform other team members of the implications of the problem
you have spontaneously discovered.

# Software documentation

Documentation on how to build and test the code is in the same directories as the code. Try to keep documentation close to
the code that it explains. If you make changes that affect assumptions about hardware or build toolchain, make sure the
relevant documentation is updated.

If you are implementing anything related to specific hardware, reference relevant datasheets or specification documents.
Do so gratuitously, especially if there are firmware constants or other "magic numbers". 

# Code style

Agreements on [Code Style are captured on this page](Code-style).

# Additional reading

* [Ventilator Glossary](Ventilator-Glossary) - a page on this wiki with a few of the most relevant terms for our project.
* [A brief for engineers, by a doctor, on hacking a ventilator for surge capacity in Covid19 patients.](https://docs.google.com/document/d/1sdrKYQ0mDOu4bJum6Fx6piRutIJovo7UqFKYHHxUD5A/edit#)
* Real Engineering - [A Guide To Designing Low-Cost Ventilators for COVID-19](https://www.youtube.com/watch?v=7vLPefHYWpY) (video)
* [Medical Ventilator System Basics](https://drive.google.com/uc?authuser=0&id=1ap5JnLrzNSyItdA-Lvj2OC2xq64Khzi3&export=download) - a detailed textbook about ventilators in general.
* [PB560 Ventilator User Manual](https://drive.google.com/file/d/1c22DZlXi3O16iRzCT10kCr0aw5KxQ7kP/view) - user manual for a particular ventilator.

# Workflow

We follow trunk workflow. You cannot commit to master. Focus on one feature and keep your branch short.
1. branch out from master
2. implement one thing
3. if needed, periodically sync your branch with master using **rebase** onto master (**do not merge** - this produces very tangled Git history).  See below for some additional details on rebasing.
4. make pull request
5. once your code is approved, merge (using the Github Merge button with creation of a merge commit). Ideally, rebase one last time before merging to produce a [bow-shaped branch](https://pdh11.blogspot.com/2013/06/bow-shaped-branches-git-workflow.html).

...rinse and repeat.

# Code Review

Each PR must be reviewed by at least one other person. When you create a PR, it is posted automatically to `software-notifications` channel. To find a reviewer, either see who authored or reviewed recent changes to this file, or ask on `#software`.

You can merge only if all precommit workflows pass, and after all reviewers have either approved the full contents of the PR or indicated that you don't need to wait for their approval.

After "approval with comments", it's fine to address the comments and merge the PR if the changes are trivial. Beware: some changes are less trivial than they seem, we've had bugs introduced post-approval. When in doubt, ask for another review round.

# Using GitHub Issues

Please use the provided templates and fill out your tickets thoughtfully. The main goal is to provide enough information
for a complete stranger to be able to begin work on an issue without much personal consultation with other team members.
This is especially important in a distributed, volunteer project such as ours.

* **[Milestones](https://github.com/RespiraWorks/Ventilator/milestones):** We’re using milestones to organize and easily filter high-level categories of work by area of functionality (equivalent to epics, for those familiar). We try to keep separate milestones for each team. Currently, we are working towards:
  * [Beta common](https://github.com/RespiraWorks/Ventilator/milestone/7)
  * [Beta controller](https://github.com/RespiraWorks/Ventilator/milestone/5)
  * [Beta GUI](https://github.com/RespiraWorks/Ventilator/milestone/2)
* **[Labels](https://github.com/RespiraWorks/Ventilator/labels):** We’re using labels to categorize priority, role the task is related to, or other useful tags. Green labels identify which team the issue belongs to. 
* **Documentation & decision-making:** We use GitHub Issues and comments within specific issues to track specifications and decisions related to functionality. If a decision related to a specific piece of functionality is originally decided in Slack or in a meeting, please document that outcome in the related issue for posterity.

# Branch naming

It is advisable that you name your branch after the issue that it addresses, for example, it could be named:

```issue_123_implement_motor_interface```

You may also start working on things that are not defined in tickets, in which case keep your branch short but descriptive.
However, carefully consider if it is not best to first define your problem in a ticket and document how it relates to
existing issues, requirements or risks. It may be good to inform other team members of the implications of the problem\
you have discovered in a more formal way.

# Hints on rebasing a branch
If you're new to git, the concept of rebasing your branch may be foreign to you.  Rebasing basically means pulling your branch forward in time so it looks like a branch off the current master.  Doing this makes the git history much neater and makes it easier to tell where a problem occurred later.

Say you've got a git branch that you're working on which fixes some issue.  Before that branch can get merged into the master some time will pass.  Design reviews have to occur, changes made based on that feedback, etc.  During that time other changes will have been made to the master, so you want to rebase before the final commit.

Before you do your rebase you'll want to perform a fetch.  `git fetch origin`.  Fetch gets the latest content from origin and updates the origin/foo pointers ("branches").  Without that, the next command will rebase to whatever was the last-known state of origin, which might be old.

Once that's done you can rebase using `git rebase origin/master`.  This command will make sure that you're rebasing against an up to date version of the master branch.

There may be conflicts caused by this, so you may have to go through a few cycles of fixing conflicts and then continuing the merge.  Check the git documentation for all the details, but you basically edit the file that's got the conflicts and correct them, `git add` the updated file, then continue the rebase using
`git rebase --continue`

Once the rebase is done you'll want to make sure you code still builds and fix any problems caused by the rebase.  Then, force push your new branch:
`git push -f`

After the rebase if you check the `git status` git may helpfully suggest that you pull in the latest changes from your branch.  For example:
`--->git status`   
`On branch issue_215_stm32hal`   
`Your branch and 'origin/issue_215_stm32hal' have diverged,`   
`and have 91 and 16 different commits each, respectively.`   
`  (use "git pull" to merge the remote branch into yours)`   
`nothing to commit, working tree clean`  

You may be tempted to `git pull` like the comment suggests.  **Don't do it, it's a trap!**  Git is helpfully suggesting how you can merge back into the branch that you're working on, but you don't want to do that.  Think of your remote branch as a write only backup of your work.  You don't want to pull changes from it, you want to push your new rebased version onto it.  That's why you want to `git push -f`.  You need to force the push (hence the -f) because you're overwriting the previous remote version.


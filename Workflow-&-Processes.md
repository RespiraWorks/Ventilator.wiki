# Workflow

We follow trunk workflow. You cannot commit to master. Focus on one feature and keep your branch short.
1. branch out from master
2. implement one thing
3. if needed, periodically sync your branch with master using **rebase** onto master (**do not merge** - this produces very tangled Git history).
4. make pull request
5. once your code is approved, merge (using the Github Merge button with creation of a merge commit). Ideally, rebase one last time before merging to produce a [bow-shaped branch](https://pdh11.blogspot.com/2013/06/bow-shaped-branches-git-workflow.html).

...rinse and repeat.

# Code Review

Each PR must be reviewed by at least one other person. We determine code review responsibilities by code owners per file. (For example, reviews for controller stuff must be reviewed by someone who is a designated owner of those files.)

# Using the GitHub Project Board

* **[Project board](https://github.com/orgs/RespiraWorks/projects/1):** We use GitHub projects to manage status of Issues. If you don't know what to work on, pick on something from the **Up next** column. Particularly if it has an **URGENT** label, check in with lead and other team members if they need help. label Once you begin work on the issue, please move it to **In progress**.

# Using GitHub Issues

* **[Milestones](https://github.com/RespiraWorks/VentilatorSoftware/milestones):** We’re using milestones to organize and easily filter high-level categories of work by area of functionality (equivalent to epics, for those familiar). We try to keep separate milestones for each team. Currently, we are working towards:
  * [Alpha common](https://github.com/RespiraWorks/VentilatorSoftware/milestone/6)
  * [Alpha controller](https://github.com/RespiraWorks/VentilatorSoftware/milestone/4)
  * [Alpha GUI](https://github.com/RespiraWorks/VentilatorSoftware/milestone/1)
* **[Labels](https://github.com/RespiraWorks/VentilatorSoftware/labels):** We’re using labels to categorize priority, role the task is related to, or other useful tags. Green labels identify which team the issue belongs to. 
* **Documentation & decision-making:** We use GitHub Issues and comments within specific issues to track specifications and decisions related to functionality. If a decision related to a specific piece of functionality is originally decided in Slack or in a meeting, please document that outcome in the related issue for posterity.
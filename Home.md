# RespiraWorks Ventilator repository

This is the contribution guide for collaborators working with our repository.

## Purpose of the wiki

The purpose of the wiki is to define the best practices for collaborating on the repository.
There should be little to no technical content defining the actual requirements, design and engineering decisions in
the wiki, because we want to explicitly track all of this with full version control and transparency.

## The basics

If you are contributing to hardware design or regulatory documentation or basically anything that is not software,
you may want to read a guide on how to format pages using [Markdown](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet).

You should also learn the [basics of how git works](Git-Basics.md) for version control.

## Precommit hooks

If you intend to check out and edit the repository locally, you should install 
[pre-commit](http://pre-commit.com) and activate it for this
repository.  We use pre-commit to autoformat code and for other things. 

```
# Install pre-commit
$ brew install pre-commit
# OR
$ apt-get install pre-commit

# Then activate pre-commit in this repository.
$ pre-commit install
```

If at any point you want to run pre-commit over all the changes in your branch (e.g. to reformat things), try

```
$ pre-commit run --from-ref $(git merge-base origin/master HEAD) --to-ref HEAD
```


## Software

* [Overview](Software-Overview)

### Dev workflow

* [Workflow & Processes](Workflow-&-Processes)
* [Code Style](Code-style)

## Bonus

**TODO:** This might have to go elsewhere.
* [Ventilator Glossary](Ventilator-Glossary)

When beginning work on a feature:

* make sure there is an associated ticket. If there is none, create one, self-assign and only then start a branch. Please read [guide](https://github.com/RespiraWorks/VentilatorSoftware/wiki/Creating-&-managing-issues) on how we use tickets.
* make sure issue number is in the branch name, for example **issue_42_universal_semantics**. You may also put your user name into the branch name, but that is optional.
* Once you begin work on a ticket, please move it to the **in progress** column on the [project board](https://github.com/orgs/RespiraWorks/projects/1).
* whenever you commit, please add something like "; updates #42" to the end of your commit message. If you have your issue number in your branch name, you can automate this with a bash script, like this one that I use:

```
#!/bin/bash

BRANCH="$(git symbolic-ref --short HEAD)"
NUMBER=$(echo "$BRANCH" | tr -dc '0-9')

if [[ $BRANCH == *"issue"* ]] && [ -n "${NUMBER}" ]; then
  message="$@"
  git commit -m "\"${message}; updates #$NUMBER\""
else
  echo "not an issue branch!"
fi
```

# Pull Requests

## Merging vs. Rebasing

Quoted from this [this article](https://www.atlassian.com/git/tutorials/merging-vs-rebasing/workflow-walkthrough):


> If you use pull requests as part of your code review process, you need to avoid using git rebase after creating the pull request. As soon as you make the pull request, other developers will be looking at your commits, which means that it’s a public branch. Re-writing its history will make it impossible for Git and your teammates to track any follow-up commits added to the feature.

> Any changes from other developers need to be incorporated with `git merge` instead of `git rebase`.



The concepts and workflow walkthrough is available in [the full version of the article](https://www.atlassian.com/git/tutorials/merging-vs-rebasing/conceptual-overview).

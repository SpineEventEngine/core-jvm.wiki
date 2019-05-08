**Table of contents**

* [Branching](#branching)
* [Versioning](#versioning)
* [Publishing](#publishing)
* [Pull Requests](#pull-requests)


### Branching

Here are our branching requirements: 
* `master` is always a production-ready branch;
* every change to the codebase is made through a separate feature branch.

Generally each feature branch should be based on `master` to make the merge commits clear. Creation of the feature branch on top of another feature branch should be avoided.

### Versioning

Typically the framework is released every minor version. E.g. `0.6.0` is a release version.
The second-minor version is considered a snapshot. E.g. `0.6.1-SNAPSHOT` is not a release but an ongoing development version.

Each feature or a significant issue fix **must** lead to the second-minor version bump.

The release itself along with the release notes is composed by the project lead and is previously discussed with the core team members.

### Publishing

The CI server is configured to publish the new artifacts from the `master` branch automatically after each commit. The current framework version set in the `build.gradle` is used for the publishing.

The artifacts built basing on the feature branches **must not** be published.


### Pull Requests

**Workflow**

1. Once the change is assumed ready-to-merge, a pull request from the feature branch to `master` is created.
2. One of the team members is set to be a **reviewer**; the author of the pull request is set to the **assignee**.
3. There can be several reviewers for a particular pull request. However, the assignee remains responsible for the changes made.
4. During the review process there may be several iterations of the author's changes and the reviewer's comments. A `@<username> PTAL.` abbreviation **must** be used to notify another person about the changes or comments made. It makes it easier to trace the GitHub conversations requiring reviewer's attention.
6. As soon as the changes are reviewed and pass the automated checks, the assignee becomes responsible for merging the changes and deleting the feature branch. No stale or outdated branches should remain. 

**Providing Description for a Pull Request**

Each pull request **must** have a descent description: 

* the context of the change - circumstances which triggered the change;
* the issue to fix or the feature to implement - a description of what it is;
* the expected behavior after the change and optionally, some code snippets;
* (optional) dependency updates, increased versions of the framework, etc.

### Note
The description is later used to compose the product Release Notes. This is why it is important to keep it detailed.

**Work-in-progress for Pull Requests**

In some cases, the PR is used to present an incomplete piece of code and discuss it with the team members. GitHub code review tool is then used as a flexible communication tool, allowing to keep the comments right next to the codebase. 

The `WIP` label should be applied to the pull requests like this.

If you are on early stages of the feature and it’s really far from being ready for review, you may use [draft pull requests](https://github.blog/2019-02-14-introducing-draft-pull-requests/).
Welcome to the autometrics wiki!

here is the info that Cove has developed to describe GitHub:

# Git Repository Branching Conventions

## Introduction

This document describes the repository branching convention used for managing project source files throughout the product development lifecycle.  

### Git & Github

`git` is a tool commonly used for version control of software and hardware source files throughout the product lifecycle. 

* https://en.wikipedia.org/wiki/Git
* https://git-scm.com/

Although git is a decentralized version control system, meaning it does not rely on a main/centralized server, we use private [Github](https://www.github.com)-hosted repositories as a means of providing a reliable off-site hosting with a simple and familiar interface.

Github provides additional features that enable enhanced/consistent workflows and documentation/records for change management beyond what is offered with git natively.

### Git client

For some developers, the git command line tools available at git-scm.com are adequate for repo activity related to the source code.  Other actions (such as pull requests and issue tracking) can be done via a browser at github.com.

A git client provides improved usability and most have out-of-the-box defaults that are compatible with our workflows and can reduce the chances of Bad Things happening (at least scm-wise, your code is your own problem).  

Recommended clients:
* [Atlassian SourceTree](https://www.sourcetreeapp.com/) for Mac & Windows
* [Github Desktop](https://desktop.github.com/) for Mac & Windows

## Branching Models

One of two branching models are used for a given repository, depending on the repo content.  

| Repository Type | Default Branch | Description & Rationale |
| --------------- | -------------- | ----------------------- |
| Document-Only   | `master`       | Document-only branching model allows commits directly to `master` by anyone.  Typically fewer files are being added/changed and typically do not expect different authors to be actively working on the same file. |
| Development     | `develop`      | Development Branching Model requires mainline development to be separate from `master`, utilizing a mainline `develop` branch and developer-specific feature/topic branches.  Supports multiple simultaneous developers with appropriate points of control/review/merging.  Applicable to software and hardware sources. |

### Document-only Branching Model

The Document-only Branching Model simply uses the `master` branch as default, and any developer can push to the default branch.  Very few rules/restrictions are in place in this branching model; the general rules are to write good commit messages, reference issues where appropriate, and use a separate topic branch when a document editing effort spans many days and/or touches multiple files.

The use of Markdown formatted text documents facilitates merging and should be used where feasible.

### Development Branching Model

The Development Branching Model is based on the approach described in [this article](https://nvie.com/posts/a-successful-git-branching-model/) which is summarized in the diagram and table below.

![branching model](reference/Git-branching-model.png)

#### Branch types

A short summary of the branch types used:

| Branch | Naming Style | Description |
|--|--|--|
|master| `master` | Where releases happen, generally read-only for developers. |
|develop| `develop` | The default branch and current state of development, when continuous integration is running, the nightly builds are from `develop`.  The project goal is to keep `develop` as stable as possible throughout development. Individual commits to `develop` should almost never be done. |
|hotfix| `hotfix/*` | Reserved for fast-track changes to released code on `master`.  Use sparingly and with project management approval/agreement. |
|release| `release/*` | Reserved for release candidates, typically when a project switches operating from "adding and stabilizing features" to "squashing the last few bugs".  Always create release branches from `develop`.  Replace `*` with the version code the release activity is for.  When the work on release is done, it should be merged back to `develop` and `master` via pull requests. |
|feature| `feature/*` or `<initials>/*` | Feature / developer branches under active development.  Replace `*` with a feature name or issue reference (such as `db/issue24` or `feature/battery-status`). When the work on the feature/issue is done, it should be merged back to `develop` via a pull request. |

#### Referencing Issues & Tasks

Github provides facilities for issue management and kanban-style project boards.  A full description of the issue lifecycle is outside of the scope of this document.  For the purposes of branching and committing source files to the repository, commits and pull requests should reference issues by ticket number to provide design history with cross referencing, and visibility while the development activity is underway.

#### Tagging Conventions

Tags are applied to commits on the `master` branch, typically for a release.  Ad-hoc tagging (e.g., `my-test-build-1`) of commits on `develop`, feature branches, or `release/*` branches is generally not allowed; there may be some special cases that warrant.
Tags should contain a short-form name for the target and the version coding used by the project, separated by a hyphen, such as `<target>-<version>`.  The versioning schema used for the project is outside the scope of this document.

#### Common Tasks

The following are some common tasks that will be needed throughout development.

##### Start a new feature

New feature work should be branched off `develop` or another feature branch.  Create a new branch locally and push it to the origin. For large features with multiple developers, a main feature branch may be run with several other branches off of it for developer activity.

Optionally, make a pull request from the new branch, targeting `develop`. Use the pull request description to provide some detail on "what done looks like" for the feature.  Github will expand the PR to include all commits to the feature branch as the work progresses.

##### Continue working on a feature

Commit your code to the feature branch with reasonably useful commit messages as the development progresses.  Reference issue numbers and make your commits somewhat explanatory: these commit messages are in the permanent record of the source code. `fix it`, `3rd try`, and `wip` are not helpful commit messages.  Commit messages are not appropriate places for making risk assessments (such as `this might hurt somebody`) or expressions of wondering astonishment (such as `how did this ever work`).

##### Finish a feature

Make a pull request targeting `develop` or the main feature branch if sub-branching has been done.  Ideally this pull request can be created at the beginning of the feature's development, after the branch is created.  Upon completion, the pull request should capture (by including content or referencing it) what the feature is.  It is helpful for the pull request reviewer to have access to some ad-hoc test results / output, either in the form of attachments to the PR or an indication of where to find them. 

Delete feature/topic branches when the work is put back to `develop`. 

##### Prepare for a release

After activity on `develop` has been declared as feature complete, a `release` branch can be created to focus activity on the minor fixes required for the release.  Releases early on in the development cycle may be inherently unstable or intentionally not feature complete.  If it feels like large changes to code are needed on the release branch, it may have been too early to start that release.

##### Make a release

When the code on the release branch has passed the appropriate checks, the `release/*` branch has two pull requests generated: one to `master` and one back to `develop`.  After the merge to `master`, the merge commit can be tagged on `master` according to the rules for repo tagging above. **Do not tag the last commit on the `release/*` branch.**  

Delete the `release/*` branch after the the work is on `master`.  Future `hotfix/*` branches against that release will be made off the tagged `master` commit.

#### Capturing a record of a development snapshot

Sometimes it's necessary or helpful to capture a configuration of some code on a feature branch or on `develop`.  Follow the rules for repo tagging described above.  Attach build artifacts from the continuous integration system (best) or from the developer machine (least best) to the release in Github.

#### Questions (Development Branching)

| Can I ... ? | |
|----------|---------|
| .. force push? | No, if the source management problem you are trying to solve needs a force push, ask an administrator first. |
| .. use plain git merges? | No, always use a `git merge --no-ff`. Configure your client to always use merge commits.  This helps in unwinding a merge that meant well but went awry. |
| .. commit directly to `develop` or `master`? | `master`: No<br>`develop`: Please don't, ask an administrator first. |
| .. merge my work onto `develop`? | Only with an approved pull request from a feature, release, or hotfix branch. Do not merge locally then push to origin. |
| .. merge my work onto `master`? | Only with an approved pull request from a release or hotfix branch. Do not merge locally then push to origin. |
| .. report a bug/issue in work-in-progress code (ie., not on `develop` or `master`)? | Yes, for issues filed against feature branches, reference the branch name or more preferably, a commit hash so a developer can repro the issue. |
| .. tag a release I've made of a feature branch? | Tags should generally be applied to a commit on `master` for an actual release.  Sometimes a development snapshot may be necessary, see tagging rules above.  Avoid calling it a release. |
| .. commit to someone else's feature branch? | Ask before committing to someone else's feature branch.  Alternatively, make a new branch off their branch, commit your work, and make a pull request back to their branch for them to review. |
| .. delete branches after they're merged? | Yes |
| .. I just keep merging from `db/wip` into `develop` | No.  Ideally, a branch's life covers the development of a feature or resolution of an issue/task.  Try to name it something more descriptive than `wip`. |


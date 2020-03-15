# Contributing Guide

## Git

### Branches

* __develop__ - main branch, into which all _feature_ branches have to be merged via pull requests during the sprint
* __master__ - release branch. At the end of each sprint _develop_ is merged into _master_ and then _master_ could be deployed
* __feature__ - feature branches that contain only changes associated with a linked issue

    Naming:

    `xy/#N-feature-short-description`, where x - a first letter of the first name, y - a first letter of the last name, N - an issue number

    e.g. `lt/#0-make-kernel-great-again` (Linus Torvalds, issue #0)

### Pull requests

Direct commits to __develop__ and __master__ branches are restricted, so all changes __MUST__ be done using Pull requests (PR).

* Each PR __MUST__ be reviewed by at least 1 other developer
* Each PR __MUST__ be approved by a reviewer for the merging 
* All status checks (CI tests, analyzers ...) __MUST__ be passed
* Merge __MUST__ be done using a _Squash and merge_ option and resulting commit message should contain a link to issue (#N)

### Commits

Commit message __MUST__ be clear and comprehensive. E.g. `fix NPE in Auth service` - is OK and `fix` or `some changes` - are bad ones.

## Java

* TODO

## JS

* TODO
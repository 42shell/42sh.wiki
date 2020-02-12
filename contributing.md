# Contributing to 42sh

(this page was forked from the erlang contributing guidelines)

## Submitting Pull Requests

You can contribute to Erlang/OTP by opening a Pull Request.

Make sure you create a new branch for your pull request with `git checkout -b new-branch-name`.
Give the branch a short but descriptive name, like `input/ctrl-segv-fix`.
Never do your work directly on `master`.

## Fixing a bug

* Include a test case to ensure that the bug is fixed **and that it stays fixed**.

* TIP: Write the test case **before** fixing the bug so that you can know that it catches the bug.

## Adding a new feature

* With few exceptions, it is mandatory to write new test cases that test the feature.
The test cases are needed to ensure that the features does not stop working in the future.

* Make sure that the new feature builds and works with -fsanitize=address.

## Before you submit your pull request

* Make sure existing test cases don't fail.

Make sure that your branch contains clean commits:

* Don't make the first line in the commit message longer than 72 characters.
**Don't end the first line with a period.**

* Follow the guidelines for [Writing good commit messages](https://github.com/42shell/42sh/wiki/Writing-good-commit-messages).

* Don't merge `master` into your branch. Use `git rebase` if you need to resolve merge
conflicts or include the latest changes.

* To make it possible to use the powerful `git bisect` command, make sure that each commit can be
compiled and that it works.

Check your coding style:

* Make sure your changes follow the norme

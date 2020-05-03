# Code working group - Session 2

## Agenda

* 30 min: questions, troubleshooting, and fixing the repo
* 5 min: recap
* 10 min: intro to dependencies, DESCRIPTION, and NAMESPACE
* 5 min: demo adding a dependency for `dplyr`
* 10 min: Continuous integration & PRs
* Demo: pull request for `develop-private` --> `master`, close existing issues

Some outstanding questions to tie up as we come to the end of this series...

* Why did merging our commits not close the issues?
* How can we automate package checking so that we're certain our code is stable?
* How will we review each other's contributions?


## Task:

In this task, we'll run through the whole contribution workflow again, but this time,
we'll be each adding a function that has an external dependency. The idea is to practice the whole branch-change-commit-rebase workflow, except this time instead of merging, we'll open a PR from our issue branch to `develop-private`,
and ensure our code passes status checks before integrating it.

_At this point, we'll assume everyone has created a function with tests, and that it is now merged into
the codebase (`master-private`), and the issue closed._

1. 🛑 _Only do this step if you've completed & closed your first issue!_ First, let's tidy up, by deleting your old branch: `git push origin --delete issue/XXX`
2. Open a new issue specifying what you'll be adding
3. Create a new branch from `develop-private`
    * First, ensure your local repository is up to date: `git pull`
    * Switch to `develop-private`
    * Create a new branch, corresponding to your new issue
4. Add your contribution for today's task, by creating a function which uses a function from an
external package available on CRAN. You will need to:
    * Add the package as a dependency in DESCRIPTION
    * Import the function with and `@import` statement in your function
    * ✨ Keep in mind our workflow from previous sessions - you'll need to...
        * ...follow the steps from Session 1 to add and document a function
         * ...follow the steps from Session 2 to create a test for it
5. Register all the files you added/changed with `git add` on each file, and commit with an imperative message
6. Follow the steps from Session 2 to rebase onto develop private:
    * Get the latest changes on the `develop-private` branch: `git checkout develop-private` then `git pull`
    * Go back to your issue branch, `git checkout issue/XXX`
    * Rebase: `git rebase develop-private`
7. Push your changes: 


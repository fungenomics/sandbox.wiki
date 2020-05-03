# Code working group - Session 3

## Agenda

* 30 min: questions, troubleshooting, and fixing the repo
* 5 min: recap
* 10 min: intro to continuous integration, look around examples at the package cytobox
* Flip the switch and turn on Travis builds!
* 5 min: intro PRs, PRs vs merge
* 5 min: demo pull request for one issue branch onto `develop-private`, and follow the status check
* 5 min: introduce the next task

## Task:

1. Get the latest changes on the `develop-private` branch:
    * Go to the branch, `git checkout develop-private` and run `git pull`
    * Go back on your issue branch, `git checkout issue/XXX` and rebase: `git rebase develop-private`

🛑 _At this step, you should verify that on your branch, you see a file called `.travis.yml`. This needs
to exist on the branch for Travis to run status checks on it._

2. Push the change of history to GitHub: `git push -f origin issueXXX`
3. Now you'll want to watch for the Travis check and confirm you get a green checkmark, indicating that the build on your branch passes without errors or warnings



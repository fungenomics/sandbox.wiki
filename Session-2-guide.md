# Code working group - Session 2

## Agenda

* 9-9:45 - wrap-up of Seurat workflow (Marie)  
* 9:45-9:55 - break if needed; questions about Task 1  
* 9:55-10:10 - pull, rebase, merge, and demo (Nic)  
* 10:10-10:20 - R CMD check and unit testing, and intro Task 2 (Selin)  
* 10:20-10:30 - unit test & check demo (Selin)  

## Links

* Toy repository: https://github.com/fungenomics/sandbox 
* Dropbox link: https://www.dropbox.com/sh/sg5g15hs33iswpe/AAD4QClrNyVDsu-vjOPkygdua?dl=0
* Check out the branch network for the repository here: https://github.com/fungenomics/sandbox/network

## Task

In this task, we'll create a unit test for the function we created last session,
and then merge all our changes into the codebase.

Outcomes:  

* Understand merging
* Learn to write unit tests with `testthat`

Steps:  

NOTE: during the session, we'll be merging our changes from last session (on our issue branches) into `develop-private` so this guide assumes that was done (i.e. pull, rebase, and merge with `--no-ff`).

(The 🌟 marks steps that are great habits to use in your regular day-to-day coding)

0. Merge your changes from last week into the code base
    - Pull changes from the repository: `git pull`
    - Go to your branch: `git checkout issueXXX`
    - Rewind to incorporate the latest changes on the `develop-private` branch: `git rebase develop-private`
    - Force push your change of history: `git push -f origin issueXXX`
    - Merge your issue branch into the `develop-private` branch: `git checkout develop-private` and then `git merge --no-ff issueXXX`
1. Install the required R packages,
    - Required: [`testthat`](https://testthat.r-lib.org/), and [`devtools`](https://devtools.r-lib.org/) if not using RStudio
    - Optional: [`usethis`](https://usethis.r-lib.org/) which has some helpers for package development
2. Get the latest changes to `sandbox` (pull)
3. Revisiting your function from last session:
   - Create a new issue for this task, and repeat the branching steps from last week (from `develop-private`) to go to that new branch
   - Think of 1 edge case, and add a check & informative error message in the function, using `stop()` or `warning()` 🌟
4. Create a file to contain your tests, by making a new file in `tests/testthat` or using `usethis::use_test("XXX")`. Write at least 2 unit tests for your function from last session, in separate `test_that` calls. Each test can have more than 1 expectation, and you can explore the `expect_*()` functions [here](https://testthat.r-lib.org/reference/index.html#section-expectations).
    - A test of a basic use case, to make sure the function works
    - A test of your edge case, to make sure the informative error message is returned

5. 🛑 Now is a good time to manually check: is your documentation built & your function exported?
    * i.e. is there a corresponding file in the `man` folder, and when you do `library(sandbox)`, can you access your function?
    * if NOT, go back to [Step 5-6](https://github.com/fungenomics/sandbox/wiki/Session-1-guide) from last week
        * Make sure you have the `@export` tag in your function's documentation
        * Make sure you ran `roxygen2` to create the documentation page, and update the NAMESPACE

6. Run all tests
    - In RStudio, go to "Build > Test Package"
    - In the R command line, do [`devtools::test()`](https://devtools.r-lib.org//reference/test.html)
    - Make sure they pass 🙂 (Debug until they do...)

7. Check the package
    - In RStudio, go to "Build > Check Package"
    - In the R command line, do `devtools::check()` \*
    - Make sure the package checks with 0 errors (warnings & notes are OK for now, but it's a good idea to make a note of what they are!) 👏🏽

8. Add all relevant modified files, commit with an informative message written in the imperative tense, and push to your new issue branch
    - _Don't merge yet! At this point, notice that your issue branch should now be at least 1 commit ahead of `develop-private`_

That's it! Next week, we'll incorporate these latest changes into the codebase using pull requests.

\* You can also check a package from the bash command line with `R CMD check`, but `devtools`
adds some handy functionalities, described [here](http://r-pkgs.had.co.nz/check.html#check).

## Resources

<details>

### Helpful resources for R package development

* Hadley Wickam's guide to R package development: http://r-pkgs.had.co.nz/
* Page on testing - a great overview! http://r-pkgs.had.co.nz/tests.html
* Karl Broman's primer on pacahttps://kbroman.org/pkg_primer/pages/docs.html
* Page on checking - http://r-pkgs.had.co.nz/check.html#check
* Reference for the `testthat` package: https://testthat.r-lib.org/
* Error messages with `stop()` and `warning()`: https://csgillespie.github.io/efficientR/programming.html#communicating-with-the-user

### Helpful Git basics resources


* Understanding git — https://hackernoon.com/understanding-git-fcffd87c15a3 —> This tutorial was recommended by Marie — it covers every you need to get started!
* Pro Git — https://git-scm.com/book/en/v2 —> This is how I personally got started with Git — it covers repos, commits, branching, rebasing, workflows in good detail.
* Knowledge is Power: Getting out of trouble by understanding Git — https://www.youtube.com/watch?v=sevc6668cQ0 —> This is a great video that goes well with Pro Git — you can watch this before, after, or while going through Pro Git.
* A hacker’s guide to git — https://wildlyinaccurate.com/a-hackers-guide-to-git/ —> This covers more advanced topics like rebasing, cherry-picking, and remotes in greater detail — this will be especially useful for those handling integration of pull requests

## Helpful Git workflow resources

* A more sophisticated take on workflows — https://nvie.com/posts/a-successful-git-branching-model/ —> This is a slightly more advanced take on workflows for project management involving multiple branches — again, this will be most useful for those who will be integrating pull requests
* Always squash and rebase your git commits — https://blog.carbonfive.com/2017/08/28/always-squash-and-rebase-your-git-commits/ —> This covers a more advanced version of merging which involves rebasing and squashing. Not everybody in the field agrees on this, but components of this may be useful to us.

</details>
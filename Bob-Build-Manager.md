The project's Build Manager or "watcher" is the person responsible by managing the project's health. He or she is **not** responsible for correcting all possible problems that may occur, but to contact the parties that caused the error and try to ensure that such errors get fixed *as soon as possible*.

The rule:

> If you break any of the nightly builds (not the incremental one), you become the "watcher" until somebody 
> else breaks it again.

Here is the work description:

* Make sure all builds are green
* Make sure we have the smallest possible number of warnings in the build
* Contact people and manage changes in case they are needed
* Make sure our website is reachable and all infrastructure is in a good state

This job makes the watcher acquainted with our builds, the infrastructure and an integral part of the development team!

Here are some instructions on how to go about the job. The list is not exhaustive; if you find more tips, just add them here:

* In the morning, open the [Buildbot Waterfall page](https://www.idiap.ch/software/bob/buildbot/waterfall)
* Look for any red tabs at the top of the waterfall. If you find one:
  * Scroll down and follow the link to the "stdio" of the build that failed (highlighted in red)
  * Find the errors in the stdio output of the build (also highlighted in red), e.g. `...cxx/math/src/eig.cc:90: error: no matching function...`
  * Watch the whole output as there may be more errors!
  * Find the faulty line(s) by inspecting [recent commits](https://github.com/idiap/bob/commits/master)
  * Introduce a commit comment (the author automatically gets an email when you do that). If any of the tabs were red, the author of the commit becomes the new "watcher". Go to [our start wiki page](https://github.com/idiap/bob/wiki), replace your name with that person's and inform him/her that he/she is the new watcher and direct them to this page. If more than one person can be held responsible for the problem, it is up to them to decide who gets the role, *not you*.
* If you only find green tabs, you *continue* to be the "watcher", but your work is not yet done. Observe, in each build, if warnings were generated in each of the tabs by scrolling down until you find the most recent build. Evaluate whether these warnings could be easily removed and if so, it is your task to contact the relevant person, and possibly also create a [bug report](https://github.com/idiap/bob/issues) or identify the offending lines of code made during the relevant commit and write a comment there (the author gets an e-mail automatically)
* Occasionally visit the following links and make sure they are working:
  * [Our homepage](http://idiap.github.com/bob/): check all links work as expected.
  * [Our manual](http://www.idiap.ch/software/bob/docs/nightlies/last/bob/sphinx/html/doc/index.html): make sure that the date on the top of the page indicates a build from the current day.
  * [Our buildbot status](https://www.idiap.ch/software/bob/buildbot/): you already checked that, right?
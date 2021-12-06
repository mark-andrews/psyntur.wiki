* Non-collaborators *can* contribute, but presumably if you want to contribute, you want to be a collaborator, and so if you are not a collaborator, let me (know) know.
* In general, the more you know about R package development, the better. Here is [a guide](https://www.mjandrews.org/blog/how-to-make-an-R-package/).
* In general, the more you know about Git, the better. 
* If you have code, e.g. functions, or data that you want to add to `psyntur`, or if you want to modify existing code or data, here are some things you *have* to do so that this repo does not turn into a dumpster fire or make more work for you-know-who:
	* Do your `git pull`s early and often.
	* Open an Issue for what you want to do. Even if you open an Issue, commit, close the Issue in minutes, it is still good to open an Issue. We can re-open the Issue if necessary, and Issues serve as additional documentation of the ongoing development.
        * Work off the *development* branch. Stay off *main*. That branch will be for CRAN release versions.
	* If you write functions, or add data sets, document them properly properly, including providing examples. See [the guide](https://www.mjandrews.org/blog/how-to-make-an-R-package/)
        * Run the *Document* command in RStudio (*Ctrl + Shift + D*) and make sure it looks right
        * Run the *Load all* command in RStudio (*Ctrl + Shift + L*) and try out your code and make sure it works
	* Write a proper commit msg, and not *I wrote some codez, lol*. If you don't know how to do that, there are lots of guides. Here is [a guide](https://cbea.ms/git-commit/)
	* Reference the issue in the commit. If you are closing an issue with a commit, write e.g. `Closes #38`, and GitHub will automatically close `#38`.
	* Pull before you push. 
* Here are some things that would be really good for one reason or another.
	* Keep your [commits atomic](https://dev.to/paulinevos/atomic-commits-will-help-you-git-legit-35i7). 
	* Ideally push commit on to the tip of `development`. If you, for example, didn't pull before you pushed and Git did auto-merges, that just makes the history of development cluttered. Ideally here, you should do an interactive rebase and squash all commit, including clutter, into one.
	* Ideally, write some tests. See [the guide](https://www.mjandrews.org/blog/how-to-make-an-R-package/). Tests are important but no one writes them because they are more boring than real code. Make sure your tests pass before pushing.


## How to work off `development`?

Do `git clone <repo>`, and then `git checkout development`. 


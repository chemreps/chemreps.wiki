Thanks for wanting to contribute. Here's some steps to get started.

# Only do this the first time
1. Fork this repo by clicking the button in the top right.
2. Clone your fork repo to your computer `git clone https://github.com/[INSERT YOUR USERNAME]/chemreps.git`

# Set up the pre-commit hooks
1. Install the required package using pip. Run `pip install pre-commit` 
2. If you install with the `--user` flag make sure you have the path where pre-commit is installed in your path usually `/.local/bin`
3. The next command will install the necessary hooks to your `.git` folder. However you run this command from the top level directory of the project so if you ran `git clone` in `~/Documents` then run this in `~/Documents/chemreps`. Run `pre-commit install`

# Create a named feature branch (do this once)
1. Think of a interesting name for your feature that is short.
2. Create that feature branch `git checkout -b "[INSERT NAME HERE]"`

# Make the necessary changes to files
1. Code!
2. Using git add the changed files `git add [FILENAME]`
3. Commit the changes with a useful message `git commit -m "[MESSAGE]"` or for longer commit messages `git commit` will open a text editor like `vim`. You can change the `$EDITOR` environment variable to control what editor opens.
4. Push the changes to your github `git push`. If you look at the github page for your fork you will now see the commits. You can also see this with `git log`

# If you work from multiple computers
1. Clone your fork to your computer.
2. Checkout the feature branch you were working on `git checkout "[INSERT NAME HERE]"`
3. Continue working as described above.

# Document your code
1. We use [numpy style docstrings.](https://numpydoc.readthedocs.io/en/latest/format.html) Please document your code with them.
2. Documentation can be made by entering the `docs` folder and typing `make html`. Open `build/html/index.html` in a browser to see the documentation. 

# Once you finish making the required changes
1. Squash your commits. Squashing your commits takes all of the commits you made along the way and combines them into a single commit. This rewrites the history on the branch so it only has 1 (or a few) commit(s). 
2. Run `git log` and see how many commits back you want to commit. Copy the hash (all the numbers) of that commit. If you made 8 commits grab the hash of the commit 9 commits back.
3. Now we squash. Run `git rebase -i [INSERT HASH HERE]`. This will bring up a list of the commits since the commit you chose. By default all of the commits will say `pick`. For the commits you want to squash, change 'pick' to 'squash' or just 's'. Squashed commits are joined into the first pick commit above.
4. Since we are rewriting history, we need to force push `git push --force`.
5. Open a pull request from the named branch on your fork to Dakota's repo. This can be done using the browser.
6. Once the pull request is merged you can delete the named branch. This can also be done using the browser.

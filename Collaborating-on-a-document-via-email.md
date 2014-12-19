It is possible that someone does not have access to Git, cannot edit online at GitHub or ShareLaTeX, and would like to submit changes via email. To do this, they can download or obtain the most recent `*.tex` file for the document, make edits, and email this file back to the main author of the document. An example of how the author would deal with edits from someone named Bob:

```Bash
# Create a branch for Bob when it is known he will be sending edits via email
git checkout -b bob

# Overwrite the existing tex file with Bob's
mv "testplan_bob.tex" testplan.tex

# Commit all Bob's changes to his own branch
git add testplan.tex
git commit -m "Bob edits"

# Upload to the bob branch on GitHub (optional, but useful)
git push origin bob

# Checkout the master branch, which won't have his edits
git checkout master

# Look at the difference between the two branches 
# (could have went on GitHub if we pushed to the bob branch earlier)
git diff bob

# Merge the changes from the bob branch to master
git merge bob

# Upload the changes to the master branch on GitHub
git push origin master
```

This is not the best way to do things, but it can work in a pinch. Ideally, the contributor would make their own commits for each small change on their own branch themselves, pushing them up to GitHub, and submitting a pull request to the master branch. This method would have the lowest chance of a merge conflict occurring. 
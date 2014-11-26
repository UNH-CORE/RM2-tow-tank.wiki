# How to work on this project

## As a collaborator

### The easy (but less powerful) way

The easiest way to change a file in the repository is to edit online at GitHub. If you'd like to edit the files locally, e.g., if you'd like to use your favorite LaTeX editor, skip to the next section. 

Edit a file directly on GitHub by clicking the edit icon, circled below. When submitting, please fill in the "Commit changes" form at the bottom, summarizing the change and its purpose. To edit the test plan document, edit [Documents/Test plan/testplan.tex](https://github.com/UNH-CORE/RM2-tow-tank/blob/master/Documents/Test%20plan/testplan.tex). 

![](https://lh3.googleusercontent.com/-KE5uFUggTME/VHOLVG-YspI/AAAAAAAASRY/cPi_V8c8XWM/w760-h397-no/github_edit.PNG)

### The hard (but more powerful) way (on Windows)
  1. Get Git. You can either download [Git for Windows](http://git-scm.com/download/win) (recommended) or
     [GitHub for Windows](https://github-windows.s3.amazonaws.com/GitHubSetup.exe). 
  2. Set up Git. 
     1. Open the Windows start menu, type `Git Bash` and press enter. A terminal window will appear.
     2. Tell Git your name by executing `git config --global user.name "John Smith"` 
     3. Set your email address `git config --global user.email "john.smith@aol.com"`
     4. Optional (possibly necessary at Sandia): [Set up SSH access](https://help.github.com/articles/generating-ssh-keys/). Note that this is not necessary if using the Windows GitHub app. 
  3. Download, or clone, a local version of the RM2-tow-tank repository. 
     1. Open Windows Explorer and navigate to a directory you'd like the `RM2-tow-tank` folder to live, e.g. `My Documents/Experiments`
     2. Right click on the Windows Explorer background and select `Git Bash`. This will open up a terminal window. 
     3. If you didn't set up an SSH key (this may not won't work at Sandia, so see step 2.iv above), enter `git clone https://github.com/UNH-CORE/RM2-tow-tank.git` or if you setup SSH access `git clone git@github.com:UNH-CORE/RM2-tow-tank.git`. Note that right-clicking in the terminal window will paste from the clipboard. Git will download all the files and put them in the `RM2-tow-tank` folder. 
  4. Optional: Create your own branch. This will be your own version of the files that you can work on, and save new versions of, without changing the master branch. Name the branch after yourself or a feature you're working on, e.g., `git checkout -b john`. This will create a new branch named `john`. 
  5. Edit some file(s). Make a change or set of changes that address one particular addition or issue you are trying to fix. For example, you could add a paragraph to `Documents/Test plan/testplan.tex` describing how measurement uncertainty will be calculated. 
  6. Take a look at the changed files by executing `git status`, then use `git diff` to show the lines in each file that changed. 
  7. If everything looks right, add the files to a commit and give it a message describing the changes: `git commit -am "Add paragraph about turbine performance measurement uncertainty"`
  8. Upload, or push the commit back to GitHub. If you created your own branch, use `git push -u origin john` (replacing `john` with your branch name of course). If you're working on the master branch, use `git push -u origin master`. Note that the `-u` tells Git that you always want to push to that particular branch, so in the future you can just type `git push`. 
  9. Repeat steps 5--8 until you have nothing more to change.
  10. If you created your own branch, create or comment on an issue in the [issue tracker](https://github.com/UNH-CORE/RM2-tow-tank/issues) suggesting that your changes get merged into the master branch. You can find the ID of your commit by looking at the [list on GitHub](https://github.com/UNH-CORE/RM2-tow-tank/commits), or typing `git log` in the working directory.
  11. Each time you start working it's a good idea to pull in any updates from the repo. Open up the Git Bash in your local working directory and execute `git pull`. All changes will be downloaded and merged with your local set of files. In the rare occasion there is a conflict, i.e., a line that has been changed in both versions, Git will notify you and mark the lines in the file. Open the file, edit the lines appropriately, commit, then push back up (steps 5--8 above).

## Why this workflow?

With Git, everyone on the project can work in parallel, pulling in and merging changes at any point in time. There's no need to stop and wait for people to finish their contributions, email large files back and forth, and try to keep track of version numbers. Git is like Word's "Track Changes" on steroids. Unfortunately it also comes with a little more training overhead, but this is generally worth it. 

![](http://software-carpentry.org/v5/novice/git/img/phd101212s.gif)
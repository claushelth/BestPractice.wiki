# source control

## Commit messages

Commit often and make sure you use good commit messages. A good commit message tells what was done and fixed. Some teams prefer to 
prefix commit message with WIP, ADD, FIX or REFACTOR: where WIP means Work In Progress for example when you work over time on a feature. 
ADD means newly added stuff, FIX means fixing a bug or similar and REFACTOR means refactoring work has been done.

Good commit message examples: 

"WIP: working on new feature that allows a user to save a product to his wishlist"

"FIX: Eurobonus points was calculated wrong"

Bad commit message examples: 

"ie8 fix"

"somefile.js"

## GIT

The DO's and DONT's of working with GIT

Always have at the very least 2 branches, *master* and *develop*, *master* is for creating releases and deployment packages, *develop* is for development.

It is recommended that powershell commandline with [poshgit](https://github.com/dahlbyk/posh-git) installed is used for any git related work so you are in full control 
of what happens. If you must use a tool like sourcetree or github for windows make sure that you know what it is doing and how the tool commits and merges.

If you don't want to keep entering username when pushing or pulling, then use a [git credential store](https://gitcredentialstore.codeplex.com/)

### Recommended workflow

1. ```git clone https://somerep/url``` *clone the repository, for example from github. Only the first time of course*
2. write code, add classes
3. ```git add --all``` *add all staged files, detects renames and deletes and so on*
4. ```git commit -m "some good commit message"```
5. if there is additional code, goto step 2 if not continue
6. ```git pull``` *To get latest changes from remote*
7. fix merge conflicts if there is any
8. rebuild solution and retest
9. ```git push``` *to push your changes to remote*

### DO's

* Do use feature branches, but don't push them to remote unless you need to cooperate with others on it
* Do use feature branches and push them to remote if they are long running branches or you need to collaborate with others
* Do merges often from develop into feature branches to reduce merge conflicts
* Do pull often if you have long running development tasks and you cannot push so your code is up-to-date
* Do keep that .gitignore updated so artifacts from build are not checked into GIT
* Do make sure that there is a .gitattributes file to help with merging and how diffing should be done
* Do use ```git merge --no-commit --no-ff somebranch``` if you want full control over the merge and want to control commit message

### DONT's

* Don't use rebase workflows unless the entire team agrees on it, a bad git push --force with a rebase will become a nightmare. Rebase workflows 
are a bit more complicated but makes for a much cleaner commit history, especially with lots of branches
* Don't push immediately after a pull, always rebuild and retest before pushing to remote

## SVN

Best practices regarding svn

## TFS

Best practices regarding tfs

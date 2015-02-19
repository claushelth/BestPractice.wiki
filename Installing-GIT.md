# Installing git
Download the latest version of git from http://msysgit.github.io/.  

Make sure to allow the installer to modify PATH on the local machine so you can run git from powershell and the command line.

After installing run the following from a powershell command prompt: `git --version` and make sure it says at least `git version x.x.x.msysgit.0`

now configure username and password from a powershell command prompt using your own details: 
`git config --global user.name "thomas.schmidt"`

`git config --global user.email "thomas.schmidt@valtech.dk"`

`git config --global core.autocrlf true`

`git config --global push.default simple` will be default in git 2.0 and will only push current branch when pushing

`git config --global mergetool.keepBackup false` if this is not false a lot of *.orig files will start to litter your directories

`git config --global merge.renormalize true` this helps with merging between branches where there is a difference between line endings as we have a lot of baggage from the old svn repository

Download and install http://gitcredentialstore.codeplex.com/ unless you want to enter your username and password every single time you push some code to github

# configuring diff and mergetool 
Manually configure your recommended tool by following the guidelines on the site you downloaded it from. Remember the tool MUST support 3-way merges so that means winmerge is not going to cut it.

An example for beyond compare: http://www.scootersoftware.com/support.php?zz=kb_vcs#gitwindows

An example for kdiff3: http://naleid.com/blog/2012/01/12/how-to-use-kdiff3-as-a-3-way-merge-tool-with-mercurial-git-and-tower-app/ (scroll down to Git Command-Line Integration) and your global .gitconfig file is in your user home directory (u: drive) if you want to manually edit it.

# using posh-git (highly recommended)
Follow the instructions on this page https://github.com/dahlbyk/posh-git

# using TortoiseGit
If you prefer to use git like tortoisesvn download https://code.google.com/p/tortoisegit/wiki/Download make sure to get the proper version (most should be using the x64 package). It will install diff and mergetools for you. Make sure you set core.autocrlf=true when the installer asks for it.
This page provides a quick and basic guide into using Git for the Distributed Stonks Development Workflow.


# Setting up Git
GitHub provides a [helpful guide](https://github.com/git-guides/install-git) to installing Git on your OS (e.g. Windows, MacOS, Linux, etc).

# Git Clone Distributed Stonks Repository
Open a command-line terminal window; go to the location where you want the project to live on your machine (using `cd` /path/to/desired/location). Once there you can copy & paste the command below: 
```
> git clone git@github.com:ChaoticDreamer/DistributedStonks.git
```

# Viewing Remote and Local Branches

Now that you have a copy of the Distributed Stonks repo on your machine, you can go inside the project folder `DistributedStoncks` by typing:
```
$ cd DistributedStonks
```
Next you can have a look at the local branches in your repository (i.e. on your machine)
```
$ git branch
```
You will see the second line:
```
$ git branch
* master
```
However, that is not all of the branches; there are hidden ones. To see those, type:
```
$ git branch -a
* master
  remotes/origin/HEAD -> origin/master
  remotes/origin/develop
  remotes/origin/jenn_risk_beta
  remotes/origin/master
  remotes/origin/new
```
You can have a look at the other branches, which are referred to as 'upstream' branches, by typing:
```
$ git checkout origin/jenn_risk_beta 
```
To begin working on a branch locally (i.e. downstream), you can do something like
```
$ git checkout jenn_risk_beta
```
In the prompt, you will see the following:
```
$ git checkout jenn_risk_beta
Branch 'jenn_risk_beta' set up to track remote branch 'jenn_risk_beta' from 'origin'.
Switched to a new branch 'jenn_risk_beta'
```
But, in the case of working collaboratively, it is best to open a new branch for the feature you would like to develop. 

# Creating a new branch
 When creating a new branch to develop a new feature you should consider using the following naming scheme:
` yourfirstname_feature_name`

Note: there are other naming schemes typically used when opening a branch to fix a `bug` or perform a so-called `hot fix`. 

As the Distributed Stonks app is still a prototype code, you can create your new local branch based on the code in the `develop` branch.  To do this, type
```
$ git checkout develop
```
This will create a copy of the `develop` branch on your local machine. Then you can create your new branch from the develop branch by entering:
```
$ git checkout -b yourfirstname_feature develop
Switched to a new branch 'yourfirstname_feature'
```
Now you are ready to start working on your feature branch. 

# Version Control with `git add` and `git commit`
You can track each step in the implementation of your feature with `git add` and `git commit`.  The first command `git add` is used to  `stage` all of the files you want to commit; this could be new untracked files, modified files, or deleted files. You use it in the following way:
```
$ git add name_of_file1
$ git add name_of_file2
...
```
Once the files have been staged, then you can proceed with committing them using the following command along with a short message following the -m flag:
```
$ git commit -m "Short_Message_indicating_changes"
```
You can use the same message for all the staged files, or you can do the staging and commits in partitions with their own respective commit message.
This two-step process can be combined into one command by adding the flag `-am`, where `-a` will commit all file changes and the `-m` is the commit message flag.  You can see an example below:
```
$ git commit -am "Short_Message_indicating_changes"
```
This will commit all files that were changed and each will have the same message. 

# Remote tracking
`git push` allows tracking of your changes remotely (e.g. GitHub). Anyone, especially your project mates, can see and/or do a `git pull` of your changes to their own branches.  The first time you do a git push you will create a new branch upstream (i.e. remotely) that is a copy of your local feature branch.  See below:
```
$ git push origin yourfirstname_feature
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 8 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 562 bytes | 562.00 KiB/s, done.
Total 3 (delta 1), reused 0 (delta 0)
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
remote:
remote: Create a pull request for 'yourfirstname_feature' on GitHub by visiting:
remote:      https://github.com/ChaoticDreamer/DistributedStonks/pull/new/yourfirstname_feature
remote:
To github.com:ChaoticDreamer/DistributedStonks.git
 * [new branch]      yourfirstname_feature -> yourfirstname_feature
```

# Fetching and Merging with another Repository or Branch
`git pull` is used to update a local repository or branch from a remote one.  Essentially, it will fetch (`git fetch`) the commits performed to the remote branch and merge (`git merge`) them into your local branch. For example, consider you are working on a feature in your local feature branch.  Your project mate has just fixed a bug and has committed and merged the changes from her branch to a remote branch (such as develop).  You have the option of doing a `git pull` to add her bug fix to your code in the local branch.

```
git pull REMOTE-BRANCH-NAME LOCAL-BRANCH-NAME
```
In general, the `git pull` command has further options.  You can read more about them [here](https://git-scm.com/docs/git-pull).

Okay, so that's basically it.  What has been presented thus far are the common `git` commands used. Hopefully, these tips will help you get started writing and modifying your software.  

Stay tuned for more updates and tutorials!
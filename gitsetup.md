This page provides a quick guide with some references into using Git for the Distributed Stonks Development Workflow.


# Setting up Git
GitHub provides a [useful guide](https://github.com/git-guides/install-git) to installing Git on your OS (e.g. Windows, MacOS, Linux, etc).

# Git Clone Distributed Stonks repository
Open a command-line terminal window; go to the location where you want the project to live on your machine (using `cd` /path/to/desired/location). Once there you can copy & paste the command below: 
```
> git clone git@github.com:ChaoticDreamer/DistributedStonks.git
```

# Viewing Remote and local Branches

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
But, that is not all of the branches. There are hidden ones. To see those, type:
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
To begin working on a branch locally/downstream, you can do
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
 When creating a new branch you should consider using the following naming scheme:
` yourfirstname_feature_name`

Note: there are other naming schemes typically used when fixing a `bug` or performing a so-called `hot fix`.

As the Distributed Stonks app is still a prototype code, you can create your new local branch based on the code in the `develop` branch.  To do this, type
```
$ git checkout develop
```
This will create a copy of the `develop` branch on your local machine. Then you can create your new branch from the develop branch by entering:
```
$ git checkout -b yourfirstname_feature develop
Switched to a new branch 'yourfirstname_feature'
```
Now you are ready to start working on your feature branch.  You can track each step in the implementation of your feature with `git commit` and `git push` allows for tracking of your changes remotely (in GitHub). Your project mates can see and/or do a `git pull` of your changes to their own branches.  The first time you do a git commit/push you will create a copy of your local feature branch upstream (i.e. remotely in GitHub). You can do this two-step process with one command by typing:
```
git commit -am "Short_Message_indicating_changes"
```
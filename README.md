## Concept
The purpose of this workflow is to introduce a three-stage development process using dedicated branches  

master:
Contains the production version and must only be updated through merges from the develop branch  

develop:
Serves as an integration branch for completed topics and must only be updated through merges from individual topic branches  

topic:
This is where the actual development work is carried out. It is good practice to give each topic branch a descriptive name  

In this example, three topics need to be resolved sequentially: topicA, topicB and topicC  
Each topic must be completed and merged into develop before the next topic branch is created  
IMPORTANT! This workflow illustrates sequential problem-solving, NOT simultaneous development!  

## Creating remote master repository on GitHub
Not a part of this tutorial. Follow tutorial on creating a remote repository on GitHub  

## Creating local master repository on GitHub
Not a part of this tutorial. Follow tutorial on creating a remote repository on GitHub  

## Changing to the local repository
Change to the location of the local repository. Notice that gitBash uses Linux style syntax  
```
cd "/C/Users/mnis0035/Desktop/Udvikling/GitTutorial/Standard-Staging-Workflow"
```
IMPORTANT!
All work done in gitBash must take place within the master folder of the project on the local pc  

## Creating a develop branch  

```
git pull --ff-only origin master
git switch -c develop
git push -u origin develop
```
-- ff stands for fast forward  
git pull --ff-only origin master — ensures that local master is synchronized with GitHub  
git switch -c develop — creates the local develop branch from master and switches to it  
git push -u origin develop — creates the remote develop branch and establishes upstream tracking  

## Creating a topicA branch
```
git pull --ff-only origin develop
git switch -c topicA
git push -u origin topicA
```
git pull --ff-only origin develop — synchronizes the local develop branch with GitHub  
git switch -c topicA — creates the topicA branch from develop and switches to it  
git push -u origin topicA — creates the corresponding remote branch on GitHub and establishes upstream tracking  

If is now possible to work on topicA

## Working on topicA branch

Work on topicA is now possible. The changes can be commited to the topicA branch  
Work can be paused and resumed. Remember to access thetopicA branch before doing any work  
IMPORTANT! Pull before starting work!  
```
git switch topicA
git pull --ff-only
```
git switch topicA — ensures that the topicA branch is checked out  
git pull --ff-only — synchronizes with GitHub without introducing an automatic merge  

When ready the changes can be comitted and pushed    
```
git add -A
git commit -m "Work done on topicA"
git push
```
git add -A — stages all local file changes   
git commit -m "Work done on topicA" — commits the staged changes locally  
git push — transfers the commits to GitHub  

# Confirming changes are local to topicA  
Changing to the develop branch can confirm that changes are local to the topicA branch   
```
git switch develop
```
After this it is possible to open the project text file and confirm that the changes are NOT visible  
```
git switch topicA
```
Now work can resume on topicA  

# Merging topicA branch to develop branch    
When topicA is resolved it can be merged with develop  
```
git switch develop
git pull --ff-only
git merge --no-ff topicA -m "Merge of topicA"
git push
```
git switch develop — ensures that the develop branch is checked out  
git pull --ff-only — synchronizes the develop branch with GitHub as a precaution  
git merge --no-ff topicA -m "Merge of topicA" — merges topicA into develop  
git push — transfers the changes to GitHub  

# Confirming changes are visible in develop  
```
git switch develop
```
After this it is possible to open the project text file and confirm that the changes are visible  

# Delete topicA branch  
When a topic is resloved in a sequetial work flow it is best practice to delete the branch  
```
git branch -d topicA
git push origin --delete topicA
```
git branch -d topicA — deletes the local topicA branch  
git push origin --delete topicA — deletes the remote topicA branch on GitHub  

## Creating a topicB branch  
Do the same work on topicB branch    

## Creating a topicC branch  
Do the same work on topicC branch    

# Merging develop branch to master branch 
When all topics has be resolved it is time to merge develop with master  
```
git switch master
git pull --ff-only
git merge --no-ff develop -m "Merge of develop into master"
git push
```
git switch master — ensures that the master branch is checked out  
git pull --ff-only — synchronizes the master branch with GitHub  
git merge --no-ff develop -m "Merge of develop into master" — merges develop into master and creates an explicit merge commit  
git push — transfers the changes to GitHub  

master branch and develop branch are now synchronized and are ready for a new development cycle  
IMPORTANT! Do not delete the develop branch  

# Checking the current state of the repository  
It ie esay to get losed and forget the state of the repository. Here are some command to check the current state  
```
git status
git branch -a
git branch -vv
git log --oneline --graph --all --decorate
```
git status — displays the current branch, uncommitted changes and synchronization status  
git branch -a — lists all local and remote-tracking branches. The currently checked-out branch is marked with an asterisk (*)  
git branch -vv — displays local branches, their latest commits and their upstream tracking status  
git log --oneline --graph --all --decorate — displays a graphical representation of the commit history, including branches and merges

# Creating an independent copy from GitHub
It is possible to create an independent copy of this project from GitHub. This is done by using fork on GitHub. This will copy the project to their own GitHub account.
After this the project can be cloned to a target folder on the local computer
```
cd "/C/Users/localUser/Desktop/Development/GitTutorial/"
git clone https://github.com/GitHubAccount/Standard-Staging-Workflow.git
cd Standard-Staging-Workflow
```
cd "/C/Users/localUser/Desktop/Deveopment/GitTutorial/" — change to a target folder on the local computer  
git clone https://github.com/GitHubAccount/Standard-Staging-Workflow — Creates an folder for the project and pulls the project files form the forked copy on GitHub.
IMPORTANT! This will make a copy of the current state of the project. Not nessesary a clean one  
IMPORTANT! Check that the local repository is correctly linked to the forked copy on GitHub   
```
git remote -v
git status
git branch -a
```
git remote -v — displays the connection to the remote repository  
git status — displays the current state of the local repository
git branch -a — displays local and remote-tracking branches

# Delete topic branches if needed
If there is many topic brnches delete them
IMPORTANT! Do not delete develop
```
git branch -d topicA
git push origin --delete topicA
```
git branch -d topicA — deletes the local topicA branch  
git push origin --delete topicA — deletes the remote topicA branch on GitHub  

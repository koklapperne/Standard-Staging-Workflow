## Concept
The purpose of this workflow is to introduce a three-stage development process using dedicated branches.

master:
Contains the production version and must only be updated through merges from the develop branch.

develop:
Serves as an integration branch for completed topics and must only be updated through merges from individual topic branches.

topic:
This is where the actual development work is carried out. It is good practice to give each topic branch a descriptive name.

In this example, three topics need to be resolved sequentially: topicA, topicB and topicC.
Each topic must be completed and merged into develop before the next topic branch is created.
IMPORTANT! This workflow illustrates sequential problem-solving, NOT simultaneous development!

## Creating remote master repository on GitHub
Not a part of this tutorial. Follow tutorial on creating a remote repository on GitHub.

## Creating local master repository on GitHub
Not a part of this tutorial. Follow tutorial on creating a remote repository on GitHub.

## Creating a develop branch
IMPORTANT! 
---
git pull --ff-only origin master
git switch -c develop
git push -u origin develop
---
git pull --ff-only origin master — ensures that local master is synchronized with GitHub.
git switch -c develop — creates the local develop branch from master and switches to it.
git push -u origin develop — creates the remote develop branch and establishes upstream tracking.

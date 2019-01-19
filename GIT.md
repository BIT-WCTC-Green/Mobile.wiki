# Link to Git & GitHub Crash Course For Beginners
This is a good introduction video to using the Command Line to commit using git and navigate the repositories of GitHub. 
https://www.youtube.com/watch?v=SWYqp7iY_Tc


### Breakdown of video
* 0:00-7:20  Overview of what Git is and what basic commands mean 
* 7:20-10:09 Installation of Git 
* 10:09-11:40   Demo of how to use Git Bash to create files for the project
* 11:40-22:10  Basic Git Commands
* 22:10-25:50  Branching
* 25:50-32:41  Working with remote repository (GitHub)


## Create Repositories
* $ git init [project-name]
  - Creates a new local repository with the specified name
* $ git clan [url]
  - Downloads a project and its entire version history

## Redo Commits
* $ git reset [commit]
  - Undoes all commits after [commit], preserving changes locally
* $ git reset --hard [commit]
  - Discard all history and changes back to the specified commit

## Review History
* $ git log
  - List version history for the current branch
* $ git show [commit]
  - Outputs metadeta and content changes of the specified commit
* $ git diff [first-branch]...[second-branch]
  - Shows content differences between two branches




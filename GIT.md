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

## Fork
### Introduction
Fork is a handy GIT client, allowing you to manage your changes, branches, and other aspects of your repositories. Via integration with Visual Studio, you can manage your files and view changes made before pushing the commits to the remote repository. Also, you can view your merge-conflicts easily using the merge-conflict helper, and resolve them with the built-in merge-conflict resolver.

### Installation
* Go to https://git-fork.com/ and click the download button for the proper version for your computer

![Information Image](https://i.gyazo.com/c4d225f2594e0d02daeaa2635a83facd.png)
* After the download has completed, run the installer and enter the required information
  - Remember to change to your User/source/repos/ directory (or whatever you may have set it to in Visual Studio) so Fork can recognize your repositories

### Pushing to a Remote Repository in Fork

Local Commits can be pushed to Remote Repositories. To Create a Remote Repository and Push to it using Fork:

1. Create Empty Repository on Github
2. Once Repository is Created, Copy the URL Provided
3. Open Fork and Right-Click on the 'Remotes' Option on the Left-Hand Bar and select 'Add New Remote'
4. Name the Remote and Paste the Repository URL into the URL section, then Click Create
5. Click the Push Option on the top Ribbon, choosing your current branch as 'Branch' and the Remote Repo as 'To', then select Push
6. Refresh Remote Repository and Check that the Push was Successful


## Clone repo in Mac Terminal
* Use the Mac app Terminal to clone a repo down to your local machine.
- Open Terminal
- In the command line, specify the directory where the repo will be cloned: cd desktop/gitFolder
- Next, enter the git command to clone repo: git clone git@github.com:BIT-WCTC-Green/Mobile.git
* Here is a cheat sheet with other common git commands: https://education.github.com/git-cheat-sheet-education.pdf
Github and Gitbash:
Github is a web based code repository useful for versioning of the code.


10 member team

Project A

100 Tests.-> 1 Week

10 Test for each Tester..


1 Tester ->LoginPage.java

2 Tester ->LoginPage.java


Github:

1. Sign up for free http://www.github.com

2. Create a REpository for the project in Github.
	https://github.com/sudheer51/SyntelMMPPrj

3. Push the code from Laptop to the Github Repo.
	a. Create a local Repository for the Eclipse project.
	b. Commit and push the code.
	

1. Pushing the code from Local REpository to the Global Repository

2. Github Flow

3. How to update the Master branch created locally?

Sunday we created master branch locally.
Today we have created new branch 
Push the branch globally
Merge the branch in to master branch.


**Solution:**
Locally : Change to master branch
Pull the changes from Global master branch to local master branch

/ref/heads/master

**How to Refresh the branch??**

* April 2nd master
* April 2nd Clone the Master branch -> New branch
* April 4th Kena merged the changes into the master branch
* Refreshed the master..upto the date

Before you sent the changes of your branch and generate a pull REquest.
in Eclipse
change to master branch -> git pull
In Git Repositories view ->change to your branch -> git merge from master to your branch

-----------------------------------------------
**How to resolve the conflicts in githubs?**

*  in Eclipse 
*  change to master branch -> git pull we got the latest changes into master locally 
*  change to your branch -> git merge from master to your branch 
--------------------------------------------------
  Github:
1. Push the code
2. Create a branch and modify the code
3. Resolving the conflicts


Gitbash:
command line based tool useful to execute git commands.
https://git-scm.com/download/win


SSH Setup in Github : Perform steps in Gitbash
https://help.github.com/en/articles/adding-a-new-ssh-key-to-your-github-account


**Gitbash Commands:**
 

* git clone repourl: Download the repository to local

* git branch -> To identify the branches

* git checkout -b <branchname> - To create a branch

* git checkout <branchname> - Switching between the branches

* git add . -> Add all the changes for untracked[NEW FILE]/tracked[Existing file with changes]

* git commit -m "Commit Message"

* git push origin <branchname>-> Provide username and password

* git pull origin master


* git merge master -> Merge the local master branch into the Branch

* git log -> to view the commit messages and id's

* git revert commitid








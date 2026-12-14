 what is Git ?
 Free & open source version control system
  --> tools that help to tracks change in code
  
  What is Github?
  website where we host repostories online

  readme.md  -- md -> markdown


  Using Git
  -> Command Line(Most Popular)
  -> IDE / Code Editors (like VSCode)
  -> Graphical User Interface (like GitKraken)

  Configuring Git
  -> git config --global user.name "My Name"
  -> git config --global user.email "someone@email.com"

  Basic Commands
  -> Clone - Cloning a repository on our local machine  : git clone <- some link ->

  -> status - displays the state of the code  : git status

  ![alt text](<Screenshot 2026-12-13 195151.png>)

  # Teacher
  Shradha kapra

  # Student
  Sigma student

  # Basic Commands
  -> add - adds new or changed files in your working directory to the Git staging area.

  -> commit -it is the record of change
        git commit -m "some message"
        
  -> push - upload local repo content to remote repo
        git push origin main
    

    # Basic commands
    -> init -used to create a new repo   : git init
    git remote add origin <- link ->
    git remote -v  (to verify remote)
    git branch (to check branch)
    git branch -M main (to rename branch)
    git push origin main
    git push -u origin main  (u = upstream)

# Git Branches
![alt text](image.png)
![alt text](image-1.png)

# Branch Commands
-> git branch  (to check branch)
-> git branch -M main  (to rename branch)
-> git checkout <- branch name -> (to navigate)
-> git checkout -b <- new branch name -> (to create new branch)
-> git branch -d <- branch name ->  (to delete branch)
->git push -u origin main (u = upstream)


# Merging code
 git diff <- branch name -> (to compare commits, branches, files & more)
 git merge <- branch name-> (to merge 2 branches)
 or
 create a PR

 # Pull Request
 it lets you tell others about changes you've pushed to a branch in a repository on GitHub.

 PR merge is also commit

<<<<<<< HEAD
 new form
=======
  git pull origin main
   used to fetch and download content from a remote repo and immediately update the local repo to match that content.

# Merge Conflicts
 An event that takes place when Git is unable to automatically resolve differences in code between two commits.

 
>>>>>>> feature

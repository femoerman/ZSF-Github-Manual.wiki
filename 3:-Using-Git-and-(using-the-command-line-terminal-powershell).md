* In this section, we will introduce the different operations that can be used to version control project, using Git over the terminal/powershell.
  * Because the Git commands will be mostly identical in all operating systems, we will provide one introduction on the use of Git.
  * **Important: One major difference to be aware though, is the way that the different operating systems hand paths:**
    * **Windows systems use backslash to separate folders, and use the drive letter in combination with ":" to denote the root folder.**
      * **Example: C:\Program Files\Java\jre6\bin**
    * **Unix systems use forward slash to separate folders, and use a starting forward slash to denote a root folder (no starting forward slash means a relative folder).**
      * **Example root folder: /usr/local/bin**
      * **Example relative folder: documents/projectfolder**
    * **Be aware of these differences, as the folders will need to be specified according to your operating system.**
* For these training materials, I will provide the examples on a Windows computer, and therefore use paths following the Windows rules (backslash separators). If for some aspects, Unix code would be different, I will try to provide the equivalent Unix code as well.
* It is recommended, to practice during this introductions, by following the examples, and practicing them on an example repository on your own device.


## 3.1: Creating a new repository

* We will first start, by creating a new repository.
  * A repository is a version controlled project or folder.

* In Git, we can use the command "git init" to create a repository.
* For our example, I will create a new repository in a folder on my data drive, called "Git_repositories".
* To do so, I will first change my working directory in the Powershell/Terminal to this folder.
  * In Windows, this can be done with the command "Set-location", for example in my case, the command was:
```powershell
Set-location D:\Felix_Data\Git_repositories
```
* Note how my folders use underscore (_) rather than spaces. This is intentional, because (especially in Unix systems), spaces in folder names can interrupt system commands. It is therefore always good practice to use folder and file names that do NOT contain any spaces (or special symbols, such as "$", "%", "&").
  * The equivalent code for Unix systems would be "cd location". This could for example look something like:
```terminal
$ cd ~/Documents/Git_repositories
```
* Now that we have set our working directory to the folder where we'll have our version controlled project, we can initiate the repository using the "init" command. We'll call our project "testrepo"
```powershell
git init testrepo
```
* Note, that this has now automatically created a folder called "testrepo" in our Git_repositories folder:

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/3.1_Image6.png]]
* This has also created a .git folder inside the testrepo folder. This folder is however standard set to be invisible. You can still access it however, by adding \.git to the location in your file explorer



## 3.2: Checking the status of your repository

* One can check the status of a Git project, using the "git status" command. To do so, we first need to change our working directory to the repository folder. We can do this with:
```powershell
Set-location testrepo
```
* Note how i don't need to specify the whole directory or root folder: this is because we now refer to the relative folder (testrepo) within the folder where we already are withe Powershell/terminal
  * We can, however, also specify the complete directory, the result would be the same:
```powershell
Set-location D:\Felix_Data\Git_repositories\testrepo
```
* To check the status of our repository, we could then use the following code:
```powershell
git status
```
* This will return some output concerning our repository:

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/3.2_Image7.png]]
* Specifically, it tells us the following information:

  * "On branch master": The branch of a repository is a development line. Standard, a Git repository will come with a "master" branch, which is were you typically will store the main developments in your project. One can however create additional branches, either if multiple people work on it, or if one wants to create a development branch, on which you can work and experiment, without affecting the main branch. This is, for example, very common in software development, where people may be reliant on the software, so you want to ensure you can develop your software, while ensuring that your users have access to a stable version. One can later then merge the changes in this experimental branch in the main branch. Later on, you'll learn how to do so.
  * "No commits yet": Because we have created the repository, but have not yet created any files, nor created a stored version/history of such files (a commit), there is currently nothing yet to display in the history of our project
* Note however that this exact output may differ somewhat, depending on what operating system you use (the example here is from Powershell in Windows, but it will look somewhat different in the Terminal in MacOS or Linux), and depending on what changes you have already made to the files in the repository. So don't be alarmed if you don't get the exact same results as shown above, as long as you get a succesful output of the status of your repository.



## 3.3: Staging a file/files in your repository

* To create a new file, you can either manually create a code or script, and save it in your repository folder, or use terminal/powershell commands to create or move a file to the repository.
* For our example, I will create a empty R-script, to store my analysis, and save it in the "testrepo" folder. This file should now be visible in the folder:

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/3.3_Image8.png]]
* We now want to indicate to Git that this is a file, we want to add to the new version of our project. This can be done with the "git add" command
  * For example, if we want to add the Analysis.R script, we can use the following code:
```powershell
git add Analysis.R
```
* Important: note that adding a file does not yet create a new version of your project. The "add" command, simply indicates to git that this file should be added to the staging area, meaning it will be added to the new version, as soon as it is created ("commit").
  * We will still need to use a different command, to actually create the version.
* If one, however, has made changes or created multiple files, you may not want to add each one individually. For example, I will create two new files, a text file called "data_1.txt", and a second file called "data_2.csv".
* I can now add all files that have been changed to the staging area, using the "git add --all" command. This is basically the same add command, but now with an option enabled (–all), which tells git that all files with changes should be added:
```powershell
git add --all
```


## 3.4: Creating a commit - new version of the project

* Now that we have added some files to the staging area, we will create the first version (commit) of our project.
  * This can be done using the "commit" command
  * Typically, we will also want to save some information about what we have done in such a commit. This is done using the -m option, which allows the user to add a message to the commit. For example here, we will want to add the information that this is the initial commit for our project:
```powershell
git commit -m "Initial commit"
```
* Git will then tell us some information, about the changes it has done to the project with this particular commit:

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/3.4_Image9.png]]
* For example, it shows here that git has created 4 new files in our project folder
* If we now check again on the status of our project, we get some new information:
```powershell
git status
```

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/3.4_Image10.png]]
* It now tells us, that we are still on the master branch, and that our entire project structure (the working tree: the entire folder and subfolders) is clean, and there are no files that have changes, or need to be committed. The current version corresponds perfectly to the state of the files.



## 3.5: Checking the project history/information: log and show

* We may at times want to check the history of changes to our Git repository. This can be done using the "git log" command.
```powershell
git log
```
* This command will return a history of the different versions (commits) of our project, when and by who they were done, and the date/time of the commit:

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/3.5_Image11.png]]
* Several other informations can be seen here:
  * SHA1: Notice that in orange, after commit, the log command returns a long sequence of letters and numbers. This is the SHA1 value, which is used to identify and ensure the integrity of the commit/version. SHA1 is a cryptographic hash function, that takes the files as input, and returns this value as output. Even a single change (bitflip) will change the SHA1 value, meaning that it can be used to check if the files are correct/corresponding to the version. Additionally, it is nearly impossible to invert the stream of information from a hash function: based on the value, it is nearly impossible to recover the contents of the files. Therefore, it also provides a secure method of identifying the commits/versions, without compromising the security of the project content. Other, (even more secure, such as SHA256) hash functions also exist, and can also be used for Git repositories, but usually the SHA1 hash function should suffice.
  * Additionally, we can see that for our commit: HEAD→ master.
    * This means that in the project, the current or active branch that we're working on (HEAD) was changed to the master branch. This is, because we can only change one branch at a time, and if we want to change a different branch, we need to change the HEAD to this branch, to be able to work on it.

* We can also use this information, to gain extra information related to specific versions of a git repository. This can be done using the "git show" command. For example, we can look at specific versions using the following commands.
  * If we want to check out a specific version of  our repository, we can ask Git to show that version, by referencing the SHA1 value, using "git show <commit sha-1>", where <commit sha-1> is replaced by the specific SHA1 value, for example in my case:
```powershell
git show 4fb1693bbef57ac8f85de57c0532c49973aff2db
```

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/3.5_Image12.png]]
* If we want to check out the current HEAD, we can do this as follows:
```powershell
git show HEAD
```

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/3.5_Image13.png]]
* Note that the output is largely the same as above and below, because we so far only have one commit, on the master branch.
* Finally, we can check out a specific branch, using "git show branchname", for example:
```powershell
git show master
```

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/3.5_Image14.png]]



## 3.6: Reverting changes to the code: checkout and revert
* At times, we may want to revert changes we made in our project, for example if we discovered a mistake, or if some or all of our developments turned out to be not productive, or introduced some kind of bug in the code.
  * To demonstrate how to do this, we will first need to create a second version, which we can revert, as we currently only have one commit for our example project. I will therefore add the text "mistake 1" to the data_1.txt file, and "mistake 2" to the data_2.csv file.
  * After adding these lines, I will stage the files, and commit them with the message "Introduced mistakes".
  * I will then also quickly check out the commit, to demonstrate the changes
```powershell
git add --all
got commit -m "Introduced mistakes"
git show HEAD
```

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/3.6_Image15.png]]
* Note how in this case, Git informs us that we have changed, not created files, and that we have added (insertions) lines to those files
* If we now check the history (log) of our project, we will see that there are two different versions:
```powershell
git log
```

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/3.6_Image16.png]]
* To first check a specific version (without actually reverting), we can use the "git checkout <Commit ID>" command, where <Commit ID> should be replaced with the SHA1 value. For example, if I want to check out my initial commit, I can do so using:
```powershell
git checkout 4fb1693bbef57ac8f85de57c0532c49973aff2db
```

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/3.6_Image17.png]]
* Note that Git will give us a warning that we are now in a "detached HEAD state", meaning we are looking at, and potentially making changes to a version which is not the most recent version. We can either discard the changes we make in this state, or you can use it to create a new branch of your project, at this point in the development stage.
* To go back to the most recent stage of the master branch, you can use the "git checkout master" command, which will return the current version to the most recent commit in the master branch. Note that the same is possible also with different branches (git checkout branchname):
```powershell
git checkout master
```

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/3.6_Image18.png]]
* To fully roll back changes our project to a previous version, we can use the "git revert <Commit ID>" command, where <Commit ID> should be replaced with the SHA1 value of the commit that we want to revert. For example, if I want to revert to the initial commit for my project, I can use the following code, to undo the mistakes I introduced in this commit:
```powershell
git revert b03285f353bac7e956d5077a6c7b2341a66121d5
```
* This will open an edit window (within powershell) where you can write a message to store in the revert changes. After adding a message, press ":x!" to close the editor.
* The revert changes have now been staged, but you still need to stage and commit them, to save the new version, with the reverted changes:
```powershell
git add --all
git commit -m "reversed changes"
```

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/3.6_Image19.png]]
* **Important! One should not use this method to try and revert the initial commit, as this may break the repository!****Important! One should not use this method to try and revert the initial commit, as this may break the repository!**



## 3.7: Git object structure, and looking at file changes
* One of the biggest advantages of using Git, is that we can also compare specific version of files with one another, to see the exact changes that have happened in the code.
  * Note that this is only possible for binary (text) files, such as analysis code, .csv and .txt files, etc. For other files (e.g. Word files), this will not work.
* Before we start with comparing file changes, we will briefly discuss how Git works in terms of object structures, and introduce a couple of terms:
  * Our Working Tree is the folder, including all subfolders, files, code, that we are keeping track of in the project. When you first make changes, they are stored in the Working Tree: the files are changed on your computer, but any new files or changes to existing files are not yet stored in the repository.
  * The Index is the space where we stage or add any changes. These are files marked to store in the next version saved in the Repository, but have not yet been saved in the repository. In summary, your index will contain information for each file that has been changed, since the last commit (as well as some information on your filesystem).
  * The repository contains the entire history of the file changes. Whenever we commit, the changed stored in the index will now be saved in the repository. This history stored in the repository is therefore a collection of changes, that had been stored in the index between commits. This information allows us to reconstruct each subsequent change to the project, that has been committed, starting from the initial commit.

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/3.7_Image20.png]]
* Here is a representation of the structure of a repository:

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/3.7_Image21.png]]

* A repository consists of a series of commits (blue), which represent the different versions of the project. Each commit references a single Tree (folder; grey).
* Within each project, a Tree is present, which contains other subfolders and Blobs (objects that store data, usually files).
* Commits can also be marked with specific information, called "Tags". These reference important versions or other relevant information.
  * For example, branch names, such as "master" are tags, but also for example HEAD, which is the tag for the current version. One can also specify own important commits, such as a version (e.g. v2.0), or mark a branch as used for development (e.g. experimental; test; bugfix).



To compare the individual files, we can use the "git diff" code.
* Before we do so, we will make some changes to our files, to create two more commits that we can compare.
  * In a first step, I will add to both data files the following lines
    * Entry 1
    * Entry 2
    * Entry 3
  * In a next step, I will add to the script
    * library(tidyverse)
  * I will then stage and commit the files, using:
```powershell
git add --all
git commit -m "Added new content"
```

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/3.7_Image22.png]]
* Next, I will delete "Entry 2" from data_1.txt, and "Entry 3" from data_2.csv, as well as ad Entry 4 to data:2.csv, and change Entry 1 to Entry 11 in data_2.csv.
* I will then again stage the changes, with:
```powershell
git add --all
```
* Now that we have some different versions of the files, let's compare them. We have several ways of comparing files:
  * Compare the working tree with the Index: "git diff <Filename>", where <Filename> is replaced by the file we want to look at in more detail.
    * This shows us how our current that we are working tree, differs from the changes we have already changed.
    * For example, for data_2.csv, this would be:
```powershell
git diff data_2.csv
```

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/3.7_Image23.png]]
* Here, we can see that we have made several changes, including adding lines (green), removing lines (red), and unchanged lines (white).
* Were we to make some changes to the file, for example add an entry "Entry 5", and rerun the code, a new line will have been added, showing that we made this change:

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/3.7_Image24.png]]

* We can also compare the staged files (in the index) with the committed versions in the repository. This can be done by adding the -staged option to out code.
  * For example, let's stage the changes we made to the data2 file, and compare the index with the repository:
```powershell
git add --all
git diff -staged data_2.csv
```

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/3.7_Image25.png]]
* Given that we've staged all our changes at this point, note that these changes are the same as before, as we now have all these changes stored in the index, but the version in the repository is still the same.
* If we commit the code, and rerun the previous line, we will now no longer get an output, as the versions in the index and the repository are exactly the same:
```powershell
git commit -m "Added entry"
git diff -staged data_2.csv
```

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/3.7_Image26.png]]



* Lastly, we can also compare specific commits. This can be done with the code "git diff <Commit 1> <Commit 2>", where the <Commit 1> and <Commit 2> should be replaced with the SHA1 values of the commits (note that also commit ID's, rather than SHA1 values can be used).
  * Say for example, I want to compare the difference between the first commit and the most recent commit, we can do this as:
```powershell
git diff 4fb1693bbef57ac8f85de57c0532c49973aff2db 4ab23020dff1ba41e9a4c44729be0a2adcafcb93
```

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/3.7_Image27.png]]



## 3.8: Creating and managing branches

### 3.8.1: Git branches

* As previously discussed, Git allows you to create separate branches of a repository
  * Branches represent separate development lines of a repository.
    * At the moment you create a branch, a copy of the project will be made at this particular point of the development.
    * Any changes you make will be only in the currently active branch, whereas the other branch will not be affected.
    * At a later point, you can then potentially merge the branches again, incorporating the changes of one branch into the other branch.
  * Repository branches can be used for several reasons. Here are some common reasons as to why you may want to use branches:
    * You want to create an experimental/working branch, in which you make any changes, while keeping a separate branch with the stable code, that can be accessed by users of the code. This allows you to implement changes that can potentially break the code, or cause bugs, without end-users of the code being affected. When you have finished developing and testing the code in the experimental branch, you can then incorporate the changes in the main branch, so users gain access to the new version.
    * You want to create two separate versions of an original code. For example, you developed some general analysis pipeline, and now want to fine-tune the code for specific projects. You can then create branches for each of the project, while maintaining the original code as a template.
    * You want to have multiple users adapt code in parallel, without interfering with each other. The code of the different parallel development lines can then later be reintegrated in one branch, after both parties have finished their changes.


### 3.8.2: Creating a Git branch

* One can create Git branches using the "git branch <Branch name>" code, where <Branch name> should be replaced by the name/label you want to associate with your branch.
  * For example, for our exercise project, I will create a new branch labelled "experimental", using the following code:
```powershell
git branch experimental
```
* We can then use the "git branch" command, to see a list of all branches, currently associated with out repository.
```powershell
git branch
```
* When we do so, we see that there are now two branches: master, and experimental:

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/3.8.2_Image28.png]]
* Also note, that currently the master branch is still active, indicated here by the green colour and the asterisk next to the branch name
* To switch our active branch to the experimental one, we can use the "git checkout <Branch name>" code, where <Branch name> should be replaced by the name/label of the branch you want to activate. Afterwards, we will again list the branches, to verify that we switched the active branch:
```powershell
git checkout experimental; git branch
```

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/3.8.2_Image29.png]]
* Note that now, the experimental branch is marked green and has the asterisk next to it, indicating that this branch has indeed been activated


### 3.8.3: Managing and merging branches

* Here, we will introduce how to manage branches, especially how to merge content from one branch into another branch.
* Before we can do so, we will first need to make some changes to our experimental branch, before we can merge it into our master branch.
  * To do so, I will open the R-script (Analysis.R), and add a two new lines to it: library("car") and rm(list=ls()).
  * Next, I will stage the changes and commit them:
```powershell
git add --all
git commit -m "Updated R-script"
```
* To see the whole structure of the repository, including changes in all branches, we can use either one of the following lines of code:
```powershell
gitk --all
git log --all --decorate --oneline --graph
```
* The gitk command will open the graphical repository browser, that comes packed with Git:

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/3.8.3_Image30.png]]
* It shows us all the commits that have been made so far, as well as the different branches, and that currently the experimental branch is active.
* The git log command gives a bit simpler information, directly displayed in the terminal/PowerShell:

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/3.8.3_Image31.png]]
* Note here also that our experimental branch has the "HEAD" flag, as this is currently the active branch.
* To merge the changes we have done in the experimental branch, into the master branch, we can use the following steps:
  * First, we will activate our master branch again (git checkout command)
  * Next, we can use the "git merge <Branch name>" command, where <Branch name> should be replaced by the branch name of the source branch (here, experimental), to merge those contents into the active branch.
  * Finally, we can use the gitk -all command, to check the changes to our repository
```powershell
git checkout master
git merge experimental
gitk --all
```

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/3.8.3_Image32.png]]
* Note, that now our master and experimental branch are on the same level, in the graphical repository browser:


[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/3.8.3_Image33.png]]



### 3.8.4: Deleting a branch

* In some cases, we may afterwards want to delete certain branches, that for example have been abandoned/are no longer maintained. This can be done with the "git branch -d <Branch name>" command, where <Branch name> should be replaced by the name of the branch that should be deleted.
* Deleting does not truly delete the information, but makes it invisible in the repository, so the branch can no longer easily be accessed.
  * In our example, we will delete the experimental branch from our repository:
```powershell
git branch -d experimental
gitk --all
```

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/3.8.4_Image34.png]]
* **IMPORTANT: Caution should be taken with deleting branches, as this operation is trickier to reverse (although luckily possible). One should therefore make very certain that a branch should really be deleted, before doing so. If in any doubt, it is better to err on the side of caution, and not delete the branch: if the repository anyway only consists of text files, the branch likely does not add much to the memory, and therefore it is better to leave it as is, if you're uncertain.**



### 3.8.5: Merge conflicts

* At times, it may happen that there are merge conflicts between two branches.
  * For example, if we try to merge two branches, both of which have been changed to create a file with the same name, or the same file has been changed in both branches, this may create a merge conflict, as it will be unclear to git, which version it should use in this case.
* To simulate this problem, I will create a new branch, and then create a new file in both branches.
  * Here, I will create a new branch "experimental_2", and activate this branch:
```powershell
git branch experimental_2
git checkout experimental_2
```
* I will then create a text file called "new_info.txt", and add the text "experimental" on the first line.
  * I will then stage and commit these changes:
```powershell
git add new_info.txt
git commit -m "added experimental new info"
```

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/3.8.5_Image35.png]]
* Next, I will switch to the master branch, and create a file with the same name, now containing the text "master"
```powershell
git checkout master
```
* As before, I will then stage and commit the file:
```powershell
git add new_info.txt
git commit -m "added master new info"
```

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/3.8.5_Image36.png]]
* After creating the new files in both branches, I will try to merge the experimental_2 branch in the master branch:
```powershell
git merge experimental_2
```
* As you can see, this now creates an error, as git does not know which file/version of the file to use during the merge:

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/3.8.5_Image37.png]]
* We can get additional information on the problem, when we use the git merge moreinfo command, and git tells us to resolve the merge conflict, before it can proceed:
```powershell
git merge moreinfo
```

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/3.8.5_Image38.png]]
* To resolve the problems, we have two options:
  * Solution 1: Abort the merge
  * Solution 2: resolve the conflict
* Solution 1: Abort the merge
  * This solution does not truly resolve the conflict, but instead cancels the merge command which has been given. This allows you to manually resolve the conflict in the branches, before reattempting the merge.
  * To cancel a merge, use the following command:
```powershell
git merge abort
```
* Solution 2: Resolve the merge conflict
  * We can resolve a merge conflict, by telling git to add the conflicted files. To get a list of the affected files, we can use the "git status" command:
```powershell
git status
```

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/3.8.5_Image39.png]]
* Here, we can for example see that in our case, the "new_info.txt" file has been changed in both branches.
* We can now use the add and commit commands to resolve the conflict and update the affected file. After doing so, the merge conflict will be resolved:
```powershell
git add new_info.txt
git commit -m "file merger"
git status
```

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/3.8.5_Image40.png]]
* When we open the affected file, it will now contain information of the content present in both versions, that we can manually change:

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/3.8.5_Image41.png]]
* Here, the <<<<<<< indicates the changes in the HEAD (master) branch, >>>>>>> indicates the changes in the experimental_2 branch, and ======= indicates the separation between the two files.



## 3.9: Tags
* As also previously discussed, Tags indicate information about our branches. On example you have already seen is the HEAD tag, which indicates the currently active branch.
* To check the user created tags, we can can use the git tag command. However, as we have not yet created new tags, this will currently return nothing:
```powershell
git tag
```

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/3.9_Image42.png]]
* To create a new tag, we can use the git tag <label> command, where <label> should be replaced with the label name you want to assign.
  * For example, say that our current version of the master branch is the first main version of the code, we may want to label it v1.0, whereas we may want to mark our experimental_2 branch as experimental. We can do so with the following code:
```powershell
git tag v1.0
git checkout experimental_2
git tag experimental
git checkout master
git tag
```

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/3.9_Image43.png]]
* Note how now, there are two tags associated with out repository: v1.0 and experimental.
  * One can also see the tags in the graphical repository browser:
```powershell
gitk --all
```

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/3.9_Image44.png]]
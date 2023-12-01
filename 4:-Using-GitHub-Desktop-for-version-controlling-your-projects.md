* In this section, we'll introduce how to use GitHub Desktop to version control your projects using local or server based repositories.
* This section requires you to have a basic understanding of the terminology related to Git. It is therefore suggested to either go through section 3, or at least study the glossary/cheat sheet linked in 3.13: Further information, to familiarize yourself with the terminology associated with Git.



## 4.1: Setting up GitHub Desktop

* After installing GitHub Desktop on your device, you still need to connect it to your personal or ZHAW GitHub account. 
  * To do so, open GitHub Desktop, and you should see the following screen:

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/4.1_Image55.png]]

* To connect to your personal GitHub account, click on "Sign in to GitHub.com".
  * This will take you to a GitHub login page, where, after logging in, you can automatically connect your account to your local installation of GitHub Desktop.
* To connect to your ZHAW GitHub account, select "Sign in to GitHub Enterprise Server.
  * After indicating that you wish to log into an enterprise account, you'll need to enter the domain name.
    * For ZHAW, this is: https://github.zhaw.ch/.
  * Next, you can log into the server directly using your ZHAW email and password, or click the link to open the login page in your browser.
* Note that you can also connect to both a personal and ZHAW/Enterprise account simultaneously.
  * To do so, first log into one account using the instructions above, and then go to: file → options → accounts.
  * Here, you can now select the other account type (personal or enterprise), and log into it as well, using the same steps as described above.



## 4.2: Creating or opening repositories (init/clone)

* Now that you are logged into one or both accounts, you should see a screen where you can either open existing repositories, or create new repositories:

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/4.2_Image56.png]]
* In the steps below, we will discuss the different options.



### 4.2.1: Create a new repository (init)

* To create a new repository, you can select the third option: "Create a New Repository on your hard drive".
  * This is the equivalent of the "init" command when using command line git.
* If you select this option, a new window will be opened (see below), where you can define the settings of the project:

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/4.2_Image57.png]]
* On this page, you can name your repository write a description, define where it should be stored, whether it should be initiated with a README file (highly recommended), and the type of .gitignore file and License.
  * Note that for version controlling, Git will replace any special characters (e.g. "%", characterswith umlaut; ü) and will replace spaces with "-":

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/4.2_Image58.png]]
* Selecting a License is important when your code will be published openly, and you want to specify the conditions of reuse. For scientific code and/or data stored with GitHub, we highly recommend you to specify a License, to ensure that the product can/cannot be reused, according to the project requirements.
* Selecting a .gitignore template will create a .gitignore file, with commonly ignored filetypes pre-specified, according to the selected project type. For example, when selecting a c++ project, one of the filetypes that will standardly be ignored is executable files (.exe), that may be created when you build/make your code.



### 4.2.2: Opening an online repository (clone)

* To create a local copy of an online repository, you can select the option "Clone a repository from the internet".
  * This is equivalent to using the "clone" command in command line Git.
* When selecting this option, you wil be prompted to select a repository from your personal/enterprise account, or to provide a URL.

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/4.2_Image59.png]]
* Note that URL's will only work for repositories that you have access too, not private repositories.
* You can then select the folder where the repository should be stored, and the repository will be downloaded there, and opened in GitHub Desktop.



### 4.2.3: Opening a local repository

* To open a locally stored repository, select the option "Add an existing repository from your hard drive".
  * This is equivalent to setting your active directory in the terminal/PowerShell to the project folder, so you can use Git command line code.
* You will then be asked to specify the folder where the repository is stored (i.e. the main repository folder, containing all its content):

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/4.2_Image60.png]]



## 4.3: Overview of repository page

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/4.3_Image61.png]]
* On this page, we'll introduce the layout of the Repository Page
* On the top panel, we can change the currently opened repository ("Current repository"), which branch of the repository we're looking at "Current branch"), and we can "Fetch" the repository ("Fetch origin")

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/4.3_Image62.png]]
* Fetch origin means ensuring that our repository is up to date: if the online repository has been changed since we last worked on the project, our local version will be behind in the repository history. By fetching, we can compare the local version with the online version. Should the local version be behind, we can update our local version by downloading the new commits ("pull"). This will be indicated in GitHub Desktop, through a blue box telling us we should do this, and by showing a new "Pull origin" button:

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/4.3_Image63.png]]
* On the left side of the panel, we see a panel with two tabs: "Changes" and "History":
  * Changes shows us the files we have changed since last staging or committing the repository. As you can see, currently nothing is displayed here, as we have not yet made changes to the repository since opening it. Because of that, the right side of the screen shows a panel with links to open the repository in the external code/text editor, in the file explorer, or in the online repository (browser). As soon as we would make some edits to our project/files, those edits will appear instead on this panel (see next pages in this introduction material).

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/4.3_Image63.2.png]]
* History shows all the commits that have been made to the repository, since it first was created. It will show on the left side, the commit, who made it and when. On the right side, it will show the changes that have been made to each of the files in those commits:

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/4.3_Image64.png]]



## 4.4: Making and committing changes to a repository

* Now that we have introduced the layout of the repository page in GitHub desktop, we can make some edits to our test repository, and commit them.
  * For this exercise, I will add "Entry 7" to data_1.txt, I will replace "Entry 4" with "Entry 8" in data_2.csv, I will delete library("car") from the Analysis.R file, and I will delete the new_info.txt file. Additionally, because I opened my R script in Rstudio, it automatically also generated an Rhistory file. We will add this to the .gitignore folder later, but for the moment, I will leave it in to show it in GitHub Desktop.
  * As you can see in the image below, GitHub Desktop displays that there have been changes to five files in our repository:

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/4.4_Image65.png]]

* The .Rhistory file has been created (indicated by the green plus).
* The Analysis.R, data_1.txt, and data_2.csv files have been modified (indicated by the yellow dot).
* The new_info.txt file has been deleted (indicated by the red minus).
* I can see the specific changes I made to each file on the right panel, if I click on that file. For example, if I select data_1.txt, I see the following:

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/4.4_Image66.png]]
* This shows us, that we have appended the Entry 7 at the end of the file.
* Before we commit these changes, we do want to indicate that the Rhistory file should not be included, so we'll add .Rhistory to our .gitignore file.
  * After doing so, our .Rhistory file does no longer appear in GitHub Desktop, but out .gitignore file does appear among those files that have been edited:

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/4.4_Image67.png]]
* Now that we have made those changes, we want to commit them.
  * To do so, we have to write a summary of the changes, and can (optional) include a more detailed description of the changes, after which we can press the "commit to master" button. Note that this button will have a different name, if you're working on a different branch (e.g. "Commit to experimental", if you're working on a branch called experimental.
* Committing the changes does however only change the local repository, not the online one. This can also be seen, if you go the history tab:
  * Here, an upwards arrow is now present next to the latest commit, indicating that we still need to upload (push) the changes to the online repository:

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/4.4_Image68.png]]
* You may also have noticed, that a new button has also appeared at the top of the window: push origin:

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/4.4_Image69.png]]
* This button can be used to upload our changes to the online repository. After clicking it, we can see that the upwards arrow has disappeared, and we are no longer ahead in the commits history compared to the central repository:

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/4.4_Image70.png]]



## 4.5: Reverting and amending commits

* Similar as with the command line Git code, we can revert the changes we did in certain commits, or amend the contents of commits.
* Here, we'll introduce how to do both operations using GitHub Desktop.

### 4.5.1: Reverting commits

* To revert commits, navigate to the history tab. The find the commit you wish to reverse, right click on it, and select "Revert changes made in commit".
  * This will immediately create a new commit, undoing those changes.
  * Then, you can simply push the changes to the online repository:

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/4.5_Image71.png]]


### 4.5.2: Amending commits

* Similar as to reverting, to amend a commit, navigate to the history tab, find the relevant commit, right click on it, and select "Amend commit" (this corresponds to the rebase command when using command line Git code).
  * By amending the commit, you can change the summary message and description of the changes:

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/4.5_Image72.png]]
* Note that GitHub Desktop will create a warning, saying that if done, this operation will force push (basically overwrite) the online repository, thus changing the version control history.
* Unless truly necessary, it is better to avoid amending commits!



## 4.6: Branch operations

* Just as with the command line code, we can use GitHub Desktop to create, switch, merge, and delete branches. On this page, we'll explain how to do each of those operations.


### 4.6.1: Creating a new branch

* To create a new branch, click on "branch" at the top of the page, and then select "new branch".
  * This will open a pop-up window where you can name the new branch. In this case, I will create a new branch called "test_branch".

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/4.6_Image73.png]]
* 
After creating the branch, it will only be present locally on the machine, not on the online repository. To also push the branch to the online repository, click "Publish branch" in the new blue box that has appeared in the right side of the screen:

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/4.6_Image74.png]]


### 4.6.2: Switching branches

* Now that we have created the test_branch, we automatically switched to it, but we can switch back to other branches, by clicking on "Current branch", and then selecting the preferred branch:

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/4.6_Image75.png]]


### 4.6.3: Comparing and merging branches
* We'll now introduce how to merge changes from one branch into another branch.
  * To do, we'll first change the test_branch, by adding "Entry 9" to the data_1.txt file.
  * After making the change, commit it and push it to the online repository.
* After doing so, switch to the master branch, and we'll compare it with test_branch:
  * This can be done by clicking Branch (at the top of the screen) → compare to branch, and then selecting the test_repo branch.
  * This will show us that our master branch is behind the test_branch, and show the difference in the files (in this instance just data_1.txt):

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/4.6_Image76.png]]
* To merge the test_branch into our master branch, we can immediately from here click on "Create a merge commit" (bottom left).
  * Now, our branches are identical, and the only thing that remains is to push the changes to the online repository, using "Push to origin".


### 4.6.4: Resolving merge conflicts

* As we did in the command line introduction, we'll first create a new file that differs in both repository branches, to create a merge conflict.
  * Specifically, I will create a file "newfile.txt" in both branches, once containing "variant master" and once "variant test"., and then commit and push the changes for both branches.
* Then, we'll switch back to the master branch, and compare the branches again:

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/4.6_Image77.png]]

* Note that in this case, we are both ahead and behind, for the same file, creating a conflict.
* To merge the branches, click on "Create a merge commit".
  * This will open a pop-up window, warning you of the conflict, and asking you to resolve the conflict using command line code or manually using your text editor. Note that the file looks similar as in the case of the command line example

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/4.6_Image78.png]]
* In this case, we'll adapt the file to keep both variants, before committing:

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/4.6_Image79.png]]
* Note that after we've done these changes, GitHub Desktop will tell, us, there is no conflict remaining, and we can continue with the commit:

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/4.6_Image79.2.png]]
* We can then commit and push the changes


### 4.6.5: Deleting branches

* To delete a branch, we can simply switch to it, and then select "Branch at the top of the page, and then click on "Delete".
  * I will do so here with the test_branch, this will open a pop-up window, asking us to confirm, and to ask if we want to remove the branch on the remote repository as well (which in this case, we will do):

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/4.6_Image80.png]]


### 4.6.6: Pull requests

* As you may have noticed, when we had the test branch open, there was an extra blue box present, asking us if we want to create a "pull request": this is to indicate that this branch is ahead of your main (in our case master) branch.

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/4.6_Image81.png]]

* It is basically a feature that facilitates merging, where you can create a pull request when you for example have completed a new feature in the experimental branch, that you want to incorporate in the main/master branch.
  * When you click this button, it will show you the changes that have been implemented, relative to the master branch, and merge them by creating the request.

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/4.6_Image82.png]]
* In this case, the merging will happen automatically, as both branches are part of the same repository, owned by you. Pull requests can also be used in combination with forks (see later; basically creating copies of a repository for different users). In this case, the pull request will ask to merge the changes of one repository into the other one, but the merge will need to be accepted by the owner of the other repository.
* When requested, this will open up a window in your browser, going to GitHub, where you can complete the merge request:

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/4.6_Image83.png]]



## 4.7: Creating forks

* Aside from creating a local copy of your repository (cloning), you can also create a separate version of a repository (a fork).
  * Forking works both for your own repositories, as well as to create a version from a repository you don't have writing access to (e.g. someone else's publicly published code) that you can york on and use.
  * **IMPORTANT:** When creating a fork from someone else's repository, be sure to check the license they have included with their code. Depending on the license, you may/have to:
    * Reference them/the source of the code.
    * Be limited in the type of use for their code (e.g. no commercial use).
    * Have to request explicit permission from the original authors.
    * Be free to use the code for anything.
    * ...
* In the next steps, we will introduce how to create a fork in GitHub and GitHub Desktop.


### 4.7.1: Creating a fork on GitHub:

* To create a fork from GitHub, navigate to the webpage of the repository that you want to create a copy from.
  * In the top right corner, you will find a series of buttons, including one labelled "Fork":

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/4.7_Image84.png]]
* Click on the "Fork" button, and this will lead you to a page where you can set the name you want the fork to have, the description, and whether you only wish to copy the main/master branch in your fork, or also the other branches:

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/4.7_Image85.png]]
* After specifying the settings of your fork, click "Create fork", and the forked repository will be made on your GitHub account.

### 4.7.2: Creating a fork on GitHub Desktop

* To create a fork on GitHub Desktop, follow the same instructions as for cloning a repository, now specifying for example the URL of the repository you wish to fork.
* If you do not have writing access to the repository, GitHub Desktop will prompt you to create a fork, and what the fork will be used for:

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/4.7_Image86.png]]

* Select the first option if you are planning to contribute to the development of the main package/repository.
* Select the second option if you simply aim to use the repository for your own work.
* These settings can also be defined/changed, by navigating to Repository → Repository settings → Fork behaviour:

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/4.7_Image87.png]]
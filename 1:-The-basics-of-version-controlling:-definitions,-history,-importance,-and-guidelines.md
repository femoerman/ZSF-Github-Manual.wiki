## 1.1: What are version controlling, Git, and GitHub

**What is version controlling?**

* Version controlling is a method of **managing files, data, or code**, in which changes to the files are tracked and stored.
* Version control has its history in software development, with the first version control systems developed as early as in the 60's, to manage the development of software code. These days, version control is standard used in practically all software development, where one or multiple people in a team need to collaboratively develop code, often over long times.
* It is, however, also strongly recommended to use in any other case, such as management of research code (e.g. scientific programs; analysis code) or even some types of research data, to foster good practices related to management of analysis code and/or research data, and to facilitate publication of research projects according to ORD principles. Using version controlling can help making your research more reproducible.
* In essence, version controlled files are **stored as snapshots** at different timepoints.
* This allows users to store the changes they made to the files, and easily compare the different versions of their files, and potentially revert to previous stages, undoing some or all of the changes done to the files.
* The version controlled files will track not only the changes themselves, but also the author of the changes, and the time/date stamp of when the changes were implemented. For example, if you click on the following [link](https://github.com/femoerman/testrepo/commits/master), you'll see the list of changes that were made for a test repository, listing the name of the person who made the changes (femoerman), as well as the time/date stamp the change was done.
* Additionally, many version control systems ask users to input some text concerning the nature of the implemented changes. By storing a summary of the changes here, it is also easy to keep track of what changes have been implemented at what time.


**What is git?**
* Git is a very commonly used version control system, to version control files **locally on a computer**.
* Git was originally developed in 2005, by Linus Torvalds, the software developer behind Linux, as a version control system for Linux-based computers.
  * The idea behind the development of Git was to ensure that Linux systems had a way to manage the version controlling of the Linux kernel, that was both fast to use, very secure to avoid corruption or malicious practices, and included a locally stored repository that contained a complete record of all stored file changes, locally on each device (computer).
* Since then, Git has become one of the most commonly used systems for locally managing version control of files, and is **available on** many operating systems, including **Linux, Mac, and Windows**.
  * Most Unix based computers (Linux and Mac), will come standard with an installation of Git built-in. While not typically the case for Windows, Git can easily be installed on Windows systems as well. Installation instructions for all systems will be discussed in one of the following pages of this course.
* Git manages version control through **system commands**, where the terminal of your operating system can be used to give Git commands to for example store new versions of your files, revert to older versions, etc.
  * We will provide an introduction to system commands for using Git in the different operating systems in this material.
  * There do however also exist **Graphical User Interfaces (GUIs)** to facilitate using Git, without having to use the terminal or code. Examples of such GUIs are **GitHub Desktop**, Gitkraken, Gitsource, but many other GUIs exist (see an extended list here: https://git-scm.com/downloads/guis). Because ZHAW supports Github Desktop via the software center, we will give an introduction to this system here, alongside the code-based introduction to Git.


**What is GitHub?**
* GitHub is a system to version control your files, code, or data, not only locally, but by **storing the repository / backing up the different versions on a server**.
  * GitHub uses Git as its base, but keeps the main repository stored on its server. Users can copy ("clone") the repository to their computer, so they can locally work with the data and code, but then also save or back up ("push") the changes to the server.
  * This is **especially useful for collaborative projects**, where multiple people will need access or work on the same project:
    * GitHub can help users to work independently on the same project or even the same files, without interfering with each other.
    * Users can even work in parallel copies or versions of the same project ("branches"; "forks"), that can stay separate or be merged together at a later point.
* GitHub is not the only such service: other systems to manage version control via server-based repositories exist, including GitLab, BitBucket, Jira. We discuss in these materials GiHub, as ZHAW has a dedicated GitHub space available for researchers to use.



## 1.2: When and how to use Git/GitHub: Guidelines
**Version controlling different file types**
* In principle, Git and GitHub can be used to version control any file, type, **however**, the primary function of Git is version controlling text-based files.
  * This includes text based files, such as files that contain code that someone has written (for example python scripts (.py), R scripts (.R), c++ scripts (.cpp)), and text based data files that are used by such code (for example comma separated files (.csv) or tab delimited data files (.txt)).
* While it is in principle possible to version control other file types (e.g. image files, excel files, movie files, pdf files, word files), this is not recommended, especially if those files will change often.
* To understand why, it is important to **how Git deals with different file types, when version controlling**:
  * **Text-based files**, are compared line by line, and the changes in one version compared to the other are stored in a new version.
    * Say for example that you have an analysis script with which you analyze your data, and the whole script is about 400 lines of code long. After saving your file and making a snapshot with Git, you later decide to change some small details in your script, and change two lines of code, Git will change this change to the code (i.e. the two lines), rather than the entire file.
    * This means that only little storage space is needed to save the changes.
    * Additionally, because the files are directly compared, Git can also show you what exact changes have been made (i.e. which lines of code have been changed), making it easy to keep track of which changes happened at which point of the analysis process.
  * **Non-text-based files** can not easily be compared line by line, such as the text-based files. therefore, the file is version controlled by saving another copy of the file.
    * Say for example that you have the same code as in the previous example stored into a word file (400 lines of code), and you make two changes in the code, and save it in a new snapshot, you will effectively have stored two word files, effectively doubling the amount of storage space needed for the one file, even though you only did a small change in the code.
    * Additionally, because non-text-based files are not compared, you can not easily discover what changes happened at what time of the analysis process. This means, that it is harder to revert changes, and may require to manually go through the files to find which versions of the files contain the right version of the code.
* Therefore, **Git should primarily be used for version controlling text-based files**. This does however not mean that no non-text-based files can ever be present. There are for example two cases where you could consider to store non-text-based files in the same project folder that is version controlled:
  * If the file is essential for the project, but will not change during the entire process: in this case, only a single version of the file will be stored, as no changes will need to be saved. It is still not ideal, but will at least not inflate the storage needs of your version controlled files too much.
  * Sometimes, your project folder may contain output files (for example when your analysis generates graphs that are stored as images or pdf files), that you do not necessarily want version controlled, but still want to have handy. Git has a way of dealing with such files that are present but should be ignored, using something called a .gitignore file. This can exclude specific files or folders from the version controlling, and we will introduce this in more detail later in these materials.


**When to use version controlling**
* Generally, it is advised to use some form of version controlling, to keep your own files or code save, and to easily be able to keep a record and potentially revert your code. The exact method you may want to use depends on the exact goals you have.
* **Case 1**: You want to version control your own files for a project you just work on, using a single computer:
  * In this case, you can simply use a localized version of git, either over the command line or using a GUI, to version control your files locally. This allows you to keep the version controlled of your project on your own hard drive, and easily revert back to previous versions if you need to.
  * Important, while this allows you to version control your files, it is NOT a substitute for backups: if for example your hard drive would break, all versions of the project are still lost. Therefore it is highly recommended to either make sure the data is still being backed up, either on an external storage device, or a secure server based solution (e.g. Switchdrive).
  * Alternatively, you can also use a server based Git service, such as GitHub to back up your project to an online server (using private repositories). That way, you can keep your code or data hidden and secure, while still ensuring that there is a remote backup, protecting you from data loss.
  * Using the server-based method also has advantages, for when you want to publish your project at the end, as one can simply change the project to public on GitHub, at the time that one wants to make the code or files available.
* **Case 2**: You want to work on a personal project (i.e. you are the only one working on the project).
  * When you often work on different devices (e.g. an office computer and a laptop), the best solution is to use a serves based Git service, such as GitHub.
  * This allows you to save ("push") the version you worked on with one device to the server, whenever you finish working on it.
  * Whenever you would start working on the different device, you can then fetch ("pull") the files from the server, so you can continue working with the up to date files.
* **Case 3**: You want to work on a collaborative project, where multiple people contribute to the same or different versions of the project/code.
  * When you work on a project (for example program code), on which multiple team members or collaborators work, using a server based version control system is the most practical solution.
  * This allows you to work on the same version, where you can later merge everyone's work, or different versions, with relative ease
    * For example, you can make a single project, in which you decide that one person changes a first block of the code, and the other person changes a second block of the code. You can create different development copies ("branches"), that the two people work on independently, and then later merge this branches back into one, so that all changes end up in the same version.
  * One can also create two completely independent copies of the project ("forks"), that two teams can work on independently.
    * For example, this can be used after a team has developed a more general code for an analysis, and then two other teams want to adapt the code to make the code more specific to their work. They can then create a copy ("fork") of the project, that they can adapt, without altering the original project.
* Each of these approaches will also be explained in more detail, later in these training material.
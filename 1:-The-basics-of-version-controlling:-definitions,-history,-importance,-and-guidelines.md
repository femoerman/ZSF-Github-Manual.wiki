## 1.1: What are version controlling, Git, and GitHub

**What is version controlling?**

* Version controlling is a method of managing files, data, or code, in which changes to the files are tracked and stored.
* Version control has its history in software development, with the first version control systems developed as early as in the 60's, to manage the development of software code. These days, version control is standard used in practically all software development, where one or multiple people in a team need to collaboratively develop code, often over long times.
* It is, however, also strongly recommended to use in any other case, such as management of research code (e.g. scientific programs; analysis code) or even some types of research data, to foster good practices related to management of analysis code and/or research data, and to facilitate publication of research projects according to ORD principles. Using version controlling can help making your research more reproducible.
* In essence, version controlled files are stored as snapshots at different timepoints.
* This allows users to store the changes they made to the files, and easily compare the different versions of their files, and potentially revert to previous stages, undoing some or all of the changes done to the files.
* The version controlled files will track not only the changes themselves, but also the author of the changes, and the time/date stamp of when the changes were implemented. For example, if you click on the following [link](https://github.com/femoerman/testrepo/commits/master), you'll see the list of changes that were made for a test repository, listing the name of the person who made the changes (femoerman), as well as the time/date stamp the change was done.
* Additionally, many version control systems ask users to input some text concerning the nature of the implemented changes. By storing a summary of the changes here, it is also easy to keep track of what changes have been implemented at what time.


**What is git?**
* Git is a very commonly used version control system, to version control files locally on a computer.
* Git was originally developed in 2005, by Linus Torvalds, the software developer behind Linux, as a version control system for Linux-based computers.
  * The idea behind the development of Git was to ensure that Linux systems had a way to manage the version controlling of the Linux kernel, that was both fast to use, very secure to avoid corruption or malicious practices, and included a locally stored repository that contained a complete record of all stored file changes, locally on each device (computer).
* Since then, Git has become one of the most commonly used systems for locally managing version control of files, and is available on many operating systems, including Linux, Mac, and Windows.
  * Most Unix based computers (Linux and Mac), will come standard with an installation of Git built-in. While not typically the case for Windows, Git can easily be installed on Windows systems as well. Installation instructions for all systems will be discussed in one of the following pages of this course.
* Git manages version control through system commands, where the terminal of your operating system can be used to give Git commands to for example store new versions of your files, revert to older versions, etc.
  * We will provide an introduction to system commands for using Git in the different operating systems in this material.
  * There do however also exist Graphical User Interfaces (GUIs) to facilitate using Git, without having to use the terminal or code. Examples of such GUIs are GitHub Desktop, Gitkraken, Gitsource, but many other GUIs exist (see an extended list here: https://git-scm.com/downloads/guis). Because ZHAW supports Github Desktop via the software center, we will give an introduction to this system here, alongside the code-based introduction to Git.
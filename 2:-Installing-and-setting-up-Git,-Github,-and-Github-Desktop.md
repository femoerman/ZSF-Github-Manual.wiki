* Before you can start using version control for your projects, you'll need to ensure that:
  1. Git is installed on your device and configured.
  1. You have a GitHub account you can use when using Github to use Server-based version controlling.
  1. In case you prefer to use a GUI for version control, you have a Git Gui such as Github Desktop installed on your device, and configured.

* These materials will guide you through the installation and configuration steps, for different operating systems (Windows, Linux, Mac).


## 2.1: Installing and configuring Git
### 2.1.1: Installation on Windows computers
* Git will not be standard installed on Windows systems, but may be installed by your system administrator, in case of a work device, or by yourself on a personal device.
* If not already installed, you can install Git in two ways, depending on how you aim to use it:

  * If you plan to use Git in combination with GitHub Desktop, you can simply install GitHub Desktop, and the latest stable version of Git will be installed along GitHub Desktop
    * For instructions on installing GitGub Desktop, see the section 2.2.
  * If you plan to use Git over the command line (terminal), you can install the latest version of Git for Windows.
  * On ZHAW devices, Git may already be installed, but if not, or installing Git on a personal device, you can follow these instructions:
    * Navigate to [https://gitforwindows.org/](https://gitforwindows.org/), download the installer, and run it.

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/2.2.1_Image1.png]]

    * Usually, you can keep all default settings (unless there are some specific settings you need to configure for your project/system).
    * After the installer has finished, git should be available to use from the command line, or any third party applications (e.g. Git Gui's) on your system.

  * To verify the installation, open command prompt/terminal, and run the command "git --version". If installed, the command should tell you your currently installed version of Git.
[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/2.2.1_Image2.png]]

  * Note however that depending on your operating system for ZHAW-workstations (typically for Unix based operating systemssuch as Mac or Linux)  you may need to use the command "sudo git --version", which may require additional user rights. If this is the case, you may need to contact the servicedesk, or defer to simply checking the installation status using the software center and the Graphical User Interface (see also 2.2: Installing GitHub Desktop)


### 2.1.2: Installation on Linux computers
* In all likelihood, Git will already be installed on your system.

  * To verify if there is a Git installation, open your terminal, and run "git --version". If installed, the command should tell you your currently installed version of Git.
  * If not installed, the following commands can be used (entered in the terminal) to install Git on your Linux computer:

    * For Ubuntu/Debian, run the following code:
## Below is a codeblock with powershell syntax highlighting
```terminal
$ sudo apt-get update
$ sudo apt-get install git
```
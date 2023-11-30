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
```terminal
$ sudo apt-get update
$ sudo apt-get install git
```

* For Fedora, run the following code in the terminal:
```terminal
$ sudo yum install git
```


### 2.1.3: Installation on Mac computers
* Similarly as for Linux machines, most Mac computers will come pre-installed with a version of git.

  * To verify if there is a Git installation, open your terminal, and run "git --version". If installed, the command should tell you your currently installed version of Git.

  * If not installed, the following command can be used (entered in the terminal) to install Git on your Mac, using Homebrew:
```terminal
$ brew install git
```


### 2.1.4: Configuring Git
* After installing Git, you still need to configure your username and email. These commands are the same for all operating systems, and need to be entered in the Command prompt (Windows) or terminal (Linux, Mac, or Windows).
* Adapt the following code block, to include your own name and email address:
```terminal
$ git config --global user.name "Name Lastname"
$ git config --global user.email "example@zhaw.ch"
```


## 2.2: Installing GitHub Desktop
* In case you prefer to use a graphical user interface for using Git, you can install GitHub Desktop. We here provide instructions to do so on different devices.


### 2.2.1: Installing GitHub Desktop on ZHAW devices.
* GitHub Desktop can be installed directly from the ZHAW software center.

  * Simply open the Softwarecenter, and search for an app called "Connect" by GitHub.
  * Click the app, and press "Install" to install it on your device.

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/2.2.1_Image3.png]]

  * GitHub Desktop should now be installed on your device.


### 2.2.2: Installing GitHub Desktop on a personal Windows device or a Mac device
* To install GitHub Desktop on other Windows devices or Mac devices, navigate to https://desktop.github.com/, download the installer for your system and execute it, using the standard settings.

  * Note that, if Git was not yet installed on your decide, it should now be installed alongside GitHub Desktop.


### 2.2.3: Installing GitHub Desktop on Linux devices
* Currently, no official release exists for Linux devices, but due to the open source nature of GitHub Desktop, a Linux version has been made available by community developers, and can be installed.
* For Ubuntu/Debian systems:
  * The community version can be installed via Flatpak. Execute the following commands in the Terminal:
  * First ensure that Flatpak is installed:
```terminal
$ sudo apt install flatpak
```

  * Add the Flathub repository to Flatpak, and reboot your system:
```terminal
$ flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
$ sudo reboot
```

  * Finally, install GitHub Desktop from the community version:
```terminal
$ flatpak install -y flathub io.github.shiftey.Desktop
```
* For Fedora systems:
  * One can install the community version of GitHub Desktop, by running the code below. This will 1) update your packages, 2) add the repository for GitHub Desktop community version, 3) install the GitHub Desktop community version:
```terminal
$ sudo dnf update
$ sudo rpm --import https://mirror.mwt.me/shiftkey-desktop/gpgkey
$ sudo sh -c 'echo -e "[mwt-packages]\nname=GitHub Desktop\nbaseurl=https://mirror.mwt.me/shiftkey-desktop/rpm\nenabled=1\ngpgcheck=1\nrepo_gpgcheck=1\ngpgkey=https://mirror.mwt.me/shiftkey-desktop/gpgkey" > /etc/yum.repos.d/mwt-packages.repo'
$ sudo dnf update
$ sudo dnf install github-desktop
```


## 2.3: Setting up a personal or ZHAW GitHub account

* In case you want to use server-based version control, you'll need an account and login for that service.
* Here, we will show how to set up both a personal GitHub account, and your account for the ZHAW GitHub server.


### 2.3.1: Setting up a personal GitHub account

* Navigate to [www.github.com](http://www.github.com/), and click "sign up".
* Follow the sign-up instructions, providing your personal email-address or ZHAW email-address, a password, and a username:

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/2.3.1_Image4.png]]

* You will be sent a verification email with a login-code.
* After verifying your account, you can select whether you are a student or teacher. If you are, you can select this option and apply for a student/teacher package, which will give you access to additional benefits and software.
  * To do so, you will need to verify your status as either student or teaching staff, using your ZHAW email
  * For more information on student packages, see : [https://education.github.com/pack](https://education.github.com/pack)
  * For more information on the teachers package, see: [https://education.github.com/teachers](https://education.github.com/teachers)
* You should now have created your personal GitHub account. We do however recommend you to activate two-factor authentication, to ensure the safety of your account.
  * To do so, navigate to your account → Settings → Passwords and Authentication, and there activate the two factor authentication.


### 2.3.2: Setting up your ZHAW GitHub account

* To set up your ZHAW GitHub account, navigate to https://github.zhaw.ch/.
  * You will be prompted to log in using your ZHAW credentials

[[https://github.com/femoerman/ZSF-Github-Manual/blob/main/Images/2.3.2_Image5.png]]

  * After logging in for the first time, you should have access to your ZHAW GitHub account.
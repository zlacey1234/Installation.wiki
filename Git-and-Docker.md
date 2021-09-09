# Git

## Git Installation (Windows)
If your computer is running Windows, it is recommended to use Git from Windows instead of from a Linux virtual machine or docker image.  The primary reason for this is to keep your configuration safe in your main OS - so you don't have to worry about configuring within virtual machines or containers.

Download Git and install Git from here.
* [https://git-scm.com/download/](https://git-scm.com/download/)

## Git Installation (Linux)

```
sudo apt install git-all
```

***
## Git Configuration
Do the following to configure Git.

_**NOTE:** If running on Windows, you can use **Git Bash**, or **Git CMD** to run these commands._

### General Configuration
```
$ git config --global user.name "Zachary Lacey"              # Use your first name and last name in place of 'Zachary Lacey'
$ git config --global user.email "zlacey1234@gmail.com"      # Use your own email address in place of 'zlacey1234@gmail.com'
```

### Disable Automatic Add of Carriage Return
On Windows, Git may automatically add carriage returns to text files on checkout.  The idea behind this is that Windows natively uses both a Carraige Return `<CR>` and `<LF>` for new lines in text files.  While Notepad doesn't properly handle Unix (Linux) formatted text files, most text editors and IDEs do handle them fine.  Automatically adding `<CR>` causes problems, particularly with shell scripts. 

To make sure Git does not automatically add `<CR>` to line endings, set the following:
```
$ git config --global core.autocrlf false
```

### Automatic Login
To prevent Git from asking for a password every time, you can use a credential helper. 

_Windows:_ This is a good option as it doesn't store the password in plain text.
```
$ git config --global credential.helper wincred
```

_Linux:_  Warning: This stores your password in plain text.  Do not do this if you share the computer with someone else.
```
$ git config --global credential.helper store
```


***

# Docker Container

## Docker Setup (Windows)
**_Note: As of August 31, 2021, Docker Desktop on Windows is not free for commercial use. Check [https://www.docker.com/pricing/faq](https://www.docker.com/pricing/faq)_** (especially if you are part of a large company or plan to use Docker Desktop for commercial use)

Before downloading and installing Docker for Windows, you should first enable some required features.
* Start: **Programs and Features**
* **Turn Windows Features on or off**
* **[x] Hyper-V**
* **[x] Virtual Machine Platform**
* **[x] Windows Subsystem for Linux**
* Click **OK**

Follow these prompts to complete the prerequisite setup. 

### Docker Desktop Installer
Download the **Docker Desktop Installer** from here: [https://www.docker.com/get-started](https://www.docker.com/get-started)

After the installer file has been downloaded, right-click and select **Run as Administrator**. You will see some confirmation messages as you go along. Click **Yes** or **OK** to proceed with the installation. 

When installing, **DO NOT CHOOSE WSL 2**.
* WSL 2 is said to provide better performance, but it suffers from very bad performance when sharing Windows filesystems (C:) with containers.  Since this type of file sharing is essential for our development workflows, you'll be happier using the legacy Hyper-V backend over WSL 2.
* WSL 2 has been known to causes compatibility problems with VirtualBox ([https://github.com/MicrosoftDocs/WSL/issues/798](https://github.com/MicrosoftDocs/WSL/issues/798))

### Configure Docker Desktop
After running the installer for Docker Desktop, you'll have a Docker Desktop application that you can use to configure Docker.
* Click the **_Settings (gear)_** icon in the top menu.

#### **General**
* **[ ] Use the WSL 2 based engine.** _Make sure this is **unchecked**._ If it is checked, uncheck it, then click *Apply and Restart*

#### **Resources**
* Click **Resources**
   * **ADVANCED** 
      * Here you may want to increase the amount of **Memory**, or the **Disk image size**.  If you are working with rather large images, you probably should increase the disk image size.
   * **FILE SHARING**
      * Share the **C:** drive

#### **Docker Engine**
In the Docker Engine configuration, we need to add our Git server to the list of insecure-registries.
* In the Settings menu, select: **Docker Engine**
* Set the value of "insecure-registries" as follows.

```
...
"insecure-registries": ["<registry:port>"],
...
```

* Click **Apply & Restart**

### Container Registry Verification (Windows)
...


## Docker Setup (Linux)
To verify that you have docker installed, do the following:
```
$ docker --version
```

### Install Docker (Linux)
To install Docker on Ubuntu, do the following: 

   _Note: For other operating systems, see: [https://docs.docker.com/engine/install/](https://docs.docker.com/engine/install/)_

```
$ curl -fsSL https://get.docker.com -o get-docker.sh
$ sudo sh get-docker.sh
$ sudo usermod -aG docker $(whoami)
```

After performing the above steps, you will need to logout and back in again in order for your user account have 'docker' group access.

After logging back in verify that your user account is now a member of the 'docker' group.
```
$ groups
... ... ... docker
```

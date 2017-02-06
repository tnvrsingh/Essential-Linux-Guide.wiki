There are 2 ways to install software packages on Ubuntu:

### 1. From the Internet

Installing applications in your favorite Linux Distro is pretty simple but before we do that, you need to know what a repository (repo) is.

According to Wikipedia, 
> A software repository is a storage location from which software packages may be retrieved and installed on a computer.

Ubuntu (and some other Distros) comes pre-configured with some software repositories from where you can install applications. 

If some software isn't hosted (stored) on the default software repositories, you can always add one (a Google search will be helpful when you encounter such a situation).

If you're installing for the first time on your system or just added a new repo, you should run this command:
>sudo apt-get update

Then you can install any software that's in the repository by entering:
>sudo apt-get install software_name

Example to install vlc:
>sudo apt-get install vlc

**Note**: On entering either of these commands you will be asked to enter the root password. You will not be able to install anything till you enter it.

**EXPLORE**:

Readers are encouraged to search on how to add a software repository. 
For example you will need to add a repository (PPA) to install Sublime Text (a text editor)

### 2. From a package file

If you've downloaded a .deb file from the internet, it can be used to install the software.

First, cd to the location where the file is. For this example, its in the downloads folder:

>cd Downloads

Then to install the package we'll use the _dpkg_ command:

>sudo dpkg –i filename.deb

3. Install packages from a tarball

Readers are encouraged to research and find a solution when they encounter such a situation.
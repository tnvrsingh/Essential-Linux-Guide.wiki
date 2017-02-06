Now that you know what's in front of  you, let's begin with some basic commands!

### Navigation
1. **pwd** - Print working directory. Type **pwd** and press enter. The output should be something like this: 
> /home/Jack


2. **ls** - List Command
This command lists all the contents of the directory.
> ls


3. **cd** - Change Directory
This command accepts the folder name or the path to one to make the said folder the working directory.

> cd Downloads

> cd /

> cd /bin


4. **mkdir**  - Make Directory
This command makes a directory with the specified name. If the name of the folder is not entered it will throw an error.

>mkdir linux


5. **rm** - Remove Directory
The rm command deletes a file or a directory.

To delete a file: 
>rm filename.fileExtension

To delete a folder: 
>rm -d folderName

### File Manipulation

1. **touch** - Create a file. 
The ‘touch’ command creates an empty file with the name and extension mentioned (or not).

>touch hello

>touch index.html

>touch install.sh



2. mv - Move command (also rename command)
mv is used to move a file or directory  from one location to another or just rename the file.

Move File:
>mv index.html /www/root/

Rename File:
>mv index.html index1.html

3. cp - Copy command
cp is used to copy a file or directory  from one location to another or just create a new file with a new name and the same content.

Copy File -
>cp index.html /someFolder
>cp index.html index1.html  (Creates another file with the same contents)

Copy Directory - 
>cp -R directoryName /FolderTo/CopyTo
>cp -R directoryOriginalName DirectoryCopyName (Creates a new directory with a new name)

4. cat - Display the contents of a file in the terminal

Example:
>cat index.html 

>cat helloworld.c

>cat hack.py

5. nano or vim - a text editor to create or edit files

>nano index.html

>vim index.html

If the file doesn't exist, nano or vim will create it for you.
If it exists, nano or vim will open it for you to edit it.
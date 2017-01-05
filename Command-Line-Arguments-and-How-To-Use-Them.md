As you use Linux, you'll realize the need of extra information when dealing with files and even hardware or just executing something specific.

Enter Command Line Arguements. 

We'll be taking the example of the ls command to demonstrate the power of Command Line Arguments. Say you enter ls, this is what you generally get:

> gulp.pdf  index.php  myfile  script.js  script.py

This is just the list of files that are visible with no extra information.

Say you want to see the hidden files as well (hidden files start a dot [.]), you type 
> ls -a

This is what is returned
> . .. gulp.pdf .hidden index.php  myfile  script.js  script.py

Say you want the list in reverse order, type
> ls -r

The list is returned in the reverse order

> script.py  script.js  myfile  index.php  gulp.pdf

You can also club 2 arguments togerther to apply both of them to the output:
> ls -ar

> script.py  script.js  myfile  index.php  .hidden  gulp.pdf  ..  .

You can also get the list in the long listing  format by typing:

> ls -l

This returns:

> total 100

> -rw-r--r-- 1 myname users 99485 Dec 18 15:43 gulp.pdf

> -rwx------ 1 myname users     0 Jan  6 04:44 index.php

> -rw-r--r-- 1 myname users     0 Dec 20 18:17 myfile

> -rw-r--r-- 1 myname users     0 Jan  6 04:44 script.js

> -rw-r--r-- 1 myname users     0 Jan  6 04:44 script.py

Explained for the first file:

-rw-r--r-- permissions

1 : number of linked hard-links

myname: owner of the file

users: to which group this file belongs to

99485: size

Dec 18 15:43 modification/creation date and time

gulp.pdf: file/directory name

**How do you get to know about arguments then?**
Do you Google them? What about when you don't have internet?

[man pages](https://github.com/tnvrsingh/Essential-Linux-Guide/wiki/man-pages)

man pages have information on everything about the command as well as their commands. Check out the above linked page for information about man pages.

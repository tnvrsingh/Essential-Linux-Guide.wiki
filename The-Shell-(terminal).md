Most of us are used to Graphical User Interfaces (GUIs) - Menus, File explorers, buttons - to do stuff for us.

The shell/Terminal is a CLI (command line interface) takes your input from the keyboard in the form of commands, their attributes and parameters. Once upon a time, this was the only form of entry.

**Launch the terminal/shell**

You'll find the terminal listed in the applications. On  Ubuntu, you can press **Ctrl + Alt + T** to bring it up.

You'll see something like this:

> [myName@myComputersName ~]$

You can't get rid of this by pressing the backspace. This string of text is actually giving you some pretty important information.

**myName**- This is the username which is currently logged in. Try making another user. It'll change to anotherUser@myComputersName when you're logged in as anotherUser.

**myComputerName** - This is the name of the machine. This can be something you like or localhost.

**@** - The text before this is the user logged in and the text after is the machine.

**$** - This dollar means a normal user (% in some systems). You want to be extra careful if this symbol is # instead of $ or %. That means you're running as root (Covered later).

**~** - This means you're in the home directory. This is will be replaced by the current lowest directory you're working in (covered below in detail).

### Now that you know what's in front of  you, let's begin with some basic commands!

1. **pwd** - Print working directory. Type **pwd** and press enter. The output should be something like this: 
> /home/kalol


### Attributes!
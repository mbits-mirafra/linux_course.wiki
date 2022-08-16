pwd stands for Print Working Directory. It prints the path of the working directory, starting from the root. $PWD is an [environment variable] which stores the path of the current directory.

There are two main flags in pwd command . 

pwd -L: Prints the symbolic path.

pwd -P: Prints the actual path.

***
## Symbolic Links

A symlink is a symbolic Linux/ UNIX link that points to another file or folder on your computer, or a connected file system. This is similar to a Windows shortcut.









***

## pwd -L -

--L is the shorthand for the logic option .
The -L option instructs pwd to print the working directory path, including any symbolic links. We used a symbolic link to navigate to a directory and ran pwd -L.

**Syntax** : pwd --L

**lab add**

***

## pwd -P  -

Here, the --P is the shorthand for the path.
Prints the path to the current directory. All the components are directory names, and symbolic links are resolved.

**Syntax** : pwd --P
 **lab add **  


***********


## pwd --version-
Check which pwd version is installed by running it . 

**Syntax** : pwd --version
 
**lab add**


***


## pwd --help -
Use the --help option to see the pwd command help file and the available options.

**Syntax** : pwd --help


**lab add**


***

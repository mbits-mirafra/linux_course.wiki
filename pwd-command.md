pwd stands for Print Working Directory. It prints the path of the working directory, starting from the root. $PWD is an [environment variable] which stores the path of the current directory.

The below figure shows the path of working directory starting from the root .

![pwd 11 drawio](https://user-images.githubusercontent.com/110447788/185214061-b273b6e6-b847-4e8f-a271-2a60df4d204c.png)

                                   Figure.1. Prints the working directory

The below GIF shows the whole process from sourcing scripting file till the output.



![pwd_pre](https://user-images.githubusercontent.com/106074838/185098477-9e34055c-5764-4b28-9b10-1f8780c85168.gif)  
There are two main flags in pwd command .  

  

pwd -L: Prints the symbolic path.

pwd -P: Prints the actual path.

***


## Cheat Sheet for pwd command 
S.No | pwd commands | Description|
:------|:------------|:-----------|
1.|[pwd](https://github.com/muneeb-mbytes/linux_course/wiki/pwd-command/_edit#pwd)| Give the present working path|
2.|[pwd -P](https://github.com/muneeb-mbytes/linux_course/wiki/pwd-command/_edit#pwd--p---)|Print the actual path|
3.|[pwd -L](https://github.com/muneeb-mbytes/linux_course/wiki/pwd-command/_edit#pwd--l--) |Print the symbolic path|

***
## Symbolic Links

A symlink is a symbolic Linux/ UNIX link that points to another file or folder on your computer, or a connected file system. This is similar to a Windows shortcut.

There are two types of symbolic link forms : 
### Soft link 

Soft links are similar to shortcuts, and can point to another file or directory in any file system.

**link add** : 

***

### Hard link 

Hard links are also shortcuts for files and folders, but a hard link cannot be created for a folder or file in a different file system. These can be created in the following way on Linux and Mac operating systems.

**link add** : 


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
 **gif of Both pwd -L and pwd -P command **
![pwd_-L ](https://user-images.githubusercontent.com/106074838/185111054-117db35f-07b0-42ca-9d3d-5d884637dfc5.gif)  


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
### 
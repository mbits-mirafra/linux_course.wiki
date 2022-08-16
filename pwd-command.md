pwd stands for Print Working Directory. It prints the path of the working directory, starting from the root. $PWD is an [environment variable] which stores the path of the current directory.

There are two main flags in pwd command . 

pwd -L: Prints the symbolic path.

pwd -P: Prints the actual path.

***

## pwd -L or pwd --logic -
The -L option instructs pwd to print the working directory path, including any symbolic links. We used a symbolic link to navigate to a directory and ran pwd -L.

**Syntax** : pwd --L

**lab add**

***

pwd -P or pwd --physical -
Prints the path to the current directory. All the components are directory names, and symbolic links are resolved.

**Syntax** : pwd --P
 **lab add **  


***


## pwd --version-
Check which pwd version is installed by running it . lab add

pwd --help -
Use the --help option to see the pwd command help file and the available options.

lab add
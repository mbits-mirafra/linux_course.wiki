## 
# DIRECTORY RELATED COMMANDS 
![mkdir commands drawio](https://user-images.githubusercontent.com/110447788/184322165-f633b0f0-3136-40af-9678-b9e0ec93a7d3.png)



## Directory
A directory is a file whose job is to store the file. It is a type of folder in CLI.
 Home directory - The directory in which you find yourself when you first login is called your home directory.
You can go into your home directory anytime using the following command −
 <u>$cd ~ 

"~" indicates the home directory.



***



 ## **MKDIR COMMANDS**-   
 MKDIR commands are the basic commands to create the directory.
Syntax - mkdir [option] directory_name
**"mkdir"** stands for make directory.
**Key point**- In Linux, the commands and options are case-sensitive.

<u>**Commands for creating the directory**
1. **mkdir directory_name** - 
This command is used simply to create a directory in Linux.




![sin_dir](https://user-images.githubusercontent.com/106074838/184319249-181be4df-8fc6-4f16-b789-35abdf46fbef.gif)
  
**Github lab link: ** https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_SiliconCrew/directory_commands/mkdir%20singlefile.csh

***




## **mkdir dir_name1 dir_name2 dir_name3** -

This command is used to create multiple directories with the use of a single command.


![mul_dir](https://user-images.githubusercontent.com/106074838/184340409-a1a5dda0-6bdf-4e86-a426-0d1fdf3d1979.gif)    
**Github lab link: **  https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_SiliconCrew/directory_commands/mkdir%20multipledir.csh
***


 ## **mkdir -p dir_name1/dir_name2/dir_name3** - 
 Flag "p" stands for parent . This flag which enables the command to create parent directories as necessary.(It means , command is use to create parent directories preferably .)

This command is used to create subdirectories in a parent directory. Here, the dir_name1 is the parent directory inside it dir_name2 subdirectory is created and similarly dir_name3 is created inside the dir_name2.  
This command is for creating multiple directories but with a hierarchy of parent and child and sub-child.
_Either the director is already created , while executing this command it will not show any error. It will execute successfully._  
 
syntax : mkdir -p parent1 paren2/child  
![2ger](https://user-images.githubusercontent.com/106074838/184327410-20c902e9-030a-43b2-92c5-968c8a263bab.gif)       
**Github lab link: **   https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_SiliconCrew/directory_commands/mkdir%203generations.csh    

In the next example - two parent directories are created and one child directory.    
  
syntax : mkdir -p parent/child/sub-child    
![3ger](https://user-images.githubusercontent.com/106074838/184335995-3a25170e-2cfe-4d11-b9d0-32622015e65d.gif)      
**Github lab link: ** https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_SiliconCrew/directory_commands/mkdir%202generations.csh  

***


##   **mkdir –m 777 DirM** -

 This command is used to create a directory DirM with [rwx permissions]
The mkdir command by default gives rwx permissions for the current user only.
To add read, write, and execute permission for all users, add the -m option with the user 777 when creating a directory.


 
![nope](https://user-images.githubusercontent.com/106074838/184341090-ce5e9cee-99c5-4ef9-9b85-095d2b9d8717.gif)    
**Github lab link: **  https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_SiliconCrew/directory_commands/mkdir%20NOpermissions.csh  


***


##  **mkdir –v dir_name(s)** -
This command gives the feedback of the command. To verify whether the directory is created or not, no need to use the "ls" command after using this command. It will give the output after processing the command.

![ver](https://user-images.githubusercontent.com/106074838/184344605-acde8a4a-5da0-4653-b5f0-95adcd2d6cab.gif)  

**Github lab link: ** https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_SiliconCrew/directory_commands/mkdir%20verbose.csh

***

## **mkdir  --version** -
This command is use to display the version number  with some information regarding the license and exits . 



***
## **mkdir --help** - 
 This command display the help related information and exits.


***


 ## chmod  command -
**Purpose of chmod command** - In Linux, access to the files is controlled by the operating system using file permissions, attributes, and ownership. Understanding the Linux file system permissions model allows you to restrict access to files and directories only to authorized users and processes and make your system more secure.
Each file is owned by a particular user and a group and assigned with permission access rights for three different classes of users:

The file owner.
The group members.
Others (everybody else).
There are three file permissions types that apply to each user class and allows you to specify . 
1. Read permission -
  * For the file , the read permission means the user can open the file in text editor .
* For the directory , the user can list files inside the directory with ls commands .
2. Write permission -
* The file can be changed or modified.
* The directory’s contents can be altered. The user can create new files, delete existing files, move files and rename it also. 

3.The execute permission -
* The file can be executed.
* The directory can be entered using the "cd" command.
### Command to check the file permission -
**ls -l filename.txt**
**Permission number** -
File permission can be represented either in numeric form or in symbolic form .
* The permission number can consist of three or four digits, ranging from 0 to 7.
* When 3 digits number is used, the first digit represents the permissions of the file’s owner, the second one the file’s group and the last one all other users.

The write, read, and execute permissions have the following number value:

**1. r (read) = 4**

**2. w (write) = 2**

**3. x (execute) = 1**

**4. no permissions = 0**
* The permissions digit of a specific user class is the sum of the values of the permissions for that class.
_Each digit of the permissions number may be a sum of 4, 2, 1 and 0:_

* 0 (0+0+0) – _No permission._
* 1 (0+0+1) – _Only execute permission._
* 2 (0+2+0) – _Only write permission._
* 3 (0+2+1) – _Write and execute permissions._
* 4 (4+0+0) – _Only read permission._
* 5 (4+0+1) – _Read and execute permission._
* 6 (4+2+0) – _Read and write permissions._
* 7 (4+2+1) – _Read, write, and execute permission._
### 777 permission number -
* Owner: rwx=4+2+1=7
* Group: r-x=4+0+1=5
* Others: r-x=0+0+0=0

_Setting 777 permissions to a file or directory means that it will be readable, writable and executable by all users and may pose a huge security risk._
Any user on the system will be able to create, delete or modify files in that directory.

### chmod 777 dir_name  - 
chmod 777 is the command , you’ll use within the Terminal to make a file or folder accessible to everyone. 

**lab add**  
![chmod](https://user-images.githubusercontent.com/106074838/184336968-c21361f2-f177-455c-918c-4f0c8fa5bc91.gif)  







***
## **pwd command** -
_pwd stands for Print Working Directory. It prints the path of the working directory, starting from the root._
_$PWD is an [environment variable](https://www.geeksforgeeks.org/environment-variables-in-linux-unix/) which stores the path of the current directory._

There are two main  flags in pwd command . 
*pwd -L: Prints the symbolic path.
*pwd -P: Prints the actual path.

## **pwd -L or pwd --logic** -
* The -L option instructs pwd to print the working directory path, including any symbolic links. We used a symlink to navigate to a directory and ran pwd -L.

**lab add**


***

## **pwd -P or pwd --physical** -

Prints the path to the current directory. All the components are directory names, and symbolic links are resolved.

**lab add**


***

##  **pwd --version**-
Check which pwd version is installed by running it .
**lab add**


***


##  **pwd --help** -
Use the --help option to see the pwd command help file and the available options.

**lab add**


***



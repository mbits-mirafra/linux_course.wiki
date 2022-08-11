
# DIRECTORY RELATED COMMANDS 

![mkdir commands](https://user-images.githubusercontent.com/110412468/183838905-b98cb7a0-09d1-4ab5-b323-93afe37b942a.jpg)

 **DIRECTORY** -  
A directory is a file whose job is to store the file. It is a type of folder in CLI.
 Home directory - The directory in which you find yourself when you first login is called your home directory.
You can go into your home directory anytime using the following command −
 <u>$cd ~ 

"~" indicates the home directory.





 ## **MKDIR COMMANDS**-   
 MKDIR commands are the basic commands to create the directory.
Syntax - mkdir [option] directory_name
**"mkdir"** stands for make directory.
**Key point**- In Linux, the commands and options are case-sensitive.

<u>**Commands for creating the directory**
1. **mkdir directory_name** - 
This command is used simply to create a directory in Linux.
<img width="478" alt="image" src="https://user-images.githubusercontent.com/110443268/183820443-a1cc12bd-1508-4886-aedb-ca17e5ed3ef2.png">



Github lab link: https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_SiliconCrew/directory_commands/mkdir%20singlefile.csh






## **mkdir dir_name1 dir_name2 dir_name3** -

This command is used to create multiple directories with the use of a single command.
![Untitled Diagram drawio (3)](https://user-images.githubusercontent.com/110443268/183821277-17a288a3-8b0b-4199-9c56-dfb69167bf47.png)  
Github lab link: https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_SiliconCrew/directory_commands/mkdir%20multipledir.csh


 ## **mkdir -p dir_name1/dir_name2/dir_name3** - 

This command is used to create subdirectories in a parent directory. Here, the dir_name1 is the parent directory inside it dir_name2 subdirectory is created and similarly dir_name3 is created inside the dir_name3.
This command is for creating multiple directories but with a hierarchy of parent and child and sub-child
syntax : mkdir -p parent/child/sub-child 

![Untitled Diagram drawio (5)](https://user-images.githubusercontent.com/110443268/183825118-17bbe89b-6cd1-4690-abe8-f4e3a46065e8.png)  
Github lab link: https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_SiliconCrew/directory_commands/mkdir%203generations.csh

In the next example - two parent directories are created and one child directory.

![Untitled Diagram drawio (6)](https://user-images.githubusercontent.com/110443268/183826904-523d1306-17e1-49ba-8d35-8551dc8edd08.png)  
Github lab link: https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_SiliconCrew/directory_commands/mkdir%202generations.csh




##   **mkdir –m777 DirM** -

 This command is used to create a directory DirM with [rwx permissions]
The mkdir command by default gives rwx permissions for the current user only.
To add read, write, and execute permission for all users, add the -m option with the user 777 when creating a directory.


![Untitled Diagram drawio (7)](https://user-images.githubusercontent.com/110443268/183828523-625a597c-2153-4b79-9c97-046d989c5b88.png)  
Github lab link: https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_SiliconCrew/directory_commands/mkdir%20NOpermissions.csh



##  **mkdir –v dir_name(s)** -
This command gives the feedback of the command. To verify whether the directory is created or not, no need to use the "ls" command after using this command. It will give the output after processing the command.


![Untitled Diagram drawio (8)](https://user-images.githubusercontent.com/110443268/183830979-014aaaf0-e9b0-4c6b-86ec-c1afafb20f51.png)  
Github lab link: https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_SiliconCrew/directory_commands/mkdir%20verbose.csh


 ## chmod  command -
**Purpose of chmod command** - In Linux, access to the files is controlled by the operating system using file permissions, attributes, and ownership. Understanding the Linux file system permissions model allows you to restrict access to files and directories only to authorized users and processes and make your system more secure.
Each file is owned by a particular user and a group and assigned with permission access rights for three different classes of users:

The file owner.
The group members.
Others (everybody else).
There are three file permissions types that apply to each user class and allows you to specify . 
1. Read permission -
  * For the file , the read permission means the user can open the file in text editor .
* For the directory , the user can list files inside the directory.
















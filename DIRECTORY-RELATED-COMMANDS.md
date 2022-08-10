
![mkdir commands](https://user-images.githubusercontent.com/110412468/183838905-b98cb7a0-09d1-4ab5-b323-93afe37b942a.jpg)

<u> **DIRECTORY** -  
A directory is a file whose job is to store the file. It is a type of folder in CLI.
 Home directory - The directory in which you find yourself when you first login is called your home directory.
You can go into your home directory anytime using the following command −
 <u>$cd ~ 

"~" indicates the home directory.

****pwd command**** -
This command is used to check the present working directory.

<img width="548" alt="lc8" src="https://user-images.githubusercontent.com/110443268/183833807-61954e52-1f0a-4e9d-8071-2de202b9a034.png">  
  
Github lab link: https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_SiliconCrew/directory_commands/presentdir.csh  




**MKDIR COMMANDS**-   
 MKDIR commands are the basic commands to create the directory.
Syntax - mkdir [option] directory_name
**"mkdir"** stands for make directory.
**Key point**- In Linux, the commands and options are case-sensitive.

<u>**Commands for creating the directory**
1. **mkdir directory_name** - 
This command is used simply to create a directory in Linux.
<img width="478" alt="image" src="https://user-images.githubusercontent.com/110443268/183820443-a1cc12bd-1508-4886-aedb-ca17e5ed3ef2.png">



Github lab link: https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_SiliconCrew/directory_commands/mkdir%20singlefile.csh






2. **mkdir dir_name1 dir_name2 dir_name3** -

This command is used to create multiple directories with the use of a single command.
![Untitled Diagram drawio (3)](https://user-images.githubusercontent.com/110443268/183821277-17a288a3-8b0b-4199-9c56-dfb69167bf47.png)  
Github lab link: https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_SiliconCrew/directory_commands/mkdir%20multipledir.csh


3. **mkdir -p dir_name1/dir_name2/dir_name3** - 

This command is used to create subdirectories in a parent directory. Here, the dir_name1 is the parent directory inside it dir_name2 subdirectory is created and similarly dir_name3 is created inside the dir_name3.
This command is for creating multiple directories but with a hierarchy of parent and child and sub-child
syntax : mkdir -p parent/child/sub-child 

![Untitled Diagram drawio (5)](https://user-images.githubusercontent.com/110443268/183825118-17bbe89b-6cd1-4690-abe8-f4e3a46065e8.png)  
Github lab link: https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_SiliconCrew/directory_commands/mkdir%203generations.csh

In the next example - two parent directories are created and one child directory.

![Untitled Diagram drawio (6)](https://user-images.githubusercontent.com/110443268/183826904-523d1306-17e1-49ba-8d35-8551dc8edd08.png)  
Github lab link: https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_SiliconCrew/directory_commands/mkdir%202generations.csh




4.  **mkdir –m777 DirM** -

 This command is used to create a directory DirM with [rwx permissions]
The mkdir command by default gives rwx permissions for the current user only.
To add read, write, and execute permission for all users, add the -m option with the user 777 when creating a directory.


![Untitled Diagram drawio (7)](https://user-images.githubusercontent.com/110443268/183828523-625a597c-2153-4b79-9c97-046d989c5b88.png)  
Github lab link: https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_SiliconCrew/directory_commands/mkdir%20NOpermissions.csh



5. **mkdir –v dir_name(s)** -
This command gives the feedback of the command. To verify whether the directory is created or not, no need to use the "ls" command after using this command. It will give the output after processing the command.


![Untitled Diagram drawio (8)](https://user-images.githubusercontent.com/110443268/183830979-014aaaf0-e9b0-4c6b-86ec-c1afafb20f51.png)  
Github lab link: https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_SiliconCrew/directory_commands/mkdir%20verbose.csh


6. **chmod 777 directory_name(which is already created)** - 
  
This command is used to give permission to access to an already existing directory.



![Untitled Diagram drawio (9)](https://user-images.githubusercontent.com/110443268/183831329-322884a1-d3e3-4e87-b004-ffcdfd6f9d2a.png)  
Github lab link: https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_SiliconCrew/directory_commands/chmod%20usage.csh
















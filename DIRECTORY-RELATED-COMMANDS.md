  **DIRECTORY** -
A directory is file whose job is to store the file . It is a type of folder in CLI.
 Home directory - The directory in which you find yourself when you first login is called your home directory.
You can go in your home directory anytime using the following command −
**$cd ~**
$
"~" indicates the home directory.







**MKDIR COMMANDS**- 
 MKDIR commands are the basic commands to create the directory.
Syntax - mkdir [option] directory_name
**"mkdir"** stands for make directory .
**Key point**- In linux , the commands and options are case sensitive .


                   **Commands for create the directory**
1. **mkdir directory_name** - 
This command is use simply to create a directory in linux.
<img width="478" alt="image" src="https://user-images.githubusercontent.com/110443268/183820443-a1cc12bd-1508-4886-aedb-ca17e5ed3ef2.png">



Github lab link : https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_SiliconCrew/directory_commands/mkdir%20singlefile.csh






2. **mkdir dir_name1 dir_name2 dir_name3** -
This command is use to create multiple directory with the use of singly one command .

![Untitled Diagram drawio (3)](https://user-images.githubusercontent.com/110443268/183821277-17a288a3-8b0b-4199-9c56-dfb69167bf47.png)


3. **mkdir -p dir_name1/dir_name2/dir_name3** - 
This command is use to create subdirectories in parent directory . Here , the dir_name1 is parent directory inside it dir_name2 subdirectory is created and similarly dir_name3 is created inside the dir_name3.
This command is for creating multiple directories but with an hierarchy of parent and child and sub-child
syntax : mkdir -p parent/child/sub-child 

![Untitled Diagram drawio (5)](https://user-images.githubusercontent.com/110443268/183825118-17bbe89b-6cd1-4690-abe8-f4e3a46065e8.png)

In next example - two parent directories are created and one child directory.

![Untitled Diagram drawio (6)](https://user-images.githubusercontent.com/110443268/183826904-523d1306-17e1-49ba-8d35-8551dc8edd08.png)




4. **mkdir –m777 DirM** -
 This command is use to create a directory DirM with [rwx permissions]
The mkdir command by default gives rwx permissions for the current user only.

![Untitled Diagram drawio (1)](https://user-images.githubusercontent.com/110443268/183644000-1c53e9ad-0b5d-4f19-a2a7-6799100ffded.png)



To add read, write, and execute permission for all users, add the -m option with the user 777 when creating a directory.
5. **mkdir –v dir_name(s)** -
This command gives the feedback of command . For verify either the directory is created or not ,no need to use "ls" command after using this command . It will gives the output after process the command .

![mkdir6](https://user-images.githubusercontent.com/110443268/183644431-438c50bd-736c-4220-841e-0fa214d01d33.jpg)



                       **Removing the directories** 
1. **rmdir dir_name** -
 This command is use to delete the directory .
2. **rmdir dir_name1 dir_name2 dir_name3** - 
 This command is use to delete the multiple directories . Here, dir_name1,dir_name2, dir_name3 will be deleted .

                         **Change the directory**

**cd dirname** - 
 This command use to change to any directory by specifying a valid absolute or relative path.


                         **Renaming the directory**
**mv old_dir new_dir** - 
This command is use to change the name of directory .Here, the "old_dir" name changes into "new_dir".


<img width="886" alt="FIG 1 (11)" src="https://user-images.githubusercontent.com/110443268/183634964-91a7d86f-42cd-46de-b507-ec5e9e1daed1.png">

![Screenshot (2)](https://user-images.githubusercontent.com/110443268/183636848-213a65ac-f1c1-4a4b-a85f-129bb0c5cc56.png)



![Animation](https://user-images.githubusercontent.com/110412468/183640084-0b9e5828-11b1-462e-a008-8bf7cff111fa.gif)



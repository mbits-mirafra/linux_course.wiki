  **DIRECTORY** -
A directory is file whose job is to store the file . It is a type of folder in CLI.
 Home directory - The directory in which you find yourself when you first login is called your home directory.
You can go in your home directory anytime using the following command −
**$cd ~**
$
"~" indicates the home directory.



![FIG 1 (11)](https://user-images.githubusercontent.com/110443268/183635436-685716da-137d-41ab-be75-0765ec4f1127.png)

[FIG 1 (11)](https://user-images.githubusercontent.com/110443268/183635683-81d26346-3648-4875-b2c4-fae88d72ca2d.png)





**MKDIR COMMANDS**- 
 MKDIR commands are the basic commands to create the directory.
Syntax - mkdir [option] directory_name
**"mkdir"** stands for make directory .
**Key point**- In linux , the commands and options are case sensitive .


                   **Commands for create the directory**
1. **mkdir directory_name** - 
This command is use simply to create a directory in linux.

![mkdir1](https://user-images.githubusercontent.com/110443268/183635104-1dd71cfd-45a3-4372-a685-407138f3902f.jpg)





2. **mkdir dir_name1 dir_name2 dir_name3**-
This command is use to create multiple directory with the use of singly one command .
3. **mkdir -p dir_name1/dir_name2/dir_name3** - 
This command is use to create subdirectories in parent directory . Here , the dir_name1 is parent directory inside it dir_name2 subdirectory is created and similarly dir_name3 is created inside the dir_name3.
4. **mkdir –m777 DirM** -
 This command is use to create a directory DirM with [rwx permissions]
The mkdir command by default gives rwx permissions for the current user only.
To add read, write, and execute permission for all users, add the -m option with the user 777 when creating a directory.
5. **mkdir –v dir_name(s)** -
This command gives the feedback of command . For verify either the directory is created or not ,no need to use "ls" command after using this command . It will gives the output after process the command .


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






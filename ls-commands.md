# ls Command and it’s variations

The below figure represents the ls command variations.

![ls commands variations](https://user-images.githubusercontent.com/110448056/184237931-e70d410e-084f-4c69-bf11-6f632b4583ab.png)
                           
                                       Figure.1.Representation of ls command variation

## ****ls commands cheat sheet****

 | **ls commands with different options**         | **description**                                                                   | 
|:------------------------------------------ | :-------------------------------------------------------------------------------------|
| ls                                         | Display contents of working directory                                                 |
| ls *                                     | Display directories with sub-directories                                              | 
| ls -a                                      | Display hidden files/directories inside working directory                             |
| ls -l                                     | List the contains of directories in table format                                      |                                          
| ls -la                                    | List the contains of directories including hidden files                               |
| ls -lh                                     | List the file/directories with size of file/directories                               |
| ls -d * /                                  | List only directories                                                                 |
| ls -R                                     | List all files & directories with their corresponding subdirectories down to last file|
| ls -r                                     | Display file/directories in reverse alphabetical order                                |
| ls -S                                     | Display file lists according to their size                                            |
| ls -lt                                     | Sort the list by displaying modified files at top                                     |
| ls -ltr                                    | Sort the list by displaying modified files at bottom                                  |
| ls /                                     | Display the contents under root directory                                             |
| ls ~                                       | List the contents under home directory                                                |

                                            Tabular column.1.ls command cheat sheet


----

## ******ls******

ls-listing
The ls command is used to list files or directories in Linux and other Unix-based operating systems. 
Just like you navigate in your File explorer with a GUI, the ls command allows you to list all files or directories in the current directory by default, and further interact with them via the command line.

The below figure shows output of ls command, which indicates directory in orange box and files in yellow box.


![ls](https://user-images.githubusercontent.com/110448382/184329485-984ec3c5-1d04-45fb-8bb5-88e5cb69faca.png)

                                               Figure.2. ls output

The below GIF shows the whole process from sourcing scripting file till the output. 

![ls](https://user-images.githubusercontent.com/110448382/184329571-13b15ebd-6516-4744-ad54-c94b4639e883.gif)

Link to GitHub lab:https://github.com/muneeb-mbytes/linux_course/blob/b7_team_kachori/ls_commands/ls.csh


---

## ****ls*****

*  - all 
ls * command to list the contents of the directory with its sub-directories.

The below figure shows output of ls *, which indicates directory in orange box and files in yellow box.

![ls_all](https://user-images.githubusercontent.com/110448382/184865737-4aedd1a5-33db-4bbf-b1d9-fa36aed7b514.png)

                                                 Figure.3. ls * output

Link to GitHub lab:https://github.com/muneeb-mbytes/linux_course/blob/b7_team_kachori/ls_commands/ls_all.csh

---
 
## ****ls -a****

a - hidden files
The ls -a command to list files or directories including hidden files or directories. In Linux, anything that begins with a . is considered a hidden file.

The below figure shows output of ls -a, which indicates directory in orange box, files in yellow box and hidden files in brown box.

![ls-a](https://user-images.githubusercontent.com/110448382/184865799-fd1c258e-0f52-49e5-84f0-2e78a158c774.png)

                                                    Figure.4. ls -a output

Link to GitHub lab:https://github.com/muneeb-mbytes/linux_course/blob/b7_team_kachori/ls_commands/ls-a.csh

---
 
## ****ls -l****

l - long listing of content
ls -l  command to list the contents of the directory in a table format with the below information,
*  owner of the content
*  size of the content in bytes
*  last modified date / time of the content
*  file or directory name

The below figure shows the output of ls -l command, where the owner name, file size, modification date and time and file name.

![ls-l](https://user-images.githubusercontent.com/110448382/184865896-7f3d4404-0e8f-4637-887e-8e32ca1707aa.png)

                                                  Figure.5. ls -l output                                                 

Link to GitHub lab:https://github.com/muneeb-mbytes/linux_course/blob/b7_team_kachori/ls_commands/ls-l.csh

---

## ****ls -la****

l - long listing the content
a - hidden files 
The ls -la command to list files or directories in a table format with extra information including hidden files or directories.

The below figure shows the output of ls -la, where we get the list of files and directories including hidden files.

![ls-la](https://user-images.githubusercontent.com/110448382/184884833-82bd07aa-99d6-433f-9da2-a6d657f73309.png)

                                              Figure.6. ls -la Output

Link to GitHub lab:https://github.com/muneeb-mbytes/linux_course/blob/b7_team_kachori/ls_commands/ls-la.csh

**NOTE**:- Here ls -l will display contents list wise and ls -la will display hidden contents list wise. so, we can say that ls -la = ls -l + ls -a.

---
 
## ****ls -lh****

l - long listing of the content
h - file size in human readable format
ls -lh command to list the files or directories in the same table format above, but with another column representing the size of each file/directory.

The below figure shows the ls -lh output, where we get the file size in human readable format.

![ls-lh](https://user-images.githubusercontent.com/110448382/184866022-9659a39f-77f0-4528-854f-2fe1142edc17.png)

                                             Figure.7. ls -lh Output

Link to GitHub lab:https://github.com/muneeb-mbytes/linux_course/blob/b7_team_kachori/ls_commands/ls-lh.csh

---
 
## **ls -d * /**

d - directory 
ls -d */ command to list only directories.

The below figure shows the output for ls -d */ command, where it will display only directories.

![ls-d](https://user-images.githubusercontent.com/110448382/184866253-341447d3-266c-4e34-be41-80498c12445a.png)

                                          Figure.8. ls -d */ Output


Link to GitHub lab:https://github.com/muneeb-mbytes/linux_course/blob/b7_team_kachori/ls_commands/ls-d.csh

---
 
## ****ls -R****

R - list all directory and sub-directory. 
ls -R command to list all files and directories with their corresponding subdirectories down to the last file.

The below figure shows the output for ls -R command, where it will display directories and sub-directories including last file.

![ls-R](https://user-images.githubusercontent.com/110448382/184882994-d136264a-6bc1-4ab2-a494-380733ff215d.png)

                                           Figure.9. ls -R Output

Link to GitHub lab:https://github.com/muneeb-mbytes/linux_course/blob/b7_team_kachori/ls_commands/ls-R.csh

---
 
## ****ls -r****

r - reverse order 
ls -r command displays the list in reverse order.

The below figure shows the output for ls -r command, where the files will be sorting based in alphabetical reverse order.

![ls_r](https://user-images.githubusercontent.com/110448382/184866391-6d07f203-dd42-402b-ad75-5a648e38af02.png)

                                           Figure.10. ls -r Output

Link to GitHub lab:https://github.com/muneeb-mbytes/linux_course/blob/b7_team_kachori/ls_commands/ls-r.csh

---
 
## ****ls -S****
 
S - display size
ls -S command displays the file list according to their sizes.

The below figure shows the output of ls -S command, where it displays the files and directories with their sizes.

![ls-S](https://user-images.githubusercontent.com/110448382/184883048-95f599f4-c1e4-481c-8e40-4ccfbf0458b1.png)

                                          Figure.11. ls -S Output

Link to GitHub lab:https://github.com/muneeb-mbytes/linux_course/blob/b7_team_kachori/ls_commands/ls-S.csh

---
 
## ****ls -lt****
 
l - long listing of the content
t - sort list based on time
ls -lt command  will sort the list by displaying recently modified files at top.

The below figure shows the output for ls -lt command, where it will display the file in long listing format with recently modified files at the top. 

![ls-lt](https://user-images.githubusercontent.com/110448382/184866455-73e10c1b-46cd-4de6-b99a-99a7b0c559b4.png)

                                                  Figure.12. ls -lt Output

Link to GitHub lab:https://github.com/muneeb-mbytes/linux_course/blob/b7_team_kachori/ls_commands/ls-lt.csh

---
 
## ****ls -ltr****

l - long listing of the content
t - sorting based on time
r - reverse order 
ls -ltr command  will sort the list by displaying recently modified files at bottom.

![ls-ltr](https://user-images.githubusercontent.com/110448382/184877763-b08c0c84-2f34-40b4-a672-85734b57ea34.png)


Link to GitHub lab:https://github.com/muneeb-mbytes/linux_course/blob/b7_team_kachori/ls_commands/ls-ltr.csh

---
 
## ****ls /****
 
ls / command to list the contents of the root directory.

![ls_root](https://user-images.githubusercontent.com/110448382/184866539-f59baeb9-2fdb-4f46-b62c-b2aef8f61f96.png)


Link to GitHub lab:https://github.com/muneeb-mbytes/linux_course/blob/b7_team_kachori/ls_commands/ls_root.csh

---
 
## ****ls~****
 
ls ~ command to list the contents of the home directory.

![ls_home](https://user-images.githubusercontent.com/110448382/184866604-96d9b39b-7773-420c-be8f-3ed344f1c20d.png)


Link to GitHub lab:https://github.com/muneeb-mbytes/linux_course/blob/b7_team_kachori/ls_commands/ls_home.csh

---

## ****ls --help****

To list all ls command options, type ls --help. The system lists all available options.
 

 
 
 
 
 
 
 
 
 
 
 
 
 


# Linux ls Command and it’s variations

Linux is one of the most popular Unix based operating systems. It's open source, and is used all over the world across many industries. One amazing feature of the Linux operating system is the Command Line Interface (CLI) which allows users to interact with their computer from a shell.

![ls commands variations](https://user-images.githubusercontent.com/110448056/184237931-e70d410e-084f-4c69-bf11-6f632b4583ab.png)


----

## ******ls command******

The ls command is used to list files or directories in Linux and other Unix-based operating systems. 
Just like you navigate in your File explorer with a GUI, the ls command allows you to list all files or directories in the current directory by default, and further interact with them via the command line.

![ls1](https://user-images.githubusercontent.com/110448382/184288625-3bee84de-1f6f-4176-a2d6-27d420921dcf.png)
![ls](https://user-images.githubusercontent.com/110448382/184285401-6729a40d-2ba9-4b5f-8cb8-cde8657a449e.png)
![ls](https://user-images.githubusercontent.com/110448382/184284825-486b10ea-a607-48f2-abc6-e059094296e6.gif)

Link to GitHub lab:https://github.com/muneeb-mbytes/linux_course/blob/b7_team_kachori/ls_commands/ls.csh

****Steps to run the lab files:****

1. Click on the above GitHub lab link.
2. Copy the content present in it.
3. Open the terminal.
4. Create a file using vim command (Ex: vim ls.csh).
5. Then paste the copied content and save the file.
6. Source the file by using source command (Ex: source ls.csh).

![steps](https://user-images.githubusercontent.com/110448382/183670375-89a6c841-1742-4d4a-b6c9-309585075523.gif)

****Note:**** If user is cloning the linux_course repository means, then creating file is not required.


---

## ****ls * command****

ls * command to list the contents of the directory with its sub-directories.

![ls star](https://user-images.githubusercontent.com/110448382/183617744-fda688c7-178e-4a22-bf58-0d8b42402ceb.png)

![ls star](https://user-images.githubusercontent.com/110448382/183617792-ef33c380-9cb8-497e-86fa-e869af8d9372.gif)

Link to GitHub lab:https://github.com/muneeb-mbytes/linux_course/blob/b7_team_kachori/ls_commands/ls_all.csh

---
 
## ****ls -a command****

The ls -a command to list files or directories including hidden files or directories. In Linux, anything that begins with a . is considered a hidden file.

![ls -a](https://user-images.githubusercontent.com/110448382/183617935-9a55b1f0-ff9e-4ea3-9557-3c0e73314d7a.png)

![ls -a](https://user-images.githubusercontent.com/110448382/183617994-51039774-d7f0-4ebf-860e-2a0b1c971970.gif)

Link to GitHub lab:https://github.com/muneeb-mbytes/linux_course/blob/b7_team_kachori/ls_commands/ls-a.csh

---
 
## ****ls -l command****

ls -l  command to list the contents of the directory in a table format with the below information,
*  owner of the content
*  size of the content in bytes
*  last modified date / time of the content
*  file or directory name

![ls -l](https://user-images.githubusercontent.com/110448382/183618129-05bf44cc-a05e-4061-88ab-c9dbadfa9422.png)

![ls -l](https://user-images.githubusercontent.com/110448382/183618166-52b2a4bf-2feb-46be-8b17-b6d2714ff4e9.gif)

Link to GitHub lab:https://github.com/muneeb-mbytes/linux_course/blob/b7_team_kachori/ls_commands/ls-l.csh

---

## ****ls -la command****
 
The ls -la command to list files or directories in a table format with extra information including hidden files or directories.

![ls -la](https://user-images.githubusercontent.com/110448382/183618276-121558e9-cd62-4770-8841-60b04bba3c82.png)

![ls -la](https://user-images.githubusercontent.com/110448382/183618321-d0aefe07-fc1f-4261-8823-1e6e2c420551.gif)

Link to GitHub lab:https://github.com/muneeb-mbytes/linux_course/blob/b7_team_kachori/ls_commands/ls-la.csh

**NOTE**:- Here ls -l will display contents listwise and ls -la will display hidden contents listwise. so, we can say that ls -la = ls -l + ls -a.

---
 
## ****ls -lh command****
 
ls -lh command to list the files or directories in the same table format above, but with another column representing the size of each file/directory.

![ls -lh](https://user-images.githubusercontent.com/110448382/183618390-57e667d1-3cd0-41d5-9ee5-11874a2ddfed.png)

![ls -lh](https://user-images.githubusercontent.com/110448382/183618413-5610086c-5f6f-4ff7-9a6b-6eb7b105b1c8.gif)

Link to GitHub lab:https://github.com/muneeb-mbytes/linux_course/blob/b7_team_kachori/ls_commands/ls-lh.csh

---
 
## **ls -d * / command**
 
ls -d */ command to list only directories.

![ls -d star slash](https://user-images.githubusercontent.com/110448382/183618510-8515a8c9-c393-4b3b-870a-8b7438189fd7.png)

![ls -d star](https://user-images.githubusercontent.com/110448382/183618578-b31a0932-63e0-4399-8580-60c704e3cbfc.gif)

Link to GitHub lab:https://github.com/muneeb-mbytes/linux_course/blob/b7_team_kachori/ls_commands/ls-d.csh

---
 
## ****ls -R command****
 
ls -R command to list all files and directories with their corresponding subdirectories down to the last file.

![ls-R](https://user-images.githubusercontent.com/110448382/183618658-941f4cb5-305b-4fff-ae4d-7baafd698466.png)

![ls-R](https://user-images.githubusercontent.com/110448382/183618691-4ad19ef7-aa8f-415f-9f1c-85c531cb8918.gif)

Link to GitHub lab:https://github.com/muneeb-mbytes/linux_course/blob/b7_team_kachori/ls_commands/ls-R.csh

---
 
## ****ls -r command****
 
ls -r command displays the list in reverse order.

![ls -r](https://user-images.githubusercontent.com/110448382/183618785-5d9fdb66-f538-4144-9d92-e2d48d0ffbe2.png)

![ls -r](https://user-images.githubusercontent.com/110448382/183618824-3ad8605e-9b53-4706-9acf-a38229870d22.gif)

Link to GitHub lab:https://github.com/muneeb-mbytes/linux_course/blob/b7_team_kachori/ls_commands/ls-r.csh

---
 
## ****ls -S command****
 
ls -S command displays the file list according to their sizes.

![ls -S](https://user-images.githubusercontent.com/110448382/183618905-2fe341a8-3cc3-49d4-9854-3df54393832a.png)

![ls -S](https://user-images.githubusercontent.com/110448382/183618951-35de3d8c-afd8-4b2c-bb3b-d4d02aae7ee6.gif)

Link to GitHub lab:https://github.com/muneeb-mbytes/linux_course/blob/b7_team_kachori/ls_commands/ls-S.csh

---
 
## ****ls -lt command****
 
ls -lt command  will sort the list by displaying recently modified files at top.

![ls -lt](https://user-images.githubusercontent.com/110448382/183619022-217d2fc4-7489-4bd9-946c-26126f32eae2.png)

![ls -lt](https://user-images.githubusercontent.com/110448382/183619074-84e8594a-63f5-4c77-9960-62632ab2f2ba.gif)

Link to GitHub lab:https://github.com/muneeb-mbytes/linux_course/blob/b7_team_kachori/ls_commands/ls-lt.csh

---
 
## ****ls -ltr command****
 
ls -ltr command  will sort the list by displaying recently modified files at bottom.

![ls -ltr](https://user-images.githubusercontent.com/110448382/183674922-26ebae3a-8eb6-443e-a48c-c28131cd78c7.png)

![ls -ltr](https://user-images.githubusercontent.com/110448382/183675073-8a95229e-b82a-40f0-9880-6a142e9ec676.gif)

Link to GitHub lab:https://github.com/muneeb-mbytes/linux_course/blob/b7_team_kachori/ls_commands/ls-ltr.csh

---
 
## ****ls / command****
 
ls / command to list the contents of the root directory.

![ls slash](https://user-images.githubusercontent.com/110448382/183619244-e1ddbb42-cd8c-4f1b-9bd9-a1e458c4f7ed.png)

![ls slash](https://user-images.githubusercontent.com/110448382/183619285-edc811c9-a0eb-4aab-8ea8-2ca80f74b532.gif)

Link to GitHub lab:https://github.com/muneeb-mbytes/linux_course/blob/b7_team_kachori/ls_commands/ls_root.csh

---
 
## ****ls ~ command****
 
ls ~ command to list the contents of the home directory.

![ls ~](https://user-images.githubusercontent.com/110448382/183619341-b9fe0a42-fe1a-45a8-a308-a92cfd974a5b.png)

![ls ~](https://user-images.githubusercontent.com/110448382/183619368-a1b5eced-334a-489d-8b6d-81221cb70357.gif)

Link to GitHub lab:https://github.com/muneeb-mbytes/linux_course/blob/b7_team_kachori/ls_commands/ls_home.csh
 
 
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

 
 
 
 
 
 
 
 
 
 
 
 
 
 
 


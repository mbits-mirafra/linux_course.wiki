# find _command

The find command in UNIX is a command line utility for walking a file hierarchy. It can be used to find files and directories and perform subsequent operations on them. It supports searching by file name, folder name, creation date, modification date.

![find](https://user-images.githubusercontent.com/110411714/185396386-48dc3f6f-3af8-462d-b7c6-72f58bfc4ded.png)

          Fig-1: All variations of find command

### Cheat sheet for **find** command:

**Sr.no**| **cd commands with different variations**     | **description**                                                                      | 
|:---|:-----------------------------------------------|:-------------------------------------------------------------------------------------|
1|[find file](https://github.com/muneeb-mbytes/linux_course/wiki/find-command#find--name-file) | Used to find the file and directory.
2|[find case](https://github.com/muneeb-mbytes/linux_course/wiki/find-command#find--iname-file) | Used to find the file and directory which will not bother about the text case.
3|[find extension](https://github.com/muneeb-mbytes/linux_course/wiki/find-command#find--name-txt) | Used to find the all the files and directories which has a pirticular extension.
4|[find empty](https://github.com/muneeb-mbytes/linux_course/wiki/find-command#find--empty) | Used to find the all empty files and directories.
5|[find delete](https://github.com/muneeb-mbytes/linux_course/wiki/find-command#find--name-file--exec-rm--rf--) | Used to find and delete the pirticular file and directory.
6|[find modified_date](https://github.com/muneeb-mbytes/linux_course/wiki/find-command#find--mtime-no_of_days) | Used to find all the files and directories with in the mentioned modified date.

## find -name file

This command is used to find the specific file name.

In the below figure Fig-2, you can see that we are finding a file 'state'. It displays the path where actually the file is located on our system. 

![Untitled Diagram drawio (9)](https://user-images.githubusercontent.com/110509375/185367835-98c95611-3ad7-4025-b426-0ca4b8a2cfab.png)


          Fig-2: Find command usage

![gif-find](https://user-images.githubusercontent.com/110509375/185310326-d187fa4b-3536-428e-ac8f-77fbf01107da.gif)

          GIF-1: giphy for find command

GitHub link: https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_BJT/find_commands/find.csh

## find -iname file

This command is used to find the file irrespective of it's case sensitive. 

In the below figure Fig-3 you can see that the file 'STATE' is upper case but by using find case command even if you give lower case characters for file   'STATE' it will match and find the file where it is.

![Untitled Diagram drawio (10)](https://user-images.githubusercontent.com/110509375/185368734-e99a58b5-4b45-47c6-b789-8cb62eea29b6.png)

          Fig-3: Find -iname command usage

![gif-findcase](https://user-images.githubusercontent.com/110509375/185310698-a256928e-ceda-4fc8-bdd4-6e4412331beb.gif)

          GIF-2: giphy for find_case command

GitHub link: https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_BJT/find_commands/find_casein.csh

## find -name "*.txt"

This command is used to find multiple files of same extension.

In the below figure Fig-4 you can see that if there are more files with same extension in fig it is '.txt' you can use the command so that it will show   all possible files with '.txt' extension on your system along with their paths.

![Untitled Diagram drawio (11)](https://user-images.githubusercontent.com/110509375/185370328-ea8f0d92-ccd5-48ac-9475-cf2822c40b6f.png)

          Fig-4: Find_extension command usage# 

![gif-find extension](https://user-images.githubusercontent.com/110509375/185310469-41a84b04-c19c-4dd9-96dd-d3228c418ff1.gif)

          GIF-3: giphy for find_extension command

GitHub link: https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_BJT/find_commands/find_extension.csh

## find -empty

This command is used to find all the empty files and directories.

In the below figure Fig-5 you can see that the files and directories those are empty will be found and displayed along with it's path where it is located   on your system.

![findempty](https://user-images.githubusercontent.com/110509375/185310839-8d64de71-9b71-4e08-9761-747097e49323.png)

          Fig-5: Find_empty command usage

![gif-find empty](https://user-images.githubusercontent.com/110509375/185310998-3cfa142e-1c71-44b7-aa19-9a1fb887f615.gif)

          GIF-4: giphy for find_empty command

GitHub link: https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_BJT/find_commands/find_empty.csh

## find -name "file" -exec rm -rf {} \;

This command will first find the file and then delete it automatically.

In the figure Fig-6 you can seen that before using the command we have file2.txt but after using the command it will find for the file and then delete it   automatically.

![Untitled Diagram drawio (12)](https://user-images.githubusercontent.com/110509375/185384984-982a712f-bf3b-43c0-8e12-22bfe0f6160c.png)

          Fig-6: Find_delete command usage

![Untitled design (3)](https://user-images.githubusercontent.com/110509375/185393806-a69b14b7-3d3c-4363-ba05-56a30a71bafd.gif)

          GIF-5: giphy for find_delete command

GitHub link: https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_BJT/find_commands/find_delete.csh

## find -mtime no_of_days

This command is used to find files which are created on specific date and time.

In the below figure Fig-7 you can see that by using the command 'find -mtime -5' it will search for all the files which are created 5 days before on your   system.

![find modifi](https://user-images.githubusercontent.com/110447489/185388839-7ddd366f-461b-4013-9eba-7c30e5523eb6.jpg)

            Fig-7: Find_modified command usage

![Untitled design](https://user-images.githubusercontent.com/110447489/185394338-fabd5151-97bf-4d50-a29b-97db2d105229.gif)

            GIF-6: giphy for find_modified command

GitHub link: https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_BJT/find_commands/find_modified.csh

---

****To learn grep command :**** https://github.com/muneeb-mbytes/linux_course/wiki/grep-command
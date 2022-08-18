# Tail command:
"tail" command is the complementary of head command. The tail command, as the name implies, print the last 'n' number of data of the given input. By default it prints the last 10 lines of the specified files.

![Block_diagram_tail (1)](https://user-images.githubusercontent.com/110398433/185206547-07689453-b371-4ee6-beb6-d8a91293c043.png)



               **Fig-1:** These are the variations in "tail" command


## **Cheat Sheet for all variations of "tail" commands:**

**Sr.no**| **cd commands with different variations**     | **description**                                                                      | 
|:---|:-----------------------------------------------|:-------------------------------------------------------------------------------------|
1|[tail file_name](https://github.com/muneeb-mbytes/linux_course/wiki/Tail-commands/_edit#tail-file_name) | Prints last n lines of a file (default 10 lines).|
2|[tail -n](https://github.com/muneeb-mbytes/linux_course/wiki/Tail-commands/_edit#tail--n-file_name) | Prints last n lines of a file.|
3|[tail -c -n](https://github.com/muneeb-mbytes/linux_course/wiki/Tail-commands/_edit#tail--c--n-file_name) | Prints only n bytes from last, of a file.|
4|[tail -c +n](https://github.com/muneeb-mbytes/linux_course/wiki/Tail-commands/_edit#tail--c-n-file_name) | Prints only n bytes from the top, of a file.|
5|[tail -q](https://github.com/muneeb-mbytes/linux_course/wiki/Tail-commands/_edit#tail--q-file_name1-file_name2-no-precedes) | Prints the data without the precedes of file_name.|
6|[tail file1 file2](https://github.com/muneeb-mbytes/linux_course/wiki/Tail-commands/_edit#tail-file_name1-file_name2-precedes) | Prints the data with the precedes of file_names.|
7|[tail -v](https://github.com/muneeb-mbytes/linux_course/wiki/Tail-commands/_edit#tail--v-file_name) | Prints the data with including the file_name.|
8|[tail --version](https://github.com/muneeb-mbytes/linux_course/wiki/Tail-commands/_edit#tail---version) | Gives the version of tail running on system.|
9|[tail --help](https://github.com/muneeb-mbytes/linux_course/wiki/Tail-commands/_edit#tail---help) | Gives all possible variations available in tail.|
10|[Pipe in tail](https://github.com/muneeb-mbytes/linux_course/wiki/Tail-commands/_edit#pipe-in-tail) | Application using tail.|





## Different Variations of Tail Command:

## tail file_name

This command is used to print the last n lines that is by default 10 lines. 

In the below Fig-2 you can see that initially all the contents are displayed and while after using the command it is going to print only the last 10 lines  so that it started from Telangana and ended at Himachal Pradesh. 

![tail](https://user-images.githubusercontent.com/110398433/185084545-65fdeb70-7b4f-45a7-bfe6-7036b33b0801.png)

               ### Fig-2: Usage of tail file_name command.


![tail_gif](https://user-images.githubusercontent.com/110398433/185194755-d0aa387c-3a17-467d-86ba-d730871f7e4e.gif)

       
               GIF-1: giphy for tail file_name command.

GitHub Link: https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_BJT/tail_command/tail.csh


## tail -n file_name

This command prints the last 'n' lines instead of last 10 lines. 'n' is mandatory to be specified in command otherwise it displays an error.

In the below Fig-3 you can see that initially all the contents are displayed and after using the command tail -3 it is going to print only the last 3 lines  so that it started from Punjab and ended at Himachal Pradesh.

![tail_num](https://user-images.githubusercontent.com/110398433/185087673-7068dfe1-0dc8-48b4-9d88-e77694880ae9.png)

               ### Fig-3: Usage of tail -n file_name command.

![tail_num_gif](https://user-images.githubusercontent.com/110398433/185194830-88b798f9-f778-4b7e-890f-cd2ade914da8.gif)


               GIF-2: giphy for tail -n file_name command.

GitHub Link: https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_BJT/tail_command/tail_num.csh



## tail -c -n file_name

This command prints the last 'n' bytes from the file specified. Any newline encounter counts as a single character, so if tail prints out a newline, it will count it as a byte. In this option it is mandatory to write -c followed by positive or negative num depends upon the requirement. By +n, it displays all the data after skipping num bytes from starting of the specified file and by -n, it displays the last num bytes from the file specified.

In the below Fig-4 you can see that initially all the contents are displayed and after using the command and as we used tail -c -20 it is gonna count all the last 20 bytes of the file and print only them.

![tail_bytes_neg (1)](https://user-images.githubusercontent.com/110398433/185089913-162d35fd-2ff4-4d10-b46f-24952ba304a9.png)

               ### Fig-4: Usage of tail -c -n file_name command.

![tail_bytes_neg_gif](https://user-images.githubusercontent.com/110398433/185194954-ee7295fa-bed7-404c-898c-80ba47af5d07.gif)


               GIF-3: giphy for tail -c -n file_name command.

GitHub Link: https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_BJT/tail_command/tail_bytes.csh


## tail -c +n file_name

This command prints the last 'n' bytes from the file specified. Any newline encounter counts as a single character, so if tail prints out a newline, it will count it as a byte. In this option it is mandatory to write -c followed by positive or negative num depends upon the requirement. By +n, it displays all the data after skipping num bytes from starting of the specified file and by -n, it displays the last num bytes from the file specified.

In the below Fig-5 you can see that initially all the contents are displayed and after using the command and as we used tail -c +20 it is gonna count all the first 20 bytes of the file and print only them.

![pos_bytes](https://user-images.githubusercontent.com/110398433/185149561-42e1c4f8-aec8-43a1-874d-d6dc9017f5f4.png)


               ### Fig-5: Usage of tail -c +n file_name command.

![tail_bytes_pos_gif](https://user-images.githubusercontent.com/110398433/185195034-33db2a8d-363a-4d39-b198-6343c8f8cc77.gif)


               GIF-4: giphy for tail -c +n file_name command.

GitHub Link: https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_BJT/tail_command/tail_bytes_positive.csh

## tail -q file_name1 file_name2 (no precedes)

This command is used if more than 1 file is given. Because of this command, data from each file is not precedes by its file name.

In the below Fig-6 you can see that by using tail -q command it does not print file names but it displays as together two different file contents. File.txt consists of state names and file1.txt consists its's capitals. It continues to print the file2 after the contents of file1 (by default last 10).


![tail_quite_no_preced (1)](https://user-images.githubusercontent.com/110398433/185195504-4d3091c3-6db5-448b-8bed-702b9318606b.png)


               ### Fig-6: Usage of tail -q file_name1 file_name2 command.

![tail_quite_gif](https://user-images.githubusercontent.com/110398433/185195435-9a837393-8cb7-474f-ab68-c6f20c2c1001.gif)

               GIF-5: giphy for tail -q file_name1 file_name2 command.

gitHub Link: https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_BJT/tail_command/tail_no_preceding.csh


## tail file_name1 file_name2 (precedes)

This command is used if more than 1 file is given. Because of this command, data from each file will precedes by its file name.

In the below Fig-7 you can see that by using this command it does print the file names as precedes and displays two different file contents. It first prints the file name1 and all the contents and prints file name2 and all the contents in it (by default last 10).

![tail_quite_preced_modified (1)](https://user-images.githubusercontent.com/110398433/185153414-44ed5ede-4228-47bc-b125-766d93280efd.png)


               ### Fig-7: Usage of tail file_name1 file_name2 command.

![tail_preceding_gif](https://user-images.githubusercontent.com/110398433/185195306-0c9a7e36-c947-4b75-a031-e1daaa65efc5.gif)

               GIF-6: giphy for tail file_name1 file_name2 command.

GitHub Link: https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_BJT/tail_command/tail_preceding.csh

## tail -v file_name

This command is used only if 1 file is given. By using this option, data from the specified file is always preceded by its file name.

In the below Fig-8 you can see that by using this command you can first display the corresponding file name and the contents in it (by default last 10).

![verbose (1)](https://user-images.githubusercontent.com/110398433/185202410-ff25df4d-b70c-402f-b6e7-8b8cfb594e12.png)


              ### Fig-8: Usage of tail -v file_name command.


![tail_verbose_gif](https://user-images.githubusercontent.com/110398433/185196398-5d1e4fa5-2e04-4516-9254-573e1d8e89bc.gif)


               GIF-7: giphy for tail -v file_name command.

GitHub Link: https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_BJT/tail_command/tail_verbose.csh


## tail --version

This command is used to display the version of tail which is currently running on your system.

In the below Fig-9 you can see that by using this command we can see the tail version running on my system.

![version (1)](https://user-images.githubusercontent.com/110398433/185202258-948eb6d4-e0df-401f-b013-4d07f7bedeca.png)

                 ### Fig-9: Usage of tail --version command.



## tail --help

This command is used to display all possible variations of tail command.

In the below Fig-10 you can see that by using this command we can see all possible variations of tail command.

![tail_help](https://user-images.githubusercontent.com/110398433/185197457-1fcd6185-51da-4e31-b6ce-2e9485c52711.png)

                ### Fig-10: Usage of tail --help command.


## Pipe in tail

This command is application based usage of tail command.

In the below fig-11 you can see that first head -7 command is used so that it takes first seven lines from the file and piped to tail -3 i.e, the first seven lines are given as input to tail command and tail -3 command takes last three lines from those seven lines and is routed(saved in) to list.txt. Now if you give cat list.txt it will have only last 3 lines.


![hi](https://user-images.githubusercontent.com/110398433/185301373-41c5204e-d422-458c-b52e-d22af4af1089.png)


 
               ### Fig-11: Application usage using Head and pipe concept

![tail_pipe_gif](https://user-images.githubusercontent.com/110398433/185199600-78c4aafa-70f2-4f57-89ca-84bf3cbbeb6c.gif)

               GIF-10: giphy for tail application.

GitHub Link: https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_BJT/tail_command/tail_application.csh




## Errors

Please check the syntax before pressing enter button. If the syntax is wrong it will show error as below.

![tail_error](https://user-images.githubusercontent.com/110398433/185198019-79a50175-1b1d-41f5-893e-fbd89206dfe4.png)

               ### Fig-12: Syntax error of tail command.

## Solution
Please look out for spellings and spaces between the words.

![tail_error_gif](https://user-images.githubusercontent.com/110398433/185198385-a4a61143-ec86-462c-9d9c-f5b8da9c3743.gif)

               GIF-11: giphy for solution for syntax error of tail command.














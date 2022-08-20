# head _command
head command is a command-line utility, which prints the first 10 lines of the specified files. If more than one file name is provided then data from each file is preceded by its file name.

![Untitled Diagram drawio](https://user-images.githubusercontent.com/110509375/185039692-0ce2764c-aa9a-424f-8beb-368791190072.png)

          Fig-1: All variations of head command

### Cheat sheet of **head** command

| **head commands**     | **description**                                                                      | 
|:-----------------------------------------------|:-------------------------------------------------------------------------------------|
|[head](https://github.com/muneeb-mbytes/linux_course/wiki/head-command/_edit#head-file-_name)| prints only the first 10 lines of the file |
|[head -c <num> [file_name]](https://github.com/muneeb-mbytes/linux_course/wiki/head_command#head--c) | it prints the number of characters or bytes as mentined |
|[head -n <num> [file_name]](https://github.com/muneeb-mbytes/linux_course/wiki/head_command/_edit#head) | show the specified number of lines
|[head -q [file_name]](https://github.com/muneeb-mbytes/linux_course/wiki/head_command/_edit#head--q) | don't separate the content of multiple files with a file name tag |
|[head -v [file_name]](https://github.com/muneeb-mbytes/linux_course/wiki/head_command/_edit#head--v) |show the file name tag |
|[head file1 file2](https://github.com/muneeb-mbytes/linux_course/wiki/head_command/_edit#head-file1-file2)| prints the first 10 lines of each file|


##  head [file _name]

In the below Fig-2 its showing that printing the first 10 lines defaultly when we use head file _name.

![Untitled Diagram drawio (4)](https://user-images.githubusercontent.com/110509375/185342276-d8ba9009-50b6-4230-8fca-accc22efe403.png)

          Fig-2: head[file_name]

![gif-head (2)](https://user-images.githubusercontent.com/110509375/185126304-551442c9-fa8d-4899-b9e4-943f7daa8fd4.gif)

         GIF-1: giphy for head[file_name]

Github link: https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_BJT/head_commands/head.csh


## head -c
The 'head -c' command counts the number of bytes/characters of a file.

### syntax
head -c [number] [file _name]

In this Fig-3 it shows the number of bytes or characters which we mentioned .Here each character is considered as one byte and it also considers the spaces and lines as the bytes. so here we used the head -c 60 file_name it considered only 60 characters including spaces and lines too.

![Untitled Diagram drawio](https://user-images.githubusercontent.com/110509375/185542701-1618af68-8f94-4034-b5d4-606caeb18621.png)


          Fig-3: head -c <num> [file_name]

![gif-byte](https://user-images.githubusercontent.com/110509375/185137257-2ff29b6a-8e82-4573-8a66-bbc6613f0d70.gif)

          GIF-2: giphy for head -c <num> [file_name]

Github link: https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_BJT/head_commands/head_bytes.csh


## head
The 'head -n' option displays specified number of lines.

### syntax 
head -n [number] [file _name]

In the below Fig-4 we are considering the numbers of lines to be printed as we mentioned. Here i considered head -n8 file_name its prints the only first 8 lines of the file.

Here head -n <num> file _name (or) head -n<num> file _name same.

![Untitled Diagram drawio (5)](https://user-images.githubusercontent.com/110509375/185355957-da30ed3e-20df-4c01-99d6-c908b5b38c54.png)

          Fig-4: head -n <num> [file_name]

![gif-lines](https://user-images.githubusercontent.com/110509375/185119445-a3618dda-d373-4c3c-9c5e-3154647c84da.gif)

          GIF-3: giphy for Fig-4: head -n <num> [file_name]

Github link: https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_BJT/head_commands/head_lines.csh


## head -v
To display the file name before output we use verbose (-v)

### syntax
head -v [file _name]

In the below Fig-5 we can see the contents with the file _name.Here we have considered head -v file _name command it prints the first 10 lines of the file with the file name.

![Untitled Diagram drawio (2)](https://user-images.githubusercontent.com/110509375/185336786-654cffa1-248f-429c-8a1f-454e41037886.png)

          Fig-5: head -v file_name

![gif-verbose (3)](https://user-images.githubusercontent.com/110509375/185115853-c756521e-0dfb-443c-be07-df52130ce374.gif)

          GIF-4: giphy for head -v file_name

Github link: https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_BJT/head_commands/head_verbose.csh


## head -q
Display the content without the filename.

### syntax
head -q [file _name] [file2_name]

In Fig-6 we can see the contents without the file name .Here we have considered the 2  files and we used the head -q file1 file2 command it gives us the contents without file name regardlessly as one file.

![Untitled Diagram drawio (6)](https://user-images.githubusercontent.com/110509375/185356505-dfd22789-f83e-400c-8e7f-ca35fae72799.png)

          Fig-6: head -q [file1] [file2]

![gif-quiet](https://user-images.githubusercontent.com/110509375/185098356-c58565aa-100f-4b27-bf84-ce18a64eaa79.gif)

          GIF-5: giphy for head -q [file1] [file2]

Github link: https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_BJT/head_commands/head_quiet.csh


## head [file1] [file2]
This command prints the first 10 lines of each file.

### syntax
In Fig-7 we can see that first 10 lines of each file wih file names.Here we have used the head [file1_name] [file2_name] command
so it prints only first 10 lines of the each file.

![Untitled Diagram drawio (7)](https://user-images.githubusercontent.com/110509375/185357881-4fe2a7f1-f4ac-4d2a-bf30-f093944b6bf8.png)

          Fig-7: head [file1_name] [file2_name]

![gif-multiple](https://user-images.githubusercontent.com/110509375/185223581-d37ff0d1-4b96-43ca-b4dd-27eea1025e3b.gif)

          GIF-6: giphy for head [file1_name] [file2_name]

GitHub link: https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_BJT/head_commands/head_mutliple.csh

---

****To learn tail command**** : https://github.com/muneeb-mbytes/linux_course/wiki/tail-command
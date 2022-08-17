****# head _command
head command is a command-line utility, which prints the first 10 lines of the specified files. If more than one file name is provided then data from each file is preceded by its file name.

![Untitled Diagram drawio](https://user-images.githubusercontent.com/110509375/185039692-0ce2764c-aa9a-424f-8beb-368791190072.png)



##  syntax
head [file _name]

In the below fig-1 its showing that printing the first 10 lines defaultly when we use head file _name.

![headfile](https://user-images.githubusercontent.com/110509375/185112185-2905728b-f40c-4f4e-8be3-4c29432d1f33.png)

                                             *Fig-1*

![gif-head (2)](https://user-images.githubusercontent.com/110509375/185126304-551442c9-fa8d-4899-b9e4-943f7daa8fd4.gif)

## Github lab link:https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_BJT/head/head.csh



## Options in head
## syntax
head [option] ..[file _name]
## head -c
The 'head -c' command counts the number of bytes/characters of a file.
### syntax
head -c [number] [file _name]

In this fig-2 it shows the number of bytes or characters which we mentioned .Here each character is considered as one byte and it also considers the spaces and lines as the bytes.

![bytesfile](https://user-images.githubusercontent.com/110509375/185122760-8b0f52d4-08cd-45e3-ad28-dcc44bc1daef.png)

                                           *FIG-2*
![gif-byte](https://user-images.githubusercontent.com/110509375/185137257-2ff29b6a-8e82-4573-8a66-bbc6613f0d70.gif)
## Github lab link:https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_BJT/head/head_bytes.csh


## head -n 
The 'head -n' option displays specified number of lines.
### syntax 
head -n [number] [file _name]
![linesfile](https://user-images.githubusercontent.com/110509375/185115144-a784fce0-d031-4a11-b263-e23531c285a9.png)
![gif-lines](https://user-images.githubusercontent.com/110509375/185119445-a3618dda-d373-4c3c-9c5e-3154647c84da.gif)
## Github lab link:https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_BJT/head/head_lines.csh



## head -v
To display the file name before output we use verbose (-v)
### syntax
head -v [file _name]
In the below fig-3 we can the have contents  

![verbosefile](https://user-images.githubusercontent.com/110509375/185110984-118ea2d7-926f-4c80-ab91-fbce5635931f.png)





![gif-verbose (3)](https://user-images.githubusercontent.com/110509375/185115853-c756521e-0dfb-443c-be07-df52130ce374.gif)
## Github lab link:https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_BJT/head/head_verbose.csh



## head -q
Display the content without the filename.
### syntax
head -q [file _name]

![quietfile](https://user-images.githubusercontent.com/110509375/185109055-bfd52634-0347-4d24-9898-d3d0d8b864ee.png)


![gif-quiet](https://user-images.githubusercontent.com/110509375/185098356-c58565aa-100f-4b27-bf84-ce18a64eaa79.gif)

## Github lab link:https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_BJT/head/head_quiet.csh







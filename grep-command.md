# GREP COMMAND 

The figure.1. represents the different variation of grep command.


![grep-Page-4 drawio](https://user-images.githubusercontent.com/110447788/185374769-287782c1-d9dd-4ba6-88c4-0ee98045b3d7.png)

                      Figure.1. Different variation of grep command

Grep is a commonly used command in Linux (or Unix) to search through 1 or more files for a pattern or word.

 'GREP' Stands for "global regular expression print".
The grep filter searches a file for a particular pattern of characters, and displays all lines that contain that pattern. The pattern that is searched in the file is referred to as the regular expression.

**Syntax**:   grep [options] pattern [files]
S.no |grep commads|Description|
:-----|:-------------|:--------|
1.|[grep](https://github.com/muneeb-mbytes/linux_course/wiki/grep-command#grep-command-with-no-argument--)|searches for a string in one file|
2.|[grep -i](https://github.com/muneeb-mbytes/linux_course/wiki/grep-command#grep--i)|searches for string with case-insensitive|
3.|[grep -c](https://github.com/muneeb-mbytes/linux_course/wiki/grep-command#grep--c)|Gives the count of string in that file|
4.|[grep -l](https://github.com/muneeb-mbytes/linux_course/wiki/grep-command#grep--l)|Gives list of files names only|
5.|[grep -o](https://github.com/muneeb-mbytes/linux_course/wiki/grep-command#grep--o)|print only matched part of string|
6.|[grep -n](https://github.com/muneeb-mbytes/linux_course/wiki/grep-command#grep--n)|prints string along with line number|
7.|[grep -v](https://github.com/muneeb-mbytes/linux_course/wiki/grep-command#grep--v)|prints the lines except the string is present|
8.|[grep -r](https://github.com/muneeb-mbytes/linux_course/wiki/grep-command#grep--r)|checks the string in entire directory|
9.|[grep -e](https://github.com/muneeb-mbytes/linux_course/wiki/grep-command#grep--e)|searches for multiple strings in one file|

## grep command with no argument - 
This command is use to find the string or a particular pattern in one file.


**Syntax** : grep string file_name


The below figure shows how to find strings in one or more than files.

![grep 3 1 drawio](https://user-images.githubusercontent.com/110447788/185337304-ae432861-e698-4343-8b08-1964c51e575d.png)

                        Figure.2. Usage of grep command

![grep](https://user-images.githubusercontent.com/106074838/185327706-49166093-023e-4cf5-a8b5-a52e1d698a93.gif)  

                                               GIF.1. grep output GIF
**Github lab link** : https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_SiliconCrew/grep_commands/grep.csh
***
  



There are different options of grep command and these are -
## grep -i 

The -i flag is shorthand for --ignore-case.
This command is use for case insensitive search . The -i option enables to search for a string case insensitively in the given file. 

**Syntax** : grep -i string File_name 
 
The figure below shows how to use grep -i command for case sensitive search. 

![Untitled Diagram-Page-15 drawio](https://user-images.githubusercontent.com/110447788/185381145-ae771e7f-609a-4247-9c84-6954db3b8a31.png)

 
                        Figure.3. Usage of grep -i command

![grep -i1](https://user-images.githubusercontent.com/106074838/185328579-135fdc41-ff6b-428b-b94e-1ccc7f8b39bb.gif)  


                                               GIF.2. grep -i output GIF
**Github lab link** : https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_SiliconCrew/grep_commands/grep_i.csh


***


## grep -c 
This command is use  to displaying the count of number of matches of the given string or pattern .

**Syntax** : grep -c string <file_name>  

The below figure displaying the count of number of matches .

![Untitled Diagram-Page-13 drawio](https://user-images.githubusercontent.com/110447788/185382618-a0ef6af9-375f-43c2-b6e4-953557a98def.png)



                     Figure.4. Usage of grep -c command

![grep_c](https://user-images.githubusercontent.com/106074838/185316126-29a41c7b-faa7-4656-a9e5-f4b6be75034a.gif)  


                                               GIF.3. grep -c output GIF
**Github lab link** : https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_SiliconCrew/grep_commands/grep_c.csh


***

## grep -l
This command is use to display the file name in which the string or pattern matches . It just display the file name .

**Syntax** : grep -l string *

                 OR 

            grep -l string file_name file_name file_name file_name  (list all the file name in which we want to check the string )

The below figure display the file in which string is matches.

![grep -l drawio](https://user-images.githubusercontent.com/110447788/185451027-74e32b3e-6c7f-41c9-a657-230fc8eb0f29.png)


                      Figure.5. Usage of grep -l command

![grep -l](https://user-images.githubusercontent.com/106074838/185386052-e22f29d7-0554-4126-93ec-70bd13cb952c.gif)  
  
                                               GIF.4. grep -l output GIF


**Github lab link** : https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_SiliconCrew/grep_commands/grep_l.csh


***


## grep -o 

This command only display the matched string or pattern  in file . It gives output  , the only matched string or pattern .

**Syntax** : grep -o string file_name 

The below figure shows the matched string or pattern in a file. 

![Untitled Diagram-Page-18 drawio](https://user-images.githubusercontent.com/110447788/185355104-c0b8b4d3-8c82-4242-a702-e286e5fc420f.png)

                       Figure.6. Usage of grep -o command
 
![grep -o](https://user-images.githubusercontent.com/106074838/185342978-06bfc764-3407-42ab-9c35-76846807004c.gif)  

                                               GIF.5. grep -o output GIF


**Github lab link** : https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_SiliconCrew/grep_commands/grep_o.csh


***


## grep -n 
This command is use to show the line number of file with the line matched string or pattern.

**Syntax** : grep -n string file_name  

The below figure shows the line number of file with the line matched string.

![grep 1 4 drawio](https://user-images.githubusercontent.com/110447788/185357651-ae3cf09e-2177-47b1-8555-dab662ba0be4.png)

                          Figure.7. Usage of grep -n command


![grep -n](https://user-images.githubusercontent.com/106074838/185332499-781276df-580a-42ee-b46e-9d848c3af15f.gif)  
 
                                               GIF.6. grep -n output GIF   


**Github lab link** : https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_SiliconCrew/grep_commands/grep_n.csh


***


## grep -v 

This command is use to display the lines that are not matched with the specified search string/pattern in the file . This command use the -v flag along with grep to invert the search. The -v flag is shorthand for --invert-match. This means the search will return all non-matching lines in a file the pattern you are searching for.

**Syntax** : grep -v string file_name 
 
The below figure shows the lines that are not matched with specified search string.  

![grep-Page-11 drawio (1)](https://user-images.githubusercontent.com/110447788/185382708-ef7db56d-4319-4d49-b87a-7e924de694df.png)  
 

                        Figure.8. Usage of grep -v command

![grep -v](https://user-images.githubusercontent.com/106074838/185387506-e22675de-64b9-41e7-827a-6c8ac52410a4.gif)   
 
                                               GIF.7. grep -v output GIF


**Github lab link** : https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_SiliconCrew/grep_commands/grep_v.csh

***
## grep -r

This command is use when you want to search through multiple files or you are unsure what file contains a pattern you can search recursively through a directory with grep and the -r flag. The -r flag is shorthand for --recursive.

The command will use grep, the -r flag, the pattern/string you want to search for, and the path of the directory to search in.
This command will search the string/pattern in each file of the given directory .

**Syntax **: grep -r path/directory

The below figure shows it will search recursively through the directory with command.  

![grep -r9 drawio](https://user-images.githubusercontent.com/110447788/185450673-1adfef72-6c4d-428b-b000-44026a1ca9ec.png)


                       Figure.9. Usage of grep -r command

![grep -r](https://user-images.githubusercontent.com/106074838/185387439-655610c6-4509-4ed0-a4d8-1cb87b9fd191.gif)  

                                               GIF.8. grep -r output GIF 


**Github lab link** : https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_SiliconCrew/grep_commands/grep_r.csh


***

## grep -e 

This command is use to search for different pattern/string in more than one file  in one step . grep command specifies expression with -e option .

**Syntax** : grep -e string -e string -e string file_name

The below figure display how to search for different pattern in more than one file.  

![grep -e0 drawio](https://user-images.githubusercontent.com/110447788/185450817-d1f8c608-4a50-4bb5-90b5-498efc05f13b.png)


                       Figure.10. Usage of grep -e command

![grep -e](https://user-images.githubusercontent.com/106074838/185387734-8aa1616c-88af-4a14-9057-e9a45cf46d43.gif)  

                                               GIF.9. grep -e output GIF 


**Github lab link** : https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_SiliconCrew/grep_commands/grep_e.csh


***


## grep --help
 
This command is use  to learn more on Grep command usage . By running this command , it will show all the flag options with their uses.

**Syntax** : grep --help


***

**To learn vimdiff**:https://github.com/muneeb-mbytes/linux_course/wiki/vimdiff


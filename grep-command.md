# GREP COMMAND 

Grep is a commonly used command in Linux (or Unix) to search through 1 or more files for a pattern or word.

 'GREP' Stands for "global regular expression print".
The grep filter searches a file for a particular pattern of characters, and displays all lines that contain that pattern. The pattern that is searched in the file is referred to as the regular expression.

**Syntax**:   grep [options] pattern [files]
## grep command with no argument - 
This command is use to find the string in one file or more than one files .


**Syntax** : grep <string> <file_name> <file_name>

1. Search string in one file .

**Syntax** : grep <string> <file_name>

**lab and snap add** -

The below figure shows how to find strings in one or more than files.

![grep 3 1 drawio](https://user-images.githubusercontent.com/110447788/185337304-ae432861-e698-4343-8b08-1964c51e575d.png)

                        Figure.2. Usage of grep command

![grep](https://user-images.githubusercontent.com/106074838/185327706-49166093-023e-4cf5-a8b5-a52e1d698a93.gif)  


2.Search string in more than one file.

**Syntax** : grep "<string>" <file_name> <file_name> <file_name>

**lab and snap add** 
***
  



There are different options of grep command and these are -
## grep -i 

The -i flag is shorthand for --ignore-case.
This command is use for case sensitive search . The -i option enables to search for a string case insensitively in the given file. 

**Syntax** : grep -i "<string>" <File_name>

**Lab and snap add** 
 
The figure below shows how to use grep -i command for case sensitive search. 

![grep 2 3 drawio](https://user-images.githubusercontent.com/110447788/185339588-efe2beb4-0cb6-446f-8533-eb2b4be3f4e4.png)
 
                        Figure.3. Usage of grep -i command

![grep -i1](https://user-images.githubusercontent.com/106074838/185328579-135fdc41-ff6b-428b-b94e-1ccc7f8b39bb.gif)  


***


## grep -c 
This command is use  to displaying the count of number of matches of the given string or pattern .

**Syntax** : grep -c "<string>" <file_name>  

The below figure displaying the count of number of matches .

![grep2 2 drawio](https://user-images.githubusercontent.com/110447788/185353788-2adacadc-1df2-491c-ad83-036fc603857b.png)


                     Figure.4. Usage of grep -c command

![grep_c](https://user-images.githubusercontent.com/106074838/185316126-29a41c7b-faa7-4656-a9e5-f4b6be75034a.gif)  

**lab and snap** 


***

## grep -l
This command is use to display the file name in which the string or pattern matches . It just display the file name .

**Syntax** : grep -l <string>*

                 OR 

            grep -l "<string>" <file_name> <file_name> <file_name> <file_name>  (list all the file name in which we want to check the string )

The below figure display the file in which string is matches.

![grep -l drawio](https://user-images.githubusercontent.com/110447788/185366124-01909f78-3b87-46fa-a9db-735b0947bdf7.png)

                      Figure.5. Usage of grep -l command

**Lab and snap** : 


***


## grep -o 

This command only display the matched string or pattern  in file . It gives output  , the only matched string or pattern .

**Syntax** : grep -o "<string>" <file_name> 

The below figure shows the matched string or pattern in a file. 

![Untitled Diagram-Page-18 drawio](https://user-images.githubusercontent.com/110447788/185355104-c0b8b4d3-8c82-4242-a702-e286e5fc420f.png)

                       Figure.6. Usage of grep -o command
 
![grep -o](https://user-images.githubusercontent.com/106074838/185342978-06bfc764-3407-42ab-9c35-76846807004c.gif)  


**Lab**


***


## grep -n 
This command is use to show the line number of file with the line matched string or pattern.

**Syntax** : grep -n "<string>" <file_name>  

The below figure shows the line number of file with the line matched string.

![grep 1 4 drawio](https://user-images.githubusercontent.com/110447788/185357651-ae3cf09e-2177-47b1-8555-dab662ba0be4.png)

                          Figure.7. Usage of grep -n command

![grep -n](https://user-images.githubusercontent.com/106074838/185332499-781276df-580a-42ee-b46e-9d848c3af15f.gif)  


**lab** : 


***


## grep -v 

This command is use to display the lines that are not matched with the specified search string/pattern in the file . This command use the -v flag along with grep to invert the search. The -v flag is shorthand for --invert-match. This means the search will return all non-matching lines in a file the pattern you are searching for.

**Syntax** : grep -v "<string>" <file_name>  
![grep -v](https://user-images.githubusercontent.com/106074838/185340435-8e152634-ea17-491c-aeda-46b1a7f167e4.gif)  

**lab** :  
 


***

## grep ^

This command   use to matching the lines that start with a string . The ^ regular expression pattern specifies the start of a line. This can be used in grep to match the lines which start with the given string or pattern in that particular file .

**Syntax** : 


**Lab** : 



***
 
## grep $

This command is use to matching the lines that end with a string . The $ regular expression pattern specifies the end of a line. This can be used in grep to match the lines which end with the given string or pattern. 

**Syntax** : grep <string/pattern>$ <file_name>

**lab**



***
## grep -r

This command is use when you want to search through multiple files or you are unsure what file contains a pattern you can search recursively through a directory with grep and the -r flag. The -r flag is shorthand for --recursive.

The command will use grep, the -r flag, the pattern/string you want to search for, and the path of the directory to search in.
This command will search the string/pattern in each file of the given directory .

**Syntax **: grep -r path/directory

The below figure shows it will search recursively through the directory with command.


![grep -r9 drawio](https://user-images.githubusercontent.com/110447788/185366721-096f6ec4-4a3f-4930-83ca-05540a30d300.png)

                       Figure.9. Usage of grep -r command

**Lab Add**


***

## grep -e 

This command is use to search for different pattern/string in more than one file  in one step . grep command specifies expression with -e option .

**Syntax** : grep -e "string" -e "string" -e "string" <file_name> <file_name> <file_name>

The below figure display how to search for different pattern in more than one file.

![grep -e0 drawio](https://user-images.githubusercontent.com/110447788/185368129-7f98faa3-f515-4d73-9fd2-353b4a0f6a8b.png)

                       Figure.10. Usage of grep -e command

**lab add**


***

## grep -[option](n) 

This command is use to print particular number of lines after/before the search string . This command displays the specific number of lines in a file before/after a string match along with the matched string itself. 

### grep -A
-A prints the searched line and n lines after the result.
It will display N number of lines after the string is matched in the specified file including the matched string.

**Syntax** : $grep -A[Number of Lines(n)] "string" [file]  

**lab add** 


***
### grep -B 

 -B prints the searched line and n lines before the result.
 This command use to display N number of lines before the matched string in a specific file including the matched string .

**Syntax** : grep -B[Number of lines(n)] "string" [file_name] 


 **lab add** 


***

## grep --help
 
This command is use  to learn more on Grep command usage . By running this command , it will show all the flag options with their uses.

**Syntax** : grep --help

**lab add** : 


***




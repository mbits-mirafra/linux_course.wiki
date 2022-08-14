# GREP COMMAND 
 'GREP' Stands for "global regular expression print".
The grep filter searches a file for a particular pattern of characters, and displays all lines that contain that pattern. The pattern that is searched in the file is referred to as the regular expression.

**Syntax**:   grep [options] pattern [files]
## grep command with no argument - 
This command is use to find the string in one file or more than one files .
**Syntax** : grep <string> <file_name> <file_name>
1. Search string in one file .

**Syntax** : grep <string> <file_name>

**lab and snap add** -

2.Search string in more than one file.

**Syntax** : grep "<string>" <file_name> <file_name> <file_name>

**lab and snap add** 
***
 


There are different options of grep command and these are -
## grep -i 
This command is use for case sensitive search . The -i option enables to search for a string case insensitively in the given file. 

**Syntax** : grep -i "<string>" <File_name>

**Lab and snap add** 


***


## grep -c 
This command is use  to displaying the count of number of matches of the given string or pattern .

**Syntax** : grep -c "<string>" <file_name>

**lab and snap** 


***

## grep -l
This command is use to display the file name in which the string or pattern matches . It just display the file name .

**Syntax** : grep -l <string>*

                 OR 

            grep -l "<string>" <file_name> <file_name> <file_name> <file_name>  (list all the file name in which we want to check the string )


**Lab and snap** : 


***

## grep -w

This command by default, matches the given string/pattern even if it is found as a substring in a file. The -w option to grep makes it match only the whole words. 

**Syntax** : grep -w "<string>" <file_name>

**Lab and snap**



***


## grep -o 

This command only display the matched string or pattern  in file . It gives output  , the only matched string or pattern .

**Syntax** : grep -o "<string>" <file_name>

**Lab**


***


## grep -n 
This command is use to show the line number of file with the line matched string or pattern.

**Syntax** : grep -n "<string>" <file_name>


**lab** : 


***


## grep -v 

This command is use to display the lines that are not matched with the specified search string/pattern in the file .

**Syntax** : grep -v "<string>" <file_name>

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



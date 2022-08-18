# **echo command**
Echo is a simple command that simply prints its arguments on the terminal.  
It is mostly used in files to output status text to the terminal screen.

## **echo  command and its variations**  
The below figure shows echo command and its options.


![image](https://user-images.githubusercontent.com/110484152/185191066-257cc8ac-4419-4a96-943d-a71db5865129.png) 

  
                                          Figure 1: Echo command and its variations

## echo command cheat sheet

Sr No. | **echo commands with different options**         | **description**                                                                   | 
|:---|:------------------------------------------ | :-------------------------------------------------------------------------------------|
1|    | Display contents of working directory   |       
2|[ls *](https://github.com/muneeb-mbytes/linux_course/wiki/ls-commands#ls-1)        | Display directories with sub-directories| 
3|[ls -a](https://github.com/muneeb-mbytes/linux_course/wiki/ls-commands#ls--a) | Display hidden files/directories inside working directory|
4|[ls -l](https://github.com/muneeb-mbytes/linux_course/wiki/ls-commands#ls--l)   | List the contains of directories in table format|   
5|[ls -la](https://github.com/muneeb-mbytes/linux_course/wiki/ls-commands#ls--la)        | List the contains of directories including hidden file |      
 

The below figure shows that output of echo command and its actual output. 

![echo outline](https://user-images.githubusercontent.com/110484152/185201623-6a5d785a-5a47-405e-8a01-9f1140e0f46f.png)

                                           Figure 2: Echo command actual output  
 
The below figure shows that output of echo command and its actual output. 

![echo1 gif](https://user-images.githubusercontent.com/110484152/185114169-99936646-079b-4557-8cd3-6e43181b68b5.gif)   

                                             GIF.1 : Echo GIF   
 

****Link to GitHub lab**** :https://github.com/muneeb-mbytes/linux_course/blob/b7_team_kachori/echo_commands/echo.csh


---


## **Display strings using echo and \v**  
'\v' option uses to make vertical tab spaces. Using 'echo' command combine with special character like '\v' gives vertical alignment to output text.  
 
**syntax**:    
echo [option] [string]    

**Example**:   
echo -e "Hello\vWorld"    

The below output shows that the output text 'hello world' with vertical tab spaces.   
**Output**:  
Hello  
        World    
  
## **Display strings using echo and \t**  
'\t
' option uses to make horizontal tab spaces. Using 'echo' command combine with special character like '\t' gives horizontal alignment to output text.
 
**syntax**:   
echo [option] [string]   
 
**Example**:   
echo -e "Hello\tWorld"      

The below output shows that the output text 'hello world' with horizontal tab spaces.   
  
**Output**:  
Hello  World    
  
## **Writing to a file**  
The '>>' command holds the string and display the string in a file output.  

**syntax** :  
echo -e [string] >> file.txt      
cat file.txt  
     
**Example**:   
echo -e 'Hello, World' >> test.txt      
cat test.txt    

The below output shows that the string 'Hello, World' writes to a file 'test.txt' file and display using cat command.   
    
**output** :  
Hello World  

## **Printing the value of a variable**  

Declare a variable and set its value.    
echo %variable _name%  prints the value of variable.  

**syntax** :  
set variable _name=value  
echo %variable _name%  

**Example**:   
set var_1 = 'hello world'    
echo %var1%  

The below output shows that declare a variable name 'var_1' and store the 'hello world' value to var_1. Then display the stored value in 'var_1' using echo command.  

**Output**:   
hello world  

## **Displaying Command Outputs**  

**syntax**:   
echo "[string] $([command])  

[string]: The string you want to include with echo  
[command]: The command you want to combine with the echo command to display the result.  

**Example**:  
echo "This is the list of directories and files on this system: $(ls)"  

The below output shows that string combines with command. The string 'This is the list of directories and files on the system' combines with 'ls' command. Using 'ls' command it displays the list of files and directories   

**Output**:   
This is the list of directories and files on this system  
file.txt  
file1.txt  
dir1  
dir2  

## **Multiple echo outputs in one line**  

**Syntax**:  
echo [option] [string] \    
 
**Example**:   
echo -e  "hello \  
world \  
Good morning"

 
We can combine multiple echo outputs in one line using the above syntax. '-e ' option asks the echo command to interpret the escape characters.  
The output shows the combined outputs of echo command.   

**Output**:   
hello world Good morning  

---

****To learn clear command****: https://github.com/muneeb-mbytes/linux_course/wiki/clear_command
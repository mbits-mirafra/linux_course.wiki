# echo command
echo command in linux used to display line of text/string that are passed as an argument.It is mostly used in batch files to output status
text to the screen. 

## echo  command and its variations
![1s](https://user-images.githubusercontent.com/110484152/185010721-cfb733f8-e1b9-4090-87c2-7a7ab1a58584.png)

1. Displaying a string
   syntax :

   echo [option] [string]
   \v option used to make vertical tab spaces.
    echo -e "Hello \v World

   Output: Hello
                  World
2. Writing to a file
   Use > or >> to include the string in an echo command in a file, instead of displaying it as output:
   syntax :

   echo -e 'Hello, World' >> test.txt
   cat test.txt

   output : Hello World

3. Printing the value of a variable:
   We can declare a variable and set its value using the syntax.
   syntax:

   set variable_name=value
   echo %variable_name%

   echo %variable_name% print the value of variable.
   Example:
    set var_1 = 'hello world'
    echo %var1%

    Output: hello world

4. Displaying Command Outputs
    syntax:

   echo "[string] $([command])

   [string]: The string you want to include with echo
   [command]: The command you want to combine with the echo command to display the result. 
  
   Example: echo "This is the list of directories and files on this system: $(ls)"
   Output:  This is the list of directories and files on this system
            (Also displays the files and directories)
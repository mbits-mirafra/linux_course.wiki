###  vimdiff  - can edit two or three versions of a file with Vim.  

  **syntax**  vimdiff file1 file2 [file3] 
 
  **syntax** gvimdiff file1 file2 [file3]  
or   
  **syntax** vim -d file1 file2
  
 Vimdiff starts Vim on two (or three) files. file three is optional.

 
When you compare them manually, you might make a mistake, and it's easy to miss minute changes. Apart from that, finding changes in large files can be exhausting.
   
Each file gets its own window. The differences between the files are highlighted. This is a nice way to inspect changes and to move changes from one 
version to another version of the same file. and same as the gvim window also.   

in each window the 'diff' option will be set, which causes the differences to be highlighted.

In Figure we comparing the two files using Vimdiff command.  
        
![Untitled Diagram drawio (1)](https://user-images.githubusercontent.com/106074838/185373711-9d62a697-9e80-4419-8ae0-309081bf874c.png)  

There are 2 types of split window  
1. Horizonal split window  
2. Verifical split window   

1.$ diffsplit file_name
                                                                              
#This command is use to compare the file by split the screen (horizontally).  
#syntax : diffsplit filename  
 (which we want to compare)    

Getting the comparing of two files via split the screen horizontal .   

![Untitled Diagram drawio](https://user-images.githubusercontent.com/106074838/185382424-f40182c8-cb25-4726-b5db-b509df31a3f3.png)  

   

2.$ vimdiff filename filename 

#This command is use compare the two file via split the screen vertically .  
#syntax : :vimdiff <filename>   
or : vs  

Getting the comparing of two file by split the screen vertically.  
         		Navigating the screen    
![vimdiff _1](https://user-images.githubusercontent.com/106074838/185378427-9bb4c107-e5ec-4481-b4c0-c49990767f6e.PNG)    

**Switch between two windows**  

1.#ctrl+w    
#This command is use to switch the cursor from one window to other window.  
#syntax : ctrl+w  
#Clearing the screen.   
clear  
 
***

**To learn alias and unalias command**: https://github.com/muneeb-mbytes/linux_course/wiki/alias-and-unalias

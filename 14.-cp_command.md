# cp_command and it's variations

The below figure represents the cp command variations.

![cp command variations](https://user-images.githubusercontent.com/110448056/185395944-461676e3-fa9d-4ca1-b631-a7a9747c095b.png)
                           
                                       Figure.1.Representation of cp command variation

## ****copy command cheat sheet****

Sr No. | **copy command with different options**         | **description**                                                                   | 
|:---|:------------------------------------------ | :-------------------------------------------------------------------------------------|
1|[cp [source file] [destination file]](https://github.com/muneeb-mbytes/linux_course/wiki/cp_command#cp) | Copy the source file contents to destination file  |       
2|[cp -r [source file] [destination file]](https://github.com/muneeb-mbytes/linux_course/wiki/cp_command#cp--r)| Copies all files of the source files to the destination files | 
3|[cp --help](https://github.com/muneeb-mbytes/linux_course/wiki/cp_command#cp---help)|List all copy command options |

                   Tabular column.1. copy command cheat sheet


 
## **cp**  

   cp command is used to copy the source file contents to destination file. cp command copies the  files or directories. It creates an exact image of a file on a disk with different file name.

**syntax:** cp [source file] [destination file]  
   
**Example:** cp file1.txt file2.txt
    
The below figure shows the output of cp file1.txt file2.txt, where the file1 content is copied to file2.

![cp pic](https://user-images.githubusercontent.com/110484152/185111204-99495778-10e8-4024-a9fb-020bb1c979a3.png)

                                          Figure.1. cp command output

The below gif will show how copy command works in linux and copied happens in destination directory from source directory.
 
![copy_command](https://user-images.githubusercontent.com/110448056/185128151-c0749588-25d3-458c-b131-aa059dd573a9.gif)

                                           GIF.1. cp command gif

****Link to GitHub lab****:https://github.com/muneeb-mbytes/linux_course/blob/b7_team_kachori/cp_commands/copy.csh


---

## **cp -r**  
 
cp -r command copies all files of the source files to the destination files, creating any files when  needed. 'r'used  to indicate the recursive copying of directories.    


**syntax:** cp -r [source file] [destination file]  
  
**Example:** cp -r [source file] [destination file]  
  
**Note:-** If the Destination file doesn’t exist, cp creates it and copies content of source file recursively. If the destination file exists then copy the contents  of source file  to destination file.


The below figure shows the recursive copy operation and it's output.

![cp-r](https://user-images.githubusercontent.com/110448056/185145746-a127654e-b664-45e5-8003-fb2cb928987c.png)

                                           Figure.2. cp -r command output

The below gif shows the how cp -r command copies the contents from source directory to destination directory.

![cp-r_command](https://user-images.githubusercontent.com/110448056/185199317-f66fdc16-25aa-4b49-a563-b6b3d612624e.gif)

                                             GIF.2. cp -r command gif 


****Link to GitHub lab****:https://github.com/muneeb-mbytes/linux_course/blob/b7_team_kachori/cp_commands/cp-r.csh


---

## ****cp --help****

To list all cp command options, type cp --help. The system lists all available options.  

---

****To learn find command****: https://github.com/muneeb-mbytes/linux_course/wiki/find-command


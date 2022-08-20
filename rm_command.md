# **rm command**


rm stands for remove here. rm command is used to remove objects such as files, directories, symbolic links and so on from the file system like UNIX. 
         
The Figure.1. represents the remove command variation.

![Untitled Diagram drawio (18)](https://user-images.githubusercontent.com/110447788/185300186-a2a3428b-6eaf-4d92-91ab-15a7a722c8a7.png)
  
                                Figure.1. Representation of rm command variation

***
## Cheat Sheet for remove command
S.No | Remove Commands | Description|
:-----|:----------------|:-----------|
1.| [rmdir dir_name](https://github.com/muneeb-mbytes/linux_course/wiki/rm_commands#1-rmdir-dir_name) | Remove one  files or directory at a time|
2.| [rm -rf  dir_name1 dir_name2 dir_name3](https://github.com/muneeb-mbytes/linux_course/wiki/rm_commands#2-rm--rf-dir_name1-dir_name2-dir_name3)| Remove multiple directories |
3.| [rm -f file_name](https://github.com/muneeb-mbytes/linux_course/wiki/rm_commands/_edit#3-rm--f-file_name)|Remove the directory forcely|
4.| [rm -d dir_name](https://github.com/muneeb-mbytes/linux_course/wiki/rm_commands/_edit#4-rm--d-dir_name) | Remove the empty directory|

## **rmdir dir_name**
* "rm" stands for remove .
* rm command is used to remove objects such as files, directories, symbolic links and so on from the file system like UNIX.
 
_ Example: _rmdir manipal_b6_dummy_  _

The Figure.2. shows removing a directory or a file .

![Untitled Diagram-Page-3 drawio](https://user-images.githubusercontent.com/110447788/185224359-42e2c486-f760-4081-ab09-cf16d9ecbb7f.png)

                          Figure.2. Usage of rmdir command .

The  GIF-1 shows the whole process from sourcing scripting file till the output.

![rm_single](https://user-images.githubusercontent.com/106074838/185116245-ff0628c4-5766-4324-92e3-c638e490e322.gif)  

                         GIF-1: rmdir directory_name gif.

**Github lab link**: https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_SiliconCrew/rm_commands/single_dir_rm.csh


***


## **rm -rf dir_name1 dir_name2 dir_name3**
* This command is use to delete the multiple directories .   
_ Example: _rm -rf manipal_b5_dummy manipal_b6_dummy_   _
 _Here, manipal_b5_dummy and manipal_b6_dummy directories are deleted.  _

The Figure.3. shows how to remove multiple directories .

![rm2drawio](https://user-images.githubusercontent.com/110447788/185225536-b7f96dfc-ecbc-41ee-85db-f14e05323dea.png)

                         Figure.3. Usage of rm -rf command 

The  GIF-2 shows the whole process from sourcing scripting file till the output.

![rm_mul](https://user-images.githubusercontent.com/106074838/185121271-6b475f82-f391-4e72-952a-2d3856172b97.gif)  

                         GIF-2:  rm -rf directory_names command gif

**Github lab link**: https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_SiliconCrew/rm_commands/multiple_dir_rm.csh


***

## **rm -f file_name**
* Flag "f" stands for force deletion 
* If a file is write protected. The -f option overrides this minor protection and removes the file forcefully.


**_Note: -f option of rm command will not work for write-protect directories._**
_Example: _rm -f myfile.txt yourfile.txt_   _
_Here, files named myfile.txt and yourfile.txt both files will be deleted.  _

The Figure.4. shows how to remove multiple files .

![rm44 drawio](https://user-images.githubusercontent.com/110447788/185225884-8b847dc9-a439-4541-a577-880fbd38364c.png)

                         Figure.4. Usage of rm -f command .

The  GIF-3 shows the whole process from sourcing scripting file till the output.

![rm_file](https://user-images.githubusercontent.com/106074838/185128986-29937eed-899d-4480-b842-f3faf0c730e3.gif)  

                          GIF-3:  rm -f file_names command gif

**Github lab link**: https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_SiliconCrew/rm_commands/file_rm.csh

***

## **rm -d dir_name**
This command is used to delete the empty directories only.  
_Example: _rm -d linux_basics_   _

The Figure.5. shows how to delete empty directories .

![Untitled Diagram-Page-6 drawio (1)](https://user-images.githubusercontent.com/110447788/185226415-3dc4ff48-ed0b-4249-ae84-c5d8ef508801.png)

                             Figure.5. Usage of rm -d command .

The GIF-4 shows the whole process from sourcing scripting file till the output.

![rm_empty](https://user-images.githubusercontent.com/106074838/185127387-adab4804-d1c8-452c-b408-fa00d4f2cc5e.gif)  

                        GIF-4:  rm -d directory_names command gif  
  
**Github lab link**: https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_SiliconCrew/rm_commands/empty_dir_rm.csh

***

**To learn vim/gvim**: https://github.com/muneeb-mbytes/linux_course/wiki/vim_gvim-commands
## rm --help

This command gives the details of rm commands .It shows all options and use of each option .

---

****To learn vim and gvim command :**** https://github.com/muneeb-mbytes/linux_course/wiki/vim_gvim-commands

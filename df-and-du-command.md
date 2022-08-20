# df and du command

df and du commands every system administrator runs frequently. while df command display how much disk space your file system is using and amount of available disk space for file system, du display files and directories disk usage on file system.

# df and du and it's variations

The below figure represents the df and du command variations.

![df-du](https://user-images.githubusercontent.com/110448056/185401670-8d86109e-e170-49ff-a2fc-37107e442d6f.png)
                           
                                       Figure.1.Representation of df and du command variation

## ****df and du command cheat sheet****

Sr No. | **df and du command with different options**         | **description**                                                                   | 
|:---|:------------------------------------------ | :-------------------------------------------------------------------------------------|
1|[df](https://github.com/muneeb-mbytes/linux_course/wiki/df-and-du-command#df) |  display how much disk space your file system is using and amount of available disk space for file system   |       
2|[df -h](https://github.com/muneeb-mbytes/linux_course/wiki/df-and-du-command#df--h)        | display size in its human readable (K, M, G) format| 
3|[du](https://github.com/muneeb-mbytes/linux_course/wiki/df-and-du-command#du) | display files and directories disk usage on file system|
4|[du -h](https://github.com/muneeb-mbytes/linux_course/wiki/df-and-du-command#du--h)   | display size in its human readable (K, M, G) format|
5|[df --help](https://github.com/muneeb-mbytes/linux_course/wiki/df-and-du-command#df---help)   | Give more information about df command|                                              
6|[du --help](https://github.com/muneeb-mbytes/linux_course/wiki/df-and-du-command#du---help)   | Give more information about du command|    

                                            Tabular column.1. df and du command cheat sheet

---

## df

The df (disk free) command, is used to display the information related to file systems about total space and available space.Disk space is shown in 1K blocks by default.

### Syntax :

df [OPTION]... [FILE]...

The below figure shows output of df command, which indicates filesystem, size in 1k blocks, used space, available space, use in percentage and disk use on a mounted filesystem in red box.

![df](https://user-images.githubusercontent.com/110448382/185102749-27bee068-47f4-4920-ace7-f8cb429429e3.png)

                                              Figure.1. df output

The below GIF shows the whole process from sourcing scripting file till the output.

![df](https://user-images.githubusercontent.com/110448382/185116613-02f4aaee-2f26-4f9c-93a3-3ec81ff71d7b.gif)

                                              GIF.1. df output GIF

****Link to GitHub lab****: https://github.com/muneeb-mbytes/linux_course/blob/b7_team_kachori/df_and_du_command/df.csh

---

## df -h

Use -h option to display size in its human readable (K, M, G) format.

The below figure shows output of df -h command, which indicates filesystem, size in human readable format, used space, available space, use in percentage and disk use on a mounted filesystem in red box.

![df-h](https://user-images.githubusercontent.com/110448382/185102797-1bb09b2d-8b2b-4c46-b546-35a62f6c47bb.png)

                                        Figure.2. df -h output

The below GIF shows the whole process from sourcing scripting file till the output.

![df-h](https://user-images.githubusercontent.com/110448382/185116664-36b1fda6-9bc7-4635-a427-fb6c5e3ccc26.gif)

                                     GIF.2. df -h output GIF

****Link to GitHub lab****: https://github.com/muneeb-mbytes/linux_course/blob/b7_team_kachori/df_and_du_command/df-h.csh

---

## du

The du (disk usage) command, is used to display information related to file system about estimate file space used under a particular directory or files.

### Syntax :

du [OPTION]... [FILE]...

The below figure shows output of du command, which indicates size and list of the contents current directory.

![du](https://user-images.githubusercontent.com/110448382/185102901-2aa309c0-eda8-46f4-978c-3286b5a03617.png)

                                        Figure.3. du output

The below GIF shows the whole process from sourcing scripting file till the output.

![du](https://user-images.githubusercontent.com/110448382/185116730-75d83990-fca3-4966-bc38-d0f7e5ed1f7e.gif)

                                        GIF.3. du output GIF

****Link to GitHub lab****: https://github.com/muneeb-mbytes/linux_course/blob/b7_team_kachori/df_and_du_command/du.csh

---

## du -h

Use -h option to display size in its human readable (K, M, G) format.

The below figure shows output of du command, which indicates size in human readable format and list of the contents current directory.

![du-h](https://user-images.githubusercontent.com/110448382/185102943-a4074ab0-7c86-430a-a7cf-7fe435bfeb5d.png)

                                       Figure.4. du -h output

The below GIF shows the whole process from sourcing scripting file till the output.

![du-h](https://user-images.githubusercontent.com/110448382/185116781-5da36761-2f2a-431e-857d-2f57cda50228.gif)

                                        GIF.4. du -h output GIF

****Link to GitHub lab****: https://github.com/muneeb-mbytes/linux_course/blob/b7_team_kachori/df_and_du_command/du-h.csh

---

## ****df --help****

To list all df command options, type df --help. The system lists all available options.  

---

## ****du --help****

To list all du command options, type du --help. The system lists all available options.  

---

****To learn symbolic links****: https://github.com/muneeb-mbytes/linux_course/wiki/symbolic-_links
# alias and unalias

## ****alias****

In Linux, an alias is a shortcut that references a command. An alias replaces a string that invokes a command in the Linux shell with another user-defined string. Aliases are mostly used to replace long commands, improving efficiency and avoiding potential spelling errors.  

****Syntax****: alias [alias_name] "[name]"

alias: Invokes the alias command.  
[alias_name]: Defines the new shortcut that references a command.  
[name]: Specifies the command the alias references.

****Example****: alias DK "Dilip Krishnappa"  

Here the alias command to create a temporary alias that lasts until the end of the current terminal session. For instance, creating DK as an alias for Dilip Krishnappa.  

The below figure shows the output of alias DK "Dilip Krishnappa".

![aliasnewphoto](https://user-images.githubusercontent.com/110412474/185180108-09fc3c3f-7930-4e48-8dce-7c0f33d137f8.jpg)

                                  Figure.1. Output of alias command


The below GIF shows the whole process from sourcing scripting file to till the output.  

![newalias](https://user-images.githubusercontent.com/110412474/185180290-0780888b-ed30-4534-aea0-5c73535a3403.gif)


                                        GIF.1. alias output GIF  

****Link to GitHub lab****: https://github.com/muneeb-mbytes/linux_course/blob/b7_team_kachori/alias_command/alias.csh

---


## ****unalias****

To remove an alias, use the unalias command as shown below,

****Syntax****: unalias [alias_name]  

****Example****: unalias DK

unalias: Invoke unalias command
[alias_name]: shortcut given while doing alias

Here unalias command removes the created alias.

The below figure displays the Output of unalias command, where the created alias DK "Dilip Krishnappa" will be removed. The removal of alias can be verified by using which DK command and it will display command not found.

![nowunaliasedited](https://user-images.githubusercontent.com/110412474/185183093-925298a8-c3c6-4923-aa32-4b622c9adaa5.jpg)

                                       Figure.2. Output of unalias command

The below GIF shows the whole process of sourcing the scripting file till the output, here initially alias is created for Dilip Krishnappa as DK and the creation of alias is checked by giving which DK and to remove alias, the command - unalias DK, is used. Then to verify the removal of alias, again we can use which DK.

![newunalias1](https://user-images.githubusercontent.com/110412474/185180735-1eeb9acf-c0e5-4ad3-b4f5-0280b43771ae.gif)

                                              GIF.2. unalias gif output


****Link to GitHub lab****: https://github.com/muneeb-mbytes/linux_course/blob/b7_team_kachori/alias_command/unalias.csh


---

****To learn copy command****: https://github.com/muneeb-mbytes/linux_course/wiki/cp_command



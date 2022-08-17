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

![alias1](https://user-images.githubusercontent.com/110412474/185103366-56073482-5e16-4d87-b6ca-c95d3b62cd7f.png)
                            
                                  Figure.1. Output of alias command


The below GIF shows the whole process from sourcing scripting file to till the output.  

![aliascommand2](https://user-images.githubusercontent.com/110412474/185103584-a17656da-4358-4b02-af26-67dfbe97d2cb.gif)

                                        GIF.1. alias output GIF  


## ****unalias****

To remove an alias, use the unalias command as shown below,

****Syntax****: unalias [alias_name]  

****Example****: unalias DK

unalias: Invoke unalias command
[alias_name]: shortcut given while doing alias

Here unalias command removes the created alias for Dilip Krishnappa.


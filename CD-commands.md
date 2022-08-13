
# CD COMMAND:

"cd" command in Linux known as change directory command. It is used to change current working directory.

![cd dia](https://user-images.githubusercontent.com/110509375/183611800-64d03b66-adb8-4ea4-800e-8a4f2322b623.jpg)

         Fig-1: These are all the variations that you have in "cd" command.

<html>
<body>
<!--StartFragment--><h2 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.5em; font-weight: 600; line-height: 1.25; padding-bottom: 0.3em; border-bottom: 1px solid var(--color-border-muted); color: rgb(201, 209, 217); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(13, 17, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong style="box-sizing: border-box; font-weight: 600;"><strong style="box-sizing: border-box; font-weight: 600;">ls commands cheat sheet</strong></strong></h2>

ls commands with different options | description
-- | --
ls | Display contents of working directory
ls * | Display directories with sub-directories
ls -a | Display hidden files/directories inside working directory
ls -l | List the contains of directories in table format
ls -la | List the contains of directories including hidden files
ls -lh | List the file/directories with size of file/directories
ls -d * / | List only directories
ls -R | List all files & directories with their corresponding subdirectories down to last file
ls -r | Display file/directories in reverse alphabetical order
ls -S | Display file lists according to their size
ls -lt | Sort the list by displaying modified files at top
ls -ltr | Sort the list by displaying modified files at bottom
ls / | Display the contents under root directory
ls ~ | List the contents under home directory

## Different Variations of CD Command:

## cd ~
*********************************************************************
This command is used to change directory to the home directory.

![dsasar](https://user-images.githubusercontent.com/110398433/184347252-2fb932d0-568d-487e-84c8-f9e1c4d6fe23.png)

          Fig-2:

https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_BJT/CD_commands/cd~.csh

## cd /
This command is used to change directory to the Root Directory

![cd_root_new](https://user-images.githubusercontent.com/110398433/184471636-dde58d48-54ee-481f-837f-cca26398ee37.png)


         Fig-3:

![cd_root_gif](https://user-images.githubusercontent.com/110398433/184471648-29b27504-0911-47bd-a86d-59d4149a993b.gif)


https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_BJT/CD_commands/cd

## cd .. 
This command is used to move to previous Directory.

![newnew](https://user-images.githubusercontent.com/110398433/184335576-1fd494a9-dd3e-4c17-abb7-8f660aab1659.png)

          Fig-4:

## cd - 
This command is used for knowing the previous state where u came from.

![cd-(updated)](https://user-images.githubusercontent.com/110398433/184329606-e590053a-e7db-405a-8af0-5d89c5df32db.png)



https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_BJT/CD_commands/cd-.csh


## cd "Directory\name"
This command is used for a directory which has space in between but it is a single directory.

<img width="943" alt="cd dir_name" src="https://user-images.githubusercontent.com/110509375/184293867-98e855ab-e577-43fd-93cc-39a0eb9370e9.png">


https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_BJT/CD_commands/cd%20.csh

## cd -p
This command is used to represent the path link from the root.

![cd-p(new1_upd) (1)](https://user-images.githubusercontent.com/110398433/184336680-f531a38e-4697-4c4b-bf87-8856289fe82e.png)





https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_BJT/CD_commands/cd-p.csh

## cd dir_1/dir_2/dir_3
This command is for going into multiple sub directories inside a directory.

In the below figure we can see that

![subnew 2](https://user-images.githubusercontent.com/110398433/184333478-681e445b-2a1f-4e21-ab9f-ca3246b4b0be.png)




https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_BJT/CD_commands/cd_sub_dir.csh

## Errors and Solutions

## Error:
syntax error because command must have space.

![newnew (1)](https://user-images.githubusercontent.com/110398433/184336461-e9021dc2-4587-4d7d-a589-d5b4cd61cb27.png)

## Solution:
Refer Command-**`cd ..`**








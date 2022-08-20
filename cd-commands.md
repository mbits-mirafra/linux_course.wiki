

# cd COMMAND:

"cd" command in Linux known as change directory command. It is used to change current working directory.

![cd dia](https://user-images.githubusercontent.com/110509375/183611800-64d03b66-adb8-4ea4-800e-8a4f2322b623.jpg)

         **Fig-1:** These are all the variations that you have in "cd" command.

## **Cheat Sheet for all variations of "cd" commands:**

**Sr.no**| **cd commands with different variations**     | **description**                                                                      | 
|:---|:-----------------------------------------------|:-------------------------------------------------------------------------------------|
1|[cd directory_name](https://github.com/muneeb-mbytes/linux_course/wiki/CD-commands#cd-directory_name) | Get into the particular directory.
2|[cd ..](https://github.com/muneeb-mbytes/linux_course/wiki/CD-commands#cd-) | Go back to previous directory.
3|[cd dir_1/dir_2](https://github.com/muneeb-mbytes/linux_course/wiki/CD-commands#cd-dir_1dir_2dir_3) | Get into the directory which is inside other directory using path.
4|[cd ~](https://github.com/muneeb-mbytes/linux_course/wiki/CD-commands#cd--1) | Directly goes to the home directory.
5|[cd /](https://github.com/muneeb-mbytes/linux_course/wiki/CD-commands#cd--2) | Directly goes to the root directory.
6|[cd -](https://github.com/muneeb-mbytes/linux_course/wiki/CD-commands#cd--) | Jump back to the previous state (i.e, where you came from).
7|[cd -p directory_name](https://github.com/muneeb-mbytes/linux_course/wiki/CD-commands#cd--p-directory_name) | Get into the directory and Displays the path of the directory where you go.
8|[cd directory\ name](https://github.com/muneeb-mbytes/linux_course/wiki/CD-commands#cd-directory-name) | Get into the directory which has a space in its name.
9|[cd --help](https://github.com/muneeb-mbytes/linux_course/wiki/CD-commands#cd---help) | Gives all the possible variations available in cd.

## Different Variations of CD Command:

## cd directory_name

This command is used to get into a directory from your current directory only if the directory already created. 

In the below Fig-2 you can see that by using **cd fruits** command you will enter into the **fruits** directory from **cd_commands** directory.  
Also, you can see in below Fig-2 it has 2 paths displayed in it they are:  
Path-1: I have used **pwd** in source file to check the path where you are currently in.  
Path-2: I have used **pwd** in source file to check the path after using **cd directory_name** command.  

![cd -dir (2)](https://user-images.githubusercontent.com/110398433/184856674-6e1e25c4-9f5d-4bf6-8008-a6befb58827a.png)

          Fig-2: Usage of cd Directory_name command.

![cd_gif](https://user-images.githubusercontent.com/110398433/184478276-32cef213-b44c-459d-ab42-cbe106d5f3ce.gif)

          GIF-1: giphy for cd directory_name command.

GitHub Link: https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_BJT/cd_commands/cd.csh


## cd ..

This command is used to move to previous directory by one step from current directory.

In the below Fig-3 you can see that by using **cd ..** command you will enter into the **apple** directory from **banana** directory.  
Also, you can see in below Fig-3 it has 2 paths displayed in it they are:  
Path-1: I have used **pwd** in source file to check the path where you are currently in.  
Path-2: I have used **pwd** in source file to check the path after using **cd ..** command.

![cd-go-back (1)](https://user-images.githubusercontent.com/110398433/184858014-e15fb6f1-6cc9-42dd-8aa7-f063a953d489.png)

          Fig-3: Usage of cd .. command

![cd_go_back_gif](https://user-images.githubusercontent.com/110398433/184472832-ae90ba20-c338-4fcf-a9e2-d39f58026b36.gif)

          GIF-2: giphy for cd .. command

GitHub Link: https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_BJT/cd_commands/cd_go_back.csh


## cd dir_1/dir_2/dir_3

This command is for going into multiple sub directories which are from current directory.

In the below Fig-4 you can see that by using **cd dir_1/dir_2/dir_3** command you will enter into the **banana** directory from **cd_commands** directory.  
Also, you can see in below Fig-4 it has 2 paths displayed in it they are:  
Path-1: I have used **pwd** in source file to check the path where you are currently in.  
Path-2: I have used **pwd** in source file to check the path after using **cd dir_1/dir_2/dir_3** command.

![cd-sub (1)](https://user-images.githubusercontent.com/110398433/184858514-48072e4f-0611-4e7d-b648-dec45b23195f.png)

         Fig-4: Usage of cd dir_1/dir_2/dir_3 command.

![cd_sub_gif](https://user-images.githubusercontent.com/110398433/184477934-85378282-361c-454f-969f-901112f69101.gif)

          GIF-3: giphy for cd dir_1/dir_2/dir_3 command.

GitHub Link: https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_BJT/CD_commands/cd_sub_dir.csh


## cd ~

This command is used to change directory to the home directory from current directory.

In the below Fig-5 you can see that by using **cd ~** command you will enter into the home directory (i.e,**/home/johnshahid** this home path is for me) from **banana** directory.  
Also, you can see in below Fig-5 it has 2 paths displayed in it they are:  
Path-1: I have used **pwd** in source file to check the path where you are currently in.  
Path-2: I have used **pwd** in source file to check the path after using **cd ~** command.

![cd_home](https://user-images.githubusercontent.com/110398433/184854736-e8b32b65-c6e2-4853-ab11-c230150631da.png)

          Fig-5: Usage of cd ~ command.

![cd_home_gif](https://user-images.githubusercontent.com/110398433/184853444-04a408e5-7dc5-4748-a1a0-0455c2dc3019.gif)

          GIF-4: giphy for cd ~ command.

GitHub Link: https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_BJT/cd_commands/cd_home.csh


## cd /

This command is used to change directory to the Root Directory from current directory.

In the below Fig-6 you can see that by using **cd /** command you will enter into the root directory (i.e,**/**) from **banana** directory.  
Also, you can see in below Fig-6 it has 2 paths displayed in it they are:  
Path-1: I have used **pwd** in source file to check the path where you are currently in.  
Path-2: I have used **pwd** in source file to check the path after using **cd /** command.  

![cd-root (1)](https://user-images.githubusercontent.com/110398433/184859129-fdba1f90-3814-4ad0-9b1d-69f558fc750b.png)

          Fig-6: Usage of cd / command.

![cd_root_gif](https://user-images.githubusercontent.com/110398433/184472407-580411ad-0d56-409d-b900-4f02f8fa8f4d.gif)

          GIF-5: giphy for cd / command.

GitHub Link: https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_BJT/cd_commands/cd_root.csh


## cd -

This command is used for go back to previous state where you came from.  

In the below Fig-7 you can see that by using **cd -** command you will enter into the **cd_commands** directory from **banana** directory.  
Also, you can see in below Fig-7 it has 3 paths displayed in it they are:  
Path-1: I have used **pwd** in source file to check the path where you are currently in.  
Path-2: I have used **pwd** in source file after entering into sub directories by using **cd dir_1/dir_2** command.  
Path-3: I have used **pwd** in source file to check the path after using **cd -** command.  

![cd -jump_previous (1)](https://user-images.githubusercontent.com/110398433/184857366-c43d63ef-e4b5-43a9-837e-2370af6f2c0e.png)

          Fig-7: Usage of cd - command.

![cd_jump_previous_gif](https://user-images.githubusercontent.com/110398433/184473038-246452ba-86f0-460c-ab3d-c80c5cf3ec10.gif)

          GIF-6: giphy for cd - command.

GitHub Link: https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_BJT/cd_commands/cd_jump_previous.csh


## cd -p directory_name

This command is used to change directory to specified directory from current directory and also provides the path starting from root directory till the directory where you are currently in.

In the below Fig-8 you can see that by using **cd -p banana** command you will enter into the **banana** directory from **apple** directory and it will also show you the path without using pwd command.
Also, you can see in below Fig-8 it has 2 paths displayed in it they are:  
Path-1: I have used **pwd** in source file to check the path where you are currently in.  
Path-2: After using **cd -p directory_name** command it has worked as **pwd**.  

![cd-path (2)](https://user-images.githubusercontent.com/110398433/184860102-59b54112-5d0a-4412-bb7c-ace8baf6ee74.png)

          Fig-8: Usage cd -p directory_name command.

![cd_path_gif](https://user-images.githubusercontent.com/110398433/184475485-0a5b7588-ce44-4439-9308-96804c3771a3.gif)

          GIF-7: giphy for cd -p directory_name command.

GitHub Link: https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_BJT/cd_commands/cd_path_and_enter.csh


## cd Directory\ name

This command is used to change directory which directory name has space in it.

In the below Fig-9 you can see that by using **cd banana\ tree** command you will enter into the **banana tree** directory from **apple** directory.  
Also, you can see in below Fig-9 it has 2 paths displayed in it they are:  
Path-1: I have used **pwd** in source file to check the path where you are currently in.  
Path-2: I have used **pwd** in source file to check the path after entering into directories by using **cd banana\ tree** command.  

![cd-dir-space (1)](https://user-images.githubusercontent.com/110398433/184860640-437b4c5f-6c37-4a13-8639-32f245af6020.png)

          Fig-9: Usage of cd directory\ name command.

![cd_dir_space_gif](https://user-images.githubusercontent.com/110398433/184473364-b886cd73-8102-49f1-9080-8c412c7632b1.gif)

          GIF-8: giphy for cd directory\ name command.

GitHub Link: https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_BJT/cd_commands/cd_dir_space.csh


## cd --help

This command is used to display all possible options of cd command.

In the below Fig-10 you can see that [-plvn] are different options in cd which can be used individually.

![cd -help (1)](https://user-images.githubusercontent.com/110398433/185304734-fe69438b-c312-4b85-87a4-69d579b3e97b.png)

          Fig-10: cd --help


## Errors and Solutions

## Error-1:
syntax error because command must have space.

![newerror (1)](https://user-images.githubusercontent.com/110398433/184862380-5dc492c9-6ee3-4f0c-ac9b-32455502483b.png)

## Solution:
Refer **cd** Command - [cd directory_name](https://github.com/muneeb-mbytes/linux_course/wiki/CD-commands#cd-directory_name)

![cd-error-solution (1)](https://user-images.githubusercontent.com/110398433/184861535-ad1035bf-79ba-4b16-a5a9-e364a50c4aa0.png)

---

****To learn ls command**** : https://github.com/muneeb-mbytes/linux_course/wiki/ls-commands




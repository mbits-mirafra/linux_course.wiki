# **HISTORY COMMAND**

 The history command in Linux is a built-in shell tool that displays a list of commands used in the terminal session.

 we will show you how the history command works and different ways to use it.


![diag history](https://user-images.githubusercontent.com/110447489/185112116-c47b809a-51ab-44bd-aaaf-06e56530dc7b.jpg)

                          Fig: These are all the variations that you have in "history" command.

***


## Cheat Sheet for History command 
S.No | History commands |Description |
:-----|:-----------------|:-----------|
1|[history](https://github.com/muneeb-mbytes/linux_course/wiki/History--Command/_edit#history)|Show the previously executed commands|
2|[history -c](https://github.com/muneeb-mbytes/linux_course/wiki/History--Command/_edit#history--c)|Remove all the history of executed commands|
3|[history 5](https://github.com/muneeb-mbytes/linux_course/wiki/History--Command/_edit#history-5)| Show of history of previously 5 executed commands|
4|[!<event_num>](https://github.com/muneeb-mbytes/linux_course/wiki/History--Command#event_number)| Access the particular command from history with help of event number|


***

# **history**
This command is used to show the previously executed commands. 

  In this below Fig-1 you can see we type some commands , then these commands  
   are list out with event number and time when we use history command 


   
  
![history snap (2)](https://user-images.githubusercontent.com/110447489/185218167-a85a9c2a-11fe-4fd7-8624-b60b11fba94a.jpg)

                                     Fig-1: Usage of history command
 
![history](https://user-images.githubusercontent.com/110447489/185115111-925e4bec-ea60-4f8a-84cb-cad0dd000f8b.gif)

                                     GIF-1: giphy of history command  
   
  GitHub Link : https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_BJT/history_command/history.csh

# **history -c**
This command is used to remove the whole history  

In this below Fig-2 you can see we type some commands then we type history -c  
which  remove the all previously executed commands
 
![history -c snap](https://user-images.githubusercontent.com/110447489/185208965-af582175-5fef-4bbe-bfcb-65dc0b623c97.jpg)  

                                 Fig-2: Usage of history -c command  

![history -c](https://user-images.githubusercontent.com/110447489/185209587-4acb8591-3071-4a4f-908c-f59c607c8fba.gif)  

                                   GIF-2: giphy of history -c command  

  GitHub Link : https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_BJT/history_command/history_clear.csh 




# **history 5**
This command is used to show the previously 5 executed command  

 In this below Fig-3 you can see we use some commands then use the command history 5   
 which  list out the previously latest 5 executed commands 

![history 5 snap](https://user-images.githubusercontent.com/110447489/185211731-5af23af4-fde5-45e5-a21a-e3b77759e5bb.jpg)

                                         Fig-3: Usage of history 5 command  


![history 5](https://user-images.githubusercontent.com/110447489/185210250-1a075c66-75e7-4337-9990-986a1ab47827.gif)  

                                         GIF-3: giphy of history 5 command  

   GitHub Link : https://github.com/muneeb-mbytes/linux_course/blob/b7_Team_BJT/history_command/history_number.csh

# **!<event_number>**  

This command is used to access a particular command from history .

  In this below Fig-4 you can see  when we type history 5 then previously 5 executed command is list out  
  with event number . ls command is at event number 100 so, when we type !100 then ls command is executed  

![! 100](https://user-images.githubusercontent.com/110447489/185229629-52e0fa9d-4ad5-471c-a565-ebee8c183d54.jpg)


                                         Fig-4: Usage of the !<event_num> 


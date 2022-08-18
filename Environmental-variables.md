# Environmental_Variables

In Linux based systems environment variables are a set of dynamic named values, stored within the system that are used by applications launched in shells or subshells.  

 ![Untitled Diagram (5)](https://user-images.githubusercontent.com/110447489/185458300-74ae4011-da78-4056-a471-5f7bc80da314.jpg)



## printenv_value
This command is used to print the value assigned to an environmental variable or execute the command assigned to an environmental variable which is already created.

In the below figure Fig-1 you can see that by giving printenv we can print the value which is assigned to the environmental variable 'sample'  by us  before. 


![printenv file](https://user-images.githubusercontent.com/110509375/185201464-56fa9abc-138d-45db-85cb-66d4c5862084.png)

          Fig-1: Usage of printenv command

![Untitled design (5)](https://user-images.githubusercontent.com/110509375/185447631-0cfc063b-73b3-47ec-8d26-29833a564312.gif)


          Gif-1: giffy for printenv command

## setenv 
This command is used to create an environmental variable which can store a value or a command which is defined by the user.

In the below figure Fig-2 we are creating an environmental variable 'sample' and assigning the value 10 for it. Now if we give $sample it will print the value which is 10 on the terminal. 

![Untitled Diagram drawio (13)](https://user-images.githubusercontent.com/110509375/185395259-f4f32dcb-06c5-4039-9d7f-2558c3df31a2.png)

          Fig-2: Usage of setenv command


![gif-setenv](https://user-images.githubusercontent.com/110509375/185298197-20fa5c94-8e38-4a6c-8882-ed4f37c32e6d.gif)

          Gif-2: giffy for setenv command

